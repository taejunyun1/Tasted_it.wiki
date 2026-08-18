# Re:Taste (Tasted_it) 진행 현황

> 이 위키는 **진행 스냅샷**이다. 승인·배포·운영 결정의 원본은 병합된 PR과 저장소 문서다.
>
> - 승인 SSOT: 병합된 PR
> - 변경 이력 SSOT: [`docs/main-change-history.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
> - 협업 규칙: [`COWORK.md`](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [`AGENTS.md`](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

**스냅샷 시각:** 2026-08-18  
**`origin/main`:** [`81a73e8`](https://github.com/taejunyun1/Tasted_it/commit/81a73e8) (`#186` 검수 큐 이동). 라이브 동일 SHA. Worker version `5f031bd2-c34e-4191-8d1f-656fdc4d46a0`. rollback `099d8361-989b-488d-bd94-91163551bfb6`  
**저장소:** [taejunyun1/Tasted_it](https://github.com/taejunyun1/Tasted_it)

## 한 줄 상태

**검수 2단계 이동 가능.** `#184`/`#185` 닫힘. `#186` 라이브 배포 후 VERIFIED 잔여 8곳 이동·NAVER 표본 3곳 통과. Private 전환은 [#182](https://github.com/taejunyun1/Tasted_it/issues/182) 소유자 결정 대기.

## 숫자

| 항목 | 값 |
| --- | --- |
| 저장소 시작 | 2026-08-05 |
| `main` 커밋 | 184 |
| 병합된 PR | 114 |
| 열린 PR | 0 |
| 열린 이슈 | 1 ([#182](https://github.com/taejunyun1/Tasted_it/issues/182) Private 결정) |
| 닫힌 이슈 | 68 |
| 최신 병합 | [#186](https://github.com/taejunyun1/Tasted_it/pull/186) 검수 큐 VERIFIED 이동·이동 가능 필터. `81a73e8` |

## 지금 막힌 것

1. 저장소 Private 전환은 소유자 결정. → [#182](https://github.com/taejunyun1/Tasted_it/issues/182)
2. 두 번째 도시(제주 포함)를 실어내지 않는다. 전남-광주 완료 게이트 전. → [#179](https://github.com/taejunyun1/Tasted_it/pull/179)
3. 광주전남 검수 처리량·큐레이션 “이 정도면 된다” 기록이 없다. 대시보드 코드만으로는 게이트 통과가 아니다.
4. E2E 설정이 운영 D1 `database_id`를 공유한다. 도시 2 전 전용 수정. `#183` 슬라이스 1이 최우선.
5. 도시 2 전 지역별 NAVER 예산이 없다. `#163` 표본은 끝났고 전역 카운터만 있다.
6. `main`에 branch protection·ruleset이 없다. 직접 push 금지가 기술적으로 강제되지 않는다. `#182`와 함께 결정. → [#183](https://github.com/taejunyun1/Tasted_it/pull/183)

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
