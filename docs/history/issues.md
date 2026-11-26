# MoNew — Issue

> 원본 레포지토리 https://github.com/SB14-GoS/sb14-monew-team01 의 Issue 기록을 2026-11-26에 보관한 사본입니다. 원본이 비공개로 바뀌거나 삭제되어도 볼 수 있도록 이 레포에 함께 저장했습니다. 작성자·날짜는 원본 기준(KST)이고, 본문과 댓글은 원문 그대로 옮겼습니다.

[← 기록 목차로](README.md)

## 목록

| # | 제목 | 작성자 | 라벨 | 상태 | 생성일 |
|---|---|---|---|---|---|
| [#1](#issue-1) | [Chore] 프로젝트 초기 세팅 | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-14 |
| [#2](#issue-2) | [Chore] 로컬 DB 환경 구성 (PostgreSQL·MongoDB) | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-14 |
| [#3](#issue-3) | [Docs] ERD 설계 | kim-yejunn | docs, domain:common | ✅ 완료 | 2026-10-14 |
| [#4](#issue-4) | [Feat] 공통 예외 처리 및 에러 응답 | kim-yejunn | feat, domain:common | ✅ 완료 | 2026-10-14 |
| [#5](#issue-5) | [Feat] 커서 페이지네이션 공통 응답 | kim-yejunn | feat, domain:common | ✅ 완료 | 2026-10-14 |
| [#6](#issue-6) | [Feat] BaseEntity 및 논리 삭제 공통 | kim-yejunn | feat, domain:common | ✅ 완료 | 2026-10-14 |
| [#7](#issue-7) | [Feat] 요청자 식별 헤더 처리 (Monew-Request-User-ID) | kim-yejunn | feat, domain:common | ✅ 완료 | 2026-10-14 |
| [#8](#issue-8) | [Feat] 요청 로그 MDC (요청 ID·IP) | kim-yejunn | feat, domain:common | ✅ 완료 | 2026-10-14 |
| [#9](#issue-9) | [Chore] Swagger 문서 설정 | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-14 |
| [#10](#issue-10) | [Chore] GitHub 협업 설정 (브랜치·템플릿·컨벤션) | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-14 |
| [#11](#issue-11) | [Chore] 제공 프론트엔드 정적 리소스 연동 | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-14 |
| [#12](#issue-12) | [Feat] 회원가입 | kim-yejunn | feat, domain:user | ✅ 완료 | 2026-10-14 |
| [#13](#issue-13) | [Feat] 로그인 | kim-yejunn | feat, domain:user | ✅ 완료 | 2026-10-14 |
| [#14](#issue-14) | [Feat] 사용자 정보 수정 (닉네임) | kim-yejunn | feat, domain:user | ✅ 완료 | 2026-10-14 |
| [#15](#issue-15) | [Feat] 사용자 논리 삭제 | kim-yejunn | feat, domain:user | ✅ 완료 | 2026-10-14 |
| [#16](#issue-16) | [Feat] 사용자 물리 삭제 | kim-yejunn | feat, domain:user | ✅ 완료 | 2026-10-14 |
| [#17](#issue-17) | [Feat] 관심사 등록 (유사도 80% 검사) | kim-yejunn | feat, domain:interest | ✅ 완료 | 2026-10-14 |
| [#18](#issue-18) | [Feat] 관심사 키워드 수정 | kim-yejunn | feat, domain:interest | ✅ 완료 | 2026-10-14 |
| [#19](#issue-19) | [Feat] 관심사 삭제 | kim-yejunn | feat, domain:interest | ✅ 완료 | 2026-10-14 |
| [#20](#issue-20) | [Feat] 관심사 목록 조회 | kim-yejunn | feat, domain:interest | ✅ 완료 | 2026-10-14 |
| [#21](#issue-21) | [Feat] 관심사 구독·구독 취소 | kim-yejunn | feat, domain:interest | ✅ 완료 | 2026-10-14 |
| [#22](#issue-22) | [Feat] 뉴스 기사 목록 조회 | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#23](#issue-23) | [Feat] 뉴스 기사 단건 조회 | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#24](#issue-24) | [Feat] 기사 뷰 등록 (조회수) | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#25](#issue-25) | [Feat] 출처 목록 조회 | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#26](#issue-26) | [Feat] 뉴스 기사 논리 삭제·물리 삭제 | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#27](#issue-27) | [Feat] 댓글 등록 | kim-yejunn | feat, domain:comment | ✅ 완료 | 2026-10-14 |
| [#28](#issue-28) | [Feat] 댓글 목록 조회 | kim-yejunn | feat, domain:comment | ✅ 완료 | 2026-10-14 |
| [#29](#issue-29) | [Feat] 댓글 수정 | kim-yejunn | feat, domain:comment | ✅ 완료 | 2026-10-14 |
| [#30](#issue-30) | [Feat] 댓글 논리 삭제·물리 삭제 | kim-yejunn | feat, domain:comment | ✅ 완료 | 2026-10-14 |
| [#31](#issue-31) | [Feat] 댓글 좋아요·좋아요 취소 | kim-yejunn | feat, domain:comment | ✅ 완료 | 2026-10-14 |
| [#32](#issue-32) | [Feat] 알림 생성 (관심사 기사 등록·댓글 좋아요) | kim-yejunn | feat, domain:notification | ✅ 완료 | 2026-10-14 |
| [#33](#issue-33) | [Feat] 알림 목록 조회 | kim-yejunn | feat, domain:notification | ✅ 완료 | 2026-10-14 |
| [#34](#issue-34) | [Feat] 알림 확인·전체 확인 | kim-yejunn | feat, domain:notification | ✅ 완료 | 2026-10-14 |
| [#35](#issue-35) | [Feat] 사용자 활동 내역 조회 | kim-yejunn | feat, domain:activity | ✅ 완료 | 2026-10-14 |
| [#36](#issue-36) | [Feat] 뉴스 수집 클라이언트 - Naver News API | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#37](#issue-37) | [Feat] 뉴스 수집 클라이언트 - RSS 3종 | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#38](#issue-38) | [Feat] 기사 수집 처리 (키워드 필터·중복 방지·저장) | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-14 |
| [#39](#issue-39) | [Feat] 기사 수집 배치 (매시간) | kim-yejunn | feat, batch, domain:article | ✅ 완료 | 2026-10-14 |
| [#40](#issue-40) | [Feat] 기사 백업 배치 (날짜 단위 S3) | kim-yejunn | feat, batch, domain:backup | ✅ 완료 | 2026-10-14 |
| [#41](#issue-41) | [Feat] 기사 복구 (S3 백업 vs DB 비교) | kim-yejunn | feat, domain:backup | ✅ 완료 | 2026-10-14 |
| [#42](#issue-42) | [Feat] 논리 삭제 1일 경과 사용자 물리 삭제 배치 | kim-yejunn | feat, batch, domain:user | ✅ 완료 | 2026-10-14 |
| [#43](#issue-43) | [Feat] 확인한 알림 정리 배치 (7일 경과) | kim-yejunn | feat, batch, domain:notification | ✅ 완료 | 2026-10-14 |
| [#44](#issue-44) | [Feat] 활동 내역 MongoDB 조회 모델 | kim-yejunn | feat, 심화, domain:activity | ✅ 완료 | 2026-10-14 |
| [#45](#issue-45) | [Feat] Spring Batch 커스텀 메트릭 모니터링 | kim-yejunn | feat, batch, 심화, domain:common | ✅ 완료 | 2026-10-14 |
| [#46](#issue-46) | [Feat] 날짜별 로그 S3 적재 | kim-yejunn | feat, 심화, domain:common | ✅ 완료 | 2026-10-14 |
| [#47](#issue-47) | [Infra] CI - PR 테스트 및 커버리지 검사 | kim-yejunn | test, infra | ✅ 완료 | 2026-10-14 |
| [#48](#issue-48) | [Infra] AWS 인프라 구성 | kim-yejunn | infra | ✅ 완료 | 2026-10-14 |
| [#49](#issue-49) | [Infra] CD - AWS ECS 자동 배포 | kim-yejunn | infra | ✅ 완료 | 2026-10-14 |
| [#50](#issue-50) | [Docs] README 작성 | kim-yejunn | docs | ✅ 완료 | 2026-10-14 |
| [#56](#issue-56) | [Infra] PR 자동화 (라벨·보드 이동) | kim-yejunn | infra | ✅ 완료 | 2026-10-14 |
| [#57](#issue-57) | [Chore] 코드 포매터와 Git hooks 설정 | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-14 |
| [#58](#issue-58) | [Test] 통합 테스트 인프라 (Testcontainers) | kim-yejunn | test, domain:common | ✅ 완료 | 2026-10-14 |
| [#59](#issue-59) | [Docs] 온보딩 문서 작성 | kim-yejunn | docs, domain:common | ✅ 완료 | 2026-10-14 |
| [#78](#issue-78) | [Docs] dev 머지 방식(Squash) 변경 문서 반영 | kim-yejunn | docs, domain:common | ✅ 완료 | 2026-10-14 |
| [#80](#issue-80) | [Chore] push 전 로컬 빌드 검사 (pre-push hook) | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-14 |
| [#82](#issue-82) | [Docs] dev 머지 방식 Rebase 복귀 문서 반영 | kim-yejunn | docs, domain:common | ✅ 완료 | 2026-10-14 |
| [#92](#issue-92) | [Chore] QueryDSL·PasswordEncoder 공통 설정 | kim-yejunn | chore, domain:common | ✅ 완료 | 2026-10-21 |
| [#117](#issue-117) | [Feat] 댓글 모듈 연동용 기사 API 구현 | rladjwls02 | feat, domain:article | ✅ 완료 | 2026-10-22 |
| [#154](#issue-154) | [Feat] 사용자 물리 삭제 시 기사 조회 기록 삭제 | kim-yejunn | feat, domain:article | ✅ 완료 | 2026-10-29 |
| [#155](#issue-155) | [Fix] 댓글 목록 조회 시 PropertyReferenceException(500) 발생 | kim-yejunn | domain:comment, fix | ✅ 완료 | 2026-10-29 |
| [#166](#issue-166) | [Fix] 기사 수집 시 키워드 대소문자 불일치로 관심사 매핑 누락 | kim-yejunn | domain:article, fix | ✅ 완료 | 2026-11-02 |
| [#168](#issue-168) | [Fix] 네이버 기사 원문 링크 누락 시 수집 전체 실패 | rladjwls02 | domain:article, fix | ✅ 완료 | 2026-11-02 |
| [#171](#issue-171) | [Fix] 댓글·기사·사용자 삭제 시 다른 사용자 활동 내역에 삭제된 항목이 남음 | kim-yejunn | domain:activity, fix | ✅ 완료 | 2026-11-03 |
| [#177](#issue-177) | [Fix] 명세에 없는 요청자 헤더를 필수로 받아 댓글 삭제·닉네임 수정 실패 | kim-yejunn | domain:common, domain:user, domain:comment, fix | ✅ 완료 | 2026-11-03 |
| [#179](#issue-179) | [Feat]RSS 대용량 기사 수집 | rladjwls02 | feat | ✅ 완료 | 2026-11-03 |
| [#181](#issue-181) | [Refactor] 기사 목록 날짜순 조회 인덱스 추가 및 커서 조건 개선 | kim-yejunn | domain:article, refactor | ✅ 완료 | 2026-11-04 |
| [#183](#issue-183) | [Feat] 네이버 뉴스 키워드당 기사 수집량 100건 → 1,000건 확대 | rladjwls02 | feat | ✅ 완료 | 2026-11-04 |
| [#191](#issue-191) | [Refactor] 네이버 기사 수집을 5,000건 단위로 저장·커밋 | rladjwls02 | refactor | 🟢 열림 | 2026-11-07 |
| [#194](#issue-194) | [Docs] 모뉴 README 개편 | rladjwls02 | docs | ✅ 완료 | 2026-11-09 |
| [#198](#issue-198) | [Refactor] 활동 내역 이벤트 파이프라인 신뢰성·성능 개선 | kim-yejunn | 심화, domain:activity, refactor | ✅ 완료 | 2026-11-12 |

---

<a id="issue-1"></a>

## #1 [Chore] 프로젝트 초기 세팅

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-14 14:14
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/1

> ## 개요
> Spring Boot 프로젝트 골격과 의존성, 패키지 구조를 만든다.
> 
> ## 요구사항
> - Spring Boot 3 / Java 17 / Gradle
> - Web, Validation, Data JPA, QueryDSL, Data MongoDB, Batch, Actuator, springdoc, AWS SDK(S3) 의존성
> - 팀에서 합의한 패키지 구조 적용
> - application.yml 프로파일 분리 (local / test / prod), 민감 정보는 환경 변수
> 
> ## 완료 조건
> - [ ] 로컬에서 애플리케이션 기동
> - [ ] 패키지 구조 README에 기록
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-2"></a>

## #2 [Chore] 로컬 DB 환경 구성 (PostgreSQL·MongoDB)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-14 14:31
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/2

> ## 개요
> 팀원 누구나 같은 DB 환경에서 개발·테스트할 수 있게 한다.
> 
> ## 요구사항
> - docker-compose로 PostgreSQL, MongoDB 실행
> - 테스트 프로파일 DB 설정 (Testcontainers 또는 H2 + Embedded Mongo 중 팀 결정)
> 
> ## 완료 조건
> - [ ] `docker compose up` 한 번으로 DB 준비
> - [ ] 테스트에서 두 DB 접근 확인
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-3"></a>

## #3 [Docs] ERD 설계

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-28 09:38
- 라벨: `docs` `domain:common`
- 담당자: wongibae, kim-yejunn, joyejun, rladjwls02, Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/3

> ## 개요
> PostgreSQL 엔티티와 MongoDB 문서 구조를 설계한다.
> 
> ## 요구사항
> - 사용자, 관심사, 키워드, 구독, 기사, 기사-관심사, 기사 조회, 댓글, 댓글 좋아요, 알림
> - 논리 삭제 컬럼, 유니크 제약(이메일, 원본 기사 링크, 구독/좋아요/조회 중복)
> - ID는 명세 기준 UUID 문자열
> - MongoDB 사용자 활동 내역 문서 구조
> 
> ## 완료 조건
> - [ ] ERD 이미지 노션 'ERD & 배포 다이어그램'에 첨부
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-28 09:38

  > <img width="1989" height="1248" alt="Image" src="https://github.com/user-attachments/assets/f91f9b03-1bc0-43d6-a6b7-d20f558c5b66" />

[↑ 목록으로](#목록)

---

<a id="issue-4"></a>

## #4 [Feat] 공통 예외 처리 및 에러 응답

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-20 16:10
- 라벨: `feat` `domain:common`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/4

> ## 개요
> 커스텀 예외와 전역 예외 처리기를 만든다.
> 
> ## 요구사항
> - 커스텀 예외 계층 + 도메인별 ErrorCode
> - GlobalExceptionHandler
> - Bean Validation 실패 응답 처리
> - 에러 응답 형식은 명세 기준 (timestamp, code, message, details, exceptionType, status)
> 
> ## 완료 조건
> - [ ] 존재하지 않는 리소스 404, 유효성 실패 400 응답 확인
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-5"></a>

## #5 [Feat] 커서 페이지네이션 공통 응답

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-20 13:08
- 라벨: `feat` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/5

> ## 개요
> 목록 API가 공통으로 쓰는 커서 페이지 응답과 요청 파라미터를 만든다.
> 
> ## 요구사항
> - 응답: content, nextCursor, nextAfter, size, totalElements, hasNext
> - 요청: cursor, after(보조 정렬용 생성 시간), limit
> - 정렬 값이 같을 때 after로 순서 보장
> 
> ## 완료 조건
> - [ ] 관심사·기사·댓글·알림 목록에서 재사용 가능
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-6"></a>

## #6 [Feat] BaseEntity 및 논리 삭제 공통

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-14 15:04
- 라벨: `feat` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/6

> ## 개요
> 생성/수정 시간 자동 기록과 논리 삭제 기반을 만든다.
> 
> ## 요구사항
> - JPA Auditing (createdAt, updatedAt)
> - 논리 삭제 공통 처리 (deletedAt 등), 조회 시 논리 삭제 데이터 제외
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-7"></a>

## #7 [Feat] 요청자 식별 헤더 처리 (Monew-Request-User-ID)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-20 17:58
- 라벨: `feat` `domain:common`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/7

> ## 개요
> 로그인한 사용자의 ID를 요청 헤더에서 읽어 컨트롤러에 전달한다.
> 
> ## 요구사항
> - 헤더 `Monew-Request-User-ID` → ArgumentResolver 또는 Interceptor
> - 헤더가 필요한 API에서 누락 시 에러 응답
> 
> ## 완료 조건
> - [ ] 좋아요·구독·조회 API에서 동일한 방식으로 사용
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-8"></a>

## #8 [Feat] 요청 로그 MDC (요청 ID·IP)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-20 18:00
- 라벨: `feat` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/8

> ## 개요
> 요청마다 ID와 IP를 MDC에 넣어 로그와 응답 헤더에 포함한다.
> 
> ## 요구사항
> - 요청 ID 생성, 클라이언트 IP 추출
> - 로그 패턴에 MDC 값 출력
> - 응답 헤더에 요청 ID·IP 추가
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-9"></a>

## #9 [Chore] Swagger 문서 설정

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-20 19:50
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/9

> ## 개요
> springdoc으로 API 문서를 자동 생성한다.
> 
> ## 요구사항
> - springdoc-openapi 설정
> - 명세서와 동일한 태그·요약 사용
> 
> ## 완료 조건
> - [ ] /swagger-ui 접속 확인
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-10"></a>

## #10 [Chore] GitHub 협업 설정 (브랜치·템플릿·컨벤션)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-20 09:45
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/10

> ## 개요
> 가이드의 최소 요구사항에 맞춰 레포 협업 규칙을 세팅한다.
> 
> ## 요구사항
> - 기본 브랜치(main/dev) 생성과 보호 규칙: PR + 1명 이상 Approve 후 Merge
> - feature 브랜치 규칙 (예: feature/#이슈번호-기능)
> - 이슈·PR 템플릿, 커밋 컨벤션
> - TDD 단계별 커밋 규칙 (test → feat → refactor)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-20 09:45

  > #51 #53 #55 #68 로 반영 완료.
  > 
  > - 브랜치 보호: dev(PR·1명 승인·CODEOWNERS·Rebase만), main(관리자만 갱신·강제 푸시/삭제 금지·선형 히스토리) 룰셋 적용
  > - 브랜치·커밋·TDD 커밋 규칙: CONTRIBUTING.md
  > - 이슈·PR 템플릿: .github/ISSUE_TEMPLATE, .github/pull_request_template.md
  > 
  > 완료 조건의 테스트·PR 체크박스는 설정 작업이라 해당 없음.

[↑ 목록으로](#목록)

---

<a id="issue-11"></a>

## #11 [Chore] 제공 프론트엔드 정적 리소스 연동

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-14 15:05
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/11

> ## 개요
> 코드잇 제공 프론트엔드(v2.0.2) 빌드 결과물을 백엔드에서 서빙한다.
> 
> ## 요구사항
> - 정적 리소스를 resources/static에 배치
> - SPA 라우팅 대응
> 
> ## 완료 조건
> - [ ] 로컬에서 화면 접속 확인
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-12"></a>

## #12 [Feat] 회원가입

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-23 14:17
- 라벨: `feat` `domain:user`
- 담당자: wongibae
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/12

> ## 개요
> 이메일·닉네임·비밀번호로 가입한다.
> 
> ## 요구사항
> - 이메일 중복 불가
> - 각 필드 유효성 검사
> - 비밀번호는 암호화 저장
> 
> ## API
> - `POST /api/users`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-13"></a>

## #13 [Feat] 로그인

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-26 10:34
- 라벨: `feat` `domain:user`
- 담당자: wongibae
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/13

> ## 개요
> 이메일·비밀번호로 로그인한다.
> 
> ## 요구사항
> - 로그인 성공 시 UserDto 반환 (이후 요청 헤더에 사용자 ID 사용)
> - 논리 삭제된 사용자 로그인 불가
> 
> ## API
> - `POST /api/users/login`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-14"></a>

## #14 [Feat] 사용자 정보 수정 (닉네임)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-26 17:46
- 라벨: `feat` `domain:user`
- 담당자: wongibae
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/14

> ## 개요
> 닉네임만 수정할 수 있다.
> 
> ## 요구사항
> - 닉네임 유효성 검사
> 
> ## API
> - `PATCH /api/users/{userId}`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-15"></a>

## #15 [Feat] 사용자 논리 삭제

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-27 11:41
- 라벨: `feat` `domain:user`
- 담당자: wongibae
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/15

> ## 개요
> 탈퇴 시 관련 정보 유지를 위해 논리 삭제한다.
> 
> ## 요구사항
> - 삭제 시각 기록
> - 논리 삭제된 사용자는 조회·로그인에서 제외
> 
> ## API
> - `DELETE /api/users/{userId}`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-16"></a>

## #16 [Feat] 사용자 물리 삭제

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-28 11:01
- 라벨: `feat` `domain:user`
- 담당자: wongibae
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/16

> ## 개요
> 사용자와 관련 정보를 모두 삭제한다.
> 
> ## 요구사항
> - 구독, 댓글, 좋아요, 조회 기록, 알림, 활동 내역(Mongo)까지 함께 삭제
> 
> ## API
> - `DELETE /api/users/{userId}/hard`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> - [ ] 연관 데이터 삭제 테스트로 검증
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="issue-17"></a>

## #17 [Feat] 관심사 등록 (유사도 80% 검사)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-23 13:46
- 라벨: `feat` `domain:interest`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/17

> ## 개요
> 관심사 이름과 키워드 여러 개를 등록한다.
> 
> ## 요구사항
> - 이름이 기존 관심사와 80% 이상 유사하면 등록 불가 (유사도 알고리즘 팀 결정)
> - 키워드는 1개 이상 여러 개
> 
> ## API
> - `POST /api/interests`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-18"></a>

## #18 [Feat] 관심사 키워드 수정

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-23 18:12
- 라벨: `feat` `domain:interest`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/18

> ## 개요
> 키워드만 수정할 수 있다.
> 
> ## 요구사항
> - 이름은 수정 불가
> 
> ## API
> - `PATCH /api/interests/{interestId}`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-19"></a>

## #19 [Feat] 관심사 삭제

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-23 18:29
- 라벨: `feat` `domain:interest`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/19

> ## 개요
> 관심사를 삭제한다.
> 
> ## 요구사항
> - 구독 정보 등 연관 데이터 처리
> 
> ## API
> - `DELETE /api/interests/{interestId}`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-20"></a>

## #20 [Feat] 관심사 목록 조회

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-24 21:16
- 라벨: `feat` `domain:interest`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/20

> ## 개요
> 검색·정렬·커서 페이지네이션을 지원한다.
> 
> ## 요구사항
> - 검색어: 관심사 이름 또는 키워드 부분 일치
> - 정렬: 이름, 구독자 수 (방향 지정)
> - 커서 페이지네이션
> - 요청자 기준 subscribedByMe 포함
> 
> ## API
> - `GET /api/interests?keyword&orderBy&direction&cursor&after&limit (헤더: Monew-Request-User-ID)`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-21"></a>

## #21 [Feat] 관심사 구독·구독 취소

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-26 11:16
- 라벨: `feat` `domain:interest`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/21

> ## 개요
> 사용자가 관심사를 구독하거나 취소한다.
> 
> ## 요구사항
> - 중복 구독 방지
> - 구독자 수 반영
> - 활동 내역(구독 중인 관심사) 갱신
> 
> ## API
> - `POST /api/interests/{interestId}/subscriptions`
> - `DELETE /api/interests/{interestId}/subscriptions`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-22"></a>

## #22 [Feat] 뉴스 기사 목록 조회

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-11-02 11:29
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/22

> ## 개요
> 검색·필터·정렬·커서 페이지네이션을 지원한다.
> 
> ## 요구사항
> - 검색어: 제목 또는 요약 부분 일치
> - 필터: 관심사, 출처(복수), 날짜 범위 — 모든 조건 AND
> - 정렬: 날짜, 댓글 수, 조회 수 중 1개
> - 커서 페이지네이션
> - 논리 삭제 기사 제외
> - 요청자 기준 viewedByMe 포함
> 
> ## API
> - `GET /api/articles?keyword&interestId&sourceIn&publishDateFrom&publishDateTo&orderBy&direction&cursor&after&limit`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> ## 참고
> sourceIn은 `?sourceIn=NAVER&sourceIn=HANKYUNG` 형태(FE 2.0.2 기준).
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-23"></a>

## #23 [Feat] 뉴스 기사 단건 조회

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-23 08:12
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/23

> ## 개요
> 기사 상세 정보를 조회한다.
> 
> ## 요구사항
> - viewedByMe 포함
> 
> ## API
> - `GET /api/articles/{articleId}`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-24"></a>

## #24 [Feat] 기사 뷰 등록 (조회수)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-21 17:42
- 라벨: `feat` `domain:article`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/24

> ## 개요
> 기사 조회를 기록한다.
> 
> ## 요구사항
> - 같은 사용자가 여러 번 조회해도 1회
> - 조회수 반영
> - 활동 내역(최근 본 기사 10건) 갱신
> 
> ## API
> - `POST /api/articles/{articleId}/article-views`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-25"></a>

## #25 [Feat] 출처 목록 조회

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-10-23 11:38
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/25

> ## 개요
> 수집 출처 목록을 반환한다.
> 
> ## 요구사항
> - NAVER, HANKYUNG, CHOSUN, YEONHAP 등
> 
> ## API
> - `GET /api/articles/sources`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-26"></a>

## #26 [Feat] 뉴스 기사 논리 삭제·물리 삭제

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:25
- 닫힘: 2026-11-02 18:06
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/26

> ## 개요
> 기사를 논리 삭제하거나, 관련 정보와 함께 물리 삭제한다.
> 
> ## 요구사항
> - 논리 삭제: 관련 정보 유지
> - 물리 삭제: 댓글, 좋아요, 조회 기록, 관심사 매핑 함께 삭제 (UI 미제공, 테스트로 검증)
> 
> ## API
> - `DELETE /api/articles/{articleId}`
> - `DELETE /api/articles/{articleId}/hard`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-27"></a>

## #27 [Feat] 댓글 등록

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-21 16:03
- 라벨: `feat` `domain:comment`
- 담당자: joyejun
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/27

> ## 개요
> 기사에 댓글을 등록한다.
> 
> ## 요구사항
> - 기사 댓글 수 반영
> - 활동 내역(최근 작성 댓글 10건) 갱신
> 
> ## API
> - `POST /api/comments`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-28"></a>

## #28 [Feat] 댓글 목록 조회

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-26 15:32
- 라벨: `feat` `domain:comment`
- 담당자: joyejun
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/28

> ## 개요
> 기사별 댓글을 조회한다.
> 
> ## 요구사항
> - 정렬: 날짜, 좋아요 수 중 1개 (등록순은 ASC)
> - 커서 페이지네이션
> - 요청자 기준 likedByMe 포함
> 
> ## API
> - `GET /api/comments?articleId&orderBy&direction&cursor&after&limit`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-29"></a>

## #29 [Feat] 댓글 수정

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-27 09:13
- 라벨: `feat` `domain:comment`
- 담당자: joyejun
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/29

> ## 개요
> 본인이 작성한 댓글만 수정한다.
> 
> ## 요구사항
> - 작성자 검증
> 
> ## API
> - `PATCH /api/comments/{commentId}`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-30"></a>

## #30 [Feat] 댓글 논리 삭제·물리 삭제

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-29 13:55
- 라벨: `feat` `domain:comment`
- 담당자: joyejun
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/30

> ## 개요
> 댓글을 논리 삭제하거나, 관련 정보와 함께 물리 삭제한다.
> 
> ## 요구사항
> - 논리 삭제: 관련 정보 유지, 기사 댓글 수 반영
> - 물리 삭제: 좋아요 등 함께 삭제 (UI 미제공, 테스트로 검증)
> 
> ## API
> - `DELETE /api/comments/{commentId}`
> - `DELETE /api/comments/{commentId}/hard`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-31"></a>

## #31 [Feat] 댓글 좋아요·좋아요 취소

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-30 09:29
- 라벨: `feat` `domain:comment`
- 담당자: joyejun
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/31

> ## 개요
> 댓글에 좋아요를 누르거나 취소한다.
> 
> ## 요구사항
> - 중복 좋아요 방지, 좋아요 수 반영
> - 작성자에게 알림 생성
> - 활동 내역(최근 좋아요 댓글 10건) 갱신
> 
> ## API
> - `POST /api/comments/{commentId}/comment-likes`
> - `DELETE /api/comments/{commentId}/comment-likes`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-32"></a>

## #32 [Feat] 알림 생성 (관심사 기사 등록·댓글 좋아요)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-26 23:10
- 라벨: `feat` `domain:notification`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/32

> ## 개요
> 조건에 맞는 이벤트가 생기면 알림을 만든다.
> 
> ## 요구사항
> - 구독 관심사 관련 기사 등록 시: `[관심사]와 관련된 기사가 N건 등록되었습니다.` / 리소스: 관심사
> - 내 댓글 좋아요 시: `[사용자]님이 나의 댓글을 좋아합니다.` / 리소스: 댓글
> 
> ## 완료 조건
> - [ ] 구독자 다수일 때 생성 성능 확인
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-33"></a>

## #33 [Feat] 알림 목록 조회

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-22 14:21
- 라벨: `feat` `domain:notification`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/33

> ## 개요
> 확인하지 않은 알림만 시간순으로 조회한다.
> 
> ## 요구사항
> - 커서 페이지네이션
> 
> ## API
> - `GET /api/notifications?cursor&after&limit (헤더: Monew-Request-User-ID)`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-34"></a>

## #34 [Feat] 알림 확인·전체 확인

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-22 17:30
- 라벨: `feat` `domain:notification`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/34

> ## 개요
> 알림을 개별 또는 전체 확인 처리한다.
> 
> ## 요구사항
> - 확인 여부 수정
> 
> ## API
> - `PATCH /api/notifications/{notificationId}`
> - `PATCH /api/notifications`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-35"></a>

## #35 [Feat] 사용자 활동 내역 조회

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-26 18:51
- 라벨: `feat` `domain:activity`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/35

> ## 개요
> 사용자별 활동 내역을 조회한다.
> 
> ## 요구사항
> - 사용자 정보, 구독 중인 관심사, 최근 작성 댓글 10, 최근 좋아요 댓글 10, 최근 본 기사 10
> 
> ## API
> - `GET /api/user-activities/{userId}`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-36"></a>

## #36 [Feat] 뉴스 수집 클라이언트 - Naver News API

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-28 16:14
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/36

> ## 개요
> Naver 뉴스 검색 API로 기사를 수집한다.
> 
> ## 요구사항
> - 관심사 키워드로 검색
> - 응답을 공통 기사 모델로 변환
> - API 키는 환경 변수
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-37"></a>

## #37 [Feat] 뉴스 수집 클라이언트 - RSS 3종

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-30 14:20
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/37

> ## 개요
> 한국경제·조선일보·연합뉴스 RSS에서 기사를 수집한다.
> 
> ## 요구사항
> - XML 파싱 → 공통 기사 모델 변환
> - 출처별 피드 URL 설정 분리
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-38"></a>

## #38 [Feat] 기사 수집 처리 (키워드 필터·중복 방지·저장)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-02 16:13
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/38

> ## 개요
> 수집한 기사 중 관심사 키워드를 포함한 것만 저장한다.
> 
> ## 요구사항
> - 관심사 키워드 포함 여부 판정
> - 원본 기사 링크 중복 불가
> - 기사-관심사 연결 저장
> - 저장 후 구독자 알림 생성 연계
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-39"></a>

## #39 [Feat] 기사 수집 배치 (매시간)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-03 15:12
- 라벨: `feat` `batch` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/39

> ## 개요
> 기사 수집을 매시간 배치로 실행한다.
> 
> ## 요구사항
> - Spring Batch Job + 스케줄러
> - 출처 하나가 실패해도 나머지 수집 진행
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-40"></a>

## #40 [Feat] 기사 백업 배치 (날짜 단위 S3)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-29 14:42
- 라벨: `feat` `batch` `domain:backup`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/40

> ## 개요
> 기사 데이터를 날짜 단위로 AWS S3에 백업한다.
> 
> ## 요구사항
> - 매일 배치 실행
> - 날짜별 파일 키 규칙 정의
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-41"></a>

## #41 [Feat] 기사 복구 (S3 백업 vs DB 비교)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-02 11:18
- 라벨: `feat` `domain:backup`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/41

> ## 개요
> 날짜 범위의 백업과 현재 DB를 비교해 유실된 기사만 다시 등록한다.
> 
> ## 요구사항
> - 응답: restoreDate, restoredArticleIds, restoredArticleCount
> 
> ## API
> - `GET /api/articles/restore?from&to`
> - 명세: [Swagger](http://sprint-project-1196140422.ap-northeast-2.elb.amazonaws.com/sb/monew/api/swagger-ui/index.html)
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-42"></a>

## #42 [Feat] 논리 삭제 1일 경과 사용자 물리 삭제 배치

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-02 09:24
- 라벨: `feat` `batch` `domain:user`
- 담당자: wongibae
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/42

> ## 개요
> 논리 삭제 후 1일이 지난 사용자를 완전히 삭제한다.
> 
> ## 요구사항
> - 물리 삭제 시 관련 정보 모두 삭제
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-43"></a>

## #43 [Feat] 확인한 알림 정리 배치 (7일 경과)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-02 14:39
- 라벨: `feat` `batch` `domain:notification`
- 담당자: joyejun
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/43

> ## 개요
> 확인한 알림 중 1주일이 지난 알림을 매일 삭제한다.
> 
> ## 요구사항
> - 매일 배치 실행
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-44"></a>

## #44 [Feat] 활동 내역 MongoDB 조회 모델

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-26 18:51
- 라벨: `feat` `심화` `domain:activity`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/44

> ## 개요
> 활동 내역 조회 시 조인이 많아지는 문제를 MongoDB 역정규화 모델로 해결한다.
> 
> ## 요구사항
> - 활동 내역을 조회용 도메인 모델로 정의해 MongoDB에 저장
> - 구독·댓글·좋아요·기사 조회 시점에 미리 갱신
> - 사용자 삭제 시 문서 정리
> 
> ## 완료 조건
> - [ ] 조회 API가 MongoDB 문서를 반환
> - [ ] 기존 조인 방식 대비 조회 성능 비교 기록
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-45"></a>

## #45 [Feat] Spring Batch 커스텀 메트릭 모니터링

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-03 10:38
- 라벨: `feat` `batch` `심화` `domain:common`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/45

> ## 개요
> 배치 작업 데이터를 커스텀 메트릭으로 정의하고 Actuator로 확인한다.
> 
> ## 요구사항
> - 수집 건수, 실패 건수, 소요 시간 등 메트릭 정의
> - Actuator 엔드포인트 노출
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-46"></a>

## #46 [Feat] 날짜별 로그 S3 적재

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-04 09:13
- 라벨: `feat` `심화` `domain:common`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/46

> ## 개요
> 날짜별 로그 파일을 주기적으로 S3에 업로드한다.
> 
> ## 요구사항
> - 로그 파일 날짜별 롤링
> - 업로드 스케줄
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-47"></a>

## #47 [Infra] CI - PR 테스트 및 커버리지 검사

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-14 14:54
- 라벨: `test` `infra`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/47

> ## 개요
> PR 생성 시 테스트를 실행하고 커버리지를 검사한다.
> 
> ## 요구사항
> - GitHub Actions 워크플로
> - JaCoCo 커버리지 80% 미만 시 실패
> - README 커버리지 배지
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-48"></a>

## #48 [Infra] AWS 인프라 구성

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-10-29 10:14
- 라벨: `infra`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/48

> ## 개요
> 운영 환경을 구성한다.
> 
> ## 요구사항
> - RDS PostgreSQL, MongoDB, S3 버킷, ECR, ECS, IAM 역할
> - 환경 변수·시크릿 관리
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> ## 참고
> 구성안은 팀 배포 다이어그램 참고.
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

**댓글**

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-27 16:44

  > - AWS RDS (PostgreSQL) 인스턴스 생성 및 방화벽(보안 그룹) 세팅 완료
  > - MongoDB Atlas (M0) 클러스터 구축 및 0.0.0.0/0 IP 허용 완료
  > - AWS Parameter Store에 인프라 환경 변수 4종(SecureString) 세팅 완료
  >   - `/monew/prod/MONGO_URI`
  >   - `/monew/prod/RDS_ENDPOINT`
  >   - `/monew/prod/RDS_USERNAME`
  >   - `/monew/prod/RDS_PASSWORD`
  > 
  > 코드 변경 사항이 없는 외부 인프라 세팅 작업이므로 PR 없이 이슈를 닫겠습니다!
  >  #45 이슈에서 애플리케이션 코드와 DB 연동을 진행할 예정입니다.

[↑ 목록으로](#목록)

---

<a id="issue-49"></a>

## #49 [Infra] CD - AWS ECS 자동 배포

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-02 09:10
- 라벨: `infra`
- 담당자: Smil-limS
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/49

> ## 개요
> main 브랜치 병합 시 ECS로 자동 배포한다.
> 
> ## 요구사항
> - 이미지 빌드 → ECR 푸시 → ECS 서비스 업데이트
> 
> ## 완료 조건
> - [ ] 배포 링크로 프론트·API 동작 확인
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-50"></a>

## #50 [Docs] README 작성

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 09:26
- 닫힘: 2026-11-06 09:11
- 라벨: `docs`
- 담당자: wongibae
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/50

> ## 개요
> 가이드의 README 예시 구성으로 작성한다.
> 
> ## 요구사항
> - 팀원 구성(GitHub 링크), 프로젝트 소개·기간, 기술 스택, 팀원별 구현 기능
> - 파일 구조, 배포 링크, 팀 협업 문서 링크, 커버리지 배지
> 
> ## 완료 조건
> 
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> > 요구사항 원문: [모뉴 안내 v2](https://codeit.notion.site/MongoDB-PostgreSQL-v2-3276fd228e8d81c89265f6b5469efbb0)

[↑ 목록으로](#목록)

---

<a id="issue-56"></a>

## #56 [Infra] PR 자동화 (라벨·보드 이동)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 11:30
- 닫힘: 2026-10-14 15:04
- 라벨: `infra`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/56

> ## 개요
> PR과 이슈 상태를 GitHub Projects 보드에 자동 반영한다.
> 
> ## 요구사항
> - PR 변경 경로 기준 domain 라벨 자동 부착
> - PR 생성 시 보드 Status In Review, 머지 시 Done
> 
> ## 완료 조건
> - [ ] 샘플 PR에서 라벨·보드 이동 확인

[↑ 목록으로](#목록)

---

<a id="issue-57"></a>

## #57 [Chore] 코드 포매터와 Git hooks 설정

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 11:30
- 닫힘: 2026-10-14 14:48
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/57

> ## 개요
> 코드 스타일을 자동으로 통일하고 커밋 메시지 규칙을 강제한다.
> 
> ## 요구사항
> - Spotless + palantir-java-format, .editorconfig
> - pre-commit hook: 커밋 전 자동 포맷
> - commit-msg hook: `type: 요약 #이슈번호` 형식 검사
> - Gradle 빌드 시 hooks 자동 설치
> 
> ## 완료 조건
> - [ ] `./gradlew spotlessCheck` 통과
> - [ ] 규칙에 맞지 않는 커밋 메시지 거부 확인

[↑ 목록으로](#목록)

---

<a id="issue-58"></a>

## #58 [Test] 통합 테스트 인프라 (Testcontainers)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 11:30
- 닫힘: 2026-10-14 14:51
- 라벨: `test` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/58

> ## 개요
> 실제 PostgreSQL·MongoDB로 통합 테스트를 실행할 공통 기반을 만든다.
> 
> ## 요구사항
> - Testcontainers PostgreSQL·MongoDB + @ServiceConnection
> - @IntegrationTest 메타 어노테이션, 공통 지원 클래스
> - 팀원이 따라 쓸 수 있는 예시 테스트
> 
> ## 완료 조건
> - [ ] Docker만 켜져 있으면 `./gradlew test` 통과

[↑ 목록으로](#목록)

---

<a id="issue-59"></a>

## #59 [Docs] 온보딩 문서 작성

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 11:30
- 닫힘: 2026-10-14 15:05
- 라벨: `docs` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/59

> ## 개요
> 처음 합류한 팀원이 혼자서 개발 환경을 띄우고 첫 PR까지 올릴 수 있는 문서를 만든다.
> 
> ## 요구사항
> - docs/ONBOARDING.md: 설치 → 실행 → 이슈·브랜치 → TDD 커밋 → PR → 리뷰 대응 → 머지
> - CONTRIBUTING.md에 새 기능 추가 체크리스트
> - 자주 겪는 문제 해결 방법
> 
> ## 완료 조건
> - [ ] 문서만 보고 로컬 실행·첫 PR 가능

[↑ 목록으로](#목록)

---

<a id="issue-78"></a>

## #78 [Docs] dev 머지 방식(Squash) 변경 문서 반영

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 14:32
- 닫힘: 2026-10-14 15:08
- 라벨: `docs` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/78

> ## 개요
> `dev` 머지 방식을 Rebase and merge에서 **Squash and merge**로 바꿨으나, 문서에는 아직 Rebase 기준으로 안내되어 있습니다.
> 
> ## 변경 배경
> - 스택 PR에서 Rebase 머지 후 다음 PR이 `rebase conflict`로 머지 불가 → Squash 전용으로 변경
> - 레포 설정: Squash만 허용, 룰셋 이름 `dev-rebase-only` → `dev-squash-only`
> 
> ## 할 일
> - [ ] `CONTRIBUTING.md` 브랜치 표·룰셋 설명·머지 규칙을 Squash 기준으로 수정
> - [ ] `docs/ONBOARDING.md` 7번 "리뷰 반영과 머지" 수정
> - [ ] "Update branch" 버튼(merge 커밋 생성) 대신 rebase로 최신화하도록 안내

[↑ 목록으로](#목록)

---

<a id="issue-80"></a>

## #80 [Chore] push 전 로컬 빌드 검사 (pre-push hook)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 15:50
- 닫힘: 2026-10-14 16:04
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/80

> ## 개요
> push 전에 로컬에서 빌드·테스트를 돌려, CI에서 깨질 코드가 원격에 올라가지 않도록 합니다.
> 
> ## 할 일
> - [ ] `.githooks/pre-push` 추가: `./gradlew build` 실행, 실패하면 push 중단
> - [ ] Docker가 꺼져 있으면 Testcontainers 테스트가 실패하므로 안내 메시지 출력
> - [ ] 브랜치 삭제 push는 검사 생략
> - [ ] `CONTRIBUTING.md`에 Git hooks 동작 안내 추가
> 
> ## 참고
> - hooks 경로는 빌드 시 `installGitHooks`가 `.githooks`로 자동 설정 (#57)
> - 긴급 시 `git push --no-verify`로 건너뛸 수 있음 (CI는 그대로 검사)

[↑ 목록으로](#목록)

---

<a id="issue-82"></a>

## #82 [Docs] dev 머지 방식 Rebase 복귀 문서 반영

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-14 18:36
- 닫힘: 2026-10-14 18:40
- 라벨: `docs` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/82

> ## 개요
> `dev` 머지 방식을 Squash and merge에서 다시 **Rebase and merge**로 되돌립니다. (#78에서 Squash로 바꿨던 문서를 원복)
> 
> ## 배경
> - Squash로 바꾼 이유였던 스택 PR(#69~#76)은 모두 머지 완료
> - PR의 TDD 단계 커밋(Red/Green/Refactor)을 `dev` 히스토리에 그대로 남기기 위해 Rebase로 복귀
> 
> ## 할 일
> - [ ] 레포 설정: Rebase만 허용, 룰셋 `dev-squash-only` → `dev-rebase-only`
> - [ ] `CONTRIBUTING.md` 브랜치 표·룰셋 설명·머지 규칙을 Rebase 기준으로 수정
> - [ ] `docs/ONBOARDING.md` 7번 "리뷰 반영과 머지" 수정
> - [ ] Update branch 버튼 금지 안내는 유지 (merge 커밋이 섞이면 rebase 머지 불가)

[↑ 목록으로](#목록)

---

<a id="issue-92"></a>

## #92 [Chore] QueryDSL·PasswordEncoder 공통 설정

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-21 08:58
- 닫힘: 2026-10-21 09:11
- 라벨: `chore` `domain:common`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/92

> ## 📄 개요
> 도메인 작업에서 공통으로 필요한 QueryDSL `JPAQueryFactory` 빈과 비밀번호 암호화 `PasswordEncoder` 빈을 미리 추가한다.
> 
> ## ✅ 작업 범위
> - [ ] `global/config/QuerydslConfig` — `JPAQueryFactory` 빈 등록 (커서 목록 조회 QueryDSL 구현용)
> - [ ] `global/config/PasswordEncoderConfig` — `BCryptPasswordEncoder` 빈 등록 (회원가입 #12 비밀번호 암호화용)
> - [ ] `build.gradle` — `spring-security-crypto` 의존성 추가
> 
> ## 🙋 참고 사항
> - 노션 모듈 개발 가이드 3-3장 "아직 없는 공통 설정"
> - 같은 설정을 도메인별로 중복 생성하지 않도록 공통에서 먼저 추가

[↑ 목록으로](#목록)

---

<a id="issue-117"></a>

## #117 [Feat] 댓글 모듈 연동용 기사 API 구현

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 완료
- 생성: 2026-10-22 16:52
- 닫힘: 2026-10-22 17:22
- 라벨: `feat` `domain:article`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/117

> ## 개요
> 댓글 등록에 필요한 기사 모듈 API를 제공한다.
> 
> ## 작업 내용
> - [ ] ArticleQueryApi.exists: 삭제되지 않은 기사 존재 여부 확인
> - [ ] ArticleCommandApi.increaseCommentCount: 댓글 수 원자적 증가
> - [ ] 테스트 작성
> 
> ## 관련 이슈
> - #27

[↑ 목록으로](#목록)

---

<a id="issue-154"></a>

## #154 [Feat] 사용자 물리 삭제 시 기사 조회 기록 삭제

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-29 14:49
- 닫힘: 2026-10-29 18:25
- 라벨: `feat` `domain:article`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/154

> ## 개요
> 사용자 물리 삭제(`UserDeletedEvent`) 시 해당 사용자의 기사 조회 기록(`article_views`)을 삭제합니다.
> 
> ## 요구사항
> - article 모듈에 `UserDeletedEvent` 리스너 추가 (`ArticleViewUserDeletedHandler`)
> - `ArticleViewRepository`에 userId 기준 벌크 삭제 쿼리 추가 (`@Modifying` + `@Query`)
> - 다른 모듈 핸들러와 동일하게 `@EventListener` + `@Transactional` (사용자 삭제와 같은 트랜잭션, 실패 시 함께 롤백)
> - 기사 `viewCount`는 감소시키지 않음 (10/27 결정)
> 
> ## API
> - 없음 (#16 `DELETE /api/users/{userId}/hard`의 후속 처리)
> 
> ## 완료 조건
> - [ ] 이벤트 발행 시 해당 사용자의 조회 기록만 삭제
> - [ ] 다른 사용자의 조회 기록·기사 `viewCount` 유지
> - [ ] 단위/통합 테스트 작성 (Red-Green-Refactor 단계별 커밋)
> - [ ] PR 리뷰 Approve 후 Merge
> 
> ## 참고
> - #16 사용자 물리 삭제, #142 (`UserDeletedEvent` 발행)

[↑ 목록으로](#목록)

---

<a id="issue-155"></a>

## #155 [Fix] 댓글 목록 조회 시 PropertyReferenceException(500) 발생

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-10-29 15:22
- 닫힘: 2026-10-30 13:16
- 라벨: `domain:comment` `fix`
- 담당자: joyejun
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/155

> ## 버그 요약
> 
> - 댓글 목록 조회(`GET /api/comments`)가 항상 500 에러를 반환합니다.
> 
> ## 재현 방법
> 
> 1. local 프로필로 앱 실행
> 2. 기사 상세 화면 진입 (또는 `GET /api/comments?articleId={id}` 호출)
> 3. 서버 로그에서 `PropertyReferenceException` 확인
> 
> ## 기대 결과
> 
> - 기사별 댓글이 정렬·커서 페이지로 조회된다.
> 
> ## 실제 결과
> 
> - `CommentService.search` → `commentRepository.findByArticleId(...)` 호출 시 예외 발생, 500 응답
> 
> ## 에러 로그
> 
> ```
> org.springframework.data.core.PropertyReferenceException: No property 'comment' found for type 'Comment'; Did you mean 'content'
>     at org.springframework.data.jpa.repository.query.JpaQueryCreator.doSelect(JpaQueryCreator.java:304)
>     ...
>     at jdk.proxy2/jdk.proxy2.$Proxy198.findByArticleId(Unknown Source)
>     at com.sprint.monew.comment.application.CommentService.search(CommentService.java:80)
>     at com.sprint.monew.comment.web.CommentController.readAll(CommentController.java:51)
> ```
> 
> ## 원인
> 
> - `CommentRepository extends JpaRepository<Comment, UUID>, CommentQueryRepository` 구조인데, `0efac0b`(댓글 레포지토리 패키지 구조 정리)에서 인터페이스는 `comment/domain/repository`, 구현은 `comment/infra/CommentQueryRepositoryImpl`로 분리됨
> - Spring Data 4는 다른 패키지의 `Impl`을 프래그먼트로 자동 연결하지 않음 → `findByArticleId`를 파생 쿼리로 해석 → 반환 타입 `CommentSearchResult`의 `comment` 필드를 엔티티 속성으로 찾다가 실패
> - `CommentServiceTest`는 리포지토리를 mock, `CommentQueryRepositoryImplIntegrationTest`는 Impl을 직접 주입해서 테스트로 잡히지 않음
> 
> ## 수정 방법
> 
> - [ ] `CommentRepository`에서 `CommentQueryRepository` 상속 제거
> - [ ] `CommentService`에 `CommentQueryRepository`를 따로 주입해 `findByArticleId` 호출 (`CommentQueryRepositoryImpl`은 `@Repository`라 바로 주입됨)
> - [ ] `CommentServiceTest`의 `commentRepository.findByArticleId` mock을 `commentQueryRepository`로 변경
> - [ ] 실제 컨텍스트로 댓글 목록 조회를 한 번 호출하는 통합 테스트 추가 (재발 방지)
> 
> > 다른 모듈(article 등)은 이미 `QueryRepository`를 따로 주입하는 방식이라, 같은 패턴으로 맞추면 됩니다.
> 
> ## 관련 항목
> 
> - 관련 Issue: #30
> - 관련 PR: #153 (댓글 좋아요, 같은 파일 수정 가능성)

[↑ 목록으로](#목록)

---

<a id="issue-166"></a>

## #166 [Fix] 기사 수집 시 키워드 대소문자 불일치로 관심사 매핑 누락

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-11-02 13:41
- 닫힘: 2026-11-02 14:37
- 라벨: `domain:article` `fix`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/166

> ## 버그 요약
> 
> - 관심사 키워드가 소문자(`ai`, `claude`, `gpt`)일 때, 대문자로 표기된 기사(`AI`, `Claude`, `GPT`)가 관심사와 매핑되지 않고 저장됩니다.
> 
> ## 재현 방법
> 
> 1. 키워드 `ai`, `claude`, `gpt`로 관심사 등록
> 2. `POST /api/dev/articles/collect`로 기사 수집
> 3. 대시보드 전체 목록과 해당 관심사 선택 목록 비교
> 
> ## 기대 결과
> 
> - 키워드가 제목·요약에 포함된 기사는 대소문자와 관계없이 관심사에 매핑된다.
> 
> ## 실제 결과
> 
> - 네이버 검색은 대소문자 구분 없이 결과를 반환하지만, `ArticleCollectService`의 키워드 비교(`String.contains`)는 대소문자를 구분해 매핑이 생성되지 않음
> - 매핑 없는 NAVER 기사 274건 저장 → 전체 목록에는 보이고 관심사 선택 시에는 보이지 않음
> 
> ## 수정 내용
> 
> - `ArticleCollectService` RSS 키워드 필터, 관심사 매핑 루프의 비교를 `toLowerCase(Locale.ROOT)` 기준으로 변경
> 
> ## 관련 항목
> 
> - 관련 Issue: #38
> - 관련 PR: #162

[↑ 목록으로](#목록)

---

<a id="issue-168"></a>

## #168 [Fix] 네이버 기사 원문 링크 누락 시 수집 전체 실패

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 완료
- 생성: 2026-11-02 15:23
- 닫힘: 2026-11-02 16:08
- 라벨: `domain:article` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/168

> ## 버그 요약
> 
> - 네이버 뉴스 응답의 `originallink`가 `null` 또는 빈 값이면 `ARTICLE_SOURCE_URL_REQUIRED`가 발생해 정상 기사를 포함한 수집 전체 저장이 실패합니다.
> 
> ## 재현 방법
> 
> 1. 로컬 DB에 관심사와 검색 키워드를 등록합니다.
> 2. 네이버 뉴스 응답에 `originallink`가 `null` 또는 빈 문자열인 항목이 포함된 상태를 준비합니다. 실제 누락 응답 또는 테스트용 응답으로 재현합니다.
> 3. `POST /api/dev/articles/collect`로 기사 수집을 실행합니다.
> 4. HTTP 400 응답과 `ARTICLE_SOURCE_URL_REQUIRED` 오류를 확인합니다.
> 
> ## 기대 결과
> 
> - 원문 링크가 누락된 개별 항목 때문에 다른 정상 기사까지 저장에 실패하지 않습니다.
> - `originallink` 누락 시 `link`를 대체 URL로 사용할지, 해당 기사를 제외할지 처리 정책을 명시하고 적용합니다.
> - 사용할 수 있는 URL이 없는 항목은 출처·제목을 로그로 남기고 제외하여 정상 기사 처리를 계속합니다.
> - 기사 원문 URL 필수 검증과 URL 중복 방지는 유지합니다.
> - `null`·빈 문자열·공백 URL 및 정상 기사가 섞인 응답을 테스트해 정상 기사 저장과 알림 집계를 확인합니다.
> 
> ## 실제 결과
> 
> - `NaverNewsClient`가 응답의 `originallink`를 검증 없이 `RawArticle.sourceUrl`로 전달합니다.
> - 기사 생성 시 원문 URL 필수 검증에서 `ArticleSourceUrlRequiredException`이 발생합니다.
> - 수집 서비스 전체가 하나의 트랜잭션이므로 정상 항목까지 함께 저장되지 않고 알림 생성도 진행되지 않습니다.
> - 현재 오류 로그에는 누락된 항목의 출처·제목이 없어 문제 항목을 식별하기 어렵습니다.
> - PR #167에서는 이 원문 링크 누락 문제를 수정 범위에서 제외했습니다.
> 
> ## 에러 로그
> 
> ```json
> {
>   "code": "ARTICLE_SOURCE_URL_REQUIRED",
>   "message": "기사 원본 URL은 필수입니다.",
>   "details": {},
>   "exceptionType": "ArticleSourceUrlRequiredException",
>   "status": 400
> }
> ```
> 
> ## 관련 항목
> 
> - 관련 Issue: #38, #166
> - 관련 PR: #162, #167

[↑ 목록으로](#목록)

---

<a id="issue-171"></a>

## #171 [Fix] 댓글·기사·사용자 삭제 시 다른 사용자 활동 내역에 삭제된 항목이 남음

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-11-03 09:12
- 닫힘: 2026-11-03 10:47
- 라벨: `domain:activity` `fix`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/171

> ## 버그 요약
> 
> - 댓글·기사·사용자가 삭제돼도 **다른 사용자**의 활동 내역(MongoDB `user_activities`)에 삭제된 항목이 그대로 남습니다.
> 
> ## 재현 방법
> 
> 1. 사용자 A가 댓글을 작성하고, 사용자 B가 그 댓글에 좋아요
> 2. 사용자 A가 댓글 삭제 (`DELETE /api/comments/{commentId}`)
> 3. 사용자 B의 활동 내역 조회 (`GET /api/user-activities/{B}`) → `commentLikes`에 삭제된 댓글이 남아 있음
> 
> ## 기대 결과
> 
> - 삭제된 댓글·기사는 누구의 활동 내역에도 남지 않는다.
> 
> ## 실제 결과
> 
> `UserActivityMongoWriter`는 이벤트를 받은 사용자 문서 하나만 수정하기 때문에, 다른 사용자 문서에 들어 있는 항목이 정리되지 않습니다.
> 
> | 경우 | 남는 데이터 | 원인 |
> |---|---|---|
> | 댓글 삭제 (논리·물리) | 그 댓글에 좋아요한 사용자들의 `commentLikes` | `onCommentDeleted` → `removeComment`가 작성자 문서의 `comments`만 정리 |
> | 기사 물리 삭제 | 그 기사를 본 사용자들의 `articleViews`, 그 기사 댓글에 좋아요한 사용자들의 `commentLikes` | activity가 `ArticleDeleteEvent`(#170)를 구독하지 않음 |
> | 사용자 물리 삭제 | 그 사용자 댓글에 좋아요한 사용자들의 `commentLikes`, 그 사용자가 좋아요했던 댓글 작성자의 `comments.likeCount` | `CommentUserDeletedHandler`가 댓글·좋아요를 지우면서 `CommentDeletedEvent`·`CommentUnlikedEvent`를 발행하지 않음 |
> 
> ## 수정 내용
> 
> - activity에서 `updateMulti` + `pull`로 모든 문서를 정리
>   - 댓글 삭제: `commentLikes.commentId` 기준
>   - 기사 물리 삭제: `ArticleDeleteEvent` 구독, `articleViews.articleId`·`commentLikes.articleId` 기준
>   - 사용자 물리 삭제: `commentLikes.commentUserId` 기준 (likeCount 보정은 범위 검토)
> 
> ## 관련 항목
> 
> - 관련 Issue: #35, #44
> - 관련 PR: #170
> 
> 
> ## 추가 작업
> 
> ### 시연용 수동 백업 API
> - `POST /api/dev/articles/backup?date=yyyy-MM-dd`: 스케줄러와 같은 `articleBackupJob`을 지정한 날짜로 실행하고 Job 상태(`COMPLETED` 등)를 응답
> - Swagger는 `ArticleBackupDemoApiDocs`(태그 `시연용`)로 분리, 배포 환경에서도 유지
> - `requestedAt` 파라미터로 같은 날짜 재실행 가능 → 같은 날짜로 다시 실행하면 그 날짜 S3 백업 파일이 현재 DB 기준으로 덮어써지므로 시연 시 주의
> 
> ### 테스트 보강 (CI 커버리지 80% 기준 충족)
> - 활동 내역: 삭제 정리 Writer 3종(실제 Mongo), Projector 신규 호출·전체 리스너 예외 처리
> - 백업: `S3FileStorage`(S3Client mock), `ArticleBackupApiService` 통합, 백업 Job 실행 통합, `ArticleBackupScheduler`, 시연용·복구 컨트롤러
> - 로컬 결과: 전체 테스트 통과, 커버리지 명령어 77.5% → 83.0%, 라인 77.1% → 82.6%
> 
> ### 알려진 한계
> - 탈퇴한 사용자가 누른 좋아요가 상대 댓글의 `comments.likeCount`에 남는 문제는 comment 모듈 이벤트 발행이 필요해 범위에서 제외

[↑ 목록으로](#목록)

---

<a id="issue-177"></a>

## #177 [Fix] 명세에 없는 요청자 헤더를 필수로 받아 댓글 삭제·닉네임 수정 실패

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-11-03 14:42
- 닫힘: 2026-11-03 15:19
- 라벨: `domain:common` `domain:user` `domain:comment` `fix`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/177

> ## 버그 요약
> 
> - 원본 Swagger 명세에는 요청자 헤더(`Monew-Request-User-ID`)가 없는 API 5개를 서버가 헤더 필수로 받아, 프론트에서 댓글 삭제·닉네임 수정이 400(`MissingRequestHeaderException`)으로 실패합니다.
> 
> ## 재현 방법
> 
> 1. 프론트에서 본인 댓글 삭제 (또는 닉네임 수정)
> 2. 서버 로그: `요청 처리 실패 - status: 400, type: MissingRequestHeaderException`
> 
> ## 기대 결과
> 
> - 명세대로 헤더 없이 요청해도 수정·삭제가 처리된다.
> 
> ## 실제 결과
> 
> | API | 명세 | 서버 | 프론트 |
> |---|---|---|---|
> | `PATCH /api/users/{userId}` | 헤더 없음 | 필수 | 안 보냄 → 실패 |
> | `DELETE /api/comments/{commentId}` | 헤더 없음 | 필수 | 안 보냄 → 실패 |
> | `DELETE /api/comments/{commentId}/hard` | 헤더 없음 | 필수 | 호출 없음 |
> | `DELETE /api/users/{userId}` | 헤더 없음 | 필수 | 호출 없음 |
> | `DELETE /api/users/{userId}/hard` | 헤더 없음 | 필수 | 호출 없음 |
> 
> - 본인 확인을 위해 추가한 `@RequestUserId`가 헤더가 없으면 `MissingRequestHeaderException`을 던짐
> 
> ## 수정 내용
> 
> - `@RequestUserId(required = false)` 옵션 추가: 헤더가 없으면 `null` 주입 (형식 오류는 기존대로 400)
> - 위 5개 API에만 선택 입력 적용
> - 서비스는 요청자가 있을 때만 본인 확인, 없으면 명세대로 처리
> 
> ## 관련 항목
> 
> - 관련 Issue: #13, #14, #15, #16, #30
> - 관련 PR:

[↑ 목록으로](#목록)

---

<a id="issue-179"></a>

## #179 [Feat]RSS 대용량 기사 수집

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 완료
- 생성: 2026-11-03 16:50
- 닫힘: 2026-11-04 13:43
- 라벨: `feat`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/179

> ## 개요
> RSS 수집 대상을 전체뉴스 피드에서 분야별 피드까지 확장해 한 번에 수집하는 기사 수를 늘린다.
> 
> ## 요구사항
> - RSS 요청 수를 수집 1회당 **3회 → 36회**로 확대한다.
> 
> | 출처 | 기존 수집 | 개선 목표 |
> |---|---|---|
> | 한국경제 | 피드 1개 / 약 50건 | 피드 12개 / 약 550건 |
> | 조선일보 | 피드 1개 / 약 100건 | 피드 9개 / 약 820건 |
> | 연합뉴스 | 피드 1개 / XML 오류 시 수집 실패 | 피드 15개 / 약 1,165건 |
> 
> > 기대 수량은 확인한 피드 응답을 기준으로 한 URL 중복 제거 후 후보 기사 수이며, 관심사 키워드 필터링·기존 DB 기사 제외 후 실제 저장 수량은 달라진다.
> 
> - 비디오·영문 피드는 제외한다.
> - 피드 하나가 실패해도 나머지 피드는 계속 수집한다.
> - 관심사 키워드 필터링 및 기사 URL 중복 제거를 적용한다.
> 
> ## 완료 조건
> 
> - [ ] 언론사별 RSS URL 목록 설정 및 다중 피드 수집 구현
> - [ ] 일부 피드 실패 시 나머지 기사 수집 여부 확인
> - [ ] 수집 전후 후보 기사 수 및 신규 저장 건수 비교
> - [ ] 단위/통합 테스트 작성
> - [ ] PR 리뷰 Approve 후 Merge

[↑ 목록으로](#목록)

---

<a id="issue-181"></a>

## #181 [Refactor] 기사 목록 날짜순 조회 인덱스 추가 및 커서 조건 개선

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-11-04 10:42
- 닫힘: 2026-11-04 13:25
- 라벨: `domain:article` `refactor`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/181

> ## 📄 개요
> 기사 목록 조회(`GET /api/articles`, 날짜순)에 정렬 인덱스를 추가하고 커서 조건을 row-value 비교로 바꿔 데이터가 늘어도 응답 시간이 일정하게 유지되도록 합니다.
> 
> ## ⚠️ 현재 문제점
> - `articles`에 PK와 `source_url` 유니크 인덱스만 있어 목록 조회가 전체 스캔 + 정렬(Parallel Seq Scan → top-N heapsort)로 실행됩니다.
> - 커서 조건이 `a < x OR (a = x AND (b < y OR (b = y AND c < z)))` 형태라 인덱스가 있어도 커서 위치를 바로 찾지 못하고 앞 페이지를 다 훑습니다.
> 
> 로컬 측정 (중앙값, ms):
> 
> | 기사 수 | 첫 페이지 (전 → 후) | 중간 페이지, 인덱스 + 기존 OR 커서 | 중간 페이지, 인덱스 + row-value 커서 |
> |---|---|---|---|
> | 1만 | 1.635 → 0.051 | 0.554 | 0.040 |
> | 10만 | 12.546 → 0.042 | 5.976 | 0.045 |
> | 50만 | 35.248 → 0.036 | 33.385 | 0.056 |
> 
> ## 🔧 개선 방향
> - `Article`에 `(published_date DESC, created_at DESC, id DESC)` 인덱스 선언
> - `ArticleQueryRepositoryImpl.cursorAfter`의 날짜순 커서를 `(published_date, created_at, id) < (?, ?, ?)` row-value 비교로 변경 (오름차순은 `>`)
> - 운영 DB는 `ddl-auto: validate`라 인덱스를 직접 생성 (`create index concurrently`)
> 
> ## ✅ 작업 범위
> - [ ] 엔티티 인덱스 선언
> - [ ] 날짜순 커서 조건 row-value 비교로 변경
> - [ ] 커서 페이지 이어짐 테스트 (오름차순·내림차순, 같은 날짜 경계)
> - [ ] 운영 RDS 인덱스 생성
> 
> ## 🙋 참고 사항
> - 응답 결과와 순서는 그대로이고 조회 방식만 바뀝니다.
> - 댓글 수·조회 수 정렬은 범위에서 제외합니다.

[↑ 목록으로](#목록)

---

<a id="issue-183"></a>

## #183 [Feat] 네이버 뉴스 키워드당 기사 수집량 100건 → 1,000건 확대

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 완료
- 생성: 2026-11-04 11:44
- 닫힘: 2026-11-06 10:34
- 라벨: `feat`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/183

> ## 개요
> 네이버 뉴스 수집량을 키워드당 최대 **100건 → 1,000건**으로 확대한다.
> 
> ## 요구사항
> - 최신순(`sort=date`) 정렬을 유지하고, 페이지네이션으로 기사 수집 범위를 늘린다.
> 
> | 구분 | 기존 수집 | 개선 목표 |
> |---|---|---|
> | 키워드당 수집량 | 최대 100건 | 최대 1,000건 |
> | 키워드당 API 요청 수 | 1회 | 최대 10회 |
> 
> - 요청당 `display=100`을 유지하고, `start=1, 101, 201, …, 901` 순서로 요청한다.
> - 원본 응답의 기사 목록이 비어 있거나 100건 미만이면 해당 키워드의 추가 페이지 요청을 종료한다.
> - 기존 원문 링크 누락 처리, 기사 URL 중복 제거 및 관심사 키워드 매핑을 유지한다.
> - 페이지 수집 실패 시 키워드·시작 위치·예외 원인을 로그로 확인할 수 있도록 한다.
> 
> > 1,000건은 이번 기능의 키워드당 수집 목표 상한이다. 여러 키워드에 같은 기사가 검색될 수 있으며, URL 중복 제거·관심사 매핑·기존 DB 기사 제외 후 실제 신규 저장 건수는 달라진다.
> 
> ## API
> - 기존 `POST /api/dev/articles/collect`와 정기 수집 배치에 동일하게 적용한다.
> 
> ## 완료 조건
> - [ ] 네이버 뉴스 키워드별 페이지네이션 구현
> - [ ] 검색 결과가 충분할 때 10회 요청으로 최대 1,000건 수집 확인
> - [ ] 검색 결과 부족 시 조기 종료 및 키워드 간 기사 URL 중복 처리 확인
> - [ ] 페이지 실패 로그 및 기존 링크 누락 처리 확인
> - [ ] 단위/통합 테스트 작성
> - [ ] PR 리뷰 Approve 후 Merge
> 
> ## 참고
> - 관련 Issue: #38, #179
> - [네이버 뉴스 검색 API 공식 문서](https://api.ncloud-docs.com/docs/naver-api-hub-search-news)

[↑ 목록으로](#목록)

---

<a id="issue-191"></a>

## #191 [Refactor] 네이버 기사 수집을 5,000건 단위로 저장·커밋

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: 🟢 열림
- 생성: 2026-11-07 20:34
- 라벨: `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/191

> ## 📄 개요
> 네이버 기사를 키워드별로 받아 수집 중에 나눠 저장해, 대량 기사 수집 시 메모리 최고 사용량을 줄입니다.
> 
> ## ⚠️ 현재 문제점
> 기존에는 모든 키워드의 네이버 기사 후보를 하나의 리스트에 모은 뒤 한 트랜잭션으로 매핑·저장했습니다. 키워드 100개에서 각각 1,000건을 받으면 후보 10만 건을 한꺼번에 보관하게 됩니다. 이로 인해 배포서버의 메모리가 압박을 받게되며 서버가 뻗게 됩니다.
> 
> ## 🔧 개선 방향
> 키워드 하나의 응답을 받을 때마다 저장 버퍼에 추가하고, 후보가 5,000건에 도달하면 기사와 관심사 매핑을 별도 트랜잭션으로 저장합니다. 커밋 후 버퍼를 비우고 다음 묶음을 처리합니다. 마지막 네이버 잔여분은 필터링된 RSS 기사와 함께 저장합니다.
> 
> ## ✅ 작업 범위
> - [x] 네이버 기사 수집을 키워드별 호출로 변경하고 5,000건마다 저장 호출
> - [x] 정각 배치와 수동 수집에서 저장 호출별로 트랜잭션이 열리도록 구성
> - [x] 키워드별 호출을 반영한 수집 서비스·컨트롤러 테스트 통과
> - [ ] 로컬 PostgreSQL에서 후속 묶음 실패 시 앞서 커밋한 기사와 매핑이 남는지 확인
> - [ ] 동일한 대량 입력으로 변경 전후의 저장 건수, 처리 시간, 메모리 최고치 비교
> 
> ## 🙋 참고 사항
> - 관련 이슈 #183, #39
> - 같은 관심사에 대해 여러 묶음에서 신규 기사가 저장될 경우 알림 발행 단위 확인

[↑ 목록으로](#목록)

---

<a id="issue-194"></a>

## #194 [Docs] 모뉴 README 개편

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 완료
- 생성: 2026-11-09 00:05
- 닫힘: 2026-11-09 13:07
- 라벨: `docs`
- 담당자: rladjwls02
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/194

> ## 작업 내용
> 
> 모뉴를 처음 보는 사람이 서비스의 목적을 파악하고 로컬에서 실행할 수 있도록 README를 정리합니다.
> 
> - 프로젝트 소개, 서비스 화면, 빠른 시작을 앞에 배치합니다.
> - 로컬 기동 확인과 기사 출처 조회 예시를 추가합니다.
> - 시스템 구성과 기술 사례를 정리하고 측정 조건과 구현 링크를 연결합니다.

[↑ 목록으로](#목록)

---

<a id="issue-198"></a>

## #198 [Refactor] 활동 내역 이벤트 파이프라인 신뢰성·성능 개선

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 완료
- 생성: 2026-11-12 09:18
- 닫힘: 2026-11-12 14:21
- 라벨: `심화` `domain:activity` `refactor`
- 담당자: kim-yejunn
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/issues/198

> ## 📄 개요
> 활동 내역(MongoDB `user_activities`) 갱신 파이프라인의 이벤트 유실, 전체 스캔, 순서 역전 문제를 해결합니다.
> 
> ## ⚠️ 현재 문제점
> - `UserActivityProjector`가 실패 시 로그만 남겨, Mongo 장애 동안 발생한 활동 내역이 영구 유실됩니다.
> - `AFTER_COMMIT` 리스너가 요청 스레드에서 동기로 실행되어 쓰기 API 응답이 Mongo 갱신만큼 지연됩니다.
> - `user_activities`에 인덱스가 없어 `removeCommentLikeFromAll`, `removeArticleViewFromAll`, `removeInterestFromAll`, `removeCommentLikesOfUserFromAll`이 컬렉션 전체를 스캔(COLLSCAN)합니다.
> - `updateCommentLikeCount`가 이벤트의 스냅샷 값을 그대로 덮어써, 좋아요/취소 이벤트 순서가 뒤바뀌면 오래된 값이 반영됩니다.
> 
> ## 🔧 개선 방향
> - 배열 필드 multikey 인덱스 추가
> - Transactional Outbox: 같은 트랜잭션에 outbox 저장 → `@Scheduled` relay(`FOR UPDATE SKIP LOCKED`), 백오프 재시도, 실패 누적 시 DLQ 상태
> - 이벤트 id 기반 멱등 처리, 버전 조건으로 순서 역전 방지
> - PostgreSQL 원본 기준 정합성 보정 배치
> 
> ## ✅ 작업 범위
> - [ ] 기준 수치 측정 (사용자 10만: explain docsExamined, 쓰기 API p95, Mongo 장애 시 유실 건수)
> - [ ] multikey 인덱스 추가 및 측정
> - [ ] Outbox 테이블·저장·relay 구현
> - [ ] 멱등 처리 / 순서 역전 방지
> - [ ] 정합성 보정 배치
> - [ ] 개선 후 동일 조건 재측정
> 
> ## 🙋 참고 사항
> - 응답 형식·API 명세는 변경하지 않습니다.
> - relay는 DB 폴링 방식으로 구현하고, CDC·메시지 브로커는 확장안으로만 기록합니다.

[↑ 목록으로](#목록)

---
