# wordmaster

Word Master 단어장 (중등 고난도) — 정적 웹 버전.

- 다혜의 하루: https://raenyji-prog.github.io/wordmaster/dahye-day/
- DAY 02 · Describing People (0026–0050): https://raenyji-prog.github.io/wordmaster/day02/
- DAY 02 오답 8단어 클릭 학습지 (12/29 시험): https://raenyji-prog.github.io/wordmaster/day02-review/

## 구성

- `dahye-day/index.html` — 다혜의 하루 (오늘 루틴, 뉴스·모닝콜, 단어장 12단어, 쌍둥이 문제, 10분 영어 + **태블릿 가로 대시보드**: 큰 시계·날씨, 주간 6일 챌린지→용돈 3,000원, 이번 주 일정, D-Day 보드, 원터치 미니 우체통). 진행 상황은 `localStorage`에 저장하며 Firebase Realtime Database로 다혜·엄마 기기끼리 실시간 동기화
- `dahye-day/audio/0026.mp3`~`0037.mp3` — 단어 발음 오디오
- `day02/index.html` — 단어 카드 앱 (외부 의존성 없음, SVG 일러스트와 MP3 포함)
- `day02-review/index.html` — DAY 02 오답 8단어(0029·0033·0034·0035·0036·0039·0042·0050) 클릭 학습지: 오답 한눈에 · 콕콕 클릭 퀴즈 9문제 · 글자 톡톡 퍼즐 8단어. 발음은 `../day02/audio/*.mp3` 재사용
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

### 태블릿 가로 대시보드 (2026-12-24 추가)

`다혜의 하루`의 기본 화면은 **태블릿 가로 대시보드**(3컬럼)이고, 상단 `📚 하루 탭` 버튼으로 기존 5개 탭 화면을 그대로 쓸 수 있습니다(모바일에서는 대시보드 카드가 세로로 쌓임).

- **시계 카드** — 큰 디지털 시계, 날짜, 오늘 날씨/마스크(`content/<오늘>.weather`), `☀️ 화면 켜짐 유지`(Screen Wake Lock API), `🌙 밤 모드`(부드러운 다크 테마)
- **주간 6일 챌린지 → 용돈 3,000원** — 이번 주 월~일 7칸 중 목표(기본 `6일`)를 채우면 오리지널 파스텔 마법소녀 친구 3마리 SVG가 0→6단계로 완성(0일 스케치 → 1일 핑크 → 2일 하늘 → 3일 노랑 → 4일 리본·배경 → 5일 별 요술봉 → 6일 완성 반짝이)되고 `용돈 +3,000원`이 받을 용돈(미지급)에 적립. 엄마가 `지급 완료`를 누르면 누적 받은 용돈으로 이동. 목표 일수·금액은 ⚙️에서 수정. 오늘 루틴 19/19를 다 체크하면 오늘 칸도 자동 체크.
- **이번 주 일정 보드** — 12/25~12/31 확정 일정 + 평소 고정 일정(추가/삭제 가능, `매주 반복` 체크로 평소 고정에 추가). 오늘 행과 다음 일정이 강조 표시
- **D-Day 보드** — `D-N` / `D-DAY` / `D+N` 자동 계산(추가/삭제 가능)
- **미니 우체통** — `숙제 끝!`, `배고파요`, `준비물 필요해요`, `전화해 주세요` 원터치 + 한 줄 입력 → 엄마 폰에서 `확인`

추가된 Firebase 노드(모두 `/dahye-day/v1/` 아래, SSE로 실시간 양방향 동기화):

- `allowance` — `{goalDays, amount, weeks: {"<월요일 YYYY-MM-DD>": {days: {"<날짜>": true}, completedAt, amount, paid, paidAt, paidAmount}}}`
- `schedule` — `{days: {"<YYYY-MM-DD>": {note, items: {<id>: {time, text, emoji, off}}}}, regular: {<id>: {weekday, time, text}}}`
- `ddays` — `{<id>: {emoji, label, date: "YYYY-MM-DD", memo}}`
- `requests` — `{<id>: {emoji, text, at, done, doneAt}}`(확인·삭제 후 비워 둠)


열려 있는 두 기기는 SSE(`EventSource .../dahye-day/v1.json`)로 위 변경을 **즉시** 반영합니다(GitHub Pages 재배포·캐시 기다릴 필요 없음). 보안 규칙은 현재 **테스트 모드(공개 읽기/쓰기, 2027-01-23까지)** 이므로 그 전에 영구 규칙으로 바꿔야 합니다.

## 배포

GitHub Pages가 `gh-pages` 브랜치 루트에서 배포됩니다(저장소 Pages 설정: Deploy from a branch → `gh-pages` / `/`).
수정 후에는 두 브랜치를 함께 갱신하세요:

```
git push origin main
git push origin main:gh-pages
```
