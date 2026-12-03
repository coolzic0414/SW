# 순천향 캠퍼스 길찾기

지금 위치에서 순천향대학교(아산) 캠퍼스 건물까지 **걸어가는 길과 시간**을 알려주는 모바일 웹입니다.
강의실 번호를 넣으면 그 강의실이 있는 건물의 **들어갈 문까지** 가장 빠른 길을 그려 줍니다.

**👉 https://sch-campus-nav.vercel.app** (폰에서 열고 위치 권한을 허용하세요)

<p>
  <img src="docs/images/shortcut.jpg" width="240" alt="건물 통과 지름길 화면">
  <img src="docs/images/room-code.jpg" width="240" alt="강의실 번호 9115 검색 화면">
  <img src="docs/images/exit-door.jpg" width="240" alt="학예관에서 동문으로 나가기 안내 화면">
</p>

## 왜 만들었나

새 학기 첫 주, 시간표에는 `9115`, `U524` 같은 강의실 번호만 적혀 있습니다. 이게 어느 건물인지 신입생은 모릅니다.
지도 앱을 켜도 카카오맵·네이버지도는 캠퍼스 안 보행로와 건물 출입구를 잘 모릅니다. 그래서 건물 한가운데 점 하나까지만 데려다주거나, 큰길로 돌아가라고 하거나, 건물 뒤편 엉뚱한 쪽으로 안내합니다. 건물 1층을 지나가면 훨씬 빠른 길도 지도에는 없습니다.

이 앱은 캠퍼스 보행로와 **실제 출입구 47곳**을 직접 조사해서, 재학생이 실제로 다니는 길로 안내합니다.

## 할 수 있는 것

- **강의실 번호·건물 이름으로 찾기** — 시간표에 적힌 번호를 그대로 넣으면 됩니다.

  | 입력 | 찾아 주는 곳 |
  |---|---|
  | `9115` | 공학관 1층 |
  | `U524` | 유니토피아관 5층 |
  | `공학관305` | 공학관 3층 |
  | `BRIX`, `미디어랩스` | 이름 일부로 찾기 |
  | `향2`, `글빌`, `교식`, `미랩` | 학생들이 쓰는 줄임말 |

- **현재 위치에서 출발** — 위치를 허용하면 지금 있는 곳에서 출발합니다. 건물 안에 있으면 그 건물에서 출발하고, **목적지 쪽에 있는 문**을 골라 "동문으로 나가기"처럼 알려줍니다. 목적지 쪽 문이 가장 빨리 닿는 문보다 30초 넘게 느리면 빠른 문을 씁니다.
- **건물 통과 지름길** — 유니토피아관·향설생활관1·향설생활관2처럼 1층을 지나갈 수 있는 건물은 통과해서 갑니다. 이때 일반 길(회색 점선)을 같이 그리고 몇 분 빨라지는지 보여줍니다.
- **계단 피하기** — 다쳤거나 짐이 많을 때 스위치를 켜면 계단을 피해 돌아가는 길을 알려줍니다. 앱을 열 때마다 꺼진 채로 시작합니다.
- **언덕 반영** — 산길계단·비탈길은 오르막과 내리막 시간을 따로 계산합니다.
- **지도 모양** — 오른쪽 위 버튼으로 어두운 지도(기본)·밝은 지도·실사 지도(위성사진)를 고릅니다.
- **단계별 안내·로드뷰** — 꺾이는 곳마다 안내하고, 도착 건물의 로드뷰 사진을 보여줍니다.
- **자주 가는 곳** — 첫 화면에서 도서관·학생회관·식당 등까지 지금 몇 분인지 보여줍니다.
- **캠퍼스 밖 안내** — 학교 밖에서 열면 '경로를 계산할 수 없습니다' 대신 캠퍼스 밖이라고 알려줍니다.
- **PC 화면** — 넓은 화면에서는 왼쪽 패널과 지도로 나눠 보여줍니다.

<p>
  <img src="docs/images/stairs.jpg" width="200" alt="계단 피하기를 켠 화면">
  <img src="docs/images/map-light.jpg" width="200" alt="밝은 지도">
  <img src="docs/images/map-satellite.jpg" width="200" alt="실사 지도">
</p>
<img src="docs/images/desktop.jpg" width="640" alt="PC 화면">

## 사용법

