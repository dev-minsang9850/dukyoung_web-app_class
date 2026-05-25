<h1>1차시 </h1>
- HTML/CSS/JS 웹 기본 구조

``` html
    <!DOCTYPE html> <!-- 타입 명시 -->
    <html lang="en"> <!-- html 페이지에서 사용하는 언어-->
    <head>
    <meta charset="UTF-8"> <!-- 유니코드 변환 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css"> <!-- css -->
    <script src="script.js"></script> <!-- 자바스크립트 -->
    <title>Document</title> <!-- 페이지 제목 -->
    </head>
        <body>
            <h1>Hello World</h1> <!-- 제목 -->
        </body>
    </html>
```

- HTML이란?
	Hyper Text Markup Language로 웹 페이지를 나타낼때 사용하는 언어.
- 웹을 구성하는 요소 -> 사람으로 비유

| HTML       | 사람의 뼈  |
| ---------- | ------ |
| <b>CSS</b> | 사람의 피부 |
| <b>JS</b>  | 사람의 동작 |


- HTML 태그

| 태그     | 설명               |
| ------ | ---------------- |
| h1     | 제목을 적을 때 사용      |
| h2     | 두번째 제목을 적을 때 사용  |
| a      | 하이퍼링크 글에 사용      |
| p      | 내용을 적을때 사용       |
| button | 버튼 생성시 사용        |
| input  | 사용자 입력을 받을 때 사용  |
| span   | 요소를 하나로 묶을 때 사용  |
| br     | 글자 줄바꿈 시 사용 '\n' |
| b      | 텍스트 강조 시 사용      |
| img    | 페이지 내 이미지 표시     |

<h1>2차시</h1>

- React 기초
    - DOM란?
    Document Object Model으로 HTML 문서를 계층적 구조와 정보호 표현하는 것 <= 트리 구조 형태
    
``` html
            <!DOCTYPE html> <!-- 타입 명시 -->
            <html lang="en"> <!-- html 페이지에서 사용하는 언어-->
            <head>
            <meta charset="UTF-8"> <!-- 유니코드 변환 -->
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <link rel="stylesheet" href="style.css"> <!-- css -->
            <script src="script.js"></script> <!-- 자바스크립트 -->
            <title>Document</title> <!-- 페이지 제목 -->
            </head>
                <body>
                    <ul>
                    <li id="apple">Apple</li>
                    <li id="banana">Banana</li>
                    <li id="orange">Orange</li>
                    </ul>
                </body>
            </html>
```

![이미지](https://velog.velcdn.com/images%2Fsj_dev_js%2Fpost%2F690bb900-0986-42c1-956b-1fc6c87dc6b8%2Fimage.png)
- Virtural DOM 개념
	실제 DOM 구조에서 가상 DOM 트리를 생성하여 페이지 로드
	기존 프로젝트에서 수정을 해야 될 때 화면 구성을 다시 해야 하는 단점이 생김. 
    -> 이를 보완한 Virtual DOM이 생김 
    -> 메모리를 하나 더 생성하여 기존 트리 구조의 노드가 가상 메모리로 할당되어 해당 수정 내용 반영 
    -> 변경 전후의 가상 트리를 비교해 실제 바뀐 노드(부분)만 쏙 골라내어 진짜 화면에 적용
- NVM을 활용한 Node.js 환경 구성
1. Shell 환경 세팅
	1) windows 
		(1) node.js 설치
		(2) cmd 실행 후 shell 창에 npm install -y pnpm 입력
	2) Mac OS
		(1) node.js 설치 -> brew install node
		(2) 터미널 실행 후 shell 창에 brew install -g npm
- Vita React 세팅
	1. cmd/터미널 실행 후 shell 창에 pnpm create vite@latest 입력
	2. 'project name : ' 에는 프로젝트명 입력
	3. 'Select a framework : '에는 React 선택
	4. 'Select a variant : ' 에는 JavaScript + React Compiler 선택
	5. Yes 선택
	6.  cd {해당 생성 프로젝트명} 입력
	7.  pnpm dev 입력
- React
	- Fragment 개념
	- 기존 div 태그를 사용함 : 웹 화면에 div가 그대로 남음 -> Fragment 사용 -> 코드의 가독성, css 깨짐 방지

	``` js
		function Profile() {
		  return (
			    <> 
                    <h1>이름: 덕영인</h1>
                    <p>직업: 학생</p>
		        </>
			  );
			}
	```

	- useState Hook
		변화된 상태값을 바로 화면에 보여주는 것

	``` js
		    const [상태이름, 상태바꾸는함수] = useState(초기값);
	```
	- oncilck 이벤트
		버튼을 눌렀을 때 실행될 함수

		``` js
			<button onclick={"버튼"}>Hello World!</button>
		```

	- 리렌더링 개념
		화면에 있는 데이터가 바뀌었을 때, 바뀐 내용을 반영해서 화면을 다시 그리는 것
        
	- 동적 데이터 출력
		화면이 바뀌면 데이터 값도 같이 바뀌고, 그 바뀐 값이 실시간으로 다시 출력되는 것.

		``` js
			function Profile() {
				const userName = "덕영인"; // 로그인한 사람에 따라 바뀔 수 있는 변수
				return <h1>안녕하세요, {userName}님!</h1>;
			}
		```

