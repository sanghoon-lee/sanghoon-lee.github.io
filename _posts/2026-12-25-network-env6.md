---
layout: post
title: "[토이프로젝트] VirtualBox를 활용한 DMZ와 Trust Zone 실습 환경 구축: (6) 단일 방화벽 기반의 라우팅 및 방화벽 정책 설정"
date: 2026-12-25
series: network-test-env
description: pfSense의 웹 기반 관리 인터페이스인 WebConfigurator에 접속할 수 있는 환경을 마련합니다. 단일 방화벽 기반의 네트워크 아키텍처에서 각 시스템의 라우팅 정보를 설정하고, 네트워크 영역 간 필요한 통신만 허용하도록 방화벽 정책을 적용합니다.
image: /assets/images/network.png
categories: 토이프로젝트
tags:
  - 네트워크
  - 보안
  - 아키텍처
---

지난 포스팅에서는 `pfSense`를 설치하고, 네트워크 인터페이스를 구성해 봤습니다. 이를 통해 **외부망**, **DMZ**, **Trust Zone**을 하나의 방화벽으로 연결하는 기본적인 네트워크 구조를 구현했습니다.

이제 서로 다른 네트워크 영역에 위치한 시스템 간 패킷이 전달될 경로를 설정하고, 방화벽을 통해 해당 통신의 허용 여부를 제어할 차례입니다. 

이번 포스팅에서는 `pfSense`에서 제공하는 웹 기반 관리 인터페이스인 `WebConfigurator`에 접속하는 방법을 알아보도록 하겠습니다. 이어서 각 시스템의 라우팅 정보를 설정하고, 네트워크 영역 간 필요한 통신만 허용하도록 방화벽 정책까지 적용해 볼 계획입니다.

---

## 1. WebConfigurator

`pfSense`는 콘솔 메뉴를 통해 네트워크 인터페이스 할당, IP 주소 설정 등의 기본적인 설정을 수행할 수 있습니다.

하지만 웹 기반 관리 인터페이스인 `WebConfigurator`를 이용하면 `pfSense`에서 제공하는 다양한 기능을 보다 편리하게 설정하고 관리할 수 있습니다.

---

### 1.1. WebConfigurator 접근 환경 검토

`pfSense`는 기본적으로 LAN 인터페이스를 통해 `WebConfigurator`에 접근할 수 있도록 허용하며, WAN 인터페이스를 통한 접근은 차단합니다. 

그렇지만 현재 구성된 네트워크 환경에서는 호스트인 개인 노트북이 외부망(WAN)에 연결되어 있습니다. 따라서 개인 노트북의 웹 브라우저에서 WAN 인터페이스의 IP 주소인 `192.168.56.2`를 이용하여 `WebConfigurator`에 접속하려고 하면 기본 방화벽 정책에 의해 접근이 차단됩니다.

```mermaid
flowchart TB
    HOST["개인 노트북<br/>192.168.56.1"]
    WAN["외부망 (WAN)<br/>192.168.56.0/24"]

    subgraph FW["ext-firewall (pfSense)"]
        I1["WAN<br/>192.168.56.2"]
        I2["OPT1<br/>192.168.10.1"]
        I3["LAN<br/>192.168.20.1"]
        GUI["WebConfigurator"]

        I1 -.->|"접근 차단"| GUI
        I3 -->|"기본 접근 허용"| GUI
    end

    DMZ["DMZ<br/>192.168.10.0/24"]
    TRUST["Trust Zone (TRUST)<br/>192.168.20.0/24"]

    HOST --- WAN
    WAN --- I1
    I2 --- DMZ
    I3 --- TRUST

    style I1 fill:#ffdddd,stroke:#cc3333,color:#333
```

방화벽 정책을 변경하여 WAN 인터페이스를 통한 `WebConfigurator` 접근을 허용할 수도 있습니다.

하지만 방화벽은 네트워크 영역 간 접근을 제어하는 중요한 보안 장비이므로 방화벽의 관리 인터페이스에 대한 접근 역시 엄격하게 제어할 필요가 있습니다.

그래서 외부 사용자의 서비스 접근 경로와 관리자의 방화벽 관리 경로를 분리하여 각각의 목적에 맞는 접근 제어 정책을 적용하려고 합니다.

이를 위해 별도의 <mark>관리용 네트워크(Management Network)</mark>를 구성했습니다.

---

### 1.2. 관리용 네트워크 구성

기존에 구성한 **외부망**, **DMZ**, **Trust Zone**은 그대로 유지하고, 방화벽 관리를 위한 네트워크를 추가했습니다.

관리용 네트워크에도 호스트인 개인 노트북이 직접 참여할 수 있어야 하므로 VirtualBox의 호스트 전용 어댑터(Host-only Adapter)를 사용했습니다. IP 주소 대역은 `192.168.57.0/24`로 정의했습니다.

| 네트워크 영역 | 네트워크 식별 이름 | 네트워크 연결 방식 | IP 주소 대역 |
| --- | --- | --- | --- |
| 외부망 | WAN | 호스트 전용 어댑터 | `192.168.56.0/24` |
| DMZ | DMZ | 내부 네트워크 | `192.168.10.0/24` |
| Trust Zone | TRUST | 내부 네트워크 | `192.168.20.0/24` |
| **Management** | **MGMT** | **호스트 전용 어댑터** | **192.168.57.0/24** |

**참고**

> 이번 포스팅 시리즈에서는 관리용 네트워크 영역을 `Management`로 표기하고, 해당 네트워크를 구분하기 위한 논리적인 식별 이름으로 `MGMT`를 사용하겠습니다.