1. 휴대폰에서 https://sch-campus-nav.vercel.app 을 열고 위치 권한을 허용합니다.
2. 아래 칸(목적지)에 강의실 번호나 건물 이름을 넣습니다. 예: `9115`
3. 지도에 길이 그려지고, 아래 카드에 도착 시각·걸리는 시간·거리와 나갈 문이 나옵니다.
4. 카드를 위로 올리면 꺾이는 곳마다 단계별 안내가 나옵니다.
5. 다른 곳에서 출발하고 싶으면 위 칸(출발)을 눌러 건물을 고릅니다. ⇅ 버튼은 출발과 목적지를 바꿉니다.
6. 계단을 피하고 싶으면 카드의 **계단 피하기** 스위치를 켭니다.

## 한계 (솔직하게)

- **건물 문 앞까지 안내합니다.** 강의실 번호를 넣으면 층은 알려주지만, 건물 안의 계단·복도 안내는 아직 없습니다.
- **예상 시간은 계산값입니다.** 평지·계단·오르막 속도를 정해 놓고 계산한 값이며, 실제로 걸어서 맞춰 본 것은 아닙니다.
- 출입구 47곳 중 7곳은 로드뷰가 닿지 않아 위성 사진으로만 찍었습니다 (`data/doors.json` 의 `confirmed: false`).
- 밤·주말에 잠기는 건물도 지름길로 안내합니다.

## 실행하기

### 준비물

