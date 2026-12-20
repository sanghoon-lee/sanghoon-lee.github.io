---
layout: post
title: "[토이프로젝트] VirtualBox를 활용한 DMZ와 Trust Zone 실습 환경 구축: (5) pfSense 설치 및 네트워크 인터페이스 구성"
date: 2026-12-20
series: network-test-env
description: 가상 방화벽을 구축하기 위해 pfSense를 설치합니다. 단일 방화벽 기반의 네트워크 아키텍처를 구현하기 위해 외부망, DMZ, Trust Zone에 연결되는 방화벽의 네트워크 인터페이스를 구성합니다.
image: /assets/images/network.png
categories: 토이프로젝트
tags:
  - 네트워크
  - 보안
  - 아키텍처
---

지난 포스팅에서는 가상 네트워크 실습 환경에 필요한 VM을 생성하고, **외부망**, **DMZ**, **Trust Zone**을 서로 독립적인 네트워크 영역으로 구성했습니다.

이제 분리된 네트워크 영역 간 라우팅 및 접근 제어를 수행할 가상 방화벽을 구축할 차례입니다.

이번 포스팅에서는 `ext-firewall`에 `pfSense`를 설치하고, **단일 방화벽 기반의 네트워크 아키텍처를 구현하기 위해 세 개의 네트워크 영역에 연결되는 방화벽의 네트워크 인터페이스를 구성하겠습니다.**

---

## 1. pfSense 설치

`pfSense`는 FreeBSD를 기반으로 라우팅 및 방화벽 기능을 제공하는 네트워크 보안 솔루션입니다. 즉, **기존 운영체제에 추가로 설치하는 애플리케이션이 아니라 독립적인 운영체제 형태로 설치**해야 합니다.

이러한 사실을 모르고 지난 포스팅에서 생성한 모든 VM에 Ubuntu Linux를 설치했습니다. `pfSense`도 `Nginx`처럼 Linux 운영체제에 설치하여 사용하는 소프트웨어라고 생각했는데 그게 아니었습니다.

결국 `ext-firewall`에 설치했던 Ubuntu Linux 대신 `pfSense`를 새로 설치해야 했습니다.

다행히 기존에 생성한 VM을 삭제하고 다시 생성할 필요는 없습니다. 기존 VM의 가상 디스크에 `pfSense`를 새로 설치하면 되기 때문입니다. 다만 설치 과정에서 가상 디스크를 초기화하므로 기존에 설치했던 Ubuntu Linux와 저장된 데이터는 모두 삭제됩니다.

---

### 1.1. 설치 이미지 다운로드

`pfSense`를 설치하기 위한 Netgate Installer 이미지는 Netgate Store에서 다운로드할 수 있습니다.

**다운로드 사이트**

> https://shop.netgate.com/products/netgate-installer

설치 대상과 설치 방식에 따라 다음과 같은 설치 이미지가 제공됩니다.

| 설치 이미지 | 용도 |
| --- | --- |
| AMD64 Memstick USB | x86-64 기반 시스템에 USB를 이용하여 설치 |
| AMD64 ISO | x86-64 기반 시스템에 물리적 또는 가상 광학 드라이브를 이용하여 설치 |
| AARCH64 Memstick ARM | ARM 기반의 일부 Netgate 장비에 설치 |

`VirtualBox`의 VM에 설치할 것이므로 **AMD64 ISO** 이미지를 선택하면 됩니다.

설치 이미지를 선택하면 하단에 `ADD TO CART` 버튼이 활성화되는데, 해당 버튼을 클릭하면 SHOPPING CART 페이지로 이동합니다.

<div class="image-row">
  <figure>
    <img src="/assets/images/netgate-installer.jpg" alt="pfSense 설치 이미지 선택">
    <figcaption>설치 이미지 선택</figcaption>
  </figure>

  <figure>
    <img src="/assets/images/netgate-shoppingcart.jpg" alt="Shopping Cart에 담긴 pfSense 설치 이미지">
    <figcaption>Shopping Cart에 담긴 설치 이미지</figcaption>
  </figure>
