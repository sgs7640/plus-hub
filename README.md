# 플러스 시리즈 통합 홈페이지 (`plus-hub`)

한플(한우플러스) · 머플(머니플러스) · 행플(행복플러스)을 한 곳에 모은 **통합 홈페이지**입니다.
외부 의존성 없는 정적 HTML/CSS(인라인) + 로컬 이미지로만 구성되어 GitHub Pages에서 그대로 동작합니다.

- 라이브 주소: https://sgs7640.github.io/plus-hub/
- 저장소: https://github.com/sgs7640/plus-hub (public · GitHub Pages `main` / `/`)

## 폴더 구조

```
plus-hub/
├── index.html            플러스 시리즈 통합 홈 (한플 · 머플 · 행플 카드, 피드백, 홈 화면 추가 안내, 개인정보 안내)
├── happy/
│   └── index.html        행복플러스 홈 (유튜브 @sidondonsi · 틱톡 @kaisi019 큰 카드 버튼, 피드백, 통합 홈 돌아가기)
├── assets/
│   ├── logo-hanwoo.png   한우플러스 로고
│   ├── logo-money.png    머니플러스 로고
│   ├── logo-happy.png    행복플러스 로고
│   ├── favicon.svg       플러스 시리즈 간이 파비콘 (+ 마크)
│   ├── qr-hub.svg/.png   통합 홈 QR (https://sgs7640.github.io/plus-hub/)
│   ├── qr-happy.svg/.png 행복플러스 QR (https://sgs7640.github.io/plus-hub/happy/)
│   ├── qr-hanwoo.svg/.png 한우플러스 QR (https://sgs7640.github.io/hanwoo-ai-insight/)
│   ├── qr-money.svg/.png 머니플러스 QR (https://sgs7640.github.io/ai-life-benefit/)
│   └── qr-feedback.svg/.png 1:1 카톡 오픈채팅 의견함 QR (https://open.kakao.com/o/srFDDH2i)
├── promo/
│   ├── a4-flyer.html     A4 홍보물 (인쇄 CSS, 실제 QR·주소 삽입 완료 v1.0)
│   └── business-card.html 명함 90×50mm 앞/뒷면 (인쇄 CSS, 실제 QR·주소 삽입 완료 v1.0)
├── .nojekyll
└── README.md
```

## 실제 연결된 주소

| 서비스 | 주소 | 비고 |
|---|---|---|
| 한플 한우플러스 | https://sgs7640.github.io/hanwoo-ai-insight/ | GitHub Pages · 라이브 200 확인 · 타이틀 `한우플러스 V5.8.16` |
| 머플 머니플러스 | https://sgs7640.github.io/ai-life-benefit/ | GitHub Pages · 라이브 200 확인 · 타이틀 `AI 머니플러스 V6.3.7` |
| 행플 행복플러스 | https://sgs7640.github.io/plus-hub/happy/ | 이 사이트 안 · 유튜브 https://www.youtube.com/@sidondonsi · 틱톡 https://www.tiktok.com/@kaisi019 |
| 통합 홈 | https://sgs7640.github.io/plus-hub/ | 이 저장소 (`plus-hub`) |
| A4 홍보물 | https://sgs7640.github.io/plus-hub/promo/a4-flyer.html | 인쇄 / PDF 저장 가능 |
| 명함 | https://sgs7640.github.io/plus-hub/promo/business-card.html | 90×50mm 앞/뒷면 |

## 간편 피드백 링크 바꾸는 법 (1줄)

두 페이지 모두 맨 아래 `<script>` 안에 있습니다.

- `index.html`
  ```js
  var FEEDBACK_LINK = "https://open.kakao.com/o/srFDDH2i";
  ```
- `happy/index.html`
  ```js
  var FEEDBACK_LINK = "https://open.kakao.com/o/srFDDH2i";
  ```

지금은 **카카오톡 1:1 오픈채팅 의견함**(`https://open.kakao.com/o/srFDDH2i`)으로 새 창(`target="_blank" rel="noopener"`)에서 바로 열립니다.
주소를 바꿀 때는 위 문자열 한 줄의 URL만 고치면 `[data-feedback-link]` 버튼에 모두 적용됩니다.
값을 비워 두면 버튼을 누를 때 "간편 의견함은 곧 연결됩니다" 안내 토스트가 뜨는 준비 모드로 돌아갑니다.
`promo/a4-flyer.html`의 피드백 밴드 QR도 같은 링크의 `assets/qr-feedback.svg`로 연결되어 있습니다.

## QR 코드 다시 만들기

QR은 `segno`로 생성했습니다 (`error=q`, `border=4`, 색 `#003B29` / 흰 배경, SVG `scale=10`, PNG `scale=32` → 1312×1312).

```bash
python3 -m pip install --user segno
python3 - <<'EOF'
import segno
items = {
    'qr-hub':    'https://sgs7640.github.io/plus-hub/',
    'qr-happy':  'https://sgs7640.github.io/plus-hub/happy/',
    'qr-hanwoo':   'https://sgs7640.github.io/hanwoo-ai-insight/',
    'qr-money':    'https://sgs7640.github.io/ai-life-benefit/',
    'qr-feedback': 'https://open.kakao.com/o/srFDDH2i',
}
for name, url in items.items():
    q = segno.make(url, error='q')
    q.save(f'assets/{name}.svg', scale=10, border=4, dark='#003B29', light='#ffffff')
    q.save(f'assets/{name}.png', scale=32, border=4, dark='#003B29', light='#ffffff')
EOF
```

## 메모

- 구성 서비스는 한플 · 머플 · 행플 세 가지로만 한정했습니다.
- 유튜브·틱톡 채널 소개 문구는 2026-12-23 기준 실제 채널 페이지/서명에서 확인한 내용만 사용했습니다.
- 채널 구독자·팔로워 수는 변동되므로 페이지에 넣지 않았습니다.
- 공개 페이지에는 개인 이메일 주소를 넣지 않습니다.
