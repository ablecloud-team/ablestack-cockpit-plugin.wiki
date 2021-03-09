## HTML 파일 개발 가이드

HTML은 플러그인의 UI를 작성하기 위해 사용하며 다음과 같은 규칙을 준수하여 작성해야 한다. 

### 파일 경로 및 이름

HTML 파일은 플러그인의 루트 디렉토리를 기준으로 다음의 경로에 생성한다. 

~~~
PluginRoot(ablestack)/src/features/
~~~

파일의 이름을 기능명을 기준으로 생성한다. 예를 들어 스토리지 가상머신을 배포하는 기능이라면 다음과 같다. 

~~~
PluginRoot(ablestack)/src/features/deploy-storage-vm.html
~~~

### HTML 파일 기본 구성

예를 들어 feature1이라는 기능을 지원하는 feature1.html 파일이 있다면 다음과 같은 기본 구성을 가진다. 

~~~
<!-- 
* File Name : feature1.html  
* Date Created : 2020.01.29
* Writer  : 배태주
* Description : 파일에 대한 설명
-->
<!DOCTYPE html>
<html>
    <head>
        <title>feature example</title>

        <!-- 공통 필요 스타일 및 자바스크립트 영역 시작 -->
        <meta charset="utf-8">
        <link href="../../../base1/cockpit.css" type="text/css" rel="stylesheet">
        <link href="../../css/patternfly.css" type="text/css" rel="stylesheet">
        <script src="../../../base1/cockpit.js"></script>
        <script src="../common/jquery-3.5.1.js"></script>
        <!-- 공통 필요 스타일 및 자바스크립트 영역 끝 -->
 
     </head>
     <body>
         <!-- ui 영역 시작 -->
  
         <!-- ui 영역 끝  -->

         <!-- 팝업 영역 끝  -->

         <!-- 팝업 영역 끝  -->

         <!-- 해당 feature1에 필요한 javascript 파일 추가 영역 시작 -->
         <script src="feature1.js"></script>
         <!-- 해당 feature1에 필요한 javascript 파일 추가 영역 끝 --> 
    </body>
</html>
~~~

위의 HTML 기본 구성을 기반으로 다음의 규칙을 준수하여 소스를 작성한다. 

* 페이지를 설명하는 주석을 반드시 위의 기본 구성의 내용을 준수하여 작성한다. 
* 각 영역별로 주석을 표기하되 `<!-- -->` 블록을 사용한다.
* HTML 소스는 Javascript를 직접 작성하지 않고 반드시 별도의 Javascript 파일을 작성하여 Import한다. 
* 복잡한 기능을 포함하는 모달 대화상자 등은 별도의 HTML 파일을 만들어 `<DIV>` 또는 `<SPAN>` 블록 내에 Import하여 표시한다.
* 블록을 작성할 때에는 들여쓰기를 블록 내의 계층 구조에 따라 정확하게 작성해야 하며, 들여쓰기는 TAB을 사용해야 한다. 