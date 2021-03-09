## Python 공통 라이브러리 개발

Python 공통 라이브러리는 플러그인의 입/출력을 표준화 하기 위해 사용하며 스크립트 개발시 이를 사용하면 입/출력을 표준화 할 수 있다.

### 파일 위치
Python 공통 라이브러리는 다음의 위치에 파일을 작성한다.

~~~
PluginRoot(ablestack)/tools/AblestackCommon
~~~

공통 라이브러리는 다음 패키지에 정의한다.

~~~
Ablestack.Common
~~~

파일명은 객체 기준으로 작성한다. 예를들어 Logging을 Logger를 생성하는 createLogger 함수를 정의하는 경우 다음과 같은 경로 와 파일명을 사용한다.

~~~
PluginRoot(ablestack)/tools/AblestackCommon/Ablestack/Common/AbleLogger.py
~~~

### 공통라이브러리 패키지 기본 구성
~~~
.
├── Ablestack
│   ├── Common
│   │   ├── AbleLogger.py
│   │   ├── AbleReturn.py
│   │   └── __init__.py
│   └── __init__.py
├── MANIFEST.in
├── README.md
├── ablestack_common.egg-info
├── build
├── dist
│   └── ablestack_common-0.1.post20210308.dev16-py3-none-any.whl
├── setup.cfg
├── LICENSE
└── setup.py
~~~

#### setup.py, MANIFEST.in
공통 라이브러리의 기본정보, 즉 라이브러리의 이름, 버전, 작성자, 의존성, python 버전등을 정의하는 파일이다.

#### [[README.md|python 공통라이브러리 README]]
공통 라이브러리에 대한 설명이 들어있는 문서이다. 공통 라이브러리의 사용법은 위 링크를 참조한다.

#### build, dist
공통 라이브러리를 빌드하거나 패키징시 생성되는 디렉터리이다.

#### Ablestack/Common
실제 기능을 구현한 파일을 포함하는 디렉터리이다. 이 디렉터리 내부의 파일은 Ablestack.Common 패키지의 일부로 포함되게 된다.
