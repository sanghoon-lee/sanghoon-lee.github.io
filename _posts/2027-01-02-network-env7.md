
---
layout: post
title: "[토이프로젝트] VirtualBox를 활용한 DMZ와 Trust Zone 실습 환경 구축: (7) 단일 방화벽 기반의 라우팅 및 방화벽 정책 설정"
date: 2027-01-02
series: network-test-env
description: pfSense의 웹 기반 관리 인터페이스인 WebConfigurator의 접속 환경을 개선합니다. 단일 방화벽 기반의 네트워크 아키텍처에서 각 시스템의 라우팅 정보를 설정하고, 네트워크 영역 간 필요한 통신만 허용하도록 방화벽 정책을 적용합니다.
image: /assets/images/network.png
categories: 토이프로젝트
tags:
  - 네트워크
  - 보안
  - 아키텍처
---

지난 포스팅에서는 서비스 접근 경로와 방화벽 관리 경로를 분리하기 위해 별도의 **관리용 네트워크(Management Network)**를 구성하고, `pfSense`에서 제공하는 웹 기반 관리 인터페이스인 `WebConfigurator`에 접속할 수 있는 환경을 마련했습니다.

이제 **외부망**, **DMZ**, **Trust Zone**으로 분리된 네트워크 영역 간 통신을 제어하기 위한 설정을 진행할 차례입니다.

먼저 각 시스템의 라우팅 정보를 설정하여 서로 다른 네트워크 영역에 위치한 시스템 간 패킷이 전달될 경로를 구성하고, 이어서 **네트워크 영역 간 필요한 통신만 허용하고 나머지 통신은 차단하도록 방화벽 정책을 정의하고 적용**하겠습니다.

---

## 1. 방화벽 관리 환경 구성

현재 `WebConfigurator`는 `HTTP` 방식으로 동작하고 있습니다. 하지만 `HTTP`는 로그인 정보와 방화벽 설정 정보 등 중요한 데이터를 암호화하지 않고 전달하기 때문에 방화벽의 관리 인터페이스에 접근하는 방식으로는 적절하지 않습니다.

따라서 방화벽을 보다 안전하게 관리할 수 있도록 `HTTPS` 접속 환경을 구성하고, 불필요한 방화벽 정책을 정리하는 것부터 시작하겠습니다.

### 1.1. WebConfigurator 로그인

이제부터는 `pfSense` 콘솔이 아닌 `WebConfigurator`를 이용하여 방화벽 설정을 진행하려고 합니다. 그런데 `WebConfigurator`에 접속하면 로그인 화면이 나타납니다.