</div>

상품을 구매하는 것과 동일한 절차를 거치기 때문에 유료 상품으로 착각할 수 있지만, SHOPPING CART 페이지에서 결제 금액이 `$0.00`으로 표시되는 것을 확인할 수 있습니다.

설치 이미지를 다운로드하려고 하니 Netgate Store의 계정이 필요했습니다. 계정을 생성하고 로그인한 후 주문 절차를 진행하는 과정에서 주소와 전화번호까지 입력해야 했습니다. 

조금 번거롭기는 했지만 별도의 비용 없이 설치 이미지를 다운로드할 수 있었습니다.

참고로 `pfSense`는 무료 오픈소스 버전인 `pfSense CE(Community Edition)`와 Netgate에서 제공하는 상용 버전인 `pfSense Plus`로 구분됩니다.

이번 토이 프로젝트에서 필요한 라우팅 및 방화벽 기능은 무료 버전에서도 지원하므로 `pfSense CE`를 사용하겠습니다.

다운로드한 파일은 gzip으로 압축되어 있으므로 압축을 해제하여 ISO 이미지 파일을 준비합니다.

### 1.2. VM 설정

Netgate Installer는 설치에 필요한 패키지를 인터넷을 통해 다운로드하는 방식이므로 설치 과정에서 외부 네트워크에 접근할 수 있어야 합니다.

따라서 `pfSense`를 설치할 `ext-firewall`의 가상 네트워크 어댑터를 임시로 NAT 방식으로 설정했습니다.

<img class="sub-image" src="/assets/images/ext-firewall-nat.png" alt="ext-firewall의 네트워크 어댑터를 임시로 NAT로 설정">

설치가 완료되면 `ext-firewall`이 앞서 구성한 세 개의 네트워크 영역에 연결되도록 가상 네트워크 어댑터 설정을 변경할 예정입니다.

이어서 다운로드한 ISO 이미지 파일을 `ext-firewall`의 가상 광학 드라이브에 연결했습니다.

<img class="sub-image" src="/assets/images/ext-firewall-iso.png" alt="ext-firewall의 가상 광학 드라이브에 ISO 이미지 연결">

기존에 Ubuntu Linux가 설치되어 있으므로 VM을 시작할 때 가상 디스크가 아닌 가상 광학 드라이브를 통해 부팅해야 합니다.

필요한 경우 `VirtualBox`의 `설정(Settings)` → `시스템(System)` 메뉴에서 광학 드라이브가 가상 디스크보다 우선적으로 부팅되도록 부팅 순서를 변경합니다.

### 1.3. pfSense 설치

앞서 설정한 `ext-firewall` VM을 시작하면 Netgate Installer가 실행됩니다.

설치 과정은 다음과 같습니다.

1. 라이선스 내용을 확인하고 동의합니다.
2. 설치 메뉴에서 `Install`을 선택합니다.
3. WAN 인터페이스를 지정하고 IP 주소 할당 방식으로 DHCP를 선택합니다.
4. 설치 과정에서는 LAN 인터페이스가 필요하지 않으므로 `None`을 선택합니다.
5. 네트워크 설정을 확인하고 설치를 진행합니다.
6. 설치할 제품으로 `Install CE`를 선택합니다.
7. 파일 시스템과 파티션 방식을 선택합니다.
8. pfSense를 설치할 가상 디스크를 선택합니다.
9. 디스크 초기화에 대한 안내를 확인하고 설치를 진행합니다.
10. 설치할 안정 버전(Stable Version)을 선택합니다.

설치 과정에서 파일 시스템과 파티션 방식 등을 선택하게 되는데, 별도로 변경하지 않고 기본값을 사용했습니다. 가상 디스크에 `pfSense`를 설치하면서 필요한 데이터는 인터넷을 통해 다운로드됩니다.

