# Re:Taste (Tasted_it) 진행 현황

> 이 위키는 **진행 스냅샷**이다. 승인·배포·운영 결정의 원본은 병합된 PR과 저장소 문서다.
>
> - 승인 SSOT: 병합된 PR
> - 변경 이력 SSOT: [`docs/main-change-history.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
> - 협업 규칙: [`COWORK.md`](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [`AGENTS.md`](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

**스냅샷 시각:** 2026-08-17  
**`origin/main`:** [`5dab0d9`](https://github.com/taejunyun1/Tasted_it/commit/5dab0d9) (`#176` 라이브 관리자 QA·NAVER 표본)  
**열린 PR:** [#177](https://github.com/taejunyun1/Tasted_it/pull/177) — `AGENTS.md`에 위키 동기화 규칙을 추가한다.  
**저장소:** [taejunyun1/Tasted_it](https://github.com/taejunyun1/Tasted_it)  
**라이브:** https://retaste-beta.retaste-beta.workers.dev

## 한 줄 상태

제품 코드(지도·평가·장소 검수 파이프라인)는 1차 범위의 상당 부분이 들어가 있다. **운영자 관리자 UI와 프로덕션 스키마·CPU 증명은 HOLD**다. 공개 베타는 아직 NO-GO다.

## 숫자

| 항목 | 값 |
| --- | --- |
| 저장소 시작 | 2026-08-05 |
| `main` 커밋 | 173 |
| 병합된 PR | 103 |
| 열린 PR | 0 |
| 열린 이슈 | 16 |
| 닫힌 이슈 | 49 |
| 최신 감사 | [#160](https://github.com/taejunyun1/Tasted_it/issues/160) HOLD |

대략 진행률(정량 환산, 추정치):

| 축 | 추정 | 근거 |
| --- | --- | --- |
| 1차 제품 코드 | **약 70%** | 지도·평가 v2·검수 파이프라인·홈 큐레이션이 `main`에 있음 |
| 운영자 관리자 | **약 40%** | 제안 승인 UI 없음, 폐업/병합 탭 제거, E2E 불일치 |
| 프로덕션 증명 | **미측정** | 원격 D1 `0029`–`0034` 적용 여부 미확인, Workers Free 10ms |
| 공개 베타 | **NO-GO** | 2026-08-07 전체 감사 + 2026-08-17 관리자 감사 |
| 수익/BM | **약 30/100** | 첫 유료 SKU는 수동 Revisit. 결제 구현 금지 |

## 지금 막힌 것 (P0)

1. 장소 제안 승인 UI가 없다. `SUBMITTED` 제안이 검수 큐에 안 들어간다. → [#164](https://github.com/taejunyun1/Tasted_it/issues/164)
2. 폐업·병합·정정 운영 화면이 제거됐다. 서버 함수는 남아 있다. → [#165](https://github.com/taejunyun1/Tasted_it/issues/165) (기본안: 탭 복원, 자동 병합 없음)
3. `/admin/place-operations`가 `place_review_work_items`(`0034`)에 의존한다. 원격 적용 여부는 모른다. → [#162](https://github.com/taejunyun1/Tasted_it/issues/162), [#166](https://github.com/taejunyun1/Tasted_it/issues/166)
4. Workers Free 10ms CPU면 관리자 로더가 1102를 낼 수 있다. 공개 홈은 가벼워서 살아 보일 수 있다.

익명 프로브(2026-08-17): 홈 `200`, `/admin` `404`, `/admin/place-operations`·`/admin/audit`는 로그인으로 `302`.

## 위키 목차

- [[변경-이력]] — 날짜별 큰 줄기. 상세는 저장소 문서를 본다.
- [[이슈-와-PR]] — 열린/닫힌 이슈, 남은 Codex 이슈, 최근 병합.
- [[잔여-작업]] — 지금 해야 할 일과 하면 안 되는 일.

## 역할

| 사람 | GitHub | 하는 일 |
| --- | --- | --- |
| TJ | `taejunyun1` | 저장소 소유, 프로덕션 Cloudflare, 배포 |
| Jay | `deximple` | 로컬 구현, 감사, 후속 이슈/PR. 이 머신 wrangler는 개인 계정이다. 프로덕션에 쓰지 않는다. |
