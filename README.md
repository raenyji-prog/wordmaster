# wordmaster

Word Master 단어장 (중등 고난도) — 정적 웹 버전.

- 다혜의 하루: https://raenyji-prog.github.io/wordmaster/dahye-day/
- DAY 02 · Describing People (0026–0050): https://raenyji-prog.github.io/wordmaster/day02/

## 구성

- `dahye-day/index.html` — 다혜의 하루 (오늘 루틴, 뉴스·모닝콜, 단어장 12단어, 쌍둥이 문제, 10분 영어). 진행 상황은 `localStorage`에 저장하며 Firebase Realtime Database로 다혜·엄마 기기끼리 실시간 동기화
- `dahye-day/audio/0026.mp3`~`0037.mp3` — 단어 발음 오디오
- `day02/index.html` — 단어 카드 앱 (외부 의존성 없음, SVG 일러스트와 MP3 포함)
- `day02/audio/00xx.mp3` — 단어별 발음 오디오
- 루트 `index.html` — 목록 안내 페이지

### 다혜의 하루 웹판에서 바꾼 점

원본은 `mini-apps/dahye-day/index.html`이고, 웹판은 복사본을 손봐서 올린다.

- 앱 채팅으로만 동작하는 `prompt:` 링크 3개(PDF 받기, 틀린 문제 보내기)는 `data-prompt`로 바꾸고, 누르면 안내 토스트가 뜨게 했다.
- Jua·Gaegu 글꼴을 Google Fonts에서 불러오도록 `<link>`를 추가했다(안 되면 시스템 글꼴로 대체).

새 DAY는 `day01/`, `day03/` 같은 하위 폴더에 `index.html`과 `audio/`를 두고 루트 `index.html`에 링크를 추가하면 됩니다.

## 다혜의 하루 실시간 동기화 (Firebase Realtime Database)

`dahye-day/index.html`은 별도 SDK 없이 **REST `PATCH` + `EventSource`(SSE)** 로 `https://dahye-day-default-rtdb.firebaseio.com/dahye-day/v1` 에 실시간 동기화합니다. `localStorage`는 즉시 저장용 캐시이자 오프라인 대체(연결되면 밀린 변경을 자동 전송)입니다. 헤더의 동기화 표시는 `● 실시간 연결됨`(연결) / `연결 중…` / `오프라인 저장`(연결 끊김) 중 하나로 바뀝니다.

- `GET/PATCH .../dahye-day/v1/checks.json` — `{"dahye_day_2026-12-24_m_dress": true, ...}` (루틴 체크, `localStorage` 키와 같은 이름, `true`/`false`)
- `GET/PATCH .../dahye-day/v1/vocab.json` — `{"dahye_vocab_0026": true, ...}` (단어 `외웠어요`)
- `PUT/PATCH .../dahye-day/v1/content/<YYYY-MM-DD>.json` — `DAYS_DATA`의 그 날짜 항목을 덮어쓰거나 새 날짜를 추가(JSON은 파일 안 `DAYS_DATA`와 같은 모양: `sub, weather, idiom, proverb, essayQ, cheer, issue, articles[{k,t,b,svg}], dict[[단어,설명]], speak{title,time,good,fix,words,note}`, 그리고 `memo`(모닝콜 메모, 문자열 또는 배열), `dinner`(저녁 메뉴 질문/답: 문자열 또는 `{title,question,answer,note}`), `twin`(쌍둥이 문제 배열: `{title,q,choices,hint,answer,explain}` 또는 문자열))
- `PUT/PATCH .../dahye-day/v1/meta.json` — `{updatedAt, dinnerTomorrow|notice|memo}` → 루틴 탭 위 📌 메모 카드(`date`를 넣으면 그 날짜에만 표시)

```bash
# 예: 내일 신문·영어 기록을 재배포 없이 바로 반영
curl -X PATCH "https://dahye-day-default-rtdb.firebaseio.com/dahye-day/v1/content/2026-12-24.json" -H "Content-Type: application/json" -d '{"sub":"오늘 · 제9호 뉴스", "articles":[...], "dict":[...]}'
```

열려 있는 두 기기는 SSE(`EventSource .../dahye-day/v1.json`)로 위 변경을 **즉시** 반영합니다(GitHub Pages 재배포·캐시 기다릴 필요 없음). 보안 규칙은 현재 **테스트 모드(공개 읽기/쓰기, 2027-01-23까지)** 이므로 그 전에 영구 규칙으로 바꿔야 합니다.

## 배포

GitHub Pages가 `gh-pages` 브랜치 루트에서 배포됩니다(저장소 Pages 설정: Deploy from a branch → `gh-pages` / `/`).
수정 후에는 두 브랜치를 함께 갱신하세요:

```
git push origin main
git push origin main:gh-pages
```
