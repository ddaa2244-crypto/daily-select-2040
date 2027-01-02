# daily-select-2040 · 오늘의 선택 2040 (통로 7 · 웹 큐레이션 허브)

2040 여성(20~40대)을 위한 한국어 주간 생활 큐레이션 랜딩페이지입니다.
기존 `blue-ocean-tools` 저장소·도메인·디자인·추적과 **완전히 분리**된 신규 GitHub Pages 사이트입니다.

## 2026-12-25 추가 — 블로그 연재 07~22호 64선 (`#series`)
- 네이버 블로그 `dailyselect2040` 연재 **07~22호 16호 · 64개 상품**을 허브 우회 랜딩 슬롯으로 추가(정적 HTML).
- 앵커: 호수 `#ep07`~`#ep22` (`details.ser-issue`) · 상품 카드 `#ep07-1`~`#ep22-4` (`article.ser-card`) — 딥링크로 열면 해당 호가 자동 펼침·스크롤.
- 구성: 검색 입력(`#serSearch`, 상품명·역할·스펙·이런 분께·아쉬운 점) · 필터 7종(전체 64 / 고가 특집 12 / 1~5만 원대 52 / 가전·주방 16 / 살림·인테리어 20 / 스마트·디지털 8 / 케어·웰니스 20) · 호수 바로가기 칩 16개 · 전체 펼치기(`#serToggleAll`).
- 모든 호는 기본 접힘(open 속성 없음). 검색어·필터가 있을 때만 맞는 호를 자동 펼침.
- **링크 상태**: 64개 상품의 쿠팡 파트너스 링크는 아직 발급 전 → 각 카드에 `링크 업데이트 예정` 배지(`.ser-pending`) + `<button class="ser-cta is-pending" data-link-ready="0">쿠팡 링크 업데이트 예정</button>`(클릭 시 토스트, 외부 이동 0). 일반 쿠팡 링크로 대체하지 않음.
- 상품 사진: `assets/series/epNN-K.jpg` 64장(납품 ZIP `02_사진` 실사를 560×560 JPEG로 contain 정규화, `object-fit:contain`, 비율 깨짐 0).
- 데이터·빌드: `work/daily-select-2040-build/series-07-22.json` ← `build_data.py`(ZIP 해제본 `work/ds2040-07-22-extract/` 파싱) → `build_section.py`(섹션 HTML) → `patch_hub.py`(index.html 주입, 멱등) · `build_llms.py`(llms.txt) · `verify_hub.py`(Playwright 46항목).
- 납품 HTML 링크 대조: ZIP 3종의 `01_본문.html` 허브 링크 80/80이 루트(`…/daily-select-2040/`)만 사용(앵커 0) → 불일치 없음. 추후 앵커 링크(`…/#ep07`)로 바꿔도 그대로 동작.
- `llms.txt` 신설(GEO), `sitemap.xml` lastmod 2026-12-25.
- 검증 기록: `work/daily-select-2040-build/screenshots/verify-local.json` · `verify-live.json`(46/46 PASS) · `live-1280.png` · `live-390.png`.

## 2026-12-27 추가 — 통합 검색 (`#quick-search`) + 최신 영상·글 6편 26선 (`#recent-channels`)
- 상단(hero 위) **‘방금 보신 영상·글 바로 찾기’** 통합 검색 `#quick-search`: 최근 영상·글 26선 + 연재 64선 + 이번 주 25선 = **115선**을 상품명·에피소드 번호(`GM38`, `GM39`, `GM40`, `롱폼3호`, `티스토리1`, `김밥`, `홍삼`, `가습기`, `아로마티카`, `화장지`)로 즉시 필터하고, 결과 목록의 `#anchor` 클릭으로 해당 카드에 원클릭 점프(연재 카드는 접힌 호 자동 펼침·필터 초기화). 퀵 점프 칩 5개(`🎬 쇼츠 GM38~40` · `📺 롱폼 3호` · `📝 티스토리 /1·/2` · `📗 연재 EP.07~22` · `⭐ 이번 주 25선`). 기존 연재 검색창 `#serSearch`와 값 미러링.
- 신규 섹션 `#recent-channels` (연재 섹션 뒤 · 시즌 캘린더 앞) — 실측 링크만 사용, 추정 URL 0건:
  - `#gm38` 편의점 김밥 12종 — 대표 4종(쿠팡 링크 연결) + 유튜브 쇼츠 `uBS3v8R5G7Y` · 인스타 `DhZTMLPzxpP` · 틱톡 `7723441982348987649` · 스레드 `DhZVys9lET2`
  - `#gm39` 카페 차음료 12종 — 대표 4종 + 유튜브 `ZtJmUy8iW9o` · 인스타 `DhaPVP4TZtd` · 틱톡 `7723576874915368198` · 스레드 `DhaRuIoE0Xm`
  - `#gm40` 어린이 홍삼 10종 — 대표 4종 + 유튜브 `VP8rg4w6WLw` · 인스타 `Dhb5t7vzjkh` · 틱톡 `7723813834288336129` · 스레드 `Dhb65V0kzo3`
  - `#lf03` 롱폼 3호 가습기 13종 비교 — 유형별 대표 4종 쿠팡 링크 + 유튜브 롱폼 `https://youtu.be/Eqdi1Q92uQY`
  - `#ts01` 티스토리 `/1` 겨울 두피 홈클리닉 5종 · `#ts02` 티스토리 `/2` 생활 소모품 5종 — 2026.12.27 쿠팡 파트너스 단품 링크 10종 발급·검증 후 **‘쿠팡 최저가 확인’ + ‘티스토리 원문 보기’**(`https://dailyselect2040.tistory.com/1` · `/2`). ts01-5 피젠트는 19,900원(12.27 확인)으로 정정, ts02-4 프릴은 실제 판매 단위 1L×2개로 제목 보정, ts02-5 바세린은 연결 판매글 기준 9,500원·리뷰 271로 정정