<div class="image-row">
  <figure>
    <img src="/assets/images/netgate-installer1.png" alt="pfSense 설치 화면 #1">
    <figcaption>pfSense 설치 화면 #1</figcaption>
  </figure>

  <figure>
    <img src="/assets/images/netgate-installer2.png" alt="pfSense 설치 화면 #2">
    <figcaption>pfSense 설치 화면 #2</figcaption>
  </figure>
</div>

설치가 완료되면 VM을 종료하고, 가상 광학 드라이브에서 설치용 ISO 이미지 파일을 제거합니다.

이로써 `ext-firewall`에 `pfSense`를 설치하는 작업은 완료되었습니다.

---

## 2. 네트워크 인터페이스 구성

`ext-firewall`을 재시작하여 `pfSense`가 정상적으로 실행되는지 확인했습니다.

`pfSense`가 실행되면 아래 화면과 같이 번호를 입력하여 원하는 기능을 선택할 수 있는 콘솔 메뉴(Console Menu)가 표시됩니다.

<img class="sub-image" src="/assets/images/pfsense-start.png" alt="pfSense 콘솔 화면">

`pfSense`는 콘솔을 통해 네트워크 인터페이스 할당, IP 주소 설정 등의 기본적인 설정을 수행할 수 있습니다. 또한 웹 브라우저를 통해 접속할 수 있는 WebConfigurator라는 웹 기반 관리 인터페이스도 제공합니다.

**참고**

> 콘솔 메뉴에 있는 `11) Restart GUI`는 그래픽 사용자 인터페이스로 전환하는 기능이 아니라, WebConfigurator를 제공하는 웹 서버를 재시작하는 기능입니다.

`pfSense`가 정상적으로 실행되는 것을 확인한 후 콘솔 메뉴에서 `6) Halt system`을 선택하여 `ext-firewall`을 종료했습니다.

단일 방화벽 기반의 네트워크 아키텍처를 구현하기 위해서는 `ext-firewall`을 세 개의 네트워크 영역에 연결해야 하므로 설치 과정에서 임시로 사용했던 가상 네트워크 어댑터의 설정을 변경해야 합니다.

---

### 2.1. 가상 네트워크 어댑터 설정

하나의 방화벽으로 **외부망**, **DMZ**, **Trust Zone** 사이의 라우팅 및 접근 제어를 수행하려면 각 네트워크 영역에 연결되는 세 개의 네트워크 인터페이스가 필요합니다.

이를 위해 `ext-firewall`의 가상 네트워크 어댑터와 `pfSense`의 네트워크 인터페이스를 다음과 같이 구성할 예정입니다.

| 가상 네트워크 어댑터 | 연결 방식 | 네트워크 영역 | pfSense 인터페이스	| IP 주소 |
| --- | --- | --- | --- | --- | --- |
| Adapter 1 | 호스트 전용 어댑터 | 외부망 | WAN	| 192.168.56.2/24 |
| Adapter 2	| 내부 네트워크	| DMZ | OPT1 | 192.168.10.1/24 |
| Adapter 3	| 내부 네트워크	| Trust Zone | LAN | 192.168.20.1/24 |

**참고**

> Adapter 2와 Adapter 3의 내부 네트워크 이름을 `DMZ`와 `TRUST`로 입력했습니다.

`pfSense`에서는 네트워크 인터페이스를 기본적으로 다음과 같이 구분합니다.

- **WAN(Wide Area Network)**: 외부 네트워크에 연결되는 인터페이스
- **LAN(Local Area Network)**: 내부 네트워크에 연결되는 인터페이스
- **OPT(Optional)**: WAN과 LAN 이외에 추가로 사용하는 인터페이스

설정이 완료되면 `ext-firewall`은 세 개의 가상 네트워크 어댑터를 통해 서로 다른 네트워크 영역에 연결될 것입니다.