기본 관리자 계정 정보는 [Netgate Docs](https://docs.netgate.com/pfsense/en/latest/usermanager/defaults.html)에서 찾을 수 있었습니다.

| 구분 | 기본값 |
| --- | --- |
| Username | `admin` |
| Password | `pfsense` |

위의 Username과 Password를 입력하여 로그인하니 `pfSense`의 Setup Wizard가 나타났습니다. Setup Wizard를 이용하면 호스트 이름, DNS 서버, WAN 및 LAN 인터페이스, 관리자 비밀번호 등의 기본적인 설정을 단계적으로 진행할 수 있다고 합니다.

<img class="sub-image" src="/assets/images/pfsense-setup.png" alt="pfSense Setup Wizard">

하지만 이미 콘솔 메뉴를 이용하여 네트워크 인터페이스 할당과 IP 주소 설정을 완료했고, 이번 실습 환경에 필요한 설정은 직접 진행해 보고 싶었습니다.

그래서 화면 상단의 `pfSense` 로고를 클릭하여 Setup Wizard를 종료하고, Dashboard 화면으로 이동했습니다.

<img class="sub-image" src="/assets/images/pfsense-dashboard.png" alt="pfSense Dashboard">

### 1.2. WebConfigurator의 HTTPS 접속 환경 구성

이어서 상단 메뉴에서 `System` → `Advanced`를 선택했습니다. 그리고 `Admin Access` 탭에 있는 webConfigurator 설정 영역에서 다음과 같이 설정을 변경했습니다.

| 설정 항목 | 설정값 |
| --- | --- |
| Protocol | HTTPS (SSL/TLS) |
| SSL/TLS Certificate | GUI default |
| TCP Port | 443 |

하단의 Save 버튼을 클릭해서 변경된 설정을 저장하고, 개인 노트북의 웹 브라우저에서 다음 주소로 접속했습니다.

```text
https://192.168.57.2
```

`pfSense`에서 기본으로 제공하는 인증서(GUI default)는 <mark>자체 서명 인증서(Self-signed Certificate)</mark>입니다. 

자체 서명 인증서를 사용하더라도 `HTTPS`를 통한 데이터 암호화는 가능하지만, 웹 브라우저가 신뢰하는 인증기관(Certificate Authority, CA)에서 발급한 인증서가 아니기 때문에 인증서에 대한 보안 경고가 표시됩니다.

<div class="image-row">
  <figure>
    <img src="/assets/images/pfSense-warning1.png" alt="웹 브라우저에 대한 보안 경고 #1">
    <figcaption>웹 브라우저에 대한 보안 경고 #1</figcaption>
  </figure>

  <figure>
    <img src="/assets/images/pfSense-warning2.png" alt="웹 브라우저에 대한 보안 경고 #2">
    <figcaption>웹 브라우저에 대한 보안 경고 #2</figcaption>
  </figure>
</div>

직접 구축한 가상 방화벽에 접속하는 것이므로 인증서가 해당 방화벽의 인증서인지 확인한 후 계속 진행할 수 있습니다.

고급 버튼을 클릭하면 하단에 `192.168.57.2(안전하지 않음)(으)로 계속하기`라는 문구가 나타납니다. 해당 링크를 클릭하면 로그인 화면으로 이동할 수 있습니다.

다시 로그인한 후, 상단 메뉴에서 `Firewall` → `Rules`를 선택했습니다. 그리고 OPT2 인터페이스 탭을 선택해서 지난 포스팅에서 접속 문제를 해결하기 위해 임시로 추가했던 HTTP 통신 허용 정책을 삭제했습니다. 이어서 `Apply Changes` 버튼을 클릭하여 변경된 방화벽 정책을 적용했습니다.

<img class="sub-image" src="/assets/images/firewall-rules-opt2.png" alt="OPT2 방화벽 정책">

### 1.3. HTTP 차단 및 HTTPS 허용 여부 검증

관리용 네트워크에 적용한 방화벽 정책이 의도한 대로 동작하는지 확인하기 위해 개인 노트북의 Windows PowerShell에서 `Test-NetConnection` 명령을 실행했습니다.

정상적으로 정책이 적용되었다면 `TCP 80` 포트로의 연결은 실패하고, `TCP 443` 포트로의 연결은 성공해야 합니다.

우선 `HTTP` 접속에 사용하는 `TCP 80` 포트의 연결 가능 여부를 확인했습니다.

```powershell
Test-NetConnection 192.168.57.2 -Port 80
```

실행 결과는 다음과 같습니다.

```text
경고: TCP connect to (192.168.57.2 : 80) failed
경고: Ping to 192.168.57.2 failed with status: TimedOut


ComputerName           : 192.168.57.2
RemoteAddress          : 192.168.57.2
RemotePort             : 80
InterfaceAlias         : 이더넷 5
SourceAddress          : 192.168.57.1
PingSucceeded          : False
PingReplyDetails (RTT) : 0 ms
TcpTestSucceeded       : False
```

연결 실패를 알리는 경고 메시지가 표시되었으며, `TcpTestSucceeded`의 값도 `False`인 것을 확인할 수 있었습니다.

`HTTPS` 접속에 사용하는 `TCP 443` 포트의 연결 가능 여부도 확인했습니다.

```powershell
Test-NetConnection 192.168.57.2 -Port 443
```

실행 결과는 다음과 같습니다.

```text
ComputerName     : 192.168.57.2
RemoteAddress    : 192.168.57.2
RemotePort       : 443
InterfaceAlias   : 이더넷 5
SourceAddress    : 192.168.57.1
TcpTestSucceeded : True
```

이번에는 `TcpTestSucceeded`의 값이 `True`로 표시되어 `TCP 443` 포트로 정상적으로 연결할 수 있음을 확인했습니다.

검증 결과를 정리하면 다음과 같습니다.

| 프로토콜 | 목적지 포트 | 기대 결과 | 검증 결과 |
| --- | --- | --- | --- |
| HTTP | TCP 80 | 연결 실패 | 연결 실패 |
| HTTPS | TCP 443 | 연결 성공 | 연결 성공 |

관리용 네트워크에서의 TCP 연결 검증 결과는 설정한 방화벽 정책에서 기대했던 결과와 일치했습니다.

이로써 관리용 네트워크를 통해 개인 노트북에서 `WebConfigurator`에 접근하기 위한 `HTTPS` 통신만 허용하도록 접속 환경과 방화벽 정책이 정리되었습니다.


