# Re:Taste (Tasted_it) 진행 현황

> 이 위키는 **진행 스냅샷**이다. 승인·배포·운영 결정의 원본은 병합된 PR과 저장소 문서다.
>
> - 승인 SSOT: 병합된 PR
> - 변경 이력 SSOT: [`docs/main-change-history.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
> - 협업 규칙: [`COWORK.md`](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [`AGENTS.md`](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

**스냅샷 시각:** 2026-08-18  
**`origin/main`:** [`3af4b46`](https://github.com/taejunyun1/Tasted_it/commit/3af4b46d0769908fa4b092747f54c15db7d032ad) (`#183` 고도화 순서·Private 판정). 라이브 SHA [`7a10dd0`](https://github.com/taejunyun1/Tasted_it/commit/7a10dd054f17ba9b3272f36bb52cf4f26edcaa41)  
**저장소:** [taejunyun1/Tasted_it](https://github.com/taejunyun1/Tasted_it)

## 한 줄 상태

**P0 해제:** 로그인 검수 GET 200. #184 닫음. 큐 막힘은 [#185](https://github.com/taejunyun1/Tasted_it/issues/185) / [PR #186](https://github.com/taejunyun1/Tasted_it/pull/186). 지역 상수 모듈(`#180`)·`7a10dd0` 배포는 유지. Private 전환은 [#182](https://github.com/taejunyun1/Tasted_it/issues/182) 소유자 결정 대기.

## 숫자

| 항목 | 값 |
| --- | --- |
| 저장소 시작 | 2026-08-05 |
| `main` 커밋 | 183 |
| 병합된 PR | 113 |
| 열린 PR | 0 |
| 열린 이슈 | 2 ([#184](https://github.com/taejunyun1/Tasted_it/issues/184) P0 검수 503, [#182](https://github.com/taejunyun1/Tasted_it/issues/182) Private 결정) |
| 닫힌 이슈 | 66 |
| 최신 병합 | [#183](https://github.com/taejunyun1/Tasted_it/pull/183) 고도화 순서 `GO` + Private 판정. `3af4b46` |

## 지금 막힌 것 (P0)

1. **라이브 검수 `/admin/place-operations` 503.** GET 로더가 Free 10ms에서 `exceededCpu`. `#166`의 `usage_model=standard`는 계정 Paid가 아님. → [#184](https://github.com/taejunyun1/Tasted_it/issues/184)
2. 두 번째 도시(제주 포함)를 실어내지 않는다. 전남-광주 완료 게이트 전. → [#179](https://github.com/taejunyun1/Tasted_it/pull/179)
3. 광주전남 검수 처리량·큐레이션 “이 정도면 된다” 기록이 없다. 대시보드 코드만으로는 게이트 통과가 아니다.
4. E2E 설정이 운영 D1 `database_id`를 공유한다. 도시 2 전 전용 수정. `#179`에서는 고치지 않음. `#183` 슬라이스 1이 최우선.
5. 도시 2 전 지역별 NAVER 예산이 없다. `#163` 표본은 끝났고 전역 카운터만 있다.
6. `main`에 branch protection·ruleset이 없다. 직접 push 금지가 기술적으로 강제되지 않는다. `#182`와 함께 결정. → [#183](https://github.com/taejunyun1/Tasted_it/pull/183)

`#178` 상수 모듈은 `#180`/`7a10dd0`로 닫힘. 2026-08-17 배포: version `099d8361-989b-488d-bd94-91163551bfb6`.

오딧 ADM-IA-01/02를 아직 UI 부재로 보지 않는다. `#164`/`#165`는 닫혔다.

## 위키 목차

- [[변경-이력]] — 날짜별 큰 줄기. 상세는 저장소 문서를 본다.
- [[이슈-와-PR]] — 열린/닫힌 이슈, 최근 병합.
- [[잔여-작업]] — 지금 해야 할 일과 하면 안 되는 일.

## 역할

| 사람 | GitHub | 하는 일 |
| --- | --- | --- |
| TJ | `taejunyun1` | 저장소 소유, 운영 Cloudflare, 배포 |
| Jay | `deximple` | 로컬 구현, 문서, 후속 이슈/PR |
