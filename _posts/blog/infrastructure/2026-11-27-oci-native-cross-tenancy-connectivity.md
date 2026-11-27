---
layout: page-fullwidth
subheadline: "Infrastructure"
title: "OCI 테넌시 간 네트워크 연결하기: DRG·LPG·RPC와 IAM 정책"
teaser: "서로 다른 테넌시의 VCN을 연결하는 세 가지 방법을 비교하고, 연결을 생성하는 주체에 따라 Define·Endorse·Admit·Allow 정책을 어디에 구성하는지 정리합니다."
author: kskim
date: 2026-11-27 00:00:00
breadcrumb: true
categories:
  - infrastructure
tags:
  - [oci, networking, cross tenancy, iam policy, vcn, drg, lpg, rpc]
# published: false
header: no

# 원문: Oracle A-Team, "How to Establish Native Cross-Tenancy Connectivity in OCI: IAM Policies and Considerations"
# Rodrigo Loureiro, Marius Radulescu / October 14, 2026
# https://www.ateam-oracle.com/how-to-establish-native-cross-tenancy-connectivity-in-oci-iam-policies-and-considerations
# 초안: 문서 기반 정책 예시. 이 글을 작성하면서 OCI 연결 생성이나 통신 테스트를 수행하지 않았습니다.
---

