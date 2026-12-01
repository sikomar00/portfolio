# 김영식 포트폴리오

현장의 반복 업무를 찾아 AI로 자동화하고, 필요한 도구는 시제품으로 만들어 검증하는 AX 기획자입니다. 구현은 AI(Claude, ChatGPT)를 활용하고, 저는 문제 정의와 기획, 결과 검증을 맡습니다.

- **포트폴리오:** https://kim-portfolio-virid.vercel.app
- **이력서:** https://kim-portfolio-virid.vercel.app/resume.html (AX·업무 자동화 기획) · [서비스 기획·PM판](https://kim-portfolio-virid.vercel.app/resume.html?v=pm)
- **연락:** ys.doing1@gmail.com · [GitHub](https://github.com/sikomar00)

## 무엇이 들어 있나

6개 프로젝트의 진행 과정과 근거 자료입니다.

| 프로젝트 | 한 줄 소개 | 형태 | 데모 |
|---|---|---|---|
| Notidian | 노션 페이지·DB 사이의 연결을 그래프로 보여 주는 Chrome 확장 | 개인 · 2026.11 | [Chrome 웹스토어](https://chromewebstore.google.com/detail/notidian/kgaoohggnoilgplbkddjajanabgplkfl) |
| TechRadar | AI로 개발하는 사람을 위한 기술 동향·보안 점검 서비스 | 팀 3인 · 2026.11 | [techradar-theta.vercel.app](https://techradar-theta.vercel.app) |
| smart-factory | 공장 설비 보안 패치의 진행·보류 근거를 한곳에 기록하는 관리 앱 | 팀 3인 · 2026.10 | [patchfactory.vercel.app](https://patchfactory.vercel.app) |
| 설비 예측 정비 대시보드 | 센서 데이터로 당일 고장 위험이 높은 설비를 판별하는 대시보드 | 팀 3인 · 2026.09~10 | [fpm-dashboard-three.vercel.app](https://fpm-dashboard-three.vercel.app) |
| OneTryEsEn | 영어·스페인어·한국어를 한 화면에서 비교하는 스페인어 학습 사전 | 개인 · 2026.10 | [onetryesen.vercel.app](https://onetryesen.vercel.app) |
| HiMedi | 명상을 AR 놀이로 바꾼 아동용 명상 앱 | 팀 5인 · 2023 | Unity AR 앱이라 [시연 영상](https://youtu.be/f85FlpePHr0) |

웹 데모는 모두 로그인이나 가입 없이 바로 열립니다. 로그인이 필요한 두 서비스는 로그인 화면에 체험 버튼이 있습니다.

## 읽는 법

- **폭 900px 이상 화면**: 화면이 고정된 채, 스크롤하는 만큼 책 8권(소개, 아이디어와 판단, 프로젝트 6개)이 **가로로 흘러가며** 차례로 펼쳐집니다. 지금 읽는 책은 오른쪽으로 펼쳐지고 나머지는 책등만 보입니다. 책등을 누르면 그 책으로 이동합니다.
- **폭이 좁은 화면(폰 등)**: 책이 세로로 차례로 펼쳐지고 접힙니다.
- 맨 끝 책장에서 책을 누르면 그 책만 따로 볼 수 있습니다.
- 자동 펼침이 불편하면 맨 위의 **모두 펼쳐 보기** 버튼을, 눈이 편한 쪽을 고르려면 **밝게/어둡게 보기** 버튼을 쓰세요.
- 인쇄하면 전부 펼쳐서 나옵니다. 기기의 "움직임 줄이기" 설정을 켜 두면 처음부터 전부 펼쳐집니다.

## 근거 작성 원칙

이 저장소의 글은 아래 규칙을 지켜 썼습니다.

- 모든 주장에 PR·커밋·문서 링크를 붙입니다.
- 역할을 **본인 / Claude / 팀원**으로 나눠 적습니다. 구현은 대부분 제가 요청하고 Claude가 작성했습니다.
- 따옴표 인용은 Claude 대화 기록이나 PR·작업 기록에 남은 문장만 쓰고, 맞춤법과 띄어쓰기까지 원문 그대로 옮깁니다. 원문을 확인할 수 없는 내용은 따옴표 없이 쓰고 "본인 진술"로 표시합니다.
- 팀 합산 숫자(테스트 509개, QA 29항목)는 제 몫이 아니라 팀 합산으로 적습니다.
- 합성·가상 데이터, 한 PC에서만 잰 값, 효과 미측정은 본문에 조건을 그대로 적습니다.
- 화면 캡처: TechRadar는 운영 화면을 로그인 전 상태로 직접 캡처했습니다. '아이디어와 판단' 책의 Notidian·Udemy 툴킷 그림은 각 저장소의 시험 도구로 예시 데이터나 모의 Udemy 화면을 띄워 찍었습니다. 나머지는 각 저장소의 `docs`에 있던 이미지입니다. 출처는 캡션에 적었습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 포트폴리오. 한 파일에 CSS·JS가 들어 있고 외부 라이브러리가 없습니다. |
| `resume.html` | 이력서. A4 인쇄용. 기본은 AX·업무 자동화 기획판이고, 주소 뒤에 `?v=pm`을 붙이면 서비스 기획·PM판(한 줄 소개와 경력·프로젝트 순서만 다름)이 됩니다. 공개본에는 전화번호를 넣지 않습니다. |
| `assets/` | 화면 캡처 14장 |

## 만든 방식

- 순수 HTML·CSS·JavaScript이며 빌드 과정이 없습니다.
- **가로 모드**: 화면을 맨 위에 고정(`position: sticky`)하고, 스크롤 위치 하나로 펼친 책·카드 안 내용 위치·가로 위치를 모두 계산합니다. 마우스 휠을 가로채지 않으므로 스크롤 막대, 키보드, 터치가 그대로 동작합니다. 전체 구간(약 19,000px)을 한 프레임에 36px씩 끝까지 스크롤하며 6번 재 보니 559프레임에서 평균 8.5~9.5ms(120Hz 화면)였습니다. 25ms를 넘는 느린 프레임은 회차마다 2~11개(가장 긴 프레임 37~109ms)였고 나오는 위치는 매번 달랐습니다. Notidian을 넣기 전 버전도 같은 조건에서 비슷하게 나와서, 페이지 자체보다 측정한 PC 상태의 영향으로 봅니다.
- **세로 모드**: 책이 넘어갈 때 화면이 흔들리지 않도록 브라우저의 스크롤 고정(`overflow-anchor`)을 쓰고, 지원하지 않는 브라우저는 대체 경로를 씁니다. 375px 폭에서 책 8권을 끝까지 넘기며 3번 재 보니, 넘어갈 때 보고 있던 책의 위치 흔들림은 최대 0.5px였습니다. 스크롤 고정을 넣기 전에 잰 값은 16.3px였습니다(책 7권일 때).
- **가독성**: 본문 글자의 81%가 16px이고 14px 미만은 3.9%(칩·번호)입니다. 긴 문단은 문장 끝에서 줄을 나눴고(단어는 바꾸지 않음), 한 줄 평균은 약 31자입니다(1280px 화면에서 모두 펼친 상태, 두 줄 이상인 문단·목록·표 칸 기준). 색 대비는 밝은 모드와 어두운 모드 모두 4.5:1 미달이 0건이었습니다.
- 키보드 조작, 포커스 표시, 이미지 대체 텍스트를 넣었고, 가로 모드에서 접힌 책 안의 링크는 Tab으로 잡히지 않게(`inert`) 했습니다.
- 위 측정은 모두 한 PC의 Chromium 계열 브라우저(기본 글자 크기 16px)에서 스크롤을 코드로 일으켜 쟀습니다(2026-11-30, 책 8권 기준).

## 배포

`main`에 push하면 Vercel이 자동으로 배포합니다.

데모까지 모두 무료 플랜으로 돌립니다(Vercel 프로젝트 5개, Supabase 프로젝트 2개).

| 데모 | 코드 | 서버 | DB | 비고 |
|---|---|---|---|---|
| TechRadar | 개인 사본 [techradar-archive](https://github.com/sikomar00/techradar-archive)의 `portfolio-demo` 브랜치 | Vercel (Next.js) | Supabase | 팀 키가 회수되어 AI를 Gemini 무료 API로 교체. "둘러보기"는 방문자별 익명 계정, 체험 관리자는 쓰기 동작이 서버에서 막힘 |
| smart-factory | 비공개 사본의 `portfolio-demo` 브랜치(팀원 이메일이 든 백업 때문에 비공개) | Vercel (Next.js) | Supabase | 팀 백업 데이터를 그대로 복원하고 이메일만 가림. 매일 04:00(KST)에 백업 상태로 되돌림. AI·일일 수집은 끔 |
| 설비 대시보드 | [저장소](https://github.com/sikomar00/Facility-Predictive-Maintenance-Dashboard) `main` | Vercel (Python, Dash) | 없음(CSV·JSON) | |
| OneTryEsEn | [저장소](https://github.com/sikomar00/OneTryEsEn) `main` | Vercel (Python) | 없음 | NVIDIA 무료 API, IP당 분당 16회 제한 |

## 아직 확인하지 못한 것

- Safari, Firefox, 실제 휴대폰에서의 모습
- 실제 마우스 휠·트랙패드로 스크롤할 때의 체감 (측정은 코드로 스크롤해서 했습니다)
- 사용자 수나 도입 효과 (측정하지 않았습니다)
