## 1.1 Git Commit



**커밋 메세지 + 이슈번호**

🎉 init: 초기 설정<br/>
🎨 feat: 기능 추가, 변경<br/>
🔥 remove : 파일이나 코드 삭제<br/>
🐛 fix: 버그, 오류 수정<br/>
📝 docs: [readme.md](http://readme.md/), json 파일 등 수정, 라이브러리 설치 (문서 관련, 코드 수정 없음)<br/>
💄 style: CSS 등 사용자 UI 디자인 변경 (제품 코드 수정 발생, 코드 형식, 정렬, 주석 등의 변경)<br/>
♻️ refactor: 코드 리팩토링<br/>
🧪 test: 테스트 코드 추가, 삭제, 변경 등 (코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)<br/>
🐎 ci: npm 모듈 설치 등<br/>
🐳 chore: 패키지 매니저 설정할 경우, etc 등<br/>

ex ) 어떤 파일을 삭제했을 때 

🔥 remove : 로그인페이지 파일 삭제
<br/>

## 1.2 Git Branch



**feature/페이지-기능**

ex ) 로그인페이지를 만드는 브랜치 : feature/login

`feature/page` (복합적인 작업일 경우 페이지만 기입)

`feature/page-***`(css, html, js)

`feature/component-***`

`feature/common` (공통 요소 수정 시 ex: reset, package.json, scss 함수, 믹스인, 배리어블, 공통 타이포, 브레이크포인트 등)