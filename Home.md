# Re:Taste (Tasted_it) 진행 현황

> 이 위키는 **진행 스냅샷**이다. 승인·배포·운영 결정의 원본은 병합된 PR과 저장소 문서다.
>
> - 승인 SSOT: 병합된 PR
> - 변경 이력 SSOT: [`docs/main-change-history.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
> - 잔여 시계: [`docs/superpowers/plans/2026-08-22-remaining-work-hour-plan.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/superpowers/plans/2026-08-22-remaining-work-hour-plan.md) ([#220](https://github.com/taejunyun1/Tasted_it/pull/220) 병합)
> - 협업 규칙: [`COWORK.md`](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [`AGENTS.md`](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

**스냅샷 시각:** 2026-10-15

**`origin/main`:** [`085d7ee`](https://github.com/taejunyun1/Tasted_it/commit/085d7ee2a9362cffea6cf48c525e1dd925641b20). [#299](https://github.com/taejunyun1/Tasted_it/pull/299) 병합과 [main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/38685796452) 네 잡 SUCCESS. Worker `427ba8ce-4f01-4e42-9bb1-a4622f89f651` 배포·트래픽100%·HTTP18/18 PASS. RSI 수정 rollback은 `fa76558c-0e37-4ff2-89ba-9eb545459d5c`다.

**저장소:** [taejunyun1/Tasted_it](https://github.com/taejunyun1/Tasted_it) — **Private**.

## 한 줄 상태

10-15 #300 MERGED `c69fe75`·진단 배포: 실제 Resend403 사유 `SENDER_DOMAIN_NOT_VERIFIED` 확인. #301 OPEN: 기존 키를 추출하지 않고 배포 지정 도메인 하나만 ADMIN이 점검·복구하는 resource, 기본 꺼짐. 관련 unit6/integration4·타입·빌드 PASS, PR CI 대기. 원본 학생 초대 유지.

10-15 [#300](https://github.com/taejunyun1/Tasted_it/pull/300) OPEN: Resend 403의 원문 대신 고정 사유를 보존하는 진단 수정. 관련 unit18·타입·빌드 PASS, 필수 PR CI 대기. 사용자가 추가 지정한 이메일 설정에서 발신 도메인 활성화를 확인했다. 기존 운영 Worker와 학생 A~D 초대는 유지한다.

**실제 이메일 검증 추가** — 10-15 [#297](https://github.com/taejunyun1/Tasted_it/issues/297): 운영 가입 발송 FAIL(HTTP503 / Resend403), 실제 수신·인증 링크 PENDING. 지정 계정의 발신용 도메인 미구성으로 설정 확인 대기. A~D 원본8행·전달파일5개 보존, main·배포 변경 없음.

추가 인수: [#299](https://github.com/taejunyun1/Tasted_it/pull/299)에서 네 계정의 가입부터 교차 확인까지 격리 시험과 정기 RSI 결과 보존을 검증·배포했다. 이메일 전송은 fake, unit941/integration398와 PR/main CI 각4잡 PASS. 운영 A~D 8행·전달 파일5개와 개별 digest는 보존됐다.

**별도 운영 ADMIN 1개와 A~D 미사용 초대 4개 발급·최종 main 배포 완료, 학생 스위치 true.** [PR #298](https://github.com/taejunyun1/Tasted_it/pull/298)의 인증 리디렉션·data·인코딩·대소문자 캐시 보호를 라이브 HTTP 16/16으로 재검증했다. 격리된 학생 전체 흐름 시험은 PASS이며 실제 학생 운영 참여·새 배포 정기 RSI는 PENDING이다. 기존 출시·개인정보 게이트와 RSI Stage1·3·4 HOLD를 유지한다. Stage2는 정기 감사/실패 전달만 한정 GO다.

## 숫자

| 항목 | 값 |
| --- | --- |
| 저장소 시작 | 2026-08-05 |
| `main` 최신 | [`085d7ee`](https://github.com/taejunyun1/Tasted_it/commit/085d7ee2a9362cffea6cf48c525e1dd925641b20) |
| 열린 PR | 없음(#299 병합) |
| 열린 이슈 | [#290](https://github.com/taejunyun1/Tasted_it/issues/290) 출시 준비, [#297](https://github.com/taejunyun1/Tasted_it/issues/297) 학생 운영 인수 |
| 최신 병합 | [#299](https://github.com/taejunyun1/Tasted_it/pull/299) 학생 전체 흐름 시험·정기 RSI 결과 보존. [`085d7ee`](https://github.com/taejunyun1/Tasted_it/commit/085d7ee2a9362cffea6cf48c525e1dd925641b20) |
| 가시성 | Private. 비로그인 404. Jay write 접속 가능 |
| `main` 보호 | 없음. Free+Private에서 ruleset 403 |
| 위키 Features | API `has_wiki: false`. wiki.git는 인증 clone 가능 |

## 지금 막힌 것

1. 별도 ADMIN 정상 로그인·초대 4개 발급·일반 회원 접근 차단·초대 digest 무결성과 캐시 수정 main 배포/HTTP 16건은 확인했다. 실제 학생 수락과 작업 전체 흐름, 새 배포 RSI 결과를 추적한다. 기존 cron 10-15 00:47:43 UTC 호출 성공은 배포 이전 기록이다.
2. 운영 주체·실제 연락처·처리 위치 및 보존 설정 — 소유자. 라이브 방침·약관은 검토본. 학생 운영 권한과 공개 베타 GO는 별도다.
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
| Jay | `deximple` | 구현, 문서, 후속 이슈/PR. 10-15 사용자 지정 #296·#297 범위 배포 담당 |

10-07 후속 완료: [#292](https://github.com/taejunyun1/Tasted_it/issues/292) 닫힘 / [#293](https://github.com/taejunyun1/Tasted_it/pull/293) 병합 [`b1c0793`](https://github.com/taejunyun1/Tasted_it/commit/b1c0793). 신규 회귀8·unit906·integration365·타입/빌드, [PR CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37603222048) 4잡과 코드·문서·전체 리뷰 통과. [병합 main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37603717573) 네 잡 SUCCESS. 로컬 main 최신화, 원격 feature 삭제·로컬 Archive 보존. 운영 배포·라이브 RSI·원격 D1은 #290에서 접근 복구 대기.

10-07 20:13 KST 배포 재점검(#290/#293): main `b1c0793` CI SUCCESS 재확인, 공개6경로 200·admin302·정책 DRAFT. CLI 계정2개에 지정 운영 계정 미포함. 최소 OAuth 재연결은 D1 지속 쓰기 권한 때문에 자동 승인 검토 거절; 사용자 권한 연결 승인·지정 계정 로그인 대기. 배포·원격 D1·live RSI 미실행.

10-07 진행 기록 정리: [#294](https://github.com/taejunyun1/Tasted_it/pull/294) 병합 [`a1398fb`](https://github.com/taejunyun1/Tasted_it/commit/a1398fba2e7779d3b0e0f9649ac4a1ba6faa8605). PR #291·#293 병합/CI와 [20:13 KST 재점검](https://github.com/taejunyun1/Tasted_it/issues/290#issuecomment-6036888845), 배포 차단·재개 조건을 저장소 문서에 반영했다. [최종 PR CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37617556224) 및 [병합 main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37618122272) 각 네 잡 SUCCESS, 독립 문서 리뷰 APPROVED. 원격 feature 삭제·로컬 `Archive/codex/tj_progress_handoff_20261007` 보존. 제품 코드·운영 배포·원격 D1 변경 없음. 추가 OAuth 권한 연결 PENDING, 라이브 RSI·출시 GO 미확인, RSI stage 1–4 HOLD를 유지한다. 문서 PR 병합은 추가 권한 연결이나 새 운영 작업의 승인이 아니다.

10-15 [#303](https://github.com/taejunyun1/Tasted_it/pull/303) OPEN: #302 병합·배포 후 첫 운영 수동검사도6경로 status0 실패. 실제 workerd의 fetch this 오류를 네트워크 없는 native fixture로 재현했고 호출 바인딩 수정 후 회귀 PASS. 관련 unit9/integration7·타입·빌드·production audit0, 필수 CI 진행 중. 실메일 PASS·학생 초대 보존, 다음 실제 정기21:47 KST는 별도 PENDING.
