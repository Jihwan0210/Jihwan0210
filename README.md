<div align="center">

# 유지환

**기술 선택에 근거를 남기는 백엔드 개발자**

문제가 생기면 증상을 덮기 전에 영향 범위부터 확인하고, 무엇이 실패했고 무엇이 정상인지 나눈 뒤에 고칩니다.<br/>
기술을 고를 때는 지금의 구조로 해결되는지를 먼저 보고, 후보가 여럿이면 직접 측정해 비교한 뒤 고른 이유와 포기한 것을 함께 남깁니다.

<br/>

<a href="https://jihwan0210.github.io">
  <img src="https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=githubpages&logoColor=white">
</a>
<a href="https://www.notion.so/42414da7618981a89395f490e3e3aa2d">
  <img src="https://img.shields.io/badge/설계%20문서-000000?style=for-the-badge&logo=notion&logoColor=white">
</a>
<a href="mailto:mijisoo97@naver.com">
  <img src="https://img.shields.io/badge/Email-03C75A?style=for-the-badge&logo=naver&logoColor=white">
</a>

</div>

<br/>

## 이렇게 일합니다

**후보를 같은 조건에서 측정한 뒤 고릅니다**
> PotatoChip에서 동시 주문 시 재고보다 많은 주문이 성립했습니다. 낙관적 락·비관적 락·조건부 UPDATE 세 방식을 같은 부하(2,000건·스레드 50개)로 비교해 초과 판매 1,722건 → 0건, 처리량이 가장 높은 조건부 UPDATE를 택했습니다.

**비용을 제약 조건으로 두고 설계합니다**
> COGI의 비로그인 체험에서 AI 호출 비용 상한과 체험 3회 보장을 함께 지켜야 했습니다. 이미 쓰던 Redis에 스크립트 하나로 한도 확인·증가·만료를 원자적으로 처리해, 거절된 요청이 횟수를 소모하지 않게 했습니다. 새 저장소나 배치는 추가하지 않았습니다.

**결정을 기록으로 남깁니다**
> 요구사항 정의서 · 기능 정의서 · WBS · 테이블 명세서 · ERD · 아키텍처를 프로젝트별로 Notion에 정리했고, 선택의 배경과 포기한 대안을 문서와 PR에 함께 남깁니다.

<br/>

## 대표 프로젝트

| 프로젝트 | 한 줄 소개 | 역할 | 기술 | 링크 |
|---|---|---|---|---|
| **[COGI](https://github.com/Jihwan0210/COGI)** | AI 코드 리뷰 구독 서비스 · 4인 팀 · 2026.07~08 | 결제·구독 / 비로그인 체험 / 관리자 콘솔 | `Spring Boot` `JPA` `Security` `MariaDB` `Redis` `TossPayments` | [배포](https://cogi.r-e.kr) · [설계 문서](https://www.notion.so/42414da761898139b7f2e5ebc4caa4ae) |
| **[PotatoChip](https://github.com/Jihwan0210/PotatoChip)** | 못난이 농작물 마켓플레이스 · 5인 팀 팀장 · 2026.05~06 | 상품·재고 / 장바구니 / 배포 자동화 / 팀 리딩 | `Spring Boot` `JPA` `MariaDB` `Docker` `GitHub Actions` `AWS EC2·S3` | [배포](https://uglycrop.duckdns.org) · [설계 문서](https://www.notion.so/42414da76189815d9517d587da1e46d0) |
| **[읽고 (Ilgo)](https://github.com/Jihwan0210/Ilgo-backend)** | AI 배리어프리 문서 해석 서비스 · 해커톤 선도상 3등 · 2026.06.30~07.03 | 백엔드 API 서버 주 담당 | `Spring Boot` `Security` `JWT` `PostgreSQL` `JUnit` | [배포](https://ilgo.up.railway.app) · [설계 문서](https://www.notion.so/42414da76189818aa8c2f688c8c71f25) |

각 저장소의 README에 **서비스 개요 · 기술 스택 · 주요 기능 · 패키지 구조 · 실행 방법**을, 문제 해결 과정은 [포트폴리오 사이트](https://jihwan0210.github.io)에 정리해 두었습니다.

<br/>

## 기술 스택

| | |
|---|---|
| **Language** | <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"> |
| **Framework** | <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"> <img src="https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white"> <img src="https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white"> |
| **Database** | <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white"> |
| **Infra & Tools** | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"> <img src="https://img.shields.io/badge/AWS%20EC2%20%C2%B7%20S3-232F3E?style=flat-square&logo=amazonaws&logoColor=white"> <img src="https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white"> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"> |

<br/>