- [Node.js](https://nodejs.org/) 24 이상 (npm 포함)
- 카카오 JavaScript 키 (아래 3번)
- Python 3 — 데이터를 다시 만들 때만 필요합니다. 표준 라이브러리만 써서 따로 설치할 패키지는 없습니다.

### 1. 코드 받기

```bash
git clone https://github.com/coolzic0414/SW.git
cd SW
```

### 2. 패키지 설치

```bash
npm install
```

### 3. 카카오 키 넣기

로드뷰 사진과 카카오 2D 지도(`/?kakao`)를 쓰려면 카카오 JavaScript 키가 필요합니다.

1. [카카오 개발자센터](https://developers.kakao.com/)에 로그인 → **내 애플리케이션** → 애플리케이션 추가
2. **앱 키**에서 **JavaScript 키**를 복사합니다.
3. 같은 JavaScript 키 설정의 **JavaScript SDK 도메인**에 `http://localhost:5173` 을 등록합니다.
4. `.env.example` 을 `.env` 로 복사하고 키를 넣습니다.

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

```
VITE_KAKAO_JS_KEY=복사한_자바스크립트_키
```

### 4. 실행

```bash
npm run dev                 # http://localhost:5173
```

브라우저에서 http://localhost:5173 을 엽니다. 포트는 카카오에 등록한 주소와 맞추려고 5173 으로 고정돼 있습니다.

### 명령어

| 명령 | 하는 일 |
|---|---|
| `npm run dev` | 개발 서버 |
| `npm test` | 단위 테스트 41개 (강의실 코드 해석, 경로 탐색, 현재 위치 출발, 안내 문구) |
| `npm run graph` | `data/` 의 원본으로 보행 그래프(`outdoor-graph.json`)를 다시 만들고 경로 규칙을 검사 |
| `npm run check:routes` | 경로 규칙만 검사 — "공학관 → 미랩은 산길계단으로 내려간다" 같은 재학생 확인 사항 27개 |
| `npm run build` | 배포용 빌드 (`dist/`) |

개발 서버에서만 열리는 화면: `/?edit` 출입구 찍는 도구, `/?gl` MapLibre 실험 지도. 배포본에는 들어가지 않습니다.

### 자주 생기는 문제

| 증상 | 확인할 것 |
|---|---|
| 로드뷰나 카카오 지도가 안 뜸 | `.env` 의 키가 맞는지, 카카오 **JavaScript SDK 도메인**에 지금 주소(`http://localhost:5173`)가 있는지 |
| 5173 포트가 이미 쓰이고 있다는 오류 | 켜 둔 다른 개발 서버를 끄고 다시 실행 (포트를 바꾸면 카카오 도메인도 바꿔야 함) |
| "캠퍼스 밖" 안내만 나옴 | 학교 밖에서는 현재 위치 출발이 안 됩니다. 위 칸에서 출발 건물을 고르세요 |
| 위치가 안 잡힘 | 브라우저 위치 권한 허용, 휴대폰은 https 주소(배포본)에서 열기 |

### 배포

배포본은 [Vercel](https://vercel.com/)에 올립니다.

```bash
npx vercel build --prod
npx vercel deploy --prebuilt --prod
```

배포 주소도 카카오 **JavaScript SDK 도메인**에 등록해야 로드뷰가 뜹니다.

## 어떻게 동작하나

```
OpenStreetMap 보행로 ─┐
조사한 출입구 47곳 ────┤                         ┌─ 다익스트라 최단 경로 (브라우저)
손으로 넣은 길·지름길 ─┼─ tools/extract_paths.py ──┤
경사·막힌 길 ─────────┘    → outdoor-graph.json    └─ MapLibre 3D 지도에 그리기
```

- **보행 그래프**: OSM 보행로에 조사한 출입구, 재학생이 알려준 길(산길계단, 걷고싶은 길 등), 건물 관통 구간을 더해 만듭니다. 노드는 수백 개라 서버 없이 브라우저에서 바로 계산합니다.
- **걷는 시간**: 길 종류마다 걷는 속도를 정해 두고, 계단·비탈은 오르막과 내리막을 따로 셉니다. 건물 안은 복도·문 통과를 감안해 조금 느리게 칩니다.
- **출입구**: OSM 에는 캠퍼스 출입구 정보가 없습니다. 카카오 로드뷰에서 문이 보이는 방향을 여러 촬영 지점에서 읽고, 그 방향선이 만나는 곳으로 위치를 잡았습니다. 근거는 `data/door-evidence.json` 에 남겨 두었습니다.
- **건물 허브 통과 금지**: 건물 대표점은 출발·도착에만 씁니다. 그래야 "통과할 수 있는지 모르는 건물을 가로지르는" 경로가 안 나옵니다. 실제로 통과할 수 있는 곳만 `data/shortcuts.json` 에 넣습니다.
- **나갈 문 고르기**: 건물 안에서 출발하면 그 건물 문 가운데 목적지 건물의 문과 가장 가까운 문을 출발점으로 잡습니다. 그 길이 가장 빨리 닿는 문보다 30초 넘게 느리면 빠른 문으로 바꿉니다 (`src/lib/campus.ts`).
- **화면**: 기본 화면은 MapLibre 3D 지도입니다. 카카오 2D 지도는 `/?kakao` 로 엽니다.

## 사용한 오픈소스와 API

| 이름 | 종류 | 어디에 썼나 | 라이선스 |
|---|---|---|---|
| [OpenStreetMap](https://www.openstreetmap.org/) | 지도 데이터 | 캠퍼스 건물 외곽선과 보행로 — 보행 그래프의 바탕 | ODbL 1.0 |
| [MapLibre GL JS](https://maplibre.org/) | 지도 엔진 | 3D 건물, 경로선, 지도 돌리기·기울이기 | BSD-3-Clause |
| [OpenFreeMap](https://openfreemap.org/) | 지도 타일 | 어두운·밝은 배경 지도 | OpenMapTiles · OSM 데이터 |
| [카카오맵 API](https://apis.map.kakao.com/) | 지도·로컬 API | 로드뷰 사진, 2D 지도(`/?kakao`), 출입구 찾기 도구의 장소·주소 검색 | 카카오 이용약관 |
| Esri World Imagery | 위성사진 타일 | 실사 지도, 건물 지붕 색 뽑기 | Esri 이용약관 |
| [React](https://react.dev/) 19 | UI 라이브러리 | 화면 구성 | MIT |
| [TypeScript](https://www.typescriptlang.org/) 5 | 언어 | 타입 검사 | Apache-2.0 |
| [Vite](https://vite.dev/) 7 | 빌드 도구 | 개발 서버·배포용 빌드 | MIT |
| [Tailwind CSS](https://tailwindcss.com/) 4 · [shadcn/ui](https://ui.shadcn.com/) · [Base UI](https://base-ui.com/) | 스타일·UI 부품 | 버튼, 카드, 선택 상자 | MIT |
| [lucide](https://lucide.dev/) | 아이콘 | 화면 아이콘 | ISC |
| [Pretendard](https://github.com/orioncactus/pretendard) | 글꼴 | 앱 글꼴 | OFL 1.1 |
| [Playwright](https://playwright.dev/) | 브라우저 자동화 (개발용) | 화면 확인·출입구 조사 스크립트 | Apache-2.0 |

## 폴더

```
src/
  App.tsx              화면 (검색 카드, 바텀시트, 지도 그리기)
  AppGL.tsx            MapLibre 3D 지도 화면
  apex/kit.tsx         3D 지도 색·레이어 (어두운·밝은·실사)
  ui/                  화면 부품 (로드뷰 등)
  lib/graph.ts         최단 경로 탐색
  lib/campus.ts        데이터 묶기, 건물/현재 위치 출발, 나갈 문 고르기
  lib/roomCode.ts      강의실 코드·건물 이름 해석
  lib/steps.ts         단계별 안내 문구
  lib/*.test.ts        단위 테스트
data/                  건물·출입구·보행로 원본과 생성된 그래프 (각 파일 맨 위 _what/_why 에 설명)
  buildings.json         건물 외곽선 (OSM)
  doors.json             조사한 출입구
  door-evidence.json     출입구 위치의 근거 (로드뷰 방향선)
  shortcuts.json         1층을 통과할 수 있는 건물 구간
  paths-manual.json      손으로 넣은 길 (산길계단 등)
  blocked-ways.json      OSM 에는 있지만 실제로 못 걷는 길
  outdoor-graph.json     위 원본으로 만든 보행 그래프
  room-codes.json        강의실 코드 → 건물
tools/
  extract_buildings.py   OSM 에서 건물 외곽선 뽑기
  extract_paths.py       보행 그래프 만들기
  route_rules.ts         경로 규칙 검사
  building_colors.mjs    위성사진에서 지붕 색 뽑기
docs/                  설계 문서, README 그림
```

도구 스크립트가 만드는 스크린샷 같은 중간 파일은 `tmp/` (또는 환경변수 `OUT_DIR`)에 쌓이고 레포에는 올라가지 않습니다.

## 테스트

```bash
npm test               # 단위 테스트 41개
npm run check:routes   # 경로 규칙 27개
```

경로 규칙은 재학생이 알려준 동선("공학관 → 미랩은 산길계단으로 내려간다" 등)을 한 번에 검사합니다. 데이터나 경로 계산을 고친 뒤에는 둘 다 돌려서 다른 길이 깨지지 않았는지 확인합니다.

## 개발 과정

| 날짜 | 한 일 |
|---|---|
| 11.12 | 주제 확정, 설계 문서 |
| 11.18 | 첫 공개 — 현재 위치 출발, 강의실 검색, 건물 통과 지름길, PC 화면 |
| 11.19 | 3D 지도를 기본 화면으로, 캠퍼스 밖 안내 |
| 11.22 | 앙뜨레프레너관 통과 길 |
| 11.27 | 누르는 곳을 넓히고 버튼·카드 눌림 반응 통일 |
| 11.28 | 지도 모양(어두운·밝은·실사), 계단 피하기, 실제 지붕 색 |
| 12.02 | 건물 안에서 목적지 쪽 문으로 출발 |

자세한 변경은 [커밋 기록](https://github.com/coolzic0414/SW/commits/main)에 있습니다.

## 역할

| 역할 | 맡은 일 |
|---|---|
| 기획·조사 | 문제 정의, 강의실 번호 체계 조사, 설계 |
| 데이터 조사 | 건물 외곽선, 출입구 위치, 계단·지름길 확인 |
| 길찾기 로직 | 보행 그래프, 최단 경로, 지름길·계단 규칙 |
| 화면·지도 | React 화면, 3D 지도, 지도 모양 |
| GitHub·배포·발표 | 저장소 관리, README, 배포, 발표자료 |

## 기여하기

- 길이 이상하거나 출입구 위치가 틀렸으면 [이슈](https://github.com/coolzic0414/SW/issues)로 알려주세요. 어느 건물에서 어디로 갔는지 적어 주면 고치기 쉽습니다.
- 출입구·길 데이터는 `data/` 의 JSON 텍스트 파일이라 직접 고쳐서 PR 을 보낼 수 있습니다.
  1. 브랜치를 만듭니다: `git switch -c 브랜치이름`
  2. `data/` 를 고친 뒤 `npm run graph` 로 그래프를 다시 만들고 경로 규칙이 다 통과하는지 확인합니다.
  3. 커밋하고 `git push origin 브랜치이름` 한 뒤 GitHub 에서 PR 을 엽니다.

## 데이터 출처와 라이선스

- **코드**: MIT — [LICENSE](LICENSE)
- **지도 데이터**: 건물 외곽선과 보행로는 [OpenStreetMap](https://www.openstreetmap.org/copyright) 에서 가져왔습니다. © OpenStreetMap contributors. OSM 에서 파생된 `data/` 의 파일(`osm-campus.xml`, `buildings.json`, `outdoor-graph.json` 등)은 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 을 따릅니다. 자세한 내용은 [data/LICENSE.md](data/LICENSE.md).
- **배경 지도**: [OpenFreeMap](https://openfreemap.org/) — © OpenMapTiles © OpenStreetMap contributors
- **지도 화면·로드뷰**: [카카오맵 API](https://apis.map.kakao.com/) 를 쓰며 카카오 이용약관을 따릅니다.
- **위성사진**: Esri World Imagery — 출처: Esri, Maxar
- **글꼴**: [Pretendard](https://github.com/orioncactus/pretendard) (SIL Open Font License 1.1)
- **UI**: React, Vite, Tailwind CSS, shadcn/ui, Base UI, lucide 아이콘 — 각 라이선스를 따릅니다.
