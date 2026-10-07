# Re:Taste (Tasted_it) 진행 현황

> 이 위키는 **진행 스냅샷**이다. 승인·배포·운영 결정의 원본은 병합된 PR과 저장소 문서다.
>
> - 승인 SSOT: 병합된 PR
> - 변경 이력 SSOT: [`docs/main-change-history.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
> - 잔여 시계: [`docs/superpowers/plans/2026-08-22-remaining-work-hour-plan.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/superpowers/plans/2026-08-22-remaining-work-hour-plan.md) ([#220](https://github.com/taejunyun1/Tasted_it/pull/220) 병합)
> - 협업 규칙: [`COWORK.md`](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [`AGENTS.md`](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

**스냅샷 시각:** 2026-10-07

**`origin/main`:** [`b1c0793`](https://github.com/taejunyun1/Tasted_it/commit/b1c0793). 아래 Worker는 2026-09-08 배포 기록이며 현재 version은 운영 계정 접근 제한으로 미확인. 기록된 Worker `739a0b2d-d7fb-48ec-92f6-df3e21ea82ef` = [`0562910`](https://github.com/taejunyun1/Tasted_it/commit/0562910). rollback `0c4e5c32-f9f9-4b53-bec8-9fcde781f0c2`.

**저장소:** [taejunyun1/Tasted_it](https://github.com/taejunyun1/Tasted_it) — **Private**.

## 한 줄 상태

**공개 HTTP 정상, 운영 DB 집계는 접근 복구 대기.** RSI 6시간 cron은 배포 기록상 상태다. 배포 기록 [#289](https://github.com/taejunyun1/Tasted_it/pull/289) 병합. Clock H는 사람 큐. Clock I 대형(E1·`/me`·PBKDF2)는 HOLD.

## 숫자

| 항목 | 값 |
| --- | --- |
| 저장소 시작 | 2026-08-05 |
| `main` 최신 | [`b1c0793`](https://github.com/taejunyun1/Tasted_it/commit/b1c0793) |
| 열린 PR | 없음 |
| 열린 이슈 | [#290](https://github.com/taejunyun1/Tasted_it/issues/290) 운영 준비·배포·실제 검증 대기 |
| 최신 병합 | [#293](https://github.com/taejunyun1/Tasted_it/pull/293) 최종 공개 활성 말단 분류 검사. [`b1c0793`](https://github.com/taejunyun1/Tasted_it/commit/b1c0793) |
| 가시성 | Private. 비로그인 404. Jay write 접속 가능 |
| `main` 보호 | 없음. Free+Private에서 ruleset 403 |
| 위키 Features | API `has_wiki: false`. wiki.git는 인증 clone 가능 |

## 지금 막힌 것

1. 운영 계정 접근 복구 후 전체 카탈로그·검수 큐 집계. 10-07 `/places` 첫 HTML 링크 4개는 전체 DB 수가 아니다.
2. 운영 주체·실제 연락처·처리 위치 및 보존 설정 — 소유자. 라이브 방침·약관은 검토본. 서비스 관리자도 현재 브라우저에서 로그인으로 연결됨.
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
| Jay | `deximple` | 로컬 구현, 문서, 후속 이슈/PR |

10-07 후속 완료: [#292](https://github.com/taejunyun1/Tasted_it/issues/292) 닫힘 / [#293](https://github.com/taejunyun1/Tasted_it/pull/293) 병합 [`b1c0793`](https://github.com/taejunyun1/Tasted_it/commit/b1c0793). 신규 회귀8·unit906·integration365·타입/빌드, [PR CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37603222048) 4잡과 코드·문서·전체 리뷰 통과. [병합 main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/37603717573) 네 잡 SUCCESS. 로컬 main 최신화, 원격 feature 삭제·로컬 Archive 보존. 운영 배포·라이브 RSI·원격 D1은 #290에서 접근 복구 대기.

10-07 20:13 KST 배포 재점검(#290/#293): main `b1c0793` CI SUCCESS 재확인, 공개6경로 200·admin302·정책 DRAFT. CLI 계정2개에 지정 운영 계정 미포함. 최소 OAuth 재연결은 D1 지속 쓰기 권한 때문에 자동 승인 검토 거절; 사용자 권한 연결 승인·지정 계정 로그인 대기. 배포·원격 D1·live RSI 미실행.
