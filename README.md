# wordmaster

Word Master 단어장 (중등 고난도) — 정적 웹 버전.

- DAY 02 · Describing People (0026–0050): https://raenyji-prog.github.io/wordmaster/day02/

## 구성

- `day02/index.html` — 단어 카드 앱 (외부 의존성 없음, SVG 일러스트와 MP3 포함)
- `day02/audio/00xx.mp3` — 단어별 발음 오디오
- 루트 `index.html` — DAY 목록 안내 페이지

새 DAY는 `day01/`, `day03/` 같은 하위 폴더에 `index.html`과 `audio/`를 두고 루트 `index.html`에 링크를 추가하면 됩니다.

## 배포

GitHub Pages가 `gh-pages` 브랜치 루트에서 배포됩니다(저장소 Pages 설정: Deploy from a branch → `gh-pages` / `/`).
수정 후에는 두 브랜치를 함께 갱신하세요:

```
git push origin main
git push origin main:gh-pages
```