<div class="panel radius" markdown="1">
**Table of Contents**
{: #toc }
*  TOC
{:toc}
</div>

### 들어가며

조직이나 업무별로 OCI 테넌시를 분리하더라도 공유 서비스와 애플리케이션 사이에는 사설 네트워크 연결이 필요할 수 있습니다. 테넌시마다 관리 권한을 유지하면서 연결하려면 **누가 연결을 요청하고, 상대 테넌시가 어떤 리소스 접근을 허용할지** 정해야 합니다.

이 글은 Rodrigo Loureiro와 Marius Radulescu가 작성한 Oracle A-Team의 [How to Establish Native Cross-Tenancy Connectivity in OCI: IAM Policies and Considerations](https://www.ateam-oracle.com/how-to-establish-native-cross-tenancy-connectivity-in-oci-iam-policies-and-considerations)(2026년 10월 14일)을 바탕으로 작성한 초안입니다. 정책과 콘솔 절차를 정리하며, 전체 라우팅 구축 절차는 각 방식의 OCI 문서를 함께 참고합니다.

> **확인 범위:** 아래 정책은 원문과 OCI 문서를 대조해 구성한 예시입니다. 실제 테넌시에 적용하거나 연결·통신 성공을 검증하지 않았습니다. 모든 `[ocid]`는 자리표시자이며, 각 줄에서 요구하는 실제 OCID로 바꿉니다.

### 먼저 고를 것: 연결 방식 세 가지

| 방식 | 연결 구조 | 리전 조건 | 사용 예 |
|---|---|---|---|
| **Cross-Tenancy VCN Attachment** | 한 테넌시의 DRG에 다른 테넌시의 VCN 직접 연결 | DRG와 VCN이 같은 리전 | 중앙 네트워크 테넌시와 업무 VCN 연결 |
| **LPG Local Peering** | 양쪽 VCN의 LPG를 서로 연결 | 같은 리전 | VCN 두 개 사이의 로컬 피어링 |
| **DRG Remote Peering** | 양쪽 DRG에 만든 RPC를 서로 연결 | 같은 리전 또는 다른 리전 | 독립된 DRG 간 연결, 멀티 리전 구성 |

DRG는 Dynamic Routing Gateway, LPG는 Local Peering Gateway, RPC는 Remote Peering Connection입니다. 아래는 연결 관계만 요약한 그림입니다.

```text
1) ABC: DRG                 ── VCN Attachment ── XYZ: VCN
2) ABC: VCN ── LPG          ─── Local Peering ─── XYZ: LPG ── VCN
3) ABC: VCN ── DRG ── RPC   ─── Remote Peering ── XYZ: RPC ── DRG ── VCN
```

LPG는 현재도 지원되지만, OCI 문서는 같은 리전의 VCN을 연결할 때 업그레이드된 DRG를 사용하는 방법도 권장합니다. 또한 업그레이드된 DRG의 Remote Peering은 이름과 달리 **같은 리전의 서로 다른 DRG 사이**에도 구성할 수 있습니다.

출처: [다른 테넌시 VCN에 DRG 연결](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-create-xten-attachment.htm), [LPG Local Peering](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/localVCNpeering.htm), [업그레이드된 DRG의 Local Peering](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/scenario_d.htm), [업그레이드된 DRG의 Remote Peering](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/scenario_e.htm).

### 정책을 읽는 기준: 리소스 위치와 실행 주체

| 문장 | 역할 | 정의하는 곳 |
|---|---|---|
| `Define` | OCID에 정책 내부 별칭 부여 | 별칭을 사용할 정책 |
| `Allow` | 자기 테넌시에서 필요한 권한 부여 | 사용자 그룹이 속한 테넌시 |
| `Endorse` | 자기 그룹의 다른 테넌시 접근을 보증 | 사용자 그룹이 속한 테넌시 |
| `Admit` | 외부 그룹의 자기 리소스 접근을 받아들임 | 접근할 리소스가 있는 테넌시 |

Endorse와 Admit은 짝을 이뤄야 합니다. 한쪽 문장만으로 크로스 테넌시 접근이 허용되지는 않습니다. 이때 요청자(Requestor)와 수락자(Acceptor)는 **연결 생성 작업의 역할**이며, 생성 후 애플리케이션 트래픽의 단방향을 뜻하지 않습니다.

`Define group`의 별칭은 다른 정책에 전달되지 않습니다. 외부 그룹은 그 그룹의 OCID로 정의하고, 자기 그룹을 지칭할 때는 실제 Identity Domain과 그룹 이름을 사용합니다. 예를 들어 `Default/NetAdminsA`는 Default 도메인의 실제 그룹을 뜻합니다. 도메인이나 그룹에 공백 등이 있으면 공식 문법에 맞는 따옴표 표기도 확인합니다.

출처: [Cross-Tenancy Access Policies](https://docs.oracle.com/en-us/iaas/Content/Identity/policieshow/iam-cross-domain.htm), [정책의 Subject 문법](https://docs.oracle.com/en-us/iaas/Content/Identity/policysyntax/subject.htm).

#### 정책 생성 위치와 권한 범위는 구분하기

아래 크로스 테넌시 정책은 **양쪽 테넌시의 루트 컴파트먼트에 생성**합니다. 문장의 `in compartment NetworkA`는 권한 적용 범위이지 정책 파일을 만들 위치가 아닙니다. `Define` 문장은 같은 정책의 위쪽에 둡니다.

예시에서는 다음 이름을 사용합니다. 각 시나리오는 독립된 예시이며 필요한 방식의 정책 쌍을 선택합니다.

| 항목 | 테넌시 ABC | 테넌시 XYZ |
|---|---|---|
| 실제 관리자 그룹 | `Default/NetAdminsA` | `Default/NetAdminsB` |
| 네트워크 컴파트먼트 | `NetworkA` | `NetworkB` |
| 직접 Attachment 예시 | DRG 소유 | VCN 소유 |
| LPG·RPC 예시 | 연결 요청자 | 연결 수락자 |

자기 테넌시에서 VCN·DRG·LPG·RPC를 준비할 권한은 별도로 있어야 합니다. 아래 문장은 해당 리소스가 준비된 상황에서 연결을 위한 크로스 테넌시 정책을 설명합니다. 콘솔에서 리소스 목록을 선택하는 데 필요한 조회 권한도 실행 계정에 맞춰 확인합니다.

출처: [IAM Policies for Routing Between VCNs](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-iam.htm).

### 1. 다른 테넌시의 VCN을 DRG에 직접 연결

ABC의 DRG와 XYZ의 VCN이 **같은 리전**에 있는 구성입니다. A-Team은 양쪽 관리자가 연결을 시작할 수 있는 다음 정책 쌍을 제시합니다. 아래 그룹·컴파트먼트 이름만 이 글의 예시에 맞게 바꿨습니다.

#### DRG 소유 테넌시 ABC

두 `[ocid]`에는 각각 **XYZ 테넌시**, **XYZ의 NetAdminsB 그룹** OCID를 넣습니다.

```text
Define tenancy VcnTenancy as [ocid]
Define group VcnAdmins as [ocid]
Endorse group Default/NetAdminsA to manage vcns in tenancy VcnTenancy
Endorse group Default/NetAdminsA to use drgs in tenancy VcnTenancy
Admit group VcnAdmins of tenancy VcnTenancy to use drgs in compartment NetworkA
```

#### VCN 소유 테넌시 XYZ

두 `[ocid]`에는 각각 **ABC 테넌시**, **ABC의 NetAdminsA 그룹** OCID를 넣습니다.

```text
Define tenancy DrgTenancy as [ocid]
Define group DrgAdmins as [ocid]
Admit group DrgAdmins of tenancy DrgTenancy to use drgs in compartment NetworkB
Admit group DrgAdmins of tenancy DrgTenancy to manage vcns in compartment NetworkB
Endorse group Default/NetAdminsB to use drgs in tenancy DrgTenancy
```

ABC 그룹의 XYZ 접근과 XYZ 그룹의 ABC 접근이 모두 포함됩니다. 실제 접근 범위는 상대 테넌시의 대응 정책도 함께 확인해야 합니다.

출처: [A-Team: Cross-Tenancy VCN Attachment의 정책 예시](https://www.ateam-oracle.com/how-to-establish-native-cross-tenancy-connectivity-in-oci-iam-policies-and-considerations).

#### VCN 쪽에서만 연결을 시작한다면

A-Team은 앞의 정책 쌍을 **교체**하는 축소 구성도 설명합니다. VCN 소유 그룹은 외부 DRG를 사용하고, DRG 소유 그룹에는 상대 Attachment 조회만 허용하는 방식입니다.

| 정책 위치 | 외부 그룹을 받아주는 Admit | 자기 그룹의 외부 접근을 위한 Endorse |
|---|---|---|
| ABC | XYZ의 VCN 그룹에 `use drgs`, `NetworkA` 범위 | ABC의 DRG 그룹에 `read drg-attachments`, XYZ 대상 |
| XYZ | ABC의 DRG 그룹에 `read drg-attachments`, `NetworkB` 범위 | XYZ의 VCN 그룹에 `use drgs`, ABC 대상 |

두 구성의 문장을 모두 누적하면 기존의 넓은 권한이 남을 수 있으므로 원문이 안내하는 대체 관계를 유지합니다.

#### 콘솔에서 확인할 흐름

앞의 양쪽 시작 가능 구성에서 ABC의 DRG 상세 화면을 열어 **Cross-tenancy attachments → Create cross-tenancy attachment**로 이동합니다. XYZ의 **VCN OCID**를 입력해 생성하고 `Attached` 상태를 확인합니다. 상대 VCN 상세 화면에서도 DRG Attachment를 확인할 수 있습니다.

다른 테넌시 VCN은 이름으로 찾는 대신 OCID로 지정합니다. 추가로 VCN·DRG 경로 테이블을 연결하는 작업에는 해당 경로 테이블 권한이 필요할 수 있습니다.

출처: [다른 테넌시 VCN에 DRG 연결하기](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-create-xten-attachment.htm), [CreateDrgAttachment 관련 권한](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/corepolicyreference.htm).

### 2. LPG로 같은 리전의 VCN 연결

ABC와 XYZ의 VCN에 LPG를 하나씩 준비합니다. 이 예시에서는 ABC 관리자가 연결을 요청합니다. 양쪽 VCN의 CIDR이 겹치지 않는지도 먼저 확인합니다.

#### 요청자 ABC

`[ocid]`에는 **XYZ 테넌시 OCID**를 넣습니다.

```text
Define tenancy Acceptor as [ocid]
Allow group Default/NetAdminsA to manage local-peering-from in compartment NetworkA
Endorse group Default/NetAdminsA to manage local-peering-to in tenancy Acceptor
Endorse group Default/NetAdminsA to associate local-peering-gateways in compartment NetworkA with local-peering-gateways in tenancy Acceptor
```

#### 수락자 XYZ

두 `[ocid]`에는 각각 **ABC 테넌시**, **ABC의 NetAdminsA 그룹** OCID를 넣습니다.

```text
Define tenancy Requestor as [ocid]
Define group RequestorAdmins as [ocid]
Admit group RequestorAdmins of tenancy Requestor to manage local-peering-to in compartment NetworkB
Admit group RequestorAdmins of tenancy Requestor to associate local-peering-gateways in tenancy Requestor with local-peering-gateways in compartment NetworkB
```

`local-peering-from`은 요청 측, `local-peering-to`는 수락 측 권한을 나타냅니다. LPG 예시의 `associate` 문장도 정책 쌍에 포함해야 합니다.

출처: [LPG 크로스 테넌시 정책](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-iam.htm).

ABC의 LPG에서 **Establish Peering Connection**을 선택해 XYZ의 **LPG OCID**를 입력합니다. `Peered`를 확인한 다음 양쪽 서브넷 경로 규칙과 보안 규칙을 설정합니다.

출처: [Local VCN Peering using LPGs](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/localVCNpeering.htm).

### 3. RPC로 서로 다른 DRG 연결

VCN마다 별도 DRG를 유지하고, 각 DRG에 RPC를 만들어 연결하는 방식입니다. 업그레이드된 DRG 기준으로 같은 리전과 다른 리전 모두 검토할 수 있습니다. 다른 리전으로 연결한다면 필요한 리전 구독을 먼저 확인합니다.

#### 요청자 ABC

`[ocid]`에는 **XYZ 테넌시 OCID**를 넣습니다.

```text
Define tenancy Acceptor as [ocid]
Allow group Default/NetAdminsA to manage remote-peering-from in compartment NetworkA
Endorse group Default/NetAdminsA to manage remote-peering-to in tenancy Acceptor
```

#### 수락자 XYZ

두 `[ocid]`에는 각각 **ABC의 NetAdminsA 그룹**, **ABC 테넌시** OCID를 넣습니다. 이 블록은 위 LPG 예시와 정의 순서가 다릅니다.

```text
Define group RequestorAdmins as [ocid]
Define tenancy Requestor as [ocid]
Admit group RequestorAdmins of tenancy Requestor to manage remote-peering-to in compartment NetworkB
```

RPC가 있는 컴파트먼트가 각각 `NetworkA`·`NetworkB`라는 가정입니다. DRG와 RPC의 컴파트먼트가 다르면 실제 RPC 위치에 맞춰 범위를 지정합니다.

출처: [Remote Peering의 크로스 테넌시 정책](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-iam.htm).

ABC의 요청자 RPC에서 연결을 시작할 때 XYZ의 **수락자 리전과 RPC OCID**를 지정합니다. `Peered` 상태 후에는 양쪽 DRG와 VCN의 라우팅·보안 규칙을 확인합니다. 기존 DRG와 업그레이드된 DRG는 지원 범위가 다르므로 구성을 혼용하지 않습니다.

출처: [Remote VCN Peering through an Upgraded DRG](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/scenario_e.htm).

### 연결 상태와 실제 통신을 따로 확인하기

`Attached`·`Peered`는 연결 상태를 확인하는 기준입니다. 애플리케이션 포트까지 통신하려면 경로와 보안 규칙도 맞아야 합니다.

| 확인 항목 | 점검 내용 |
|---|---|
| 정책 주체 | 실행 사용자가 지정 그룹에 속하는지, 실제 도메인·그룹과 외부 그룹 OCID가 일치하는지 |
| 정책 위치 | 양쪽 루트에 정책이 있고 필요한 `Define`을 같은 정책에 포함했는지 |
| 연결 리소스 | VCN·LPG·RPC 중 해당 작업에 맞는 상대 OCID를 입력했는지 |
| 경로 | 양방향 목적지 CIDR, VCN·DRG 경로 테이블 및 필요한 경로 전파 설정 |
| 트래픽 | Security List·NSG에서 실제 사용할 프로토콜·포트를 허용했는지 |

특히 **피어링 생성 권한을 삭제해도 이미 생성된 피어링이 끊기지는 않습니다.** 권한 회수와 기존 연결 종료는 별도로 관리해야 합니다. 통신을 중지할 때는 해당 구성의 연결·경로·보안 규칙도 확인합니다.

출처: [피어링 생성 권한과 기존 연결의 관계](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-iam.htm), [DRG Local Peering의 경로·보안 규칙](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/scenario_d.htm).

### 적용 전에 알아둘 점

- **관리 권한의 범위를 확인합니다.** 정책 예시는 특정 컴파트먼트의 여러 리소스에 적용될 수 있습니다. 한 연결에만 한정된 권한으로 해석하지 않습니다.
- **문서 간 차이를 구분합니다.** A-Team은 기존 Networking IAM 가이드의 예시를 검토하고, 실제 연결에 필요한 정책을 보완했다고 설명합니다. 직접 Attachment 절은 A-Team의 정책을 따르며, 일반 가이드의 다른 예시를 임의로 섞지 않았습니다.
- **네트워크 연결과 스토리지 API 접근 권한은 별개입니다.** 기존 글의 볼륨·객체 접근 정책을 이 글의 네트워크 연결 정책으로 대체하지 않습니다.

API별 추가 권한은 [Core Services 권한표](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/corepolicyreference.htm), 크로스 테넌시 접근의 원칙은 [IAM 공식 문서](https://docs.oracle.com/en-us/iaas/Content/Identity/policieshow/iam-cross-domain.htm)를 기준으로 확인합니다.

### 이어서 볼 글

- [테넌시 간 블록 볼륨 이전: 정책·CLI와 테스트 결과]({% post_url blog/infrastructure/2026-11-03-oci-volume-migration-across-tenancies %})
- [같은 리전의 테넌시 간 Object Storage 객체 복사]({% post_url blog/infrastructure/2026-11-06-oci-object-storage-copy-across-tenancies %})

### 참고자료

- [Oracle A-Team: How to Establish Native Cross-Tenancy Connectivity in OCI](https://www.ateam-oracle.com/how-to-establish-native-cross-tenancy-connectivity-in-oci-iam-policies-and-considerations)
- [IAM Policies for Routing Between VCNs](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-iam.htm)
- [Cross-Tenancy Access Policies](https://docs.oracle.com/en-us/iaas/Content/Identity/policieshow/iam-cross-domain.htm)
- [Subjects: 그룹·Identity Domain 표기](https://docs.oracle.com/en-us/iaas/Content/Identity/policysyntax/subject.htm)
- [Attaching a DRG to a VCN in a Different Tenancy](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/drg-create-xten-attachment.htm)
- [Local VCN Peering using Local Peering Gateways](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/localVCNpeering.htm)
- [Local VCN Peering Through an Upgraded DRG](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/scenario_d.htm)
- [Remote VCN Peering through an Upgraded DRG](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/scenario_e.htm)
- [Details for the Core Services](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/corepolicyreference.htm)
