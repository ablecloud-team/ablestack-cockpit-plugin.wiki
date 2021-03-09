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
└── setup.py
~~~

#### setup.py

#### Ablestack/Common
실제 기능이 정의되는 디렉터리