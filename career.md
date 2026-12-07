---
layout: page
title: 👤 Career
mermaid: true
permalink: /career/
description: 스마트카드, 시스템 통합(SI), 스마트팩토리,
  금융·통신 기반 디지털 서비스 산업을 경험하며
  기술적 전문성과 개발 리더로서의 역할을 확장해 온
  개발자의 경력을 소개합니다.
---

<link rel="stylesheet" href="{{ '/assets/css/career.css' | relative_url }}">

## Career Overview

<p>
2002년 개발자로 경력을 시작하여 스마트카드, 시스템 통합(SI), 스마트팩토리, 금융·통신 기반 디지털 서비스 등 다양한 산업 분야를 경험해 왔습니다.
</p>

<div class="career-summary">
  <div class="career-summary-item">
    <strong>24+</strong>
    <span>Years of Experience</span>
  </div>
  <div class="career-summary-item">
    <strong>4</strong>
    <span>Companies</span>
  </div>
  <div class="career-summary-item">
    <strong>4</strong>
    <span>Industries</span>
  </div>
</div>

---

## Career Journey

다양한 산업 분야를 경험하면서 임베디드 소프트웨어와 보안 기술을 시작으로 정보시스템 구축 및 통합, 산업용 IoT, 데이터 분석 및 시각화, 대규모 트래픽 처리와 서비스 아키텍처 개선까지 기술 영역을 확장해 왔습니다.

이와 함께 개발조직 관리, 공동창업, 기술연구소 운영 등 개발자로서의 역할과 책임의 범위도 확장해 왔습니다.

```mermaid
flowchart TD
    subgraph S1["2002 ~ 2019 | 한솔시큐어"]
        A1["임베디드 소프트웨어"]
        A2["보안 기술"]
        A3["소규모 개발조직 관리"]
    end

    subgraph S2["2019 ~ 2020 | 모비코어"]
        B1["고객사 정보시스템<br/>구축 및 통합"]
        B2["공동창업 및 사업관리"]
    end

    subgraph S3["2020 ~ 2024 | 에어릭스"]
        C1["산업용 IoT"]
        C2["데이터 분석 및 시각화"]
        C3["기술연구소 운영 및<br/>정부 R&D 과제 주관"]
    end

    subgraph S4["2024 ~ 현재 | 브이피"]
        D1["대규모 트래픽 처리"]
        D2["서비스 아키텍처 개선"]
        D3["개발 조직 관리 및 기술 리딩"]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B2

    B1 --> C1
    B1 --> C2
    B2 --> C3

    C1 --> D1
    C2 --> D1
    C2 --> D2
    C3 --> D3

    classDef tech fill:#3b82f61a,stroke:#3b82f6;
    classDef role fill:#0d94881a,stroke:#0d9488;

    class A1,A2,B1,C1,C2,D1,D2 tech;
    class A3,B2,C3,D3 role;
```

---

## Work Experience

<div class="career-timeline">

  <!-- 브이피 -->
  <section class="career-item current">

    <div class="career-header">
      <h3>(주)브이피</h3>
      <span class="career-status">Present</span>
    </div>

    <div class="career-position">개발팀장</div>

    <div class="career-period">2024.07 – 현재</div>

    <div class="career-company">
      KT 금융계열사 · 비상장
    </div>

    <p class="career-business">
        금융·통신 기반 디지털 서비스
    </p>

  </section>

  <!-- 에어릭스 -->
  <section class="career-item">

    <div class="career-header">
      <h3>(주)에어릭스</h3>
    </div>

    <div class="career-position">
      개발팀장 / 스마트팩토리 기술연구소장 (겸직)
    </div>

    <div class="career-period">2020.08 – 2024.07</div>

    <div class="career-company">
      포스코 협력사 · 비상장
    </div>

    <p class="career-business">
      기체여과기 제조 및 설비보전, 스마트팩토리
    </p>

  </section>

  <!-- 모비코어 -->
  <section class="career-item">

    <div class="career-header">
      <h3>모비코어(주)</h3>
    </div>

    <div class="career-position">공동창업자</div>

    <div class="career-period">2019.02 – 2020.07</div>

    <div class="career-company">
      스타트업 · 비상장
    </div>

    <p class="career-business">
      시스템 통합(SI)
    </p>

  </section>

  <!-- 한솔시큐어 -->
  <section class="career-item">

    <div class="career-header">
      <h3>한솔시큐어(주)</h3>
    </div>

    <div class="career-position">개발팀장</div>

    <div class="career-period">2002.01 – 2019.02</div>

    <div class="career-company">
      한솔그룹 IT계열사 · 코스닥 상장
    </div>

    <p class="career-business">
      스마트카드(USIM카드 및 금융IC카드)
    </p>

  </section>

</div>


<!-- 관련 포스팅 작성 후 링크 추가 -->
<!--
- 개발자로서의 성장과 위기
- 스마트팩토리 산업에서의 4년
- 개발팀장에게 요구되는 역량
-->