#### 1.2.1. 호스트 전용 네트워크 설정

[(4) VM 생성 및 공통 네트워크 환경 구성](https://sanghoon-lee.github.io/2026/12/12/network-env4/#host-only-adapter)에서 외부망을 구성했던 것과 동일한 방법으로 새로운 호스트 전용 네트워크를 생성하고, 다음과 같이 설정했습니다.

* IP 주소: `192.168.57.1`
* 서브넷 마스크: `255.255.255.0`
* DHCP 서버: 비활성화

<img class="sub-image" src="/assets/images/new-hostonly-adapter.png" alt="새로운 호스트 전용 네트워크 생성">

이제 호스트에는 서로 다른 두 개의 호스트 전용 네트워크 인터페이스가 존재합니다.

| 구분 | IP 주소 | 용도 |
| --- | --- | --- |
| `VirtualBox Host-Only Ethernet Adapter`(기존) | `192.168.56.1/24` | 외부 사용자 역할 수행 |
| `VirtualBox Host-Only Ethernet Adapter #2` (추가) | `192.168.57.1/24` | 방화벽 관리자 역할 수행 |

**참고**

> 두 네트워크 모두 실제 인터넷에 연결하기 위한 네트워크는 아니므로 별도의 기본 게이트웨이는 설정하지 않았습니다.

#### 1.2.2. 방화벽 네트워크 인터페이스 추가

`ext-firewall`을 관리용 네트워크에 연결하기 위해 VM을 종료하고, 네트워크 설정에서 `Adapter 4`를 활성화했습니다. 그리고 앞서 생성한 관리용 호스트 전용 어댑터를 선택했습니다.

<img class="sub-image" src="/assets/images/ext-firewall-new-adapter.png" alt="ext-firewall의 네트워크 설정에서 Adapter 4를 활성화">

이어서 `ext-firewall`을 다시 시작하고, `pfSense` 콘솔에서 `1) Assign Interfaces`를 선택해서 추가된 네트워크 인터페이스에 OPT2 역할을 할당했습니다. 기존의 WAN, LAN, OPT1 인터페이스의 할당 관계는 그대로 유지했습니다.

그리고 `2) Set interface(s) IP address`를 선택해서 OPT2 인터페이스의 IP 주소를 `192.168.57.2/24`로 설정했습니다. OPT2 인터페이스도 다른 네트워크 인터페이스와 마찬가지로 고정 IP 주소를 사용하며, 별도의 업스트림 게이트웨이를 설정하거나 DHCP 서버를 활성화하지 않았습니다.

최종적으로 `ext-firewall`의 네트워크 인터페이스 구성은 아래와 같습니다.

| 가상 네트워크 어댑터 | 인식된 인터페이스 | pfSense 인터페이스 | 네트워크 영역 | IP 주소 |
| --- | --- | --- | --- | --- |
| Adapter 1 | em0 | WAN | 외부망 | `192.168.56.2/24` |
| Adapter 2 | em1 | OPT1 | DMZ | `192.168.10.1/24` |
| Adapter 3 | em2 | LAN | Trust Zone | `192.168.20.1/24` |
| Adapter 4 | em3 | OPT2 | Management | `192.168.57.2/24` |

관리용 네트워크까지 추가된 전체 네트워크 구성도는 다음과 같습니다.

```mermaid
flowchart TB
    subgraph HOST["개인 노트북"]
        OS["호스트 OS"]
        VNIC1["호스트 전용 어댑터<br/>192.168.56.1"]
        VNIC2["호스트 전용 어댑터<br/>192.168.57.1"]

        subgraph VBOX["VirtualBox"]
            WAN["외부망 (WAN)<br/>192.168.56.0/24"]
            MGMT["Management (MGMT)<br/>192.168.57.0/24"]

            subgraph FW["ext-firewall (pfSense)"]
                I1["WAN (em0)<br/>192.168.56.2"]
                I2["OPT1 (em1)<br/>192.168.10.1"]
                I3["LAN (em2)<br/>192.168.20.1"]
                I4["OPT2 (em3)<br/>192.168.57.2"]
            end

            DMZ["DMZ<br/>192.168.10.0/24"]
            TRUST["Trust Zone (TRUST)<br/>192.168.20.0/24"]

            RP["rp (Nginx)<br/>192.168.10.10"]
            WAS["was (Spring Boot)<br/>192.168.20.10"]

            WAN --- I1
            MGMT --- I4
            I2 --- DMZ
            I3 --- TRUST
            DMZ --- RP
            TRUST --- WAS
        end

        OS --- VNIC1
        OS --- VNIC2
        VNIC1 --- WAN
        VNIC2 --- MGMT
    end

    style VNIC2 fill:#e3f2fd,stroke:#1976d2,color:#333
    style MGMT fill:#e3f2fd,stroke:#1976d2,color:#333
    style I4 fill:#e3f2fd,stroke:#1976d2,color:#333
```

이로써 서비스 제공을 위한 네트워크와 방화벽 관리를 위한 네트워크를 분리했습니다.

**참고**

> 관리용 네트워크 인터페이스가 추가되어 방화벽에는 총 네 개의 네트워크 인터페이스가 존재하지만, 서비스 트래픽을 처리하는 외부망, DMZ, Trust Zone의 연결 구조는 변경하지 않았습니다. 

다만 관리용 네트워크를 추가했다고 해서 바로 `WebConfigurator`에 접근할 수 있는 것은 아닙니다. 관리용 네트워크를 통한 접근을 허용하도록 방화벽 정책을 추가해야 합니다.
