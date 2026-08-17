# Re:Taste (Tasted_it) 진행 현황

> 이 위키는 **진행 스냅샷**이다. 승인·배포·운영 결정의 원본은 병합된 PR과 저장소 문서다.
>
> - 승인 SSOT: 병합된 PR
> - 변경 이력 SSOT: [`docs/main-change-history.md`](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
> - 협업 규칙: [`COWORK.md`](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [`AGENTS.md`](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

**스냅샷 시각:** 2026-08-17  
**`origin/main`:** [`00dd40d`](https://github.com/taejunyun1/Tasted_it/commit/00dd40d416691c9f5873b1c9670f9f4d37c327ba) (`#179` 지역 팩 제약)  
**저장소:** [taejunyun1/Tasted_it](https://github.com/taejunyun1/Tasted_it)

## 한 줄 상태

전남-광주가 끝나기 전 공개·운영 시장은 광주전남만. 이후 도시는 같은 Worker·D1의 region pack으로만 추가한다. 제안/재검증 UI는 `#173`/`#175`로 복구됐다. 두 번째 도시와 공개 베타는 아직 게이트 전이다.

## 숫자

| 항목 | 값 |
| --- | --- |
| 저장소 시작 | 2026-08-05 |
| `main` 커밋 | 180 |
| 병합된 PR | 110 |
| 열린 PR | 0 |
| 열린 이슈 | 1 (`#178`) |
| 닫힌 이슈 | 65 |
| 최신 제약 | [#179](https://github.com/taejunyun1/Tasted_it/pull/179) `GO`(제약, 도시 추가 아님) |

## 지금 막힌 것 (P0)

1. 두 번째 도시(제주 포함)를 실어내지 않는다. 전남-광주 완료 게이트 전. → [#179](https://github.com/taejunyun1/Tasted_it/pull/179)
2. 광주전남 검수 처리량·큐레이션 “이 정도면 된다” 기록이 없다. 대시보드 코드만으로는 게이트 통과가 아니다.
3. E2E 설정이 운영 D1 `database_id`를 공유한다. 도시 2 전 전용 수정. `#179`에서는 고치지 않음.
4. 도시 2 전 지역별 NAVER 예산이 없다. `#163` 표본은 끝났고 전역 카운터만 있다.

허용된 선행: 지역 상수 모듈 정리, 론칭은 광주전남. → [#178](https://github.com/taejunyun1/Tasted_it/issues/178)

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