- 카드 앵커: `#gm38-1`~`#gm40-4` · `#lf03-1`~`#lf03-4` · `#ts01-1`~`#ts01-5` · `#ts02-1`~`#ts02-5`. 이번 주 25선 카드에도 `id="pick-<slot>"`(예: `#pick-beauty-01`) 부여 → 통합 검색 결과에서 점프.
- CSS·커버: `assets/recent/{gm38,gm39,gm40,lf03,ts01,ts02}.webp` (실제 4:5 / 16:9 / 1200×630 커버를 480~640px WebP로 경량화).
- 보존: `#picks` 25선 · `#series` 64카드 · `#archive` · GA4(`coupang_click` placement에 `recent` 추가) · 대가성 고지 `AF1108222` · `#av1223` · SEO/GEO 메타·JSON-LD 그대로. `llms.txt`에 최신 영상·글 26선·통합 검색 추가, `sitemap.xml` lastmod 2026-12-27.
- 패치·검증: `work/daily-select-2040-recent-2026-12-27/patch.py` · `verify_recent.py`(57/57 PASS, 1280·390 가로 넘침 0, 콘솔·페이지 에러 0) · `coupang-link-check.json`(실링크 41/41 `HTTP 302` + `lptag=AF1108222` + `subid=dailyhub2040`).
- **2026-12-27 후속(티스토리 /1·/2 쿠팡 10종 링크 반영)**: `#ts01-1~5`·`#ts02-1~5`의 `rc-pending`을 발급된 `<a class="rc-cta is-ready" … data-coupang-slot="tsNN-K">`로 교체(26선 쿠팡 링크 26/26), 통합 검색 결과 390px 잘림 CSS 보정(`.qs-hit-list > li{min-width:0}` · 모바일 `.qs-hit-name` 2줄 줄바꿈 · `grid-template-columns:minmax(0,1fr)`), 한 줄 이유(`rc-role`)·근거 박스(`rc-fact`) 가독성 상향. 검증 기록: `work/coupang-ts01-02-2026-12-27/`(`links.json` · `verify.json` 10/10 · 스크린샷).

### 2026-12-28 아침 추가 — 최신 영상·글 `GM42`·`GM43` (`#gm42`·`#gm43`)
- `#recent-channels` 안 `#gm41` 뒤에 **`#gm42` 겨울방학 여행 어린이용 캐리어 13종**(`data-rc="gm42"` · 커버 `assets/recent/gm42.webp` 480×600)과 **`#gm43` 연말 간식 밀크초콜릿 15종**(`data-rc="gm43"` · 커버 `assets/recent/gm43.webp` 480×600) 블록을 선배포(RULES §11). 카드 앵커 `#gm42-1`~`#gm42-4`·`#gm43-1`~`#gm43-4`, data-qs-tag `GM42`·`GM43` → 통합 검색 인덱스에 자동 포함(최근 영상·글 **9편 · 38선**, 통합 검색 **127선**).
  - GM42: 01 지아지조 키즈라이드 유아 캐리어 VER 2 S 20인치, 옐로우(76,000원) → `https://link.coupang.com/a/jNiMWKR6lg` · 02 아이코지 PVC 강화소재 여행용 캐리어 보호 커버(6,490원, 대체) → `https://link.coupang.com/a/jNi1B1avkq` · 03 실리콘 캐리어 바퀴 커버 8p 세트 그레이(4,690원, 대체) → `https://link.coupang.com/a/jNi8opWWgC` · 04 보니온 캐리어 네임택 5p(6,110원) → `https://link.coupang.com/a/jNi93XHW1c`
  - GM43: 01 도브초콜릿 밀크 228g(8,730원·10g당 383원, 대체) → `https://link.coupang.com/a/jNjeRXoWku` · 02 락앤락 클래식 직사각 밀폐용기 2.3L(6,400원) → `https://link.coupang.com/a/jNjgjEdwyW` · 03 코코아 파우더 D-11-S 1kg 무가당(23,920원·500g당 11,960원, 대체) → `https://link.coupang.com/a/jNjjtDAubs` · 04 샤오미 미지아 블루투스 온습도계 2(7,030원) → `https://link.coupang.com/a/jNjld0sWFU`
- 시험 출처: 서울YWCA 「비교공감 제2025-8호」 어린이용 캐리어 13종(2025-03-25) · 대전충남소비자연맹 「비교공감 제2023-6호」 밀크초콜릿 15종(2023-05-16) · 기준일 2026.12.26 · 링크 `work/2040-gm41-43-upload/links.json` GM42·GM43(12-26 18:45 발급) · 패치: `work/2040-gm42-upload/hub_patch_gm42_43.py`. 채널 링크는 `11:30`·`20:15` 발행 후 `#gm42-channels`·`#gm43-channels`에 반영 예정.
- 채널 공개(GM42 · 2026-12-28 11:50~12:03 KST): 유튜브 쇼츠 `zD5Zs4rO8kw` · 인스타 릴스 `DhedmwhTDOr` · 틱톡 `7724183943561366836` · 스레드 `DhefQWgFLC3` (고정 답글 `DhefURXFHbc`) — 발행 기록 `work/2040-gm42-upload/UPLOAD-RECORD.md`.
- 채널 공개(GM43 · 2026-12-28 20:22~20:35 KST): 유튜브 쇼츠 `2uxjKl8ATcg` · 인스타 릴스 `DhfZURbzk--` · 틱톡 `7724316188918009140` · 스레드 `DhfaCZ9k8hb` (고정 답글 `DhfaHEikwsl`) — 발행 기록 `work/2040-gm43-upload/UPLOAD-RECORD.md`.

