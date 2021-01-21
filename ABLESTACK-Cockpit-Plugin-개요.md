ABLESTACK은 오픈 소스 프로젝트와 ABLECLOUD의 기술력을 결합하여 표준 x86 서버에 HCI를 구성할 수 있도록 소프트웨어 플랫폼을 제공하는 제품이다. 그리고 이러한 소프트웨어 플랫폼은 x86 서버에 ABLESTACK 관련 패키지를 설치하고 배포함으로써 시작된다. 

HCI를 구성하기 위해 처음 해야 할 일은 바로 서버에 ABLESTACK을 위한 OS를 설치하고, 해당 OS 위에 ABLESTACK을 위한 패키지와 가상머신 어플라이언스를 배포하는 것이다. 그리고 우리는 이러한 작업을 최대한 편리하고, 정형화된 방법으로 수행할 수 있도록 웹 기반의 설치 프로그램이 필요하다고 판단했다. 이를 위해 웹 기반으로 호스트를 관리하고 설치까지 지원할 수 있는 오픈소스 플랫폼을 찾았고, 최선의 방법으로 "Cockpit"을 선택하게 되었다. 

## Cockpit 이란

![](https://raw.githubusercontent.com/ablecloud-team/ablecloud-homepage/98daf68a0ee8fc4ffd5eaf8c022fc5b1d1ea86fd/wiki-img/BTR.svg)

Cockpit은 Redhat을 중심으로 만들어진 오픈소스 프로젝트다. Github를 통해 버전 컨트롤 및 이슈 트래킹을 사용하고, LGPL 라이선스에 따라 Free Software로 배포된다. 주로 C언어 및 Python으로 코드가 작성되어 있으며, 사용자 인터페이스는 자바 스크립트를 이용해 작성되어 있다. 

시스템 관리자에 의해 웹 기반으로 리눅스 호스트를 관리하기 위해 사용되며, Redhat, CentOS, Fedora, Ubuntu 등의 대부분의 서버 상에서 실행되고, 표준 HTML을 지원하는 모든 브라우저에서 사용자 인터페이스를 실행할 수 있다. 서버, 가상머신, 컨테이너 등 모든 자원을 관리할 수 있다. 

또한 PatternFly 기반의 UI 디자인 패턴을 적용하고 있어, 쉽게 별도의 플러그인과 UI를 추가할 수 있다는 장점을 가지고 있다. 

### Cockpit 아키텍처

![](https://github.com/ablecloud-team/ablecloud-homepage/blob/master/wiki-img/cockpit-single-architecture.png?raw=true)