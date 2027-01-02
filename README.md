# 김정현 | Java·Spring 백엔드 개발자

Java와 Spring으로 백엔드를 개발하는 김정현입니다. 해외 직구 환불 서비스 GRE에서 AI 분석을 비동기로 실행하고, 사용자가 분석을 다시 시작해도 이전 응답이 새 결과를 덮어쓰지 않도록 설계했습니다.

[상세 포트폴리오](포트폴리오_김정현.md) · [이메일](mailto:richard.kim146@gmail.com)

## 프로젝트별 포트폴리오

| 프로젝트 | 개요 | 설계 | 세부 구현 | 트러블슈팅 | 성능 분석 |
| --- | --- | --- | --- | --- | --- |
| **GRE** | [환불 자동화](포트폴리오_김정현.md#gre) | [멀티 에이전트](포트폴리오_김정현.md#gre-agents) | [반복 호출](포트폴리오_김정현.md#gre-orchestrator) · [실행 제어](포트폴리오_김정현.md#gre-run) | [사진 락 경합](포트폴리오_김정현.md#gre-photo) · [실패 복구](포트폴리오_김정현.md#gre-trouble) | [7,200건 부하 시험](포트폴리오_김정현.md#gre-load) |
| **MoleLaw** | [법률 상담](포트폴리오_김정현.md#molelaw) | [개인 재설계](포트폴리오_김정현.md#molelaw-flow) | [법령 검색 도구](포트폴리오_김정현.md#law-tools) | [검색 근거 누락](포트폴리오_김정현.md#law-trouble) | [검색 평가](포트폴리오_김정현.md#molelaw-search-eval) · [부하 시험](포트폴리오_김정현.md#molelaw-load) |
| **Molecom** | [의료 영상 관리](포트폴리오_김정현.md#molecom) | [리포트 구조](포트폴리오_김정현.md#dicom-design) | [감사 로그](포트폴리오_김정현.md#dicom-audit) | [다중 DB 설정](포트폴리오_김정현.md#dicom-db) | — |
| **AI Diary** | [상담기관 검색](포트폴리오_김정현.md#ai-diary) | — | [Google 로그인](포트폴리오_김정현.md#diary-login) · [월별 수집](포트폴리오_김정현.md#diary-search) | — | — |

[주요 기술](#주요-기술) · [대표 프로젝트](#대표-프로젝트) · [보조 프로젝트](#보조-프로젝트)

---

## 주요 기술

| 기술 | 이해하고 사용한 범위 |
| --- | --- |
| Java · Spring Boot · Spring MVC | 요청 검증, 컨트롤러·서비스·저장소의 역할 분리, 입력 스트림을 이용한 파일 응답까지 구현했습니다. |
| MyBatis · PostgreSQL | 조건부 갱신으로 실행 권한을 확인하고, 행 잠금으로 결과 저장과 취소 순서를 제어했습니다. |
| Spring Data JPA · Oracle · MySQL | 엔티티 관계와 조건 조회를 다루고, DB별 데이터소스·영속성 컨텍스트·트랜잭션 매니저를 구성했습니다. |
| Spring Security · OAuth2 · JWT · Redis | 외부 로그인 결과와 서비스 가입 상태를 연결하고, Access 검증과 Refresh 회전·폐기를 구현했습니다. |
| Spring AI · Qdrant · OpenAI API | 모델 호출, 임베딩, 벡터 후보 검색, 도구 호출을 연결하고 후보 재정렬과 추가 검색을 따로 평가했습니다. |
| Prometheus · Grafana | 모델 호출 지연과 대기 만료를 관측하고 단독·혼합 부하에서 요청 결과를 비교했습니다. |

[기술별 이해와 구현 범위](포트폴리오_김정현.md#주요-기술)

---

## 대표 프로젝트

### GRE · 해외 직구 환불 대응 자동화

**팀장 · 오케스트레이션, 사건 관리, SSE, Gmail 연동**  
Java 21 · Spring Boot · Spring AI · MyBatis · PostgreSQL

거래 증빙과 판매자 정책을 검토해 환불 요청 메일을 작성합니다. AI가 추가 자료 요청과 초안 작성 중 다음 작업을 선택하고, 사용자가 초안을 승인한 뒤 별도로 발송을 요청해야 메일을 보냅니다.

- **설계** · 오케스트레이터가 사건별로 필요한 작업을 선택하고, 하위 에이전트의 결과를 다음 판단에 활용하도록 구성했습니다.
- **세부 구현** · 분석마다 실행 ID를 부여하고 결과를 저장하기 직전에 실행 상태를 다시 읽어 취소된 작업이 새 결과를 덮어쓰지 않도록 했습니다.
- **트러블슈팅** · 서로 다른 사진이 같은 JVM 락을 사용해 모델 응답까지 기다릴 수 있어, 기존의 증빙별 DB 선점은 유지하고 공유 락을 제거했습니다. 모델 대역으로 두 사진 요청이 겹쳐 실행되는 것을 확인했습니다.
- **성능 분석** · 실제 외부 API를 연동한 7,200건 중 7,013건이 정상 완료됐습니다. 200워커 재시험에서 DB 커넥션 풀을 10개에서 30개로 늘린 뒤 최대 대기 수가 19개에서 0개로 줄었습니다. 정상 완료 p95는 43.08초에서 40.61초였으며, 실패를 포함한 전체 종료 시간 차이는 풀 조정 효과로 해석하지 않았습니다.

[상세 포트폴리오](포트폴리오_김정현.md#gre) · [취소와 동시성](포트폴리오_김정현.md#gre-run) · [부하 시험](포트폴리오_김정현.md#gre-load) · [200워커 재시험: 측정값과 해석 범위](docs/gre/load-test.md#200워커에서-db-풀-크기-비교) · [백엔드](https://github.com/team-refund/gre-backend)

---

### MoleLaw · AI 법률 상담 서비스

법률 질문에 답할 때 관련 조문과 출처를 함께 제공하는 서비스입니다.

- **팀 개발** — 4명 팀의 팀장으로 요구사항과 기능을 설계하고, 법령 임베딩 검색을 맡았습니다. 팀원과 답변 생성부를 개발하고 검색된 조문을 답변과 참고자료에 연결했습니다.
- **개인 재구축** — Spring AI와 Qdrant로 검색 흐름을 다시 구성했습니다. 후보의 순서를 바꾸는 실험과 빠진 근거를 추가 검색하는 실험을 진행했고, 개발 브랜치에서 법령 수집을 검색 도구로 호출하도록 변경했습니다.

[![MoleLaw 상담 시작 화면. 클릭하면 구동 영상 열기](docs/molelaw/molelaw-demo-home.jpg)](https://drive.google.com/file/d/1ZUu3FD2njk2aI4vAd9R_jOb5f5j6t2xe/view?usp=drive_link)

[▶ MoleLaw 구동 영상](https://drive.google.com/file/d/1ZUu3FD2njk2aI4vAd9R_jOb5f5j6t2xe/view?usp=drive_link) · [설계와 실험 결과](포트폴리오_김정현.md#molelaw) · [팀 저장소](https://github.com/24Sahmyook-Team-s1/MoleLaw_backend) · [개인 개발 브랜치](https://github.com/ranpia/MoleLaw_backend/tree/dev)

---

## 보조 프로젝트

| 프로젝트 | 주요 작업 | 더 보기 |
| --- | --- | --- |
| Molecom | Oracle의 영상 메타데이터와 SMB의 DICOM 파일을 조회 API로 연결했습니다. HTTP 응답 전에 파일 스트림을 열고 `StreamingResponseBody`로 전송하도록 구현했으며, 사용자·로그 데이터는 MySQL에 저장했습니다. 감사 로그에서 행위자와 변경 대상 사용자를 분리하고, 사용자·리포트·영상 열람 기록을 공통 DTO로 변환해 관리자용 API에서 생성 시각 내림차순으로 통합 조회하도록 구현했습니다. | [상세 사례](포트폴리오_김정현.md#molecom) · [스트리밍 구현 커밋](https://github.com/24Sahmyook-Team-s1/Molecom_backend/commit/de8b487eef10d970aaedddb2433da866dbabc684) · [감사 로그 설계](포트폴리오_김정현.md#dicom-audit) · [통합 조회 구현 커밋](https://github.com/24Sahmyook-Team-s1/Molecom_backend/commit/a00d44d21a064d7a5427c575a7e944a42b4e08d5) |
| AI Diary | Google 로그인 후 추가 가입 정보를 입력하는 흐름을 구현하고, 월 단위 수집 일정을 추가했습니다. 상담기관 검색은 JPA Specification으로 지역·상담 대상·특화 분야별 여러 선택지를 OR로 묶고, 그룹 간에는 AND로 결합했습니다. 수집 데이터의 구분자를 정리한 후 전문 분야와 대상은 토큰 경계를 기준으로 검색하도록 구성했습니다. | [상세 사례](포트폴리오_김정현.md#ai-diary) · [검색·수집 일정 구현 커밋](https://github.com/AIDiaryET/AI_Diary-backend/commit/d273e0859ca2693cd410f9e44acd4be8264df793) |
| ThinkTrip | 소셜 로그인과 JWT 인증을 연동했습니다. `Period.getDays()`는 날짜 차이에서 일 부분만 반환해 한 달 뒤 일정이 당일로 표시될 수 있어, `ChronoUnit.DAYS.between(today, start)`로 부호 있는 총 일수를 계산하도록 수정했습니다. 예를 들어 평년 2월 1일에 3월 1일 일정을 조회하면 D-Day에서 D-28로 표시가 바뀝니다. 일정 저장 시 시작일과 종료일의 누락 여부를 검사합니다. | [보조 프로젝트](포트폴리오_김정현.md#보조-프로젝트) · [D-Day 계산 수정 커밋](https://github.com/Th-nkTrip/thinktrip-back/commit/5357391a2040a94f0c9d4255459941e7537829f2) |
| MolePMS | JSP 일정·간트 차트 기능을 맡아 프로젝트별 일정 조회를 연결했습니다. | [조회 변경 커밋](https://github.com/ranpia/molepmsporject/commit/542e925) |
| Fruit Box AI | OpenCV로 게임 보드를 인식하고 Selenium 자동화와 숫자 인식 모델을 실험했습니다. | [숫자 인식 변경 커밋](https://github.com/ranpia/applegame/commit/bf1a4fc) |