### 2026-12-29 추가 — 최신 영상·글 `GM44`·`GM45` (`#gm44`·`#gm45`)
- `#recent-channels` 안 `#gm43` 뒤에 **`#gm44` 실내 빨래 건조 4종**(`data-rc="gm44"` · 커버 `assets/recent/gm44.webp` 480×600 · 실사 4장 콜라주)과 **`#gm45` 메이크업 브러시·퍼프 세척 4종**(`data-rc="gm45"` · 커버 `assets/recent/gm45.webp` 480×600 · 실사 4장 콜라주) 블록을 선배포(RULES §11). 카드 앵커 `#gm44-1`~`#gm44-4`·`#gm45-1`~`#gm45-4`, data-qs-tag `GM44`·`GM45` → 통합 검색 인덱스에 자동 포함(최근 영상·글 **17편 · 76선**, 통합 검색 **165선**).
  - GM44: 01 코멧 이동접이식 빨래건조대 특대형 혼합색상 1개(27,550원) → `https://link.coupang.com/a/jRNCvy2mYe` · 02 캐리어 공식인증점 미니제습기 원룸 소형 저소음 실내건조 8L CDHC-080AONWOYH(152,000원) → `https://link.coupang.com/a/jRNEt5XY4a` · 03 르젠 프리미엄 저소음 BLDC모터 발터치 리모컨 키높이 서큘레이터 LZEF-DF4-P(67,900원) → `https://link.coupang.com/a/jRNGa9GdR6` · 04 코코쥬 속옷 양말 다용도 스텐 빨래 집게건조대 20개클립 그레이(7,890원) → `https://link.coupang.com/a/jRNHFg2Odx`
  - GM45: 01 더블유뷰티 메이크업 브러쉬 클렌져 500ml(12,750원) → `https://link.coupang.com/a/jRNXauvdgO` · 02 타이탄 메이크업 브러쉬 퍼프 세척 실리콘 패드 랜덤발송 3개(10,650원·1개당 3,550원) → `https://link.coupang.com/a/jRNYYVXPH2` · 03 오렌 올인원 브러시 세척 브러쉬 건조대 러블리 핑크(4,990원·대체, 가격대 문구 '약 5천 원~') → `https://link.coupang.com/a/jROazWkAmG` · 04 스튜디오17 브러쉬 퍼프 클렌저 44g(8,800원) → `https://link.coupang.com/a/jROcr0hAQe`
- 채널 공개(GM44 · 2026-12-30 20:28~20:52 KST · 실사 릴스 v3): 유튜브 쇼츠 `KpdWdH0Tdag` · 인스타 릴스 `Dhkj20UzkxX` · 틱톡 `7725061842841799988` · 스레드 `Dhkldl1k_2-` (고정 답글 `Dhklky7E6if`) — 발행 기록 `work/2040-gm44-45-v3-upload/UPLOAD-RECORD.md`.
- 채널 공개(GM45 · 2026-12-30 20:33~20:54 KST · 실사 릴스 v3): 유튜브 쇼츠 `1u1WHg9pCkg` · 인스타 릴스 `DhkkVm4ToEu` · 틱톡 `7725062607513603380` · 스레드 `DhklyEGk79A` (고정 답글 `Dhkl2w7E_oU`) — 발행 기록 `work/2040-gm44-45-v3-upload/UPLOAD-RECORD.md`.
- 공식 출처: 질병관리청 국가건강정보포털(겨울철 한파·대설 대비 건강수칙) · 한국소비자원 제습기 9종 비교정보(2024-07-17) · 식품의약품안전처 화장도구 세척 안내 · 질병관리청(메이크업 브러시 매주 세척) · 기준일 2026.12.29 · 링크 `work/2040-gm44-prep/links-gm44.json`(12-29 11:43~11:53 발급·검증, HTTP/2 302 · lptag=AF1108222 · subid=dailyhub2040 · pageType=PRODUCT) · 패치: `work/2040-gm44-gm45-patch/patch_hub_gm44_gm45.py` · 커버: `work/2040-gm44-gm45-patch/make_covers.py`. 채널 링크는 `11:30`·`20:15` 발행 후 `#gm44-channels`·`#gm45-channels`에 반영 예정.

### 2027-01-03 00:50 추가 — 최신 영상·글 `GM47`·`GM48` (`#gm47`·`#gm48`) 겨울방학 저학년 어린이 책가방 10종 · 새해 식단 그릭요거트 17종
- `#recent-channels` 안 `#gm46` 뒤(→ `#gm49` 앞)에 **`#gm47` 겨울방학 저학년 어린이 책가방 10종**(`data-rc="gm47"` · 커버 `assets/recent/gm47.webp` 480×600 · 실사 커버)과 **`#gm48` 새해 식단 그릭요거트 17종**(`data-rc="gm48"` · 커버 `assets/recent/gm48.webp` 480×600 · 실사 커버) 블록 추가. 카드 앵커 `#gm47-1`~`#gm47-4` · `#gm48-1`~`#gm48-4`, data-qs-tag `GM47`·`GM48` → 통합 검색 인덱스 자동 포함(최근 영상·글 **24편 · 104선**, 통합 검색 **193선**). **4채널 공개 전이므로 `rc-channels`(유튜브·인스타·틱톡·스레드 링크)는 넣지 않음** — 발행 후 별도 패치로 연결.
  - GM47(기준일 2026.12.31 · 한국소비자연맹 부산경남 비교공감 제2026-4호 (2026.02) · 2025.08 온라인 구입가): 01 아디다스 초등학생책가방 어린이백팩 저학년가방 소풍가방 베이직로고 미니 키즈 주니어(34,900원) → `https://link.coupang.com/re/AFFSDP?lptag=AF1108222&pageKey=9782852829&itemId=29288336473&subid=dailyhub2040` · 02 데이지 어린이 책가방방수커버, C.데이지스마일(9,400원) → `…pageKey=8508632515&itemId=14461615544&subid=dailyhub2040` · 03 에덴스톨 가방끈 부착형 어깨패드 스몰(9,600원) → `…pageKey=7281301817&itemId=18590628421&subid=dailyhub2040` · 04 학생 책가방 걸이 … 작은 너구리-화이트(3,230원) → `…pageKey=9161413153&itemId=26986030181&subid=dailyhub2040`
  - GM48(기준일 2026.12.31 · 소비자시민모임 비교공감 제2026-5호 (2026.03) · 2025.10 판매원 가격): 01 매일바이오 락토프리 그릭요거트 무가당 플레인, 400g, 1개(3,980원) → `…pageKey=7216495213&itemId=18276534652&subid=dailyhub2040` · 02 켈로그 프로틴 그래놀라 제로슈거 다크초코, 350g, 1개(6,600원) → `…pageKey=9739888545&itemId=29151458527&subid=dailyhub2040` · 03 CJ프레시웨이 이츠웰 냉동 블루베리 1kg 3개(30,900원) → `…pageKey=8852973201&itemId=26309958433&subid=dailyhub2040` · 04 그릭홀릭 유청분리기 그릭요거트 메이커, 1개, 혼합색상(9,900원) → `…pageKey=7659071682&itemId=20400314987&subid=dailyhub2040`
