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
