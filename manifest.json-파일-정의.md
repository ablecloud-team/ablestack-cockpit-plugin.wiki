## manifest.json 파일 정의

Cockpit Plugin의 기본정보, 즉 플러그인의 이름과 버전, 그리고 필요한 Cockpit 버전, 기능의 이름과 경로 등을 정의하는 파일로, 해당 플러그인이 어떤 도구를 제공하는지의 자원 정보를 표시하는 파일이다. 

### 파일의 경로

manifest.json 파일은 플러그인에 하나씩 파일을 생성하여 관리한다. 따라서 ABLESTACK Cockpit Plugin은 하나의 manifest.json을 생성하여 관리하며 해당 파일의 경로는 다음과 같다. 

~~~
/usr/share/cockpit/ablestack/manifest.json
~~~

### 파일 Source Sample

manifest.json의 파일 내용은 다음과 같다. 

~~~
{
    "version": "1.0",
    "name": "ablestack",
    "requires": {
        "cockpit": "234"
    },

    "tools": {
        "feature1": {
            "label": "feature1",
            "path": "main.html"
        }
    },

    "content-security-policy": "img-src * data: 'unsafe-inline'; default-src 'self' 'unsafe-inline' 'unsafe-eval'; script-src 'self' 'unsafe-inline' 'unsafe-eval'"
}
~~~

각 항목의 의미는 다음과 같다. 

|항목|의미|
|:---|:---|
|version|플러그인의 버전|
|name|플러그인의 이름|
|requires|플러그인을 사용하기 위해 필요한 Cockpit의 최소 버전 명시|
|tools|플러그인이 제공하는 기능|

tools 항목 내에는 플러그인이 제공하는 기능을 label과 path로 구분하여 명시한다. 위의 예제 소스에서는 feature1이라는 기능을 제공하는데, Cockpit의 좌측 메뉴에는 feature1이라는 레이블을 표시하고, 해당 메뉴를 클릭하면 manifest.json이 있는 디렉토리를 기준으로 현재 디렉토리의 main.html을 우측 화면에 표시한다는 의미이다. 

### 페이지 내의 이동

main.html 페이지가 화면에 표시되면 해당 페이지에서 다른 페이지로 이동하는 것은 Anchor 태그(<a href...>)를 이용하여 구현하거나, 버튼을 클릭한 액션에서 처리하는 방법을 사용한다. 

만약 작성하는 기능이 여러 페이지로 개발하는 경우 되도록 각 페이지를 모달 팝업으로 구현하는 것을 권장한다. 

### 파라미터 전달

사용자가 입력한 값을 전달하는 방법은 한 페이지로 기능을 구현할 경우와 페이지를 이동할 경우를 구분하여 적용한다. 

* 동일 페이지에서의 입력 값 전달 : 해당 input 컴포넌트의 value를 직접 사용
* 페이지 이동 시 값 전달 : sessionStorage 개체를 통해 값을 저장하여 사용 