<h1>3차시</h1>
- Arrow Function (화살표 함수)

``` js
// 기존 함수
const add = function(a,b){
	return a + b;
}

// 화살표 함수
const add = (a,b) => {
	return a + b;
}
```
- 연산자
	- 산술

	``` js
		var x = 5, y = 10;
		console.log(x+y); // 앞 피연산자와 뒤 피연산자 더함
		console.log(x-y); // 앞 피연산자와 뒤 피연산자 뻄
		console.log(x*y); // 앞 피연산자와 뒤 피연산자 곱함
		console.log(x/y); // 앞 피연산자와 뒤 피연산자를 나눈 몫 반환
		console.log(x%y); // 앞 피연산자와 뒤 피연산자를 나누고, 나머지 반환 
	```
	- 비교
		``` js
            var x = 5, y = "5";
            console.log(x==b); // 앞 피연산자와 뒤 피연산자 값이 같으면 참
            console.log(x===y); // 앞 피연산자와 뒤 피연산자 값과 타입이 같으면 참
            console.log(x!=y); // 앞 피연산자와 뒤 피연산자 값이 다르면 참
            console.log(x!==y); // 앞 피연산자와 뒤 피연산자 값이 다르거나 타입이 다르면 참
            console.log(x>y); // 앞 피연산자가 뒤 피연산자보다 크면 참
            console.log(x>=y); // 앞 피연산자가 뒤 피연산자보다 크거나 같으면 참
            console.log(x<y); // 앞 피연산자가 뒤 피연산자보다 작으면 참
            console.log(x<=y); // 앞 피연산자가 뒤 피연산자보다 작거나 같으면 참
		```
	- 논리
		``` js
		 var x = true, y = false;
		 console.log(x&&y); //논리식이 모두 참이면 참
		 console.log(x||y); //논리식이 둘중 하나가 참이면 참
		 console.log(!x); // 논리식이 참이면 거짓, 거짓이면 참

		```
- 조건문
	- if
    ``` js
		 var x = 0;
		 if (x<5) {
			 x+=1;
		 }
		 console.log(x);
	```
	- else if

	```js
		var 학생 = true;
		var 학교 = '덕영고';
		if (학생 == true && 학교 == '덕영고'){
			console.log("당신은 덕영인 입니다.");
		}else if (학생 == true && 학교 == '용인정보고') {
			console.log("졸업생 입니다.");
		}else {
			console.log("당신은 학생이 아닙니다.");
		}
	```
	- else 

	``` js
        var age = 20;

        if (age > 19) {
             console.log("당신은 성인입니다.");
        } else{
            console.log("당신은 미성년자 입니다.");
        }
	```
	- 삼항

		``` js
            var old = 20;
            if status = (age > 19) ? "성인" : "미성년자";
            console.log(status)
		```
- 반복문
	- for
		``` js
		var i = 0;
		for (i=0; i>5; i++){
			console.log(i);
		}
		```
	- while
		```js
		var i = 0;
		while (i>3){
			console.log(i++);
		}
		```
	- for ... of
		``` js
		var arr = [3,4,5];
		for(var i = 0; < arr.length; i++){
			console.log(arr[i]);
		}
		for(var value of arr){
			console.log(value);
		}
		```
- 타입
	- 원시타입
		- 숫자형, 문자형,논리형 등 
		- 실제 값이 저장됨.
	- 객체타입 -> 변수에 객체가 있는 메모리 주소가 저장됨
		``` js
		let user1 = {name : "Duk"};
		let user2 = user1;
		user2.name = "Lee";
		console.log(user1.name);
		```
- 객체
	- object, array, function
		```js
		let user = {
			name : "덕영",
			since : 1978,
			school : true
		}; // Object 객체
		
		let 과일 = ["사과","바나나","배"]; //array 배열
		
		function add(a,b) {
			return a+b;
		};
		
		```
	- object 접근
		``` js
		let user = {
			name : "덕영",
			since : 1978,
			school : true
		}; // Object 객체
		
		console.log(user.name) // user에 대한 name 값 출력 
		
		```
- 비동기
	- async / await
		async와 await는 자바스크립트에서 비동기 처리(시간이 걸리는 작업을 기다리지 않고 
        다음 코드를 실행하는 방식)를 훨씬 더 쉽고 직관적으로 작성할 수 있도록 도와주는 문법
	- fetch는 무조건 비동기