# vibeloomlab.github.io

VibeLoom Lab과 Lapdeck의 소개, 맥 앱 다운로드, 개인정보처리방침 페이지. GitHub Pages로 공개한다: https://vibeloomlab.github.io/lapdeck/

- 로컬에서 보기: `python3 -m http.server 8790`을 실행하고 `http://localhost:8790/lapdeck/`을 연다.
- **지금은 "준비 중" 상태다** (2026-12-29부터). 맥 앱 ZIP과 다운로드 버튼을 내렸다. 다시 공개할 때는 `local-history-2026-12-29` 브랜치의 커밋 `619d03a`에서 버튼과 버전 줄을 되살리고 새 ZIP을 넣는다.
- 맥 앱 새 버전: 옆 폴더의 앱 저장소 `../lapdeck`에서 `scripts/release-mac.sh`로 만든 ZIP을 `lapdeck/`에 넣고, `lapdeck/index.html`과 `lapdeck/en/index.html`의 파일 이름과 버전을 바꾼다.
- 영어판은 `lapdeck/en/`에 있다. 한국어판을 고치면 같이 고친다. 브라우저 언어가 한국어가 아니면 영어판으로 보내고, 주소 끝에 `?ko`가 있으면 보내지 않는다.
- 앱이 다루는 정보가 바뀌면 `lapdeck/privacy.html`과 `lapdeck/en/privacy.html`을 먼저 고친다.
- 외부 글꼴, 쿠키, 분석 도구를 넣지 않는다. 처리방침에 쓰지 않는다고 적었다.

## 올리는 방법

고쳐서 커밋한 뒤 `git push`하면 1분쯤 뒤 사이트에 반영된다. 올리는 즉시 공개되므로, 로컬에서 화면을 확인하고 올린다. 이 맥의 SSH 키로 연결되어 있다: `github-vibeloomlab:vibeloomlab/vibeloomlab.github.io.git`

GitHub와 연결하기 전 이 맥의 커밋은 로컬 브랜치 `local-history-2026-12-29`에 있다. 올리지 않는다.