```mermaid
flowchart TB
    subgraph FW["ext-firewall (pfSense)"]
        A1["Adapter 1"]
        A2["Adapter 2"]
        A3["Adapter 3"]
    end

    WAN["외부망 (WAN)<br/>192.168.56.0/24"]
    DMZ["DMZ<br/>192.168.10.0/24"]
    TRUST["Trust Zone<br/>192.168.20.0/24"]

    A1 --- WAN
    A2 --- DMZ
    A3 --- TRUST
```

### 2.2. 네트워크 인터페이스 할당

가상 네트워크 어댑터 설정을 완료한 후, `ext-firewall`을 다시 시작합니다.

`pfSense`는 시스템이 시작되는 과정에서 사용 가능한 네트워크 인터페이스를 인식합니다. 이렇게 인식된 네트워크 인터페이스에 WAN, LAN, OPT1과 같은 역할을 할당해야 합니다.

콘솔 메뉴에서 `1) Assign Interfaces`를 선택하면 현재 시스템에서 인식하고 있는 네트워크 인터페이스의 목록과 각 인터페이스의 MAC 주소를 확인할 수 있습니다.

<img class="sub-image" src="/assets/images/assign-interface1.png" alt="Assign Interfaces 선택 결과">

`ext-firewall`에 구성한 세 개의 가상 네트워크 어댑터는 `pfSense`에서 각각 `em0`, `em1`, `em2`라는 이름의 네트워크 인터페이스로 인식되었습니다.

| 가상 네트워크 어댑터 | 인식된 인터페이스 | 할당할 역할 | 네트워크 영역 |
| --- | --- | --- | --- |
| Adapter 1 | `em0` | WAN | 외부망 |
| Adapter 2 | `em1` | OPT1 | DMZ |
| Adapter 3 | `em2` | LAN | Trust Zone |

네트워크 인터페이스의 이름은 가상 네트워크 어댑터의 종류에 따라 달라질 수 있습니다. 각 어댑터의 MAC 주소를 비교하면 어떤 네트워크 인터페이스에 대응하는지 확인할 수 있습니다.

이어서 아래와 같이 네트워크 인터페이스를 할당하는 과정이 진행됩니다.

1. VLAN 설정 여부를 묻는 질문에 `n`을 입력합니다. 이번 실습 환경에서는 VLAN을 사용하지 않습니다.
2. WAN 인터페이스로 `em0`을 입력합니다.
3. LAN 인터페이스로 `em2`를 입력합니다.
4. Optional 인터페이스로 `em1`을 입력합니다.
5. 인터페이스 할당 내역을 확인하고 `y`를 입력하여 설정을 적용합니다.

```mermaid
flowchart TB
    subgraph FW["ext-firewall (pfSense)"]
        I1["WAN (em0)"]
        I2["OPT1 (em1)"]
        I3["LAN (em2)"]
    end

    WAN["외부망 (WAN)<br/>192.168.56.0/24"]
    DMZ["DMZ<br/>192.168.10.0/24"]
    TRUST["Trust Zone (TRUST)<br/>192.168.20.0/24"]

    I1 --- WAN
    I2 --- DMZ
    I3 --- TRUST
```

### 2.3. IP 주소 설정

네트워크 인터페이스 할당을 완료한 후, 콘솔 화면에서 WAN 인터페이스에는 DHCP를 통해 다음과 같이 IP 주소가 할당되어 있었습니다.

```text
WAN (wan) -> em0 -> v4/DHCP4: 192.168.56.104/24
```

확인해 보니 지난 포스팅에서 비활성화하기로 했던 호스트 전용 네트워크의 DHCP 서버가 활성화된 상태였습니다. 또한 `pfSense` 설치 과정에서 WAN 인터페이스의 IP 주소 할당 방식을 DHCP로 설정했기 때문에 IP 주소가 자동으로 할당된 것이었습니다.

