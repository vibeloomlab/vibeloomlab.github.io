# vibeloomlab.github.io

VibeLoom Lab과 Lapdeck의 소개, 맥 앱 다운로드, 개인정보처리방침 페이지. GitHub Pages로 공개한다: https://vibeloomlab.github.io/lapdeck/

- 로컬에서 보기: `python3 -m http.server 8790`을 실행하고 `http://localhost:8790/lapdeck/`을 연다.
- 맥 앱 새 버전: `pad-trackpad`에서 `scripts/release-mac.sh`로 만든 ZIP을 `lapdeck/`에 넣고, `lapdeck/index.html`과 `lapdeck/en/index.html`의 파일 이름과 버전을 바꾼다.
- 영어판은 `lapdeck/en/`에 있다. 한국어판을 고치면 같이 고친다. 브라우저 언어가 한국어가 아니면 영어판으로 보내고, 주소 끝에 `?ko`가 있으면 보내지 않는다.
- 앱이 다루는 정보가 바뀌면 `lapdeck/privacy.html`과 `lapdeck/en/privacy.html`을 먼저 고친다.
- 외부 글꼴, 쿠키, 분석 도구를 넣지 않는다. 처리방침에 쓰지 않는다고 적었다.

## 올리는 방법

이 맥에는 `vibeloomlab` GitHub 접속 키가 없다. 로컬에서 고쳐 커밋한 뒤, 브라우저로 로그인한 GitHub의 Add file > Upload files로 바뀐 파일을 올린다. 그래서 GitHub의 커밋 기록은 로컬과 다르다. `main`에 올리면 1분쯤 뒤 사이트에 반영된다.
