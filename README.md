<div align="center">

# 👋 안녕하세요, 백엔드 개발자 허건입니다.

백엔드를 만들고, 데이터로 결과를 검증합니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-0969DA?style=for-the-badge&logo=githubpages&logoColor=white)](https://huhgeon.github.io/portfolio/)
[![Tech Blog](https://img.shields.io/badge/Tech_Blog-24292F?style=for-the-badge&logo=github&logoColor=white)](https://huhgeon.github.io)
[![Email](https://img.shields.io/badge/rjs2337@naver.com-03C75A?style=for-the-badge&logo=naver&logoColor=white)](mailto:rjs2337@naver.com)

</div>

<br/>

## 🙋‍♂️ About Me

- **명지대학교 컴퓨터공학과** · 2020.03 ~ 2026.02
- **LG U+ 유레카** 백엔드 과정 수료 · 2026.04 ~ 2026.10

<br/>

## 📜 Certifications

- **정보처리기사** · 한국산업인력공단 · 2026.12
- **SQL 개발자 (SQLD)** · 한국데이터산업진흥원 · 2025.06

<br/>

## 💼 Career

**엠트리센** 백엔드 개발 인턴 · 2025.08 ~ 2026.01

- 외부 서버 두 곳을 Promise.all로 동시에 부르고, 목록은 커서 페이지네이션과 쓰기 시 캐시 무효화로 처리하는 백엔드 파이프라인 개발
- 핸들러에 섞여 있던 외부 호출 · DB · 캐시를 떼어 내 mock으로 끊고 테스트 케이스 194개 작성
- 반복되던 조사용 엑셀 작업을 Streamlit 대시보드 2종으로 자동화

<br/>

## 🚀 Projects

**[NOVA](https://github.com/Nova-Grandis/be)** · 스마트폰 사전예약 커머스 (7인 팀, 2026.09 ~ 10)

- 접수와 외부 등록을 떼어 놓아 10초에 5,000명이 몰려도 서버 오류 0건, 접수 응답 중앙값 113ms
- 동시 접수 데드락 4/4 → 0/4, 백엔드 커밋 677/1,420으로 최다 기여

**[쿠폰야호](https://github.com/coupon-yaho/cy-be)** · 선착순 쿠폰 발급과 적응형 대기열 (조장, 5인 팀, 2026.08)

- 오류 700건을 심은 데이터로 누락 0 · 오탐 0을 확인한 534만 행 이력 검증 배치
- 팀이 재고 잠금을 조건부 원자 UPDATE로 바꾼 뒤 500 req/s 성공 응답 p99 2,240ms → 802ms, 초과 발급 0건 (부하 결과와 DB를 대조해 검증)

**[sapari 라이브 채팅](https://github.com/sago-panda/sapari-be)** · 라이브 커머스 채팅 서버 (단독 담당, 2026.06 ~)

- 네이티브 INSERT에 트랜잭션이 안 열려 강퇴가 전부 500이던 것을 찾아 경계를 직접 그음
- 채팅 관련 시험 507개 전부 통과, 채팅 모듈 커밋 159개 전부 본인

**[음성인식 키오스크](https://github.com/Say-It-It-s-OK/nlp)** · LLM 주문 처리 NLP 서버 (설계 주도, 2025.03 ~ 06)

- 클라이언트는 NLP 서버만 부르고 의도 해석과 API 호출은 서버가 맡는 2단 구조 설계
- ‘카페라떼 빼고 아메리카노 추가하고 결제’ 같은 한 문장을 의도 배열로 나눠 순서대로 실행

**[해야지](https://github.com/haeyaji/haeyaji-nlp)** · 로컬 LLM 추천 NLP 서버 (NLP 서버 단독, 2026.06 ~ 07)

- 시나리오 채점에서 가장 약했던 도메인 밖 거절을 프롬프트에서 모델 호출 전 규칙으로 옮김
- 상세 추천이 중앙값 13초 걸리는 동안 DB 커넥션을 쥐지 않도록 트랜잭션을 호출 전에 끝냄

측정 조건과 나머지 프로젝트는 [포트폴리오](https://huhgeon.github.io/portfolio/)에 있습니다.

<br/>

## 🛠 Tech Stack

<table>
<tr><td><b>Language</b></td><td><img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></td></tr>
<tr><td><b>Backend</b></td><td><img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/Spring%20WebFlux-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring WebFlux"> <img src="https://img.shields.io/badge/Spring%20Batch-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Batch"> <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="JPA"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"></td></tr>
<tr><td><b>Data</b></td><td><img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"> <img src="https://img.shields.io/badge/Valkey-6E56CF?style=flat-square" alt="Valkey"> <img src="https://img.shields.io/badge/QueryDSL-0769AD?style=flat-square" alt="QueryDSL"></td></tr>
<tr><td><b>Async</b></td><td><img src="https://img.shields.io/badge/AWS%20SQS-FF4F8B?style=flat-square" alt="AWS SQS"> <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka"></td></tr>
<tr><td><b>Infra</b></td><td><img src="https://img.shields.io/badge/ECS%20Fargate-FF9900?style=flat-square" alt="ECS Fargate"> <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"> <img src="https://img.shields.io/badge/Atlantis-59666C?style=flat-square" alt="Atlantis"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"></td></tr>
<tr><td><b>Monitor</b></td><td><img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"> <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"></td></tr>
<tr><td><b>Testing</b></td><td><img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white" alt="k6"> <img src="https://img.shields.io/badge/Testcontainers-17A6B2?style=flat-square" alt="Testcontainers"> <img src="https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit"> <img src="https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white" alt="Jest"></td></tr>
</table>

<br/>

## 🏆 Awards

- 명지대학교 캡스톤디자인 **금상** · 음성인식 키오스크(말하면 OK)
- 코드잇 데모데이 **대상** · 조각집 ZOGAKZIP

<br/>

---

<div align="center">

<br/>

<a href="https://github.com/Baek-Seunghyun/ai-coding-usage-card"><img width="100%" src="https://raw.githubusercontent.com/HUHGEON/HUHGEON/main/cards/ai-usage-full.svg" alt="AI usage" /></a>

<a href="https://github.com/TOKENPHAGE"><img width="100%" src="https://api.tokenphage.com/badge/HUHGEON?theme=grass-claude&mode=dark" alt="Tokenphage" /></a>

</div>
