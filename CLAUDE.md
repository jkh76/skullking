# CLAUDE.md — 스컬킹 웹 게임

경훈의 개인용 '스컬킹(Skull King)' 웹 게임. 응답과 UI 문구는 한국어로 작성한다.

## HTML 파일 이름 규칙

- 수정본이나 새 버전을 만들어 경훈에게 보여 줄 때는 파일 이름을 `스컬킹.html`로 한다.
- 깃허브에 푸시할 때만 같은 내용을 `index.html`로 올린다. 저장소에는 `스컬킹.html`을 따로 올리지 않는다.
- `스컬킹.html`은 아이콘을 data URI로 넣어 파일 하나로 보이게 하고, `index.html`은 저장소의 아이콘 파일(`favicon-32.png`, `favicon-512.png`, `apple-touch-icon.png`, `manifest.webmanifest`)을 링크한다.

## 작업 방식

- 수정하면 먼저 `스컬킹.html`을 경훈에게 보여 준다. **커밋·푸시는 경훈이 요청할 때만** 한다.
- 푸시할 때마다 시작 화면 맨 아래 `v버전 · 날짜`(`.ver`)를 0.1 올리고 날짜(한국 시간)를 바꾸고, README.md 버전 표에 한 줄 추가한다.

## 구조

- **단일 파일** `index.html` (HTML + CSS + JS 3개 블록). 빌드 도구 없음. `main`에 푸시하면 Vercel(https://skullking-jkh.vercel.app)로 자동 배포.
- 외부 의존성: GSAP 3.12.5(jsdelivr), 구글 폰트 East Sea Dokdo(제목·안내·큰 글씨·규칙 창. 작은 글씨는 고딕).
- 그래픽은 SVG로 직접 그림(원작 일러스트 사용 금지). 효과음은 Web Audio 합성(`SFX`).

## 코드 지도

1. **규칙 엔진** (화면과 분리, node로 테스트 가능)
   - `makeDeck(o)`, `legalMask(hand, plays)`(무늬 따르기), `leadSuitOf(plays)`, `kindOf(play)`(티그리스는 `as`로 해적/백기)
   - `resolveTrick(plays)` → `{mode:'normal'|'kraken'|'whale'|'whale-void', winner, next, would, monster}` (크라켄일 때 다음 선은 화면 쪽 `resolveAndShow()`에서 `leftOf(크라켄 낸 사람)`으로 정함)
   - `captureBonus(plays, res)`, `scoreRound(players, n, o, alliances)`, `roundList(o, hands)`(덱 장수÷인원으로 장수 제한)
   - AI: `aiBid`(승률 합), `aiBidSim`(어려움: 남은 카드를 무작위로 나눠 비딩 후보별 시뮬레이션), `aiChoose`(필요 트릭 수에 맞춰 이길/질 카드 선택, 어려움은 `beatChance`로 안전한 카드), `aiCannon`
2. **카드 그림** `ART` — `ART.svg(card)`, `ART.back()`, 공용 그라데이션 `ART.DEFS`(`#svgdefs`에 삽입)
3. **화면·진행**
   - 설정: `SET`(localStorage `skullking.settings.v1`, 기본값 모든 규칙 켜짐 + 마지막 설정 기억), `buildSetup()`
   - 시작: `startGame()` → `rouletteOrder()`(해저탐험 방식 룰렛: 1번만 룰렛, 나머지 랜덤) → `playRound()` × N → `finalScreen()`
   - 라운드: `dealAnim()`(Hit, Stay 방식 딜링) → `biddingPhase()`(+`yohoho()`) → `shotPhase()`(라스칼+캐논볼) → `playTrick()` × n → `resolveAndShow()` → `ability()` → `roundEnd()`
   - `trickOrder(leader)`: 2인은 그레이비어드(`'G'`)가 항상 두 번째(그가 이기면 첫 번째). 손패는 섞인 순서대로 맨 위부터 냄. 그레이비어드는 점수·기록 표시 없음(경훈 결정). 그가 트릭을 이기면 `ghostSpin()`으로 유령이 테이블 가운데를 한 바퀴 도는 연출
   - 핫시트: 사람이 2명 이상이면 `curtain()`으로 손패 가림, `G.viewer`가 지금 손패를 보는 사람
   - 렌더: `render()`(상단, 순서 줄 `#order`, 자리 칸 `#seats`, 덱), `renderHand()`/`layoutHand()`, `renderTrick()`, `fitTrick()`(트릭 카드 크기 `--tw`를 테이블 크기·인원에 맞춤)
   - `#act`는 손패 위에 떠 있는 버튼 창(테이블 크기 고정용). 특수 카드를 처음 고르면 `cardDesc()` 설명 표시. 비딩 버튼에는 성공 점수, 고르면 `bidOutcome()`으로 얻고 잃는 점수 안내. 벤트 능력 뒤 새로 받은 카드는 `.newcard`로 강조

## 확정된 규칙 결정 (바꾸지 말 것)

- 공식 신판 룰북 기준. 인어+스컬킹(해적 유무 무관) → 인어 승리, 보너스는 인어의 스컬킹 포획(+40)만.
- 티그리스는 낼 때 팝업으로 해적/백기 선택. **해적으로 낸 티그리스는 보너스 계산에서도 해적**(스컬킹이 잡으면 +30, 인어를 잡으면 +20). 해적 능력은 없음.
- 크라켄: 트릭 무효, **크라켄을 낸 사람의 왼쪽 사람**이 다음 시작(경훈 결정, 2026-11-29. `leftOf()`. 2인은 나 → 그레이비어드 → 상대 순 자리). 흰고래: 숫자만 비교(동점은 먼저 낸 카드), 숫자가 없으면 무효 + 흰고래 낸 사람이 다음 시작. 둘 다 나오면 나중에 낸 쪽 효과만.
- 해적 능력은 그 해적으로 트릭을 **이겼을 때만** 즉시 발동. 마지막 트릭에서 로지·벤트·후아니타는 건너뜀.
- 화면 배치(휴대폰 세로): 상단 바 → 테이블 → 손패 → 자리 칸(맨 아래, 한 줄 4명). 가로 낮은 화면은 자리 칸이 왼쪽 세로줄.
