# daily-select-2040 · 오늘의 선택 2040 (통로 7 · 웹 큐레이션 허브)

2040 여성(20~40대)을 위한 한국어 주간 생활 큐레이션 랜딩페이지입니다.
기존 `blue-ocean-tools` 저장소·도메인·디자인·추적과 **완전히 분리**된 신규 GitHub Pages 사이트입니다.

## 현재 상태 (2026-12-21)
- **GitHub Pages 라이브**: https://ddaa2244-crypto.github.io/daily-select-2040/ (HTTP 200, `main` / root)
- **쿠팡 파트너스 단축 링크 20종 발급·연결 완료** (`AF1108222` · 채널 아이디(Sub ID) `dailyhub2040`)
  - 20개 카드 모두 `href="https://link.coupang.com/a/…"`, `data-link-ready="1"` (2026-12-21 12시경 쿠팡 기준 상품명·가격)
  - 발급 목록·검증: `../_build/links-20.json`, `../_build/verify-links.json` (20/20 302 → `lptag=AF1108222`, `subid=dailyhub2040`, `ctag=상품ID`)
- **20개 카드 상품 사진 추가 완료** (2026-12-21)
  - 쿠팡 파트너스 상품 검색 결과의 상품 썸네일(쿠팡 이미지 CDN)을 560×560 JPEG(q80)로 받아 `assets/products/{slot}.jpg` 20종으로 로컬 저장 — 외부 핫링크 없음
  - 카드 구조: `.pick-top`(카테고리·번호) → `.pick-thumb`(1:1, 모바일 4:3, `object-fit:contain`) → 제목·가격·이유·태그·CTA
  - 출처·상품ID 대조표: `../_build/product-images.json`, 다운로드 기록: `../_build/product-images-downloaded.json`, 다운로드 스크립트: `../_build/fetch_product_images.py`
- 대가성 고지: 상단 고지 바 · 카드 20개 · 푸터에 동일 문구 유지

## 파일
| 파일 | 설명 |
|---|---|
| `index.html` | 랜딩페이지 본체 (전체 20픽 · 5카테고리 필터 · 시즌 캘린더 · 대가성 고지) |
| `assets/products/*.jpg` | 카드 상품 사진 20종 (560×560, 슬롯별 `beauty-01`~`gift-04`) |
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

## 주간 갱신 규칙
- 매주 월요일 오전: 부하1이 `picks` 20개(5카테고리 × 4) 초안 → 비씨야가 스펙·표현·대가성 고지·링크 검수 → `index.html` 카드 교체 → 푸시.
- 카드마다 아래 문장이 **그대로** 들어가야 합니다:
  `이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`
- 상단 고지 바(`.notice-bar`)와 푸터(`.footer-legal`)에도 같은 문장이 있습니다.

## 검증 기록
- `../screenshots/verify-report.json` (39 checks ALL PASS)
- `../screenshots/hub-desktop-1440-full.png`, `hub-mobile-390-full.png`, `hub-mobile-390-filter-beauty.png` 등
- 검증 스크립트: `../_build/verify_hub.py` (Chromium은 `LD_LIBRARY_PATH=/workspace/.tmp/libs/usr/lib/x86_64-linux-gnu` 필요)
- 상품 사진 반영 후 라이브 검증: `../screenshots/verify-report-hub-live-2040-photos.json`, `hub-live-2040-with-photos-mobile.png`, `hub-live-2040-with-photos-desktop.png` (검증 스크립트 `../_build/verify_hub_photos.py`)
