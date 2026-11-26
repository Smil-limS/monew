# MoNew — Pull Request

> 원본 레포지토리 https://github.com/SB14-GoS/sb14-monew-team01 의 Pull Request 기록을 2026-11-26에 보관한 사본입니다. 원본이 비공개로 바뀌거나 삭제되어도 볼 수 있도록 이 레포에 함께 저장했습니다. 작성자·날짜는 원본 기준(KST)이고, 본문과 댓글은 원문 그대로 옮겼습니다.

[← 기록 목차로](README.md)

## 목록

| # | 제목 | 작성자 | 브랜치 | 상태 | 생성일 |
|---|---|---|---|---|---|
| [#51](#pr-51) | [Chore] CODEOWNERS 승인 조건과 rebase 머지 규칙 | kim-yejunn | `feature/#10-codeowners` → `dev` | ✅ 병합 | 2026-10-14 |
| [#52](#pr-52) | [Chore] dev → main: 협업 설정 반영 | kim-yejunn | `dev` → `main` | ✅ 병합 | 2026-10-14 |
| [#53](#pr-53) | [Docs] 브랜치별 머지 방식 명시 | kim-yejunn | `docs/#10-merge-strategy` → `dev` | ✅ 병합 | 2026-10-14 |
| [#54](#pr-54) | [Chore] 프로젝트 초기 세팅 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#55](#pr-55) | [Docs] main 반영 방식 fast-forward로 변경 | kim-yejunn | `docs/#10-main-fast-forward` → `dev` | ✅ 병합 | 2026-10-14 |
| [#60](#pr-60) | [Chore] 로컬 DB docker-compose 구성 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#61](#pr-61) | [Chore] 코드 포매터와 Git hooks 설정 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#62](#pr-62) | [Test] Testcontainers 통합 테스트 인프라 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#63](#pr-63) | [Infra] PR CI와 테스트 커버리지 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#64](#pr-64) | [Feat] BaseEntity와 논리 삭제 공통 엔티티 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#65](#pr-65) | [Infra] PR 자동 라벨링 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#66](#pr-66) | [Docs] 온보딩 가이드와 새 기능 체크리스트 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#67](#pr-67) | [Chore] 제공 프론트엔드 정적 리소스 연동 | kim-yejunn |  | ⛔ 닫힘(미병합) | 2026-10-14 |
| [#68](#pr-68) | [Chore] 프로젝트 초기 세팅 | kim-yejunn | `feature/#1-project-setup` → `dev` | ✅ 병합 | 2026-10-14 |
| [#69](#pr-69) | [Chore] 로컬 DB docker-compose 구성 | kim-yejunn | `chore/#2-docker-compose` → `dev` | ✅ 병합 | 2026-10-14 |
| [#70](#pr-70) | [Chore] 코드 포매터와 Git hooks 설정 | kim-yejunn | `chore/#57-formatter-hooks` → `dev` | ✅ 병합 | 2026-10-14 |
| [#71](#pr-71) | [Test] Testcontainers 통합 테스트 인프라 | kim-yejunn | `test/#58-testcontainers` → `dev` | ✅ 병합 | 2026-10-14 |
| [#72](#pr-72) | [Infra] PR CI와 테스트 커버리지 | kim-yejunn | `infra/#47-ci` → `dev` | ✅ 병합 | 2026-10-14 |
| [#73](#pr-73) | [Feat] BaseEntity와 논리 삭제 공통 엔티티 | kim-yejunn | `feature/#6-base-entity` → `dev` | ✅ 병합 | 2026-10-14 |
| [#74](#pr-74) | [Infra] PR 자동 라벨링 | kim-yejunn | `infra/#56-pr-automation` → `dev` | ✅ 병합 | 2026-10-14 |
| [#75](#pr-75) | [Docs] 온보딩 가이드와 새 기능 체크리스트 | kim-yejunn | `docs/#59-onboarding` → `dev` | ✅ 병합 | 2026-10-14 |
| [#76](#pr-76) | [Chore] 제공 프론트엔드 정적 리소스 연동 | kim-yejunn | `chore/#11-frontend` → `dev` | ✅ 병합 | 2026-10-14 |
| [#79](#pr-79) | docs: dev 머지 방식 Squash 변경 문서 반영 | kim-yejunn | `fix/#78-squash-docs` → `dev` | ✅ 병합 | 2026-10-14 |
| [#81](#pr-81) | chore: push 전 로컬 빌드 검사 pre-push hook 추가 | kim-yejunn | `chore/#80-pre-push-build` → `dev` | ✅ 병합 | 2026-10-14 |
| [#83](#pr-83) | docs: dev 머지 방식 Rebase 복귀 문서 반영 | kim-yejunn | `fix/#82-rebase-docs` → `dev` | ✅ 병합 | 2026-10-14 |
| [#84](#pr-84) | feature: 커서 페이지네이션 공통 응답 #5 | kim-yejunn | `feature/#5-common-cursor-page` → `dev` | ✅ 병합 | 2026-10-20 |
| [#85](#pr-85) | feat: 공통 예외 처리 및 도메인 예외 기반 구현 #4 | rladjwls02 | `feature/#4-global-exception` → `dev` | ✅ 병합 | 2026-10-20 |
| [#86](#pr-86) | chore: Gemini Code Assist PR 리뷰 설정 추가 | kim-yejunn | `feature/gemini-code-review` → `dev` | ✅ 병합 | 2026-10-20 |
| [#87](#pr-87) | feat: 요청자 식별 헤더 처리 #7 | Smil-limS | `feature/#7-request-user-id` → `dev` | ✅ 병합 | 2026-10-20 |
| [#88](#pr-88) | feat: 요청 로그 MDC (요청 ID·IP) #8 | kim-yejunn | `feature/#8-request-log-mdc` → `dev` | ✅ 병합 | 2026-10-20 |
| [#89](#pr-89) | chore: 코드 리뷰 봇을 Gemini에서 CodeRabbit으로 교체 | kim-yejunn | `feature/coderabbit-review` → `dev` | ✅ 병합 | 2026-10-20 |
| [#90](#pr-90) | feat: Swagger 문서 설정 #9 | kim-yejunn | `feature/#9-swagger` → `dev` | ✅ 병합 | 2026-10-20 |
| [#91](#pr-91) | feat: User 엔티티 추가 #12 | wongibae | `feature/#12-user-entity` → `dev` | ✅ 병합 | 2026-10-20 |
| [#93](#pr-93) |  chore: QueryDSL·PasswordEncoder 공통 설정 #92 | kim-yejunn | `feature/#92-common-config` → `dev` | ✅ 병합 | 2026-10-21 |
| [#94](#pr-94) | feat: Interest 엔티티 구현 #17 | Smil-limS | `feature/#17-interest-entity` → `dev` | ✅ 병합 | 2026-10-21 |
| [#95](#pr-95) | feat: subscription 엔티티 구현 #21 | Smil-limS | `feature/#21-subscription-entity` → `dev` | ✅ 병합 | 2026-10-21 |
| [#96](#pr-96) | feat: notification 엔티티 구현 #32 | Smil-limS | `feature/#32-notification-entity` → `dev` | ✅ 병합 | 2026-10-21 |
| [#97](#pr-97) | Feature/#27 comment domian | joyejun | `feature/#27-Comment-domian` → `dev` | ⛔ 닫힘(미병합) | 2026-10-21 |
| [#98](#pr-98) | feat: article 도메인 구현 #22 | rladjwls02 | `feature/#22-article-domain` → `dev` | ✅ 병합 | 2026-10-21 |
| [#99](#pr-99) | Feature/#27 comment domian | joyejun | `feature/#27-Comment-domian` → `dev` | ✅ 병합 | 2026-10-21 |
| [#100](#pr-100) | feat: 기사 뷰 entity 추가 #24 | kim-yejunn | `feature/#24-article-view-domain` → `dev` | ✅ 병합 | 2026-10-21 |
| [#101](#pr-101) | feat: 모듈 간 통신을 위한 관심사 API 계약 정의 #17 | Smil-limS | `feature/#17-interest-api-contract` → `dev` | ✅ 병합 | 2026-10-21 |
| [#102](#pr-102) |  feat: 기사 뷰 등록 API #24 | kim-yejunn | `feature/#24-article-view-service` → `dev` | ✅ 병합 | 2026-10-21 |
| [#103](#pr-103) | feat: api 계약과 UserRepository 추가 #12 | wongibae | `feature/#12-user-signup` → `dev` | ✅ 병합 | 2026-10-21 |
| [#104](#pr-104) | feat: 모듈 간 통신을 위한 알림 API 계약(NotificationCommandApi) 정의 #32 | Smil-limS | `feature/#32-notification-api-contract` → `dev` | ⛔ 닫힘(미병합) | 2026-10-21 |
| [#105](#pr-105) | feat: 모듈 간 통신을 위한 관심사 이벤트 객체 정의 #17 | Smil-limS | `feature/#17-interest-api-contract` → `dev` | ⛔ 닫힘(미병합) | 2026-10-21 |
| [#106](#pr-106) | feat: 관심사 모듈 간 통신 API 계약 수정 및 이벤트 객체 정의 #17 | Smil-limS | `feature/#17-interest-api-contract` → `dev` | ✅ 병합 | 2026-10-21 |
| [#107](#pr-107) | feat: Interest Repository 구현 #17 | Smil-limS | `feature/#17-interest-repository` → `dev` | ✅ 병합 | 2026-10-22 |
| [#108](#pr-108) | feat: 뉴스 기사 목록 검색 및 커서 페이지네이션 구현 #22 | rladjwls02 | `feature/#22-article-search` → `dev` | ✅ 병합 | 2026-10-22 |
| [#109](#pr-109) | feat: 알림 목록 조회 API 구현 #33 | kim-yejunn | `feature/#33-notification-list` → `dev` | ✅ 병합 | 2026-10-22 |
| [#110](#pr-110) | feat: 구독 Repository 구현 #21 | Smil-limS | `feature/#21-subscription-repository` → `dev` | ✅ 병합 | 2026-10-22 |
| [#111](#pr-111) | feat: 알림 Repository 구현 #32 | Smil-limS | `feature/#32-notification-repository` → `dev` | ⛔ 닫힘(미병합) | 2026-10-22 |
| [#112](#pr-112) | feat: 관심사 예외 처리 구현 #17 | Smil-limS | `feature/#17-interest-exception` → `dev` | ✅ 병합 | 2026-10-22 |
| [#113](#pr-113) | feat: 구독 예외 처리 구현 #21 | Smil-limS | `feature/#21-subscription-exception` → `dev` | ✅ 병합 | 2026-10-22 |
| [#114](#pr-114) | feat: 알림 확인, 전체 확인 구현 #34 | kim-yejunn | `feature/#34-notification-confirm` → `dev` | ✅ 병합 | 2026-10-22 |
| [#115](#pr-115) | feat: 관심사 요청·응답 DTO 구현 및 검증 로직 추가 #17 | Smil-limS | `feature/#17-interest-dto` → `dev` | ✅ 병합 | 2026-10-22 |
| [#116](#pr-116) | feat: 구독 응답 DTO 구현 #21 | Smil-limS | `feature/#21-subscription-dto` → `dev` | ✅ 병합 | 2026-10-22 |
| [#118](#pr-118) | feat: 댓글 도메인에서 사용할 api 구현 #117 | rladjwls02 | `feature/#117-article-api` → `dev` | ✅ 병합 | 2026-10-22 |
| [#119](#pr-119) | feat: 뉴스 기사 단건 조회 구현 #23 | rladjwls02 | `feature/#23-article-read` → `dev` | ✅ 병합 | 2026-10-22 |
| [#120](#pr-120) | feat: comment 댓글생성 메서드 추가 #27 | joyejun | `feature/#27-Comment-domian` → `dev` | ⛔ 닫힘(미병합) | 2026-10-23 |
| [#121](#pr-121) | feat: 사용자 활동 내역용 이벤트 계약 정의 #35 | kim-yejunn | `feature/#35-activity-events` → `dev` | ✅ 병합 | 2026-10-23 |
| [#122](#pr-122) | feat: 출처 목록 조회 구현 #25 | rladjwls02 | `feature/#25-article-read-source-list` → `dev` | ✅ 병합 | 2026-10-23 |
| [#123](#pr-123) | feat:  api 구현 #12 | wongibae | `feature/#12-user-errorcode` → `dev` | ✅ 병합 | 2026-10-23 |
| [#124](#pr-124) | feat: 관심사 등록 기능 및 80% 유사도 검사 구현 #17 | Smil-limS | `feature/#17-interest-resister` → `dev` | ✅ 병합 | 2026-10-23 |
| [#125](#pr-125) | feat: 기사 제목 반환하는 api계약 및 구현체 작성 #27 | rladjwls02 | `feature/article-api-get-title` → `dev` | ✅ 병합 | 2026-10-23 |
| [#126](#pr-126) | feat: 관심사 키워드 수정 기능 구현 #18 | Smil-limS | `feature/#18-interest-update` → `dev` | ✅ 병합 | 2026-10-23 |
| [#127](#pr-127) | feat: 관심사 물리 삭제 기능 및 연관 데이터 정리 구현 #19 | Smil-limS | `feature/#19-interest-delete` → `dev` | ✅ 병합 | 2026-10-23 |
| [#128](#pr-128) | feat: 관심사 목록 조회 및 QueryDSL 커서 페이지네이션 구현 #20 | Smil-limS | `feature/#20-interest-list` → `dev` | ✅ 병합 | 2026-10-24 |
| [#129](#pr-129) | feat: SubscriptionService 분리 및 관심사 구독·구독 취소 기능 구현 #21 | Smil-limS | `feature/#21-interest-subscription` → `dev` | ✅ 병합 | 2026-10-24 |
| [#130](#pr-130) | feat: user login #13 | wongibae | `feature/#13-user-login` → `dev` | ✅ 병합 | 2026-10-25 |
| [#131](#pr-131) | feat:  comment read 댓글 목록 조회#28 | joyejun | `feature/#28-comment-read` → `dev` | ✅ 병합 | 2026-10-26 |
| [#132](#pr-132) | feat: 사용자 조회 API 구현 | rladjwls02 | `feature/user-apis` → `dev` | ✅ 병합 | 2026-10-26 |
| [#133](#pr-133) | feat: 기사 수집 및 댓글 좋아요 알림 생성 연동 #32 | Smil-limS | `feature/#32-notification-create` → `dev` | ✅ 병합 | 2026-10-26 |
| [#134](#pr-134) | feat:  정보 수정 #14 | wongibae | `feature/#14-user-update` → `dev` | ✅ 병합 | 2026-10-26 |
| [#135](#pr-135) | feat: 기사 논리삭제 및 물리삭제 #26 | rladjwls02 | `feature/#26-article-delete` → `dev` | ✅ 병합 | 2026-10-26 |
| [#136](#pr-136) | feat: 사용자 활동 내역 조회 및 MongoDB 조회 모델 구현 #35 #44 | kim-yejunn | `feature/#35-user-activity` → `dev` | ✅ 병합 | 2026-10-26 |
| [#137](#pr-137) | Feat/#29 comment update | joyejun | `feat/#29-comment-update` → `dev` | ⛔ 닫힘(미병합) | 2026-10-26 |
| [#138](#pr-138) | feat: 댓글 수정 구현 #29 | joyejun | `feature/#29-comment-new-update` → `dev` | ✅ 병합 | 2026-10-26 |
| [#139](#pr-139) | feat: user soft delete #15 | wongibae | `feature/#15-user-soft-delete` → `dev` | ✅ 병합 | 2026-10-27 |
| [#140](#pr-140) | feat: 기사의 댓글 카운트 감소 api 계약 및 구현 #30 | rladjwls02 | `feature/#30-article-decrease-comment-count` → `dev` | ✅ 병합 | 2026-10-27 |
| [#141](#pr-141) | Feature/#30 comment delete | joyejun | `feature/#30-comment-delete` → `dev` | ⛔ 닫힘(미병합) | 2026-10-27 |
| [#142](#pr-142) | feat: user hard delete #16 | wongibae | `feature/#16-user-hard-delete` → `dev` | ✅ 병합 | 2026-10-27 |
| [#143](#pr-143) | infra: AWS RDS 및 MongoDB Atlas 연동 환경 설정 반영 #48 | Smil-limS | `feature/#45-db-connection` → `dev` | ⛔ 닫힘(미병합) | 2026-10-27 |
| [#144](#pr-144) | infra: AWS RDS 및 MongoDB Atlas 연동 환경 설정 반영 #48 | Smil-limS | `feature/#48-db-connection` → `dev` | ⛔ 닫힘(미병합) | 2026-10-28 |
| [#145](#pr-145) | Feature/#12 user events | wongibae | `feature/#12-user-events` → `dev` | ✅ 병합 | 2026-10-28 |
| [#146](#pr-146) | Feature/#36 naver news client | rladjwls02 | `feature/#36-naver-news-client` → `dev` | ✅ 병합 | 2026-10-28 |
| [#147](#pr-147) | infra: aws 인프라 구성 #48 | Smil-limS | `infra/#48-aws-setup` → `dev` | ✅ 병합 | 2026-10-28 |
| [#148](#pr-148) | fix: 논리 삭제된 기사의 댓글 수도 감소하도록 수정 | rladjwls02 | `fix/article-comment-count-decrease` → `dev` | ✅ 병합 | 2026-10-28 |
| [#149](#pr-149) | Feature/#30 comment delete | joyejun | `feature/#30-comment-delete` → `dev` | ⛔ 닫힘(미병합) | 2026-10-28 |
| [#150](#pr-150) | Feature/#30 comment delete | joyejun | `feature/#30-comment-delete` → `dev` | ✅ 병합 | 2026-10-29 |
| [#151](#pr-151) | infra: GitHub Actions 기반 AWS ECS 자동 배포(CD) 워크플로우 구현 #49 | Smil-limS | `infra/#49-cd-ecs` → `dev` | ✅ 병합 | 2026-10-29 |
| [#152](#pr-152) | feat: 기사 S3 백업 배치 구현 #40 | kim-yejunn | `feature/#40-article-backup-batch` → `dev` | ✅ 병합 | 2026-10-29 |
| [#153](#pr-153) | feat/#31 comment like 댓글 좋아요 생성, 좋아요 취소 작성 | joyejun | `feature/#31-commentLike-new` → `dev` | ✅ 병합 | 2026-10-29 |
| [#156](#pr-156) | feat: 사용자 삭제 시 기사 조회 기록 삭제 리스너 #154 | kim-yejunn | `feature/#154-article-view-user-deleted` → `dev` | ✅ 병합 | 2026-10-29 |
| [#157](#pr-157) | fix: 댓글 목록 조회 시 커스텀 쿼리대신 파생쿼리 호출되는 문제 수정 #155 | joyejun | `feature/#155-comment-search-exception` → `dev` | ✅ 병합 | 2026-10-30 |
| [#158](#pr-158) | Feature/#37 news client rss | rladjwls02 | `feature/#37-news-client-rss` → `dev` | ✅ 병합 | 2026-10-30 |
| [#159](#pr-159) | infra: CD - Fargate에서 EC2(Docker Compose)로 배포 아키텍처 전환 #49 | Smil-limS | `infra/#49-cd-ecs-v2` → `dev` | ⛔ 닫힘(미병합) | 2026-10-30 |
| [#160](#pr-160) | infra: CD 배포 시작 유형을 ECS EC2(t3.micro)로 전환 #49 | Smil-limS | `infra/#49-cd-ecs-v3` → `dev` | ✅ 병합 | 2026-10-31 |
| [#161](#pr-161) | feat: 배치 작업 커스텀 메트릭 수집기 및 리스너 구현 #45 | Smil-limS | `feature/#45-batch-metrics` → `dev` | ✅ 병합 | 2026-11-01 |
| [#162](#pr-162) | feature 기사 수집 #38 | rladjwls02 | `feature/#38-article-save` → `dev` | ✅ 병합 | 2026-11-01 |
| [#163](#pr-163) | feat: 사용자 탈퇴 물리 삭제 배치 #42 | wongibae | `feature/#42-user-purge-batch` → `dev` | ✅ 병합 | 2026-11-02 |
| [#164](#pr-164) | feat 뉴스 기사 복구 API 구현 #41 | kim-yejunn | `feature/#41-article-restore` → `dev` | ✅ 병합 | 2026-11-02 |
| [#165](#pr-165) | feat/#43 확인한 알림 정리 배치 (7일 경과) | joyejun | `feature/#43-batch-cleanup-read-notifications` → `dev` | ✅ 병합 | 2026-11-02 |
| [#167](#pr-167) | fix: 기사 수집 시 로직 수정 #166 | kim-yejunn | `fix/#166-article-keyword-case` → `dev` | ✅ 병합 | 2026-11-02 |
| [#169](#pr-169) | fix: 네이버 원문 링크 누락 시 일반링크로 대체 #168 | rladjwls02 | `fix/#168-article-original-link` → `dev` | ✅ 병합 | 2026-11-02 |
| [#170](#pr-170) | refactor: 기사 삭제시 이벤트 발행 및 처리 #26 | rladjwls02 | `refactor/#26-article-delete-event` → `dev` | ✅ 병합 | 2026-11-02 |
| [#172](#pr-172) | fix: 삭제된 댓글·기사·사용자 항목 활동 내역 정리 및 시연용 API 추가 #171 | kim-yejunn | `fix/#171-activity-stale-cleanup` → `dev` | ✅ 병합 | 2026-11-03 |
| [#173](#pr-173) | release: dev → main 첫 배포 (MVP 기능 전체 + 배치·백업·모니터링) | kim-yejunn | `dev` → `main` | ✅ 병합 | 2026-11-03 |
| [#174](#pr-174) | fix: 기사 수동 수집 API 운영 환경 노출 #171 | kim-yejunn | `fix/#171-collect-api-prod` → `dev` | ✅ 병합 | 2026-11-03 |
| [#175](#pr-175) | feat: 날짜별 로그 파일 롤링 및 S3 주기적 업로드 구현 #46 | Smil-limS | `feature/#46-s3-log-upload` → `dev` | ✅ 병합 | 2026-11-03 |
| [#176](#pr-176) | Feature/#39 article collect batch | rladjwls02 | `refactor/#39-article-collect-batch` → `dev` | ✅ 병합 | 2026-11-03 |
| [#178](#pr-178) | fix: 명세에 없는 요청자 헤더를 선택 입력으로 변경 #177 | kim-yejunn | `fix/#177-optional-request-user-id` → `dev` | ✅ 병합 | 2026-11-03 |
| [#180](#pr-180) | feat : article collect rss #179 | rladjwls02 | `feature/#179-article-collect-rss` → `dev` | ✅ 병합 | 2026-11-04 |
| [#182](#pr-182) | refactor: 기사 목록 날짜순 조회 인덱스 추가 및 커서 조건 개선 #181 | kim-yejunn | `refactor/#181-article-list-index` → `dev` | ✅ 병합 | 2026-11-04 |
| [#184](#pr-184) | chore: DB 테이블 자동 생성을 위한 JPA ddl-auto 설정 추가 | Smil-limS | `infra/#48-aws-setting` → `dev` | ✅ 병합 | 2026-11-05 |
| [#185](#pr-185) | chore: DB 테이블 자동 생성을 위한 JPA ddl-auto 설정 원복 #48 | Smil-limS | `infra/#48-aws-setting` → `dev` | ✅ 병합 | 2026-11-05 |
| [#186](#pr-186) | docs: README 작성 #50 | wongibae | `docs/#50-readme` → `dev` | ✅ 병합 | 2026-11-06 |
| [#187](#pr-187) | Refactor : 기사 대량 수집 및 리팩토링 | rladjwls02 | `refactor/#183-article-collect-navernews` → `dev` | ✅ 병합 | 2026-11-06 |
| [#188](#pr-188) | fix: ECS 볼륨 마운트 권한 오류 해결 및 테스트용 로깅 설정 분리 #49 | Smil-limS | `infra/#49-cd-ecs-v3` → `dev` | ✅ 병합 | 2026-11-06 |
| [#189](#pr-189) | refactor: 로컬 파일 로깅 제거 및 CloudWatch 콘솔 로깅으로 일원화 #49 | Smil-limS | `infra/#49-cd-ecs-v3` → `dev` | ✅ 병합 | 2026-11-06 |
| [#190](#pr-190) | refactor: 스프링 부트 JVM 힙 메모리 제한 #49 | Smil-limS | `infra/#49-cd-ecs-v3` → `dev` | ✅ 병합 | 2026-11-06 |
| [#192](#pr-192) | refactor: 네이버 기사 수집 중 5,000건 단위로 저장·커밋 #191 | rladjwls02 | `refactor/#191-article-collect-chunk` → `dev` | ✅ 병합 | 2026-11-07 |
| [#193](#pr-193) | refactor: 네이버 뉴스 기사 수집 로직 최적화 | rladjwls02 | `refactor/#200-naver-news-optimize` → `dev` | ✅ 병합 | 2026-11-08 |
| [#195](#pr-195) | docs: 모뉴 README 개편 #194 | rladjwls02 | `feature/#194-readme-refresh` → `dev` | ✅ 병합 | 2026-11-09 |
| [#196](#pr-196) | fix: 키워드별로 최신기사 가져오는 로직 추가 | rladjwls02 | `fix/naver-news-collect` → `dev` | ✅ 병합 | 2026-11-09 |
| [#197](#pr-197) | Update README to remove team reference | rladjwls02 | `rladjwls02-patch-1` → `dev` | ✅ 병합 | 2026-11-10 |
| [#199](#pr-199) | refactor: 활동 내역 이벤트 파이프라인 신뢰성·성능 개선 (Outbox·인덱스·멱등·보정 배치) #198 | kim-yejunn | `refactor/#198-activity-outbox` → `dev` | ✅ 병합 | 2026-11-12 |

---

<a id="pr-51"></a>

## #51 [Chore] CODEOWNERS 승인 조건과 rebase 머지 규칙

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#10-codeowners` → `dev`
- 생성: 2026-10-14 09:44
- 병합: 2026-10-14 09:44
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/51

> ## 📌 관련 이슈
> - #10
> 
> ## 📝 작업 내용
> - `.github/CODEOWNERS`: 김예준·김어진 중 1명 이상 승인 필수
> - CONTRIBUTING.md: Rebase and merge만 사용, 충돌 시 rebase 절차
> 
> 레포 설정(rebase only, 선형 히스토리, Code Owner 리뷰 필수)과 함께 적용됩니다.

[↑ 목록으로](#목록)

---

<a id="pr-52"></a>

## #52 [Chore] dev → main: 협업 설정 반영

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `dev` → `main`
- 생성: 2026-10-14 09:44
- 병합: 2026-10-14 09:44
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/52

> #51 반영 (CODEOWNERS, rebase 규칙)

[↑ 목록으로](#목록)

---

<a id="pr-53"></a>

## #53 [Docs] 브랜치별 머지 방식 명시

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `docs/#10-merge-strategy` → `dev`
- 생성: 2026-10-14 10:14
- 병합: 2026-10-14 10:14
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/53

> ## 📌 관련 이슈
> - #10
> 
> ## 📝 작업 내용
> - feature/fix → dev: Rebase and merge
> - dev → main: Squash and merge
> - 룰셋 `dev-rebase-only`, `main-squash-only`로 강제됨을 CONTRIBUTING에 명시

[↑ 목록으로](#목록)

---

<a id="pr-54"></a>

## #54 [Chore] 프로젝트 초기 세팅

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 10:24
- 닫힘: 2026-10-14 13:07
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/54

> ## 📌 관련 이슈
> - close #1
> 
> ## 🚀 PR 유형
> - [x] chore: 빌드·설정
> - [x] test: 테스트 추가
> 
> ## 📝 작업 내용
> 팀원 모두가 도메인 작업을 시작할 수 있는 프로젝트 골격입니다.
> 
> **버전**: Java 17 · Gradle 9.7.1 · Spring Boot 4.1.1
> 
> **의존성**
> | 분류 | 라이브러리 |
> |---|---|
> | Web | spring-boot-starter-webmvc, validation |
> | DB | data-jpa + PostgreSQL, data-mongodb |
> | 조회 | QueryDSL 7.7 (OpenFeign fork — Boot 4 / Hibernate 7 호환) |
> | 배치·모니터링 | batch-jdbc, actuator |
> | 문서 | springdoc-openapi 3.1.1 (설정은 #9) |
> | 외부 | AWS SDK v2 S3 |
> | 테스트 | ArchUnit 1.5.1, H2 |
> 
> **프로파일**
> - `local`(기본): PostgreSQL·MongoDB localhost, 접속 정보 환경 변수 + 기본값
> - `test`: H2(PostgreSQL 모드)
> - `prod`: 모든 접속 정보 환경 변수 필수, `ddl-auto: validate`
> 
> **패키지 구조** — 도메인 우선 + 경계 규칙 + 외부 연동만 포트/어댑터
> ```
> com.sprint.monew
> ├── {user, interest, article, comment, notification, activity, backup}/
> │   ├── api/            공개 계약 (다른 모듈은 여기만 참조)
> │   ├── web/            Controller, DTO
> │   ├── application/    Service, 이벤트 핸들러, 배치  (+ port/ : article, backup)
> │   ├── domain/         Entity, Repository
> │   └── infra/          QueryDSL, 외부 API·S3 클라이언트
> └── global/             config · exception · common · web
> ```
> 각 패키지에 역할을 적은 `README.md`를 두었습니다 (Git은 빈 폴더를 저장하지 않아 골격 유지용). 해당 폴더에 첫 클래스를 추가할 때 삭제합니다.
> 
> ## ⚒️ 주요 변경 사항
> - `ArchitectureTest`: 다른 모듈의 내부 패키지 참조 금지 / domain 독립 / web→infra 금지 / 모듈 순환 금지. 빌드할 때마다 검사됩니다.
> - CONTRIBUTING.md에 패키지 구조·규칙·실행 방법 추가, README 기술 스택 갱신
> - `.env.example` 추가
> 
> ## ✔️ 테스트
> - [x] `./gradlew clean build` 성공 (테스트 11개 통과: contextLoads 1, 경계 규칙 10)
> - [x] 경계 규칙 검증: comment → user.domain 참조 클래스를 임시로 넣으면 테스트가 실패하는 것 확인 후 제거
> 
> ## 🙋 리뷰 포인트
> - Spring Boot 4 스타터 이름이 3.x와 다릅니다 (`spring-boot-starter-webmvc`, `*-test` 슬라이스 스타터, Mongo 설정 키 `spring.mongodb.*`).
> - docker-compose(#2), Swagger 설정(#9), 공통 모듈(#4~#8)은 각 이슈에서 진행합니다.

[↑ 목록으로](#목록)

---

<a id="pr-55"></a>

## #55 [Docs] main 반영 방식 fast-forward로 변경

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `docs/#10-main-fast-forward` → `dev`
- 생성: 2026-10-14 10:44
- 병합: 2026-10-14 10:44
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/55

> ## 📌 관련 이슈
> - #10
> 
> ## 📝 작업 내용
> - dev → main은 squash 대신 **fast-forward**로 반영 (main·dev 한 줄 히스토리)
> - 릴리스 절차: dev→main PR 리뷰 → 팀장이 `git push origin origin/dev:main` (PR 자동 Merged 처리)
> - 룰셋 `main-fast-forward-only` 설명 추가

[↑ 목록으로](#목록)

---

<a id="pr-60"></a>

## #60 [Chore] 로컬 DB docker-compose 구성

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 11:39
- 닫힘: 2026-10-14 13:07
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/60

> ## 📌 관련 이슈
> - close #2
> 
> ## 📝 작업 내용
> - `compose.yaml`: PostgreSQL 17, MongoDB 8.2 (헬스체크·볼륨)
> - `spring-boot-docker-compose`: `./gradlew bootRun` 시 컨테이너 자동 기동, 앱 종료 시 유지
> - IntelliJ 공유 실행 설정 `.run/` (local 앱, 전체 테스트)
> 
> ## ✔️ 테스트
> - [x] bootRun → 두 컨테이너 healthy, `/actuator/health` UP
> 
> ## 🙋 리뷰 포인트
> - `mongo:8`(8.0)은 Docker Desktop 최신 커널(6.19+)에서 기동되지 않아 `mongo:8.2` 사용
> - 컨테이너 일부만 떠 있는 상태면 Spring이 compose를 건너뜀 → `docker compose down` 후 재실행
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

[↑ 목록으로](#목록)

---

<a id="pr-61"></a>

## #61 [Chore] 코드 포매터와 Git hooks 설정

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 11:39
- 닫힘: 2026-10-14 13:07
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/61

> ## 📌 관련 이슈
> - close #57
> 
> ## 📝 작업 내용
> - Spotless + palantir-java-format, `.editorconfig`
> - `.githooks/pre-commit`: 스테이징된 Java 파일 자동 포맷 후 재스테이징
> - `.githooks/commit-msg`: `<type>: <요약> #이슈번호` 형식 검사 (이슈 번호 없으면 경고)
> - 빌드 시 `core.hooksPath` 자동 설정 → clone 후 별도 작업 없음
> 
> ## ✔️ 테스트
> - [x] 형식 틀린 커밋 메시지 거부 확인
> - [x] `./gradlew build` (spotlessCheck 포함) 통과
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

[↑ 목록으로](#목록)

---

<a id="pr-62"></a>

## #62 [Test] Testcontainers 통합 테스트 인프라

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 11:39
- 닫힘: 2026-10-14 13:08
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/62

> ## 📌 관련 이슈
> - close #58
> 
> ## 📝 작업 내용
> - `TestcontainersConfig`: PostgreSQL 17·MongoDB 8.2 + `@ServiceConnection`
> - `@IntegrationTest`: SpringBootTest + test 프로파일 + 컨테이너 (컨텍스트·컨테이너 재사용)
> - 연결 검증 테스트, H2 제거
> 
> ## ✔️ 테스트
> - [x] 통합 테스트 3개 + ArchitectureTest 10개 통과 (Docker 필요)
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

[↑ 목록으로](#목록)

---

<a id="pr-63"></a>

## #63 [Infra] PR CI와 테스트 커버리지

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 11:39
- 닫힘: 2026-10-14 13:08
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/63

> ## 📌 관련 이슈
> - close #47
> 
> ## 📝 작업 내용
> - `.github/workflows/ci.yml`: 모든 PR·dev push → `./gradlew build` (spotlessCheck, 테스트, ArchitectureTest, JaCoCo)
> - PR에 커버리지 코멘트 (목표 80%), 실패 시 리포트 아티팩트 업로드
> - 커버리지 강제는 `-PenforceCoverage`로 전환 (기능 코드 축적 후)
> 
> ## 🙋 리뷰 포인트
> - 머지 후 dev 룰셋에 `build` 체크를 필수로 추가 예정
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-64"></a>

## #64 [Feat] BaseEntity와 논리 삭제 공통 엔티티

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 11:41
- 닫힘: 2026-10-14 13:08
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/64

> ## 📌 관련 이슈
> - close #6
> 
> ## 📝 작업 내용
> - `BaseEntity`: UUID(`GenerationType.UUID`) 식별자, `createdAt`/`updatedAt` 자동 기록 (`Instant`)
> - `BaseSoftDeleteEntity`: `deletedAt`, `softDelete()`(재호출 시 최초 시각 유지), `restore()`, `isDeleted()`
> - `JpaConfig`: `@EnableJpaAuditing`
> 
> ## 사용법
> ```java
> @Entity
> public class Article extends BaseSoftDeleteEntity { ... }
> 
> article.softDelete();          // 논리 삭제
> repository.delete(article);    // 물리 삭제
> ```
> 논리 삭제 데이터 제외 조건(`deletedAt is null`)은 각 쿼리에서 직접 겁니다.
> 
> ## ✔️ 테스트
> - [x] 논리 삭제·복구 단위 테스트 3개
> - [x] Auditing 통합 테스트 (실제 PostgreSQL)
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-65"></a>

## #65 [Infra] PR 자동 라벨링

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 11:41
- 닫힘: 2026-10-14 13:08
- 라벨: `infra`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/65

> ## 📌 관련 이슈
> - #56
> 
> ## 📝 작업 내용
> - `actions/labeler@v7`: PR 열림·갱신 시 라벨 자동 부착
>   - 브랜치 접두사 → 유형 (`feature/` → feat, `fix/` → fix …)
>   - 변경 경로 → 도메인 (`.../user/**` → domain:user …)
> 
> ## 보드 이동은 Projects 기본 워크플로로 (웹 설정)
> 추가 토큰 없이 쓰려고 Actions 대신 Projects 내장 워크플로를 사용합니다. 보드 `⋯ → Workflows`에서:
> - **Auto-add to project**: 필터 `is:pr repo:SB14-GoS/sb14-monew-team01`
> - **Item added to project**: Pull request → Status `In Review`
> - **Pull request linked to issue**: 연결된 이슈 → Status `In Review`
> - **Pull request merged** / **Item closed**: → `Done` (이미 켜짐)
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-66"></a>

## #66 [Docs] 온보딩 가이드와 새 기능 체크리스트

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 11:42
- 닫힘: 2026-10-14 13:08
- 라벨: `docs`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/66

> ## 📌 관련 이슈
> - close #59
> 
> ## 📝 작업 내용
> - `docs/ONBOARDING.md`: 준비물 → clone·IntelliJ → 실행(Docker) → 이슈·브랜치 → TDD 3단계 커밋 → PR → 리뷰·rebase 머지 → 충돌 해결 → 자주 겪는 문제 표
> - `CONTRIBUTING.md`: PR 전 **새 기능 체크리스트**, 온보딩 링크
> - README 문서 목록에 온보딩 추가
> 
> 코드를 처음 다루는 팀원도 이 문서만 보고 첫 PR까지 갈 수 있게 쓰는 것이 목표입니다. 읽어 보고 막히는 부분을 리뷰로 남겨 주세요.
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-67"></a>

## #67 [Chore] 제공 프론트엔드 정적 리소스 연동

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ⛔ 닫힘(미병합)
- 생성: 2026-10-14 13:09
- 닫힘: 2026-10-14 14:03
- 라벨: `chore` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/67

> ## 📌 관련 이슈
> - close #11
> 
> ## 📝 작업 내용
> - FE 2.0.2 빌드 결과물을 `src/main/resources/static`에 배치
> - `SpaForwardController`: 화면 경로(`/`, `/login`, `/signup`, `/articles`, `/articles/{id}`, `/interests`, `/activities`)를 index.html로 전달 → 새로고침해도 404 없음
> 
> ## ✔️ 테스트
> - [x] 화면 경로 7개 forward 테스트
> - [x] bootRun 후 화면·JS 자산 200, `/api/**`는 영향 없음
> 
> > 스택 PR: 앞 PR이 머지되면 base가 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-68"></a>

## #68 [Chore] 프로젝트 초기 세팅

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#1-project-setup` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 14:14
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/68

> ## 📌 관련 이슈
> - close #1
> 
> ## 🚀 PR 유형
> - [x] chore: 빌드·설정
> - [x] test: 테스트 추가
> 
> ## 📝 작업 내용
> 팀원 모두가 도메인 작업을 시작할 수 있는 프로젝트 골격입니다.
> 
> **버전**: Java 17 · Gradle 9.7.1 · Spring Boot 4.1.1
> 
> **의존성**
> | 분류 | 라이브러리 |
> |---|---|
> | Web | spring-boot-starter-webmvc, validation |
> | DB | data-jpa + PostgreSQL, data-mongodb |
> | 조회 | QueryDSL 7.7 (OpenFeign fork — Boot 4 / Hibernate 7 호환) |
> | 배치·모니터링 | batch-jdbc, actuator |
> | 문서 | springdoc-openapi 3.1.1 (설정은 #9) |
> | 외부 | AWS SDK v2 S3 |
> | 테스트 | ArchUnit 1.5.1, H2 |
> 
> **프로파일**
> - `local`(기본): PostgreSQL·MongoDB localhost, 접속 정보 환경 변수 + 기본값
> - `test`: H2(PostgreSQL 모드)
> - `prod`: 모든 접속 정보 환경 변수 필수, `ddl-auto: validate`
> 
> **패키지 구조** — 도메인 우선 + 경계 규칙 + 외부 연동만 포트/어댑터
> ```
> com.sprint.monew
> ├── {user, interest, article, comment, notification, activity, backup}/
> │   ├── api/            공개 계약 (다른 모듈은 여기만 참조)
> │   ├── web/            Controller, DTO
> │   ├── application/    Service, 이벤트 핸들러, 배치  (+ port/ : article, backup)
> │   ├── domain/         Entity, Repository
> │   └── infra/          QueryDSL, 외부 API·S3 클라이언트
> └── global/             config · exception · common · web
> ```
> 각 패키지에 역할을 적은 `README.md`를 두었습니다 (Git은 빈 폴더를 저장하지 않아 골격 유지용). 해당 폴더에 첫 클래스를 추가할 때 삭제합니다.
> 
> ## ⚒️ 주요 변경 사항
> - `ArchitectureTest`: 다른 모듈의 내부 패키지 참조 금지 / domain 독립 / web→infra 금지 / 모듈 순환 금지. 빌드할 때마다 검사됩니다.
> - CONTRIBUTING.md에 패키지 구조·규칙·실행 방법 추가, README 기술 스택 갱신
> - `.env.example` 추가
> 
> ## ✔️ 테스트
> - [x] `./gradlew clean build` 성공 (테스트 11개 통과: contextLoads 1, 경계 규칙 10)
> - [x] 경계 규칙 검증: comment → user.domain 참조 클래스를 임시로 넣으면 테스트가 실패하는 것 확인 후 제거
> 
> ## 🙋 리뷰 포인트
> - Spring Boot 4 스타터 이름이 3.x와 다릅니다 (`spring-boot-starter-webmvc`, `*-test` 슬라이스 스타터, Mongo 설정 키 `spring.mongodb.*`).
> - docker-compose(#2), Swagger 설정(#9), 공통 모듈(#4~#8)은 각 이슈에서 진행합니다.
> 
> > 스택 PR (1/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

[↑ 목록으로](#목록)

---

<a id="pr-69"></a>

## #69 [Chore] 로컬 DB docker-compose 구성

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `chore/#2-docker-compose` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 14:31
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/69

> ## 📌 관련 이슈
> - close #2
> 
> ## 📝 작업 내용
> - `compose.yaml`: PostgreSQL 17, MongoDB 8.2 (헬스체크·볼륨)
> - `spring-boot-docker-compose`: `./gradlew bootRun` 시 컨테이너 자동 기동, 앱 종료 시 유지
> - IntelliJ 공유 실행 설정 `.run/` (local 앱, 전체 테스트)
> 
> ## ✔️ 테스트
> - [x] bootRun → 두 컨테이너 healthy, `/actuator/health` UP
> 
> ## 🙋 리뷰 포인트
> - `mongo:8`(8.0)은 Docker Desktop 최신 커널(6.19+)에서 기동되지 않아 `mongo:8.2` 사용
> - 컨테이너 일부만 떠 있는 상태면 Spring이 compose를 건너뜀 → `docker compose down` 후 재실행
> 
> > 스택 PR (2/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

[↑ 목록으로](#목록)

---

<a id="pr-70"></a>

## #70 [Chore] 코드 포매터와 Git hooks 설정

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `chore/#57-formatter-hooks` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 14:48
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/70

> ## 📌 관련 이슈
> - close #57
> 
> ## 📝 작업 내용
> - Spotless + palantir-java-format, `.editorconfig`
> - `.githooks/pre-commit`: 스테이징된 Java 파일 자동 포맷 후 재스테이징
> - `.githooks/commit-msg`: `<type>: <요약> #이슈번호` 형식 검사 (이슈 번호 없으면 경고)
> - 빌드 시 `core.hooksPath` 자동 설정 → clone 후 별도 작업 없음
> 
> ## ✔️ 테스트
> - [x] 형식 틀린 커밋 메시지 거부 확인
> - [x] `./gradlew build` (spotlessCheck 포함) 통과
> 
> > 스택 PR (3/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

[↑ 목록으로](#목록)

---

<a id="pr-71"></a>

## #71 [Test] Testcontainers 통합 테스트 인프라

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `test/#58-testcontainers` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 14:51
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/71

> ## 📌 관련 이슈
> - close #58
> 
> ## 📝 작업 내용
> - `TestcontainersConfig`: PostgreSQL 17·MongoDB 8.2 + `@ServiceConnection`
> - `@IntegrationTest`: SpringBootTest + test 프로파일 + 컨테이너 (컨텍스트·컨테이너 재사용)
> - 연결 검증 테스트, H2 제거
> 
> ## ✔️ 테스트
> - [x] 통합 테스트 3개 + ArchitectureTest 10개 통과 (Docker 필요)
> 
> > 스택 PR (4/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

[↑ 목록으로](#목록)

---

<a id="pr-72"></a>

## #72 [Infra] PR CI와 테스트 커버리지

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `infra/#47-ci` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 14:54
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/72

> ## 📌 관련 이슈
> - close #47
> 
> ## 📝 작업 내용
> - `.github/workflows/ci.yml`: 모든 PR·dev push → `./gradlew build` (spotlessCheck, 테스트, ArchitectureTest, JaCoCo)
> - PR에 커버리지 코멘트 (목표 80%), 실패 시 리포트 아티팩트 업로드
> - 커버리지 강제는 `-PenforceCoverage`로 전환 (기능 코드 축적 후)
> 
> ## 🙋 리뷰 포인트
> - 머지 후 dev 룰셋에 `build` 체크를 필수로 추가 예정
> 
> > 스택 PR (5/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-73"></a>

## #73 [Feat] BaseEntity와 논리 삭제 공통 엔티티

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#6-base-entity` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 15:04
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/73

> ## 📌 관련 이슈
> - close #6
> 
> ## 📝 작업 내용
> - `BaseEntity`: UUID(`GenerationType.UUID`) 식별자, `createdAt`/`updatedAt` 자동 기록 (`Instant`)
> - `BaseSoftDeleteEntity`: `deletedAt`, `softDelete()`(재호출 시 최초 시각 유지), `restore()`, `isDeleted()`
> - `JpaConfig`: `@EnableJpaAuditing`
> 
> ## 사용법
> ```java
> @Entity
> public class Article extends BaseSoftDeleteEntity { ... }
> 
> article.softDelete();          // 논리 삭제
> repository.delete(article);    // 물리 삭제
> ```
> 논리 삭제 데이터 제외 조건(`deletedAt is null`)은 각 쿼리에서 직접 겁니다.
> 
> ## ✔️ 테스트
> - [x] 논리 삭제·복구 단위 테스트 3개
> - [x] Auditing 통합 테스트 (실제 PostgreSQL)
> 
> > 스택 PR (6/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-74"></a>

## #74 [Infra] PR 자동 라벨링

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `infra/#56-pr-automation` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 15:04
- 라벨: `infra`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/74

> ## 📌 관련 이슈
> - close #56
> 
> ## 📝 작업 내용
> - `actions/labeler@v7`: PR 열림·갱신 시 라벨 자동 부착
>   - 브랜치 접두사 → 유형 (`feature/` → feat, `fix/` → fix …)
>   - 변경 경로 → 도메인 (`.../user/**` → domain:user …)
> 
> ## 보드 이동은 Projects 기본 워크플로로 (웹 설정)
> 추가 토큰 없이 쓰려고 Actions 대신 Projects 내장 워크플로를 사용합니다. 보드 `⋯ → Workflows`에서:
> - **Auto-add to project**: 필터 `is:pr repo:SB14-GoS/sb14-monew-team01`
> - **Item added to project**: Pull request → Status `In Review`
> - **Pull request linked to issue**: 연결된 이슈 → Status `In Review`
> - **Pull request merged** / **Item closed**: → `Done` (이미 켜짐)
> 
> > 스택 PR (7/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-75"></a>

## #75 [Docs] 온보딩 가이드와 새 기능 체크리스트

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `docs/#59-onboarding` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 15:05
- 라벨: `docs`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/75

> ## 📌 관련 이슈
> - close #59
> 
> ## 📝 작업 내용
> - `docs/ONBOARDING.md`: 준비물 → clone·IntelliJ → 실행(Docker) → 이슈·브랜치 → TDD 3단계 커밋 → PR → 리뷰·rebase 머지 → 충돌 해결 → 자주 겪는 문제 표
> - `CONTRIBUTING.md`: PR 전 **새 기능 체크리스트**, 온보딩 링크
> - README 문서 목록에 온보딩 추가
> 
> 코드를 처음 다루는 팀원도 이 문서만 보고 첫 PR까지 갈 수 있게 쓰는 것이 목표입니다. 읽어 보고 막히는 부분을 리뷰로 남겨 주세요.
> 
> > 스택 PR (8/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-76"></a>

## #76 [Chore] 제공 프론트엔드 정적 리소스 연동

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `chore/#11-frontend` → `dev`
- 생성: 2026-10-14 14:10
- 병합: 2026-10-14 15:05
- 라벨: `chore` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/76

> ## 📌 관련 이슈
> - close #11
> 
> ## 📝 작업 내용
> - FE 2.0.2 빌드 결과물을 `src/main/resources/static`에 배치
> - `SpaForwardController`: 화면 경로(`/`, `/login`, `/signup`, `/articles`, `/articles/{id}`, `/interests`, `/activities`)를 index.html로 전달 → 새로고침해도 404 없음
> 
> ## ✔️ 테스트
> - [x] 화면 경로 7개 forward 테스트
> - [x] bootRun 후 화면·JS 자산 200, `/api/**`는 영향 없음
> 
> > 스택 PR (9/9): 1번부터 순서대로 dev에 머지합니다. 앞 PR이 머지되면 base가 자동으로 dev로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-79"></a>

## #79 docs: dev 머지 방식 Squash 변경 문서 반영

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `fix/#78-squash-docs` → `dev`
- 생성: 2026-10-14 14:33
- 병합: 2026-10-14 15:08
- 라벨: `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/79

> ## 관련 이슈
> close #78
> 
> ## 작업 내용
> - `CONTRIBUTING.md`: 브랜치 표 머지 방식 Rebase → Squash, 룰셋 이름 `dev-squash-only`, 머지 규칙 6번 수정
> - 충돌·최신화 시 **Update branch 버튼 금지**(merge 커밋 생성), rebase로 최신화하도록 안내
> - `docs/ONBOARDING.md` 7번: Squash 머지, PR 제목이 커밋 제목이 되므로 컨벤션 준수, 로컬 브랜치 정리를 `git branch -D`로 변경 (Squash 머지는 `-d`가 거부됨)
> 
> ## 참고
> - `docs/ONBOARDING.md`가 #75에 있어서 #76 위에 쌓은 스택 PR입니다. #76까지 머지되면 base가 `dev`로 바뀝니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-81"></a>

## #81 chore: push 전 로컬 빌드 검사 pre-push hook 추가

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `chore/#80-pre-push-build` → `dev`
- 생성: 2026-10-14 15:52
- 병합: 2026-10-14 16:04
- 라벨: `chore`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/81

> ## 관련 이슈
> close #80
> 
> ## 작업 내용
> - `.githooks/pre-push` 추가: push 전에 `./gradlew build`(spotlessCheck·컴파일·전체 테스트) 실행, 실패하면 push 중단
>   - Docker가 꺼져 있으면 Testcontainers 테스트가 깨지므로 먼저 확인하고 안내 메시지 출력
>   - 브랜치 삭제 push는 검사 생략
> - `CONTRIBUTING.md`: Git hooks 3종(pre-commit, commit-msg, pre-push) 동작 표 추가
> - `docs/ONBOARDING.md`: 자주 겪는 문제에 pre-push 거부 사례 2개 추가
> 
> ## 테스트
> - 이 브랜치 push 시 hook이 실행되어 `./gradlew build` 통과 후 push됨
> - 브랜치 삭제 입력으로 hook 직접 실행 시 검사 없이 종료(exit 0)
> 
> ## 참고
> - hooks 경로는 `installGitHooks`가 빌드 시 자동 설정하므로, 팀원은 pull 후 빌드 한 번이면 적용됩니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-83"></a>

## #83 docs: dev 머지 방식 Rebase 복귀 문서 반영

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `fix/#82-rebase-docs` → `dev`
- 생성: 2026-10-14 18:37
- 병합: 2026-10-14 18:40
- 라벨: `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/83

> ## 관련 이슈
> close #82
> 
> ## 작업 내용
> - `CONTRIBUTING.md`: 브랜치 표 머지 방식 Squash → Rebase, 룰셋 이름 `dev-rebase-only`, 머지 규칙 6번 수정 (의미 없는 커밋은 머지 전 정리)
> - `docs/ONBOARDING.md` 7번: `Rebase and merge`로 머지, 커밋 메시지가 그대로 히스토리에 남는다는 안내, `git branch -D` 이유 문구 수정
> - Update branch 버튼 금지 안내는 유지 (merge 커밋이 섞이면 rebase 머지 불가)
> 
> ## 참고
> - 레포 설정(Rebase만 허용)과 룰셋 이름 변경은 팀장이 별도로 반영
> - 이 PR은 레포 설정을 Rebase로 바꾼 뒤 `Rebase and merge`로 머지

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-84"></a>

## #84 feature: 커서 페이지네이션 공통 응답 #5

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#5-common-cursor-page` → `dev`
- 생성: 2026-10-20 11:35
- 병합: 2026-10-20 13:08
- 라벨: `feat` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/84

> ## 📌 관련 이슈
> - close #5 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 관심사·기사·댓글·알림 목록 API가 함께 쓸 커서 페이지네이션 공통 응답·요청을 추가했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `CursorPageResponse<T>`: `limit + 1`개 조회 결과로 `hasNext`를 판단하고, 페이지 마지막 요소로 `nextCursor`·`nextAfter`를 만드는 `of()` 팩토리
> - `CursorRequest`: `cursor`, `after`(보조 커서), `limit`(필수, 1 이상)
> - `SortDirection`: `ASC`/`DESC` 공통 enum (`orderBy`는 도메인별 요청에서 정의 필요)
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인 (공통 클래스라 해당 없음)
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 조회 시 반드시 `limit + 1`개를 넘겨야 `hasNext`가 정상 동작합니다.
> - `size`는 요청한 `limit`이 아니라 실제 반환 개수 기준입니다.

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-85"></a>

## #85 feat: 공통 예외 처리 및 도메인 예외 기반 구현 #4

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#4-global-exception` → `dev`
- 생성: 2026-10-20 12:27
- 병합: 2026-10-20 16:10
- 라벨: `feat` `domain:common` `domain:user` `domain:interest` `domain:article` `domain:comment` `domain:notification` `domain:activity` `domain:backup`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/85

> - ErrorCode 인터페이스와 공통·사용자 오류 코드 enum 정의
> - MonewException과 도메인별 부모 예외 6종 구현
> - 비즈니스 오류, 요청 형식 오류, 검증 실패, 서버 오류 처리
> - 오류 응답을 ErrorResponse JSON 형식으로 통일
> - 도메인별 세부 예외 작성 및 사용 가이드 추가
> 
> ## 📌 관련 이슈
> - close #4
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [x] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 공통 예외 처리 및 에러응답을 정의했습니다.
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 예외처리 하기전 반드시 com/sprint/monew/global/exception/EXCEPTION_HANDLING.md 를 읽어주세요
>   매우 자세하게 가이드를 작성해놓았습니다.
> ## 📸 스크린샷 / 로그

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-20 13:10

  > **1. Spring MVC 기본 예외가 전부 500 + ERROR 로그로 처리됨**
  > `Exception.class` 핸들러가 아래 예외까지 받아서 500이 됩니다.
  > 
  > | 상황 | 예외 | 현재 | 기대 |
  > |---|---|---|---|
  > | 필수 쿼리 파라미터 누락 (`orderBy`, `limit`) | `MissingServletRequestParameterException` | 500 | 400 |
  > | `Monew-Request-User-ID` 헤더 누락 (#7) | `MissingRequestHeaderException` | 500 | 400 |
  > | `@RequestParam` 제약 위반 | `HandlerMethodValidationException` | 500 | 400 |
  > | 없는 경로 `/api/nope` | `NoResourceFoundException` | 500 | 404 |
  > | 매핑 없는 HTTP 메서드 | `HttpRequestMethodNotSupportedException` | 500 | 405 |
  > 
  > 사용자 실수마다 ERROR + 스택트레이스가 쌓이면 실제 장애 로그가 묻힙니다. 위 예외들은 모두 Spring의 `org.springframework.web.ErrorResponse`를 구현하고 있어서, fallback 핸들러에서
  > 이렇게 분기하면 한 번에 처리됩니다.
  > 
  >     if (e instanceof org.springframework.web.ErrorResponse springError) {
  >         HttpStatusCode status = springError.getStatusCode();
  >         log.warn("요청 처리 실패 - status: {}, type: {}", status.value(), e.getClass().getSimpleName());
  >         // status에 맞는 CommonErrorCode로 응답 (404 → RESOURCE_NOT_FOUND, 405 → METHOD_NOT_ALLOWED, 그 외 4xx → INCORRECT_REQUEST)
  >     }
  > 
  > - 우리 record와 이름이 같아서 Spring 쪽은 전체 경로로 써야 합니다.
  > - `CommonErrorCode`에 `RESOURCE_NOT_FOUND(404)`, `METHOD_NOT_ALLOWED(405)` 추가가 필요합니다.
  > - 4xx는 WARN 한 줄, 진짜 500만 ERROR + 스택트레이스로 남기면 좋겠습니다.
  > 
  > **2. 도메인 부모 예외 위치**
  > `global/exception/user/UserException` 등 6개가 `global`에 있는데, 각 모듈로 옮기는 걸 제안드립니다.
  > - `global`은 "도메인 로직을 두지 않는다"는 원칙인데, 지금은 `global`이 도메인 목록을 알고 있는 구조입니다. 실제로 `backup` 부모 예외가 빠져 있어서 모듈이 늘 때마다 `global`을 고쳐야 합니다.
  > - `UserErrorCode`·`UserNotFoundException`은 `user/domain`, `UserException`만 `global`이라 한 도메인 예외가 두 곳에 흩어집니다.
  > - 모듈 단위로 떼어낼 수 있게 하자는 구조 방향과도 맞지 않습니다.
  > 
  > ```text
  > global/exception/   ErrorCode, CommonErrorCode, MonewException, ErrorResponse, GlobalExceptionHandler
  > user/domain/        UserErrorCode, UserException, UserNotFoundException
  > article/domain/     ArticleErrorCode, ArticleException, ...

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-86"></a>

## #86 chore: Gemini Code Assist PR 리뷰 설정 추가

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/gemini-code-review` → `dev`
- 생성: 2026-10-20 15:49
- 병합: 2026-10-20 15:53
- 라벨: `feat`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/86

> ## 📌 관련 이슈
> - 없음
> 
> ## 🚀 PR 유형
> - [x] chore: 빌드·설정
> 
> ## 📝 작업 내용
> PR이 올라오면 Gemini Code Assist가 자동으로 요약·리뷰를 남기도록 설정 파일을 추가했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `.gemini/config.yaml`: MEDIUM 이상 심각도만 코멘트, PR 요약 활성화, `*.md`·`gradle/` 리뷰 제외
> - `.gemini/styleguide.md`: 한국어 리뷰, Spring Boot 4 / Jackson 3 기준, 팀 규칙 중심 리뷰
>   - 모듈 경계(`api` 패키지만 참조, 다른 모듈 Entity는 ID로만 참조)
>   - 예외 처리(`MonewException` + `ErrorCode`, 4xx가 500으로 떨어지는 경로)
>   - 카운트 원자 갱신, N+1, 논리 삭제 필터, 커서 페이지네이션, 명세 길이 검증, 테스트 누락
>   - 포맷·커버리지는 지적 제외 (spotless, JaCoCo가 검사)
> 
> ## ✔️ 테스트
> - 설정 파일만 추가, 코드 변경 없음
> 
> ## 🙋 리뷰 포인트
> - GitHub App 설치 필요: https://github.com/apps/gemini-code-assist → SB14-GoS org에 이 레포 허용 (org Owner)
> - 한국어·팀 규칙 설정은 dev 머지 후부터 적용됩니다. 설치만 해도 기본 리뷰는 바로 동작합니다.
> - 재리뷰는 PR 코멘트에 `/gemini review`

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-87"></a>

## #87 feat: 요청자 식별 헤더 처리 #7

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#7-request-user-id` → `dev`
- 생성: 2026-10-20 16:43
- 병합: 2026-10-20 17:58
- 라벨: `feat` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/87

> - 컨트롤러 파라미터 주입을 위한 `@RequestUserId` 어노테이션 생성
> - 헤더 검증 및 UUID 변환을 수행하는 `RequestUserIdArgumentResolver` 구현
>   - 헤더 누락 시 `IllegalArgumentException` 반환
>   - 잘못된 UUID 형식 입력 예외 처리
> - `WebConfig`에 커스텀 ArgumentResolver 등록 완료
> 
> ## 📌 관련 이슈
> - close #7
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> ArgumentResolver를 이용한 요청자 식별 헤드 처리
> (추후 Interceptor + ArgumentResolver 조합을 이용한 방법으로 리팩토링할 예정.)
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - `Monew-Request-User-ID` 요청 헤더로 요청 사용자를 식별할 수 있습니다.
>   - 지원되는 요청에서 사용자 ID가 자동으로 전달됩니다.
> - **오류 처리**
>   - 헤더가 없거나 비어 있으면 요청 오류가 발생합니다.
>   - 사용자 ID가 유효한 UUID 형식이 아니면 형식 오류가 발생합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-20 17:07

  > ## 1. 헤더 누락·형식 오류가 500으로 응답됩니다
  > 
  > 지금은 `IllegalArgumentException`을 던지는데, dev에 머지된 `GlobalExceptionHandler`에서는 이 예외가 `Exception` 핸들러로 가서 **500 + ERROR 로그(스택트레이스)** 로 처리됩니다. 클라이언트 실수라서 400이 맞습니다.
  > 
  > Spring 표준 예외로 바꾸면 기존 핸들러가 400으로 처리해 줍니다.
  > - 헤더 누락 → `MissingRequestHeaderException` (Spring `ErrorResponse` 분기에서 400)
  > - UUID 형식 오류 → `MethodArgumentTypeMismatchException` (`handleBadRequest`에서 400)
  > 
  > ```java
  > String userIdValue = webRequest.getHeader(USER_ID_HEADER);
  > 
  > if (!StringUtils.hasText(userIdValue)) {
  >     throw new MissingRequestHeaderException(USER_ID_HEADER, parameter);
  > }
  > 
  > try {
  >     return UUID.fromString(userIdValue);
  > } catch (IllegalArgumentException e) {
  >     throw new MethodArgumentTypeMismatchException(userIdValue, UUID.class, USER_ID_HEADER, parameter, e);
  > }
  > ```
  > 
  > - import: `org.springframework.web.bind.MissingRequestHeaderException`, `org.springframework.web.method.annotation.MethodArgumentTypeMismatchException`
  > - `webRequest.getHeader()`로 바로 읽을 수 있어서 `HttpServletRequest` 캐스팅은 없어도 됩니다.
  > - 원인 예외(`e`)를 넘겨서 로그에서 원래 오류도 확인할 수 있습니다.
  > 
  > ## 2. PR 본문·제목
  > 
  > - 본문 `close # [제목](링크)` 형식은 이슈가 자동으로 닫히지 않습니다. `close #7`로 바꿔주세요.
  > - 제목 오타: "요청자 식별 **헤드** 처리" → "헤더"

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-20 17:21

  > @coderabbitai review

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-88"></a>

## #88 feat: 요청 로그 MDC (요청 ID·IP) #8

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#8-request-log-mdc` → `dev`
- 생성: 2026-10-20 16:43
- 병합: 2026-10-20 18:00
- 라벨: `feat` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/88

> 본문
> ## 📌 관련 이슈
> - close #8
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> 요청마다 요청 ID와 클라이언트 IP를 MDC에 넣어 로그에서 요청 단위로 추적할 수 있게 했습니다. 같은 값을 응답 헤더로도 내려줍니다.
> 
> ## ⚒️ 주요 변경 사항
> - `MdcLoggingFilter`: 가장 먼저 실행(`HIGHEST_PRECEDENCE`), 요청 ID는 하이픈 없는 32자리 UUID, 처리 후 `finally`에서 `MDC.clear()`
> - `ClientIpResolver`: `X-Forwarded-For` 첫 값 → `X-Real-IP` → `remoteAddr` 순으로 IP 해석
> - `RequestTraceConstants`: 헤더 이름(`Monew-Request-ID`, `Monew-Client-IP`)과 MDC 키 상수
> - `application.yml`: 콘솔 로그 패턴에 `[%X{requestId:-}] [%X{clientIp:-}]` 추가
> - `global/web/README.md` 안내 파일 삭제
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
>   - `ClientIpResolverTest` 4건: 헤더 우선순위, 여러 IP 중 첫 값, 공백 처리
>   - `MdcLoggingFilterTest` 5건: 처리 중 MDC 값, 응답 헤더, 요청마다 다른 ID, 정상·예외 시 MDC 정리
> - [x] 로컬 `global.web` 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - `X-Forwarded-For`는 클라이언트가 임의로 넣을 수 있지만, 로그 추적용이라 신뢰 검증은 하지 않았습니다.
> - 응답 헤더 이름은 프로토타입 서버와 같게 맞췄습니다.
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> ## Summary by CodeRabbit
> 
> * **New Features**
>   * Added request tracing with unique request IDs and client IP information.
>   * Included request ID and client IP in response headers and application logs.
>   * Added support for detecting client IPs from forwarded proxy headers, with remote address fallback.
> 
> * **Bug Fixes**
>   * Ensured request tracing context is cleared after each request, including failed requests.
> 
> * **Tests**
>   * Added coverage for client IP resolution and request tracing behavior.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-20 17:16

  > @coderabbitai review

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-89"></a>

## #89 chore: 코드 리뷰 봇을 Gemini에서 CodeRabbit으로 교체

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/coderabbit-review` → `dev`
- 생성: 2026-10-20 17:11
- 병합: 2026-10-20 17:14
- 라벨: `feat`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/89

> ## 📌 관련 이슈
> - 없음
> 
> ## 🚀 PR 유형
> - [x] chore: 빌드·설정
> 
> ## 📝 작업 내용
> Gemini Code Assist가 설치 후에도 PR에 반응하지 않아, 코드 리뷰 봇을 CodeRabbit으로 교체했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `.gemini/` 설정 삭제
> - `.coderabbit.yaml` 추가
>   - 한국어 리뷰, `dev` 대상 PR 자동 리뷰 (draft 제외)
>   - 팀 규칙 기준 리뷰: 모듈 경계, 예외(4xx가 500으로 떨어지는 경로), 트랜잭션·카운트 원자 갱신, N+1, 논리 삭제 필터, 커서 페이지네이션, 명세 길이 검증
>   - 포맷·커버리지는 지적 제외 (spotless, JaCoCo가 검사)
>   - `*.md`, `gradle/` 리뷰 제외
> 
> ## ✔️ 테스트
> - 설정 파일만 변경, 코드 변경 없음
> 
> ## 🙋 리뷰 포인트
> - CodeRabbit GitHub App 설치 필요: https://github.com/apps/coderabbitai → SB14-GoS org에 이 레포 허용 (org Owner)
> - Gemini Code Assist 앱은 org 설정에서 Uninstall 해주세요.
> - 재리뷰는 PR 코멘트에 `@coderabbitai review`

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-90"></a>

## #90 feat: Swagger 문서 설정 #9

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#9-swagger` → `dev`
- 생성: 2026-10-20 18:55
- 병합: 2026-10-20 19:50
- 라벨: `feat` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/90

> ## 📌 관련 이슈
> - close #9
> 
> ## 🚀 PR 유형
> - [x] chore: 빌드·설정
> 
> ## 📝 작업 내용
> - springdoc 노출 범위를 `/api/**`로 제한 (SPA 화면 경로 제외)
> - `OpenApiConfig`: 문서 제목·버전, 공식 명세와 같은 태그 6개 등록
> - `@RequestUserId` 파라미터를 문서에서 숨기고 `Monew-Request-User-ID` 필수 헤더로 자동 표시
> - 요청자 헤더 이름을 `RequestTraceConstants.USER_ID_HEADER`로 이동해 resolver와 Swagger 설정이 같이 사용 (@Smil-limS 코드 일부 수정)
> 
> ## 📚 Swagger 문서 작성 규칙
> - Swagger 어노테이션(`@Tag`, `@Operation`)은 도메인별 `XxxApiDocs` 인터페이스에 작성하고 컨트롤러가 구현
> - `@Tag` name, `@Operation` summary는 공식 API 명세 문구 그대로 사용
> - 요청자 헤더는 `@RequestUserId UUID userId`만 쓰면 문서에 헤더로 자동 표시
> 
> 예시:
> ```java
> @Tag(name = "사용자 관리")
> public interface UserApiDocs {
>     @Operation(summary = "회원가입")
>     ResponseEntity<UserDto> signUp(UserRegisterRequest request);
> }
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> ## Summary by CodeRabbit
> 
> * **문서화**
>   * OpenAPI 문서에 기본 정보와 주요 API 태그를 구성했습니다.
>   * 사용자 ID 요청 헤더가 필요한 API에 필수 UUID 형식의 헤더 정보를 자동으로 표시합니다.
>   * 사용자 ID 파라미터는 API 문서에서 숨겨집니다.
>   * `/api/**` 경로의 API만 OpenAPI 문서에 포함됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-91"></a>

## #91 feat: User 엔티티 추가 #12

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#12-user-entity` → `dev`
- 생성: 2026-10-20 18:58
- 병합: 2026-10-21 08:56
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/91

> ## 📌 관련 이슈
> - #12
> 
> 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> User 엔티티 추가(email,nickname,password)
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> ## Summary by CodeRabbit
> 
> - **New Features**
>   - Added support for user profiles with unique email addresses, nicknames, and securely stored passwords.
>   - Users can update their nicknames after creating an account.
>   - User records support soft deletion, helping preserve account history while removing deleted accounts from active use.
>   - User information now follows required field and length constraints to improve data consistency.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-20 19:29

  > 몇 가지 의견 남깁니다.
  > 
  > 1. **논리 삭제와 이메일 unique**
  >    탈퇴(논리 삭제)한 사용자도 물리 삭제 배치 전까지 행이 남아 있어서 같은 이메일로 재가입하면 unique 위반이 납니다.
  >    → **이메일 unique는 지금처럼 유지**하고, 탈퇴 후 물리 삭제(1일) 전까지는 같은 이메일 재가입 불가로 가겠습니다.
  >    - 회원가입 시 `existsByEmail`로 먼저 확인해서 DB 에러 대신 이메일 중복 에러로 응답해 주세요.
  >    - 로그인(#13)에서는 탈퇴한 사용자(`isDeleted()`)를 거부해 주세요.
  > 
  > 2. **닉네임 길이** (nit)
  >    명세상 닉네임은 1~20자라서 `length = 20`으로 맞추면 명세와 DB가 일치할 것 같아요.
  > 
  > 3. **생성자 파라미터명** (nit)
  >    `password` → `encodedPassword`로 바꾸면 암호화된 값을 넣어야 한다는 게 코드에서 바로 보일 것 같습니다.
  > 
  > 4. **다음 PR 참고**
  >    - 비밀번호 암호화에 `spring-security-crypto` 의존성이 필요한데 아직 `build.gradle`에 없어서 회원가입 PR에서 추가해 주세요.
  >    - `@Getter`로 password가 열려 있으니 `UserDto` 변환할 때 password가 빠지도록만 주의해 주세요.
  >    - 회원가입 API까지 완료되는 PR에는 `close #12` 넣어주세요.
  > 
  > 2, 3번은 이 PR에서 반영해도 되고 다음 PR에서 같이 해도 됩니다.

- [wongibae](https://github.com/wongibae) · 2026-10-20 22:07

  > 리뷰 반영했습니다

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-93"></a>

## #93  chore: QueryDSL·PasswordEncoder 공통 설정 #92

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#92-common-config` → `dev`
- 생성: 2026-10-21 09:02
- 병합: 2026-10-21 09:11
- 라벨: `feat` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/93

> ## 📌 관련 이슈
> - close #92
> 
> ## 🚀 PR 유형
> - [x] chore: 빌드·설정
> 
> ## 📝 작업 내용
> 도메인 작업에서 공통으로 필요한 빈 두 개를 미리 추가했습니다. 도메인별로 따로 만들지 않고 이 설정을 주입받아 사용하면 됩니다.
> 
> ## ⚒️ 주요 변경 사항
> - `global/config/QuerydslConfig`: `JPAQueryFactory` 빈 등록
>   - 각 모듈 infra의 `XxxQueryRepositoryImpl`에서 `private final JPAQueryFactory queryFactory;`로 주입
> - `global/config/PasswordEncoderConfig`: `BCryptPasswordEncoder`를 `PasswordEncoder` 빈으로 등록
>   - 회원가입 `encode(원문)`, 로그인 `matches(원문, 저장값)`
> - `build.gradle`: `spring-security-crypto` 의존성 추가
>   - Spring Security 전체가 아니라 암호화 모듈만 추가해서 필터·로그인 화면 등은 생기지 않습니다
> 
> ## ✔️ 테스트
> - [x] `./gradlew compileJava`, `ArchitectureTest` 통과
> - 설정 빈만 추가한 변경이라 별도 테스트는 생략했습니다. 실제 사용은 회원가입(#12)·목록 조회 PR에서 검증됩니다.
> 
> ## 🙋 리뷰 포인트
> - 의존성은 `spring-boot-starter-security`가 아니라 `spring-security-crypto`만 추가했습니다. (starter를 넣으면 모든 API에 인증이 걸림)
> - 머지 후 회원가입(#12) 담당자는 dev 기준으로 rebase 후 `PasswordEncoder`를 주입받아 사용하면 됩니다.
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **개선 사항**
>   - 비밀번호를 안전하게 암호화하고 검증할 수 있는 BCrypt 기반 보안 설정을 추가했습니다.
>   - 데이터 조회 기능을 지원하는 JPA Querydsl 설정을 추가했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-94"></a>

## #94 feat: Interest 엔티티 구현 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#17-interest-entity` → `dev`
- 생성: 2026-10-21 09:36
- 병합: 2026-10-21 11:44
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/94

> ## 📌 관련 이슈
> - #17 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> Interest 엔티티 추가(name, subscriberCount, keywords)
> 
> ## ⚒️ 주요 변경 사
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새 기능**
>   - 관심사를 생성하고 이름과 키워드를 관리할 수 있습니다.
>   - 관심사에 연결된 키워드 목록을 조회할 수 있습니다.
>   - 키워드 목록을 갱신할 때 중복 키워드가 자동으로 정리됩니다.
>   - 관심사별 구독자 수가 0으로 초기화됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-21 10:44

  > 1. #7의 옛날 커밋 4개가 딸려 있어서 충돌 (머지 전에 반드시 해결)
  > - 세 브랜치 모두 #87이 머지되기 전 SHA(730e6ee~`9fb045c`) 위에서 시작했습니다.
  > - dev에는 같은 내용이 rebase 머지로 다른 SHA로 들어갔습니다. 게다가 #9에서 RequestUserIdArgumentResolver의 상수 위치가 바뀌어서 충돌이 납니다.
  > - CI 체크도 하나도 돌지 않은 상태입니다(checks 비어 있음).
  > - 해결: 브랜치마다 아래를 실행합니다(신상엽님 작업). git이 dev에 이미 들어간 #7 커밋을 알아서 건너뛸 가능성이 높고, 그래도 충돌이 나면 resolver 파일은 dev 쪽을 택하면 됩니다.
  > git fetch origin
  > git switch feature/#17-interest-entity
  > git rebase origin/dev
  > git push --force-with-lease
  > 
  > 2. 스택 구조라 머지할 때마다 다시 rebase가 필요
  > - 96은 95를 포함하고, 95는 94를 포함합니다.
  > - rebase 머지는 SHA를 바꾸기 때문에, 94가 머지되면 95·96은 다시 git rebase origin/dev를 해야 합니다.
  > - 머지 순서: 94 → (95 rebase) → 95 → (96 rebase) → 96
  > 
  > 3. 스타일 (nit)
  > - @FieldDefaults(level = PRIVATE)로 필드를 private으로 만드는 방식이, dev의 User처럼 private을 직접 쓰는 방식과 다릅니다. 팀 코드를 한 가지 방식으로 맞추면 좋겠습니다. -> 제 생각에는 @FieldDefaults 사용하는 곳이 한정적이라서 필드에 직접 사용하는게 좋은 방향인거 같습니다
  > - @AllArgsConstructor(PUBLIC)는 필드가 늘어나면 생성자 인자도 같이 바뀝니다. 직접 생성자를 쓰는 편이 안전합니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-95"></a>

## #95 feat: subscription 엔티티 구현 #21

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#21-subscription-entity` → `dev`
- 생성: 2026-10-21 09:38
- 병합: 2026-10-21 13:15
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/95

> ## 📌 관련 이슈
> - #21 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> subscription 엔티티 추가(userId, interest)
> 
> ## ⚒️ 주요 변경 사
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - 관심사 구독 기능을 추가했습니다.
>   - 사용자는 특정 관심사를 구독해 지속적으로 관심 콘텐츠를 관리할 수 있습니다.
>   - 동일한 사용자가 같은 관심사를 중복 구독하지 않도록 처리됩니다.
>   - 사용자와 관심사 정보가 필수로 관리되어 구독 상태의 일관성이 향상되었습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-96"></a>

## #96 feat: notification 엔티티 구현 #32

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#32-notification-entity` → `dev`
- 생성: 2026-10-21 09:40
- 병합: 2026-10-21 13:45
- 라벨: `feat` `domain:interest` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/96

> ## 📌 관련 이슈
> - #32 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> notification 엔티티 추가(userId, content, resourceType, resourceId, isConfirmed, confirmedAt)
> 
> ## ⚒️ 주요 변경 사
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - 관심사 및 댓글과 연결되는 알림 유형을 지원합니다.
>   - 알림은 사용자별 내용, 관련 리소스, 읽음 여부와 확인 시각을 관리합니다.
>   - 새로운 알림은 읽지 않은 상태로 생성되며, 읽음 처리 시 확인 시각이 기록됩니다.
>   - 이미 읽은 알림을 다시 처리해도 상태와 확인 시각이 변경되지 않습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-97"></a>

## #97 Feature/#27 comment domian

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#27-Comment-domian` → `dev`
- 생성: 2026-10-21 10:02
- 닫힘: 2026-10-21 11:17
- 라벨: `feat` `infra` `domain:common` `domain:user` `domain:article` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/97

> ## 📌 관련 이슈
> - close #
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ v] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> DB_URL=jdbc:postgresql://localhost:5433/monew 로변경함. 
> 5432 -> 5433
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **New Features**
>   - Added foundational support for comments and comment likes.
>   - Comment likes now prevent duplicate likes from the same user.
>   - Added user lookup information for displaying user IDs and nicknames.
> 
> - **Configuration**
>   - Updated local database connectivity to use port 5433.
>   - Local database setup now recreates the schema when the application starts.
> 
> - **Documentation**
>   - Updated exception-handling guidance and contribution documentation.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 7건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-98"></a>

## #98 feat: article 도메인 구현 #22

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#22-article-domain` → `dev`
- 생성: 2026-10-21 11:58
- 병합: 2026-10-21 13:16
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/98

> ## 📌 관련 이슈
> - #22
> - 엔티티 정의 단계이며, 목록 조회 API는 후속 작업입니다.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] refactor: 리팩토링
> 
> ## 📝 작업 내용
> 기사와 기사–관심사 연결 엔티티를 정의하고, 생성 시 유효성 검사를 추가했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `Article`, `ArticleInterest`, `ArticleSource` 정의
> - 원본 URL UNIQUE 및 기사·관심사 조합 UNIQUE 적용
> - 공통 엔티티 상속으로 UUID·생성/수정 시각·논리 삭제 관리
> - 필수값·제목 길이 검증 및 상세 도메인 예외 추가
> - 기사 예외 클래스를 `domain.exception` 패키지로 정리
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치 — API 구현은 후속 작업
> - [x] 공통 예외 처리 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 생성 시 검증과 상세 예외 구분이 적절한지
> - 관심사를 UUID로 참조하고, 연결 중복을 복합 UNIQUE로 방지하는 방식이 적절한지
> 
> ## 📸 스크린샷 / 로그
> - 화면 변경 없음
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **New Features**
>   * Added article management with validated titles, publication dates, sources, source URLs, summaries, and view/comment counts.
>   * Added soft-delete support for articles.
>   * Added support for article sources including Naver, Hankyung, Chosun, and Yonhap.
>   * Added article-to-interest associations with duplicate relationship prevention.
>   * Added validation handling for invalid or missing article and interest information.
> 
> * **Refactor**
>   * Reorganized article-related exception handling for clearer domain validation.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-21 13:05 · `src/main/java/com/sprint/monew/article/domain/Article.java:23`

  > 코드 스타일 통일 위해서 어노테이션 대신에 필드 private으로 내리면 좋을거 같습니다

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-21 13:06 · `src/main/java/com/sprint/monew/article/domain/ArticleInterest.java:29`

  > 동일합니다!

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-21 13:07 · `src/main/java/com/sprint/monew/article/domain/ArticleSource.java:10`

  > enum도 동일합니다!
  > 스타일 말고 다른거는 없습니다 고생하셨습니다

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-99"></a>

## #99 Feature/#27 comment domian

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ✅ 병합
- 브랜치: `feature/#27-Comment-domian` → `dev`
- 생성: 2026-10-21 13:05
- 병합: 2026-10-21 16:03
- 라벨: `feat` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/99

> ## 📌 관련 이슈
> - close #
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 게시글에 댓글을 작성하고 댓글 내용과 작성자 정보를 저장할 수 있습니다.
>   * 댓글별 좋아요를 관리할 수 있으며, 동일한 사용자가 같은 댓글에 중복 좋아요를 남길 수 없습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-21 13:18 · `src/main/java/com/sprint/monew/comment/domain/Comment.java:29`

  > 명세에서는 댓글이 최대 500까지 입력될수 있어요 이부분을 수정해주세요
  > 
  > 해당부분만 수정해주시고 다시 저한테 말씀해주시면 될거같습니다

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-100"></a>

## #100 feat: 기사 뷰 entity 추가 #24

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#24-article-view-domain` → `dev`
- 생성: 2026-10-21 13:46
- 병합: 2026-10-21 14:01
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/100

> ## 📌 관련 이슈
> - #24 (엔티티 단계, 등록 API·조회수 증가는 후속 PR)
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> 기사 조회 기록을 저장하는 `ArticleView` 엔티티를 추가했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `ArticleView`: `Article`(같은 모듈)은 `@ManyToOne`, 사용자는 `UUID userId`로 참조
> - `(article_id, user_id)` unique: 같은 사용자의 중복 조회 기록 방지
> - 생성 시 필수값 검증: `UserIdRequiredException` / `ArticleErrorCode.USER_ID_REQUIRED` 추가
> 
> ## ✔️ 테스트
> - [x] `./gradlew compileJava` 통과
> - 엔티티만 추가한 단계라 테스트는 Service PR에서 작성
> 
> ## 🙋 리뷰 포인트
> - 조회수 증가는 원자적 UPDATE(`ArticleRepository.increaseViewCount`)로 후속 PR에서 처리 예정
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 아티클 조회 기록을 저장할 수 있는 기능을 추가했습니다.
>   * 동일한 아티클을 같은 사용자가 중복 조회하는 것을 방지합니다.
> 
> * **오류 처리**
>   * 사용자 ID가 누락된 경우 HTTP 400 오류와 안내 메시지를 제공합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-101"></a>

## #101 feat: 모듈 간 통신을 위한 관심사 API 계약 정의 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#17-interest-api-contract` → `dev`
- 생성: 2026-10-21 16:26
- 병합: 2026-10-21 16:47
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/101

> ## 📌 관련 이슈
> - #17 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 
> ## ⚒️ 주요 변경 사항
> - InterestQueryApi 인터페이스 생성
> - 통신용 DTO (InterestKeywordInfo, InterestSummary) 추가
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새 기능**
>   - 관심사별 키워드 정보를 조회할 수 있습니다.
>   - 특정 관심사를 구독한 사용자 목록을 확인할 수 있습니다.
>   - 사용자가 구독 중인 관심사 목록을 조회할 수 있습니다.
>   - 관심사 식별자와 이름, 키워드 정보를 일관된 형식으로 제공합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-102"></a>

## #102  feat: 기사 뷰 등록 API #24

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#24-article-view-service` → `dev`
- 생성: 2026-10-21 17:08
- 병합: 2026-10-21 17:42
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/102

> ## 📌 관련 이슈
> - close #24
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] test: 테스트 추가·수정
> 
> ## 📝 작업 내용
> 기사 뷰 등록 API(`POST /api/articles/{articleId}/article-views`)와 조회수 증가, activity 모듈로 넘길 조회 이벤트를 구현했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `ArticleViewController` / `ArticleViewApiDocs`: 명세 경로·태그·요약 그대로, 응답 200 `ArticleViewDto`
> - `ArticleViewService.register(articleId, userId)`
>   - 기사가 없거나 논리 삭제됐으면 `ArticleNotFoundException`(404)
>   - 이미 본 기사면 기존 기록 반환 (조회수·이벤트 없음)
>   - 처음 보면 기록 저장 → 조회수 원자적 증가 → `ArticleViewedEvent` 발행
> - `ArticleViewRepository.findByArticleIdAndUserId`
> - `ArticleRepository.increaseViewCount`: `update ... set viewCount = viewCount + 1` (`flushAutomatically`·`clearAutomatically`)
> - `ArticleViewedEvent` (`article/api`): activity의 "최근 본 기사"용, 기사 정보까지 담은 record
> - `ArticleViewDto`: 명세 필드명 그대로
> - `ARTICLE_NOT_FOUND`(404) + `ArticleNotFoundException`
> 
> ## ✔️ 테스트
> - [x] `ArticleViewServiceTest` 4건 (기사 없음 / 삭제된 기사 / 처음 조회 / 이미 조회)
> - [x] `ArchitectureTest` 통과
> - [x] Swagger에서 호출 확인
> 
> ## 🙋 리뷰 포인트
> <img width="969" height="755" alt="스크린샷 2026-10-21 오후 5 08 03" src="https://github.com/user-attachments/assets/7c8ffc76-a3ef-460a-9b8a-629118f6972f" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새 기능**
>   - 기사 조회 등록 API를 추가했습니다.
>   - 최초 조회 시 조회 기록과 조회수가 반영되며 조회 이벤트가 발행됩니다.
>   - 동일 사용자의 중복 조회는 추가 기록이나 조회수 증가 없이 기존 결과를 반환합니다.
>   - 기사 조회 결과에 기사 정보, 댓글 수, 조회 수를 함께 제공합니다.
> 
> - **버그 수정**
>   - 존재하지 않거나 삭제된 기사 조회 시 404 오류를 반환합니다.
> 
> - **문서화**
>   - 기사 조회 등록 API의 Swagger 문서를 추가했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-21 17:21 · `src/main/java/com/sprint/monew/article/application/ArticleViewService.java:43` (답글)

  > #44에서 연결할 예정

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-21 17:26 · `src/main/java/com/sprint/monew/article/domain/ArticleViewRepository.java:9` (답글)

  > 동시 중복은 unique 제약으로 데이터 무결성이 보장됩니다. 또한 발생빈도가 낮아 우선순위가 낮고 추후에 처리하겠습니다.

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-103"></a>

## #103 feat: api 계약과 UserRepository 추가 #12

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#12-user-signup` → `dev`
- 생성: 2026-10-21 17:09
- 병합: 2026-10-21 17:35
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/103

> ## 📌 관련 이슈
> - #12 
> 
> 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 다른 모듈이 User 엔티티 대신 사용할 사용자 공개 계약과  UserRepository를 추가했습니다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새 기능**
>   - 사용자 ID와 닉네임으로 구성된 사용자 요약 정보를 제공합니다.
>   - 단일 또는 여러 사용자의 요약 정보를 조회하고, 사용자 존재 여부를 확인할 수 있습니다.
>   - 사용자 삭제 이벤트를 전달할 수 있습니다.
>   - 이메일을 기준으로 계정 존재 여부를 확인하고 사용자 정보를 조회할 수 있습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-104"></a>

## #104 feat: 모듈 간 통신을 위한 알림 API 계약(NotificationCommandApi) 정의 #32

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#32-notification-api-contract` → `dev`
- 생성: 2026-10-21 17:23
- 닫힘: 2026-10-21 18:30
- 라벨: `feat` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/104

> - 이벤트 리스너(EventListener) 방식으로 전환하여 새 PR을 올리겠습니다.
> 
> ## 📌 관련 이슈
> - #32 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - NotificationCommandApi 인터페이스 생성
> - 통신용 DTO (NotificationCreateRequest) 추가
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-21 17:42

  > **1. (Major) NotificationCreateRequest가 notification.domain.ResourceType을 씁니다**
  > 
  > - 계약(api)에 있는 record가 내부 패키지의 enum을 참조하고 있습니다.
  > - 다른 모듈(article, comment)이 이 요청을 만들려면 ResourceType.INTEREST를 써야 하고, 그러려면 notification.domain을 import해야 합니다. 그 순간 ArchitectureTest가 실패합니다. 지금은 아무도 쓰지 않아서 통과할 뿐입니다.
  > - 고치는 법: ResourceType을 notification/api로 옮기거나, 요청에서는 String으로 받습니다.
  > 
  > **2. (Major, 방향 결정) 계약 PR로 정한 방식과 반대 방향입니다**
  > 
  > 노션 10-2장에서 정한 방식은 이렇습니다.
  > - notification은 이벤트를 받기만 하고 공개 계약이 없습니다.
  > - 관심사 기사 알림은 ArticlesCollectedEvent를, 좋아요 알림은 CommentLikedEvent를 받아서 만듭니다.
  > - 의존 방향: notification → article, interest, comment
  > 
  > NotificationCommandApi처럼 다른 모듈이 알림 생성 메서드를 직접 부르면 방향이 거꾸로(article → notification, comment → notification) 됩니다.
  > - 순환 위험: notification이 이벤트 방식도 같이 쓰면 notification → article과 article → notification이 동시에 생겨 순환이 됩니다.
  > - 책임이 엉뚱한 곳으로 감: 관심사 기사 알림을 보내려면 article이 구독자 목록을 받아 사람 수만큼 createNotification을 호출해야 합니다. "누구에게 알림을 보낼지"는 article이 알 필요 없는 일입니다.
  > 
  > 추천: 이벤트 방식을 유지하고 이 계약은 빼는 것입니다. notification 안에 리스너를 둡니다.
  > // notification/application
  > @TransactionalEventListener
  > void on(ArticlesCollectedEvent event) {
  >     // interestQueryApi.getSubscribedUserIds(event.interestId()) → 구독자마다 알림 저장
  > }
  > 
  > **3. (Minor) deleteOldConfirmedNotifications()는 계약에 둘 메서드가 아닙니다**
  > 
  > - "확인 후 7일 지난 알림 삭제"는 배치(#43)가 notification 모듈 안에서 실행하는 작업입니다. 다른 모듈이 부를 일이 없습니다.
  > - api가 아니라 notification/application의 Service나 배치 Job에 두면 됩니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-105"></a>

## #105 feat: 모듈 간 통신을 위한 관심사 이벤트 객체 정의 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#17-interest-api-contract` → `dev`
- 생성: 2026-10-21 22:55
- 닫힘: 2026-10-21 23:17
- 라벨: `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/105

> ## 📌 관련 이슈
> - #17
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - **이벤트 객체 분리:** 다른 모듈에서 사용할 구독/취소/삭제 이벤트 정의
>   - `InterestSubscribedEvent`
>   - `InterestUnsubscribedEvent`
>   - `InterestDeletedEvent`
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 관심사별 키워드와 이름 정보를 조회할 수 있습니다.
>   * 특정 관심사를 구독한 사용자 목록을 확인할 수 있습니다.
>   * 사용자가 구독한 관심사 목록을 조회할 수 있습니다.
>   * 관심사 구독, 구독 해지, 삭제 상황을 전달할 수 있는 이벤트가 추가되었습니다.
>   * 관심사 및 구독 정보를 일관된 형식으로 제공합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 1건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-106"></a>

## #106 feat: 관심사 모듈 간 통신 API 계약 수정 및 이벤트 객체 정의 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#17-interest-api-contract` → `dev`
- 생성: 2026-10-21 23:51
- 병합: 2026-10-22 09:34
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/106

> ## 📌 관련 이슈
> - #17
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - `InterestKeywordInfo`의 매개변수에 name 추가
> 
> - **이벤트 객체 분리:** 다른 모듈에서 사용할 구독/취소/삭제 이벤트 정의
>   - `InterestSubscribedEvent`
>   - `InterestUnsubscribedEvent`
>   - `InterestDeletedEvent`
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - 관심 항목이 삭제되었을 때 관련 정보를 전달할 수 있습니다.
>   - 관심 항목의 구독 및 구독 취소 상태 변경을 이벤트로 전달할 수 있습니다.
>   - 관심 항목 정보에 이름이 포함되어 키워드와 함께 더 완전한 정보를 제공합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-107"></a>

## #107 feat: Interest Repository 구현 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#17-interest-repository` → `dev`
- 생성: 2026-10-22 11:43
- 병합: 2026-10-22 13:29
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/107

> ## 📌 관련 이슈
> - #17
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 
> 
> ## ⚒️ 주요 변경 사항
> `InterestRepository` 구현
> - findAllWithKeywords
> - increaseSubscriberCount
> - decreaseSubscriberCount
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 관심사 정보를 조회할 때 관련 키워드도 함께 확인할 수 있습니다. 중복된 관심사 없이 목록을 볼 수 있습니다.
>   * 관심사별 구독자 수가 증가하거나 감소합니다. 감소는 현재 구독자 수가 0보다 클 때만 적용됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 11:49

  > 코드래빗 Major 내용 수정이 필요해보입니다!

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-108"></a>

## #108 feat: 뉴스 기사 목록 검색 및 커서 페이지네이션 구현 #22

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#22-article-search` → `dev`
- 생성: 2026-10-22 12:31
- 병합: 2026-10-22 15:32
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/108

> ## 📌 관련 이슈
> 
> - #22 (아직 유저 존재 검증 진행 X)
> 
> ## 🚀 PR 유형
> 
> - [x] feat: 새로운 기능
> - [x] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> 
> ## 📝 작업 내용
> 
> 검색 조건에 맞는 뉴스 기사 목록을 커서 페이지네이션으로 조회하는 API를 구현했습니다.
> 응답에는 전체 검색 결과 수와 요청 사용자의 기사 읽음 여부를 포함했습니다.
> 
> ## ⚒️ 주요 변경 사항
> 
> - `GET /api/articles` 목록 조회 엔드포인트 구현
> - `@ModelAttribute`로 검색 파라미터를 `ArticleSearchRequest`에 바인딩
> - 검색어·관심사·출처·게시일 범위 필터 적용
> - 게시일·댓글 수·조회수 기준 오름차순·내림차순 정렬 지원
> - 정렬 값과 `createdAt`을 이용한 커서 조회 및 `limit + 1` 방식의 다음 페이지 확인
> - 전체 검색 결과 수는 커서 조건을 제외하고 조회
> - 사용자별 읽은 기사 ID를 일괄 조회해 `viewedByMe`에 반영
> - 검색 결과가 비어 있으면 읽음 기록 조회 생략
> - `ArticleApiDocs` 인터페이스로 Swagger 문서 분리
> - 기사 Repository를 `domain.repository` 패키지로 정리
> 
> ## ✔️ 테스트
> 
> - [x] 서비스 테스트: 사용자 ID 누락, 읽음 여부, 커서 생성, 마지막·빈 페이지
> - [x] Repository 통합 테스트: 복합 필터, 정렬, 커서 조회, 잘못된 검색 조건
> - [x] 컨트롤러 테스트: 요청 바인딩, 기본값, 응답 JSON, 잘못된 요청, 헤더 누락
> - [x] 로컬 전체 테스트 80개 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> 
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수 최종 확인
> - [x] API 응답이 Swagger 명세와 일치하는지 최종 확인
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> 
> ## 🙋 리뷰 포인트
> 
> - 복합 검색 조건과 전체 개수 조회에 동일한 필터가 적용되는지
> - 정렬 방향과 동률 처리 시 커서 조건이 적절한지
> - 요청 DTO의 기본값 처리와 서비스 검색 조건 변환이 적절한지
> - 사용자 존재 여부 검증은 `UserQueryApi` 구현 후 연동 예정이며, 현재는 사용자 ID 누락만 검사합니다.
> - 정렬 값과 `createdAt`이 모두 같은 기사는 현재 커서로 구분할 수 없어, 필요 시 UUID를 추가 기준으로 사용해야 합니다.
> 
> ## 📸 스크린샷 / 로그
> <img width="1459" height="800" alt="image" src="https://github.com/user-attachments/assets/bfb7a966-a4a2-4ae4-bafd-4719b184b8a6" />
> 
> <img width="1472" height="634" alt="image" src="https://github.com/user-attachments/assets/4250a773-23b1-4f05-9a50-37c9c35a64de" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> ## 새 기능
> * 키워드, 관심사, 출처 및 게시일 범위로 기사를 검색할 수 있습니다.
> * 게시일, 댓글 수 또는 조회 수를 기준으로 정렬하고, 커서 페이지네이션으로 다음 결과를 이어서 조회할 수 있습니다.
> * 검색 결과에서 기사별 댓글 수, 조회 수, 내가 읽었는지 여부와 검색 조건에 해당하는 전체 기사 수를 확인할 수 있습니다.
> * 정렬 기준과 페이지 크기에 기본값이 적용됩니다. 잘못된 검색 조건이나 사용자 식별 정보 누락 시 오류 응답을 제공합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 13:24 · `src/main/java/com/sprint/monew/article/infra/ArticleQueryRepositoryImpl.java:125`

  > 시간대를 UTC로 하면 외국이라  ZoneId.of("Asia/Seoul")으로 교체해서 한국시간으로 하는게 좋을거 같아요

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 13:25 · `src/main/java/com/sprint/monew/article/infra/ArticleQueryRepositoryImpl.java:130`

  > 동일한 시간대 혹시 의도하신거면 말해주세요

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 13:27

  > 클로드 리뷰인데 확인해보시고 쓸만한거만 변경하시면 될거 같아요
  > **Major**
  > 1. 요청 검증이 infra에 있음 (validatePage, validateDateRange, cursorAfter의 cursor 형식 검사)
  >    - 요청이 올바른지 판단하는 건 web(DTO)이나 application 계층의 일입니다. 지금은 Repository를 다른 곳에서 재사용할 때 400 예외가 섞여 나옵니다.
  >    - orderBy가 문자열이라 같은 switch가 세 곳(Repository 정렬, Repository 커서, Service cursorOf)에 반복됩니다.
  >    - ArticleOrderBy enum(publishDate, commentCount, viewCount)으로 바꾸면 잘못된 값은 바인딩 단계에서 400으로 걸러지고 default 분기도 없어집니다.
  >    - 이번 PR에서 꼭 할 필요는 없고, 후속 리팩토링 이슈로 남겨도 괜찮습니다.
  > 
  > **Minor**
  > 
  > 1. 동률 처리 기준: 정렬 값과 createdAt이 같으면 커서로 구분하지 못한다는 점을 본인도 PR에 적어 두었습니다. #33처럼 마지막 기준에 id를 하나 더 넣으면 바로 해결됩니다.
  >    - 댓글 수와 조회 수는 0인 기사가 매우 많아서 createdAt이 사실상 유일한 구분 기준이 됩니다.
  >    - 수집 배치가 기사를 한꺼번에 저장하면 createdAt이 겹칠 수 있습니다.
  > 2. 키워드 대소문자: contains는 대소문자를 구분합니다. 영문 키워드까지 생각하면 containsIgnoreCase가 낫습니다.
  > 3. Repository 패키지 이동: domain.repository로 옮기면서 다른 모듈(domain 바로 아래)과 구조가 달라졌습니다. 레이어 안쪽의 하위 패키지라 ArchitectureTest에는 문제가 없지만, 팀 전체를 어느 쪽으로 맞출지 한 번 정해야 합니다.
  > 4. 사용자 존재 검증: PR에 적은 대로 UserQueryApi 구현이 나오면 연결하면 됩니다. TODO를 이슈로 남겨 두세요.
  > 5. 오타와 주석 정리:
  >    - 오타: conditoin, // 기본 게시ㅡ, "아아디"
  >    - Service의 /* */ 주석이 코드 줄 수만큼 많습니다. 메서드 Javadoc 한 줄로 줄이는 게 읽기 편합니다.
  > 6. 응답 반환: ResponseEntity.status(HttpStatus.OK).body(...)는 ResponseEntity.ok(...)로 줄일 수 있습니다.

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-22 15:29

  > - 요청 검증 repository -> dto, service로 옮김
  > - 정렬조건 enum으로 변경 -> 잘못된값 들어와도 enum 에러처리
  > - 정렬 기준에 id 추가
  > - 검색 시간 UTC -> 한국시간으로 변경 
  >  Major 변경사항 전부완료했고, minor에서는 동률 처리 기준 부분 수정완료했습니다

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-109"></a>

## #109 feat: 알림 목록 조회 API 구현 #33

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#33-notification-list` → `dev`
- 생성: 2026-10-22 13:16
- 병합: 2026-10-22 14:21
- 라벨: `feat` `domain:common` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/109

> ## 📌 관련 이슈
> - close #33
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 확인하지 않은 알림을 최신순 커서 페이지네이션으로 조회하는 `GET /api/notifications`를 구현했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `NotificationRepository`: 미확인 알림 개수 조회 (`countByUserIdAndIsConfirmedFalse`, 응답의 `totalElements`)
> - `NotificationQueryRepository`(domain) + `NotificationQueryRepositoryImpl`(infra, QueryDSL)
>   - 사용자별 미확인 알림, `createdAt desc, id desc` 정렬, `limit + 1`개 조회
>   - 커서 조건: `createdAt < after OR (createdAt = after AND id < cursor)` → 같은 시각 알림도 누락·중복 없음
> - `NotificationService.getNotifications`: 잘못된 cursor 형식은 `INCORRECT_REQUEST`(400)
> - `NotificationDto`: 명세 필드명 그대로, `resourceType`은 소문자(`interest`/`comment`)
> - `NotificationController` + `NotificationApiDocs`: `@RequestUserId`, `@Valid @ModelAttribute CursorRequest`
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
>   - `NotificationServiceTest`(Mockito): 첫 페이지, hasNext·nextCursor, cursor 전달, 잘못된 cursor 400, DTO 변환
>   - `NotificationQueryRepositoryImplTest`(Testcontainers): 같은 시각 3건 포함 5건을 limit 2로 끝까지 넘겨 누락·중복 없음 확인, 확인한 알림·다른 사용자 알림 제외
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - **QueryRepository 연결 방식 (팀 공유)**
>   - Spring Data 4는 `XxxRepositoryImpl`을 **인터페이스와 같은 패키지(또는 하위 패키지)에서만** 찾습니다.
>   - domain에 인터페이스, infra에 Impl을 두고 `JpaRepository`가 QueryRepository를 상속하면, 구현을 못 찾고 메서드 이름으로 쿼리를 만들려다 앱이 뜨지 않습니다.
>   - 그래서 Impl을 `@Repository` 빈으로 등록하고, Service가 `NotificationQueryRepository`를 따로 주입받는 방식으로 바꿨습니다. QueryDSL을 쓰는 다른 모듈도 같은 방식으로 해야 합니다.
> 
> ## 📸 스크린샷 / 로그
> <img width="1437" height="743" alt="스크린샷 2026-10-22 오후 1 07 55" src="https://github.com/user-attachments/assets/2153aec2-ee91-47da-a830-b273ddb0c48b" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 사용자별 미확인 알림을 최신순으로 페이지 단위 조회할 수 있습니다.
>   * 조회 결과에 다음 페이지 커서와 미확인 알림 전체 개수가 포함됩니다.
>   * 커서를 사용해 다음 페이지의 알림을 이어서 확인할 수 있습니다.
> * **요청 검증**
>   * 페이지 크기는 1~100개로 제한됩니다.
>   * 커서와 기준 시각은 함께 제공해야 하며, 형식이 잘못된 커서는 오류로 안내합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 13:39 · `src/main/java/com/sprint/monew/notification/application/NotificationService.java:33` (답글)

  > 둘 중 하나 null일 경우 예외 던지도록 처리했습니다

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 13:40 · `src/main/java/com/sprint/monew/notification/infra/NotificationQueryRepositoryImpl.java:30` (답글)

  > 100으로 제한했습니다

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 13:40 · `src/main/java/com/sprint/monew/notification/web/dto/NotificationDto.java:25` (답글)

  > 수정 완료했습니다

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-110"></a>

## #110 feat: 구독 Repository 구현 #21

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#21-subscription-repository` → `dev`
- 생성: 2026-10-22 13:42
- 병합: 2026-10-22 13:46
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/110

> ## 📌 관련 이슈
> - #21 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> `SubscriptionRepository` 구현
> - existsByUserIdAndInterestId
> - findByUserIdAndInterestId
> - deleteByInterestId
> - findSubscribedInterestIds
> - findUserIdsByInterestId
> - findAllByUserIdWithInterest
> 
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **신규 기능**
>   * 관심사 구독 여부와 구독 목록을 확인하고, 관심사별 구독자를 조회할 수 있습니다.
>   * 관심사 구독을 일괄 삭제할 수 있습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-111"></a>

## #111 feat: 알림 Repository 구현 #32

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#32-notification-repository` → `dev`
- 생성: 2026-10-22 13:49
- 닫힘: 2026-10-22 13:52
- 라벨: `feat` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/111

> ## 📌 관련 이슈
> - #32
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> `NotificationRepository` 추가
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **기타**
>   * 알림 정보를 저장하고 조회할 수 있는 기반이 추가되었습니다. 이를 통해 알림 데이터 관리 기능을 지원합니다. 사용자가 직접 확인하는 화면이나 알림 방식의 변경은 포함되지 않았습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-112"></a>

## #112 feat: 관심사 예외 처리 구현 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#17-interest-exception` → `dev`
- 생성: 2026-10-22 15:30
- 병합: 2026-10-22 15:45
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/112

> ## 📌 관련 이슈
> - #17 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - `InterestErrorCode` 예외 종류 추가
> - `interest`패키지 안에 `exception`패키지 생성 후 예외 추가
> - 추가된 예외
>   - `InterestNotFoundException`
>   - `InvalidInterestOrderByException`
>   - `SimilarInterestNameException`
>   
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **오류 처리**
>   * 비슷한 관심사 이름으로 등록을 시도하거나, 존재하지 않는 관심사를 조회하거나, 지원하지 않는 정렬 기준을 사용하는 경우 구체적인 오류 메시지를 제공합니다.
>   * 관심사 관련 오류 응답에 한국어 메시지와 적절한 HTTP 상태를 적용합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-113"></a>

## #113 feat: 구독 예외 처리 구현 #21

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#21-subscription-exception` → `dev`
- 생성: 2026-10-22 15:49
- 병합: 2026-10-22 16:06
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/113

> ## 📌 관련 이슈
> - #21
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 추가한 예외
>   - `AlreadySubscribedException`
>   - `SubscriptionNotFoundException`
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **버그 수정**
>   * 이미 구독 중인 관심사를 다시 구독할 때 중복 구독 오류를 구분해 안내합니다.
>   * 구독 정보가 없는 경우에도 해당 상태를 별도의 오류로 안내합니다.
>   * 두 상황에서 사용자와 관심사에 해당하는 정보를 오류 세부 내용에 포함해, 구독 관련 문제를 더 명확히 파악할 수 있습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-114"></a>

## #114 feat: 알림 확인, 전체 확인 구현 #34

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#34-notification-confirm` → `dev`
- 생성: 2026-10-22 16:18
- 병합: 2026-10-22 17:30
- 라벨: `feat` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/114

> ## 📌 관련 이슈
> - close #34
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] test: 테스트 추가·수정
> 
> ## 📝 작업 내용
> - 알림 단건 확인 `PATCH /api/notifications/{notificationId}` 구현
> - 알림 전체 확인 `PATCH /api/notifications` 구현
> - 알림 없음 예외(`NOTIFICATION_NOT_FOUND`, 404) 추가
> 
> ## ⚒️ 주요 변경 사항
> - `NotificationService`
>   - `confirm`: `findById` 후 소유자가 아니면 404 처리 (다른 사용자 알림 존재 여부 노출 방지), `markAsRead()`로 변경 감지
>   - `confirmAll`: 벌크 UPDATE로 한 번에 처리
>   - 클래스가 `@Transactional(readOnly = true)`라 두 메서드 모두 `@Transactional`로 덮어씀
> - `NotificationRepository.confirmAllByUserId`
>   - `@Modifying(flushAutomatically = true, clearAutomatically = true)`
>   - 벌크 UPDATE는 Auditing을 안 타서 `updatedAt`을 직접 갱신
>   - `isConfirmed = false` 조건으로 이미 확인한 알림의 `confirmedAt`은 유지
> - `NotificationController`, `NotificationApiDocs`: 두 PATCH 엔드포인트 추가, 명세대로 200 + 빈 본문
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> <img width="1436" height="569" alt="스크린샷 2026-10-22 오후 4 11 48" src="https://github.com/user-attachments/assets/d242b986-e353-428c-a29b-490fc7825f1d" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - 알림을 하나씩 확인하거나, 본인의 미확인 알림을 모두 확인할 수 있습니다.
>   - 존재하지 않거나 다른 사용자의 알림을 확인하려 하면 404 오류가 반환됩니다.
> - **테스트**
>   - 알림 확인과 전체 확인의 처리 결과 및 오류 응답을 검증하는 테스트를 추가했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-115"></a>

## #115 feat: 관심사 요청·응답 DTO 구현 및 검증 로직 추가 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#17-interest-dto` → `dev`
- 생성: 2026-10-22 16:25
- 병합: 2026-10-22 16:43
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/115

> ## 📌 관련 이슈
> - #17
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 추가한 DTO
>   - `InterestDto`
>   - `InterestRegisterRequest`
>   - `InterestUpdateRequest`
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 관심사 정보를 확인할 때 이름, 키워드, 구독자 수와 내 구독 여부를 함께 볼 수 있습니다.
>   * 관심사를 등록하고 키워드를 수정할 수 있는 요청 형식이 추가되었습니다.
> * **유효성 검사**
>   * 관심사 이름은 1~50자, 키워드는 1~10개로 제한되며 이름과 각 키워드는 공백만 입력할 수 없습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-116"></a>

## #116 feat: 구독 응답 DTO 구현 #21

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#21-subscription-dto` → `dev`
- 생성: 2026-10-22 16:29
- 병합: 2026-10-22 16:44
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/116

> ## 📌 관련 이슈
> - #21
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 추가한 DTO
>   - `SubscriptionDto`
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 구독 정보에서 구독한 관심사의 이름, 키워드, 구독자 수와 구독 생성 시각을 확인할 수 있습니다. 구독 및 관심사 식별 정보도 함께 제공됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-118"></a>

## #118 feat: 댓글 도메인에서 사용할 api 구현 #117

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#117-article-api` → `dev`
- 생성: 2026-10-22 17:00
- 병합: 2026-10-22 17:22
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/118

> - 유저 존재여부 api 구현
> - 댓글 카운트 증가 api 구현
> 
> ## 📌 관련 이슈
> - close #117
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> 댓글 도메인에서 api 계약 요청 구현
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> 
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 지정한 기사의 댓글 수를 1 증가시킬 수 있습니다. 삭제된 기사에는 댓글 수 변경이 적용되지 않으며, 존재하지 않거나 삭제된 기사는 변경할 수 없습니다.
>   * 기사 ID를 기준으로 기사의 존재 여부를 확인할 수 있습니다. 삭제된 기사는 존재하지 않는 것으로 처리되어, 기사 조회와 댓글 수 변경 시 구분됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-22 17:12

  > 이 두 개만 확인하면 될 거 같아요!
  > 
  > Major
  > 
  > 1. 두 메서드가 논리 삭제를 다르게 다룹니다.
  >    - exists는 isDeleted()를 확인하는데, increaseCommentCount는 existsById만 봅니다. 그래서 논리 삭제된 기사에도 댓글 수가 올라갑니다.
  >    - 쿼리 두 번(existsById 후 UPDATE)도 한 번으로 줄일 수 있습니다. UPDATE가 바꾼 행 수를 쓰면 됩니다.
  > @Query("update Article a set a.commentCount = a.commentCount + 1 "
  >         + "where a.id = :articleId and a.deletedAt is null")
  > int increaseCommentCount(@Param("articleId") UUID articleId);
  > 
  > // service
  > if (articleRepository.increaseCommentCount(articleId) == 0) {
  >     throw new ArticleNotFoundException(articleId);
  > }
  > 
  > Minor
  > 
  > 2. exists가 엔티티 전체를 불러옵니다.
  >    - 존재 여부만 필요한데 findById로 기사 전체를 읽습니다. 쿼리 메서드 하나면 됩니다.
  > boolean existsByIdAndDeletedAtIsNull(UUID id);
  >    - 이 메서드에는 @Transactional(readOnly = true)도 붙여서 search와 맞추면 좋습니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-119"></a>

## #119 feat: 뉴스 기사 단건 조회 구현 #23

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#23-article-read` → `dev`
- 생성: 2026-10-22 18:51
- 병합: 2026-10-23 08:12
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/119

> ## 📌 관련 이슈
> 
> - close #23
> 
> ## 🚀 PR 유형
> 
> - [x] feat: 새로운 기능
> - [x] test: 테스트 추가·수정
> - [x] docs: 문서
> 
> ## 📝 작업 내용
> 
> 기사 ID로 뉴스 기사 상세 정보를 조회하는 API를 구현했습니다.
> 응답에는 요청 사용자의 기사 읽음 여부를 포함하고, 존재하지 않거나 논리 삭제된 기사는 조회할 수 없도록 처리했습니다.
> 
> ## ⚒️ 주요 변경 사항
> 
> - `GET /api/articles/{articleId}` 단건 조회 엔드포인트 구현
> - 존재하지 않거나 논리 삭제된 기사 조회 시 `ArticleNotFoundException` 처리
> - 사용자별 조회 기록 존재 여부를 확인해 `viewedByMe`에 반영
> - 읽기 전용 트랜잭션 적용
> - `ArticleApiDocs`에 단건 조회 Swagger 문서 추가
> 
> ## ✔️ 테스트
> 
> - [x] 서비스 테스트: 읽음·안 읽음에 따른 응답 검증
> - [x] 서비스 테스트: 존재하지 않거나 논리 삭제된 기사 조회 거부
> - [x] 서비스 테스트: 사용자 ID 누락 시 Repository 호출 전 예외 처리
> - [x] 서비스 및 기존 목록 조회 컨트롤러 테스트 총 49개 통과
> - [ ] 단건 조회 컨트롤러 테스트
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> 
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치하는지 최종 확인
> - [x] 기존 `ArticleDto` 및 공통 예외 처리 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> 
> ## 🙋 리뷰 포인트
> 
> - 존재하지 않는 기사와 논리 삭제된 기사를 동일하게 404로 처리하는 방식이 적절한지
> - 요청 사용자 기준 조회 기록을 확인해 읽음 여부를 반환하는 로직이 적절한지
> - 사용자 ID 누락은 검사하지만 실제 사용자 존재 여부 검증은 포함하지 않았습니다.
> 
> ## 📸 스크린샷 / 로그
> 
> <img width="1807" height="947" alt="image" src="https://github.com/user-attachments/assets/35f8f3b2-e6cd-467e-a765-a814fa2fe297" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - 기사 상세 조회를 지원합니다.
>   - 조회 결과에 요청자의 읽음 여부가 표시됩니다.
>   - 존재하지 않거나 삭제된 기사는 찾을 수 없다는 응답을 반환하며, 사용자 ID가 없으면 요청을 처리하지 않습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-120"></a>

## #120 feat: comment 댓글생성 메서드 추가 #27

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#27-Comment-domian` → `dev`
- 생성: 2026-10-23 10:14
- 닫힘: 2026-10-26 09:43
- 라벨: `feat` `domain:common` `domain:user` `domain:interest` `domain:article` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/120

> ## 📌 관련 이슈
> - close #
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> #27 댓글 생성 작업 
> 
> ## ⚒️ 주요 변경 사항
> 임시로 userapi를 만들어서 테스트 하였으며 테스트 종료후 임시로 제작한 userapi는 삭제했습니다.
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> <img width="1338" height="606" alt="image" src="https://github.com/user-attachments/assets/61236027-ebf8-408e-8b3b-922d0fefb083" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 댓글을 등록할 수 있습니다. 등록한 댓글에는 작성자 닉네임, 내용, 생성 시각과 좋아요 정보가 포함되며, 관련 기사와 사용자 정보를 확인한 뒤 저장됩니다.
> * **오류 처리**
>   * 기사나 사용자 정보가 없거나 댓글 내용이 비어 있는 경우 오류를 반환합니다. 댓글 내용은 공백이 아닌 1~500자로 제한됩니다.
> * **테스트**
>   * 댓글 등록, 입력값 검증 및 관련 오류 동작을 확인하는 테스트를 추가했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-23 10:50

  > 현재 상태에서는 아래 항목들을 수정한 뒤 머지하는 게 좋겠습니다.
  > 
  > [P2] articleId 필수 검증이 빠져 있습니다.
  > 위치: CommentRegisterRequest.java:8
  > 
  > articleId에 @NotNull이 없어 필드를 생략하거나 null을 보내도 @Valid 검증을 통과합니다. 이후 ArticleService.exists(null)에서 Repository.findById(null)을 호출하면서 예외가 발생하고, 공통 핸들러에서는 500으로 처리됩니다.
  > 
  > articleId에 @NotNull을 추가해 서비스 호출 전에 400으로 응답하도록 수정해 주세요. 누락/null 요청에서 서비스가 호출되지 않고 필드별 검증 오류가 반환되는 테스트도 필요합니다. CodeRabbit 지적도 유효합니다.
  > 
  > 
  > [P2] 탈퇴한 사용자의 댓글 작성을 막지 않습니다.
  > 위치: CommentService.java:36
  > 
  > UserQueryApi.getSummary()는 계약상 논리 삭제된 사용자도 조회합니다. 따라서 요약 조회 성공만으로는 활동 가능한 사용자인지 확인할 수 없습니다.
  > 
  > 댓글 저장 전에 UserQueryApi.exists(userId)로 활동 가능 여부를 확인해 주세요. exists()가 false이고 getSummary()는 성공하는 경우에도 현재 등록이 진행되는 것을 재현했습니다. 사용자 미존재·탈퇴 시 댓글 저장, 기사 댓글 수 변경, 이벤트 발행이 모두 발생하지 않는지도 검증해 주세요.
  > 
  > 
  > [P2] Comment 도메인에서 유효성을 검증하지 않습니다.
  > 위치: Comment.java 생성자
  > 
  > 기존 생성자에서 이어진 문제인데, 이번 등록 로직도 articleId·userId·content를 검증 없이 대입하는 생성자를 그대로 사용합니다. null ID, null/공백 내용, 501자 내용으로도 엔티티가 생성됩니다.
  > 
  > @Column(nullable = false, length = 500)은 생성 시점의 도메인 검증을 수행하지 않습니다. DTO 검증을 거치지 않는 호출에서도 유효한 댓글만 생성되도록 생성자에서 필수 ID와 내용의 공백·길이를 검증해 주세요.
  > 
  > 검증 실패는 구체적인 CommentException 하위 예외로 처리하고, 내용 1자·500자는 허용하며 null·공백·501자는 거절하는 도메인 테스트를 추가해 주세요. 일반 IllegalArgumentException은 현재 공통 핸들러에서 500으로 처리되므로 예외 타입도 맞춰야 합니다.
  > 
  > 
  > [P2] 부모 예외를 직접 생성하는 방식이 팀 예외 처리 규칙과 다릅니다.
  > 위치: CommentService.java:33
  > 
  > 서비스에서 new CommentException(CommentErrorCode.ARTICLE_NOT_FOUND, Map.of(...))로 오류 코드와 details를 직접 조합하고 있습니다.
  > 
  > EXCEPTION_HANDLING.md에서는 상황별 구체 예외의 생성자에서 코드와 details를 고정하고, 서비스에서는 해당 구체 예외를 던지도록 명시하고 있습니다. 기사 미존재를 나타내는 CommentException 하위 예외를 추가하고 서비스에서는 articleId만 전달하도록 수정해 주세요.
  > 
  > 현재 코드도 404 응답 자체는 가능하지만 팀의 사용 규칙과 맞지 않습니다. 다른 모듈의 domain 예외를 직접 import하면 모듈 경계 위반이 되므로 댓글 모듈 내부에서 처리해 주세요.
  > 
  > 추가 정리 사항
  > 
  > - CommentActivityDto와 CommentLikeActivityDto는 현재 사용처가 없으므로 삭제를 해도 될거같습니다
  > - CommentLIkeRepository는 CommentLikeRepository로 오타를 수정해 주세요.

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-26 09:42

  > #131 에 포함되어 닫습니다. 지금까지 #120 에 달린 리뷰 내용은 #131 에서 이어서 반영합니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-121"></a>

## #121 feat: 사용자 활동 내역용 이벤트 계약 정의 #35

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#35-activity-events` → `dev`
- 생성: 2026-10-23 10:30
- 병합: 2026-10-23 10:57
- 라벨: `feat` `domain:user` `domain:interest` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/121

> ## 📌 관련 이슈
> - #35 (이벤트 계약만 포함, 본 구현은 다음 PR에서 close)
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 사용자 활동 내역(#35, #44)을 MongoDB에 이벤트로 쌓기 위해, 각 모듈이 발행할 이벤트 계약(record)을 `api` 패키지에 먼저 정의합니다.
> 계약을 먼저 머지해 두면 각 담당자는 서비스를 구현할 때 이 이벤트를 publish하고, activity 모듈은 이 이벤트를 받아 구현을 이어갈 수 있습니다.
> 
> ## ⚒️ 주요 변경 사항
> **user/api**
> - `UserRegisteredEvent(userId, email, nickname, createdAt)`: 회원가입 시 활동 문서 생성
> - `UserNicknameUpdatedEvent(userId, nickname)`: 활동 문서 닉네임 갱신
> 
> **interest/api**
> - `InterestSubscribedEvent` 필드 확장: `subscriptionId, userId, interestId, interestName, interestKeywords, interestSubscriberCount, subscribedAt`
>   - 명세 `SubscriptionDto`와 일대일로 맞춤
>   - 아직 publish하는 곳이 없어 기존 코드에 영향 없음
> 
> **comment/api**
> - `CommentCreatedEvent(commentId, articleId, articleTitle, userId, userNickname, content, likeCount, createdAt)`
> - `CommentUpdatedEvent(commentId, userId, content)`
> - `CommentDeletedEvent(commentId, userId)`
> - `CommentLikedEvent(commentLikeId, likedAt, likerId, commentId, articleId, articleTitle, commentUserId, commentUserNickname, commentContent, commentLikeCount, commentCreatedAt)`
> - `CommentUnlikedEvent(commentId, likerId, commentUserId, commentLikeCount)`
> 
> 숫자 필드는 명세(int64)에 맞춰 모두 `long`으로 정의했습니다.
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> > record 정의만 있어서 별도 테스트는 없습니다.
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - **publish 요청** (자세한 내용은 노션 #35·#44 가이드 ①단계)
>   - @wongibae: 회원가입 저장 후 `UserRegisteredEvent`, 닉네임 수정 후 `UserNicknameUpdatedEvent`를 publish 부탁드립니다.
>   - @Smil-limS: 구독 저장 후 확장된 `InterestSubscribedEvent`, 구독 취소 시 `InterestUnsubscribedEvent`를 publish 부탁드립니다.
>   - @joyejun: 댓글 작성·수정·삭제, 좋아요·취소 시 각 이벤트를 publish 부탁드립니다. 기사 제목과 닉네임은 `ArticleQueryApi`, `UserQueryApi`로 채우면 됩니다.
> 
> ## 📸 스크린샷 / 로그
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 댓글 작성·수정·삭제와 좋아요·취소 정보를 이벤트로 전달합니다. 댓글 및 기사 정보, 작성자, 좋아요 수와 시각 등이 포함됩니다.
>   * 관심사 구독 이벤트에 구독 정보, 관심사 이름과 키워드, 구독자 수, 구독 시각이 포함됩니다.
>   * 사용자 등록 및 닉네임 변경 정보를 이벤트로 전달합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-122"></a>

## #122 feat: 출처 목록 조회 구현 #25

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#25-article-read-source-list` → `dev`
- 생성: 2026-10-23 11:28
- 병합: 2026-10-23 11:38
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/122

> - 출처 ENUM 리스트로 반환 하는 로직 추가
> - 출처 리스트로 반환하는 앤드포인트 추가
> 
> ## 📌 관련 이슈
> - close #25
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> 서비스가 제공하는 기사의 출처 목록을 사용자에게 반환합니다
> 
> 
> ## ✔️ 테스트
> - [x] 로컬 전체 테스트 통과
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> ENUM 문법인 .values()로 ENUM의 상수 배열로 받고 리스트로 변환했습니다.
> 편하게 읽어주시면 될거같습니다.
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 기사 수집에 사용되는 전체 출처 목록을 조회할 수 있습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-123"></a>

## #123 feat:  api 구현 #12

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#12-user-errorcode` → `dev`
- 생성: 2026-10-23 11:29
- 병합: 2026-10-23 14:17
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/123

> ## 📌 관련 이슈
> - close #12  
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 회원가입 API를 구현했습니다.
> UserDto에는 password를 포함하지 않습니다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 이메일, 닉네임, 비밀번호를 입력해 회원가입할 수 있습니다. 가입이 완료되면 사용자 정보가 제공되며, 비밀번호는 응답에 포함되지 않습니다.
> * **오류 처리**
>   * 이메일 형식과 닉네임·비밀번호의 입력 조건을 검증합니다. 필수 입력값이나 형식이 올바르지 않으면 요청 오류를 반환합니다.
>   * 이미 사용 중인 이메일로 가입하면 충돌 오류를 반환합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-23 11:41

  > 잘 작성하셨습니다 
  > 위의 코드래빗이 제안한 Service코드와 Dto코드 부분만 수정해주시고 저한테 말씀해주시면 머지해드리겠습니다

- [wongibae](https://github.com/wongibae) · 2026-10-23 13:34

  > 반영했습니다. saveAndFlush로 즉시 flush하고, uk_users_email 제약 위반만 EmailDuplicatedException으로 변환합니다.

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-23 14:03

  > @Column(nullable = false, unique = true, length = 100)
  >     private String email;
  >     
  >  유저 도메인에서 이메일 필드의 길이를 100으로 제한하여 db컬럼에 제약조건이 있습니다 
  > 하지만 생성 dto에는 해당 내용이 명시되어 있지않습니다. 그렇다면 요청을 받고 db에 저장하는 도중 에러가 발생합니다. 이부분을 생성 dto에도 명시해주세요

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-124"></a>

## #124 feat: 관심사 등록 기능 및 80% 유사도 검사 구현 #17

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#17-interest-resister` → `dev`
- 생성: 2026-10-23 11:50
- 병합: 2026-10-23 13:46
- 라벨: `feat` `domain:common` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/124

> ## 📌 관련 이슈
> - close #17
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 레벤슈타인 거리 알고리즘 기반 80% 이상 유사 이름 검증 및 관심사 등록(`InterestService.registerInterest`) 구현
> - 다른 모듈 제공용 `InterestQueryApi` 구현
> - `POST /api/interests` 컨트롤러 및 Swagger 문서(`InterestApiDocs`) 구현
> - 관심사 등록 성공 및 유사 이름 중복 단위 테스트 작성
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 관심사를 등록할 수 있습니다. 이름이 기존 관심사와 80% 이상 유사하면 등록이 거부됩니다.
>   * 키워드별 관심사 목록과 사용자별 구독 관심사 정보를 조회할 수 있습니다.
>   * 관심사 등록 요청이 성공하면 등록된 관심사 정보를 받을 수 있습니다.
> * **버그 수정**
>   * 동시에 처리된 등록 요청이 충돌하면 충돌 상태와 안내 메시지를 반환합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-125"></a>

## #125 feat: 기사 제목 반환하는 api계약 및 구현체 작성 #27

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/article-api-get-title` → `dev`
- 생성: 2026-10-23 14:12
- 병합: 2026-10-23 14:31
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/125

> - 기사 id로 기사제목 반환하는 계약 작성 및 구현
> 
> ## 📌 관련 이슈
> - #27
> 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> 기사 아이디로 기사 제목 반환 
> 
> ## ⚒️ 주요 변경 사항
> =
> ## ✔️ 테스트
> - [x] 로컬 전체 테스트 통과
> 
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> ## 요약
> 
> * **새로운 기능**
>   * 기사 ID로 해당 기사의 제목을 조회할 수 있습니다.
> * **개선 사항**
>   * 존재하지 않거나 삭제된 기사는 제목을 반환하지 않고 찾을 수 없음으로 처리됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-23 14:17

  > 이거 하나만 통합하면 될거 같아요
  > 
  > "삭제되지 않은 기사 찾기" 로직이 네 번째 복사본이 됐습니다.
  > - 같은 로직이 read, exists, getTitle에 있습니다.
  > - 이번 PR에서 private 메서드 하나로 모으면 좋겠습니다.
  > private Article findActiveArticle(UUID articleId) {
  >     return articleRepository.findById(articleId)
  >             .filter(article -> !article.isDeleted())
  >             .orElseThrow(() -> new ArticleNotFoundException(articleId));
  > }
  > 
  > @Override
  > public String getTitle(UUID articleId) {
  >     return findActiveArticle(articleId).getTitle();
  > }
  > - exists도 findById(...).filter(a -> !a.isDeleted()).isPresent() 한 줄로 줄어듭니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-126"></a>

## #126 feat: 관심사 키워드 수정 기능 구현 #18

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#18-interest-update` → `dev`
- 생성: 2026-10-23 15:09
- 병합: 2026-10-23 18:12
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/126

> ## 📌 관련 이슈
> - close #18
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - `InterestService.updateInterest()` 구현 (이름 변경 없이 키워드 목록만 교체)
> - `PATCH /api/interests/{interestId}` 엔드포인트 및 Swagger 명세 추가
> - 관심사 키워드 수정 성공 및 404(`InterestNotFoundException`) 단위 테스트 작성
> - `InterestApiDocs`에 @Valid, @RequestBody 제거
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 기존 관심사의 키워드를 수정할 수 있습니다. 수정 요청이 성공하면 변경된 키워드와 기존 관심사 정보를 확인할 수 있습니다.
>   * 존재하지 않는 관심사를 수정하려고 하면 요청이 실패하며, 관심사를 찾을 수 없다는 오류가 반환됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-127"></a>

## #127 feat: 관심사 물리 삭제 기능 및 연관 데이터 정리 구현 #19

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#19-interest-delete` → `dev`
- 생성: 2026-10-23 18:20
- 병합: 2026-10-23 18:29
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/127

> ## 📌 관련 이슈
> - close #19 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - 관심사 삭제 전 연관된 구독 데이터 삭제(`deleteByInterestId`) 처리
> - 관심사 물리 삭제 및 타 모듈 데이터 정리를 위한 `InterestDeletedEvent` 발행
> - `DELETE /api/interests/{interestId}` 엔드포인트(204 응답) 및 Swagger 명세 추가
> - 관심사 삭제 성공 및 404 예외 단위 테스트 작성
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 이제 관심사를 삭제할 수 있습니다.
>   * 관심사를 삭제하면 해당 관심사의 구독도 함께 삭제됩니다.
>   * 삭제가 완료되면 본문이 없는 성공 응답을 반환합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-128"></a>

## #128 feat: 관심사 목록 조회 및 QueryDSL 커서 페이지네이션 구현 #20

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#20-interest-list` → `dev`
- 생성: 2026-10-24 15:23
- 병합: 2026-10-24 21:16
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/128

> ## 📌 관련 이슈
> - close #20
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - `InterestSearchRequest\ 생성 및 필수 파라미터 검증(@NotNull, @NotBlank) 적용
> - QueryDSL(`InterestQueryRepositoryImpl`) 기반 이름/키워드 검색 및 동적 커서 조건 구현
> - N+1 방지를 위한 키워드 Fetch Join 및 `subscribedByMe` 다건 IN 쿼리 처리
> - 아키텍처 규칙 준수를 위해 동시성 예외(`CONCURRENCY_CONFLICT`)를 `CommonErrorCode`로 이관
> - `GET /api/interests` 컨트롤러 및 Swagger(`InterestApiDocs`) 명세 연동
> - 불안전한 커서 요청 거부
> - subscriberCount 정렬에 id 커서 포함(동점자 버그 해결이 어려워서 AI 이용.)
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 관심사를 키워드로 검색하고 이름 또는 구독자 수 기준으로 정렬할 수 있습니다.
>   * 커서 기반 페이지네이션으로 관심사 목록을 조회할 수 있으며, 결과에서 구독 여부와 전체 개수를 확인할 수 있습니다.
>   * 검색 결과는 관심사 이름과 연결된 키워드를 대상으로 하며, 페이지 크기는 1~100개로 제한됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-129"></a>

## #129 feat: SubscriptionService 분리 및 관심사 구독·구독 취소 기능 구현 #21

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#21-interest-subscription` → `dev`
- 생성: 2026-10-24 23:52
- 병합: 2026-10-26 11:16
- 라벨: `feat` `domain:interest`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/129

> ## 📌 관련 이슈
> - close #21 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - 구독 전담 `SubscriptionService` 분리 구현
> - 중복 구독 `AlreadySubscribedException` 및 미구독 취소 `SubscriptionNotFoundException` 예외 처리
> - @Modifying 쿼리를 통한 구독자 수(subscriberCount) 원자적 증감 처리
> - 활동 내역 연동을 위한 InterestSubscribedEvent, InterestUnsubscribedEvent 발행
> - POST/DELETE /api/interests/{interestId}/subscriptions 컨트롤러 및 Swagger 명세 추가"
> - 동시 구독 요청 시 발생하는 (user_id, interest_id) 유니크 제약 조건 위반을 saveAndFlush로 즉시 감지하여 `AlreadySubscribedException`(409)으로 변환 처리 (500 에러 방지)
> - 동시 취소 시 낙관적 락 예외 방지를 위해 조회 후 삭제 방식을 @Modifying 직접 삭제 쿼리 `deleteByUserIdAndInterestId`로 변경하고, 삭제된 행이 0개일 때 `SubscriptionNotFoundException`(404) 발생
> - 더이상 사용하지 않는 `findByUserIdAndInterestId` 제거
> - `SubscriptionServiceTest` 내 동시성 제약 위반 케이스 추가 및 변경된 로직에 맞춰 테스트 코드 갱신
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 관심사를 구독하거나 구독을 취소할 수 있습니다.
>   * 구독 및 구독 취소 후 관심사의 구독자 수가 갱신됩니다.
>   * 작업이 완료되면 해당 작업에 대한 이벤트가 발행됩니다.
> * **오류 처리**
>   * 존재하지 않는 관심사, 이미 구독 중인 관심사, 구독 내역이 없는 경우 각각에 맞는 오류를 반환합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-25 16:36 · `src/main/java/com/sprint/monew/interest/web/InterestController.java:64`

  > 이 부분 코드래빗 리뷰처럼 api 명세로 맞춰주세요!
  > 현재:  /{interestId}/subcriptions
  > 프론트: /{interestId}/subscriptions

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-26 10:52 · `src/main/java/com/sprint/monew/interest/web/InterestController.java:73` (답글)

  > 이번 프로젝트에서는 사용하지 않음

_봇 코드 리뷰 코멘트 8건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-25 16:38

  > 그리고 코드래빗 리뷰 달린거 처리 안 할 때는 reply에 안 하는 이유 댓글 적고 resolve conversation 한 번 눌러주세요
  > 주말에 고생하셨습니다

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-130"></a>

## #130 feat: user login #13

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#13-user-login` → `dev`
- 생성: 2026-10-25 19:39
- 병합: 2026-10-26 10:34
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/130

> ## 📌 관련 이슈
> - close #13 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 로그인 API를 구현했습니다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 이메일이 없거나, 비밀번호 불일치 등 실패 원인을 구분하지 않고 다 똑같은 401로 응답했다.
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 이메일과 비밀번호로 로그인할 수 있습니다. 이메일과 비밀번호는 필수 입력 항목입니다.
>   * 로그인에 성공하면 사용자 정보를 반환하며, 응답에는 비밀번호가 포함되지 않습니다.
> * **오류 처리**
>   * 이메일 또는 비밀번호가 올바르지 않거나 계정이 삭제된 경우 로그인에 실패하며, 인증 오류를 반환합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-26 09:33

  > 원기님 로그인 로직에는 
  > 
  > Case 1: 이메일이 틀린다면 비밀번호 확인없이 바로 예외를 반환합니다
  > Case 2: 하지만 이메일은 맞고 비밀번호를 틀린다면 비밀번호 검증을 할때 해시처리를 하고 예외를 반환합니다
  > 
  > 이때의 Case1과 Case2의 응답속도는 차이가 크며, 사용자나 공격자는 응답시간의 차이를 보고 이메일이 틀렸는지, 비밀번호가 틀렸는지 
  > 확인 할 수있습니다.
  > 
  > 이메일이 틀린다면 미리 생성해둔(default) 비밀번호를 해시처리를 하고 검증하도록 해주시면 됩니다~

- [wongibae](https://github.com/wongibae) · 2026-10-26 10:26

  > 리뷰 반영했습니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-131"></a>

## #131 feat:  comment read 댓글 목록 조회#28

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ✅ 병합
- 브랜치: `feature/#28-comment-read` → `dev`
- 생성: 2026-10-26 09:19
- 병합: 2026-10-26 15:32
- 라벨: `feat` `domain:article` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/131

> ## 📌 관련 이슈
> - close #27 , close #28 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 댓글 등록 및 기사별 댓글 목록 조회를 지원합니다.
>   * 댓글은 최신순 또는 좋아요순으로 정렬해 커서 기반으로 페이지별 조회할 수 있습니다.
>   * 목록에서 작성자 닉네임과 좋아요 수, 내가 좋아요한 댓글 여부를 확인할 수 있습니다.
>   * 댓글 내용은 공백이 아니어야 하며 최대 500자까지 입력할 수 있습니다.
> * **개선**
>   * 필수 정보 누락, 잘못된 댓글 내용·정렬 기준·커서 등에 대해 오류를 안내합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-26 15:16 · `CONTRIBUTING.md:1`

  > 오타가 들어간거 같습니다

_봇 코드 리뷰 코멘트 7건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-26 09:59

  > **#27 댓글 등록 POST /api/comments**
  > 
  > **🔴 Critical**
  > 1. 요청 방식이 명세·프론트와 다릅니다.
  >    - 명세: 헤더 없이 body에 {articleId, userId, content}를 보냅니다.
  >    - 프론트: Ye.post("/comments", a)로 헤더 없이 보냅니다.
  >    - 서버: @RequestUserId로 헤더를 필수로 읽기 때문에 헤더가 없으면 400이 납니다. 결과적으로 화면에서 댓글 등록이 전부 실패합니다.
  >    - CommentRegisterRequest.userId에 @NotNull을 붙이고, 컨트롤러는 request.userId()를 쓰도록 바꾸면 됩니다.
  > 
  > **🟠 Major**
  > 
  > 2. 응답이 200입니다. 명세는 201입니다. ResponseEntity.status(HttpStatus.CREATED).body(...)로 바꿔야 합니다.
  > 3. 등록 컨트롤러 테스트가 없어졌습니다. #120에 있던 "articleId가 없으면 400" 테스트가 #131에서 빠지고, 지금은 GET 테스트만 남았습니다. 아래 경우를 MockMvc로 검증해야 합니다.
  >    - 정상 등록이면 201과 응답 필드가 맞는지
  >    - articleId나 userId가 없으면 400
  >    - content가 비었거나 501자면 400
  > 4. 테스트용 mock 빈이 실제 구현을 가립니다.
  >    - TestcontainersConfig의 ArticleQueryApi, ArticleCommandApi mock이 실제 ArticleService를 가립니다. 그래서 통합 테스트 전체가 mock 기사 모듈로 돌아갑니다. 지금 바로 지워야 합니다.
  >    - UserQueryApi mock과 MonewApplicationTests의 @MockitoBean 3개는 어진 님 구현이 머지되면 지웁니다.
  > 
  > **🟡 Minor**
  > 
  > 5. 기사와 사용자를 두 번씩 조회합니다.
  >    - 기사: exists()로 확인한 뒤 getTitle()로 다시 조회합니다. getTitle도 없는 기사면 예외를 던지니, getTitle만 호출해도 됩니다. 단, 어떤 예외가 나는지는 맞춰야 합니다.
  >    - 사용자: exists() 다음에 getSummary()를 또 부릅니다. 여기서 exists는 탈퇴한 사용자를 걸러내는 용도로 꼭 필요합니다. 그러니 그대로 두고 "탈퇴 확인용"이라고 의미만 명확히 해 두면 됩니다.
  > 6. Comment의 기본 생성자가 public입니다. @NoArgsConstructor(access = AccessLevel.PROTECTED)로 바꾸길 권장합니다. 지금은 아무나 검증 없는 빈 댓글을 만들 수 있습니다. CommentLike도 같습니다.
  > 7. 테이블 이름이 다른 모듈과 다릅니다. 댓글은 comment, comment_like로 단수인데, 다른 모듈은 articles, interests, notifications처럼 복수입니다. 배포 환경은 ddl-auto: validate라서 스키마를 확정하기 전에 comments, comment_likes로 통일하는 게 좋습니다.
  > 
  > ---
  > 
  > **#28 댓글 목록 GET /api/comments**
  > 
  > **🟠 Major**
  > 
  > 8. 작성자 닉네임 N+1이 납니다.
  >    - 댓글마다 getSummary를 호출합니다. limit+1개를 가져온 뒤 잘라내기 전에 변환해서, 버다.
  >    - 순서를 바꾸면 됩니다. 먼저 CursorPageResponse.of로 잘라내고, 남은 작성자 ID를 모아 getSummaries(Set) 한 번으로 조회한 뒤, Map에서 닉네임을 꺼내 DTO로 바꿉니다. #128의 getInterests 구조와 같습니다.
  > 9. QueryDSL 통합 테스트가 없습니다. 서비스 테스트는 repository를 mock으로 대체해서 커서  줄도 실행되지 않습니다. 실제 DB로 다음을 확인해야 합니다.
  >    - 생성순(ASC/DESC)과 좋아요순(ASC/DESC) 모두, 같은 값이 여러 개여도 limit=2로 끝까지 넘기면서 누락과 중복이 없는지
  >    - 요청자가 좋아요한 댓글만 likedByMe가 true이고, 다른 사용자의 좋아요는 영향이 없는
  >    - 소프트 삭제된 댓글이 목록과 totalElements 모두에서 빠지는지
  >    - 다른 기사의 댓글이 섞이지 않는지
  > 
  > **🟡 Minor**
  > 
  > 10. 좋아요순 커서가 매번 커서 댓글을 다시 조회합니다.
  >     - 페이지마다 쿼리가 하나 더 나가고, 커서 댓글이 그사이 삭제되면 400이 납니다.
  >     - 커서에 좋아요 수까지 담으면(예: likeCount_id, #128과 같은 방식) 추가 쿼리가 없어  습니다.
  > 11. 잘못된 요청 검증이 infra에 있습니다. cursor/after 쌍 검사와 UUID 파싱 실패 예외를 repository에서 던집니다. 서비스로 옮기면 단위 테스트로 검증할 수 있습니다.
  > 12. 실행되지 않는 코드가 있습니다. createdAtCursorCondition과 likeCountCursorCondition dition에서 이미 걸러져서 실행될 일이 없습니다.
  > 13. 쓰이지 않는 CommentLikeDto가 들어 있습니다. 좋아요 기능 이슈에서 추가하는 게 맞습니다.
  > 14. 컨트롤러 파라미터 처리: orderBy, direction, articleId가 빠지면 400이 나는지 테스트 못된 값이 와도 400인지 확인이 필요합니다. 헤더가 없을 때와 limit이 0일 때 테스트는 이미있습니다.
  > 
  > **⚪ Nit**
  > - 지난 상태로 남은 주석: // 임시 false, // n+1 문제가 생성됨, // 실제 구현에서는 없을
  > - 매핑 경로: 클래스에 @RequestMapping("/api/comments")를 붙이고, 메서드는 @PostMapping, @GetMapping만 쓰면 앞 / 누락도 함께 정리됩니다.
  > - 이름 불일치: ApiDocs는 requestId, 컨트롤러는 requesterId입니다. ApiDocs의 commentOrde 다릅니다.
  > - CommentQueryRepository 인터페이스에 붙은 @Repository는 의미가 없습니다.
  > - 테스트에서 org.assertj...assertThat, org.mockito.BDDMockito.given을 전체 경로로 씁니   됩니다.
  > - ArticleQueryApi에 주석을 추가해 article 모듈 파일을 건드렸습니다. 이 변경은 빼는 게 좋습니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-132"></a>

## #132 feat: 사용자 조회 API 구현

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/user-apis` → `dev`
- 생성: 2026-10-26 10:52
- 병합: 2026-10-26 10:55
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/132

> ## 📌 관련 이슈
> - UserDomain
> 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> 유저 도메인 api 계약 구현
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [x] 로컬 전체 테스트 통과
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> 
> ## 🙋 리뷰 포인트
> - 다른 도메인의 코드이기 때문의 최소한의 계층의 코드만 추가하였습니다.(jpa 파생 쿼리 사용x)
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 사용자 ID를 기준으로 단일 사용자 요약을 조회할 수 있습니다.
>   * 여러 사용자 ID를 한 번에 조회해 요약 정보를 받을 수 있습니다. 요청한 ID가 없으면 해당 사용자는 결과에서 제외됩니다.
>   * 사용자 존재 여부를 확인할 수 있으며, 삭제된 사용자는 존재하지 않는 것으로 처리됩니다.
> * **오류 처리**
>   * 존재하지 않는 사용자의 요약을 요청하면 사용자 미확인 오류가 반환됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-133"></a>

## #133 feat: 기사 수집 및 댓글 좋아요 알림 생성 연동 #32

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#32-notification-create` → `dev`
- 생성: 2026-10-26 14:59
- 병합: 2026-10-26 17:42
- 라벨: `feat` `domain:article` `domain:comment` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/133

> ## 📌 관련 이슈
> - close #32 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - `Notification` 엔티티에 알림 생성용 정적 팩토리 메서드(`ofInterestArticle`, `ofCommentLike`) 추가
> - `NotificationService`에 기사 등록 및 댓글 좋아요 알림 저장 비즈니스 로직 구현
> - `NotificationEventHandler`를 통한 이벤트 기반 알림 생성 파이프라인 구축
> - `ArticlesCollectedEvent` 레코드 생성 및 핸들러 활성화
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 관심사에 새 기사가 수집되면 해당 관심사를 구독한 사용자에게 수집된 기사 수를 알립니다. 수집된 기사가 없거나 구독자가 없는 경우에는 알림을 보내지 않습니다.
>   * 다른 사용자가 댓글에 좋아요를 누르면 댓글 작성자에게 알립니다. 댓글 작성자가 직접 좋아요를 누른 경우에는 알림을 보내지 않습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-26 16:46 · `src/main/java/com/sprint/monew/notification/application/NotificationEventHandler.java:23` (답글)

  > comment 도메인 담당이 맡아야할 작업이여서 패스함.

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-26 15:49

  > **🟠 Major**
  > 
  > 1. 알림 리스너가 @EventListener라서 댓글 좋아요 요청과 같은 트랜잭션 안에서 실행됩니다.
  > 
  > **@EventListener는 이벤트를 발행한 바로 그 자리, 커밋 전에 실행됩니다. 그래서 두 가지 문제가 생깁니다.**
  > - 알림 저장이 실패하면 좋아요까지 실패합니다. 알림 DB 오류 하나로 사용자는 500을 받고, 좋아요도 롤백됩니다. 알림은 부가 기능인데 원래 기능을 깨뜨립니다.
  > - 기사 수집 배치도 같은 위험이 있습니다. 알림 저장이 실패하면 기사 수집 결과까지 함께 롤백될 수 있습니다.
  > 
  > 커밋 후에 실행하고, 새 트랜잭션에서 저장하고, 실패는 로그로만 남기는 방식입니다.
  > 
  > ``` java
  > // NotificationEventHandler
  > @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
  > public void handleCommentLiked(CommentLikedEvent event) { try { ... } catch (Exception e) { log.error(...); } }
  > // NotificationService — 커밋 후 실행이라 반드시 새 트랜잭션
  > @Transactional(propagation = Propagation.REQUIRES_NEW)
  > public void createCommentLikeNotification(...) { ... }
  > ```
  > 
  > - REQUIRES_NEW를 빼면 안 됩니다. 커밋 후에 실행되는 리스너 안에서 기본 설정(REQUIRED)으로 저장하면, 이미 끝난 트랜잭션에 합류해 버려서 알림이 DB에 저장되지 않습니다. 에러도 없이 조용히 사라지는, 찾기 어려운 함정입니다.
  > - 기사 수집 이벤트는 발행 위치를 확인해야 합니다. 이벤트를 트랜잭션 밖(배치 step 등)에서 발행하면, AFTER_COMMIT 리스너는 아예 호출되지 않습니다. 이 경우 @TransactionalEventListener(phase = AFTER_COMMIT, fallbackExecution = true)로 설정하세요.

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-134"></a>

## #134 feat:  정보 수정 #14

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#14-user-update` → `dev`
- 생성: 2026-10-26 16:03
- 병합: 2026-10-26 17:46
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/134

> ## 📌 관련 이슈
> - close #14 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 사용자 정보 수정 API를 구현했습니다. 닉네임만 수정할 수 있습니다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 사용자가 본인의 닉네임을 수정하고, 변경된 정보가 반영된 사용자 정보를 받을 수 있습니다.
>   * 닉네임은 공백이 아닌 1~20자로 입력해야 합니다. 조건에 맞지 않는 닉네임은 저장되지 않습니다.
> * **오류 처리**
>   * 다른 사용자의 닉네임 수정 요청은 거부됩니다.
>   * 존재하지 않거나 탈퇴한 사용자를 수정하려는 경우 오류가 반환됩니다.
>   * 닉네임을 비워 두거나 공백만 입력하거나, 20자를 초과하면 요청이 거부됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-135"></a>

## #135 feat: 기사 논리삭제 및 물리삭제 #26

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#26-article-delete` → `dev`
- 생성: 2026-10-26 17:30
- 병합: 2026-10-26 17:45
- 라벨: `feat` `domain:article` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/135

> ## 📌 관련 이슈
> - #26
> 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> - 논리 삭제: 관련 정보 유지
> - 물리 삭제: 댓글, 좋아요, 조회 기록, 관심사 매핑 함께 삭제 (UI 미제공, 테스트로 검증)
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> 
> - [x] 로컬 전체 테스트 통과
> - [x] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 기사 논리삭제 및 물리삭제 api 입니다
> - 아직 코멘트쪽에 요청한 api가 작업되지않아 api계약과 구현체만 선언 해두었습니다
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - 뉴스 기사를 논리적으로 삭제하거나 영구 삭제할 수 있습니다.
>   - 삭제 대상 기사가 없으면 404 오류가 반환됩니다.
> - **테스트**
>   - 기사 삭제 요청의 응답과 삭제 대상이 없는 경우의 오류 처리를 확인하는 테스트를 추가했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-26 17:40 · `src/main/java/com/sprint/monew/comment/application/CommentCleanupService.java:15` (답글)

  > 일부러 냅둔겁니다 아직 댓글삭제 api가 없어서 
  > 이미 요청했고 오늘 밤이나 내일 오전중으로 작업 완료 예정이요

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-136"></a>

## #136 feat: 사용자 활동 내역 조회 및 MongoDB 조회 모델 구현 #35 #44

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#35-user-activity` → `dev`
- 생성: 2026-10-26 18:16
- 병합: 2026-10-26 18:51
- 라벨: `feat` `domain:common` `domain:activity`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/136

> ## 📌 관련 이슈
> - close #35
> - close #44
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [x] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 사용자 활동 내역(구독, 최근 댓글 10, 최근 좋아요 10, 최근 본 기사 10)을 **조인 없이 MongoDB 문서 1건으로 조회**합니다.
> 활동이 일어날 때 이벤트를 받아 문서를 미리 갱신해 두고, 조회는 문서 하나만 읽습니다.
> 
> - `UserActivityDocument` (`user_activities` 컬렉션, 사용자당 1개, `_id` = userId)
> - `UserActivityWriter`(domain) / `UserActivityMongoWriter`(infra)
>   - `$push` + `$position 0` + `$slice 10`으로 최근 목록 유지(구독은 개수 제한 없음)
>   - `$pull`, 위치 연산자 `$`를 쓰는 부분 갱신만 사용(문서를 읽고 고쳐 저장하지 않음 → 동시에 요청이 와도 안전)
> - `UserActivityProjector`: 이벤트 12개 구독, 모두 `@TransactionalEventListener(AFTER_COMMIT)`
>   - 리스너 예외는 잡아서 로그만 남김(활동 내역 실패가 원래 요청을 깨지 않음)
>   - 좋아요·좋아요 취소: 누른 사람 문서와 작성자 문서(좋아요 수)를 각각 갱신
> - `GET /api/user-activities/{userId}`: 문서를 명세 응답으로 변환(항목의 `commentId` 등을 `id`로 변환)
> - `application.yml`에 `spring.mongodb.representation.uuid: standard` 추가
> 
> ## ⚒️ 주요 변경 사항
> - **숫자는 활동 시점 스냅샷**: 구독자 수, 기사 조회수·댓글 수, 남의 댓글 좋아요 수는 활동한 순간의 값이며 이후 갱신하지 않습니다. 예외로 "내가 쓴 댓글의 좋아요 수"는 좋아요/취소 이벤트 때 작성자 문서만 갱신합니다.
> - **탈퇴(논리 삭제) 사용자는 404**: 조회 시 `UserQueryApi.exists`를 확인합니다. 문서는 물리 삭제(`UserDeletedEvent`) 때 지웁니다.
> - **⚠️ Mongo UUID 저장 방식 설정 (팀 공통 영향)**: Spring Boot 4는 기본값이 `unspecified`라 UUID를 저장하면 `CodecConfigurationException`이 납니다. `standard`로 지정했고, mongosh에서 `UUID("...")`로 보입니다. 앞으로 Mongo에 UUID를 저장하는 모든 코드에 적용됩니다.
> 
> ### 성능 비교 (#44)
> 같은 사용자 데이터를 PostgreSQL 원본 테이블과 Mongo 문서에 넣고, 워밍업 20회 후 100회 측정했습니다. (로컬 Testcontainers, `UserActivityPerformanceComparisonTest`)
> 
> **명세 크기** (구독 5, 댓글 10, 본 기사 10, 좋아요 10)
> | 방식 | 쿼리 수 | 평균(ms) | p95(ms) |
> | --- | --- | --- | --- |
> | PostgreSQL 조인 | 5 | 2.346 | 4.890 |
> | MongoDB 문서 1건 | 1 | 2.446 | 4.084 |
> 
> **대량** (구독 5, 댓글 1,000, 본 기사 1,000, 좋아요 200 중 최근 10개)
> | 방식 | 쿼리 수 | 평균(ms) | p95(ms) |
> | --- | --- | --- | --- |
> | PostgreSQL 조인 | 5 | 3.900 | 7.634 |
> | MongoDB 문서 1건 | 1 | 1.661 | 2.555 |
> 
> - 데이터가 적을 때는 차이가 거의 없습니다. 로컬 컨테이너라 네트워크 왕복 비용이 작기 때문입니다.
> - 데이터가 쌓이면 조인 방식은 평균 약 **2.3배**, p95 약 **3배** 느려집니다. Mongo 방식은 문서 크기가 최근 10개로 고정되어 데이터량과 무관하게 일정합니다.
> - 운영 환경에서는 쿼리 5회의 네트워크 왕복이 더해지므로 차이가 더 커질 것으로 예상합니다.
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> | 테스트 | 내용 |
> | --- | --- |
> | `UserActivityMongoWriterTest` (통합 14) | 최근 10개 유지·순서, upsert 없음, 항목별 수정·삭제, 여러 문서에서 관심사 제거 |
> | `UserActivityProjectorTest` (단위 10) | 이벤트 → 항목 필드 매핑, 인자 순서, 좋아요 2회 호출, 예외 격리 |
> | `UserActivityProjectorIntegrationTest` (통합 2) | 커밋 시 반영 / 롤백 시 미반영 |
> | `UserActivityQueryServiceTest` (단위 3) | DTO 변환(id 매핑), 탈퇴 사용자 404, 문서 없음 404 |
> | `UserActivityControllerTest` (WebMvc 3) | 헤더 없이 200·명세 필드 이름, 404, UUID 형식 오류 400 |
> | `UserActivityPerformanceComparisonTest` | 조인 vs Mongo 성능 비교 (속도는 출력만, 건수 일치만 검증) |
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 1. **아직 발행되지 않는 이벤트**: 리스너는 모두 준비돼 있고, 발행이 붙는 순간 동작합니다.
>    | 이벤트 | 담당 |
>    | --- | --- |
>    | `UserRegisteredEvent`, `UserNicknameUpdatedEvent`, `UserDeletedEvent` | 배원기 |
>    | `CommentUpdatedEvent`, `CommentDeletedEvent`, `CommentLikedEvent`, `CommentUnlikedEvent` | 조예준 |
> 
> ## 📸 스크린샷 / 로그
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 사용자별 활동 내역을 조회할 수 있습니다. 구독, 댓글, 댓글 좋아요, 기사 조회 내역이 포함됩니다.
>   * 활동 내역은 관련 이벤트가 처리될 때 반영되며, 댓글·기사 조회·댓글 좋아요는 최근 10건을 유지합니다.
> * **오류 처리**
>   * 사용자를 찾을 수 없거나 활동 내역이 없는 경우 404 오류를 반환합니다.
> * **테스트**
>   * 활동 기록과 조회, 오류 응답 및 대량 데이터 시나리오를 검증하는 테스트를 추가했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-26 18:34 · `src/main/java/com/sprint/monew/activity/application/UserActivityProjector.java:97` (답글)

  > 가입 이벤트 publish는 user 모듈 담당 작업이라 진행하지 않았습니다.
  > 그리고 가입 이벤트 이후에 서버 배포가 진행되기 때문에 맞지 않는 케이스 같습니다.

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-26 18:35 · `src/main/java/com/sprint/monew/activity/application/UserActivityProjector.java:106` (답글)

  > 리스너는 준비되어 있고 UserNicknameUpdatedEvent 발행은 user 모듈 담당 작업입니다.

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-26 18:38 · `src/main/java/com/sprint/monew/activity/infra/UserActivityMongoWriter.java:104` (답글)

  > 활동 내역은 활동 시점 스냅샷으로 저장하는 설계를 선택했습니다. 작성자 문서 1건만 고치면 되는 '내 댓글 좋아요 수'만 갱신하고 좋아요한 모든 사용자 문서를 updateMulti + arrayFilters로 갱신하는 방식은 좋아요 1건마다 쓰기 비용이 사용자 수만큼 늘어나 선택하지 않았습니다.

_봇 코드 리뷰 코멘트 6건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-137"></a>

## #137 Feat/#29 comment update

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feat/#29-comment-update` → `dev`
- 생성: 2026-10-26 18:27
- 닫힘: 2026-10-26 19:03
- 라벨: `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/137

> ## 📌 관련 이슈
> - close #
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 댓글 작성자는 댓글 내용을 수정할 수 있습니다. 수정 후 댓글 정보와 요청자의 좋아요 여부를 확인할 수 있습니다.
> * **오류 처리**
>   * 댓글이 없거나 작성자가 아닌 경우 각각 404 및 403 오류를 반환합니다.
>   * 댓글 내용이 비어 있거나 500자를 초과하면 요청을 거부합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-138"></a>

## #138 feat: 댓글 수정 구현 #29

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ✅ 병합
- 브랜치: `feature/#29-comment-new-update` → `dev`
- 생성: 2026-10-26 22:49
- 병합: 2026-10-27 09:13
- 라벨: `feat` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/138

> ## 📌 관련 이슈
> - close #29 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새 기능**
>   - 댓글 작성자가 댓글을 수정할 수 있습니다. 수정된 내용과 좋아요 상태가 응답에 반영됩니다.
>   - 수정된 댓글 내용은 1~500자여야 합니다.
> - **버그 수정**
>   - 존재하지 않는 댓글 수정 요청에는 404, 작성자가 아닌 사용자의 수정 요청에는 403 오류를 반환합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-139"></a>

## #139 feat: user soft delete #15

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#15-user-soft-delete` → `dev`
- 생성: 2026-10-27 10:49
- 병합: 2026-10-27 11:41
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/139

> ## 📌 관련 이슈
> - close #15 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 사용자 논리 삭제 API를 구현했습니다.
> 탈퇴 시 관련 정보를 유지하기 위해 행은 남기고 삭제 시간만 기록합니다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 본인 계정을 삭제할 수 있는 기능이 추가되었습니다. 성공 시 본문 없이 204 응답을 반환합니다.
>   * 다른 사용자의 계정 삭제 요청은 403 오류로 거부됩니다.
>   * 존재하지 않거나 이미 삭제된 계정은 찾을 수 없음 오류를 반환합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-140"></a>

## #140 feat: 기사의 댓글 카운트 감소 api 계약 및 구현 #30

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#30-article-decrease-comment-count` → `dev`
- 생성: 2026-10-27 11:34
- 병합: 2026-10-27 13:21
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/140

> ## 📌 관련 이슈
> - #30
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> 
> ## 📝 작업 내용
> 기사의 댓글수 필드 감소 계약 및 구현
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [x] 로컬 전체 테스트 통과
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 댓글 삭제시 기사의 댓글 카운트를 감소시키는 로직을 구현했습니다.
> - 삭제전, 기사의 댓글 카운트를 조회하고 0미만일시 삭제를 진행하지 않고 예외를 반환하도록 했습니다
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **기능 개선**
>   * 기사 댓글 수를 감소시키는 기능이 추가되었습니다. 댓글 수가 0보다 클 때만 감소하며, 이미 0인 경우에는 그대로 유지됩니다.
>   * 댓글 수 감소는 삭제되지 않은 기사에만 적용됩니다. 해당 기사를 찾을 수 없거나 이미 삭제된 경우에는 감소가 처리되지 않습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-141"></a>

## #141 Feature/#30 comment delete

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#30-comment-delete` → `dev`
- 생성: 2026-10-27 14:38
- 닫힘: 2026-10-28 19:00
- 라벨: `feat` `domain:article` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/141

> ## 📌 관련 이슈
> - close #
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 댓글 작성자는 댓글을 논리 삭제하거나 완전히 삭제할 수 있습니다.
>   * 작성자가 아닌 사용자의 댓글 삭제 요청은 거부됩니다.
>   * 게시물 정리 시 해당 게시물의 댓글과 댓글 좋아요가 함께 삭제됩니다.
> * **버그 수정**
>   * 댓글이 실제로 삭제된 경우에만 댓글 수가 감소하고 삭제 알림이 발행됩니다.
>   * 댓글을 완전히 삭제하면 연결된 좋아요도 함께 제거됩니다.
>   * 이미 삭제된 댓글을 논리 삭제하거나 삭제할 댓글이 없는 경우, 댓글 수 변경이나 알림 발행이 발생하지 않습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-27 16:14

  > 댓글 삭제를 진행할때 댓글 좋아요 까지 벌크 삭제를 하는데 왜 도메인은 Cascade =all 옵션을 쓰고 있을까요? cascade옵션은 빼도 될거같고, 양방향 관계도 간단하게 관리하기 위해 api명세에서 굳이 필요하지 않을거 같다면 지워도 될거같습니다

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 18:44

  > @coderabbitai resume

_봇 자동 댓글 4건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-142"></a>

## #142 feat: user hard delete #16

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#16-user-hard-delete` → `dev`
- 생성: 2026-10-27 17:03
- 병합: 2026-10-28 11:01
- 라벨: `feat` `domain:user` `domain:interest` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/142

> ## 📌 관련 이슈
> - close #16 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 사용자 물리 삭제 API를 구현했습니다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> UserDeletedEvent 리스너가 필요하신 분들은 사용하시면 될 거 같습니다.
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 사용자는 본인 계정을 영구 삭제할 수 있으며, 이미 논리 삭제된 계정도 삭제할 수 있습니다.
>   * 삭제가 완료되면 본문이 없는 `204 No Content` 응답을 받습니다. 다른 사용자의 계정 삭제 요청은 `403 Forbidden`으로 거부되며, 존재하지 않는 계정은 삭제할 수 없습니다.
>   * 계정이 삭제되면 해당 사용자의 구독과 알림도 함께 삭제됩니다. 구독이 삭제된 관심사의 구독자 수도 함께 갱신됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-27 17:44

  > @coderabbitai full review

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-27 17:47

  > 요구사항에는
  > "유저 삭제시 구독, 댓글, 좋아요, 조회 기록, 알림, 활동 내역(Mongo)까지 함께 삭제" 가 명시되어 있습니다.
  > 요구 사항 충족을 부탁드립니다. 그리고 삭제전파를 할대 절대 Cascade.Remove 옵션을 사용하지 말아주세요.
  > Cascade.remove옵션을 사용시 유저 엔티티는 다른 엔티티들과 양방향 관계로 매핑이 되는데 많은 도메인들을 양방향으로 매핑시 관리가 힘들어 집니다.

- [wongibae](https://github.com/wongibae) · 2026-10-28 09:37

  > 리뷰는 최대한 반영했습니다. 못한 부분은 요구사항에 있는 "유저 삭제시 구독, 댓글, 좋아요, 조회 기록, 알림, 활동 내역(Mongo)까지 함께 삭제"에서 이것들은 다른 사람의 코드에 추가를 해야 되다 보니 상엽님과 얘기를 통해 구독과 알림은 추가를 하였지만, 나머지는 각자 추가하시는 거 같아서 우선 놔뒀습니다. 나머지는 다 리뷰 반영했습니다.

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-143"></a>

## #143 infra: AWS RDS 및 MongoDB Atlas 연동 환경 설정 반영 #48

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#45-db-connection` → `dev`
- 생성: 2026-10-27 22:40
- 닫힘: 2026-10-28 00:38
- 라벨: `feat` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/143

> ## 📌 관련 이슈
> - close #45
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [x] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - `application.yml`: AWS DB 환경 변수 세팅 및 로컬 Docker Compose 자동 연결 비활성화
> - `application-local.yml`: Docker 강제 실행 설정(start-only) 및 중복 DB 주소 제거
> - `application-prod.yml`: MongoDB 설정 계층 수정 (data.mongodb)
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **설정 변경**
>   * 기본 실행 설정에 PostgreSQL 연결 정보와 MongoDB 기본 연결 주소가 추가되었으며, MongoDB UUID 형식 및 JPA 스키마·SQL 출력 설정이 변경되었습니다.
>   * 로컬 설정에서 PostgreSQL 및 MongoDB 연결 정보가 제거되었습니다. Docker Compose 컨테이너는 앱 종료 후에도 유지되는 동작으로 설정되어 있습니다.
>   * 운영 환경의 MongoDB 연결 주소는 기존 환경 변수 값을 사용하도록 설정 계층이 정리되었습니다.
>   * 테스트 설정에서 Docker Compose 비활성화 설정이 제거되고 MongoDB UUID 형식이 지정되었습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-144"></a>

## #144 infra: AWS RDS 및 MongoDB Atlas 연동 환경 설정 반영 #48

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#48-db-connection` → `dev`
- 생성: 2026-10-28 00:42
- 닫힘: 2026-10-28 10:09
- 라벨: `feat` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/144

> ## 📌 관련 이슈
> - ref #48
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [x] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - `application.yml`: AWS DB 환경 변수 세팅 및 로컬 Docker Compose 자동 연결 비활성화
> - `application-local.yml`: Docker 강제 실행 설정(start-only) 및 중복 DB 주소 제거
> - `application-prod.yml`: MongoDB 설정 계층 수정 (data.mongodb)
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> ## 설정 변경
> 
> * 기본 환경에서 MongoDB 및 PostgreSQL 연결 정보를 지정하도록 변경했습니다.
> * 운영 환경은 PostgreSQL 연결에 `RDS_ENDPOINT`, `RDS_USERNAME`, `RDS_PASSWORD`를 사용하며, MongoDB 연결 변수는 `MONGO_URI`로 변경했습니다.
> * 로컬 환경 파일에서는 데이터베이스 연결 정보를 더 이상 지정하지 않습니다.
> * 테스트 환경에 MongoDB UUID 표현 설정을 추가했습니다.
> * 환경 변수 예시도 운영 환경의 새 변수명과 기본값을 반영했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-28 09:12

  > 🔴 꼭 고칠 것
  > 
  > 1. 운영 DB 변수 이름이 두 벌입니다. -> 코드래빗 코멘트와 동일한 내용입니다
  >    - 기본 application.yml은 RDS_ENDPOINT, RDS_USERNAME, RDS_PASSWORD, MONGO_URI를 씁니다.
  >    - application-prod.yml은 여전히 DB_URL, DB_USERNAME, DB_PASSWORD, MONGODB_URI로 덮어씁니다.
  >    - prod 프로필로 띄우면 RDS_* 값은 무시됩니다. Parameter Store에 RDS_* 이름으로만 넣었다면 기동이 실패합니다.
  >    - 레포에 Dockerfile이나 ECS 태스크 정의가 없어서 운영에서 어느 프로필로 뜨는지도 정해지지 않았습니다. 프로필을 안 정하면 기본값 local로 뜹니다.
  >    - 고칠 방향: 이름을 한 벌로 통일하고, 실제 접속 값은 application-prod.yml에만 둡니다. 기본 yml에는 운영 접속 정보를 넣지 않습니다. .env.example(DB_URL, MONGODB_URI)도 같은 이름으로 맞춥니다.
  > 2. 기본 yml에 개발용 설정이 들어가 운영에도 적용됩니다.
  >    - 기본 yml에 logging.level.org.hibernate.SQL: debug, format_sql: true, ddl-auto: update가 들어갔습니다.
  >    - 운영 yml의 root: info는 이 로거를 덮지 못하므로 운영에서 모든 SQL이 debug로 찍힙니다.
  >    - local yml에는 원래 show-sql, format_sql이 있으니 기본 yml에서 이 세 줄은 빼야 합니다.
  > 3. 머지되면 close #48로 #48이 닫힙니다.
  >    - 이 PR은 DB 연결 설정뿐입니다. 전에 짚은 S3, ECR, ECS, IAM, ssm:GetParameters 권한은 아직 없습니다.
  >    - close #48을 ref #48로 바꾸는 게 좋습니다.
  >    
  >  
  > 추가로 커밋 뒤에 이슈 번호가 다르게 올라왔는데 이거는 다음번에 할 때 한 번 더 확인하고 올려주세요

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-145"></a>

## #145 Feature/#12 user events

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#12-user-events` → `dev`
- 생성: 2026-10-28 11:48
- 병합: 2026-10-29 10:16
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/145

> ## 📌 관련 이슈
> - #12 
> 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 활동 내역이 사용자 정보와 맞게 유지되도록, 회원가입과 닉네임 수정 시 이벤트를 발행합니다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 사용자 모듈이 발행할 이벤트 3종이 이 pr로 모두 발행됩니다.
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **개선 사항**
>   - 회원 가입 및 닉네임 변경 시 관련 변경 정보가 시스템에 전달됩니다.
>   - 이메일 중복으로 가입이 실패하거나 다른 사용자의 닉네임 변경을 시도한 경우에는 변경 정보가 전달되지 않습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-146"></a>

## #146 Feature/#36 naver news client

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#36-naver-news-client` → `dev`
- 생성: 2026-10-28 12:00
- 병합: 2026-10-28 16:14
- 라벨: `feat` `domain:common` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/146

> ## 📌 관련 이슈
> - close #36
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] test: 테스트 추가·수정
> - [x] chore: 빌드·설정
> 
> ## 📝 작업 내용
> 관심사 키워드로 네이버 API HUB의 뉴스 검색 API를 호출하고, 검색 결과를 공통 기사 모델인 `RawArticle`로 변환하는 클라이언트를 구현했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - 뉴스 수집 인터페이스 `NewsSourceClient`와 공통 기사 모델 `RawArticle` 정의
> - `NaverNewsClient`에서 키워드별 검색 후 기사 목록을 하나의 리스트로 반환
> - 네이버 응답을 담는 `NaverNewsResponse`, `NaverNewsItem` DTO 추가
> - 기사 제목·요약의 `<b>` 태그 제거 및 HTML 엔티티 변환
> - 발행일 문자열을 `Instant`로 변환
> - 응답 본문 또는 `items`가 없으면 `InvalidNaverNewsResponseException` 발생
> - API 인증 정보를 환경변수로 주입
> - 로컬 `.env` 자동 로딩 및 테스트 프로파일의 가짜 인증값 설정
> - 현재 요청당 조회 개수는 확인용으로 `display=2` 설정
> 
> ## ✔️ 테스트
> - [x] 클라이언트 테스트 18개 작성·실행
> - [x] 모듈 구조 검사 10개 통과
> - [x] 로컬 전체 빌드 통과 (`./gradlew build`)
> - [ ] Red → Green → Refactor 커밋 분리 여부 확인
> - 프론트엔드 확인: 해당 없음 — 외부 뉴스 수집 클라이언트 구현
> 
> 검증 항목:
> - 검색 파라미터·인증 헤더 전송 및 특수문자 인코딩
> - 기사 변환·발행일 변환·HTML 정리
> - 여러 키워드의 검색 결과 누적
> - 빈 키워드·검색 결과 0건 처리
> - 응답 본문·기사 목록 누락 시 커스텀 예외 발생
> - HTTP 401·429·500 및 잘못된 JSON·날짜 오류 전달
> - 로컬 Postman 시뮬레이션과 실제 HTTP 통신
> 
> 자동 테스트는 가짜 인증값과 로컬 서버를 사용합니다. Postman으로 실제 네이버 API 응답 형식도 확인했습니다.
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x} 코드·커밋 컨벤션 준수
> - [x] 기존 공통 예외 처리 구조 사용
> - [ x API 키·비밀번호 등 민감 정보 미포함 최종 확인
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 네이버 응답에서 `RawArticle`로 변환하는 필드 매핑이 적절한지
> - 검색 결과 0건과 비정상 응답의 처리 구분이 적절한지
> - 실제 수집에 사용할 조회 개수와 추가 예외 처리 범위
> 
> ## 📸 스크린샷 / 로그
> - 로컬 `./gradlew build` 통과
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새 기능**
>   - 네이버 뉴스에서 키워드별 최신 기사 최대 100건을 가져옵니다. 기사 제목과 요약의 HTML 서식을 정리하고 발행일을 변환해 제공합니다.
>   - 네이버 뉴스 API 인증 정보를 환경 변수로 설정할 수 있습니다.
> - **버그 수정**
>   - 응답에 기사 목록이 없거나 유효하지 않은 경우 오류를 명확히 처리합니다.
>   - 댓글 수 감소 시 음수가 되지 않도록 하고, 기사 삭제 시 관련 조회 기록과 관심 매핑이 함께 제거되는지 확인했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 14:26 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:52` (답글)

  > 어떻게 할지 추천좀 해주세요 토끼님

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 14:34 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:79` (답글)

  > 전 naver news api를 믿습니다 개별 필드에 null이 안올거같아요

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 14:34 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:87` (답글)

  > 토끼님 힌트를 주세요 무슨소리인지 이해를 못했습니다

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 14:36 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:52` (답글)

  > 해당 방법보다 더 간단한 방법은 없을까요?

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 14:38 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:87` (답글)

  > 선생님 궁금한게 지금 link는 RawArticle에 있는게 아니라 NaverNewItem에 있는 필드인데요?

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 14:44 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:87` (답글)

  > 아 이것도 오리지널 link가 비어있을수 있을까요? 네이버는 오리지널 링크 기사가 지워지더라도 네이버 뉴스링크는 발급받나요?

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 14:47 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:52` (답글)

  > 뭐가 더 좋은방법일까요?

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-28 15:28 · `src/main/java/com/sprint/monew/article/infra/source/NaverNewsClient.java:21` (답글)

  > 무슨소리인가요

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-28 15:42 · `src/main/java/com/sprint/monew/article/application/port/NewsSourceClient.java:8`

  > getSource() 오타 있어요

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-28 15:47 · `src/main/resources/application.yml:37`

  > `application.yml`의 네이버 키 설정에 기본값이 없어서, 키가 없는 팀원은 dev를 받아 `bootRun`하면 앱이 시작되지 않습니다. 뉴스 수집을 직접 돌려 보지 않는 사람도 앱은 띄울 수 있어야 해서, 기존 DB 설정처럼 **local은 기본값 허용, prod는 필수**로 나누면 좋을 것 같아요.
  > 
  > **1. `application.yml`**: 추가한 `news` 블록 삭제
  > ```diff
  > -news:
  > -  naver:
  > -    client-id: ${NAVER_CLIENT_ID}
  > -    client-secret: ${NAVER_CLIENT_SECRET}
  > ```
  > 
  > **2. `application-local.yml`**: 빈 기본값으로 추가 (키가 없어도 앱은 뜨고, 수집할 때만 401)
  > ```yaml
  > news:
  >   naver:
  >     client-id: ${NAVER_CLIENT_ID:}
  >     client-secret: ${NAVER_CLIENT_SECRET:}
  > ```
  > 
  > **3. `application-prod.yml`**: 기본값 없이 추가 (키가 빠지면 시작할 때 바로 실패해서 설정 누락을 알 수 있음)
  > ```yaml
  > news:
  >   naver:
  >     client-id: ${NAVER_CLIENT_ID}
  >     client-secret: ${NAVER_CLIENT_SECRET}
  > ```

_봇 코드 리뷰 코멘트 12건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-147"></a>

## #147 infra: aws 인프라 구성 #48

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#48-aws-setup` → `dev`
- 생성: 2026-10-28 16:15
- 병합: 2026-10-29 10:14
- 라벨: `infra` `domain:common` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/147

> ## 📌 관련 이슈
> - close #48
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [x] chore: 빌드·설정
> - [x] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - `application.yml` 공통 설정 정리 및 local, test, prod 프로필 분리
> - prod 프로필 내 RDS 및 MongoDB 접속 정보 환경 변수 주입 설정
> - Spring Boot prod 프로필 구동용 `Dockerfile` 작성
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> <img width="1433" height="537" alt="image" src="https://github.com/user-attachments/assets/711cc247-fcc9-41e1-8e7b-d76e0384aaa6" />
> <img width="1700" height="1361" alt="image" src="https://github.com/user-attachments/assets/640f3491-3f06-45c6-a499-8fa0f989896c" />
> <img width="645" height="212" alt="image" src="https://github.com/user-attachments/assets/f3a4eec8-7b03-4a10-ad1b-1d887f9d706e" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **배포 및 운영**
>   * 애플리케이션을 컨테이너로 실행할 수 있으며, 운영 프로필로 시작합니다.
>   * 운영 환경에서는 Parameter Store에 등록한 RDS 및 MongoDB 접속 정보를 사용합니다. 접속 정보에 사용하는 환경 변수명이 변경됐습니다.
>   * MongoDB 접속 URI 예시에 `monew` 데이터베이스 경로가 포함됩니다.
> * **개발 환경**
>   * 로컬에서는 Docker Compose가 데이터베이스 접속 정보를 제공하므로 별도 접속 환경 변수 설정이 필요하지 않습니다.
>   * 테스트 환경에서 MongoDB UUID 표현 형식을 지정했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-28 16:29

  > 브랜치명을 수정해서 PR을 다시 올렸습니다
  > 
  > 이전에 받은 코드리뷰
  > ```
  > 🔴 꼭 고칠 것
  > 
  > 운영 DB 변수 이름이 두 벌입니다. -> 코드래빗 코멘트와 동일한 내용입니다
  > 기본 application.yml은 RDS_ENDPOINT, RDS_USERNAME, RDS_PASSWORD, MONGO_URI를 씁니다.
  > application-prod.yml은 여전히 DB_URL, DB_USERNAME, DB_PASSWORD, MONGODB_URI로 덮어씁니다.
  > prod 프로필로 띄우면 RDS_* 값은 무시됩니다. Parameter Store에 RDS_* 이름으로만 넣었다면 기동이 실패합니다.
  > 레포에 Dockerfile이나 ECS 태스크 정의가 없어서 운영에서 어느 프로필로 뜨는지도 정해지지 않았습니다. 프로필을 안 정하면 기본값 local로 뜹니다.
  > 고칠 방향: 이름을 한 벌로 통일하고, 실제 접속 값은 application-prod.yml에만 둡니다. 기본 yml에는 운영 접속 정보를 넣지 않습니다. .env.example(DB_URL, MONGODB_URI)도 같은 이름으로 맞춥니다.
  > 기본 yml에 개발용 설정이 들어가 운영에도 적용됩니다.
  > 기본 yml에 logging.level.org.hibernate.SQL: debug, format_sql: true, ddl-auto: update가 들어갔습니다.
  > 운영 yml의 root: info는 이 로거를 덮지 못하므로 운영에서 모든 SQL이 debug로 찍힙니다.
  > local yml에는 원래 show-sql, format_sql이 있으니 기본 yml에서 이 세 줄은 빼야 합니다.
  > 머지되면 close #48로 #48이 닫힙니다.
  > 이 PR은 DB 연결 설정뿐입니다. 전에 짚은 S3, ECR, ECS, IAM, ssm:GetParameters 권한은 아직 없습니다.
  > close #48을 ref #48로 바꾸는 게 좋습니다.
  > 추가로 커밋 뒤에 이슈 번호가 다르게 올라왔는데 이거는 다음번에 할 때 한 번 더 확인하고 올려주세요
  > ```
  > 
  > AWS 콘솔에서 수동으로 ECR, ECS, IAM, SSM(파라미터 스토어) 인프라 구축을 완료했으며, RDS 테이블 자동 생성 및 DB 연결까지 완벽하게 동작하는 것을 확인했습니다. (첨부된 ECS 실행 완료 캡처 및 Swagger/Actuator 정상 접속 캡처 참고)

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-28 17:05

  > **1. local 설정과 `.env.example` 정리**
  > - 기본 `application.yml`에 `localhost` 접속 정보(`monew/monew`, `driver-class-name`)가 들어갔는데, 모든 프로필에 적용되는 위치라 local 전용 값은 `application-local.yml`에 두는 게 맞을 것 같아요. local은 Docker Compose가 접속 정보를 주입해서 값이 없어도 동작합니다.
  > - `.env.example`이 `RDS_*`/`MONGO_URI`로 바뀌었는데 local yml에서는 이 값을 읽지 않아서 로컬에서는 효과가 없습니다. 주석으로 "local은 비워도 됨 / prod 필수"를 구분해 주시면 헷갈리지 않을 것 같아요.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-148"></a>

## #148 fix: 논리 삭제된 기사의 댓글 수도 감소하도록 수정

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `fix/article-comment-count-decrease` → `dev`
- 생성: 2026-10-28 16:44
- 병합: 2026-10-28 16:55
- 라벨: `domain:article` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/148

> ## 📌 관련 이슈
> - #30
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] fix: 버그 수정
> 
> ## 📝 작업 내용
> 기사가 논리삭제된 기사들도 댓글수를 감소시킬 수 있습니다
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 로컬 전체 테스트 통과
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **버그 수정**
>   * 삭제된 기사에서도 댓글 수가 정상적으로 감소하도록 변경했습니다. 단, 댓글 수가 0인 경우에는 더 이상 감소하지 않습니다.
>   * 존재하지 않는 기사에 댓글 수 감소를 요청하면 기사 없음 오류가 발생하도록 처리했습니다. 댓글 수 감소 결과가 없어도 기사가 존재하면 정상적으로 처리됩니다.
>   * 삭제된 기사와 활성 기사 모두에서 댓글 수와 기사 존재 여부가 일관되게 확인됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-149"></a>

## #149 Feature/#30 comment delete

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `feature/#30-comment-delete` → `dev`
- 생성: 2026-10-28 19:06
- 닫힘: 2026-10-29 11:10
- 라벨: `feat` `domain:article` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/149

> ## 📌 관련 이슈
> - close #30 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 댓글을 작성자가 삭제할 수 있으며, 삭제된 댓글을 영구 삭제할 수 있습니다.
>   * 댓글 삭제 시 댓글 수와 관련 좋아요가 정리되고, 활성 댓글 삭제 내역이 전달됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-150"></a>

## #150 Feature/#30 comment delete

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ✅ 병합
- 브랜치: `feature/#30-comment-delete` → `dev`
- 생성: 2026-10-29 11:14
- 병합: 2026-10-29 13:55
- 라벨: `feat` `domain:article` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/150

> ## 📌 관련 이슈
> - close #30 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 댓글 작성자는 댓글을 일반 삭제하거나 영구 삭제할 수 있습니다. 일반 삭제한 댓글도 영구 삭제할 수 있습니다.
>   * 기사 삭제 시 해당 기사에 속한 댓글과 댓글 좋아요가 함께 정리됩니다.
> * **버그 수정**
>   * 댓글 삭제 시 기사 댓글 수가 갱신되고 삭제 이벤트가 처리됩니다.
>   * 이미 삭제된 댓글이나 동시 삭제 상황에서 댓글 수가 중복 감소하지 않도록 처리됩니다.
>   * 댓글 영구 삭제 시 연결된 좋아요도 함께 삭제됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-29 13:21

  > 1. Controller의 응답을 ResponseEntity로 맞춰주세요. 
  > 현재 코드는 상태 지정이 없어 void를 반환하기 때문에 명세와 다른 기본200을 반환합니다.
  > 
  > 2. 현재 물리삭제를 진행하면 활동내역에서도 댓글 작성 내역이 삭제가 되나요?
  > 확인해보고 말씀해주세요

- [joyejun](https://github.com/joyejun) · 2026-10-29 13:43

  > 2.번 문제는 물리삭제를 하게 되면 CommentDeletedEvent이벤트가 발행되고 userActivityProjector로 넘어가 활동내역에서도 댓글 작성 내역이 삭제가 됩니다.

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-151"></a>

## #151 infra: GitHub Actions 기반 AWS ECS 자동 배포(CD) 워크플로우 구현 #49

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#49-cd-ecs` → `dev`
- 생성: 2026-10-29 11:25
- 병합: 2026-10-29 14:06
- 라벨: `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/151

> ## 📌 관련 이슈
> - close #49 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [x] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> - GitHub Actions를 이용한 AWS ECS 자동 배포(CD) 워크플로우(`cd.yml`) 구축을 완료했습니다.
> - `main` 브랜치에 코드가 병합(Merge)되면 자동으로 `도커 빌드 -> ECR 푸시 -> ECS 롤링 업데이트`가 진행됩니다.
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 트러블 슈팅
> - AWS ECS 배포 테스트 중 `NAVER_CLIENT_ID` 환경 변수 누락으로 서버가 뻗어 롤백되는 이슈가 있었습니다.
> - 로컬 설정과 동일하게 `${NAVER_CLIENT_ID:}` 형태로 기본값(Fallback) 처리를 추가하여 운영 서버에서도 정상적으로 부팅되도록 해결했습니다. 테스트 완료 후 `${NAVER_CLIENT_ID}`로 다시 변경
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> <img width="1412" height="670" alt="image" src="https://github.com/user-attachments/assets/e00ed323-576f-4cdb-b8d7-dbd3e45fd219" />
> -  infra/#49-cd-ecs브랜치에서 임시로 해본 테스트 결과
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> ## 요약
> 
> * **새 기능**
>   * `main` 브랜치에 변경 사항을 푸시하면 애플리케이션이 자동으로 빌드되고 AWS ECS에 배포됩니다.
>   * 빌드된 컨테이너 이미지는 커밋 버전과 최신 버전으로 게시되며, ECS 서비스에 새 버전이 적용됩니다.
>   * 배포 후 서비스가 안정화될 때까지 상태를 확인합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-29 13:37 · `.github/workflows/cd.yml:6` (답글)

  > `infra/#49-cd-ecs`설정은 테스트를 위한 것이여서 테스트 후 원래대로 main으로 변경함.

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-29 13:56 · `.github/workflows/cd.yml:7` (답글)

  > 수동 배포 코드 제거 완료.

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-152"></a>

## #152 feat: 기사 S3 백업 배치 구현 #40

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#40-article-backup-batch` → `dev`
- 생성: 2026-10-29 14:17
- 병합: 2026-10-29 14:42
- 라벨: `feat` `domain:common` `domain:article` `domain:backup`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/152

> ## 📌 관련 이슈
> - close #40 
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [x] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 매일 새벽 3시(KST)에 전날 수집된 기사를 S3에 JSON 파일로 백업하는 Spring Batch Job을 추가했습니다. 백업 파일은 #41(복구)에서 사용합니다.
> 
> - **스케줄러** `ArticleBackupScheduler`: `@Scheduled(cron = "${monew.backup.cron:0 0 3 * * *}", zone = "Asia/Seoul")`, 어제 날짜를 `targetDate` 파라미터로 Job 실행
> - **Job** `articleBackupJob` → Step `articleBackupStep` (Tasklet)
> - **서비스** `ArticleBackupService`: 그날 기사 조회 → JSON 직렬화 → `articles/yyyy-MM-dd.json`으로 저장, 건수 반환
> - **조회 기간**: `createdAt` 기준 KST 하루, 반열린 구간 `[자정, 다음날 자정)`. 소프트 삭제된 기사는 제외
> 
> ## ⚒️ 주요 변경 사항
> - S3 설정 `monew.storage.s3` → `S3Properties(region, backupBucket, logBucket)`
>   - local: `${AWS_REGION:ap-northeast-2}`, `${AWS_S3_BACKUP_BUCKET:}`, `${AWS_S3_LOG_BUCKET:}`
>   - prod: 기본값 없음 (누락 시 기동 실패)
>   - test: 고정 값
> - 자격 증명은 `DefaultCredentialsProvider` 사용 (설정 파일에 키 없음). local은 `AWS_PROFILE`, 운영은 ECS 태스크 역할
> - `SchedulingConfig`(`@EnableScheduling`, `Clock` 빈) 추가
> - `.env.example`에 `AWS_S3_BACKUP_BUCKET`, `AWS_S3_LOG_BUCKET` 추가
> - IntelliJ 실행 설정 `MonewApplication (local)`에 `.env` 연결 (SDK가 `AWS_PROFILE`을 OS 환경 변수로 읽어야 해서)
> - 같은 날짜로 성공한 Job은 다시 실행되지 않음 (Spring Batch JobInstance). ECS 태스크가 여러 개여도 중복 백업 없음
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
>   - `BackupKeyTest`: 키 형식, KST 자정 경계
>   - `ArticleBackupServiceTest`: 날짜 키로 JSON 저장·건수 반환, 기사 없을 때 `[]` 저장, 저장소 예외 전파
> - [x] 로컬 전체 테스트 통과
> - [x] 실제 S3 연동 확인: 로컬에서 `monew-team01-article-backup-bucket`에 `articles/2026-10-28.json` 업로드 확인
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치 (API 없음)
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 같은 날짜 재백업이 막히는 동작 (수동 재실행이 필요하면 별도 처리 필요)
> - **@Smil-limS 운영 반영 필요**
>   - Parameter Store / 태스크 정의 환경 변수: `AWS_REGION`, `AWS_S3_BACKUP_BUCKET=monew-team01-article-backup-bucket`, `AWS_S3_LOG_BUCKET`
>   - ECS 태스크 역할 권한: 백업 버킷에 `s3:PutObject`, `s3:GetObject`, `s3:ListBucket`
> 
> ## 📸 스크린샷 / 로그
> <img width="1433" height="775" alt="스크린샷 2026-10-29 오후 1 46 34" src="https://github.com/user-attachments/assets/c452e349-5989-4aad-8008-a16721d58af0" />
> 
> <img width="451" height="223" alt="스크린샷 2026-10-29 오후 1 46 51" src="https://github.com/user-attachments/assets/cde58b95-9a07-4809-be51-0cda41dbef1b" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 기사를 날짜별 JSON 파일로 자동 백업합니다. 매일 한국 시간 오전 3시에 전날 생성된 기사를 백업합니다.
>   * AWS S3를 백업 저장소로 사용하며, 백업·로그 버킷을 별도로 설정할 수 있습니다.
>   * 백업 대상 날짜의 기사와 저장 결과를 확인할 수 있는 기능을 추가했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-29 14:28 · `src/main/java/com/sprint/monew/article/application/ArticleBackupApiService.java:24` (답글)

  > 키워드 하나당 기사 100개가 리미트인데도 메모리가 부족한지 점검해주세요

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-10-29 14:29 · `src/main/java/com/sprint/monew/backup/application/ArticleBackupScheduler.java:31` (답글)

  > 알림이나 재시도 하는거는 나중에 이슈를 추가하던지 해서 고도화해야 할거 같습니다

_봇 코드 리뷰 코멘트 4건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-153"></a>

## #153 feat/#31 comment like 댓글 좋아요 생성, 좋아요 취소 작성

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ✅ 병합
- 브랜치: `feature/#31-commentLike-new` → `dev`
- 생성: 2026-10-29 14:33
- 병합: 2026-10-30 09:29
- 라벨: `feat` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/153

> ## 📌 관련 이슈
> - close #31 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 댓글에 좋아요를 등록하고 취소할 수 있습니다.
>   * 이미 좋아요를 누른 댓글에 다시 요청하면 중복으로 처리되며, 좋아요가 없는 댓글을 취소하면 찾을 수 없음으로 안내합니다.
>   * 사용자 삭제 시 해당 사용자의 댓글과 좋아요가 정리되고, 관련 좋아요 수가 반영됩니다.
> 
> * **테스트**
>   * 동시 요청 및 사용자 삭제 상황에서도 좋아요와 댓글 수가 올바르게 유지되는지 검증했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 5건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-156"></a>

## #156 feat: 사용자 삭제 시 기사 조회 기록 삭제 리스너 #154

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#154-article-view-user-deleted` → `dev`
- 생성: 2026-10-29 17:31
- 병합: 2026-10-29 18:25
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/156

> ## 📌 관련 이슈
> - close #154
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> article 모듈에 리스너를 추가해, 사용자가 삭제되면 그 사용자의 조회 기록을 지웁니다.
> 
> ## ⚒️ 주요 변경 사항
> - `ArticleViewUserDeletedHandler` 추가
>   - `@EventListener @Transactional`로 `UserDeletedEvent`를 받아 조회 기록을 삭제합니다.
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치 (API 변경 없음)
> - [ ] 공통 응답·예외·커서 페이지네이션 사용 (해당 없음)
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **버그 수정**
>   * 사용자 계정이 삭제되면 해당 계정의 기사 조회 기록도 함께 삭제됩니다.
>   * 삭제 대상이 아닌 사용자의 조회 기록은 유지됩니다. 이를 통해 계정 삭제 후에도 다른 사용자의 조회 내역에는 영향이 없습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-157"></a>

## #157 fix: 댓글 목록 조회 시 커스텀 쿼리대신 파생쿼리 호출되는 문제 수정 #155

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ✅ 병합
- 브랜치: `feature/#155-comment-search-exception` → `dev`
- 생성: 2026-10-30 11:22
- 병합: 2026-10-30 13:16
- 라벨: `feat` `domain:comment`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/157

> ## 📌 관련 이슈
> - close #155 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 폴더 패키지 구조가 맞지 않아 커스텀 쿼리를 commentRepository가 찾지 못한 문제 수정. 
> 가상 기사를 만들어서 로컬환경에서 테스트 해보았습니다. 
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> <img width="1108" height="480" alt="image" src="https://github.com/user-attachments/assets/970b524a-b3d0-44cf-b87d-bcf834f00c7b" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **개선**
>   * 댓글 검색과 전체 댓글 수 조회 처리를 정리했습니다. 댓글 목록 조회 기능은 기존과 동일하게 사용할 수 있습니다.
> * **테스트**
>   * 기사별 댓글 목록 조회와 커서 기반 페이지 이동을 확인하는 검증을 보강했습니다. 응답의 댓글 정보, 전체 개수, 다음 페이지 여부와 삭제된 댓글의 처리도 함께 확인합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-158"></a>

## #158 Feature/#37 news client rss

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#37-news-client-rss` → `dev`
- 생성: 2026-10-30 13:40
- 병합: 2026-10-30 14:20
- 라벨: `feat` `domain:common` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/158

> ## 📌 관련 이슈
> - close #37
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> rss 클라이언트로 3사 뉴스 수집
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 외부 api를 받아오는 과정에서 문제가 생기면 응답 원문을 로깅합니다.
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 한국경제, 조선일보, 연합뉴스의 RSS 피드에서 기사를 수집합니다.
>   * RSS 기사 제목과 설명의 HTML 엔티티를 처리하고, 설명이 없는 기사는 빈 요약으로 제공합니다.
> * **버그 수정**
>   * Naver 뉴스 응답에서 기사 항목이 누락되거나 비어 있어도 다음 키워드 수집을 이어갑니다.
>   * RSS 응답이 없거나 올바르지 않은 경우 오류로 처리합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-30 13:48 · `src/main/java/com/sprint/monew/article/infra/source/RssNewsClient.java:81` (답글)

  > 제목이 null인 경우는 생각하지 않았습니다 신뢰있는 기관에서의 api 이기 때문에 따로 검증을 하지 않았는데 꼭 해야할까요?

- [rladjwls02](https://github.com/rladjwls02) · 2026-10-30 13:52 · `src/main/java/com/sprint/monew/article/infra/source/RssNewsClient.java:81` (답글)

  > 제목이 없는 기사는 비정상 응답인데 이걸 왜 빈값으로 클라이언트한테 반환을 하나요 바로 예외 로깅해야죠

_봇 코드 리뷰 코멘트 3건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-159"></a>

## #159 infra: CD - Fargate에서 EC2(Docker Compose)로 배포 아키텍처 전환 #49

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ⛔ 닫힘(미병합)
- 브랜치: `infra/#49-cd-ecs-v2` → `dev`
- 생성: 2026-10-30 17:19
- 닫힘: 2026-10-31 20:12
- 라벨: `infra`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/159

> ## 📌 관련 이슈
> - close #49 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [x] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - 기존 ECS 서비스 자동 업데이트 계획을 폐기하고, EC2 내부에 Docker Compose를 구성하는 방식으로 인프라 전환
> - GitHub Actions 스크립트(cd.yml)를 [이미지 빌드 → ECR 푸시 → EC2 SSH 접속 → docker compose pull & up] 흐름으로 재작성
> - 램 1GB 환경의 OOM(메모리 부족) 에러 방지를 위해 JVM 힙 사이즈(-Xmx512m) 제한 및 한국 시간대(KST) 적용
> - 운영 DB, S3, 외부 API(Naver) Secret 변수들을 EC2 내부 .env 파일에 안전하게 동적 주입하도록 보안 강화
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **운영 개선**
>   * 애플리케이션 배포 환경이 변경되었습니다.
>   * 커밋별 이미지를 사용해 애플리케이션을 배포합니다.
>   * 배포 시 컨테이너가 정상적으로 시작되는지 확인하고, 시작 완료까지 최대 120초간 대기합니다.
>   * 컨테이너는 중지되지 않는 한 자동으로 다시 시작되며, 상태 확인을 통해 실행 상태를 점검합니다.
>   * 배포 후 사용하지 않는 Docker 이미지를 정리합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:52 · `.github/workflows/cd.yml:59` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:52 · `.github/workflows/cd.yml:72` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:52 · `.github/workflows/cd.yml:102` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:52 · `.github/workflows/cd.yml:91` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:53 · `.github/workflows/cd.yml:94` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:53 · `.github/workflows/cd.yml:109` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:53 · `.github/workflows/cd.yml:109` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 18:53 · `.github/workflows/cd.yml:95` (답글)

  > 반영완료

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 22:49 · `.github/workflows/cd.yml:103` (답글)

  > EC2와 RDS가 동일한 Private VPC 네트워크 내부에 위치하여 통신하므로, 현재의 sslmode=require 구성을 유지함

_봇 코드 리뷰 코멘트 15건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [Smil-limS](https://github.com/Smil-limS) · 2026-10-30 23:35

  > @coderabbitai review

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-160"></a>

## #160 infra: CD 배포 시작 유형을 ECS EC2(t3.micro)로 전환 #49

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#49-cd-ecs-v3` → `dev`
- 생성: 2026-10-31 20:51
- 병합: 2026-11-02 09:10
- 라벨: `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/160

> ## 📌 관련 이슈
> - close #49 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [x] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> ECS_SERVICE, ECS_TASK_DEFINITION 수정
> GitHub Actions가 소스 코드를 읽을 수만 있도록 권한 설정
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> <img width="1714" height="1327" alt="image" src="https://github.com/user-attachments/assets/64be7b60-3b0b-4bb7-853a-55d63ccc77bd" />
> <img width="1706" height="1144" alt="image" src="https://github.com/user-attachments/assets/9914d106-9c1d-4469-aa5c-bb1f817e63af" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> ## 변경 사항
> - 운영 배포 설정에서 ECS 서비스와 태스크 대상이 변경되었습니다.
> - 운영 환경의 PostgreSQL 연결에 드라이버 설정이 추가되었습니다.
> - 배포 워크플로에 저장소 읽기 권한이 추가되었습니다.
> - 앱에서 이용할 수 있는 기능이나 사용 방식에는 직접적인 변화가 없습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-01 14:30

  > 기대가 됩니다 화이팅입니다~

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-01 19:42

  > @coderabbitai review

_봇 자동 댓글 4건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-161"></a>

## #161 feat: 배치 작업 커스텀 메트릭 수집기 및 리스너 구현 #45

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#45-batch-metrics` → `dev`
- 생성: 2026-11-01 20:39
- 병합: 2026-11-03 10:38
- 라벨: `feat` `domain:common` `domain:user` `domain:notification` `domain:backup`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/161

> ## 📌 관련 이슈
> - close #45 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - `BatchMetrics`: 수집 건수, 실패 건수, 소요 시간 커스텀 메트릭(Counter, Timer) 정의
> - `BatchMetricsListener`: Step 및 Job 종료 시 성공/실패/스킵 건수와 소요 시간을 집계하여 등록하는 리스너 구현
> - `BatchMetricsTest`: 가상 데이터를 이용한 메트릭 정상 수집 단위 테스트 작성
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **기능 개선**
>   * 배치 작업의 수집 건수, 실패 건수, 실행 시간을 모니터링 지표로 확인할 수 있습니다.
>   * 작업 종료 시 상태와 실행 시간이 기록되며, 실패한 작업은 실패 건수에 반영됩니다.
>   * 단계 종료 시 쓰기 건수는 수집 건수에, 읽기·처리·쓰기 과정에서 건너뛴 건수의 합은 실패 건수에 반영됩니다.
>   * 0 이하의 건수와 유효하지 않은 실행 시간은 지표에 기록되지 않습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-01 23:31 · `src/main/java/com/sprint/monew/global/metric/BatchMetricsListener.java:16` (답글)

  > 11월 2일 저녁에 작업 예정

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-03 09:48

  > @coderabbitai review

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-03 10:24

  > @coderabbitai full review

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-162"></a>

## #162 feature 기사 수집 #38

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#38-article-save` → `dev`
- 생성: 2026-11-01 20:58
- 병합: 2026-11-02 13:00
- 라벨: `feat` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/162

> ## 📌 관련 이슈
> - #38
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 외부 API 호출 및 DB 저장(기사, 기사 관심사 매핑)
> - 기사 생성후 이벤트 발행
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 로컬 전체 테스트 통과
> - [x] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 프론트엔드에서 작동하는거 확인했습니다
> - mvp가 구현 완료되었습니다 
> 
> ## 📸 스크린샷 / 로그
> <img width="891" height="506" alt="image" src="https://github.com/user-attachments/assets/85d52388-c1df-4b16-867d-cd73a2d41c14" />
> 해당 앤드포인트로 POST 요청을 보내면 확인할 수 있습니다.
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> ## 요약
> 
> - **새로운 기능**
>   - 관심사 키워드와 일치하는 기사를 여러 뉴스 출처에서 수집합니다.
>   - 원본 URL이 중복되는 기사는 제외하고, 기존 기사에는 누락된 관심사 연결을 추가합니다.
>   - 새 기사 수집 건수가 있는 관심사에 수집 알림을 발행합니다.
>   - 로컬 환경에서 기사 수집을 요청할 수 있습니다.
> - **테스트**
>   - 키워드별 검색 결과가 최대 100건으로 제한되고, 키워드마다 한 번씩 요청되는지 확인합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-01 23:38 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:53` (답글)

  > 잠만요 우리 로직을 보면 우리 서비스에 저장된 키워드들을 전체 조회해서 그걸로 naver api 호출합니다. 그래서 애초에 naver에서 받을때 키워드가 달린 기사만 받지않나요?

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-02 09:09 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:84` (답글)

  > 어떻게 할까요 추천좀 해주세요

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-02 09:13 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:84` (답글)

  > 신규기사만 알림보내는게 맞죠

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-02 10:43 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:53` (답글)

  > 네이버 api를 신뢰할게요
  > 이미 제목이랑 요약에 키워드 포함되어있는거만 가져오기 때문에 매핑 그대로 해도 될거같습니다

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-02 10:43 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:84` (답글)

  > 분리완료

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-02 10:44 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:92` (답글)

  > List<InterestKeywordInfo> keywordInfos = interestQueryApi.getAllKeywords();
  > 맨위에 공통으로 뺐습니다

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-02 10:47 · `src/main/java/com/sprint/monew/article/domain/repository/ArticleRepository.java:37` (답글)

  > 논리삭제된 기사 재수집 X

_봇 코드 리뷰 코멘트 10건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-163"></a>

## #163 feat: 사용자 탈퇴 물리 삭제 배치 #42

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `feature/#42-user-purge-batch` → `dev`
- 생성: 2026-11-02 01:21
- 병합: 2026-11-02 09:24
- 라벨: `feat` `domain:user`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/163

> ## 📌 관련 이슈
> - close #42 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 논리 삭제한 지 1일이 지난 사용자를 매일 새벽 4시에 물리 삭제하는 Spring Batch 배치를 추가한다.
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 탈퇴한 지 하루가 지난 계정이 매일 자동으로 영구 삭제됩니다. 탈퇴 후 하루가 지나지 않은 계정과 활성 계정은 자동 삭제 대상에 포함되지 않습니다.
>   * 계정이 삭제되면 관련 삭제 이벤트도 함께 처리됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-164"></a>

## #164 feat 뉴스 기사 복구 API 구현 #41

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `feature/#41-article-restore` → `dev`
- 생성: 2026-11-02 09:07
- 병합: 2026-11-02 11:18
- 라벨: `feat` `domain:interest` `domain:article` `domain:backup`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/164

> ## 📌 관련 이슈
> - close #41
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> S3에 날짜별로 백업된 기사 파일을 읽어서 DB에 없는 기사만 다시 저장하는 복구 API를 구현했습니다.
> 백업 파일에 기사-관심사 매핑이 없으면 복구된 기사가 어떤 관심사에도 연결되지 않기 때문에 백업 파일에 기사별 관심사 id를 함께 저장하도록 설계했습니다.
> 
> - `GET /api/articles/restore?from=2026-10-28T00:00:00&to=2026-10-29T23:59:59`
> - 기간 안의 날짜(KST)마다 `articles/yyyy-MM-dd.json` 백업 파일을 읽음
> - sourceUrl 기준으로 DB에 이미 있는 기사는 빼고 없는 기사만 저장
> - 날짜별 결과(`restoreDate`, `restoredArticleIds`, `restoredArticleCount`) 목록 반환
> 
> ## ⚒️ 주요 변경 사항
> **복구 정책**
> - 소프트 삭제된 기사는 복구하지 않고, 하드 삭제된 기사만 복구
> - 관심사 매핑은 백업 시점 기준으로 복원하고, 그 사이 삭제된 관심사는 제외
> - 기존 백업 파일(관심사 정보 없음)로 복구한 기사는 관심사 매핑 없음
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 날짜 범위를 지정해 기사 백업을 복원할 수 있습니다. 복원 결과에는 처리 날짜, 복원된 기사 수와 기사 목록이 포함됩니다.
>   * 이미 존재하는 기사는 건너뛰고, 백업에 포함된 관심사 연결을 복구합니다.
>   * 복원 기간이 유효하지 않으면 오류를 반환합니다.
>   * 백업에 기사와 연결된 관심사 정보가 포함됩니다.
> * **변경 사항**
>   * 기본 백업 실행 시각이 서울 시간 기준 매일 오전 3시에서 오전 1시로 변경되었습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-02 09:28 · `src/main/java/com/sprint/monew/backup/application/ArticleRestoreService.java:66` (답글)

  > 애초에 말이 안 되는 상황인거 같은데요
  > 백업 파일에 중복 sourceUrl에 있어야 하는 상황인거잖아요
  > 백업은 db에 있는 걸 가지고 백업 파일로 만드는 건데 그럴수가 있나요?

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-165"></a>

## #165 feat/#43 확인한 알림 정리 배치 (7일 경과)

- 작성자: [joyejun](https://github.com/joyejun)
- 상태: ✅ 병합
- 브랜치: `feature/#43-batch-cleanup-read-notifications` → `dev`
- 생성: 2026-11-02 09:17
- 병합: 2026-11-02 14:39
- 라벨: `feat` `domain:notification`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/165

> ## 📌 관련 이슈
> - close #43 
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 알림 정리가 한국 시간 기준 매일 오전 3시에 자동 실행됩니다.
>   * 기준 시각보다 확인 시각이 7일을 초과해 지난 알림이 정리됩니다. 기준 시각에 해당하는 알림과 최근에 확인한 알림, 확인하지 않은 알림은 보존됩니다.
>   * 정리 작업이 완료되면 삭제된 알림 수가 기록됩니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-02 10:11 · `src/main/java/com/sprint/monew/notification/application/NotificationCleanupJobConfig.java:27`

  > 새로 현재 값보다는 cleanupNotifications에서 넘긴 requesetedAt 값으로 변경하는게 좋을거 같아요

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-02 10:12 · `src/main/java/com/sprint/monew/notification/application/NotificationCleanupJobConfig.java:27` (답글)

  > 그리고 추가로 삭제하고 나서 삭제 건수를 Job에 기록하는게 좋을거 같아요 지금 버려지고 있는 상태라서요

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-02 10:17 · `src/main/java/com/sprint/monew/notification/application/NotificationCleanupScheduler.java:32`

  > 이거는 코드래빗 리뷰보다는 로그 찍는게 나을거 같아요 왜냐면 호출하는 쪽이 사용자 코드가 아니라서 던진 예외를 받아서 처리하는곳이 없어요 아래처럼 하는걸로 추천드립니다
  > 
  > ``` java
  > catch (Exception exception) {
  >     log.error("알림 정리 배치 실행 실패: requestedAt={}", now, exception);
  > }
  > ```

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-167"></a>

## #167 fix: 기사 수집 시 로직 수정 #166

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `fix/#166-article-keyword-case` → `dev`
- 생성: 2026-11-02 14:27
- 병합: 2026-11-02 14:37
- 라벨: `domain:article` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/167

> ## 📌 관련 이슈
> - close #166
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 기사 수집 시 관심사 매핑이 없는 기사가 저장되어, 전체 기사 목록과 관심사 선택 목록이 다르게 보이는 문제를 수정했습니다.
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [x] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - 네이버 스포츠 전용 기사의 `originallink` 빈 값 문제(`ARTICLE_SOURCE_URL_REQUIRED`로 수집 전체 실패)는 이번 PR에 포함하지 않았습니다.
> 
> ## 📸 스크린샷 / 로그
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **버그 수정**
>   * RSS 기사 제목과 요약이 관심 키워드와 일치하는 경우에만 새 기사로 추가됩니다.
>   * 기존 기사에 대한 관심사 연결 처리는 유지됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-169"></a>

## #169 fix: 네이버 원문 링크 누락 시 일반링크로 대체 #168

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `fix/#168-article-original-link` → `dev`
- 생성: 2026-11-02 16:05
- 병합: 2026-11-02 16:08
- 라벨: `domain:article` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/169

> ## 📌 관련 이슈
> - close #168
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 원본기사 링크 누락시 뉴스 링크로 대체, 둘다 누락시 해당 기사는 skip
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [x] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **버그 수정**
>   * 뉴스 기사에 기본 링크가 제공되지 않는 경우, 대체 링크를 사용해 기사 주소를 표시합니다.
>   * 기본 링크와 대체 링크가 모두 없거나 비어 있으면 해당 기사를 건너뛰어 잘못된 주소가 수집되지 않도록 개선했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-170"></a>

## #170 refactor: 기사 삭제시 이벤트 발행 및 처리 #26

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `refactor/#26-article-delete-event` → `dev`
- 생성: 2026-11-02 17:55
- 병합: 2026-11-02 18:06
- 라벨: `domain:article` `domain:comment` `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/170

> ## 📌 관련 이슈
> - close #26
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 기존: 기사삭제에서 댓글삭제 직접처리
> - 변경: 기사삭제 후 이벤트만 발행-> 댓글 이벤트 핸들러가 리스너로 받은후 댓글 삭제 진행
> 
> ## ⚒️ 주요 변경 사항
> - 이벤트 발행으로 통일
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [x] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **변경 사항**
>   * 기사 삭제 시 관련 정리 작업을 삭제 이벤트를 통해 처리하도록 변경했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-172"></a>

## #172 fix: 삭제된 댓글·기사·사용자 항목 활동 내역 정리 및 시연용 API 추가 #171

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `fix/#171-activity-stale-cleanup` → `dev`
- 생성: 2026-11-03 10:20
- 병합: 2026-11-03 10:47
- 라벨: `domain:common` `domain:user` `domain:interest` `domain:article` `domain:comment` `domain:notification` `domain:activity` `domain:backup` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/172

> ## 📌 관련 이슈
> - close #171
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 댓글·기사·사용자가 삭제돼도 다른 사용자의 활동 내역(MongoDB `user_activities`)에 삭제된 항목이 남던 문제를 수정했습니다.
> 기존 Writer는 이벤트를 받은 사용자 문서 하나만 수정해서, 다른 사용자 문서에 들어 있는 항목이 정리되지 않았습니다.
> 함께 시연용 수동 백업·수집 API를 Swagger에 정리하고, 활동 내역·백업 모듈 테스트를 보강했습니다.
> 
> ## ⚒️ 주요 변경 사항
> **활동 내역 정리**
> - 댓글 삭제(논리·물리): 그 댓글에 좋아요한 모든 사용자의 `commentLikes`에서 제거
> - 기사 물리 삭제: `ArticleDeleteEvent`(#170) 구독, 모든 사용자의 `articleViews`에서 제거
>   - 그 기사 댓글의 좋아요는 댓글 삭제 이벤트로 함께 정리됨
> - 사용자 물리 삭제: 그 사용자가 쓴 댓글의 좋아요를 모든 사용자 `commentLikes`에서 제거
> 
> **시연용 API (Swagger 태그 `시연용`)**
> 
> **테스트 보강**
> - 활동 내역
> - 백업
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [x] 프론트엔드 화면에서 동작 확인
> 
> - 로컬 커버리지: 명령어 77.5% → 83.0%, 라인 77.1% → 82.6%
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새 기능**
>   - 삭제된 기사와 댓글, 사용자에 연결된 조회 및 좋아요 기록을 사용자 활동에서 정리합니다.
>   - 개발용 API를 통해 기사를 수동으로 백업할 수 있습니다.
>   - 기사 수동 수집 및 백업 작업에 대한 API 문서를 제공합니다.
> - **테스트**
>   - 사용자 활동 정리, 기사 백업·복구, 스토리지 동작과 관련한 테스트를 추가했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-03 10:36 · `src/test/java/com/sprint/monew/backup/web/ArticleRestoreControllerTest.java:37` (답글)

  > 테스트라 괜찮습니다

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-173"></a>

## #173 release: dev → main 첫 배포 (MVP 기능 전체 + 배치·백업·모니터링)

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `dev` → `main`
- 생성: 2026-11-03 10:51
- 병합: 2026-11-03 10:59
- 라벨: `infra` `domain:common` `domain:user` `domain:interest` `domain:article` `domain:comment` `domain:notification` `domain:activity` `domain:backup`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/173

> ## 📌 관련 이슈
> - 첫 운영 배포. dev에 머지된 PR(#51 ~ #172) 전체를 main에 반영합니다.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [x] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> dev의 커밋 269개를 main에 fast-forward로 반영합니다.
> main에 반영되면 CD(GitHub Actions)가 이미지를 빌드해 ECR에 올리고, ECS 서비스(`monew-backend-ec2-service`)를 새 태스크 정의로 교체합니다.
> 
> ## ⚒️ 주요 변경 사항
> **공통·인프라**
> - 공통 예외 처리, 커서 페이지네이션, 요청자 식별 헤더(`Monew-Request-User-ID`), 요청 로그 MDC, Swagger
> - 모듈러 모놀리스 구조와 ArchUnit 모듈 경계 검사, Testcontainers 통합 테스트, PR CI·커버리지
> - AWS 인프라: ECS(EC2 t3.micro), ECR, RDS(PostgreSQL), S3, Parameter Store, MongoDB Atlas
> - CD: main push 시 ECS 자동 배포 (#151, #160)
> 
> **사용자**
> - 회원가입·로그인·정보 수정·논리 삭제·물리 삭제, 사용자 이벤트 (#123, #130, #134, #139, #142, #145)
> - 탈퇴 1일 경과 사용자 물리 삭제 배치 (#163)
> 
> **관심사·구독**
> - 관심사 등록(80% 유사도 검사)·키워드 수정·삭제·목록 조회, 구독·구독 취소 (#124 ~ #129)
> 
> **뉴스 기사**
> - 기사 목록 검색·단건 조회·출처 목록, 기사 조회 기록, 논리·물리 삭제 (#102, #108, #119, #122, #135, #170)
> - 네이버 API·RSS(조선일보·연합뉴스·한국경제) 클라이언트, 키워드 매칭 기사 수집과 관심사 매핑 (#146, #158, #162, #167, #169)
> - S3 백업 배치(매일 01:00)와 기간 복구 API (#152, #164)
> 
> **댓글**
> - 댓글 등록·목록·수정·논리·물리 삭제, 좋아요·좋아요 취소 (#131, #138, #150, #153, #157)
> 
> **알림**
> - 관심사 새 기사 알림, 댓글 좋아요 알림, 알림 목록·확인, 확인 7일 경과 알림 정리 배치 (#109, #114, #133, #165)
> 
> **활동 내역**
> - MongoDB 조회 모델 기반 사용자 활동 내역, 삭제 항목 정리 (#136, #156, #172)
> 
> **모니터링**
> - 배치 커스텀 메트릭(수집·실패 건수, 소요 시간)과 Actuator 노출 (#161)
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인 (배포 후 운영 환경에서 확인 예정)
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함 (모두 Parameter Store로 주입)
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-174"></a>

## #174 fix: 기사 수동 수집 API 운영 환경 노출 #171

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `fix/#171-collect-api-prod` → `dev`
- 생성: 2026-11-03 11:43
- 병합: 2026-11-03 11:45
- 라벨: `domain:article` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/174

> ## 📌 관련 이슈
> - #171 
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 운영에 사용하기 위해 변경
> 
> ## ⚒️ 주요 변경 사항
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **기능 변경**
>   * 기사 수집 API가 `local` 프로필에서만 등록되던 제한이 해제되어, 해당 프로필 외의 환경에서도 사용할 수 있습니다. 기존 API 동작이나 요청 방식에 관한 변경 사항은 없습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-175"></a>

## #175 feat: 날짜별 로그 파일 롤링 및 S3 주기적 업로드 구현 #46

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `feature/#46-s3-log-upload` → `dev`
- 생성: 2026-11-03 11:58
- 병합: 2026-11-04 09:13
- 라벨: `feat` `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/175

> ## 📌 관련 이슈
> - close #46
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> - `logback-spring.xml`: TimeBasedRollingPolicy 기반 일별 로그 파일 롤링 설정
> - `LogUploadService`: 롤링된 날짜별 로그 파일을 S3 버킷으로 업로드하는 로직 구현
> - `LogUploadScheduler`: 매일 00:05에 전날 로그 파일을 업로드하는 스케줄러 구현
> - `LogUploadTest`: S3 업로드 성공 및 예외/경계값 케이스에 대한 단위 테스트 작성
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새로운 기능**
>   * 로그가 서울 시간 기준 날짜별 파일로 저장되며, 최근 14일치가 보관됩니다.
>   * 테스트 환경에서는 로그를 콘솔에만 출력하고, 그 외 환경에서는 콘솔과 파일에 출력합니다.
>   * 매일 서울 시간 오전 12시 5분에 최근 1~7일의 로그를 S3에 업로드합니다. 버킷 설정이 없거나 해당 날짜의 로그 파일이 없으면 업로드를 건너뜁니다.
>   * 업로드된 로그는 인스턴스별 경로로 저장됩니다. 업로드가 실패한 날짜는 다음 실행에서 다시 시도하며, 다른 날짜의 업로드도 계속 처리합니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-03 18:46 · `src/main/java/com/sprint/monew/global/log/LogUploadScheduler.java:34` (답글)

  > 7일 연속 S3 업로드 실패 후 8일 차 실행 전에 서버가 재시작되는 극단적인 엣지 케이스에 해당함.
  > 바인드 마운트와 maxHistory(14일) 설정을 통해 호스트 볼륨에 원본 로그 파일이 보존되므로, 장기 인프라 장애 발생 시에는 호스트에 보존된 파일로 수동 복구가 가능하여 현재 구조를 유지

_봇 코드 리뷰 코멘트 14건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-03 17:34

  > @coderabbitai full review

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-03 18:31

  > @coderabbitai full review

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-03 22:26

  > @coderabbitai full review

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-04 09:03

  > 하루 5GB 이상의 로그가 쌓일 정도가 아니라 반영하지 않음.

_봇 자동 댓글 5건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-176"></a>

## #176 Feature/#39 article collect batch

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `refactor/#39-article-collect-batch` → `dev`
- 생성: 2026-11-03 14:24
- 병합: 2026-11-03 15:12
- 라벨: `domain:common` `domain:article` `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/176

> ## 📌 관련 이슈
> - close #39
> 
> ## 🚀 PR 유형
> 
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 
> - 기사 수집을 한국 시간 기준 매시 정각에 실행하도록 Spring Batch Job과 스케줄러를 추가
> - 출처 하나가 수집에 실패해도 나머지 출처의 수집과 저장을 진행하도록 변경
> 
> ## ⚒️ 주요 변경 사항
> 
> - 매시 정각에 Spring Batch로 기사 수집
> - 한곳에서 실패해도 나머지는 계속 진행하도록 변경
> 
> ## ✔️ 테스트
> 
> - [x] 로컬 컴파일 통과 (compileJava)
> - [x] 로컬 전체 테스트 통과
> 
> ## ✅ 체크리스트
> 
> - [x] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 기사가 매시간 정각에 자동으로 수집됩니다.
> * **개선 사항**
>   * 한 뉴스 제공자의 수집에 실패해도 다른 제공자의 기사 수집과 저장은 계속 진행됩니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-03 15:24 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:59` (답글)

  > 이거 어떻게 하는거죠??

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-178"></a>

## #178 fix: 명세에 없는 요청자 헤더를 선택 입력으로 변경 #177

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `fix/#177-optional-request-user-id` → `dev`
- 생성: 2026-11-03 14:54
- 병합: 2026-11-03 15:19
- 라벨: `domain:common` `domain:user` `domain:comment` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/178

> ## 📌 관련 이슈
> - close #177
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 원본 Swagger 명세에는 요청자 헤더(`Monew-Request-User-ID`)가 없는 API 5개를 서버가 헤더 필수로 받고 있어,
> 헤더를 보내지 않는 프론트에서 댓글 삭제·닉네임 수정이 400(`MissingRequestHeaderException`)으로 실패하던 문제를 수정했습니다.
> 
> | API | 명세 | 기존 서버 | 프론트 |
> |---|---|---|---|
> | `PATCH /api/users/{userId}` | 헤더 없음 | 필수 | 안 보냄 → 실패 |
> | `DELETE /api/comments/{commentId}` | 헤더 없음 | 필수 | 안 보냄 → 실패 |
> | `DELETE /api/comments/{commentId}/hard` | 헤더 없음 | 필수 | 호출 없음 |
> | `DELETE /api/users/{userId}` | 헤더 없음 | 필수 | 호출 없음 |
> | `DELETE /api/users/{userId}/hard` | 헤더 없음 | 필수 | 호출 없음 |
> 
> ## ⚒️ 주요 변경 사항
> - 위 5개 API에만 `@RequestUserId(required = false)` 적용
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> - 수정 전: `요청 처리 실패 - status: 400, type: MissingRequestHeaderException` (프론트 댓글 삭제)
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **변경 사항**
>   * 댓글 삭제, 닉네임 수정, 사용자 삭제 요청에서 요청자 ID 헤더를 생략할 수 있습니다.
>   * 요청자 ID가 제공되면 기존처럼 대상 작성자 또는 사용자와 일치하는지 확인합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-180"></a>

## #180 feat : article collect rss #179

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#179-article-collect-rss` → `dev`
- 생성: 2026-11-04 10:13
- 병합: 2026-11-04 13:43
- 라벨: `feat` `domain:common` `domain:article`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/180

> ## 📌 관련 이슈
> - close #179
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> - 기존 3건의 RSS 기사만 수집 에서 RSS 36건으로 확대
> - 수집 실패시 로깅개선 및 수집 시간 로깅
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> <img width="1930" height="687" alt="image" src="https://github.com/user-attachments/assets/48371b05-8009-4310-8dc8-a195130e0feb" />
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 한국경제·조선일보·연합뉴스의 다양한 RSS 피드에서 뉴스를 수집합니다. 특정 피드에 오류가 발생해도 나머지 피드 수집을 이어가며, 정상적으로 수집한 기사는 결과에 포함됩니다.
> * **개선 사항**
>   * 뉴스 수집 단계별 처리 시간과 결과를 기록해 진행 상황을 파악하기 쉬워졌습니다.
>   * 수집 오류 기록에 HTTP 상태와 오류 유형을 남기며, 피드별 요청 기록은 상세 로그로 조정했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-04 10:43 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:211` (답글)

  > 근데 어짜피 커밋 실패하면 
  > log.info(
  >                 "기사 수집 및 저장 완료 - 신규 기사: {}건, 전체 소요시간: {}초",
  >                 result.size(),
  >                 (System.nanoTime() - saveStartedAt) / 1_000_000_000.0);
  >     }
  >     이 로그가 출력되고 
  >     log.error가 뜨기때문에 그걸로 추적하면 되긴해서 안했습니다

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-04 10:43 · `src/main/java/com/sprint/monew/article/infra/source/RssNewsClient.java:42` (답글)

  > 이게 무슨소리죠..

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-04 10:49 · `src/main/java/com/sprint/monew/article/infra/source/RssNewsClient.java:42` (답글)

  > 이건 다음챕터에서 분리할게요 좋은지적 감사합니다

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-04 11:02 · `src/main/java/com/sprint/monew/article/infra/source/RssNewsClient.java:111` (답글)

  > 이건 또 무슨소리죠??

_봇 코드 리뷰 코멘트 7건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-04 10:25

  > @coderabbit full review

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-04 10:25

  > @coderabbitai full review

_봇 자동 댓글 4건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-182"></a>

## #182 refactor: 기사 목록 날짜순 조회 인덱스 추가 및 커서 조건 개선 #181

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `refactor/#181-article-list-index` → `dev`
- 생성: 2026-11-04 11:14
- 병합: 2026-11-04 13:24
- 라벨: `domain:article` `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/182

> ## 📌 관련 이슈
> - close #181 
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 기사 목록 날짜순 조회에 정렬 인덱스를 추가하고, 커서 조건을 row-value 비교로 바꿔 데이터가 늘어도 응답 시간이 일정하게 유지되도록 했습니다.
> - `Article`: `idx_articles_published (published_date DESC, created_at DESC, id DESC)` 인덱스 선언
> - `ArticleQueryRepositoryImpl.cursorAfter`: 날짜순 커서를 `(published_date, created_at, id) < (?, ?, ?)`로 변경 (오름차순은 `>`)
> - 인덱스 생성·컬럼 순서 검증 테스트 추가
> 
> ## ⚒️ 측정 (로컬, 중앙값 ms)
> | 기사 수 | 첫 페이지 전 → 후 | 중간 페이지 (기존 커서 → row-value) |
> |---|---|---|
> | 1만 | 1.635 → 0.051 | 0.554 → 0.040 |
> | 10만 | 12.546 → 0.042 | 5.976 → 0.045 |
> | 50만 | 35.248 → 0.036 | 33.385 → 0.056 |
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 참고
> - 응답 결과와 순서는 그대로입니다.
> - 운영은 `ddl-auto: validate`라 머지 후 RDS에 인덱스를 직접 생성해야 합니다.
>   `create index concurrently if not exists idx_articles_published on articles (published_date desc, created_at desc, id desc);`
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **성능 개선**
>   * 발행일 기준 기사 정렬과 페이지 이동의 효율성을 개선했습니다.
> * **버그 수정**
>   * 발행일이 같은 기사 간에도 생성 시각과 ID를 기준으로 일관되게 페이지를 이동합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**댓글**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-04 13:09

  > @coderabbit full review

_봇 자동 댓글 3건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-184"></a>

## #184 chore: DB 테이블 자동 생성을 위한 JPA ddl-auto 설정 추가

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#48-aws-setting` → `dev`
- 생성: 2026-11-05 18:40
- 병합: 2026-11-05 18:49
- 라벨: `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/184

> ## 📌 관련 이슈
> - #46
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [x] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **변경 사항**
>   * 이번 업데이트에는 사용자에게 직접 보이는 변경 사항이 없습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-185"></a>

## #185 chore: DB 테이블 자동 생성을 위한 JPA ddl-auto 설정 원복 #48

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#48-aws-setting` → `dev`
- 생성: 2026-11-05 19:14
- 병합: 2026-11-06 09:07
- 라벨: `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/185

> ## 📌 관련 이슈
> - #48
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [x] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-186"></a>

## #186 docs: README 작성 #50

- 작성자: [wongibae](https://github.com/wongibae)
- 상태: ✅ 병합
- 브랜치: `docs/#50-readme` → `dev`
- 생성: 2026-11-06 01:03
- 병합: 2026-11-06 09:11
- 라벨: `docs`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/186

> ## 📌 관련 이슈
> - close #50
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [x] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> README를 "랜딩 페이지" 구조로 새로 작성했습니다. 처음 들어온 사람이 위에서부터 **무엇을 만들었고 → 어떻게 동작하고 → 무엇이 어려웠는지**를 보고, 팀 운영 정보는 맨 뒤에서 보도록 순서를 잡았습니다.
> 
> 1. 제목 · 배지 · 링크(배포 주소, API 명세, 팀 노션) · 대표 스크린샷
> 2. 핵심 기능 4개 + 스크린샷 (관심사 맞춤 뉴스 · 댓글 · 알림 · 활동 내역)
> 3. 아키텍처 (Route 53 → CloudFront → S3 / EC2(ECS), RDS, Atlas)
> 4. 기술적 도전과 해결 3개 — **모두 실제 측정 수치**
> 5. 실행 방법
> 6. 문서 링크 + 패키지 구조(접기)
> 7. 팀원 & 역할 + 도메인별 구현 상세(접기) + 협업 방식
> 
> ## ⚒️ 주요 변경 사항
> - 기존 README(33줄) 전체 교체
> - `docs/images/`에 스크린샷 5장(배포 서버, 데모 계정으로 캡처) + ERD 이미지 추가
> - 팀원 표에서 팀을 나간 임아준님 제외 (5명)
> - 개발 일정은 넣지 않았습니다 (README는 랜딩 페이지라 노션 링크로 대체)
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과 (pre-push 빌드)
> - [x] 프론트엔드 화면에서 동작 확인 (배포 서버에서 스크린샷 캡처하며 확인)
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> **각자 담당 부분만 확인 부탁드립니다.** 틀린 내용이나 더 넣고 싶은 내용은 코멘트로 남겨 주세요.
> 
> - **모두**: 맨 아래 "팀원 & 역할" → **도메인별 구현 상세**(접기)의 본인 도메인 "구현 포인트". PR 본문을 보고 쓴 초안이라 실제와 다를 수 있습니다.
> - **김예준님**
>   - 기술적 도전 1번(기사 목록 인덱스, #182 측정값)과 2번(활동 내역 MongoDB, #136 측정값) 문장 확인
>   - 커버리지 배지: 지금 CI는 PR 코멘트만 남겨서 배지 자리를 주석으로 비워 뒀습니다. 배지 생성 단계를 추가할지 정해 주세요.
> - **신상엽님**: 아키텍처 그림 확인. `/api` 요청도 CloudFront를 거쳐 EC2로 가는 것으로 확인돼(응답 헤더 `Via: cloudfront`) 그렇게 그렸습니다.
> - 기술적 도전 3번(로그인 타이밍)은 수정 전 코드(커밋 `1ede9cd` 이전)와 현재 코드를 같은 조건에서 비교해 측정했습니다.
> 
> ## 📸 스크린샷 / 로그
> README 미리보기는 이 PR의 **Files changed → README.md → 오른쪽 위 "Display the rich diff"(문서 아이콘)** 로 볼 수 있습니다.
> 
> 🤖 Generated with [Claude Code](https://claude.com/claude-code)

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-187"></a>

## #187 Refactor : 기사 대량 수집 및 리팩토링

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `refactor/#183-article-collect-navernews` → `dev`
- 생성: 2026-11-06 09:49
- 병합: 2026-11-06 10:33
- 라벨: `domain:article` `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/187

> ## 📌 관련 이슈
> - close #183
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [x] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> 
> ## 📝 작업 내용
> 네이버 기사 수집 범위를 키워드당 100건에서 최대 1,000건으로 늘렸습니다. 대량 수집 시 `save()`에서 기사별 URL 조회와 관심사 매핑별 조회가 반복되어, 두 조회를 기사 1,000건 묶음 단위로 변경했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - 네이버 뉴스 API를 100건씩 최대 10페이지 호출합니다.
> - 각 묶음의 URL을 중복 제거한 뒤, 기존 기사를 한 번에 조회합니다.
> - 삭제되지 않은 기존 기사의 `(기사 ID, 관심사 ID)` 쌍을 한 번에 조회합니다. 반복문에서는 조회 결과를 담은 `Set`으로 기존 매핑을 확인합니다.
> - 기사 제목과 요약에서 키워드가 일치하는 관심사 ID를 찾는 로직을 `findInterestIdsByKeywordMatch()`로 분리했습니다.
> - 네이버 클라이언트 테스트에 페이지별 `start` 값과 최대 1,000건 수집 검증을 반영했습니다.
> 
> ## ✔️ 테스트
> - [x] 로컬 전체 빌드 통과 (500개 통과, 1개 건너뜀)
> - [x] 로컬에서 신규 기사가 많은 경우와 적은 경우 모두 수집 완료 확인
> 
> ## 🙋 리뷰 포인트
> - 논리 삭제된 기사는 같은 URL로 다시 저장하지 않고, 기존 기사에는 누락된 관심사 매핑만 추가하는지 확인 부탁드립니다.
> 
> ## 📸 로컬 실행 로그
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **새 기능**
>   * 네이버 뉴스 검색 결과를 키워드당 최대 1,000건까지 수집합니다.
> * **개선**
>   * 기사 중복 확인과 관심사 매핑 처리를 묶어서 진행해 대량 기사 수집을 효율화했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-188"></a>

## #188 fix: ECS 볼륨 마운트 권한 오류 해결 및 테스트용 로깅 설정 분리 #49

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#49-cd-ecs-v3` → `dev`
- 생성: 2026-11-06 15:27
- 병합: 2026-11-06 15:32
- 라벨: `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/188

> ## 📌 관련 이슈
> - #49
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [x] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **운영 개선**
>   * 기본 로그 저장 위치가 `./logs`에서 `/app/logs`로 변경되었습니다. 날짜별 로그와 기본 로그 파일은 계속 지정된 로그 디렉터리에 저장됩니다.
> * **테스트**
>   * 테스트 실행 시 로그를 콘솔에 출력하도록 설정했습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-189"></a>

## #189 refactor: 로컬 파일 로깅 제거 및 CloudWatch 콘솔 로깅으로 일원화 #49

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#49-cd-ecs-v3` → `dev`
- 생성: 2026-11-06 17:50
- 병합: 2026-11-06 18:11
- 라벨: `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/189

> ## 📌 관련 이슈
> - #49
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **변경 사항**
>   * 테스트 환경에서 요청 ID, 클라이언트 IP, 스레드 및 로거 정보를 포함하는 콘솔 로그 형식을 적용했습니다.
>   * 테스트 외 환경의 루트 로거는 콘솔에만 로그를 출력하며, 파일 로그 설정은 제거되었습니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-190"></a>

## #190 refactor: 스프링 부트 JVM 힙 메모리 제한 #49

- 작성자: [Smil-limS](https://github.com/Smil-limS)
- 상태: ✅ 병합
- 브랜치: `infra/#49-cd-ecs-v3` → `dev`
- 생성: 2026-11-06 22:43
- 병합: 2026-11-08 15:18
- 라벨: `infra` `domain:common`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/190

> ## 📌 관련 이슈
> - #49
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [x] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **설정 변경**
>   * Docker 컨테이너의 Java 최대 힙 크기를 400MB로 제한했습니다. 실행 프로파일과 JAR 실행 대상은 변경되지 않았습니다.
>   * 테스트 프로필이 아닌 환경에서도 콘솔 로그만 출력하도록 변경했습니다. 로그 파일 출력과 관련 설정은 제거했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [Smil-limS](https://github.com/Smil-limS) · 2026-11-07 20:44 · `src/main/resources/logback-spring.xml:19` (답글)

  > 로그 저장소의 역할이 S3에서 CloudWatch로 넘어갔음.

_봇 코드 리뷰 코멘트 2건(CodeRabbit 등)은 생략했습니다._

**댓글**

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-07 21:21

  > 로직 개선후 배포서버 메모리 사용량 보고 머지 하도록 하겠습니다

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-192"></a>

## #192 refactor: 네이버 기사 수집 중 5,000건 단위로 저장·커밋 #191

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `refactor/#191-article-collect-chunk` → `dev`
- 생성: 2026-11-07 20:46
- 병합: 2026-11-07 20:54
- 라벨: `domain:article` `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/192

> ## 📌 관련 이슈
> - #191
> 
> ## 🚀 PR 유형
> - [x] refactor: 리팩토링
> 
> ## 📝 작업 내용
> - 기존에는 네이버 기사를 모든 키워드에 대해 수집한 뒤, 전체 결과를 한 트랜잭션에서 매핑하고 저장했습니다. 이제 키워드별로 수집한 기사를 리스트에 담고, 후보가 5,000건 쌓일 때마다 저장·커밋한 뒤 리스트를 클리어하고 다음 작업을 이어나갑니다.
> - 수집,저장 로직과 매핑,필터링 로직을 분리했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - `ArticleCollectService`는 기사 수집과 저장 호출을 담당하고, `ArticleMappingService`는 RSS 키워드 필터링, 기사 중복 확인, 관심사 매핑, 저장과 이벤트 발행을 담당합니다.
> - 네이버 API는 키워드 하나씩 호출합니다. 마지막에 남은 네이버 기사는 키워드 필터를 통과한 RSS 기사와 함께 저장합니다.
> - 수집 서비스에 `Propagation.NOT_SUPPORTED`를 적용해 Spring Batch의 바깥 트랜잭션을 일시 중단합니다. `saveArticles()` 호출마다 별도 트랜잭션이 열리므로, 후속 묶음의 저장이 실패해도 이전에 커밋된 묶음은 DB에 남습니다.
> - 네이버에서 받아온 후보 수와 실제로 저장한 신규 기사 수를 각각 집계해 로그에 기록합니다.
> 
> ## ✔️ 테스트
> - [x] 키워드별 네이버 호출, 신규 기사와 관심사 매핑 저장, 중복 처리, 수집 실패 로그를 확인하는 테스트 추가
> - [x] 기사 수집 서비스·컨트롤러 관련 테스트 통과
> 
> ## 🙋 리뷰 포인트
> 
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **개선**
>   * 관심사 키워드와 제목 또는 요약이 일치하는 RSS 기사를 수집합니다.
>   * 이미 수집된 기사의 중복 저장을 방지하고, 기존 기사에도 누락된 관심사 연결을 반영합니다.
>   * 기사를 나누어 저장해 대량 수집을 처리합니다.
>   * 네이버 뉴스 수집 중 오류가 발생하면 오류를 기록하고 남은 키워드 조회를 중단합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [rladjwls02](https://github.com/rladjwls02) · 2026-11-07 20:52 · `src/main/java/com/sprint/monew/article/application/ArticleCollectService.java:55` (답글)

  > 이거 다음 이슈에서 처리할 예정입니다

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-193"></a>

## #193 refactor: 네이버 뉴스 기사 수집 로직 최적화

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `refactor/#200-naver-news-optimize` → `dev`
- 생성: 2026-11-08 02:49
- 병합: 2026-11-08 07:39
- 라벨: `domain:article` `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/193

> ## 📌 관련 이슈
> 
> ## 🚀 PR 유형
> - [x] refactor: 리팩토링
> 
> ## 📝 작업 내용
> 기존 로직은 네이버 기사 수집이 키워드마다 10페이지를 기사를 읽어 키워드당 1000개의 기사를 가져왔습니다.
> 변경된 로직은 DB에 저장된 최신 네이버 기사의 게시 시각을 기준으로, 더 오래된 기사에 도달하면 해당 키워드의 다음 페이지 요청을 중단하도록 변경했습니다.
> 
> ## ⚒️ 주요 변경 사항
> - 수집 시작 시 최신 네이버 기사 한 건을 조회하고, 게시 시각을 모든 키워드의 수집 기준으로 사용합니다.
> - 최신순 응답을 페이지마다 바로 처리합니다. 기준과 게시 시각이 같은 기사도 수집 후보에 포함하며, 저장된 기사는 URL로 중복을 확인합니다.
> - DB에 네이버 기사가 없으면 키워드당 최대 10페이지를 조회합니다.
> 
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> 
> ## 성능 비교
> 
> 로컬에서 키워드 300개로 개선 전후 수동 수집을 각각 1회 실행했습니다.
> 
> | 지표 | 개선 전 | 개선 후 |
> | --- | ---: | ---: |
> | 기사 수집·저장 전체 소요 시간 | 446.7초 (약 7분 26초) | 31.8초 |
> | 키워드당 평균 네이버 수집 시간 | 1.5초 | 0.1초 |
> | 네이버 기사 수집 후보 | 299,099건 | 20건 |
> 
> DB에 저장된 최신 네이버 기사보다 오래된 기사에 도달하면 해당 키워드의 다음 페이지 요청을 중단하도록 변경했습니다. 이번 실행에서 네이버 기사 수집 후보가 약 30만 건에서 20건으로 줄었고, 전체 소요 시간은 약 6분 55초(92.3%) 단축, 약 15배 속도 향상됐습니다.
> 
> ## 📸 스크린샷 / 로그
> 
> ### 개선전
> <img width="1335" height="398" alt="image" src="https://github.com/user-attachments/assets/e49ffdb5-4ed1-400a-ad91-8260a4eb677a" />
> 
> ### 개선후
> <img width="1225" height="274" alt="image" src="https://github.com/user-attachments/assets/6718c414-58d1-4599-a31c-a4d9d7859f1c" />
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **개선 사항**
>   * 네이버 뉴스 수집 시 저장된 최신 기사 발행 시각을 기준으로 새 기사를 가져옵니다.
>   * 기준 시각과 같은 발행 시각의 기사는 포함하며, 더 오래된 기사가 확인되면 해당 키워드의 페이지 조회를 종료합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-195"></a>

## #195 docs: 모뉴 README 개편 #194

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `feature/#194-readme-refresh` → `dev`
- 생성: 2026-11-09 00:06
- 병합: 2026-11-09 13:07
- 라벨: `feat`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/195

> ## 관련 이슈
> 
> Closes #194
> 
> ## 작업 내용
> 
> README를 모뉴 3팀의 섹션 순서와 자료 배치에 맞춰 정리했습니다. 상단 CI·커버리지 배지와 소개표, 팀원 5열 카드, 개발 일정, 서비스 화면 2열 3행, 분야별 기술 배지, 접이식 기능 설명을 같은 흐름으로 배치했습니다. 담당 역할은 팀원 카드에 한 번만 표시합니다.
> 
> 프로젝트 내용과 일정은 1팀 코드 및 발표자료에 맞췄습니다. 회원가입 화면을 우리 서비스에서 캡처하고, 메인 로고는 제공받은 모뉴 이미지로 적용했습니다. 관계 중심 ERD와 시스템·배포 구성도는 Excalidraw 이미지와 편집 원본을 함께 제공합니다. 테스트·개발 규칙·로컬 실행·패키지 구조를 하단에 모았으며, 기존 CONTRIBUTING 안내는 README에 통합했습니다.
> 
> 구성 참고: [모뉴 3팀 README](https://github.com/SB14-HJ3S/sb14-monew-team03).
> 
> ## 확인
> 
> - 3팀과 큰 섹션 순서 일치, 팀원 역할 중복 없음, 로컬 이미지·문서 링크와 HTML 구조 확인
> - GitHub Markdown 렌더러와 GitHub 스타일의 브라우저 미리보기에서 이미지 로딩 및 표 배치 확인
> - JaCoCo 87.54%는 [기존 CI 측정 결과](https://github.com/SB14-GoS/sb14-monew-team01/pull/195#issuecomment-6723138502) 기준
> - 문서와 이미지 변경으로 애플리케이션 테스트는 로컬에서 재실행하지 않음
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **문서**
>   * 백엔드 개발·운영 배포 흐름을 보여주는 다이어그램이 추가되었습니다. GitHub Actions 검증과 승인, 이미지 게시, ECS 배포 및 안정화 단계가 포함됩니다.
>   * 사용자, 관심사, 구독, 알림, 댓글, 기사와 관련 테이블 간 관계를 나타내는 데이터 관계도가 추가되었습니다. DB 외래 키 관계, 애플리케이션 ID 참조, MongoDB 조회 모델을 구분해 확인할 수 있습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-196"></a>

## #196 fix: 키워드별로 최신기사 가져오는 로직 추가

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `fix/naver-news-collect` → `dev`
- 생성: 2026-11-09 19:22
- 병합: 2026-11-10 09:04
- 라벨: `domain:article` `fix`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/196

> ## 📌 관련 이슈
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [x] fix: 버그 수정
> 
> ## 📝 작업 내용
> - 키워드 별로 최신기사만 가져옵니다
> - 키워드가 실패해도 다음 키워드로 스킵하여 수집합니다
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [x] 로컬 전체 테스트 통과
> - [x] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치
> - [x] 공통 응답·예외·커서 페이지네이션 사용
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> 
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> * **개선 사항**
>   * 키워드별 최신 게시일을 기준으로 네이버 기사를 수집합니다. 해당 키워드의 기존 기사가 없으면 전체 기간에서 수집합니다.
>   * 네이버 기사 수집 중 특정 키워드에서 오류가 발생해도 나머지 키워드 수집을 계속합니다.
> 
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

_봇 코드 리뷰 코멘트 1건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-197"></a>

## #197 Update README to remove team reference

- 작성자: [rladjwls02](https://github.com/rladjwls02)
- 상태: ✅ 병합
- 브랜치: `rladjwls02-patch-1` → `dev`
- 생성: 2026-11-10 09:15
- 병합: 2026-11-10 20:21
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/197

> Removed reference to MoNew team from README.
> 
> ## 📌 관련 이슈
> - close #
> 
> > merge 되면 이슈가 자동으로 닫힙니다. 작업 중이면 Draft PR로 열어두세요.
> 
> ## 🚀 PR 유형
> - [ ] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [ ] refactor: 리팩토링
> - [ ] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> <!-- 이 PR이 무엇을, 왜 바꾸는지 적어주세요. -->
> 
> ## ⚒️ 주요 변경 사항
> <!-- 계획과 달라진 부분이 있다면 bullet로 정리해주세요. -->
> 
> ## ✔️ 테스트
> - [ ] 테스트 코드 작성 (Red → Green → Refactor 커밋 분리)
> - [ ] 로컬 전체 테스트 통과
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> ## ✅ 체크리스트
> - [ ] 셀프 리뷰 완료
> - [ ] 코드·커밋 컨벤션 준수
> - [ ] API 응답이 Swagger 명세와 일치
> - [ ] 공통 응답·예외·커서 페이지네이션 사용
> - [ ] API 키·비밀번호 등 민감 정보 미포함
> - [ ] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> 
> ## 📸 스크린샷 / 로그

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---

<a id="pr-199"></a>

## #199 refactor: 활동 내역 이벤트 파이프라인 신뢰성·성능 개선 (Outbox·인덱스·멱등·보정 배치) #198

- 작성자: [kim-yejunn](https://github.com/kim-yejunn)
- 상태: ✅ 병합
- 브랜치: `refactor/#198-activity-outbox` → `dev`
- 생성: 2026-11-12 10:36
- 병합: 2026-11-12 14:21
- 라벨: `domain:common` `domain:activity` `refactor`
- 원본: https://github.com/SB14-GoS/sb14-monew-team01/pull/199

> ## 📌 관련 이슈
> - close #198
> 
> ## 🚀 PR 유형
> - [x] feat: 새로운 기능
> - [ ] fix: 버그 수정
> - [x] refactor: 리팩토링
> - [x] test: 테스트 추가·수정
> - [ ] docs: 문서
> - [ ] chore: 빌드·설정
> - [ ] infra: CI/CD·배포
> 
> ## 📝 작업 내용
> 활동 내역(MongoDB `user_activities`) 갱신 파이프라인의 **이벤트 유실, 전체 스캔, 요청 지연, 중복·순서 역전** 문제를 해결했습니다.
> 개선 전 상태를 먼저 측정 테스트로 재현한 뒤 단계별로 고쳤고, 마지막에 개선 전 커밋과 현재 코드를 같은 환경에서 연달아 측정했습니다.
> 
> 1. **multikey 인덱스**: 여러 사용자 문서를 한 번에 정리하는 쿼리 4종(`remove*FromAll`)이 컬렉션 전체를 훑던(COLLSCAN) 문제
> 2. **Transactional Outbox**: 리스너가 실패하면 로그만 남기고 활동이 영구 유실되던 문제, MongoDB 갱신이 요청 스레드에서 동기로 돌던 문제
> 3. **멱등 반영 + 버전 조건**: 재시도·재반영 시 항목이 중복되거나, 순서가 뒤바뀐 이벤트가 최신 좋아요 수를 덮던 문제
> 4. **정합성 보정 배치**: DEAD 이벤트, Outbox 도입 전 유실, 수동 데이터 수정 등으로 생긴 차이를 원본(PostgreSQL) 기준으로 메움
> 
> ## ⚒️ 주요 변경 사항
> 
> ### 1. multikey 인덱스 (`UserActivityIndexInitializer`)
> - 기동 시(`ApplicationReadyEvent`) `commentLikes.commentId`, `commentLikes.commentUserId`, `articleViews.articleId`, `subscriptions.interestId` 인덱스 생성 (이미 있으면 그대로)
> - `auto-index-creation` 대신 직접 생성: 어떤 인덱스가 언제 생기는지 코드에서 보이게
> 
> ### 2. Transactional Outbox
> - `ActivityOutboxRecorder`: `@TransactionalEventListener(BEFORE_COMMIT, fallbackExecution = true)`로 원래 요청과 **같은 트랜잭션**에 `activity_outbox` 저장
>   - 원본이 커밋되면 이벤트도 반드시 남고, 롤백되면 함께 사라짐
>   - **이벤트를 발행하는 모듈(user·interest·article·comment) 코드는 변경 없음**
> - `ActivityOutboxRelay` + `ActivityOutboxScheduler`: 1초마다 PENDING 이벤트를 id 순서로 MongoDB에 반영
>   - `pg_try_advisory_xact_lock`으로 **한 인스턴스만** 실행 (ECS 태스크가 여러 개여도 반영 순서 유지)
>   - 실패하면 그 이벤트에서 멈춤 (뒤 이벤트를 먼저 반영하면 순서가 깨짐)
>   - 인프라 장애(`DataAccessResourceFailureException` 등): **횟수 제한 없이** 지수 백오프(1초 → 최대 1분) 재시도
>   - 데이터 문제(역직렬화 실패 등): `maxAttempts`(5)회 실패 시 DEAD로 보내고 다음 이벤트 진행
>   - DONE 이벤트는 7일 보관 후 매일 04:30 삭제
> - `ActivityEventCodec`: 허용 목록(이벤트 13종)만 JSON 직렬화·역직렬화
> - `UserActivityProjector`: 예외를 삼키던 try/catch 제거, `project(event, sequence)`로 분기
> 
> ### 3. 멱등 반영 + 버전 조건 (`UserActivityMongoWriter`)
> - `add*`: 필터에 `{목록.id: {$ne: id}}` → 같은 항목이 다시 와도 한 번만 들어감
> - 최근 목록: 도착 순서(`$position: 0`) 대신 `createdAt` 최신순 `$sort` 후 `$slice 10` → 늦게 다시 온 오래된 항목은 잘려 나감
> - `create`: `insert` → `upsert + $setOnInsert` (재반영 시 `DuplicateKeyException` 없음)
> - `updateCommentLikeCount`: outbox id를 버전으로 저장(`likeCountVersion`, 문서에만 있는 필드)하고 **더 새 버전일 때만** 덮어씀
> 
> ### 4. 정합성 보정 배치 (`userActivityReconcileJob`, 매일 05:00)
> - 사용자 500명 묶음마다 원본 쿼리 6개로 읽음 (`row_number() over (partition by user_id ...)`로 사용자별 최근 10개, N+1 없음)
> - 항목은 **id 집합으로만 비교**: 빠진 항목 추가, 남은 항목 삭제. 이미 있는 항목의 스냅샷 숫자는 원본 현재 값으로 덮지 않음
> - relay와 같은 멱등 연산만 사용 (문서를 통째로 바꾸지 않음) → relay와 동시에 돌아도 서로의 반영을 지우지 않음
> - MongoDB를 먼저 읽고 원본을 나중에 읽음 → 아직 relay 전인 항목을 잘못 지우지 않음
> - 문서가 없는 사용자는 원본으로 만든 문서를 한 번에 넣음(`restore`), 사용자가 사라진 고아 문서는 삭제
> - 날짜 파라미터로 하루 한 번만 실행 (Spring Batch JobInstance)
> 
> ## ⚒️ 측정 (로컬 Testcontainers, 개선 전 커밋과 현재 코드를 같은 환경에서 연달아 측정)
> 
> **MongoDB 장애 중 유실** (사용자 100명이 장애 구간·복구 후 각각 댓글 1건 + 기사 조회 1건)
> 
> | | 원본 | 활동 내역 | 유실 |
> | --- | --- | --- | --- |
> | 개선 전 | 400 | 200 | **200 (50%)** — API는 모두 성공해 장애를 알 수 없음 |
> | 개선 후 | 400 | 400 | **0 (0%)** — 복구 후 relay가 밀린 400건을 1.4초에 반영 |
> 
> **사용자 10만 명** (문서당 구독 5, 댓글·좋아요·본 기사 10, 워밍업 3회 후 20회 평균)
> 
> | 항목 | 개선 전 평균 / p95 | 개선 후 평균 / p95 | 개선 |
> | --- | --- | --- | --- |
> | 댓글 삭제 API (`CommentService.delete`) | 388.9 / 544.0ms | 11.1 / 14.7ms | **약 35배** |
> | removeCommentLikeFromAll | 284.4 / 341.9ms | 4.8 / 8.0ms | 약 60배 |
> | removeArticleViewFromAll | 324.3 / 617.3ms | 7.9 / 11.1ms | 약 41배 |
> | removeCommentLikesOfUserFromAll | 293.6 / 361.6ms | 9.4 / 13.4ms | 약 31배 |
> | removeInterestFromAll | 904.4 / 1,237.6ms | 836.3 / 1,484.2ms | 변화 없음 (아래 참고) |
> | 정리 쿼리 docsExamined | 100,000 | 21 ~ 4,944 (실제 대상 수) | COLLSCAN → IXSCAN |
> 
> - 사용자 1만 명에서도 댓글 삭제 API 34.4ms → 9.7ms
> - `removeInterestFromAll`은 실제로 문서 약 5,000개를 고치는 **쓰기 비용**이라 인덱스로 줄지 않음. 대신 Outbox로 요청 스레드 밖(relay)에서 실행되도록 옮김
> 
> **정합성 보정 배치** (사용자 1만 명, 항목 35만 개)
> 
> | 경우 | 소요 | 사용자당 |
> | --- | --- | --- |
> | 빈 MongoDB에서 전체 재구성 | 19.9초 (항목 단위 `$push` 방식은 271초) | 2.0ms |
> | 문서 10%에서 일부 유실 보정 (1,026건) | 6.9초 | 0.69ms |
> | 변경 없음 | 4.1초 | 0.41ms |
> 
> > 로컬 Docker 환경이라 실행마다 수치가 흔들립니다. 위 개선 전/후 표는 같은 시점에 연달아 측정한 값입니다.
> > 측정 테스트는 `PERF=true`일 때만 실행되어 CI에는 영향이 없습니다.
> > `PERF=true ./gradlew test --tests '*UserActivity*PerformanceTest' --tests '*UserActivityEventLossTest'` (결과: `build/reports/performance/*.md`)
> 
> ## ✔️ 테스트
> - [x] 테스트 코드 작성
> - [x] 로컬 전체 테스트 통과 (`./gradlew build`)
> - [ ] 프론트엔드 화면에서 동작 확인
> 
> | 테스트 | 내용 |
> | --- | --- |
> | `ActivityOutboxIntegrationTest` (통합 5) | 커밋 시 저장·relay 후 반영, 롤백 시 미저장, 트랜잭션 밖 발행, 저장 순서 반영, DONE 전 장애 후 재반영 멱등 |
> | `ActivityOutboxRelayTest` (단위 8) | lock 경합, DONE·hasMore, 장애 시 멈춤, 장애는 DEAD 안 됨, poison DEAD 후 진행, 재시도 대기, 백오프 상한, outbox id 전달 |
> | `ActivityEventCodecTest` (단위 3) | 왕복 직렬화, 허용 목록 밖 타입 거부, Recorder 리스너 목록 = 허용 목록 |
> | `UserActivityMongoWriterTest` (통합 +5, 1건 수정) | 중복 추가 1건 유지, 늦게 온 항목 정렬, 밀려난 항목 재등장 방지, 좋아요 수 버전 조건, restore / create 중복 시 예외 → 멱등 |
> | `UserActivityIndexInitializerTest` (통합 6) | 인덱스 생성, 중복 생성 없음, 필터별 IXSCAN |
> | `UserActivityReconcilerTest` (통합 3) | 추가·삭제·스냅샷 보존, 재실행 시 변경 없음, Job 실행·고아 문서 삭제 |
> | `UserActivityProjectorTest` (단위, 수정) | 예외 전파, 이벤트 13종 분기, 알 수 없는 이벤트 거부 |
> | `perf/*` (`PERF=true`) | 정리 쿼리·댓글 삭제 API·relay 지연, 장애 시 유실, 보정 배치 소요 시간 |
> 
> ## ✅ 체크리스트
> - [x] 셀프 리뷰 완료
> - [x] 코드·커밋 컨벤션 준수
> - [x] API 응답이 Swagger 명세와 일치 (API 변경 없음)
> - [ ] 공통 응답·예외·커서 페이지네이션 사용 (해당 없음)
> - [x] API 키·비밀번호 등 민감 정보 미포함
> - [x] 디버그 코드·불필요한 주석 제거
> 
> ## 🙋 리뷰 포인트
> - **활동 내역 반영이 비동기로 바뀜**: 쓰기 API 직후 활동 내역 조회에 최대 약 1초(`poll-delay-ms`) 지연이 생길 수 있습니다.
> - **보정 배치의 테이블 직접 조회**: `UserActivityJdbcSourceReader`가 users·comments·comment_likes·article_views·subscriptions·interests 테이블을 직접 읽습니다. 모듈 API를 사용자마다 부르면 N+1이 되고 각 모듈에 보정 전용 API가 생겨서, 읽기 전용 보정 쿼리에 한해 허용했습니다. 해당 테이블 컬럼이 바뀌면 이 쿼리도 함께 고쳐야 합니다.
> - **relay 단일 실행**: 순서 보장을 위해 advisory lock으로 한 인스턴스만 relay를 돌립니다. 처리량이 부족해지면 사용자 id 기준 파티션별 lock이나 CDC(Debezium)·메시지 브로커로 확장할 수 있습니다.
> - 설정 키 (기본값): `monew.activity.outbox.relay-enabled`(true, 테스트는 false), `poll-delay-ms`(1000), `batch-size`(100), `max-attempts`(5), `base-backoff`(1s), `max-backoff`(1m), `retention`(7d), `purge-cron`(04:30), `monew.activity.reconcile.cron`(05:00)
> 
> 
> <!-- This is an auto-generated comment: release notes by coderabbit.ai -->
> <!-- coderabbit-ai-generated:v1 -->
> 
> ## Summary by CodeRabbit
> 
> - **새로운 기능**
>   - 활동 이벤트를 순서에 따라 처리하고, 일시적인 장애가 발생하면 재시도합니다.
>   - 사용자 활동 내역을 원본 데이터와 대조해 누락·불일치를 복구하고, 오래된 처리 기록과 고아 문서를 정리합니다.
>   - 댓글 좋아요 수에 최신 이벤트를 반영하고, 활동 목록의 중복 항목을 방지합니다.
> - **테스트**
>   - 이벤트 처리, 재시도, 활동 내역 복구 및 성능 검증을 추가했습니다.
> <!-- end of auto-generated comment: release notes by coderabbit.ai -->

**코드 리뷰 코멘트**

- [kim-yejunn](https://github.com/kim-yejunn) · 2026-11-12 14:21 · `src/main/java/com/sprint/monew/activity/application/UserActivityReconcileJobConfig.java:44` (답글)

  > 500명마다 CONTINUABLE을 반환하고 진행 위치를 ExecutionContext에 저장하도록 변경했습니다

_봇 코드 리뷰 코멘트 7건(CodeRabbit 등)은 생략했습니다._

_봇 자동 댓글 2건(CodeRabbit·GitHub Actions 등)은 생략했습니다._

[↑ 목록으로](#목록)

---