- **GM47 G1(4종 세트 1번 가격대 불일치) 처리:** 1번 카드 가격은 시험 10종 범위(37,800~174,100원)가 아니라 실제 연결 상품 실가 **34,900원**(로우차트 2026.12.31)으로 기재. rc-fact·rc-note에 “37,800~174,100원은 시험 대상 10종 가격대, 연결된 아디다스 책가방(34,900원)은 시험 대상 10종에 포함되지 않은 다른 모델”이라고 명시.
- 가격 표기는 상품별 로우차트 확인일을 그대로 적음(2026.12.31 / 12.30 / 10.30 / 확인일 미표기 / 12.03). 출처: `work/coupang-links-gm47-48-ep05-2026-12-31.json`(2026-12-31 링크 발급 원장).
- 원본: `0-0-2040-gm47-48-realphoto-reels-v5.zip` (부하2 제작 · §5 1R 98.0 PASS) 중 `reel-01-backpack`(GM47)·`reel-02-greek-yogurt`(GM48). 패치 `work/2040-gm47-48-hub-patch/patch_hub_gm47_48.py`.

### 2027-01-03 00:15 추가 — 최신 영상·글 `GM52` (`#gm52`) 겨울 건조 가습기 13종
- `#recent-channels` 안 `#gm51` 뒤(→ `#lf03` 앞)에 **`#gm52` 겨울 건조 가습기 13종**(`data-rc="gm52"` · 커버 `assets/recent/gm52.webp` 480×600 · 실사 커버) 블록 추가. 카드 앵커 `#gm52-1`~`#gm52-4`, data-qs-tag `GM52` → 통합 검색 인덱스에 자동 포함(최근 영상·글 **22편 · 96선**, 통합 검색 **185선**). **4채널 공개 전이므로 `rc-channels`(유튜브·인스타·틱톡·스레드 링크)는 넣지 않음** — 발행 후 별도 패치로 연결.
  - GM52(기준일 2026.12.31 · 한국소비자원 비교공감 제2025-18호 (2025.10) · 2025.04 온라인 구입가): 01 쿠쿠 섬유필터 자연기화식 가습기 4L(86,180원) → `https://link.coupang.com/re/AFFSDP?lptag=AF1108222&pageKey=9788673102&subid=dailyhub2040` · 02 카스 디지털 온습도계 T023(9,870원) → `…pageKey=72986941&subid=dailyhub2040` · 03 차카다 가습기세정제 석회와 찌든물때 제거 클리너(14,000원) → `…pageKey=8550051350&subid=dailyhub2040` · 04 가열식 가습기필터 리필 전용 석회필터 물때방지 패드 먼지방지 미네랄패드 석회패드 공용필터 홈비즈 코오잠(12,500원) → `…pageKey=7897697828&subid=dailyhub2040`
- 원본: `0-0-2040-gm51-52-v5.zip` (부하2 납품 · §5 3R 99.5 PASS) 중 `reel-02-humidifier`(GM52) 1편. 패치 `work/2040-gm52-53-hub-patch/patch_hub_gm52.py`.
- `GM53 v2`(두유제조기 7종 · §5 2R 99.75 PASS)는 **보류** — 패키지 ZIP에 쿠팡 실링크 0건(자리표시 `{{COUPANG_PARTNER_LINK_01~04}}`)·가격 [미확인] 3건이라 `#gm53` 카드를 넣지 않음(링크 발급·검증 후 반영).

### 2027-01-02 20:30 추가 — 최신 영상·글 `GM51` (`#gm51`) 겨울밤 난방 탄소전기매트 10종
- `#recent-channels` 안 `#gm50` 뒤에 **`#gm51` 겨울밤 난방 탄소전기매트 10종**(`data-rc="gm51"` · 커버 `assets/recent/gm51.webp` 480×600 · 실사 커버) 블록 추가. 카드 앵커 `#gm51-1`~`#gm51-4`, data-qs-tag `GM51` → 통합 검색 인덱스에 자동 포함(최근 영상·글 **21편 · 92선**, 통합 검색 **181선**).
  - GM51(기준일 2026.12.31 · 한국소비자원 비교공감 제2025-22호): 01 [전자파없는 26년형] 한일의료기 탄소매트 국산 프리볼트 110v 220v 겸용 워셔블 절전형 전기요, 더블(135x180), 네이비(48,900원) → `https://link.coupang.com/re/AFFSDP?lptag=AF1108222&pageKey=8295617913&subid=dailyhub2040` · 02 오염방지 방수 온수매트커버 전기장판커버 싱글/슈퍼싱글/퀸, 화이트(26,800원) → `…pageKey=7719234473&subid=dailyhub2040` · 03 아날로그 타이머 콘센트 선풍기형 3시간이내제어 SJP-D3H 국산(17,000원) → `…pageKey=8316805878&subid=dailyhub2040` · 04 퍼투 MANTU 사계절용 밀크 벨벳 극세사 담요(14,790원) → `…pageKey=9086255080&subid=dailyhub2040`
- 채널 공개(GM51 · 2027-01-02 20:27~20:38 KST · 실사 릴스 v5): 유튜브 쇼츠 `Wuk_81LJJXE` · 인스타 릴스 `DhsRjkHzunf` · 틱톡 `7726172349220850945` · 스레드 `DhsSPt0gC5r`(첫 답글 고정 `DhsSYzLE9pt`) — 발행 기록 `work/gm51-v5-publish-2027-01-02.md`.
- 원본: `0-0-2040-gm51-52-v5.zip` (부하2 납품 · §5 3R 99.5 PASS) 중 `reel-01-carbon-mat`(GM51) 1편. 패치 `work/2040-gm51-hub-patch/patch_hub_gm51.py` · `patch_hub_gm51_channels.py`.

