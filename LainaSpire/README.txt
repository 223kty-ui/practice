LAINA SPIRE REGULAR 1.0

압축을 모두 풀고 index.html을 열면 오프라인에서 문구와 자간을 바꿀 수 있습니다.
영문 대문자, 숫자, 일부 기호용입니다. 소문자는 대문자로 표시합니다.
한국어와 일본어 본문에는 별도의 본문 서체를 사용하세요.

웹 적용
laina.css와 두 폰트 파일을 사이트의 fonts 폴더에 넣으세요.
HTML의 head에 다음 줄을 넣습니다.
<link rel="stylesheet" href="./fonts/laina.css">

제목 예시
<h1 class="laina-title">Selected Work</h1>

디자인 프로그램
LainaSpire-Regular.ttf를 설치하고 Laina Spire를 선택하세요.

제작 원본
build.cjs는 직접 작성한 글자 윤곽과 자간 설정, 폰트 변환 코드입니다.
수정 후 이 폴더에서 Node.js 22로 node build.cjs를 실행하면 TTF와 WOFF2가 다시 생성됩니다.
