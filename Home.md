- 2026-12-21: #817(왕복 병렬화)+#818(batch) 병합 배포 — `/places` recommendations 885→442ms(50% 절감). 읽기 복제 실험·cron cpu·로더 계측 포함 오늘 PR 4건 전량 병합, 오픈 0건, 스냅샷 `5c8bdc01`.
- 2026-12-21: 읽기 복제 실험 완결 + 지연 해부 완료. 복제는 정상 서빙 확인됐으나 primary 근접으로 무의미(유지·무해) — `/places` 지연의 범인은 추천 브랜치 페이로드(500행 풀컬럼)로 확정, 2단계 수화 설계 기록. PR #815(cron cpu)·#816(로더 계측) 병합 배포, 스냅샷 `08ac608d`, RSI ok.
- 2026-12-21: [PR #814](https://github.com/taejunyun1/Tasted_it/pull/814) 병합·배포(`0923ddbd`) — D1 읽기 복제 활성화 완결(계정 auto + 플래그 on). T+0 세션 경로 안정·레플리카 프로비저닝 대기, 시간차 측정으로 채택 판정 예정. 스냅샷 `9fae658e`, 오픈 PR 0건, P0 막힘 0건.
- 2026-12-21: [PR #803](https://github.com/taejunyun1/Tasted_it/pull/803) 병합·배포 완료(`ea8e4716`) — 업체 카드 이미지 음식 주체 중앙정렬. 1,561건 오프라인 Vision 분석 → 328건 object-position 정적 데이터 + object-fit 무력화 잠복 CSS 결함 수정. 라이브 검증 완료.
- 2026-12-21: 분해 행진 완결 — PR #777–#802 전량 병합·배포(버전 `ce1d0598`, 라이브 3경로 200). 장황 함수 20+건을 단계 함수·훅·전략으로 분해(오케스트레이터화), 범용명 8건 개명, 불변식 why 주석 2건. 컴포넌트 70줄 초과 0건, 80줄+ 잔여는 응집 코어로 처분 기록. 전 PR 토큰 verbatim·통합 178파일/1009·단위 238파일 검증.
- 2026-12-20: [PR #775](https://github.com/taejunyun1/Tasted_it/pull/775)·[#776](https://github.com/taejunyun1/Tasted_it/pull/776) 병합·#775 배포 완료(`ef44bc6c` 100%, 사후 오류 0) — 죽은 CSS 222규칙 제거(−22.3 kB), 개발 체인 보안 갱신(pnpm audit 42→2). 최종 측정 스코어보드: designsrc measure 4경로×3폭 **fail 0**, warn은 폰트 스왑 CLS 1건(백로그)뿐.
- 2026-12-20: [PR #773](https://github.com/taejunyun1/Tasted_it/pull/773)·[#774](https://github.com/taejunyun1/Tasted_it/pull/774) 병합·배포 완료(`4990a0dc` 100%) — side-tab stripe를 rank 칩 반전으로 대체(anti-slop 해소), /courses 모바일 필터 시트 모달 inert·sticky occlusion·터치 타겟 정비로 measure fail 29→0·warn 0. designsrc 측정 인벤토리 전량 처분(잔여는 CLS 폰트 스왑 warn급 백로그와 review급 정당 항목).
- 2026-12-20: [PR #770](https://github.com/taejunyun1/Tasted_it/pull/770)·[#771](https://github.com/taejunyun1/Tasted_it/pull/771)·[#772](https://github.com/taejunyun1/Tasted_it/pull/772) 병합·배포 완료(`dc6c7019` 100%, 사후 오류 0) — 인터랙션 피드백 전면 정비(press brightness 체계·underline 계단 복구·포커스 링 대비 7.14:1), 터치 타겟 44px를 1024px 폭까지 확장, og:image 공유 카드. designsrc measure 데스크톱 4경로 fail/warn 0, target-size-touch 잔여 0.
- 2026-12-20: [PR #769](https://github.com/taejunyun1/Tasted_it/pull/769) 병합 `f2b56bff`, production 배포·실측 완료 — 공개 visibility 조건 사전계산 플래그화. SQL rows_read 95.9% 절감(218,020→8,956), /places·/courses·추천 warm 응답 39-42% 단축. 백필 정합성 0 불일치, 공개 장소 수 2,739 동일.
- 2026-12-20: [PR #768](https://github.com/taejunyun1/Tasted_it/pull/768) 병합 `32fbeeaf`, production 배포·라이브 검증 완료 — TEMP 베타 소유 장소의 추천·상세·사진 유입 전면 차단. 추천 후보·코스·카테고리 지도·`/places/<temp-slug>` 직접 접근·`/temp-photos` 무인증 서빙 모두 차단(라이브: TEMP 상세·사진 404, 추천 응답 temp100 부재, 정규 경로 200). 정규 재사용 장소는 공개 유지, loopback 내부 검수 레인 보존.
- 2026-12-20: [PR #767](https://github.com/taejunyun1/Tasted_it/pull/767) 병합 `0b9098ed`, production 배포·라이브 실측 완료 — 공개 client metadata chunk 884 kB→19.7 kB(라이브 gzip 6.7 kB), 장소 카드 registry 조회 indexed lookup. 다음 성능 대상은 추천 쿼리의 공개 음식점 visibility 조건(실측: 쿼리 비용의 지배 요인, 장소당 ~88행 json_each 스캔).
- 2026-12-11: 출시 하드ening + 인증 독립 완결. [PR #762](https://github.com/taejunyun1/Tasted_it/pull/762) 병합 `babf2537` — 지도 인증 실패 시 에러 타일 대신 깨끗한 폴백·재시도. [PR #763](https://github.com/taejunyun1/Tasted_it/pull/763)·[#764](https://github.com/taejunyun1/Tasted_it/pull/764) 병합 — TEMP 베타 100곳 공개 조회 제외·안내 문구 제거·QA 모드 프로덕션 비활성화(검수 레인 `?temp=1`은 내부 보존). 디자인 #758–#761 — 모션 duration 토큰 완결·터치 타깃 44px·hover 피드백 전면 확산. 인프라: 본인 명의 NCP Maps 애플리케이션 신규 등록으로 retaste.dev 지도 개통(tj 의존 해소), Google OAuth 신규 클라이언트+동의 화면 프로덕션 게시, 네이버 로그인 신규 애플리케이션 등록·이메일 권한 설정·양쪽 OAuth 전체 흐름 라이브 검증 완료. 네이버 로그인 사전 검수 제출 완료(승인 대기, 수 영업일).
- 2026-12-10: [PR #757](https://github.com/taejunyun1/Tasted_it/pull/757) 병합 `4e835c2c`, production 배포 — retaste.dev 커스텀 도메인 개통. canonical·sitemap·robots 정상. P0 막힘 1건: 네이버 지도 ncpKeyId 도메인 미등록으로 새 도메인의 지도 타일 인증 실패 — NCP 콘솔 서비스 URL 등록 필요(운영자 액션). workers.dev는 영향 없이 정상.
- 2026-12-10: 00:47 UTC 정기 RSI self-check — production `9861a6a6`(#756 포함) `ok=true`, 실패 0, 표준 6경로 통과(wrangler tail 읽기 전용 관찰).
- 2026-12-10: [PR #756](https://github.com/taejunyun1/Tasted_it/pull/756) 병합 `6cb8ff7`, production `9861a6a6` — 리뷰어·어드민·공용 잔여 간격 185개 무변화 치환으로 간격 무변화 치환 전체 완료(기준선 1,304→955, 이주 영역 = 전체 선택자). 로컬 82캡처·라이브 공용 18쌍 차이 0. RSI 00:47 UTC 관찰 예정.
- 2026-12-10: 18:47 UTC 정기 RSI self-check — production `ffd7a834`(#753·#754·#755 포함) `ok=true`, 실패 0, 표준 6경로 통과(wrangler tail 읽기 전용 관찰).
- 2026-12-10: [PR #755](https://github.com/taejunyun1/Tasted_it/pull/755) 병합 `d0e0fbd`, production `ffd7a834` — 코스·회원 간격 82개를 값이 같은 토큰으로 무변화 치환(기준선 1,222→1,140). 로컬 16캡처·라이브 12상태 194쌍 계산값 차이 0. RSI 18:47 UTC 관찰 중.
- 2026-12-10: [PR #754](https://github.com/taejunyun1/Tasted_it/pull/754) 병합 `878378c`, production `ffe5e399` — 장소 목록·상세 간격 35개를 값이 같은 토큰으로 무변화 치환(기준선 1,257→1,222). 로컬 18캡처·라이브 14상태 114쌍 계산값 차이 0.
- 2026-12-10: [PR #753](https://github.com/taejunyun1/Tasted_it/pull/753) 병합 `61e36c4`, production `f3a6e673` — 헤더·홈·지도·시트 간격 47개를 값이 같은 토큰으로 무변화 치환, 간격·radius px 래칫 린트(1,304→1,257). 로컬 24캡처·라이브 24상태 250쌍 계산값 차이 0. RSI 18:47 UTC 관찰 예정.
- 2026-12-09: [PR #752](https://github.com/taejunyun1/Tasted_it/pull/752) 병합 `28edc7b`, production 배포 — 홈 지도 재검증 실패 시 스테일 데이터 잠금 해제 핫픽스. 실패 배너는 유지하되 추천 장소 선택은 항상 가능. 재검증 실패의 근본 트리거는 미확인(일시적 장애 추정) — 재현되면 추가 조사 필요.
- 2026-12-09: [PR #751](https://github.com/taejunyun1/Tasted_it/pull/751) 병합 `dc25774`, production `be3cd074` — 해시 `/assets/*`에 1년 immutable 캐시. 재방문 시 자산 33건 전송 0(이전 매번 재검증). 디자인 시스템 백로그 남은 것: 스코프 팔레트 통합, 간격·radius 치환, audit warn.
- 2026-12-09: 12:47 UTC 정기 RSI self-check — production `2b8c3e5b`(#747·#749·#750 포함) `ok=true`, 실패 0, 표준 6경로 통과(wrangler tail 읽기 전용 관찰).
- 2026-12-09: [PR #750](https://github.com/taejunyun1/Tasted_it/pull/750) 병합 `9cbb849`, production `2b8c3e5b` — 검색 placeholder 대비 AA(4.65–5.14:1). designsrc audit 바닥 fail 206→0 달성(#747–#750). 남은 것은 warn(터치 44px·hover 피드백 등)과 `/assets/*` 캐시.
- 2026-12-09: [PR #749](https://github.com/taejunyun1/Tasted_it/pull/749) 병합 `fa62b97`, production `fd2986a5` — 서체 셀프호스트(SUIT·IBM Plex Mono). SUIT를 받던 jsdelivr `gh/sunn-us/SUIT` 저장소가 제3자 재등록(repojacking)이라 공급망 위험을 제거. 라이브 외부 서체 요청 0, 화면 변화 0. 다음 P1: 검색 placeholder 대비.
- 2026-12-09: [PR #748](https://github.com/taejunyun1/Tasted_it/pull/748) 병합 `b1e31b5` — 디자인 토큰 밖 색 리터럴 래칫 린트(기존 662건 동결·감소만 허용). 런타임 변경 없어 배포 없음. designsrc audit 첫 실측: 바닥 fail의 93%가 서체 외부 CDN(P1), 다음은 검색 placeholder 대비.
- 2026-12-09: 디자인 토큰 SSOT 확정 — [PR #747](https://github.com/taejunyun1/Tasted_it/pull/747) 병합 `130e1c3`, production `9d508efe`. 레거시 색 토큰을 시맨틱 alias로 전환, 라이브 토큰 값 불변·선택 핀 글로우만 accent로 통합. 다음: 색 리터럴 래칫 린트 PR, 서체 외부 CDN 셀프호스트(P1).
- 2026-12-07: PR #654에서 Kakao category visual recovery와 월 3,000회 상한 조정을 심사 중이다. exact/branch만 자동 매칭하고 containment는 검토 후보로만 남긴다. GENERAL ROAD sync는 page 330 이후 upstream 장애로 단일 runner backoff 중이다.
- 2026-12-07: PR #641 `b9aaed6` 배포로 공개 snapshot cap와 법정동 `가` 판정을 수정했다. 공공데이터 첫 1,002건 cohort 공개·검증을 완료했고, 원래 승인 manifest의 잔여 449건은 두 번째 직렬 runner가 진행 중이다. LOTNO sync는 완료, ROAD는 page 122까지 복구 후 upstream backoff 중이다.
- 2026-12-07: B17 유효 smoke 1건 성공. NAVER quota row와 provider attempt가 원자적으로 기록됐고 CREATE/LINK 검수를 요청당 5건 순차 실행 중이다. 공공데이터 fresh publication은 오류 0으로 계속 진행 중이며, interrupted LOTNO 복구 PR #640 CI 대기.
- 2026-12-06: production `f5462337` 기준 on-demand RSI를 새 token으로 깨끗하게 재검증했다. HTTP 200, `ok=true`, 표준 6경로 모두 통과. 공개 경로와 대표 장소 상세도 200이다.
- 2026-12-06: PR #638 병합 `a2ccd84`, production `fab13a9f`. exhausted sync의 진행 위치 보존 재개가 가능해졌고, `REST_CAFE/LOTNO_ADDR` catch-up runner를 backoff 이후 재개했다.
- 2026-12-06: PR #636 병합 `8e4e3fc`로 B17 bounded cutover를 승인하고 production 실행 완료. anchor는 `ready_after_utc_day=2026-12-07`, RUNNING 0·잔존 trigger 0·감사 1건. PR #637 병합 `49577d5`와 production `61ebb770` 배포로 exhausted public sync restart 경로 추가. 공공데이터 LOTNO는 page 240 근처에서 upstream 522로 안전 중단, backoff 후 재개 필요.
- 2026-12-06: PR #635 병합 `9c3fc81`, production `a44d90f8`. 공공데이터 controlled catch-up smoke 성공: REST_CAFE/LOTNO 100행 읽고 7건 신규·93건 갱신, backlog는 계속 진행 필요.
- 2026-12-06: Issue #634 공공데이터 backlog controlled catch-up PR #635 진행 중. 인증 endpoint·직렬 batch·5xx backoff·실패 중단을 구현하고 CI 대기.
- 2026-12-06: production `5479fbcb` 기준 on-demand RSI 통과(`ok=true`, 6/6 경로). `RSI_CHECK_TOKEN`은 값 비공개로 설정했고, `/places`·법적 문서·Instagram embed·`빵빵식육식당` 상세 라이브 확인 완료.
# Re:Taste (Tasted_it) 진행 현황

2026-12-06 · 공공데이터 공개 실행 진행 중. PR #639 `d431d5c`; 초기 45건 공개 후 fresh-evidence subset 1,002건을 직렬 실행한다. LOTNO는 page 280에서 upstream 522 backoff, B17은 UTC 12-07 smoke 대기.

2026-12-06 · duplicate 판정 9건 production 실행 완료. PR #628 `4265e48`·#629 `7dfec7c`, MERGE 7·LINK 2 모두 감사 완료. 배포 빌드 누락을 발견해 재빌드 후 production `d4a5586b`; residual Instagram embed도 라이브 확인. 남은 P0는 신규 duplicate 4건·빵빵식육식당, 공공데이터 backlog, B17 quota다.

2026-12-06 · CREATE exact-evidence 241건 공개와 PR #626 Instagram embed 반영 완료. production `4971aec9`, 대표 상세 보광옥 200과 exact Instagram embed·CSP 확인. 현재 P0는 duplicate 실행 PR #628, 공공데이터 backlog, B17 quota다.


2026-12-06 · CREATE exact-evidence 241건 최종 공개 실행 중. PR #625 병합 `920875f`, production `42cda9c5`, canary 1건 공개·라이브 200 확인. 남은 P0는 잔여 공개 완료 검증, duplicate 판단, B17 quota, 공공데이터 backlog다.

2026-12-06 · LINK strict 486건 처리 완료. 공개 482·중복 2·제외 2, production `75ef2311`, 공개 장소 984곳. LINK Instagram embed도 라이브 확인. 남은 P0는 공공데이터 재개, 중복/잔여 검수, B17 quota, RSI 다음 회차다.

2026-12-06 · LINK 순차 공개 실행 중. canary 25건 검증 후 450건을 단일 runner로 처리한다. #616은 공개 완료분 Instagram embed 연결 준비다.

2026-12-06 · production `152ed90b`. 공개 장소 502곳, CREATE 공개 241곳의 Instagram embed 반영. 대표 상세 200과 CSP 확인. 남은 P0는 LINK/잔여 CREATE 검수, B17 quota, 중복 판단, 공공데이터 재개 확인이다.

2026-12-06 · CREATE 대체 증거 공개 실행 완료. 248건 중 241건 공개, 중복 검토 7건 비공개 유지. `/`·`/places`·법적 경로·대표 상세 200 확인. 남은 P0는 LINK 506건, 잔여 CREATE, B17 quota, 중복 판단이다.


2026-12-06 · 정식 오픈 후보 배치 반영. PR #603 법적 문안·내부 검수 경로 `bdd353e`, PR #605 FINAL_APPROVAL 공개 승인 `0ba97c7`; intake 공개 83건 완료. NAVER 대량 검수는 B17 quota cutover HOLD.

2026-12-05 · Instagram 장소 반입 실행 완료. 비공개 배치 16개 4,807행 `READY`, LINK 590건, CREATE 668건, 신규 공개 0건. 라이브 홈 200과 새 초안 상세 404 확인. [#598](https://github.com/taejunyun1/Tasted_it/pull/598)
2026-11-29 · 신청 전용 Worker `00f53349` 100%. 11월 27일 21:47 KST 정기 점검 6/6과 같은 실행의 D1 감사 확인. A·B 안내 메일 각 한 건 발송 및 보낸편지함 확인. [#595](https://github.com/taejunyun1/Tasted_it/pull/595)

2026-11-27 19:26 KST · [#563](https://github.com/taejunyun1/Tasted_it/pull/563) 신청 전용 버전 `00f53349` 단독 100%. 비로그인 확인 10건 통과. 새 버전의 정기 점검과 A·B 실제 신청·실증이 남았다. [#594](https://github.com/taejunyun1/Tasted_it/pull/594) `35885a9` 병합.

2026-11-27 · [#593](https://github.com/taejunyun1/Tasted_it/pull/593) `ace397d` 병합. 직접인증 실증 뒤 운영 후보에 #592 관리자 회수를 포함했다. 정기 점검·실증 확인 대기.

2026-11-27 · [#592](https://github.com/taejunyun1/Tasted_it/pull/592) `2b2e828` 병합. 추천 제외 때 미리보기 제한을 유지하며 직접인증 사진 관리자 회수 경로를 보완했다. 운영 반영 대기.

2026-11-27 · [#591](https://github.com/taejunyun1/Tasted_it/pull/591) `c0b0d48` 병합. #590 외부 원문 배치의 실증 후 후보를 고정했다. 현재 단계는 정기 점검 및 실증 확인 대기다.

2026-11-27 · [#590](https://github.com/taejunyun1/Tasted_it/pull/590) `1bccb6e` 병합. 외부 원문의 버튼과 출처를 장소 제목 아래 한 열에 배치했다. 운영 반영은 기존 실증 뒤 전환 단계에서 진행한다.

2026-11-27 · [#589](https://github.com/taejunyun1/Tasted_it/pull/589) 두 최신 미디어 후보를 필수 CI 4/4로 `7259806`에 병합했다. 상세 후보 68곳·원문 링크만 7곳·보류 3곳.

2026-11-27 · [#588](https://github.com/taejunyun1/Tasted_it/pull/588) 원본 영상 두 곳과 출처를 확인하고 CI 4/4로 `3823308`에 병합했다. 일반 78곳 소스 후보는 상세 표시 68곳·원문 링크 7곳·보류 3곳.

2026-11-27 · [#587](https://github.com/taejunyun1/Tasted_it/pull/587) 후속 미디어 후보를 CI 4/4로 `b1067ab`에 병합했다. #583 미실행·기존 사진 및 A·B 실증 결과 확인 뒤 한 후보를 사용한다.

2026-11-27 · [#586](https://github.com/taejunyun1/Tasted_it/pull/586) 원본 영상 네 곳을 CI 4/4로 `074fa0b`에 병합했다. 일반 78곳 후보 상세 표시 66곳·원문 링크 9곳·보류 3곳. 운영 TEMP 카드 100곳의 이미지 경로를 확인했다. [#585](https://github.com/taejunyun1/Tasted_it/pull/585) 사진 실행 범위 병합 `b931ad8`.

2026-11-27 · [#556](https://github.com/taejunyun1/Tasted_it/pull/556) 운영 `91e96d22` 단독 100%. 이전 정기 점검 6/6과 D1 감사, 장부 59개, 익명 확인 12개와 페이지 이동 4개를 검증했다. Instagram 실제 표시 38곳과 모바일 상세 1곳을 확인했다. 첫 원본 관리자 승인과 09:47 KST 점검 대기. [#584](https://github.com/taejunyun1/Tasted_it/pull/584) SSOT `dd4e982`.

2026-11-27 · [#583](https://github.com/taejunyun1/Tasted_it/pull/583)에서 실증 뒤의 미디어 전환 후보와 접수 상태별 복구를 고정했다. 두 설정의 모의 업로드와 격리 A·B/접수 종료 검증을 통과했다. 필수 CI 4/4로 `a1c7052`에 병합했다. 운영 선행 증거 대기.

2026-11-27 · [#582](https://github.com/taejunyun1/Tasted_it/pull/582)에서 광양 업주 Threads 사진과 세 곳의 네이버 사진 원문을 확인했다. 일반 78곳의 상세 표시 후보 62곳, 링크만 13곳, 연결 보류 3곳. 필수 CI 4/4로 `ff23db2`에 병합했다. 정기 운영 검증 대기.

2026-11-27 · [#581](https://github.com/taejunyun1/Tasted_it/pull/581)에서 실키밀키·자매통닭&호프 사진 원문을 연결했다. 일반 공개 78곳 중 상세 표시 후보 61곳, 링크만 10곳, 원본 미확정 7곳이다. 필수 CI 4/4로 `7ed288e`에 병합했다. 03:47 KST 정기 운영 검증 대기.

2026-11-27 · [#580](https://github.com/taejunyun1/Tasted_it/pull/580)에서 사거리통골뱅이·오비수산 영상 재생과 반달곰식당 사진 원문을 검증했다. 일반 공개 78곳 중 상세 표시 후보 61곳, 링크만 8곳, 원본 미확정 9곳이다. 필수 CI 4/4로 `ad134bf`에 병합했다. 정기 운영 검증 대기.

2026-11-27 · [#579](https://github.com/taejunyun1/Tasted_it/pull/579)에서 원본 영상 2곳 실제 재생과 네이버 클립 4곳의 출처 링크를 확인했다. 일반 공개 78곳 중 상세 표시 후보 59곳, 링크만 9곳, 원본 미확정 10곳이다. 필수 CI 4/4로 `ede6071`에 병합했다. 정기 운영 검증 대기.

2026-11-27 · [#578](https://github.com/taejunyun1/Tasted_it/pull/578)에 영상 5곳 재생 및 최신 호환본의 합성 A·B 방문·사진 승인 증거를 기록했다. 필수 CI 4/4로 `d08613f`에 병합했다. 운영 반영은 정기 검증과 후속 승인 순서를 따른다.

2026-11-27 · [#577](https://github.com/taejunyun1/Tasted_it/pull/577)의 영상 3곳과 업체 소식 원문 1곳을 데스크톱·320px에서 확인했다. 필수 CI 4/4로 `239c247`에 병합했다. 운영 적용은 정기 검증과 후속 승인 순서에 따른다.

2026-11-27 · [#576](https://github.com/taejunyun1/Tasted_it/pull/576)에서 영상 3곳과 사진 원문 6곳을 데스크톱·320px에서 검증했다. 미확인 후보 32곳의 Facebook·TikTok 정확 일치는 0건이다. 필수 CI 4/4로 `8740428`에 병합했다. 운영 적용은 대기다.

2026-11-27 · [#575](https://github.com/taejunyun1/Tasted_it/pull/575)의 서성식당 해남군 원본 영상 재생·출처·상세 재진입을 검증했다. 필수 CI 4/4를 통과해 `5e1b5a5`로 병합했다. 운영 적용은 대기다.

2026-11-27 · [#574](https://github.com/taejunyun1/Tasted_it/pull/574)의 공식 Instagram 영상 두 건의 실제 재생과 사이트 링크를 검증했다. 필수 CI 4/4를 통과해 `78e0fa0`로 병합했다. 운영 적용은 대기다.

2026-11-27 · [#573](https://github.com/taejunyun1/Tasted_it/pull/573)의 업체 사진 원문 3곳과 옛날두부 실제 Threads 사진을 데스크톱·320px에서 확인했다. 필수 CI 4/4를 통과해 `410771b`로 병합했다. 운영 적용은 대기다.

2026-11-27 · [#572](https://github.com/taejunyun1/Tasted_it/pull/572) `0de6ee8`을 필수 CI 4/4로 병합했다. 직접인증 사진 촬영일 안내와 320px 입력을 검증했다. 운영 적용은 대기다.

2026-11-27 · [#571](https://github.com/taejunyun1/Tasted_it/pull/571)의 후속 사진 출처 호환 빌드를 합성 59개 장부와 데스크톱·모바일로 검증했다. 필수 CI 4/4를 통과해 `04c0c7d`로 병합했다. 운영 적용은 대기다.

2026-11-27 · [#570](https://github.com/taejunyun1/Tasted_it/pull/570)에서 공개 장소 7곳의 사진 게시자와 출처 링크를 데스크톱·모바일로 확인했다. 필수 CI 4/4를 통과해 `fcc0552`로 병합했다. 운영 적용은 대기다.

2026-11-27 · [#569](https://github.com/taejunyun1/Tasted_it/pull/569)에서 장소 사진 **출처** 단일 링크와 사진 실패 안내를 로컬 데스크톱·모바일로 검증했다. 필수 CI 4/4를 통과해 `5fe8cb7`로 병합했다. 운영 적용은 대기다.

2026-11-26 · #533 접수 종료 1단계는 21:55 KST부터 `d0b63f00` 100%다. 0065·장부 57개와 공식 사진 30곳을 검증했다. 새 버전의 11월 27일 03:47 KST 정기 점검이 남았다. [#564](https://github.com/taejunyun1/Tasted_it/pull/564) `6eff767`.

2026-11-26 · [#568](https://github.com/taejunyun1/Tasted_it/pull/568) `c939c70` 병합. 골든픽과 직접인증 최종 A·B 번들 및 한 번의 전환 범위를 고정했다. 선행 정기 점검과 실제 참여 증거가 남았다.

2026-11-26 · [#567](https://github.com/taejunyun1/Tasted_it/pull/567) `6b95ce0` 병합. 골든픽 호환 빌드의 모바일 동작과 A·B 설정을 검증했다. 운영은 대기다.

2026-11-26 · [#566](https://github.com/taejunyun1/Tasted_it/pull/566) `b64da40` 병합. 골든픽 키보드 초점과 상세 복귀를 검증했다. 후속 운영 적용은 대기다.

2026-11-26 · [#563](https://github.com/taejunyun1/Tasted_it/pull/563) `f46fce1`에 직접인증 A·B 후보를 병합했다. 운영 주소·두 예약 작업·미리보기 차단을 검증했고 #533의 21:47 KST 정기 점검을 기다린다.

2026-11-26 · [#562](https://github.com/taejunyun1/Tasted_it/pull/562) `8da68cf`에 직접인증 장소 선택 안내를 병합했다. #533의 객체 목록 확인 경로를 검증했다.

2026-11-26 · [#561](https://github.com/taejunyun1/Tasted_it/pull/561) `45fd925`에 공개 프로필 직접인증 사진을 포함한 A·B 전환 산출물을 병합했다. #533의 21:47 KST 정기 점검을 기다린다.

2026-11-26 · [#560](https://github.com/taejunyun1/Tasted_it/pull/560) `3afc225`에 공개 작성자 프로필의 직접인증 방문 사진을 병합했다. #533 운영 전환은 예약 점검 대기다.

2026-11-26 · [#559](https://github.com/taejunyun1/Tasted_it/pull/559) `8605b4d`에 Re:Taste 자체 방문 콘텐츠의 직접인증 표기와 A·B 운영 접수 순서를 병합했다. 운영 전환은 선행 정기 점검 대기다.

2026-11-26 · [#558](https://github.com/taejunyun1/Tasted_it/pull/558) `e28b95d`에서 검증한 원본 세 장의 운영 반입 범위를 병합했다. #556의 정확한 운영 버전·정기 점검과 첫 사진 공개가 선행한다.

2026-11-26 · [#557](https://github.com/taejunyun1/Tasted_it/pull/557) `e021071`에서 직접인증 신청 결과·재신청과 동시 제출 보호를 병합했다. 일반 장소 원본 3장은 격리 검증을 마쳤다. #533 운영 전환은 예약 점검 대기다.

2026-11-26 · 직접인증 표기·인증 복귀·일반 장소 원본 한 장의 통합 전환안 [#556](https://github.com/taejunyun1/Tasted_it/pull/556)을 필수 CI 4/4로 `6e1b2d0`에 병합했다. 운영 전환은 #533 정기 점검 이후다.

2026-11-26 · 직접인증 접수 종료 운영안 [#552](https://github.com/taejunyun1/Tasted_it/pull/552)을 병합했다. 인증 복귀 [#553](https://github.com/taejunyun1/Tasted_it/pull/553)와 사진 원본·출처 [#554](https://github.com/taejunyun1/Tasted_it/pull/554)도 필수 CI 각 4/4 후 병합했다. 운영 1단계·실제 반입은 대기다.

2026-11-26 · 자체 방문 콘텐츠와 관리자 검수를 **직접인증**으로 통일했다. 접수 후보 검증 [#549](https://github.com/taejunyun1/Tasted_it/pull/549)과 관리자 표기 [#551](https://github.com/taejunyun1/Tasted_it/pull/551)를 필수 CI 각 4/4 후 병합했다. 운영 적용은 대기다.

2026-11-26 · [#547](https://github.com/taejunyun1/Tasted_it/pull/547)를 필수 CI 4/4 통과 후 `4f1a3ad`에 병합했다. TEMP 목록·지도 조건 보존과 모바일 장애 안내를 격리 확인했다. 운영 적용은 대기다.

2026-11-26 · 장소 확인일·기록된 영업시간과 미확인 안내, 일반·TEMP 지도 표기를 후속 호환 후보에 연결했다. main `3b97584` 병합, 운영 적용 대기. [#546](https://github.com/taejunyun1/Tasted_it/pull/546)

2026-11-26 · 자체 방문은 **직접인증**으로 표시한다. 사진 게시와 별개로 승인된 작성자를 데스크톱 장소와 모바일 시트에 표시한다. main `0dbbfd0` 병합, 운영 적용 대기. [#545](https://github.com/taejunyun1/Tasted_it/pull/545)

2026-11-26 · 일반 장소 사진의 관리자 검수와 데스크톱·모바일 원문 링크를 후속 호환 빌드에 연결했다. 합성 59개 장부에서 승인·사진·회수를 확인했다. `0459ae3` 병합, 운영 적용 대기. [#544](https://github.com/taejunyun1/Tasted_it/pull/544)

2026-11-26 · 방문 리뷰의 장소 검색과 상세주소를 실증 호환 빌드에 연결하고, 신청 화면에 직접인증 소개 정보의 공개 범위를 표시했다. 현재 소스 `a18173e`. 운영 적용은 대기다. [#543](https://github.com/taejunyun1/Tasted_it/pull/543)

2026-11-26 · A·B 운영 1단계의 고정 빌드와 운영 장부·원장·좌석을 대조했다. 저장 로그 접근이 제한되어 정확한 Worker 버전을 제공하는 실시간 로그 경로를 확인했다. 21:47 KST 예약 실행 대기다. [#511 사전점검](https://github.com/taejunyun1/Tasted_it/issues/511#issuecomment-7187468433)

2026-11-26 · 직접인증 실증의 접수 종료·A만·A와 B 설정을 준비하고 main에 병합했다. 격리 환경에서 접수 범위와 종료 뒤 기존 승인 사진 조회를 확인했다. 운영 TEMP 사진 100장의 실제 디코딩도 확인했다. [#542](https://github.com/taejunyun1/Tasted_it/pull/542)

2026-11-26 · 자체 방문 콘텐츠와 공개 작성자의 명칭을 **직접인증**으로 정했다. 데스크톱과 모바일에서 제목·사진 출처·프로필을 확인해 main `1275d4e`에 병합했다. 운영 적용은 대기다. [#541](https://github.com/taejunyun1/Tasted_it/pull/541)

2026-11-26 · main `332da03`에서 홈·목록·분류 지도 모바일 상세에 바로 평가·저장하는 경로를 병합했다. 합성 A·B의 첫 리뷰·사진 공개·철회도 통합 빌드에서 확인했다. 일반 공개 사진은 운영 30곳, 저장소 38곳이다. 운영 적용은 대기다. [#540](https://github.com/taejunyun1/Tasted_it/pull/540) · [#539](https://github.com/taejunyun1/Tasted_it/pull/539)

2026-11-26 · 모바일 장소 상세에서 정식 평가 화면으로 이동하는 호환 경로를 main `64ad095`에 병합했다. 위치·모바일 평가 경로와 공식 사진 7곳은 운영 반영 대기다. 정식 상세 추천은 56개 및 57개 장부의 로컬 환경에서 재조회까지 확인했다. [#538](https://github.com/taejunyun1/Tasted_it/pull/538)

2026-11-26 · 운영 일반 장소 30/78곳의 실제 이미지와 출처 링크를 데스크톱 비로그인 화면에서 확인했다. 저장소 사진은 37곳이다. 공개 지도 위치 호환 `42980c0`은 로컬 검증과 main 병합을 마쳤고 운영 반영은 대기다. A·B 운영 1단계는 #533의 동일 버전 예약 RSI 뒤에 진행한다. [#536](https://github.com/taejunyun1/Tasted_it/pull/536) · [#537](https://github.com/taejunyun1/Tasted_it/pull/537)

2026-11-26 · 합성 A·B의 신청부터 첫 방문 리뷰, 사진 독립 검수·공개·철회를 확인했다. 운영 일반 장소 사진은 30/78곳, 저장소 등록은 36곳이다. 공개 TEMP100은 사진·출처 항목 100/100과 실제 사진 두 곳을 대조했다. [#534](https://github.com/taejunyun1/Tasted_it/pull/534) · [#535](https://github.com/taejunyun1/Tasted_it/pull/535)

2026-11-26 · A·B 사진 실증의 운영 호환 빌드 [#531](https://github.com/taejunyun1/Tasted_it/pull/531) `bca705d`와 운영 1단계 실행 범위 [#533](https://github.com/taejunyun1/Tasted_it/pull/533) `59f09e2`를 반영했다. 운영 1단계는 21:47 KST 이후 사진 버전의 정기 RSI를 확인한 뒤 시작한다. [#532](https://github.com/taejunyun1/Tasted_it/pull/532)의 추가 다섯 곳은 저장소 등록을 마쳤고 운영 사진은 30곳이다.

2026-11-26 · 공식 사진 30/78곳을 운영에서 확인했다. Worker `1343a5e8` 100%이며 D1 장부 56개·장소 원장 856건이 일치했다. [#530](https://github.com/taejunyun1/Tasted_it/pull/530) `93dbe53`에서 A·B 사진 제출·검수·철회를 병합했고 운영 접수는 대기다. [#529 운영 영수증](https://github.com/taejunyun1/Tasted_it/pull/529) · [12월 10일 SSOT](https://github.com/taejunyun1/Tasted_it/blob/main/docs/plans/2026-11-13-cst-service-ssot.md)

2026-11-26 · `main` `63db725`. 일반 공개 장소 78곳 중 공식 사진 26곳을 운영에서 확인했다. 실제 학생 참여자는 기존 A·B 좌석으로 정했다. [#526](https://github.com/taejunyun1/Tasted_it/pull/526) · [#511](https://github.com/taejunyun1/Tasted_it/issues/511) · [12월 10일 SSOT](https://github.com/taejunyun1/Tasted_it/blob/main/docs/plans/2026-11-13-cst-service-ssot.md)

2026-11-26 · `main` `9739d8b`. 코테·도리스하우스·홈댄스 공식 사진을 더해 일반 공개 장소 78곳 중 22곳을 연결했다. 운영 활성화와 나머지 56곳은 대기다. [#524](https://github.com/taejunyun1/Tasted_it/pull/524) · [12월 10일 SSOT](https://github.com/taejunyun1/Tasted_it/blob/main/docs/plans/2026-11-13-cst-service-ssot.md)

2026-11-26 · `main` `3133c87`. 분리 Cloudflare에서 합성 학생 두 명의 초대·사진 리뷰·공개·철회를 확인했다. 공식 사진 9곳을 추가해 일반 공개 장소 78곳 중 19곳을 연결했다. 사진의 운영 활성화와 실제 학생 참여는 대기다. [#521 실행 영수증](https://github.com/taejunyun1/Tasted_it/pull/521) · [#522](https://github.com/taejunyun1/Tasted_it/pull/522) · [12월 10일 SSOT](https://github.com/taejunyun1/Tasted_it/blob/main/docs/plans/2026-11-13-cst-service-ssot.md)

2026-11-26 · main `f4a4878`. 분리 Worker의 학생 두 명 실증과 공식 Instagram 장소 사진 10곳의 원문 표시를 병합했다. 운영 시범 환경, 실제 참여자 연결, 사진 플래그는 대기다. [#519](https://github.com/taejunyun1/Tasted_it/pull/519) · [#520](https://github.com/taejunyun1/Tasted_it/pull/520) · [12월 10일 SSOT](https://github.com/taejunyun1/Tasted_it/blob/main/docs/plans/2026-11-13-cst-service-ssot.md)

2026-11-26 · main `eec5b66`. 관리자 장소 사진 미리보기·공개·회수와 합성 학생 두 명의 사진 리뷰 전 과정을 검증해 병합했다. 운영 Worker `ff51553c`에 트래픽 100%가 있으며 새 사진 기능은 대기다. [#517](https://github.com/taejunyun1/Tasted_it/pull/517) · [#518](https://github.com/taejunyun1/Tasted_it/pull/518) · [12월 10일 SSOT](https://github.com/taejunyun1/Tasted_it/blob/main/docs/plans/2026-11-13-cst-service-ssot.md)

2026-11-26 · main `72b27c5`. #512–#514와 #516의 필수 CI를 통과해 병합했다. 학생 리뷰어와 POI 사진 출처는 로컬 검증을 마쳤고 운영 활성화는 대기다. [#511](https://github.com/taejunyun1/Tasted_it/issues/511) · [#515](https://github.com/taejunyun1/Tasted_it/issues/515)

2026-11-26 · main `96cbbec`에 #506–#510을 병합했다. 5개 PR 모두 필수 CI 4/4 통과. 운영 배포는 대기이며 B17·#397은 보류다. [검수 실행 원장](https://github.com/taejunyun1/Tasted_it/blob/main/docs/evidence/cst-20261210/execution-log.csv)

2026-11-22 · #471 운영 migration 원장 56개를 읽기 전용으로 대조했다. 최신 main의 합성 복원은 통과했고, 현재 운영 schema에 대한 호환 증거를 [#507](https://github.com/taejunyun1/Tasted_it/pull/507)에 기록했다.

2026-11-22 · [#505](https://github.com/taejunyun1/Tasted_it/pull/505) `bc7241d` 병합. 같은 합성 장소의 재반입·B09 공개·S07 정정을 이어서 검증하고 부분 실행 9건을 기록했다.

2026-11-22 · [#504](https://github.com/taejunyun1/Tasted_it/pull/504) `3bbd14f` 병합. 합성 Google·NAVER 콜백에서 비회원 취향·저장 승계와 원래 상세 복귀를 검증했다.

2026-11-22 · [#499](https://github.com/taejunyun1/Tasted_it/pull/499) `acb7cfd` 병합. 이전 합의가 돌아오면 해당 리뷰어 신뢰도가 다시 적용된다. 진행 중인 점수 계산은 최신 신뢰도를 확인한다.

2026-11-22 · [#503](https://github.com/taejunyun1/Tasted_it/pull/503) `805054f` 병합. 새 지도 탐색이 늦은 위치 응답에 덮이지 않는다. 펼치거나 접은 모바일 추천 화면에서 제목과 상태를 확인한다.

2026-11-22 · [#502](https://github.com/taejunyun1/Tasted_it/pull/502) `049b623` 병합. 충전 필수 코스의 장소별 주차 후보에 거리 기준을 충족한 현장 충전 주차장을 유지한다.

2026-11-22 · [#501](https://github.com/taejunyun1/Tasted_it/pull/501) `3c6cae0` 병합. 비밀번호 재설정과 로그인이 겹칠 때 최신 자격 증명을 확인한 뒤 세션을 발급한다.

2026-11-22 · [#500](https://github.com/taejunyun1/Tasted_it/pull/500) `9613a78` 병합. 회원 제안·리뷰어 화면 응답을 필요한 값으로 줄이고 공개 자격이 있는 리뷰어에게 프로필 링크를 표시한다.

2026-11-22 · [#498](https://github.com/taejunyun1/Tasted_it/pull/498) `af4ad05` 병합. 확인된 주차 운영시간만 코스에 반영한다.

2026-11-22 · [#497](https://github.com/taejunyun1/Tasted_it/pull/497) `d05b1d4` 병합. 좁은 분류 지도에서 표시 중인 화면을 키보드와 보조기기로 탐색한다.

2026-11-22 · [#496](https://github.com/taejunyun1/Tasted_it/pull/496) `ed5d23d` 병합. 접힌 모바일 탐색 지도에 페이지 제목을 표시했고, 부분 검수 9건을 기록했다.

2026-11-22 · [#493](https://github.com/taejunyun1/Tasted_it/pull/493) `1860860` 병합. 장소별 도보거리·요금·면수·충전기 설치 근거를 표시한다.

2026-11-22 · [#495](https://github.com/taejunyun1/Tasted_it/pull/495) `65559f5` 병합. 분류 지도와 목록에서 같은 페이지를 탐색한다.

2026-11-22 · [#494](https://github.com/taejunyun1/Tasted_it/pull/494) `84ec24f` 병합. 장소 상세와 승인 리뷰어 공개 프로필을 연결한다.

2026-11-22 · [#492](https://github.com/taejunyun1/Tasted_it/pull/492) `296cb43` 병합. 비밀번호 재설정 뒤 원래 장소로 돌아가며 이전 세션 철회까지 함께 확정한다.

2026-11-22 · [#491](https://github.com/taejunyun1/Tasted_it/pull/491) `ed195de` 병합. 회원 제안 검수의 경합을 차단하고 승인 결과를 대기열에 유지한다.

2026-11-22 · [#490](https://github.com/taejunyun1/Tasted_it/pull/490) `0203547` 병합. 모바일 추천·비추천·저장과 320px 키보드 초점 복귀를 지원한다.

2026-11-22 · [#489](https://github.com/taejunyun1/Tasted_it/pull/489) `d16b604` 병합. 주차 조회가 실패해도 음식 코스와 조건을 유지한다.

2026-11-22 · [#488](https://github.com/taejunyun1/Tasted_it/pull/488) `31921c5` 병합. 전북 위치에서 내 주변 지도 결과를 탐색할 수 있다.

2026-11-22 · [#485](https://github.com/taejunyun1/Tasted_it/pull/485) `ea2c2c3` 병합. 목록·홈 지도·분류 지도에서 로그인한 뒤 같은 모바일 장소 상세로 돌아간다.

2026-11-22 · [#487](https://github.com/taejunyun1/Tasted_it/pull/487) `e3f4af1` 병합. 델깜포 상세주소와 공개 70곳·보류 13곳을 서비스 SSOT에 직접 기록했다.

2026-11-22 · [#486](https://github.com/taejunyun1/Tasted_it/pull/486) `ab3c395` 병합. 추천 점수 재계산 중 기존 가중치와 중립 보정을 적용한다. B17·#397 HOLD.

2026-11-22 · [#484](https://github.com/taejunyun1/Tasted_it/pull/484) `c43e0c7` 병합. 모바일 전체 상세의 배경 격리와 지도·목록 초점 복원을 적용했다. B17·#397 HOLD.

2026-11-22 · [#483](https://github.com/taejunyun1/Tasted_it/pull/483) `d16881d` 병합. Google·NAVER 로그인 실패 후 원래 목적지와 재시도를 연결했다. B17·#397 HOLD.

2026-11-22 · [#482](https://github.com/taejunyun1/Tasted_it/pull/482) `c8dbb3d` 병합. 검증된 폐업 신고를 B09 회수·영수증과 연결했다. B17·#397 HOLD.

2026-11-22 · #471 공개 탐색·코스 보완 병합. [#480](https://github.com/taejunyun1/Tasted_it/pull/480) 896bd80 · [#481](https://github.com/taejunyun1/Tasted_it/pull/481) d57ad19. B17·#397 HOLD.

2026-11-22 · [#479](https://github.com/taejunyun1/Tasted_it/pull/479) `e409be3` 병합. #475 상세주소 정정 후 1곳 추가 공개. 누적 70곳(광주 32·전남 19·전북 19)·보류 13곳. B17·#397 HOLD.

2026-11-22 · [#475](https://github.com/taejunyun1/Tasted_it/pull/475) 보류 재검수로 카페 1곳 추가 공개. 누적 69곳(광주 32·전남 19·전북 18), 14곳 보류. [#478](https://github.com/taejunyun1/Tasted_it/pull/478) `5804fe6` 병합·비로그인 검증. B17·#397 HOLD.

2026-11-22 · [#475](https://github.com/taejunyun1/Tasted_it/pull/475) B09 재검수 2곳 추가 공개. 누적 68곳(광주 31·전남 19·전북 18), 15곳 보류. [#477](https://github.com/taejunyun1/Tasted_it/pull/477) `9f392a6` 병합·비로그인 확인. B17·#397 HOLD.

2026-11-22 · [#475](https://github.com/taejunyun1/Tasted_it/pull/475) B09 66곳 공개(광주 30곳·전남 18곳·전북 18곳)·17곳 보류. 비로그인 목록·지도·상세 검증 완료. SSOT [#476](https://github.com/taejunyun1/Tasted_it/pull/476) 병합 `2f056ad`. B17·#397 HOLD.

2026-11-22 · 밀린 PR 17건 처리, 열린 PR 0건. #475 운영 원장 856건·검수 연결 22건·초안 61건, 신규 공개 0건. #470 코드 병합 `d319b51`, 구성 PR 12건 통합 종료. B17 운영 전환·#397 HOLD.

2026-11-22 · [#475](https://github.com/taejunyun1/Tasted_it/pull/475) 필수 CI 4개 통과, `494c07f` 병합. 0061·0062 적용과 기본 운영 스모크 통과. 반입 직전 기존 검수·신규 중복 변동 0건. #470 최종 CI 4개 통과.

2026-11-22 · [#448](https://github.com/taejunyun1/Tasted_it/pull/448) B10 정상 배포·ADMIN 실운영 검증·RSI 6/6 완료. D1 0050–0052 적용과 기존 자료 보존 확인. [#473](https://github.com/taejunyun1/Tasted_it/pull/473) 도구만 `2732a4c`로 병합.

2026-11-22 · [#448](https://github.com/taejunyun1/Tasted_it/pull/448) 필수 CI 4개 통과, `65485b7` 병합. B10 운영 전환 검증 진행. [#473](https://github.com/taejunyun1/Tasted_it/pull/473) 도구 전용 로컬 및 필수 CI 검증 통과.

2026-11-21 · 열린 PR 17개 검토. #306 대체 완료로 닫음, #448 B10 선행 검증 중. #470은 구성 PR의 통합 경로, #473은 별도 격리 도구, #475는 필수 CI 4개 통과 후 B10 전환 대기.

2026-11-21 · [PR #475](https://github.com/taejunyun1/Tasted_it/pull/475) 현행 856곳 보존, 기존 검수 22곳·신규 초안 61곳. [필수 CI](https://github.com/taejunyun1/Tasted_it/actions/runs/44915500949) 4개 통과. 병합·운영은 [#448](https://github.com/taejunyun1/Tasted_it/pull/448) B10 합동 전환 뒤 진행.

2026-11-21 · [PR #475](https://github.com/taejunyun1/Tasted_it/pull/475) 중복 9곳 재판정. 856곳 보존, 기존 검수 연계 21곳·신규 초안 61곳을 격리 D1에서 검증했다. [필수 CI](https://github.com/taejunyun1/Tasted_it/actions/runs/44914845714) 결제·지출 한도 차단으로 운영 반입 대기.

2026-11-21 · [PR #475](https://github.com/taejunyun1/Tasted_it/pull/475) 운영 읽기 전용 점검에서 0050·0051 미적용, 기존 검수 15곳 변동 0, 신규 예정 70곳 중 인허가 중복 확인 필요 9곳. [필수 CI](https://github.com/taejunyun1/Tasted_it/actions/runs/44914562750) 결제·지출 한도 차단과 연결 계획 재확정으로 운영 반입 보류.

2026-11-21 · [PR #475](https://github.com/taejunyun1/Tasted_it/pull/475) `13733a9`에서 기존 장소 검수 15곳 연결과 신규 70곳 초안을 로컬 검증. [필수 CI](https://github.com/taejunyun1/Tasted_it/actions/runs/44913874829) 4개 작업이 결제·지출 한도로 실행 전 차단되어 운영 반입은 대기.

2026-11-21 · [PR #475](https://github.com/taejunyun1/Tasted_it/pull/475) 행별 293건 검수. 자료 검수 통과 85, 보류 204, 중복 3, 제외 1. 최신 [필수 CI](https://github.com/taejunyun1/Tasted_it/actions/runs/44913165371) 결제 차단, 운영 미반입.

2026-11-21 · [PR #475](https://github.com/taejunyun1/Tasted_it/pull/475)에서 장소 목록 856건을 로컬 D1로 검증. 광주·전남·전북 공개 검수 후보 267건, 지역 밖 440건은 전부 비노출 분류. 운영 미반입. [필수 CI](https://github.com/taejunyun1/Tasted_it/actions/runs/44912267645) 결제 차단.

2026-11-18 · [#473](https://github.com/taejunyun1/Tasted_it/pull/473) `9d5cc81`에서 B17 원본 R2 보호·복사와 후보 D1·R2 대조 도구 준비. 로컬 8/8 통과, [필수 CI](https://github.com/taejunyun1/Tasted_it/actions/runs/44251477127) 4개 결제 차단. 운영 변경 0, #397 HOLD.

2026-11-18 · #470 `b0a94db`: 기존 HTTP·R2 전체 종료를 확인할 공개 API를 찾지 못했다. 원본 보호→후보 격리→단계 개방 검토안과 로컬 D1 1건 통과를 반영했다. [CI44247839884](https://github.com/taejunyun1/Tasted_it/actions/runs/44247839884) 결제 차단, 운영 변경 0, #397 HOLD.

2026-11-18 · #470 `e6fe579`에 B17 후속 전환 도구와 이전 버전 종료 관측을 반영. 단위44·로컬 D1 5·독립 리뷰 통과. [CI44235481846](https://github.com/taejunyun1/Tasted_it/actions/runs/44235481846) 결제 차단과 이전 요청 전체 종료 UNKNOWN으로 병합·배포 보류. #397 HOLD.

2026-11-18 · PR #470 `7a705bd`: B17 전체82표/853열 보존·고정 한도·읽기 사전 점검을 추가. 단위31/D1 2·독립 리뷰 PASS. [CI44226373191](https://github.com/taejunyun1/Tasted_it/actions/runs/44226373191) 필수4개 작업은 실행 전 결제 차단. 실제 후속 전환 미구현·신규 병합/배포0·정책 확인 필요·#397 HOLD.

2026-11-18 · PR #470 `7a6a602`(제품 코드 `3d31a98`): 일반 장소 확인일·영업시간/미확인 표시와 반복 평가·결과 불명 복구 보완, 저장 승계·공개·재수집/중복/이전·홈 수용 경계 연결. 통합 브라우저 18+홈2·D1 67·단위14 PASS. [CI44225101866](https://github.com/taejunyun1/Tasted_it/actions/runs/44225101866)는 필수4개 작업 시작 전 결제 차단. 신규 병합·배포0, 정책 확인 필요·#397 HOLD.

2026-11-18 · 통합 PR #470 `c3147a9`(코드 `df80fed`): 정정 확인·원자 처리, 코스·Golden·비회원 저장·탈퇴 복구를 합류. 로컬 통합 브라우저 24건·필수 집중 검증·독립 리뷰 PASS. [CI 44223474489](https://github.com/taejunyun1/Tasted_it/actions/runs/44223474489)는 필수 4개 작업이 결제/지출 한도로 시작 전 중단. 신규 병합·배포 0, 정책 확인 필요·#397 HOLD.

2026-11-18 · 통합 PR #470 `288b92b`: 정정 대상1,000건 제한·초안 복구까지 구현/compiled6건 검증. 학습3폭·코스/주차의 한정 검증 추가. 최신 [CI44221890455](https://github.com/taejunyun1/Tasted_it/actions/runs/44221890455)는 필수4job 시작 전 결제/지출 한도로 중단. 신규 병합·배포0, 정책 확인 필요·#397 HOLD.

2026-11-18 · #471 / 통합 PR #470 `25155ad`: UI #472와 ADMIN 결과·페이지·접근성 보완을 합류. 필요한 로컬 검증/독립 리뷰 PASS. 정확한 head의 [CI44220942904](https://github.com/taejunyun1/Tasted_it/actions/runs/44220942904)는 필수4job 시작 전 결제/지출 한도로 중단. 신규 병합·배포0, 정책 확인 필요·#397 HOLD.

2026-11-18 · #471 / PR #472 `23de61d`: 인증·상세·회원 저장·리뷰어 검색·공개 meta와 가독성, 목록 페이지 처리 통합. compiled 로컬 검증과 초기 실패/교정은 원장에 연결. 지도 전송 복구·#470 합류 진행, 필수 CI 결제 차단·신규 병합/배포0·#397 HOLD.

2026-11-18 · #460 / PR #470 `e23ccf4`: 9개 migration 연속 로컬 리허설(보존7+핵심11표), 단위7건·타입·운영 의존성 감사·독립 리뷰 PASS. 재개 준비표/SSOT 반영. 이 head의 CI44214586409도 4job 실행 전 결제 차단 확인. 정책 확인 필요, 신규 병합·배포0, #397 HOLD.

2026-11-18 · 최종 통합 PR #470(`d6916c5`)에 11개 코드 head+SSOT 합류. 로컬 통합·타입·production build/dry-run·독립 리뷰 PASS. CI44148152396은 4job 모두 결제/지출 한도로 시작 전 중단, main 병합·신규 배포0. #469 날짜 일관성/철회 결과·#468 전환 도구 포함. #397 HOLD.

2026-11-18 · B13 #464 `391ad3f` 핵심·감사 연결 독립 리뷰/로컬 검증 완료. B12 감사 분류 누락 #458 `171430e` 보완. 상위 SSOT 변경안 #465 `5ae9e65` 작성, 8개 기능 PR의 로컬 통합 진행. #462 보존 계측·#463 평가 설정 날짜 일관성 후속 구현 중. CI 결제 차단·신규 배포0·#397 HOLD.

2026-11-18 · B11 메일 #459 `5ccef09`, B12 #458 `a3d5ffe`, B14 #456 `98b216f`, B15 #461 `ca65578`, B16 #457 `3d17a88` 구현·로컬 검증·독립 리뷰 완료. B13 #453 최종 경합 보완 중. #460 SSOT 및 로컬 통합 준비, required CI 결제 차단으로 신규 병합·배포0. #397 HOLD.

2026-11-18 · #455(`4bab897`) B11 사용량 PR 작성·로컬 검증/독립 리뷰 PASS. CI는 동일 결제 제한. #449 설정·중단, #453 개인정보·삭제대기, #451 RSI·경보, #452 평가 기준, #450 내보내기, #454 메일 도메인 구현 진행. 운영은 이전 배포 유지, #397 HOLD.

2026-11-18 · PR #448 필수 CI는 GitHub 결제/지출 한도로 runner 시작 전 실패(44141185490). 코드 실패로 판정하지 않음. 로컬 통합32건·타입·audit PASS, CI 복구 전 merge/deploy HOLD. #447 B11·#449 B12·#450 B16 병렬 구현, #397 HOLD.

2026-11-18 · #446 `941a205` 필수 4CI·독립 검토 후 병합. #445 / PR #448(`158bcc5`) 주차·EV 제어, 합동 전환 준비 및 관련 32건·타입 검증 통과; 필수 CI 진행. #447 B11 원자 사용량 관리 구현·독립 검토 PASS, 미배포. #397 HOLD.

2026-11-18 · #444 `990d5d4` 필수 4CI·독립 리뷰 후 병합. B10 평가 작업 제어 반영, 운영 전환은 공공 PR #446·주차/EV #445와 합동 진행 예정. 기존 운영 유지, #397 HOLD.

2026-11-18 · PR #444 (`3013059`) legacy 작업의 목록·상세·결과 상태 표시 교정 및 집중 회귀 통과, 최종 CI 진행. #443 공공 동기화·#445 주차/EV는 독립 검토 중. B10 합동 운영 전환 준비, #397 HOLD.

2026-11-18 · #442 / PR #444 (`ba2b6d9`) B10 평가 취소·제한 재시도·중단 복구 구현. 관련 D1 21건·desktop/mobile 8건·타입 통과, 보존 검사·독립리뷰·필수CI 진행. #443 공공 동기화 후속 착수, #397 HOLD.

2026-11-18 · #442 B10 평가 작업 상태·취소·제한 재시도 착수. 기존 B09 운영 유지, 현재 권한·재인증·경합 방어 및 실제 결과 구분을 구현/검증 중. 이후 B11~B17 순차 진행, #397 HOLD.

2026-11-14 · #441 `c853ff7` 필수 4CI·독립 검토 후 병합, #439 종료. B09 UI 6205125·서버 통합 및 운영 배포·0049 이력 보존·RSI 6/6·시험 잔존 0을 SSOT 확정. 운영 소스 e96360c 유지(문서 재배포 없음). 실제 장소 변경 검증은 로컬 합성, 다음 B10·#397 HOLD.

2026-11-14 · B09 결과 SSOT PR #441 (`5933c71`) 작성. 운영 배포·25표 보존·RSI6/6·시험잔존0과 관측 대체/한계, 합성 초기 실패를 기록. 독립 검토 PASS·필수4CI 진행. 다음 B10, #397 HOLD.

2026-11-14 · B09 #440 운영 e96360c: 0049 관련25표 보존·미확정 회수/재인증 거절·RSI6/6·감사1행·시험 잔존0 확인. 실제 장소 변경0, Wrangler 로그 대체의 범위/한계 보존. SSOT 결과 반영 중, #397 HOLD.

2026-11-14 · #440 `e96360c` 필수 4CI·최종 독립 리뷰 후 병합. B09 영향 미리보기·원자 공개/병합/회수 구현, 최신 main 빌드·0049 이력 보존 전환 진행. 기존 Wrangler 관측 경로 사용, #397 HOLD.

2026-11-14 · #439 / PR #440 (`5fd8441`) B09 서버·UI 통합 완료. 집중 D1/HTTP/UI·최종 타입·독립 리뷰 PASS, 필수 4CI 진행. 장소 영향 미리보기·원자 확정·회수 역작업 구현, 신규 운영 배포 전. #397 HOLD.

2026-11-14 · #439 B09 장소 공개·병합·회수 영향 미리보기 착수. 단일 대상·근거 고정·재인증·원자 확정과 역작업 한계를 구현 중. 운영은 기존 B08 유지, #397 HOLD.

2026-11-14 · #438 `2bfcdea` 필수 4CI·독립 검토 후 병합, #435 종료. B08 구현·운영 배포·이력 보존·RSI 6/6·시험 잔존 0을 SSOT 확정. 운영 소스 10a72bf 유지(문서 재배포 없음). 다음 B09, #397 HOLD.

2026-11-14 · B08 결과 SSOT PR #438 (`76e505c`) 작성. 운영 검증과 이력 보존, 초기 실패 및 동일 세션 교정을 기록; 독립 검토 완료·필수 4CI 진행. 운영 소스 10a72bf 유지, #397 HOLD.

2026-11-14 · B08 #436/#437 운영10a72bf: 0048 이력·권한보존, 두관리화면/미리보기/재인증거절·RSI6/6·감사1행·시험잔존0 확인. 첫live의403/400검증기오류 보존·동일세션교정 완료. SSOT최종반영 중, #397 HOLD.

2026-11-14 · #437 `10a72bf` 필수4CI·독립리뷰 후 병합. B08 두 도메인 합류 완료, 최신main 빌드·0048 이력보존 후 합동운영전환 진행. 실사용자 변이0 계획, #397 HOLD.

2026-11-14 · #435 / PR #437(`658e7f3`) 학생 미리보기·좌석/작업경합·일괄영수증·초대원문1회반환 구현. 로컬D1/UI 통과·필수4CI 진행, #436 공통변경 중복0. 합동배포 전, #397 HOLD.

2026-11-14 · #436 `f311a2f` 필수4CI·독립리뷰 후 병합. 리뷰어 경합·일괄 결과/공통0048 반영, 최초디자인계약2실패는 수정·보존. 학생 후속PR 통합 중, 합동운영배포 전. #397 HOLD.

2026-11-14 · #435 / PR #436(`6bbd6f1`) 리뷰어 경합·일괄 결과와 공통0048 구현. 집중14건·화면2건·독립검토 PASS, 필수4CI 진행. 학생 구현 완료·후속PR 대기, 운영은 기존배포 유지. #397 HOLD.

2026-11-14 · #435 B08 리뷰어·학생 관리 경합/일괄 결과 구현 착수. 단일미리보기·대상version·원자확정/제외사유·초대원문재표시방지를 병렬개발. 기존B07운영유지·신규배포 전, #397 HOLD.

2026-11-14 · #434 `d9d6981` 최종4CI·독립리뷰 후 병합: B07 운영검증·초기실패보존·권한/이력보존·시험잔존0을 SSOT확정. 운영소스d859087(문서재배포없음), 다음B08. #397 HOLD.

2026-11-14 · B07 운영d859087: 제한403/no-store·해제후새로그인·검색/권한보호·RSI6/6·감사1행·시험잔존0 확인. 최초2실패보존, 결과SSOT #434(76687e6) 독립검토완료/필수CI 진행. 다음B08, #397 HOLD.

2026-11-14 · #433 `d859087` 필수4CI·독립리뷰 후 병합. 로그인403 HTML의 no-store 보완 완료, 같은schema 재배포·대체1회 live검증 진행. 최초실패보존·#397 HOLD.

2026-11-14 · #432/PR #433(eb20c39) 로그인403 HTML 캐시헤더 교정. 실제POST 회귀1건·타입·독립리뷰 PASS, 필수4CI 진행. 기존운영/0047유지·시험잔존0, 교정후제한해제/RSI완료예정. #397 HOLD.

2026-11-14 · #431 운영8da1bc9/0047 이력·권한보존 확인. B07 첫live의 로그인403 캐시헤더 누락을 #432로 교정 중; 차단 자체 동작·시험계정/세션잔존0. 전체live완료보류, #397 HOLD.

2026-11-14 · PR #431 `8da1bc9` 필수4CI·최종독립리뷰 후 병합. B07 회원 검색·기간 제한·해제·세션회수 및 지연인증 방어 구현, 원격feature자동삭제 확인. 병합main 빌드·0047 운영전환 준비, #397 HOLD.

2026-11-14 · #430/PR #431(88e0789) B07 회원 검색·기간 제한·세션 회수 구현. 집중D1 16·기존회귀8·NAVER9·화면2 PASS, 필수4CI/최종독립리뷰 진행. 현재운영유지·신규배포 전, #397 HOLD.

2026-11-14 · #430 B07 회원 검색·기간 제한·세션 철회 구현 착수. 현재 운영 소스652d959/B06·TEMP100 유지, 추가 인증·원자 감사·마지막 유효 ADMIN 보호와 로그인 경합 방어를 검증 중. 신규배포 전, #397 HOLD.

2026-11-14 · #429 `d1bed21` 최종4CI·독립리뷰 후 병합: B06운영조회·100곳사진·RSI6/6·원장/권한보존·세션0 결과 SSOT확정. 운영소스652d959(문서재배포없음), #424/#425닫힘. #397 HOLD, #428별도후속.

2026-11-14 · #426/#427 운영반영652d959, B06조회/보호·TEMP100사진(23+77)·RSI6/6·원장/권한보존·세션0 확인. 초기검증기오류/사진1건타임아웃 재확인 보존. 결과 SSOT #429 최종CI 진행, #397 HOLD.

2026-11-14 · #426 `3f214c5`·#427 `652d959` 필수4CI·독립리뷰 후 병합. 0045/0046적용, 추가77사진 R2업로드/재다운로드해시검증 완료. 원자반영·최신main배포/live 진행중, #397 HOLD.

2026-11-14 · B06 #426(22f57c5)·TEMP사진 #427(56dbec2) 최종CI 진행. 추가77사진 실제파일/출처/매장연결 검증 완료(7,875,412bytes), manifest hash59f41a7d. 기존23 포함100개 준비, 아직새운영활성화 전. #397 HOLD.

2026-11-14 · #424 B06 PR #426(72b258c) 구현·로컬단위4/D1 5/desktop·mobile2 통과, 필수4CI·독립최종리뷰 진행. #425 사진보완은76/77자료확보 후 마지막주소연결확인중. 운영은기존P0유지, #397 HOLD.

2026-11-14 · 사용자 요청으로 #424 B06 감사/작업 영수증 조회 구현 착수. #425 TEMP 잔여77사진은 네이버 공개 출처·매장 일치 확인과 별도 보완자료 방식으로 준비. 기존P0운영 유지, #397 HOLD.

2026-11-14 · #423 `d04fe70` 최종4CI·독립검토 후 병합. ADMIN P0·TEMP100/사진23 운영live·RSI6/6·정리0을 SSOT에 반영, #408/#400 닫힘. 다음 #424 B06 읽기전용 감사 설계(P1 PROPOSED), #397 HOLD·#360 OPEN. 실제 운영 소스는 `dadb17b`, 문서 PR 재배포 없음.

2026-11-14 · main `dadb17b` 운영 반영: ADMIN P0·TEMP100 공개·사진23·RSI6/6·시험세션/임시trigger0 확인. #422 주소출처정정 병합, 결과 SSOT #423 필수CI 진행. #397 HOLD, #360 실제사실 OPEN.

2026-11-14 · main94946e5 운영 배포7f7653a3·0042–0044 적용/백업/기존 핵심집계·역할·초대·좌석 보존 확인. TEMP 준비 중 공식주소 불일치1건(#421)을 확인해 공개0 유지, 정정된100개·좌표100근거 revision2와 PR#422 CI 진행. 사진23 put/get 실바이트 검증 완료. #397 HOLD.

2026-11-14 · #420 TEMP100 공개 adapter `a5657db`, #419 P0 통합·운영계획 `94946e5` 필수4CI·독립검토 후 병합. main 기준 통합 확인/빌드와 승인된 운영 전환 시작; 실제 신규배포·100곳공개는 아직 PENDING. #397 HOLD.

2026-11-14 · #416 `b996512`·#417 `6f62d1e`·#418 `7865124` 필수4CI·독립검토 후 병합. #419 전역 ADMIN 보호/사건 확인·#420 TEMP 공개 최종CI 진행. 공개 전 기존656장소와 TEMP100 상호·주소 일치0 확인; 운영의 새배포/신규migration/반입은 아직0. #397 HOLD 유지.

2026-11-14 · #416 권한/재인증·#417 CSV/사건·#418 정확 재계산·#419 P0 통합/베타 공개 운영계획 PR 필수CI 진행. #419의 사건 확정 로컬D1·desktop/mobile2건 통과, 결과불명 재조회 보완·재검토 완료. TEMP은 공식 좌표63개·사진23개 메타데이터/육안 선행 확인, 운영 적용 전.

2026-11-14 · PR #415 B02 원자 확정 `02f23d7`· PR #414 B01 운영 홈 `dc68b2a` 필수4CI·독립리뷰 후 병합. B03 권한/인증·B04 재계산·B05 CSV/사건 처리는 각 PR과 최종 통합 준비 중. 새 기능 운영 배포는 아직 미실행, #397 HOLD.

2026-11-14 · #415(B02 원자 확정) 집중 D1 8건·독립 검토 통과, 필수4CI 중3통과/브라우저 진행. #414(B01 홈)는 구 redirect 전용 시험 계약을 새 요구에 맞춰 수정 후 최신CI 진행, 최초 실패 보존. B03 관리자 권한 덮어쓰기·B04 동시 중복 작업을 검토에서 발견해 수정, B05 CSV/사건 경계도 집중 검증·독립검토 통과. 운영은 기존 배포 유지.

2026-11-14 · #408 ADMIN P0(B01–B05)·TEMP100 베타 공개 구현 착수. #409 홈·#410 권한/재인증·#411 재계산·#412 가져오기/무결성·#413 공개 카탈로그를 분리 작업 중. 기본선 a17344a, 새 기능은 아직 미병합·미배포. 공개 데이터는 출처·외부평가 구분과 사용 가능한 사진만 반영. #397 HOLD 유지.

2026-11-14 · #407 병합 `a17344a`(필수4CI/독립리뷰), 운영·필수live/SSOT·인수/증거·위키 동기화 완료. #399계획·#401운영·#404준비경계 닫힘, #360실제사실·#400TEMP100 권리77/최종검수·웹ADMIN연결 OPEN, #397 HOLD. #403/#406 운영반영·RSI6/6/전용세션0, #402별도ADMIN계획·#405비공개100곳/실사진23 병합. 전체T8/실증/실제복원은미완료. primary main최신/원격feature삭제·로컬Archive, 새2worktree보관정리·앱활성참조작업공간은보존.

2026-11-14 · #406 `1c63a98` 후속 운영 반영·desktop/mobile SSR준비→조회후활성화·guest저장취소·Worker RSI6/6/감사1행·전용세션0 PASS. #405 `c5f7d21` TEMP100/실사진23·권리대기77 비공개준비 병합, 운영반입0. #407 SSOT/인수·원장32행 최종CI 중; 전체T8/실증/운영복원은미완료. #397 운영영향없음 HOLD. 원격feature삭제·로컬Archive, 일부작업공간은앱참조로보존.

2026-11-14 · #403/`76dce1e` 운영 전환·0040/0041·공개/검색·guest저장취소·사진차단·Worker RSI6/6/감사1행 PASS, 검증세션잔존0. #399/PR #402 `92964fc` ADMIN계획 병합(기능구현별도). #404/PR #406 저장초기준비 보완 CI, #400/PR #405 TEMP100 준비/사진권리부분·후속23사진revision 검토. 전체T/실증/실제복원은미완료, #397 HOLD.

2026-11-14 · #401/PR #403 병합 `76dce1e`, 필수4CI·독립리뷰 PASS. 전면 점검 fence의 HTTP7경로503/no-store 확인, 백업·스키마 전환 준비 중. #402 문서CI 최초 실패 보존 후 최신main 통합, #404 guest 초기 준비 경계 보완 착수. 운영 전환 완료는 아직 PENDING.

2026-11-14 · #401/PR #403 운영 스키마 전환 fence·동일 스키마 복구·필수 live 한도 검토/CI. #399/PR #402 ADMIN 전체 통제 별도 계획, #400 TEMP100은 관리자 검수·프리뷰로 확정. #397은 운영 영향 없으면 HOLD. snapshot `4ae8abf`, 실제 배포는 아직 PENDING.

2026-11-14 · [PR #393](https://github.com/taejunyun1/Tasted_it/pull/393) 병합 `4ae8abf`: CST 핵심 회귀 CI·구현 정책·12/10 SSOT 동기화. 최종 필수4CI / Linux27 PASS·2 SKIP. #359·#388 닫힘, #360 실제 운영 사실·#397 cold504 UNKNOWN은 유지. 운영/live·실증 수용은 별도 미검증.

2026-11-14 · #393 최종ce68916은26PASS/2SKIP/1hitFAIL로보류. CSS smooth scroll중 reset측정을로그/원본CSS·격리Chromium1000→1000→instant0으로확인, headerE2E초기화2곳만instant+scrollY0전제로보완. 제품/기존검사/30초/retry0변경0. 과거FAIL/#397UNKNOWN보존, CI3+문서7+test setup1의11파일 최종필수4CI대기.

2026-11-14 · [#394/PR #396](https://github.com/taejunyun1/Tasted_it/pull/396) `d986d6d` own4CI·독립리뷰·Linuxactual27PASS/2SKIP 후 병합. #393 3차checkout10cb801의필수4CI PASS, 최초두FAIL/전체T미실행보존. CI3+SSOT/정책·원장7=10파일 최종통합·필수4CI1회 준비, 문서독립리뷰P1/P2없음. #360 실제사실OPEN/#397 UNKNOWN·추가진단종료, 운영실행없음.

2026-11-14 · [#395/PR #398](https://github.com/taejunyun1/Tasted_it/pull/398) `ac01d06` own4CI·독립리뷰·Linux5casePASS 후 병합. #393 2차는25PASS/2SKIP/1header누적30초FAIL을보존, #396은제품변경없이역할별2case분할/동일30초로필수Linux재검증. #397 추가진단종료·소스config0/UNKNOWN·취소미완료는PASS합산0. SSOT7파일은최종393에묶어필수CI중복축소, 운영실행없음.

2026-11-13 · #394/PR396 모바일 주요링크를기존메뉴로옮겨 font폭/짧은높이 보완(local2/2·독립리뷰PASS, Linux검증PENDING). #395 reviewer동일30초 과업분할·cold504별도보존, #397 독립cold optimizer진단 착수. #393에소유자publishedhead만 validation-only통합후Linux확인예정; 원본PR먼저main병합·393원래3파일/최종4CI확인전merge금지. 운영실행없음.

2026-11-13 · [#388/PR #393](https://github.com/taejunyun1/Tasted_it/pull/393) 최초확대CI 22PASS/2SKIP/2FAIL(smoke5m33)로 머지보류. #394 Linux모바일헤더 폭/hit·#395 reviewer전체흐름30초 초과를 별도 feature에서 원인조사/최소수정. 다른3jobPASS, 기대/timeout/retry완화0·최초실패보존. #360 운영사실 OPEN/운영실행없음.

2026-11-13 · [#391/PR #392](https://github.com/taejunyun1/Tasted_it/pull/392) 모바일 헤더 잘림·메뉴44px `646392c` 최종4CI/독립 화면리뷰 후 병합. 실제RED→GREEN2/2, CSS확대·폰트/hit-test 범위명시. #388 기존smoke16에 핵심5파일 제한추가 착수(실제수/시간은CI로검증예정). #360 실제운영사실 OPEN/운영실행없음.

2026-11-13 · [#359/PR #390](https://github.com/taejunyun1/Tasted_it/pull/390) 검수/본인관리·승인 후 공개UI `a95f9ee` 병합, 최종4CI·독립리뷰(unit1636/53skip·integration535·smoke16). #359 코드 범위닫힘, 운영gate는#360에유지. #391/PR392 헤더44px·잘림보완 최종main통합CI, #388 한정핵심CI 준비. 운영 실행 없음.

2026-11-13 · #359/PR390 native 검수400 사유유실 P2를 실제RED1→desktop/mobile2 GREEN으로 보완하고 일반USER 본인기록/타인변경 경계를 강화했다. #391 공통헤더320px/CSS확대 버튼 잘림 실측·최소수정 착수. SSOT공수 불일치는 작업102h+완충18h로 정정 검토, 실제운영/원격실행 없음.

2026-11-13 · [#383/PR #389](https://github.com/taejunyun1/Tasted_it/pull/389) 모바일 검색·지도 실패 fallback `f0ca8e0` 병합: 실제 RED2→GREEN8, 최종4CI·독립 화면/코드 리뷰 통과. #359/PR390 검수 오류 시 사유 복원·USER 본인기록 권한 회귀 보완 중. #388 핵심 desktop CI 대기, #360 실제 운영/보존·문의처/실증 사실 OPEN. 운영 실행 없음.

2026-11-13 · [#385/PR #387](https://github.com/taejunyun1/Tasted_it/pull/387) 리뷰어수집/공개·사진삭제/감사잔존 설명 정합 `be2236b` 최종4CI/독립리뷰 후 병합. #359 검수UI 기존28+최종6 localPASS·PR준비, #383 검색버튼/실패지도 RED→GREEN8 PASS·PR준비. #388 제한desktop CI회귀 목록 보강 준비(현재미편집). #360 실제 운영/보존·문의처/실증 사실OPEN 유지, 운영/원격/메일실행없음.

2026-11-13 · [#384/PR #386](https://github.com/taejunyun1/Tasted_it/pull/386) 기존산식 경계/독립기대값 검증 `1c31bc1` 병합(최종4CI/리뷰). main3bc7758의0040/0041포함 합성복원43migration·69table/157row·schema/data 일치12.675초PASS. #385/PR387 리뷰어자료 보존 설명 검토/CI, #359 검수UI28로컬PASS·native오류안내최종검증, #383 모바일검색/실패맵RED→수정준비. 실제운영/원격/메일 없음.

2026-11-13 · [#359/PR #382](https://github.com/taejunyun1/Tasted_it/pull/382) backend 공개승인·권리/출처·사진gate·원본보존 병합 `3bc7758`: 최종4CI/독립리뷰, integration534·unit1627/53skip·실제취소UI2PASS. #359는검수UI/운영미완료로OPEN. #380/PR381 응답유실안내 `4c18dd4` 병합. #383모바일fallback·#384평가고정fixture 착수,0040포함복원재검증진행. 운영 배포/원격D1/실제메일 없음.

2026-11-13 · [PR #373](https://github.com/taejunyun1/Tasted_it/pull/373) auth href `75a462d`, [#377/PR #379](https://github.com/taejunyun1/Tasted_it/pull/379) guest 설명 `96996a8`, [#375/PR #378](https://github.com/taejunyun1/Tasted_it/pull/378) 합성 local D1 복원 `a34ce5a` 최종4CI/독립리뷰 후 병합. 복원67table/156row schema/data 일치(0040후 재검증 예정). #380/PR381 응답 유실 안내 검토, #359 최종 경합 회귀/검수UI 대기. 운영/원격/실제메일 없음.

2026-11-13 · 상세 정정 연결 [PR #374](https://github.com/taejunyun1/Tasted_it/pull/374) `3a1090c`, 제한 legal 진단 [PR #376](https://github.com/taejunyun1/Tasted_it/pull/376) `3ab7256` 최종4CI/독립리뷰 후 병합. #373 최신main통합 재CI, #377/PR379 수집 설명 정합·#375/PR378 합성복원 검토 중. #359 gate/원본보존 회귀 진행. 운영 배포/원격D1/실제메일 없음, #365 원인 UNKNOWN.

2026-11-13 · #365 재발 원인 분류를 위한 [PR #376](https://github.com/taejunyun1/Tasted_it/pull/376) 익명 공개 legal 실패 메타만 수집/3일 보존 검토·CI. 실제원인 미확정 유지, 로컬 오류주입은 진단검증이며 제품결함 재현 아님. #375 합성 local D1 백업/복원 예행 착수, #359 승인/원본 이벤트 보존·추천 소비처 gate 보완 중. 운영 배포/원격 D1/실제메일 없음.

2026-11-13 · [PR #372](https://github.com/taejunyun1/Tasted_it/pull/372) `b469063` 병합: guest 임시 저장·계정 선택 우선 원자 승계/실패 재시도, 장소 전환 P2 RED→GREEN·최종4CI/독립리뷰 통과. #359 backend/UI 진행; #373 legal smoke 재발은 #365 원인 진단 중, #374 기존 RSI unit timeout 재검증 중. 운영 배포·원격 D1·실제 메일 변경 없음.

2026-11-13 후속 · [#368/PR #372](https://github.com/taejunyun1/Tasted_it/pull/372) guest 저장·승계 CI/독립리뷰 중(장소 전환 실패 상태 P2 수정 중), [#371/PR #373](https://github.com/taejunyun1/Tasted_it/pull/373) 인증 href hydration 수정·로컬2/2, [#370/PR #374](https://github.com/taejunyun1/Tasted_it/pull/374) 상세 정정 대상 유지·로컬2/2 검토 중. snapshot `a01e6e8`; #359 승인 백엔드/검수 UI 구현 중. 운영 배포·원격 D1·실제 메일 변경 없음.

2026-11-13 후속 · [PR #366](https://github.com/taejunyun1/Tasted_it/pull/366) 정책 `8431113`, [#367/PR #369](https://github.com/taejunyun1/Tasted_it/pull/369) 공개 반응취소 `a01e6e8` 병합·각최종4CI/독립리뷰 성공. #359 backend/검수UI, #368 guest저장/승계 구현중. #370 상세정정 대상연결 준비. 운영 배포·원격D1/실제메일 변경 없음, #360 실제 사실 입력 OPEN.

2026-11-13 후속 · #359/#360 재개: [PR #366](https://github.com/taejunyun1/Tasted_it/pull/366) CST 승인·권리/출처·DEC 구현정책 검토/CI. backend(새0040)→reviewer/admin UI 순서, W03 [#367](https://github.com/taejunyun1/Tasted_it/issues/367) 추천취소·W04 guest 저장/승계 분리 구현 준비. 실제 개인정보/계약/실증 사실은 OPEN, 운영 배포/원격D1 변경 없음.

현재(2026-11-13): snapshot `ce841c1`. [PR #363](https://github.com/taejunyun1/Tasted_it/pull/363) 병합으로 [12/10 내부검수·실증준비 SSOT](https://github.com/taejunyun1/Tasted_it/blob/main/docs/plans/2026-11-13-cst-service-ssot.md) 지정. R4 #362 `2bf0f48` 실제두세대 PROMOTED·필수4CI/병합mainCI 성공. 지도 #356·운영Zod #361 선행 병합. P0: 리뷰어 승인·권리/직접사진 gate #359와 정책결정 #360. 운영 배포·실제 실증은 별도.

2026-11-13 · [PR #362](https://github.com/taejunyun1/Tasted_it/pull/362) 병합 `2bf0f48`: 원본 native image/pin 보존·앱/재현 fixture 분리, actual18.34초 두 세대 PROMOTED·실비0. 순서시험 입력 안정화 #364 포함·최종4CI·독립리뷰 통과. #328의 현재 회귀 해소, R5/실모델/운영 효과는 별도. PR363 SSOT 최종CI 진행, 운영 배포 없음.

2026-11-13 · [PR #362](https://github.com/taejunyun1/Tasted_it/pull/362) R4 최종903b918 실제18.34초·두 세대 PROMOTED/실비0·증거 지속보관. 단위/빌드 CI 통과, 통합CI 실패 원인 조사·smoke 진행 중(미병합). [PR #363](https://github.com/taejunyun1/Tasted_it/pull/363) 12/10 SSOT·하위 검수/원장·R4 이력 정정 검토 중. 운영 배포 없음.

2026-11-13 · [PR #361](https://github.com/taejunyun1/Tasted_it/pull/361) 병합 `64898aa`: 운영 Zod4.6.6 최소 패치·과대입력 RED→GREEN, unit1608/integration445·필수4CI·독립 리뷰 통과. Production audit0, 개발 포함46건 잔여. #356 `b1bc5b7` 포함. #357 R4 최종 actual·#354 계획 SSOT 진행, 운영 배포 없음.

2026-11-13 · [PR #356](https://github.com/taejunyun1/Tasted_it/pull/356) 병합 `b1bc5b7`: 지도/목록 전환의 검색조건·선택 보존, desktop/mobile 로컬2/2·필수4CI·독립 리뷰 통과. 운영 배포/라이브 확인은 별도. #354 계획 SSOT, #357 R4, #358/PR361 운영 Zod 패치는 진행 중.

2026-11-13 · [#354](https://github.com/taejunyun1/Tasted_it/issues/354) 12/10 내부 검수·실증 준비 SSOT/검수원장 작성. 선행 [PR #356](https://github.com/taejunyun1/Tasted_it/pull/356) 지도 조건보존·[PR #361](https://github.com/taejunyun1/Tasted_it/pull/361) 운영 Zod 패치 리뷰·CI 진행. [#357](https://github.com/taejunyun1/Tasted_it/issues/357) R4 현재 artifact mismatch 수정/검증 중. [#359](https://github.com/taejunyun1/Tasted_it/issues/359) 리뷰어 공개계약·[#360](https://github.com/taejunyun1/Tasted_it/issues/360) 정책 결정 추적. 운영 배포 없음.

2026-11-13 · [#354](https://github.com/taejunyun1/Tasted_it/issues/354): CST 원문 기준 12/10 상세 일정·요구사항/검수 SSOT 작성 중. 기준 소스 `471a3eb`. #328은 `d690b3d` 병합 확인; 현재 R4 집중 회귀116 PASS/실제 두 세대 재검증 진행. 원문 미확정 정책·콘텐츠·실증 인원은 결정 대기. 운영 변경 없음.

현재(2026-11-04): R4 [PR #328](https://github.com/taejunyun1/Tasted_it/pull/328) **병합 완료** `d690b3d` — 두 세대 감독기·fresh open·승격/rollback 회계·bounded 실패 telemetry. 실제 블로커 2건 해소(죽은 docker context → colima, root-gate FP 경계 → #334 `433589f`) 후 opt-in actual **COMPLETED/TWO_GENERATIONS_PROMOTED**. CF Sandbox lab worker 별도 배포(REMOTE 증거는 lab 전용, #331). 학생 감시·메일 중지 유지.

2026-10-22 · [#323](https://github.com/taejunyun1/Tasted_it/issues/323) native `5644efb` fix round1 독립 재검토 I1/I2 해제. 양 pipe EOF·현재 이미지 사례별 실행/자원/정리 검증 및 unit1387·타입/build PASS. 원본 실패·수정 대조군은 별도 보존, 과거 timeout 원인 UNKNOWN 유지. 다음은 합성 broker 응답·controller; R3 전체 PR/병합·운영 효과는 아직 미완료.

2026-10-22 · [#323](https://github.com/taejunyun1/Tasted_it/issues/323) R3 native `9d42306` 로컬 체크포인트: unit1375·타입/build PASS, 실제 전체 검사는 cleanup 시간초과로 BLOCKED. 별도32건 원인 수집에서 실패 미재현, 원인 UNKNOWN 유지. 추가 실행 중지·독립 task 리뷰 중이며 controller/PR/병합·실모델/운영 연결은 미완료.

2026-10-22 · [#323](https://github.com/taejunyun1/Tasted_it/issues/323) native 후보의 실제 API·로그 우회 반례 차단 및 RED→GREEN/무수정 경로 확인. 최종 캠페인의 cleanup 불확실성은 성공으로 세지 않고 보존했으며, 제한 변경 없이 실패 단계 진단과 검증을 진행한다. Task3 독립 리뷰·controller·R3 PR은 대기; 실모델/운영/학생 변경 없음.

2026-10-22 · [#323](https://github.com/taejunyun1/Tasted_it/issues/323) native 시작 실패 원인 확인: 경량 이미지에 시스템 CA가 없어 TLS 초기화가 실패했다. 고정 Node 내장 공개 CA145개 보완 후 같은 두 시작·종료 대조 검증 통과(후보 실행0). 날짜/flags/격리·한도는 동일하며 실제 후보·로그 거절·전체 회귀 검증은 계속한다. 운영/학생/실모델 변경 없음.

2026-10-22 · [PR #325](https://github.com/taejunyun1/Tasted_it/pull/325) 병합 `741e919` / #324 닫힘: exact-date 개발 runtime pin·unit1137/Workers integration430·독립 최종 리뷰·필수 CI4잡 PASS. 병합 main CI39736474205도 4잡 SUCCESS. #323은 최신 main 반영·새 native 이미지/실측 재개. 운영 배포/학생/실모델 변경 없음.

2026-10-22 · [PR #325](https://github.com/taejunyun1/Tasted_it/pull/325) 공개: 개발용 workerd1.20261022.1 pin·정확한 목표일08-05 검증. focused32/unit1137/Workers integration430·타입/build·task 리뷰 통과, 최종 리뷰·최종 head CI 확인 중. 운영 배포/학생/실모델 변경 없음; 병합 후 #323 native 이미지 재준비.

2026-10-22 · [#324](https://github.com/taejunyun1/Tasted_it/issues/324) 개설: R3 native 준비에서 잠금 workerd 최대지원일07-30이 목표08-05보다 오래된 점 확인. 별도 feature PR로 기존 개발 엔진만 현재 안정1.20261022.1에 고정·실제회귀/CI 검증 후 #323 재개 예정. 날짜하향·광범위업그레이드·운영/학생/실모델 변경 없음.

2026-10-22 · [#323](https://github.com/taejunyun1/Tasted_it/issues/323) R3 `2db9c84`: 공통 container backend 추출·독립 리뷰 PASS, unit1304·타입/build·실제 격리 회귀 통과. 모의 응답 오류 분류의 작은 호환성 차이는 최종 검토에 기록. 기존 Node 제약 보존, 별도 native 실행기 구현 재개. 실제 native 이미지/실모델/운영 성공은 후속 gate; dev 감사35건 유지.

2026-10-22 · [#323](https://github.com/taejunyun1/Tasted_it/issues/323) R3 `f8dfc17`: 격리/broker 및 공통 oracle 추출 task 리뷰 PASS. oracle68·기존 native 포함98·전체1259·타입/build PASS. 다음은 실제 후보 source를 별도 컨테이너/workerd에서 실행하는 단계; pure grade만으로 실행/복구 증명 불가. 실모델·운영·학생 변경 없음, dev 감사35건(prod0) 유지.

2026-10-22 · [#323](https://github.com/taejunyun1/Tasted_it/issues/323) R3 격리·합성 broker `cd4871c`: unit1191·실제 Docker/native69·타입/build 통과, 독립 task 리뷰 중. local Unix 대상 고정·자원/파일/네트워크 차단·PID1 수명 제한·모호한 사용량 전체 예약 보존 검증. 기존 dev 감사35건(prod0) 유지. 실모델·운영 복구·자기개선 효과는 아직 미확인.

2026-10-22 · R2 `e13a620` main CI39728379744도 4잡 SUCCESS. [#323](https://github.com/taejunyun1/Tasted_it/issues/323) R3는 격리/fake broker → 의미 보존 oracle 추출 → 별도 native 후보 실행 → 통제된 복구 순으로 세분한다. 고정 Node image·최소 trusted build context·후보 network/mount/credential0·worst-cost pool·실제 탈출/오류 검증을 gate로 명시. 실모델·운영/학생 변경 없음.

2026-10-22 · [#321](https://github.com/taejunyun1/Tasted_it/issues/321) 닫힘 / [PR #322](https://github.com/taejunyun1/Tasted_it/pull/322) 병합 `e13a620`: R2 native30/unit1135/typecheck/build/task·final 리뷰/최종 CI4잡 PASS. [#323](https://github.com/taejunyun1/Tasted_it/issues/323) R3 격리·fake broker 단계 시작. 아직 실모델·운영 복구·자기개선 효과 증거는 아니며 기존 학생/감시는 유지.

2026-10-22 · [PR #322](https://github.com/taejunyun1/Tasted_it/pull/322) R2 task/최종 리뷰 PASS, 필수 CI 확인 중. [#323](https://github.com/taejunyun1/Tasted_it/issues/323) R3 로컬 격리·fake broker·합성 복구의 담당/범위/자원·개인정보·복원 기록; R2 gate 이후 구현. 실모델·운영/학생 변경 없음.

2026-10-22 · [#321](https://github.com/taejunyun1/Tasted_it/issues/321) / [PR #322](https://github.com/taejunyun1/Tasted_it/pull/322) R2 고정 native 평가기: 실제 workerd RED/GREEN·거짓 PASS 거절·split 검증. focused30/unit1135/타입/build/task review PASS, 최종 리뷰·CI 확인 중. 로컬 합성 한정, 임의 후보 실행·실모델·운영·학생 변경 없음.

2026-10-22 · [PR #305](https://github.com/taejunyun1/Tasted_it/pull/305) 설계 채택 병합 `18c88ae`: 문서6개·독립 리뷰·필수 CI4잡 통과. R1 #320 병합 후 main CI도 최종 PASS(합성 seed SQLITE_BUSY 재실행). [#321](https://github.com/taejunyun1/Tasted_it/issues/321) R2 고정 native 평가기 구현 중. R2–R6의 실제 복구·자기개선·실모델·운영 검증은 단계별 증거가 필요하며 아직 완료 아님.

2026-10-22 · 설계 [PR #305](https://github.com/taejunyun1/Tasted_it/pull/305) 최신 main 동기화·문서 독립 리뷰 통과, CI 확인 중. R1 병합 후 smoke 1건은 합성 로컬 DB seed SQLITE_BUSY이며 재검사 중. [#321](https://github.com/taejunyun1/Tasted_it/issues/321) R2 고정 native 평가기 범위·담당 등록. 사용자 요청에 따라 단계별 구현·검증·병합을 계속한다. 운영/실모델/학생 변경 없음.

2026-10-22 · [#319](https://github.com/taejunyun1/Tasted_it/issues/319) 닫힘 / [PR #320](https://github.com/taejunyun1/Tasted_it/pull/320) 병합 `b489b66`: 계획 #305의 R1 사건·계보, 로컬 원장/예약 예산, 승인 기억 조회 구현. unit1106·신규129·타입·최종 PR CI4잡 PASS, 독립 전체 리뷰 PASS. 운영자 종료/복구 분리 보완 완료. 운영 배포·실모델·학생 변경 없음. 다음은 R2 고정 평가기이며 R2–R6은 별도 범위. 기존 개발 의존성 감사35건(prod0)은 PR에 기록.

2026-10-20 · #317 / PR #318 병합 `027516a`·배포 완료. Cloudflare 저장 로그100%와 비실시간 사후 조회 확인, CI4잡·운영 자검6/6 PASS. 기존 초대·56과제 보존. 정기 감시/로컬 수집 중지 유지, 현재 플랜 보관7일.

2026-10-20 · #317 / PR #318 (`bf57b5f`): Cloudflare 저장 로그 수집률100% 설정 검증 중. 정기 감시/로컬 collector는 중지 유지, 기존 계정·초대·56과제 보존.

2026-10-20 · #315 / PR #316 병합 `71c2846` 및 운영 배포 완료. CI 4잡·C/D의 저장소 차단/새 탭 로그인 복귀·운영 자검 6/6 PASS. 기존 링크·56과제 보존. 배포 전 A/B 실제 수락 확인, 과제 상세 열기/제출은 감시 중.

2026-10-20 · #315 / PR #316 (`543878f`): 초대 자동 복원 20회귀 통과. 기존 로그인 요소 테스트의 button 역할을 보정해 1회귀 추가 통과, 최종 CI 재검증 중. 초대·56과제 보존.

2026-10-20 · #315: 로그인 전 초대 정보를 암호화된 짧은 수명 쿠키로 전달하는 핫픽스 검증 중. 기존 링크·좌석·56과제 보존, 실제 학생 기기 원인은 별도 확인 중.

2026-10-20 · #313/#314 추가 진단: 합성 C/D 계정의 로그인→수락→자기 QA 상세 12조건(Chromium/WebKit) 확인. 저장소 차단·별도 탭에서 로그인 후 초대 복원 단계가 끊기며 링크 입력으로 회복됨을 재현. 운영 초대·좌석·56과제 보존. 실제 학생 기기와 Google 외부 인증 조건은 미확정.

2026-10-20 · #313 / [PR #314](https://github.com/taejunyun1/Tasted_it/pull/314) 병합 `33bb068`: 로그인 후 초대 정보 누락 시 기존 링크 붙여넣기 복원. 필수 CI 4잡 PASS. 0039 및 사용자 승인 B 기존·신규 링크 유지 반영, 배정56건 보존. Worker `3063bc5c-134d-4a96-89c1-5b62056cf160` 배포·실제 복원 UI·운영 RSI 6/6 PASS. 실제 학생 수락·과제 열기는 별도 감시 중.

## 2026년 10월 19일 학생 과제 배정

2026-10-19 18:07 KST · [#297](https://github.com/taejunyun1/Tasted_it/issues/297): 사용자 지시로 관리 화면에서 첫 과제 12건을 등록한 뒤 A·B 우선으로 총 56건까지 확대했다. A·B 각각 점포 25건+QA 1건, C·D QA 2건씩이며 각 짝이 교차 확인한다. 점포 50개 중복 0, 전부 OPEN. 기존 초대4개·좌석·원래 전달 파일은 동일하다. 실제 학생 수락·제출·확인은 아직 0이며 배정 완료를 참여 실적으로 보지 않는다. 코드·배포 변경 없음(main cf1f406).

A·B는 첫 점포3건과 QA부터 제출하고 잔여22건을 진행한다. 매일18시 읽기 확인은 의미 있는 변화·필요 조치만 알린다.

이 위키는 진행 스냅샷이다. 승인 원본은 병합 PR과 저장소 운영 문서이며 실제 운영 관찰과 구분한다.

- 승인 SSOT: [병합 PR](https://github.com/taejunyun1/Tasted_it/pulls?q=is%3Apr+is%3Amerged)
- 변경 이력: [docs/main-change-history.md](https://github.com/taejunyun1/Tasted_it/blob/main/docs/main-change-history.md)
- 협업 규칙: [COWORK.md](https://github.com/taejunyun1/Tasted_it/blob/main/COWORK.md), [AGENTS.md](https://github.com/taejunyun1/Tasted_it/blob/main/AGENTS.md)

스냅샷 2026-10-15. `origin/main` [`cf1f406`](https://github.com/taejunyun1/Tasted_it/commit/cf1f406c21f7e9669799bfa875d0862931b5d9c3). 저장소 Private.

## 현재 상태

#300·#301·#302·#303 병합·PR/main CI SUCCESS. Worker `9b1c310c-5627-4964-bc06-b9b997c17051`에 main 표준 설정 배포. 기존 Resend의 미검증 발신 도메인 설정을 사용자 승인 범위에서 복구하고 **실제 수신·인증 링크·정상 로그인 PASS**를 확인했다. 임시 메일 도메인 복구 기능은 다시 꺼짐이며 ADMIN HTTP404다.

학생 A~D 초대·좌석8행과 개별 전달 파일5개는 변경 없이 유지했다. 학생 전체 가입/수락/분류/교차 확인은 #299의 격리된 4계정 시험에서 PASS였으며 이번에는 운영의 실제 메일 전달을 별도로 확인했다. 실제 학생 참여와 계획 건수의 실적은 아직 발생한 것으로 간주하지 않는다.

15:47 KST(06:47 UTC) 정기는 6개 경로 status0으로 FAIL을 확인했다. #302·#303 수정과 병합 main 배포 후 2026-10-15 16:15:58.898 KST(07:15:58.898 UTC)의 기존 ADMIN 수동 6개 경로 검사는 PASS다. 2026-10-15 21:47:07 KST(12:47:07 UTC) 실제 Cron 이벤트는 성공이며, 21:47:09.271 KST(12:47:09.271 UTC) `rsi-scheduled` 감사도 trigger=scheduled·actor=NULL·ok=true·failed=0, 6/6 PASS다. A~D 초대/좌석8행과 전달 파일5개는 기준선과 동일하며 읽기 점검 rows_written=0이다. 한 차례 후속 확인은 완료하여 예약을 종료했다. 기존 cron·토큰·사진/AI 스위치는 유지했다.

RSI 명칭 보완과 후속 계획: [#304](https://github.com/taejunyun1/Tasted_it/issues/304) / [PR #305](https://github.com/taejunyun1/Tasted_it/pull/305): 기존 정기6경로 PASS의 명칭을 운영 헬스체크로 한정하고 에이전트 절차 수준 RSI 구현 계획을 제안했다. 원인 분석·격리 수정·고정 검증·성공/거절 기록·자기 알고리즘 수정·다음 세대 반영, A0/A1/A2 대조와 F1/F2·두 세대 효과 검증, R1–R6·8개 작업을 정의한다. 문서6개 변경이며 구현/실모델/운영 연결은 HOLD다. 학생 초대와 현재 서비스는 유지한다.

## 인수와 남은 일

- [#297](https://github.com/taejunyun1/Tasted_it/issues/297): 학생 운영 인수 추적. 별도 운영 ADMIN·A~D 미사용 초대4개·제한 권한·최종 학생 운영 문서 준비 완료. 첫 주 56건 배정은 완료했고, 실제 학생의 참여형태·수락·첫 결과는 담당자가 확인한다.
- [#290](https://github.com/taejunyun1/Tasted_it/issues/290): 공개 베타·개인정보·운영자 정보와 소유자 GO 잔여 조건. 이번 메일/학생 운영 검증이 출시 GO를 대신하지 않는다.
- 업로드 AI 검사는 도입 검토안이며 Workers AI·사진 스위치는 유지한다. RSI Stage2의 결과 보존/실패 전달과 Stage3의 기존 ADMIN 수동 6개 경로만 한정 GO, 나머지는 HOLD다.
- 열린 계획 [PR #305](https://github.com/taejunyun1/Tasted_it/pull/305), 최종 head `3999931`의 [최종 PR CI](https://github.com/taejunyun1/Tasted_it/actions/runs/38748550855) 네 잡 SUCCESS. [main CI](https://github.com/taejunyun1/Tasted_it/actions/runs/38697389884) SUCCESS. 자격증명과 실제 초대 원문은 비공개 로컬 전달물에만 보관한다.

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

2026-10-20 · #307: 인증 성공 후 학생 초대 미연결 흐름 재현, 복귀/안내 수정 검증 중. 초대·56건 배정 보존. 과거 Worker 로그 API는 현재 권한으로 403.

2026-10-20 · #307 / PR #308: 학생 초대 복구 수정 `ba8d464`, 로컬 962 unit + 409 integration + 데스크톱/모바일 6건 통과. 필수 CI 대기.

2026-10-20 · #307 / PR #308 병합 `8c9baec` 및 운영 배포 완료. CI 4개·live 자검 6경로 통과. 초대 4·과제 56 보존, 실제 수락 0건.

2026-10-20 · #309: 초대 수락 중 세션 소실 시 내부 .data 주소를 로그인 복귀 경로로 쓰는 결함을 운영 합성 POST와 브라우저로 재현. 수정 검증 중.

2026-10-20 · #309 / PR #310 (`7dccb15`): 초대 수락 도중 세션 소실 시 화면 복귀 수정. unit 963 / integration 411 / Chromium·WebKit 4건 통과, CI 대기.

2026-10-20 · #309 / PR #310 병합·배포 `a807688`. 세션 소실 수락 POST의 화면 복귀를 운영에서 확인, CI 4개·자검 6경로 통과. 원래 초대·56과제 보존.

2026-10-20 · 학생 로그 조사: 기존 대시보드 세션에서 저장 로그 조회 확인. 샘플링 누락으로 특정 수락 POST 원인 미확정; 기존 초대·56과제 보존.

2026-10-20 · #311 / PR #312: 학생 수락 실패의 제한된 감사 보존 구현, CI 검증 중. 기존 초대·배정은 보존.

2026-10-20 · #311 / PR #312 병합·운영 배포 a7429d6. 제한된 수락 실패 감사 저장 및 운영 자검 확인. 기존 초대·56과제 보존.

- 2026-10-22 · #323: bounded 합성 응답 fixture `0ddda034` 독립 spec/quality 리뷰 통과, focused99/전체unit1418/typecheck/build PASS. 다음 controller 5파일 순차 구현 중; 실제 모델·운영·학생 변경0, R3 PR/병합은 미완료.

- 2026-10-22 · #323: 합성 복구 controller `4f7bac0` 구현, 최종 실제 격리 PR_READY 흐름/집중15/typecheck PASS. 전체unit1430/build와 확장실행17은 앞선 검증으로 구분; task 독립 리뷰 진행 중. 실제 모델·운영 변경0, PR/병합 미완료.

- 2026-10-22 · #323 controller task 리뷰 `4f7bac0`: Important3건으로 수정 필요. 미검증 manifest 차단 분류·NO_CHANGE 종료와 stop 일관성·receiver 원인 판정을 같은 5파일 fix round1에서 보강한다. 기존 실제 실행 결과는 보존, PR/병합 대기.

- 2026-10-22 · #323 / PR #326: controller fix `b00239e` 지적3건 재검토 해제, 최종 실제 격리 흐름/집중33/typecheck/build PASS. 이력 포함 head `40071ac`에서 R3 전체 최종 리뷰·필수4CI 진행; 실모델·운영 성공 주장 없음.

- 2026-10-22 · #323 / PR #326: R3 최종 리뷰 Critical0/Important0, 문서 Minor1 수정 `1d35a73` scoped 재검토 해제. 이전 head `40071ac` 필수4CI 모두 성공; 최종 head4CI 대기 후 병합 예정. 기존 실패/UNKNOWN·실제/합성 구분을 보존한다.

- 2026-10-22 · #323 / PR #326 병합 `e075ca666db40a08de1387bdc67fa2a19b2bcc5d`: R3 로컬 격리·fake broker·합성 복구 완료, task/전체 리뷰 및 최종4CI 통과. main CI `39795420619` 대기. 원격 feature 삭제·로컬 Archive/자료 보존·작업공간 정리 완료. R4–R6 후속, 실모델/운영 효과 미확인.

- 2026-10-22 · R4 Issue #327: `e075ca6` 기반 분리 작업공간·소유 범위 등록, frozen install/기본unit1451 통과(51skip). 세대 생성·예산·승격 계약 읽기 전용 사전 검토 중이며 코드 구현 전이다. R3 main CI `39795420619`도 확인 중.

- 2026-10-22 #327: R3 병합 e075ca6의 main CI 4잡 성공 확인. R4 사전 계약 확정·순차 구현 시작(동일 원장 목적 분리/세대별 공유 한도, 로컬 가짜 모델만).

- 2026-10-23 [PR #328](https://github.com/taejunyun1/Tasted_it/pull/328) 초안 / #327: R4 회계 계약8d709f4 독립 리뷰 승인, 집중126·전체1478 통과/51skip·타입 통과. 공통 실제 repair core 구현 중; 두 세대 actual 검증·최종리뷰·CI·병합은 미완료. 로컬 fake만.

- 2026-10-23 #327 / [PR #328](https://github.com/taejunyun1/Tasted_it/pull/328): 중간 회계 head8d709f4 필수CI4잡 SUCCESS. 공통 core·승격·두 세대 actual 수용·최종리뷰·최종headCI는 별도 진행 중이며 아직 병합하지 않음.

- 2026-10-23 #327 / [PR #328](https://github.com/taejunyun1/Tasted_it/pull/328): 공통 실제 repair core d07803b 독립 명세·품질 승인(C0/I0/M0). 전체1493통과/51skip(a985), 최종집중51통과/5skip·타입(d078). 원본manifest 보존, 새headCI대기·promotion 구현 시작. 실모델/운영/학생 변경0.

- 2026-10-23 · #329 / [PR #330](https://github.com/taejunyun1/Tasted_it/pull/330): 고정 checkpoint `e232f37`의 한정 진단1회 CONTROL_OBSERVED(3컨테이너/19명령/6요청·EOF·정리 확인, NO_CHANGE 대조군). 과거 timeout 미재현·원인 UNKNOWN. 최종 task/branch 리뷰·최종 CI·병합 대기; PR330 완료 뒤 대기하며 R4 후속0.

- 2026-10-23 · #329 / [PR #330](https://github.com/taejunyun1/Tasted_it/pull/330): `947c81e` CI4잡 PASS. 최종 리뷰 Important1(host read-pipe 오류의 close0 성공 경로) 확인, 기존 UNAVAILABLE 실패 차단의 단일 수정 wave 진행. 실제1회는 수정 전 checkpoint 증거로 보존·재실행0. 수정 후 scoped 재검토·최종HEAD CI4·병합 뒤 대기; R4 HOLD.

- 2026-10-23 · #329 / [PR #330](https://github.com/taejunyun1/Tasted_it/pull/330): `76b7251` read-pipe 오류 실패 차단 보완·focused163/47skip·형 검사 PASS, 최종 scoped 리뷰 I1 ADDRESSED/신규 C0I0M0. 정확HEAD CI39829966822 3잡 PASS·브라우저 설치 대기. 수정 전 actual은 별도 보존·추가0; 최종 CI·병합 후 대기/R4 HOLD.

- 2026-10-23 · [PR #330](https://github.com/taejunyun1/Tasted_it/pull/330) squash 병합 `d361cf9` / #329 닫힘. read-pipe 실패 차단·최종 리뷰 신규0·정확HEAD CI4 PASS. 자료 비공개 보존·로컬 Archive·작업공간 정리 완료, main CI39832761839 확인 중. 수정 전 단일 actual·과거 UNKNOWN을 보존하며 R4 후속은 시작하지 않고 완료 후 대기.

- 2026-10-23 · [PR #330](https://github.com/taejunyun1/Tasted_it/pull/330) 병합 `d361cf9`: feature CI39829966822와 main CI39832761839 모두4잡 COMPLETED/SUCCESS. 최종 I1 수정·scoped 리뷰 통과, 자료·로컬 Archive 보존 및 기본 main 정리 완료. 요청대로 이 단계에서 대기; R4 #328 HOLD·새 actual/운영 배포/학생 감시 재개0, 과거 원인 UNKNOWN 유지.

- 2026-11-04 · #327 / [PR #328](https://github.com/taejunyun1/Tasted_it/pull/328): R4 두 세대 감독기·fresh open·승격/rollback 회계와 bounded 실패 telemetry를 `7d6133c`로 푸시(8커밋). 10-23 승인된 새 버전 actual 진단1회는 baseline 인증리다이렉트 회귀+`RSI_SANDBOX_CLEANUP`/`RM_TRANSPORT/TIMEOUT`으로 BLOCKED(호출2·합성정산4352·승격0·gen2 미시도). 첫 흐름(EVIDENCE_UNKNOWN)과 함께 두 실제 흐름 모두 BLOCKED라 actual 수용 HOLD. unit1561/52skip·타입/build·prod audit0이며 근본원인·재시도 범위는 #327 조율 선행. 최종 head CI·전체 리뷰 대기, 실모델·운영·학생 변경0.

- 현재 production `aaecf123`: #606 Instagram 장소 사진 embed 반영, 신규 공개 장소 상세 정상. P0는 B17 quota cutover와 CREATE/LINK NAVER 검수.

- 현재 production `7e0f417a`: #607 공공데이터 sync 재개 우선순위 반영. 다음 maintenance에서 REST_CAFE PENDING backlog 재개 확인 필요.
- 2026-12-07 · #647–#651: visual source discovery를 production에 배포. NAVER link 방식은 첫 241곳에서 usable place link 0건이라 중단하고, Kakao exact/branch+100m 단일 후보 방식으로 전환. 현재 bounded scan 진행 중, evidence만 수집.
- 2026-12-07 · PR #652 `e68a1a4`: Kakao visual registry 812건 배포. 공개 2,770곳 중 visual coverage 2,081곳, non-intake uncovered 689곳으로 축소. intake uncovered 0 유지.
- 2026-12-07 · PR #665–#668: Kakao Blog visual 267곳 추가 배포. strict/Tier B/link-only scan 완료, relaxed scan 250곳 재측정 완료(`LIKELY`29·`MATCHED`0). PR #669 `청매곰탕` 1곳 CI 중.