### 2027-01-02 15:55 추가 — 최신 영상·글 `GM46` (`#gm46`) + `#gm49`·`#gm50` 딥링크 `subid=dailyhub2040` 패치
- `#recent-channels` 안 `#gm45` 뒤에 **`#gm46` 연말 집 안 점검 건전지 14종**(`data-rc="gm46"` · 커버 `assets/recent/gm46.webp` 480×600 · 실사 커버) 블록 추가. 카드 앵커 `#gm46-1`~`#gm46-4`, data-qs-tag `GM46` → 통합 검색 인덱스에 자동 포함(최근 영상·글 **20편 · 88선**, 통합 검색 **177선**).
  - GM46(기준일 2026.12.31 · 한국소비자원 비교공감 제2024-9호): 01 듀라셀 알카라인 AA 건전지, 20개입, 1개(14,800원·1개당 740원) → `https://link.coupang.com/re/AFFSDP?lptag=AF1108222&pageKey=4949572331&subid=dailyhub2040` · 02 BSCONN 건전지 충전기 케이스 + 3600mWh AA 충전지 8P 충전식 리튬이온 배터리 세트(29,900원) → `…pageKey=8936656108&subid=dailyhub2040` · 03 AA 배터리 10개용 보관케이스 건전지 수납, 3개, 투명(7,800원·1개당 2,600원) → `…pageKey=9419599033&subid=dailyhub2040` · 04 배터리 테스터기 건전지 잔량확인 디지털 측정기 AA AAA 18650 9V 리모컨 장난감 전지 체크 교체 판단 배터리 측정기(5,910원) → `…pageKey=4386699459&subid=dailyhub2040`
- **`subid=dailyhub2040` 패치**: `#gm49`·`#gm50` 8개 `AFFSDP` 딥링크(2026-12-31 발급분 · `subid` 없음 — 2027-01-02 12:20 링크 체크 관찰)에 `&subid=dailyhub2040` 추가 → 허브 쿠팡 링크 109/109 `lptag=AF1108222` + `subid=dailyhub2040`.
- 채널 공개(GM46 · 2027-01-02 11:38~11:48 KST · 실사 릴스 v5): 유튜브 쇼츠 `45Bii32Xi-I` · 인스타 릴스 `DhrVFF7zcF5` · 틱톡 `7726036227278884104` · 스레드 `DhrVvMvAGIq` — 발행 기록 `work/gm46-v5-publish-2027-01-02.md`.
- 링크: `work/gm46-v5-upload/0-2040-gm46-realphoto-reel-v5/COUPANG-LINK-MAP.md` · `link-http-check.json` · 패치: `work/2040-gm46-hub-patch/patch_hub_gm46_subid.py` · 검증: `work/2040-gm46-hub-patch/verify_gm46.py`.

### 2027-01-02 추가 — 최신 영상·글 `GM49`·`GM50` (`#gm49`·`#gm50`)
- `#recent-channels` 안 `#gm45` 뒤에 **`#gm49` 겨울 러닝 재킷 8종**(`data-rc="gm49"` · 커버 `assets/recent/gm49.webp` 480×600 · 실사 커버)과 **`#gm50` 연말 선물 무선이어폰 10종**(`data-rc="gm50"` · 커버 `assets/recent/gm50.webp` 480×600 · 실사 커버) 블록 추가. 카드 앵커 `#gm49-1`~`#gm49-4`·`#gm50-1`~`#gm50-4`, data-qs-tag `GM49`·`GM50` → 통합 검색 인덱스에 자동 포함(최근 영상·글 **19편 · 84선**, 통합 검색 **173선**).
  - GM49(기준일 2026.12.31 · 한국소비자원 비교공감 제2025-19호): 01 아디다스 OWN THE RUN BASE JACKET 3 STRIPES 러닝 운동용 바람막이(99,000원) → `https://link.coupang.com/re/AFFSDP?lptag=AF1108222&pageKey=9083474306` · 02 노바핏 고급형 러닝 벨트 에센셜 가방 플립 벨트(19,970원) → `…pageKey=8625423187` · 03 오니지 러닝 등산 방한 비니, 블랙(16,910원) → `…pageKey=8500686720` · 04 NIKWAX 닉왁스 다이렉스 스프레이온 고어텍스용 발수제 300ml(15,000원) → `…pageKey=41019953`
  - GM50(기준일 2026.12.31 · 한국소비자원 비교공감 제2025-12호): 01 QCY ANC 노이즈캔슬링 블루투스 6.0 무선 이어폰, 블랙, QCY HT19 MeloBuds DUAL BT6(48,500원) → `…pageKey=9669001044` · 02 신지모루 변색방지 이어폰 TPU 투명케이스 + 철가루 방지 스티커 + 카라비너 세트, 에어팟 5/4세대(7,930원) → `…pageKey=6164055018` · 03 ANNIBER Qi 15W C타입 고속 무선충전기 패드, 블랙(15,810원) → `…pageKey=8448366185` · 04 유그린 블루투스 5.0 aptX LL 오디오 송신기 트랜스미터 + AUX 연장케이블(39,900원) → `…pageKey=6333440922`
- 채널 공개(GM49 · 2027-01-01 11:44~12:00 KST · 실사 릴스 v4): 유튜브 쇼츠 `urY-sQvlGos` · 인스타 릴스 `DhoxaimTMKz` · 틱톡 `7725667468223597830` · 스레드 `DhoyLHUlPov` (고정 답글 `DhoyQX-FAyA`) — 발행 기록 `work/2040-gm49-50-v4-upload/UPLOAD-RECORD.md`.
- 채널 공개(GM50 · 2027-01-01 20:38~20:58 KST · 실사 릴스 v4): 유튜브 쇼츠 `c9er8VSKT1g` · 인스타 릴스 `DhpvEBlThkz` · 틱톡 `7725806345504574772` · 스레드 `Dhpvvabk6dk` (고정 답글 `DhpvzN7k7TZ`) — 발행 기록 `work/2040-gm50-v4-upload/UPLOAD-RECORD.md`.
- 링크: `work/2040-gm49-50-v4-upload/0-2040-gm49-50-realphoto-reels-v4/COUPANG-LINK-MAP.md` · `link-http-check.json`(2026-12-31, AF1108222 딥링크 8종 HTTP 200·lptag 일치) · 패치: `work/2040-gm49-gm50-hub-patch/patch_hub_gm49_gm50.py`.

