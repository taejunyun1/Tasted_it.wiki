# Re:Taste (Tasted_it) 진행 현황

> 이 위키는 **진행 스냅샷**이다. 승인·배포·운영 결정의 원본은 병합된 PR과 저장소 문서다.
>
> - 승인 SSOT: 병합된 PR
> - 변경 이력 SSOT: [`docs/main-change-history.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
> - 잔여 시계: [`docs/superpowers/plans/2026-08-22-remaining-work-hour-plan.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/superpowers/plans/2026-08-22-remaining-work-hour-plan.md) ([#220](https://github.com/taejunyun1/Tasted_it/pull/220) 병합)
> - 협업 규칙: [`COWORK.md`](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [`AGENTS.md`](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

**스냅샷 시각:** 2026-10-15

**`origin/main`:** [`0cf49ef`](https://github.com/taejunyun1/Tasted_it/commit/0cf49ef1b3aaf95f9d378f98987d87e0d679bc15). 2026-10-15 PR #296 병합 후 지정 운영 계정에 배포했다. Worker `02540a1c-4810-4939-b825-0e4bca6d7aac`, 학생 스위치 false. rollback `739a0b2d-d7fb-48ec-92f6-df3e21ea82ef`.

**저장소:** [taejunyun1/Tasted_it](https://github.com/taejunyun1/Tasted_it) — **Private**.

## 한 줄 상태

**[PR #296](https://github.com/taejunyun1/Tasted_it/pull/296) 병합·지정 계정 배포와 D1 0037·0038 적용 완료.** [병합 main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/38673176078) 네 잡 SUCCESS, 라이브 HTTP 10건 기대값 통과. 학생 스위치 false·실제 초대 0개. 서비스 ADMIN 인증과 새 배포 RSI 결과는 PENDING이다. 기존 출시·개인정보 게이트와 RSI 확장 HOLD를 유지한다.

## 숫자

| 항목 | 값 |
| --- | --- |
| 저장소 시작 | 2026-08-05 |
| `main` 최신 | [`0cf49ef`](https://github.com/taejunyun1/Tasted_it/commit/0cf49ef1b3aaf95f9d378f98987d87e0d679bc15) |
| 열린 PR | 없음(10-15 확인) |
| 열린 이슈 | [#290](https://github.com/taejunyun1/Tasted_it/issues/290) 운영 준비 |
| 최신 병합 | [#296](https://github.com/taejunyun1/Tasted_it/pull/296) 학생 작업공간. [`0cf49ef`](https://github.com/taejunyun1/Tasted_it/commit/0cf49ef1b3aaf95f9d378f98987d87e0d679bc15). #295 코드 이슈 닫힘, 운영 인수 대기 |
| 가시성 | Private. 비로그인 404. Jay write 접속 가능 |
| `main` 보호 | 없음. Free+Private에서 ruleset 403 |
| 위키 Features | API `has_wiki: false`. wiki.git는 인증 clone 가능 |

## 지금 막힌 것

1. 지정 계정만 대상으로 사용자 승인 OAuth 6개를 연결하여 CLI 접근·배포·새 테이블 적용을 완료했다. 서비스 ADMIN 인증·학생 기능 활성화·실제 초대 4개·라이브 학생 권한 시험은 남아 있다. 기존 cron은 10-15 00:47:43 UTC 호출 성공이나 새 배포 이전이다. 새 배포 RSI 경로별 결과는 미확인이다.
2. 운영 주체·실제 연락처·처리 위치 및 보존 설정 — 소유자. 라이브 방침·약관은 검토본. 현재 서비스 일반 회원 세션의 관리자 접근은 403이며 ADMIN 접근은 미확인이다.
3. `main` 보호 — 10-07 보호·ruleset 조회는 Pro 또는 Public 요구 403. Private 유지 시 플랜 결정 필요. 위키 git 갱신은 가능.

**PR #291 검증:** 병합 완료. [CI 37592478548](https://github.com/taejunyun1/Tasted_it/actions/runs/37592478548) 네 잡과 작업·전체·증분 리뷰 통과. 기본 unit 906 / full integration 357. SQL 32개 지표와 [출시 런북](https://github.com/taejunyun1/Tasted_it/blob/main/docs/operations/beta-readiness.md) 반영. 병합된 `main` `8057bcf`도 [CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37592951407) SUCCESS. 런타임 변경·재배포 없음.

## 위키 목차

- [[변경-이력]]
- [[이슈-와-PR]]
- [[잔여-작업]]

## 역할

| 사람 | GitHub | 하는 일 |
| --- | --- | --- |
| TJ | `taejunyun1` | 저장소 소유, 운영 Cloudflare, 배포 |
| Jay | `deximple` | 구현, 문서, 후속 이슈/PR. 10-15 사용자 지정 #296 범위 배포 담당 |

10-07 후속 완료: [#292](https://github.com/taejunyun1/Tasted_it/issues/292) 닫힘 / [#293](https://github.com/taejunyun1/Tasted_it/pull/293) 병합 [`b1c0793`](https://github.com/taejunyun1/Tasted_it/commit/b1c0793). 신규 회귀8·unit906·integration365·타입/빌드, [PR CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37603222048) 4잡과 코드·문서·전체 리뷰 통과. [병합 main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37603717573) 네 잡 SUCCESS. 로컬 main 최신화, 원격 feature 삭제·로컬 Archive 보존. 운영 배포·라이브 RSI·원격 D1은 #290에서 접근 복구 대기.

10-07 20:13 KST 배포 재점검(#290/#293): main `b1c0793` CI SUCCESS 재확인, 공개6경로 200·admin302·정책 DRAFT. CLI 계정2개에 지정 운영 계정 미포함. 최소 OAuth 재연결은 D1 지속 쓰기 권한 때문에 자동 승인 검토 거절; 사용자 권한 연결 승인·지정 계정 로그인 대기. 배포·원격 D1·live RSI 미실행.

10-07 진행 기록 정리: [#294](https://github.com/taejunyun1/Tasted_it/pull/294) 병합 [`a1398fb`](https://github.com/taejunyun1/Tasted_it/commit/a1398fba2e7779d3b0e0f9649ac4a1ba6faa8605). PR #291·#293 병합/CI와 [20:13 KST 재점검](https://github.com/taejunyun1/Tasted_it/issues/290#issuecomment-6036888845), 배포 차단·재개 조건을 저장소 문서에 반영했다. [최종 PR CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37617556224) 및 [병합 main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37618122272) 각 네 잡 SUCCESS, 독립 문서 리뷰 APPROVED. 원격 feature 삭제·로컬 `Archive/codex/tj_progress_handoff_20261007` 보존. 제품 코드·운영 배포·원격 D1 변경 없음. 추가 OAuth 권한 연결 PENDING, 라이브 RSI·출시 GO 미확인, RSI stage 1–4 HOLD를 유지한다. 문서 PR 병합은 추가 권한 연결이나 새 운영 작업의 승인이 아니다.
