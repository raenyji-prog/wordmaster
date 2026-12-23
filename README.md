# wordmaster

Word Master 단어장 (중등 고난도) — 정적 웹 버전.

- 다혜의 하루: https://raenyji-prog.github.io/wordmaster/dahye-day/
- DAY 02 · Describing People (0026–0050): https://raenyji-prog.github.io/wordmaster/day02/

## 구성

- `dahye-day/index.html` — 다혜의 하루 (오늘 루틴, 뉴스·모닝콜, 단어장 12단어, 쌍둥이 문제, 10분 영어). 진행 상황은 기기별 `localStorage`에 저장
- `dahye-day/audio/0026.mp3`~`0037.mp3` — 단어 발음 오디오
- `day02/index.html` — 단어 카드 앱 (외부 의존성 없음, SVG 일러스트와 MP3 포함)
- `day02/audio/00xx.mp3` — 단어별 발음 오디오
- 루트 `index.html` — 목록 안내 페이지

### 다혜의 하루 웹판에서 바꾼 점

원본은 `mini-apps/dahye-day/index.html`이고, 웹판은 복사본을 손봐서 올린다.

- 앱 채팅으로만 동작하는 `prompt:` 링크 3개(PDF 받기, 틀린 문제 보내기)는 `data-prompt`로 바꾸고, 누르면 안내 토스트가 뜨게 했다.
- Jua·Gaegu 글꼴을 Google Fonts에서 불러오도록 `<link>`를 추가했다(안 되면 시스템 글꼴로 대체).

새 DAY는 `day01/`, `day03/` 같은 하위 폴더에 `index.html`과 `audio/`를 두고 루트 `index.html`에 링크를 추가하면 됩니다.

## 배포

GitHub Pages가 `gh-pages` 브랜치 루트에서 배포됩니다(저장소 Pages 설정: Deploy from a branch → `gh-pages` / `/`).
수정 후에는 두 브랜치를 함께 갱신하세요:

```
git push origin main
git push origin main:gh-pages
```