### 2026-12-27 밤 추가 — 최신 영상·글 `GM41` (`#gm41`)
- `#recent-channels` 안 `#gm40` 뒤에 **`#gm41` 겨울 빨래 캡슐형 세탁세제 8종** 블록 추가(rc-block `data-rc="gm41"` · 커버 `assets/recent/gm41.webp` 480×600). 카드 앵커 `#gm41-1`~`#gm41-4`, data-qs-tag `GM41` → 통합 검색 인덱스에 자동 포함(최근 영상·글 **7편 · 30선**, 통합 검색 **119선**).
  - 01 캡슐형 세탁세제 리큐 진한겔 실내건조 미니파워 레몬시트러스향 캡슐세제 25개입(9,600원·1개입당 384원) → `https://link.coupang.com/a/jNiF0aUnim`
  - 02 니트 세탁망 벨던 보풀방지 메쉬 니트 스웨터 세탁망 화이트(9,600원) → `https://link.coupang.com/a/jNiHwa0JNI`
  - 03 건조기 시트 스너글 건조기용 드라이시트 허거블코튼 본품(14,850원) → `https://link.coupang.com/a/jNiI8A5Vf2`
  - 04 세탁조 클리너 프로쉬 세탁조 클리너(7,390원) → `https://link.coupang.com/a/jNiK2VswPA`
- 시험 출처: 한국소비자원 「비교공감 제2026-13호」 캡슐형 세탁세제 8종(2026-08-19) · 기준일 2026.12.26 · 패치: `work/2040-gm41-upload/hub_patch_gm41.py`.
- 채널 공개(2026-12-28 00:01~00:13 KST): 유튜브 쇼츠 `qJ-jn7v4Y1Q` · 인스타 릴스 `DhdNZSVzuja` · 틱톡 `7724001551563492609` · 스레드 `DhdON8jk3aq` (고정 답글 `DhdOZv_kxK8`) — 발행 기록 `work/2040-gm41-upload/UPLOAD-RECORD.md`.

## 2026-12-26 추가 — Tier-1 에디토리얼 3단계 선택 가이드 (`#series-guide`)
- 연재 07~22호(16호 · 64선) 섹션 맨 위(`#series` section-head 아래, `ser-tools` 위)에 3단계 선택 가이드를 신설 — 이전에는 `daily-select-2040` 에 의사결정 트리 컴포넌트가 없었고, 01→02→03 구조를 새로 넣었습니다.
- 구조: **01 공간·상황**(주방 / 옷·세탁 / 침실·몸 / 현관·거실 / 머리·발 / 외출·스마트) → **02 고민**(선택한 공간의 호수 2~3개, 예: 주방 → 음식물처리기 EP.07 · 식기세척기 EP.18 · 프라이팬 EP.20) → **03 기준**(그 호의 4종 역할·가격) → 추천 요약 라인(제품명·가격·역할·이런 분께·아쉬운 점) + `EP.07 · 02번 카드로 이동`(`#ep07-2`) · `이 호 전체 보기`(`#ep07`) 점프. 02만 고르면 후보 호수 요약이 먼저 표시됩니다.
- 스타일: 허브 팔레트 그대로 — `--card`/`--line` 헤어라인 · Hahmlet 세리프 제목·번호(`01/02/03`) · 와인 `--wine` 1px 보더 선택 버튼(활성 시 `--wine-tint`) · 라운드 999px 필 · 과한 그림자·원색 배지·화살표 도해 없음.
- 접근성/점진적 향상: 선택 버튼 `aria-pressed`, 결과 `aria-live="polite"`, JS 없으면 인터랙티브 단계(`#sgLive`)는 숨고 `<details open id="seriesGuideAll">` '16호 64선 전체 목록 펼쳐 보기'(6개 공간 그룹 · 호수 16 · 상품 64 = 링크 80)만 펼쳐져 전체를 볼 수 있습니다.
- 점프 동작: 접힌 `<details class="ser-issue">` 를 펼치고 해당 카드로 스크롤, 검색·필터가 켜져 있으면 '전체'로 초기화 후 이동. 기존 검색/필터/딥링크(`#ep07`, `#ep07-1`) 동작은 그대로입니다.
- 소스: `work/daily-select-2040-build/apply_series_guide.py` (series-07-22.json → series.css/series-section.html/series.js → `patch_hub.py` 멱등 재주입). 데이터: `<script type="application/json" id="seriesGuideData">`.
- 검증: `work/decision-tree-redesign-2026-12-26/qa_ds_local.json` (PC 1280·모바일 390 가로 넘침 0, 콘솔 에러 0, 보존: 쿠팡 링크 27 href(주간 25 + 주석 2)·JSON `link` 25·`<img>` 90·GA4·JSON-LD·앵커 `#ep07~#ep22`·카드 `#ep07-1~#ep22-4` 64개 전부 유지).

## 현재 상태 (2026-12-21)
- **GitHub Pages 라이브**: https://ddaa2244-crypto.github.io/daily-select-2040/ (HTTP 200, `main` / root)
- **VOL. 01 · 2026.12 넷째 주 — 25선** (기존 20선 + 인스타그램 캐러셀 SET 1·2에서 소개한 신규 5선)
  - 신규 5선: 닥터브이에스 판테놀 바디로션(`beauty-05`) · 프롬루시 2단 회전식 양념 선반(`home-05`) · 리치덕 무타공 욕실 코너선반(`home-06`) · 해피니즈 싱크대 스테인리스 배수구망 세트(`home-07`) · HOMEY NEST 주방 슬라이딩 바구니 선반(`home-08`)
  - 링크·가격 출처: `../insta-carousel-reorg-2sets/03-links/link-mapping.json` (5개 모두 `link.coupang.com` 단축 링크, 302 → `lptag=AF1108222` · `subid=dailyhub2040` 확인)
  - 신규 카드 사진: `assets/products/{beauty-05,home-05..08}.jpg` (쿠팡 상품 페이지 `og:image` 640×640을 560×560 JPEG로 저장, `../_build/product-images-new5.json`)