하지만 각 시스템의 IP 주소를 기반으로 라우팅 정보와 방화벽 정책을 설정할 예정이므로 사전에 정의한 고정 IP 주소를 사용하기로 했습니다.

그래서 `VirtualBox`에서 호스트 전용 네트워크의 DHCP 서버를 비활성화했습니다. 

이어서 `pfSense` 콘솔에서 `2) Set interface(s) IP address`를 선택하고, WAN 인터페이스의 IP 주소 할당 방식을 DHCP에서 고정 IP 주소 방식으로 변경했습니다. 

IP 주소는 `192.168.56.2`, 서브넷 비트 수(Subnet bit count)는 `24`로 설정했습니다.

콘솔 화면에서 정상적으로 IP 주소가 변경된 것을 확인할 수 있었습니다.

```text
WAN (wan) -> em0 -> v4: 192.168.56.2/24
```

이어서 동일한 방법으로 OPT1과 LAN 인터페이스에도 각각 고정 IP 주소를 할당했습니다.

각 네트워크 인터페이스의 IP 주소 설정 결과는 다음과 같습니다.

| pfSense 인터페이스 | 네트워크 영역 | IP 주소 | 서브넷 마스크 |
| --- | --- | --- | --- |
| WAN |	외부망	| 192.168.56.2 | 255.255.255.0 |
| OPT1 | DMZ | 192.168.10.1	| 255.255.255.0 |
| LAN |	Trust Zone | 192.168.20.1 | 255.255.255.0 |

이번 실습 환경은 실제 인터넷과 분리된 환경이므로 WAN 인터페이스에 별도의 업스트림 게이트웨이(Upstream Gateway)를 설정하지 않았습니다. 또한 각 VM에서 고정 IP 주소를 사용하므로 `pfSense`의 DHCP 서버도 활성화하지 않았습니다.

각 네트워크 인터페이스의 IP 주소 설정을 완료하면 다음과 같은 네트워크 환경이 구성됩니다.

```mermaid
flowchart TB
    subgraph HOST["개인 노트북"]
        OS["호스트 OS"]
        VNIC["호스트 전용 어댑터<br/>192.168.56.1"]

        subgraph VBOX["VirtualBox"]
            WAN["외부망 (WAN)<br/>192.168.56.0/24"]

            subgraph FW["ext-firewall (pfSense)"]
                I1["WAN (em0)<br/>192.168.56.2"]
                I2["OPT1 (em1)<br/>192.168.10.1"]
                I3["LAN (em2)<br/>192.168.20.1"]
            end

            DMZ["DMZ<br/>192.168.10.0/24"]
            TRUST["Trust Zone (TRUST)<br/>192.168.20.0/24"]

            RP["rp (Nginx)<br/>192.168.10.10"]
            WAS["was (Spring Boot)<br/>192.168.20.10"]

            WAN --- I1
            I2 --- DMZ
            I3 --- TRUST
            DMZ --- RP
            TRUST --- WAS
        end

        OS --- VNIC
        VNIC --- WAN
    end
```

이로써 하나의 방화벽에 세 개의 네트워크 인터페이스를 구성하여 **외부망**, **DMZ**, **Trust Zone**을 연결하는 Three-legged Firewall 구조를 구현했습니다.

다만 방화벽을 통해 각 네트워크 영역을 연결했다고 해서 영역 간 통신이 의도한 대로 이루어지는 것은 아닙니다. 각 시스템의 라우팅 정보와 방화벽의 접근 제어 정책을 추가로 설정해야 합니다.

---

## 3. 다음 포스팅

다음 포스팅에서는 `pfSense`에서 제공하는 웹 기반 관리 인터페이스인 WebConfigurator에 접속할 수 있는 환경을 마련하겠습니다.

이어서 각 시스템의 라우팅 정보와 방화벽 정책을 설정하여 네트워크 영역 간 통신을 제어할 수 있도록 하겠습니다.


