## Javascript 개발 가이드

Javascript는 HTML에서 발생하는 각종 이벤트를 처리하기 위한 스크립트로, 일반적인 이벤트의 처리와 Cockpit API의 호출 등을 처리한다. Javascript 파일은 다음의 가이드를 준수하여 작성한다. 

### 파일 위치

Javascript는 다음의 위치에 파일을 작성한다. 

~~~
PluginRoot(ablestack)/src/features
~~~

파일명은 기능명을 기준으로 작성하되, HTML 하나에 Javascript 파일이 최소 1:1 매핑 되도록 HTML과 Javascript의 파일명을 동일하게 명명해야 한다. 예를 들어 feature1.html에 대응하는 자바스크립트의 경우 전체적인 경로 및 파일명은 다음과 같다. 

~~~
PluginRoot(ablestack)/src/features/feature1.js
~~~

### Javascript 파일 기본 구성

Javascript 파일의 기본 구성은 다음과 같다. 

~~~
/**
 * File Name : feature1.js  
 * Date Created : 2020.01.01
 * Writer  : 홍길동
 * Description : 파일에 대한 설명
 */

// 전역 변수 영역 시작
var FEATURE_VALUE = "1"; //상수는 전부 대문자에 언더스코어로 구분하여 상수 선언
var feature_txt = ""; //변수는 전부 소문자에 언더스코어로 구분하여 변수 선언 

// 전역 변수 영역 끝 

// document.ready 영역 시작
$(document).ready(function(){
    //실행될 코드
});
// document.ready 영역 끝

/**
 * Meathod Name : createFeature  
 * Date Created : 2020.01.29
 * Writer  : 홍길동
 * Description : 함수에 대한 설명
 * Parameter : (String) param1, (Array) param2, (Object) param3
 * Return  : (boolean) value
 * History  : 2020.01.30일 로직 변경
 */
function createFeature(param1, param2, param3){

    // todo
 
    return value
}
~~~

위의 기본 구성을 기반으로 Javascript 파일을 작성하되, 다음의 작성 가이드를 준수한다.

* 파일의 시작부에 파일을 설명하는 주석을 기본 구성 예제에 준하여 작성해야 한다.
* 각각의 함수 또는 클래스를 작성하는 경우 이를 설명하는 주석 블록을 기본 구성 예제에 준하여 작성해야 한다. 
* 전역 변수 중 상수는 전부 대문자에 언더스토어로 단어를 구분하여 선언하고, 일반 변수를 전부 소문자에 언더스코어로 구분하여 변수를 선언한다. 
* 기타 명명 규칙은 표준 명명규칙을 준수한다. 
* 주석 표기를 1줄일 경우 `//`로 표기하고, 2줄 이상일 경우에는 `/* */`로 표기한다. 
* 블록을 작성할 경우, 소스 계층 구조에 따라 들여쓰기를 하되, 들여쓰기는 TAB 문자를 사용한다. 
* 중괄호 블록은 블록 시작의 첫번째 줄의 마지막에 열고, 함수 마지막 줄에 줄바꿈 후 닫는다. 예를 들면 다음과 같다. 

~~~
fucntion feature(){
    // todo
}

if(조건){
    // todo
}

for(조건){
    // todo
}
~~~ 