- **매거진 과월호 아카이브 (`#archive`)** — 2026-12-21 연/월별 접힘 개편
  - 구조: **연도 탭**(`.arch-year-tab`, `2026` → 추후 `2027` 자동 추가) → **월 아코디언**(`details.arch-month`, `2026년 12월 · 1개 호수 (25선)`) → **호수 아코디언**(`details.arch-issue`, `VOL. 01 · 2026.12 넷째 주 (25선)`) → **카테고리 아코디언**(`details.arch-group`, `뷰티 5선` · `살림·주방 8선` 등) → 전체 아이템 카드(`a.arch-item`)
  - **모든 아코디언은 페이지 첫 로드 시 기본 접힘**(`open` 속성 없음) — 1년치(52주)가 쌓여도 초기 스크롤 높이는 연도 탭 + 월 줄 수만큼만 유지되고, 사용자가 월 → 호수 → 카테고리 순으로 눌러 펼침
  - 데이터 소스: `index.html`의 `<script type="application/json" id="issueArchiveData">` (JSON, `current: "vol-01"` · `issues: [VOL. 01 items 25]`). 각 호수 객체에는 `year`(예: `2026`), `month`(예: `12`) 필드가 있고, 렌더러는 `year`로 연도 탭/패널을, `month`로 월 아코디언을 자동 묶음(월 내림차순·호수는 `published` 내림차순). 새 호 발행 시 이 배열에 이전 호를 옮기고 새 호를 추가한 뒤 `year`·`month`·`current`만 정확히 적으면 연도·월 그룹이 자동 생성됨
  - 편집 사본: `../_build/hub-issues.json` · 생성/갱신 스크립트: `../_build/update_hub_archive.py` (rank 재번호·JSON 재추출·아카이브 CSS/섹션/렌더러 재주입, 여러 번 돌려도 안전)
  - 아카이브 카드도 전부 `link.coupang.com` 링크이며 `coupang_click` 이벤트(위임 추적, `placement: "archive"`)가 붙음
- **쿠팡 파트너스 단축 링크 25종 발급·연결 완료** (`AF1108222` · 채널 아이디(Sub ID) `dailyhub2040`)
  - 25개 카드 모두 `href="https://link.coupang.com/a/…"`, `data-link-ready="1"` (2026-12-21 쿠팡 기준 상품명·가격)
  - 기존 20종 발급 목록·검증: `../_build/links-20.json`, `../_build/verify-links.json` (20/20 302 → `lptag=AF1108222`, `subid=dailyhub2040`, `ctag=상품ID`)
- **25개 카드 상품 사진** (2026-12-21)
  - 쿠팡 이미지 CDN 썸네일을 560×560 JPEG(q80)로 받아 `assets/products/{slot}.jpg` 25종으로 로컬 저장 — 외부 핫링크 없음
  - 카드 구조: `.pick-top`(카테고리·번호) → `.pick-thumb`(1:1, 모바일 4:3, `object-fit:contain`) → 제목·가격·이유·태그·CTA
  - 출처·상품ID 대조표: `../_build/product-images.json` + `../_build/product-images-new5.json`, 다운로드 스크립트: `../_build/fetch_product_images.py` · `../_build/fetch_product_images_new5.py`
- GA4 `G-792VWW020H`: `link.coupang.com` 클릭 시 `coupang_click` 이벤트 전송(이번 주 카드 + 아카이브 카드 모두)
- 대가성 고지: 상단 고지 바 · 카드 25개 · 푸터에 동일 문구 유지

## 파일
| 파일 | 설명 |
|---|---|
| `index.html` | 랜딩페이지 본체 (VOL. 01 25선 · 5카테고리 필터 · **블로그 연재 07~22호 64선 `#series`** · 연/월별 접힘 과월호 아카이브 · 시즌 캘린더 · 대가성 고지) |
| `assets/products/*.jpg` | 카드 상품 사진 25종 (560×560, 슬롯별 `beauty-01`~`gift-04` + `beauty-05`, `home-05~08`) |
| `assets/series/epNN-K.jpg` | 블로그 연재 07~22호 상품 사진 64종 (560×560 JPEG, 슬롯 `ep07-1`~`ep22-4`) |
| `assets/recent/*.webp` | 최신 영상·글 6편 커버 이미지 6장 (`gm38` `gm39` `gm40` 480×600 · `lf03` 640×360 · `ts01` `ts02` 640×336) |
| `llms.txt` | AI 검색·GEO용 사이트 요약 (페이지 구성·연재 07~22호 64선 목록·링크 상태·고지) |
| `og-cover.png` | 1200×630 OG/대표 이미지 |
| `robots.txt` | 검색 로봇 허용 + 사이트맵 |
| `sitemap.xml` | 단일 URL 사이트맵 (주간 갱신) |

## 배포 정보 (메인 에이전트가 실행)
- 저장소: `ddaa2244-crypto/daily-select-2040` (public)
- 소스 경로: `work/women-coupang-10ch/hub/` → 저장소 **루트**
- GitHub Pages: `main` 브랜치 `/` (root)
- 최종 주소: `https://ddaa2244-crypto.github.io/daily-select-2040/`

```bash
cd /workspace/work/women-coupang-10ch/hub
git init -b main
git add .
git commit -m "Init daily-select-2040 hub (2040 women Korean curation)"
gh repo create ddaa2244-crypto/daily-select-2040 --public --source=. --remote=origin --push
gh api -X POST repos/ddaa2244-crypto/daily-select-2040/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

배포 후: Google Search Console·네이버 서치어드바이저에 `sitemap.xml` 제출(새 계정/새 속성만 사용).
공개 직후 `curl -I https://ddaa2244-crypto.github.io/daily-select-2040/`로 200 확인.

