# 오늘의 브리핑 (웹앱)

`오늘의 브리핑` 미니앱을 GitHub Pages로 열기 위한 정적 사이트입니다. 브리핑 데이터는 **AES-GCM으로 암호화된 상태로만** 저장소에 올라갑니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면. 암호문(`briefing_*.json.enc`)을 받아 브라우저에서 복호화해 렌더링합니다. |
| `briefing_*.json.enc` | 암호화된 브리핑 데이터(AES-256-GCM, PBKDF2-SHA256 310,000회). 평문 JSON은 저장소에 없습니다. |
| `manifest.json` | PWA 매니페스트(standalone, 아이콘). |
| `apple-touch-icon.png` | 홈 화면 아이콘(180×180). |
| `sp500-heatmap.png` | S&P 500 섹터 히트맵. |
| `.nojekyll` | Jekyll 처리를 끕니다. |

`index.html`은 피클 `오늘의 브리핑` 미니앱(`mini-apps/daily-briefing/index.html`)을 원본으로 `scripts/build_daily_briefing_page.py`가 생성합니다. 화면 로직은 두 곳이 같고, 이 저장소 판만 잠금 화면과 암호문 로더, 빈 기본값을 씁니다.

## 화면 구조 (2026-12-17 고도화)

- **대시보드(첫 화면)**: 오늘·날씨 / 주식·속보 / 청약·6억 매매 / 회사 모니터링 4개 요약 카드 → 누르면 해당 상세 탭·하위 탭으로 이동.
- **아침**: 하위 탭 `일정·날씨` / `모니터링·슬랙`
- **주식**: 하위 탭 `속보·뉴스`(지수·매크로는 접기) / `관심 종목`(좌우 스와이프 카드) / `포트폴리오`
- **부동산**: 하위 탭 `캘린더` / `청약 공고`(내 조건 입력은 접기) / `서울 6억 매물` / `부동산 뉴스`
- 입력 패널은 기본 접힘, 속보 목록은 3건 + `전체 보기`, 주요 카드는 좌우 스와이프 + `1 / N` 점 인디케이터.
- 상단 탭은 좌우 스와이프로도 전환됩니다(카드 캐러셀·캘린더·입력 위에서는 제외).

## 데이터 키

| 키 | 쓰는 곳 |
| --- | --- |
| `briefing_morning` | 일정·날씨·챙길 일 |
| `briefing_market` | 지수·매크로 |
| `briefing_stocks` | 속보 타임라인 |
| `briefing_realestate` | 청약 공고(`subs`)·부동산 뉴스(`news`)·매매 후보(`listings`) |
| `briefing_monitoring` | 엔지니어링 모니터링 |
| `briefing_watchlist` | 관심 종목 카드(시세·실적·뉴스·반대 이유) |

`briefing_realestate.listings[]` 한 건: `name`, `gu_dong`, `asking_price`, `actual_price`, `actual_date`, `station_walk`, `households`, `built_year`, `rooms`, `slope`(평지/완만/경사(감점)/미확인), `score`, `score_detail`, `source`, `updated_at`, `url`. 확인 안 된 값은 `"미확인"`으로 둡니다.

`briefing_watchlist`는 `{meta, items:[{ticker, name, market, price, change, dir, price_as_of, price_source, extra[], fundamentals[{label, value, period, basis, as_of, source}], news[{title, source, as_of, url}], bears[3], note}]}` 형태입니다. `period`는 분기/연간(TTM), `basis`는 GAAP/Non-GAAP, 확인 안 된 수치는 `"확인 안 됨"`.


## 처음 여는 법

1. 사이트를 열면 🔒 잠금 화면이 뜹니다. 비밀번호를 입력하면 브라우저에서 복호화됩니다.
2. `이 기기에 기억하기`가 켜져 있으면 다음부터는 바로 열립니다(키를 localStorage에 보관).
3. 같은 기기에서 기억한 키를 지우려면 브라우저 저장 데이터를 삭제하면 됩니다.

## 배포

1. 이 폴더를 저장소에 올립니다.
2. 저장소 Settings → Pages → Source: `Deploy from a branch`, Branch `main` / `(root)` → Save.
3. `https://<계정>.github.io/<저장소>/` 가 열립니다.
4. iPhone Safari에서 열고 공유 → `홈 화면에 추가`.

## 아이폰에서 앱처럼

`apple-mobile-web-app-capable` + `manifest.json`(display: standalone)으로 홈 화면에 추가하면 주소창 없이 전체 화면으로 열립니다.
홈 화면 앱이 이전 화면을 보여 주면 앱을 완전히 닫았다 다시 엽니다(요청마다 `?t=` 타임스탬프로 CDN 캐시는 회피).

## 데이터 갱신

Pickle의 `오늘의 브리핑` 미니앱 저장값(`mini-app state`)을 옮겨 `briefing_*.json` 평문을 만든 뒤, 다시 암호화해 `briefing_*.json.enc`만 커밋합니다.
정기 액션(아침·주식·부동산)이 값을 갱신할 때 이 과정을 함께 돌리면 사이트도 최신이 됩니다.

**중요:** 페이지는 비밀번호를 한 번만 받아 키를 하나만 유도하므로, 5개 파일은 **같은 salt**(하나의 `kdf.salt`, `kdf.iter`)로 암호화해야 합니다. 파일마다 IV만 달리합니다. salt가 파일마다 다르면 첫 파일 외에는 복호화되지 않아 해당 탭이 빈 화면이 됩니다.
