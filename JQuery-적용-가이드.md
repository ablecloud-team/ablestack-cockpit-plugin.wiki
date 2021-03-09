## JQuery 적용 가이드

ABLESTACK Cockpit Plugin은 UI 내에서 JQuery 3.5.1 을 기반으로 개발하며, 대표적으로 사용하는 기능의 예제는 다음과 같다. 

### 셀렉터

태그, 클래스, ID 등을 이용해 개체를 선택하는 방법을 제공한다. 
태그명 셀렉터는 HTML 태그명으로 객체를 선택하는 방법이다. 

~~~
$('div')
~~~

클래스 셀렉터는 객체의 클래스명으로 객체를 선택하는 방법이다. 

~~~
$('.class')
~~~

ID 셀렉터는 객체의 ID 값으로 객체를 선택하는 방법이다. 

~~~
$('#id')
~~~

### 이벤트 처리

객체에서 발생하는 다양한 이벤트, 예를 들어 'click', 'change', 'keydown', 'keyup' 등의 이벤트에 대한 처리를 담당하는 액션을 함수로 정의할 수 있다. 예를 들어 ID가 'button-id'인 객체에 'click' 이벤트에 대한 처리 함수를 정의할 때는 다음과 같이 정의한다. 발생 시 수행할 동작은 `/* todo */` 영역에 정의한다. 

~~~
$('#button-id').on('click', function(){
    /* todo */
});
~~~

### 객체 입력 및 선택값 가져오기

다음은 input, select, checkbox, radio 객체에 입력되거나 선택된 값을 가져오는 예제이다. 

~~~
"// input에 입력된 값 가져오기
$( ""#inputid"").val();

// 셀렉트박스에 선택된 값 가져오기
$( ""select#foo option:checked"" ).val();
 
// 체크박스에 선택된 값 가져오기
$( ""input[type=checkbox][name=bar]:checked"" ).val();
 
// 라디오버튼에 선택된 값 가져오기
$( ""input[type=radio][name=baz]:checked"" ).val();"
~~~

### 객체에 값 입력하기

다음은 input, selectbox, cehckbox, radio 객체에 값을 입력하거나 선택하도록 하는 방법의 예제이다. 

~~~
"// input에 값 입력하기
$( ""#inputid"").val(""inputVal"");

// selectbox에 값 선택하기
$( ""select#foo).val(""optionVal"");
 
// checkbox에 여러 값 체크하기
$( ""input[type=checkbox][name=bar]"" ).val(['checkVal1','checkVal2']);
 
// radio button에 값 선택하기
$( ""input[type=radio][name=baz]"" ).val('radioVal');"
~~~

> 본 문서에서 설명한 예제 외의 다양한 JQuery API 사용법 및 Cockpit API 사용 방법은 다음의 링크를 참고한다. 
> - JQuery API : [https://api.jquery.com](https://api.jquery.com)
> - Cockpit Base1 API : [https://cockpit-project.org/guide/latest/api-base1.html](https://cockpit-project.org/guide/latest/api-base1.html)