## 쿠팡 파트너스 링크 교체 방법
`index.html` 상단 주석 참고. 각 카드의 `<a class="pick-cta" …>` 에서 `href` 와 `data-link-ready="1"`, `<h3>`·`.pick-price`·`.reason` 을 함께 교체합니다.
쿠팡 파트너스 `상품 링크` → 상품 검색 → `링크 생성` → 채널 아이디 `dailyhub2040` 선택 → 단축 URL 복사.
- **연재 07~22호 카드 링크 발급 시**: `article.ser-card`(id `epNN-K`) 안의 `<button class="ser-cta is-pending" data-link-ready="0" …>쿠팡 링크 업데이트 예정</button>` 을 `<a class="ser-cta is-ready" href="https://link.coupang.com/a/…" target="_blank" rel="nofollow sponsored noopener" data-link-ready="1" data-coupang-slot="epNN-K" data-item-title="상품명">쿠팡 최저가 확인 <span aria-hidden="true">→</span></a>` 로 바꾸고, 같은 카드의 `<span class="ser-pending">링크 업데이트 예정</span>` 배지를 지웁니다. (GA4 `coupang_click` 이벤트는 위임 추적으로 자동 수집, `placement: "series"`)

## 주간 갱신 규칙
- 매주 월요일 오전: 부하1이 `picks` 25개 초안 → 비씨야가 스펙·표현·대가성 고지·링크 검수 → `index.html` 카드 교체 → 푸시.
- 새 호로 넘어갈 때: (1) 지난 호의 picks 25선을 `#issueArchiveData`의 `issues` 배열에 `vol-02` 등으로 추가하고(각 호에 `year`·`month` 필수) `current`를 새 호 id로 바꾼다 (또는 `../_build/update_hub_archive.py`로 현재 카드에서 JSON을 다시 뽑는다) → (2) `#pickGrid`를 새 25선으로 교체 → (3) 새 상품 사진을 `assets/products/`에 추가 → (4) `../_build/verify_hub_archive.py` 실행 후 푸시. 새 연도(`2027` 등)가 처음 들어오면 연도 탭이, 새 월이 들어오면 월 아코디언이 자동 추가되고 모두 기본 접힘으로 렌더됩니다.
- 카드마다 아래 문장이 **그대로** 들어가야 합니다:
  `이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`
- 상단 고지 바(`.notice-bar`)와 푸터(`.footer-legal`)에도 같은 문장이 있습니다.

## 검증 기록
- `../screenshots/verify-report.json` (39 checks ALL PASS)
- `../screenshots/hub-desktop-1440-full.png`, `hub-mobile-390-full.png`, `hub-mobile-390-filter-beauty.png` 등
- 검증 스크립트: `../_build/verify_hub.py` (Chromium은 `LD_LIBRARY_PATH=/workspace/.tmp/libs/usr/lib/x86_64-linux-gnu` 필요)
- 상품 사진 반영 후 라이브 검증: `../screenshots/verify-report-hub-live-2040-photos.json`, `hub-live-2040-with-photos-mobile.png`, `hub-live-2040-with-photos-desktop.png` (검증 스크립트 `../_build/verify_hub_photos.py`)
- 25선 + 과월호 아카이브(연/월별 접힘 개편) 검증(데스크톱 1280 · 모바일 390): `../screenshots/verify-hub-archive-reorg-local.json` · `verify-hub-archive-reorg-live.json` (스크립트 `../_build/verify_hub_archive.py`) — 카드 25·아카이브 25·연도 탭·월/호수/카테고리 아코디언 기본 접힘과 단계별 펼침·필터·`coupang_click` 이벤트· 다년/다월 합성 데이터(2026.11 + 2027.01) 자동 그룹 검증
- 스크린샷: `../screenshots/2026-12-21-hub-archive-reorg-{local|live}-{desktop|mobile}-archive-{collapsed,month-open,issue-open,expanded-top,expanded-full}.png` · `-top.png`
- 블로그 연재 07~22호 64선 검증(2026-12-25): `work/daily-select-2040-build/screenshots/verify-local.json` · `verify-live.json` (46/46 PASS) — 앵커 16/16 호수·64/64 카드, 콘솔 에러 0, 390/1280 가로 넘침 0(접힘·펼침·검색), 필터·검색·해시 딥링크·토스트·이미지 64장 200 확인. 스크린샷: `live-1280.png` · `live-390.png` · `live-1280-ep07.png` · `live-390-ep07.png`


### 2026-12-28 야간 세션 — 티스토리 /3·/4·/6·/7·/8·/11 허브 앵커 6개 선반영
- `#recent-channels`에 `#ts03` 홈카페 티타임 5종 · `#ts04` 겨울 저녁 홈스파 5종 · `#ts06` 실내 공기·습도 소형가전 5종 · `#ts07` 에어프라이어 홈베이킹 5종 · `#ts08` 출퇴근길 겨울 레이어드 5종 · `#ts11` 겨울 피부장벽 홈케어 5종 블록 추가(커버 `assets/recent/ts03·ts04·ts06·ts07·ts08·ts11.webp` 640×336).
- 최근 영상·글 9편·38선 → **15편·68선**, 통합 검색 127선 → **157선**. 카드 30장 모두 쿠팡 파트너스 단품 링크(파트너스 ID AF1108222 · 채널 dailyhub2040, 2026.12.28 발급·검증).
- 대체 연결 6건: `ts04-2` 홈사우나 → 폴스킨 바디케어 홈 사우나(660,000원) · `ts04-3` 버블 족욕기 → 온휴 접이식 족욕기(40,500원) · `ts11-5` 라네즈 BERRY 다른 판매글(20,209리뷰) · `ts06-1` 듀플렉스 가습기 → 에어보나 AB-A7UH(26,960원) · `ts08-2` 무드인더 무스탕 조끼 → 벨레타 양털 조끼(16,500원) · `ts08-4` 아모르데이 니트 → 제니트 라운드 니트(19,900원).
- 검증 기록: `work/tistory-night-2026-12-28/` (`links_raw.json` · `links_verify*.json` · `patch_hub.py` · `build_ts_blocks.py` · `REPORT.md`).
