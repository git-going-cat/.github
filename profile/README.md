# ⌨️ Let's Git it!

> **"Git, 읽는 게 아니라 손으로 익힌다."**
> Let's Git it!은 실시간 타이핑 디펜스 게임을 통해 Git 명령어를 체득하는 학습 플랫폼입니다.

<div align="center">

[![Period](https://img.shields.io/badge/Period-2026.04.06%20~%2005.20-brightgreen)](https://github.com/)
[![Team](https://img.shields.io/badge/Team-BE%203%20%7C%20FE%203-blue)](https://github.com/)
[![Users](https://img.shields.io/badge/Total%20Users-524명-orange)](https://github.com/)
[![Status](https://img.shields.io/badge/Status-MVP%20완료-success)](https://github.com/)

</div>

---

## 🚀 프로젝트 개요

**Let's Git it!** 은 Git 명령어 학습의 고질적인 문제를 게임으로 해결합니다.

SSAFY 교육생 설문 결과, Git 협업 시 충돌 관리(61.3%), Merge·Rebase 차이 이해(48.4%), 명령어 암기(35.5%)가 주요 어려움으로 꼽혔습니다.

기존 도구는 **"이해"** 에 초점을 맞춥니다. Let's Git it!은 **반복 타이핑을 통한 근육 기억(Muscle Memory) 형성** 에 집중합니다.
읽고 이해하는 것과 손이 먼저 움직이는 것은 다릅니다.

### ✨ Key Features

| | 모드 | 설명 |
| :---: | :--- | :--- |
| 🎮 | **싱글 모드** | Easy / Normal / Hard 3단계 난이도로 Git 명령어 타이핑을 훈련합니다. 게임 종료 후 최종 브랜치 그래프를 시각화해 형상 관리 결과를 확인합니다. |
| ⚔️ | **경쟁 모드 — 기여도 뺏기** | 2~4인이 명령어를 선점해 기여도를 경쟁적으로 획득합니다. `성공 커밋 수 / 전체 커밋 수` 기준으로 실시간 기여도를 산출하며 1등에게는 컴퓨터 탈출 엔딩을 제공합니다. |
| ⏱️ | **경쟁 모드 — 타임어택** | 제한 시간 내 메인 브랜치에 더 많은 커밋을 Push한 쪽이 승리합니다. Conflict 공격·방어 미니게임으로 전략적 요소가 추가됩니다. |
| 🤝 | **협력 모드** | 4인 팀이 암기 → 분배 → 순서 수행 3단계를 반복해 목표 브랜치 형상을 완성합니다. 완성 시간 기준으로 랭킹을 적용합니다. |
| 📖 | **도감** | 게임 중 획득한 Git 명령어와 옵션 설명을 도감 형태로 기록합니다. 평소 접하기 어려운 명령어도 게임을 통해 자연스럽게 노출됩니다. |
| 🤖 | **AI 시나리오 — 고양이 탐정** | AI를 활용한 스토리 기반 Git 명령어 학습 모드입니다. 고양이 캐릭터가 등장하는 시나리오를 따라가며 명령어를 맥락 속에서 익힙니다. |

---

## 🛠️ Tech Stack

### Backend
<img src="https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"> <img src="https://img.shields.io/badge/Spring%20Boot-3.5.13-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"> <img src="https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"> <img src="https://img.shields.io/badge/JPA%20%2F%20Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white"> <img src="https://img.shields.io/badge/QueryDSL-0769AD?style=for-the-badge"> <img src="https://img.shields.io/badge/WebSocket-STOMP-010101?style=for-the-badge"> <img src="https://img.shields.io/badge/Swagger-SpringDoc-85EA2D?style=for-the-badge&logo=swagger&logoColor=black">

### Frontend
<img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge&logo=typescript&logoColor=white"> <img src="https://img.shields.io/badge/Phaser-4-8CC500?style=for-the-badge"> <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"> <img src="https://img.shields.io/badge/Zustand-433E38?style=for-the-badge"> <img src="https://img.shields.io/badge/Jotai-000000?style=for-the-badge"> <img src="https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white"> <img src="https://img.shields.io/badge/TanStack%20Router-FF4154?style=for-the-badge"> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"> <img src="https://img.shields.io/badge/STOMP.js-WebSocket-010101?style=for-the-badge"> <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white"> <img src="https://img.shields.io/badge/React%20Hook%20Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white"> <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge"> <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white">

### Database & Cache
<img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white"> <img src="https://img.shields.io/badge/Redisson-분산락-DC382D?style=for-the-badge&logo=redis&logoColor=white">

### Monitoring
<img src="https://img.shields.io/badge/Spring%20Actuator-6DB33F?style=for-the-badge&logo=spring&logoColor=white"> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"> <img src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white">

---

## 📐 기술 선택 근거

### Backend

| 분류 | 기술 | 선택 이유 |
| :--- | :--- | :--- |
| Language | Java 17 | LTS 버전으로 안정성을 확보하면서 Record / Stream 등 최신 문법을 활용합니다 |
| Framework | Spring Boot 3.5.13 | Java 백엔드의 사실상 표준으로 빠른 초기 설정과 넓은 생태계를 활용합니다 |
| ORM | JPA / Hibernate | 객체 중심으로 DB에 접근해 반복적인 쿼리 작성을 줄였습니다 |
| Query | QueryDSL | 동적 쿼리를 문자열 없이 타입 안전하게 작성하기 위해 도입했습니다 |
| 인증 | Spring Security + JWT | 세션 없이 토큰만으로 인증 상태를 유지하는 Stateless 구조를 채택했습니다 |
| 실시간 | WebSocket + STOMP | FE와 동일한 프로토콜로 대기실 이벤트와 게임 중 실시간 입력을 처리합니다 |
| 동시성 제어 | Redisson | 한정된 개발 일정 안에서 락 구현의 복잡도를 라이브러리에 맡기고 게임 로직 개발에 집중했습니다 |
| 문서화 | Swagger (SpringDoc) | API 명세를 코드와 함께 자동으로 생성해 FE와의 협업 비용을 줄였습니다 |

### Frontend

| 분류 | 기술 | 선택 이유 |
| :--- | :--- | :--- |
| Framework | React 19 + TypeScript 6 | 프로젝트의 기반이 되는 스택으로 `strict: true` 설정으로 타입 안정성을 높였습니다 |
| 게임 엔진 | Phaser 4 | 명령어 오브젝트 물리 처리, 브랜치 그래프 렌더링, Conflict 미니게임 등 캔버스 기반 게임 로직을 전담합니다. React는 UI 레이어만 담당하도록 역할을 명확히 나눴습니다 |
| Build Tool | Vite | HMR이 빠르고 Phaser 4와의 번들링 호환이 좋습니다. TypeScript 설정 부담도 적어 선택했습니다 |
| 전역 상태 | Zustand | 유저 정보, 방 코드처럼 자주 바뀌지 않는 메타데이터를 가볍게 관리합니다 |
| 인게임 상태 | Jotai | 점수, 콤보처럼 매 프레임 바뀌는 상태를 atom 단위로 분리해 불필요한 리렌더링을 막습니다 |
| 데이터 페칭 | TanStack Query | 랭킹, 도감 등 서버 데이터의 캐싱과 동기화를 선언적으로 처리합니다 |
| 라우팅 | TanStack Router | 파일 기반 라우팅과 TypeScript 타입 추론을 함께 쓸 수 있어 선택했습니다 |
| 스타일링 | Tailwind CSS | 로비, 대기실, 랭킹처럼 정적인 UI 페이지를 빠르게 구성하는 데 사용합니다 |
| 실시간 통신 | WebSocket + STOMP.js | Spring Boot STOMP 브로커와 연동해 명령어 선점, Conflict 공격/방어, 협력 모드 순서 동기화를 처리합니다 |
| HTTP | Axios | 인터셉터로 JWT를 자동 주입하고 공통 에러를 한 곳에서 처리합니다 |
| 폼 관리 | React Hook Form | 비제어 컴포넌트 방식으로 입력 이벤트마다 발생하는 리렌더링을 차단합니다 |
| 데이터 검증 | Zod | WebSocket으로 들어오는 실시간 패킷의 런타임 타입을 검사하고 React Hook Form의 폼 스키마도 함께 씁니다 |
| 테스트 | Vitest | Vite 환경에 최적화되어 있고 TypeScript와 ESM을 별도 설정 없이 바로 씁니다 |

---

## 🗄️ Redis 인스턴스 구성

게임 도메인 특성에 맞게 Redis 인스턴스를 3개로 분리하여 운영합니다.

| 인스턴스 | 포트 | 용도 |
| :--- | :---: | :--- |
| `redis-auth` | 6379 | RefreshToken, 이메일 인증 코드 |
| `redis-game` | 6380 | 방 정보, 게임 세션, 채팅, 분산락(Redisson) |
| `redis-ranking` | 6381 | 모드별 주차 랭킹 (Sorted Set) |

---

## 📊 배포 성과

### 1차 배포 `2026.05.08 ~ 05.20`
- **참여자 259명** | 배포 모드: 싱글 (Easy, Normal)

| 모드 | 플레이 수 |
| :--- | :---: |
| Easy | 307회 |
| Normal | 159회 |

### 2차 배포 `2026.05.21 ~ 05.31`
- **참여자 302명** | 배포 모드: 싱글 Hard + 고양이 탐정 + 기여도 뺏기 + 타임어택

| 모드 | 플레이 수 |
| :--- | :---: |
| Easy | 257회 |
| Normal | 107회 |
| Hard | 162회 |

### 🏁 전체 기간 합산

<div align="center">

### 총 **524명** 참여

</div>

---

## 👥 Team

<table>
  <thead>
    <tr>
      <th align="center">Backend / Infra</th>
      <th align="center">Backend</th>
      <th align="center">Backend</th>
      <th align="center">Frontend</th>
      <th align="center">Frontend</th>
      <th align="center">Frontend</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <a href="https://github.com/dobby0628">
          <img src="https://github.com/dobby0628.png" width="80px" style="border-radius:50%"/><br/>
          <sub><b>조수진</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/hy5sun">
          <img src="https://github.com/hy5sun.png" width="80px" style="border-radius:50%"/><br/>
          <sub><b>김효선</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/pyy2114">
          <img src="https://github.com/pyy2114.png" width="80px" style="border-radius:50%"/><br/>
          <sub><b>박윤영</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/Sy3058">
          <img src="https://github.com/Sy3058.png" width="80px" style="border-radius:50%"/><br/>
          <sub><b>안수연</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/yujoeng">
          <img src="https://github.com/yujoeng.png" width="80px" style="border-radius:50%"/><br/>
          <sub><b>이유정</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/jeoneunjin">
          <img src="https://github.com/jeoneunjin.png" width="80px" style="border-radius:50%"/><br/>
          <sub><b>전은진</b></sub>
        </a>
      </td>
    </tr>
  </tbody>
</table>

---

<div align="center">
  <sub>Designed with ⌨️ by Let's Git it! Team</sub>
</div>
