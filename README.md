## 구본승

명지대학교 정보통신공학과 졸업 · Backend Developer · [![Blog](https://img.shields.io/badge/Tech_Blog-181717?style=flat-square&logo=github&logoColor=white)](https://rnqhstmd.github.io) · [![Gmail](https://img.shields.io/badge/bonseung9134@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:bonseung9134@gmail.com)

Java와 Spring Boot로 서버를 만드는 백엔드 개발자입니다. 회사에서는 건축 인증 관리 사이트와 그린리모델링 성능 평가 사이트를 맡아 기능 개발부터 배포, 모니터링, 장애 대응, 문의 처리까지 하고 있습니다.

사내 AX 업무를 주도하고 있습니다. 개발자마다 AI를 쓰는 방식이 달라 결과도 들쭉날쭉했던 문제를 풀려고, 요구사항 정리부터 리뷰와 PR까지 같은 순서로 진행하는 개발 도구를 혼자 만들었습니다. 지금까지 동료 30여 명에게 도입했습니다.

요청이 한꺼번에 몰리거나 외부 시스템이 멈췄을 때도 버티는 서버에 관심이 많습니다. 선착순 쿠폰의 중복 발급을 막고, 로그인 재시도가 커넥션 풀을 바닥내지 않게 고치고, DB와 Redis 연결을 일부러 끊어 이벤트가 유실되지 않는지 확인했습니다. 도메인 로직은 인프라와 분리해 따로 테스트할 수 있게 만듭니다.

AI를 개발에 활용하는 방법도 꾸준히 찾고 있습니다. 2026년에는 Claude Code와 Codex에서 쓰는 플러그인 두 개를 만들어 공개했습니다. [ttuk-ttak](https://github.com/rnqhstmd/ttuk-ttak)은 AI가 팀의 지난 결정을 먼저 읽고 테스트부터 쓰게 하고, [dadeum](https://github.com/rnqhstmd/dadeum)은 AI가 만든 화면을 다듬습니다. 만들고 써 보며 배운 것은 [ai-dev-notes](https://github.com/rnqhstmd/ai-dev-notes)에 정리합니다.

---

### AI 플러그인

| 이름 | 설명 |
|------|------|
| [ttuk&#8209;ttak](https://github.com/rnqhstmd/ttuk-ttak) | 팀의 지식, 할 일, 결정을 저장소에 두고 누구의 AI든 먼저 읽고 시작하게 하는 개발 플러그인. 지난 결정과 다른 요청이면 먼저 묻고, 개발은 테스트부터 씁니다. [소개](https://rnqhstmd.github.io/ttuk-ttak/) |
| [dadeum](https://github.com/rnqhstmd/dadeum) | AI가 만든 화면에서 어색한 곳을 짚어 고치는 디자인 플러그인. 바꾸기 전과 후를 나란히 보고 고를 수 있습니다. [소개](https://rnqhstmd.github.io/dadeum/) |

### 프로젝트

| 이름 | 무엇을 | 만들며 푼 문제 | 기술 |
|------|------|------|------|
| [wherewego](https://github.com/rnqhstmd/wherewego) | 카카오톡 챗봇에 릴스를 공유하면 AI가 장소를 찾아 지도에 꽂아주는 데이트 지도 | 로그인 재시도가 커넥션 풀을 바닥내지 않게 [벌크헤드를 트랜잭션 밖으로 옮김](https://github.com/rnqhstmd/ai-dev-notes/blob/main/dev/retry-transaction-bulkhead.md) | Spring Boot, PostgreSQL, Next.js |
| [realtime&#8209;chat](https://github.com/rnqhstmd/realtime-chat) | 특정 시점의 상태를 복원하는 실시간 대화 서버 | DB와 Redis 연결을 끊는 [장애 주입 테스트](https://github.com/rnqhstmd/ai-dev-notes/blob/main/dev/fault-injection.md)로 이벤트가 유실되지 않는지 확인 | Spring Boot, PostgreSQL, Redis |
| [ecommerce](https://github.com/rnqhstmd/ecommerce) | 주문, 결제, 쿠폰을 다루는 이커머스 서버 | 선착순 쿠폰이 중복 발급되던 문제를 [Redis 원자 연산과 분산 락](https://rnqhstmd.github.io/posts/ecommerce-improvement-journey/)으로 해결 | Spring Boot, MySQL, Redis, Kafka |
| [odiya2](https://github.com/rnqhstmd/odiya2) | 약속 시간을 역산해 출발 알림을 보내는 약속 관리 앱 | 길찾기 API 무료 한도를 넘지 않게 [이동수단별로 캐시 시간을 나눔](https://rnqhstmd.github.io/posts/odiya-backend-journey/) | Spring Boot, MySQL, Redis, Kafka, SwiftUI |
| [mohashim](https://github.com/rnqhstmd/mohashim) | 감자 캐릭터 '모하'가 집중력을 지켜봐 주는 앱. [Mac/Windows 다운로드](https://github.com/rnqhstmd/mohashim/releases/latest) | Windows에서 다시 켤 때마다 첫 화면으로 돌아가던 버그 해결 | Tauri, Rust, TypeScript |

### 글

- [단계를 정해 주던 AI 플러그인이 목표만 주게 되기까지](https://rnqhstmd.github.io/posts/from-steps-to-goals/)
- [Kafka, 제대로 이해하고 쓰자](https://rnqhstmd.github.io/posts/kafka-essential-knowledge/)
- [이커머스 검색에 Elasticsearch를 붙이면서 배운 것들](https://rnqhstmd.github.io/posts/elasticsearch-adoption-in-ecommerce/)
- [하네스 엔지니어링: AI 에이전트를 제어하는 기술](https://rnqhstmd.github.io/posts/harness-engineering/)
- [ai-dev-notes](https://github.com/rnqhstmd/ai-dev-notes): 2026년 AI 개발 흐름과 프로젝트에서 배운 것을 정리한 노트

---

### Tech Stack

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0085CA?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
