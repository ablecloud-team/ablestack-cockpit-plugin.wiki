ABLESTACK은 오픈 소스 프로젝트와 ABLECLOUD의 기술력을 결합하여 표준 x86 서버에 HCI를 구성할 수 있도록 소프트웨어 플랫폼을 제공하는 제품이다. 그리고 이러한 소프트웨어 플랫폼은 x86 서버에 ABLESTACK 관련 패키지를 설치하고 배포함으로써 시작된다. 

HCI를 구성하기 위해 처음 해야 할 일은 바로 서버에 ABLESTACK을 위한 OS를 설치하고, 해당 OS 위에 ABLESTACK을 위한 패키지와 가상머신 어플라이언스를 배포하는 것이다. 그리고 우리는 이러한 작업을 최대한 편리하고, 정형화된 방법으로 수행할 수 있도록 웹 기반의 설치 프로그램이 필요하다고 판단했다. 이를 위해 웹 기반으로 호스트를 관리하고 설치까지 지원할 수 있는 오픈소스 플랫폼을 찾았고, 최선의 방법으로 "Cockpit"을 선택하게 되었다. 

## Cockpit 이란

![](https://raw.githubusercontent.com/ablecloud-team/ablecloud-homepage/98daf68a0ee8fc4ffd5eaf8c022fc5b1d1ea86fd/wiki-img/BTR.svg)

Cockpit은 Redhat을 중심으로 만들어진 오픈소스 프로젝트다. Github를 통해 버전 컨트롤 및 이슈 트래킹을 사용하고, LGPL 라이선스에 따라 Free Software로 배포된다. 주로 C언어 및 Python으로 코드가 작성되어 있으며, 사용자 인터페이스는 자바 스크립트를 이용해 작성되어 있다. 

시스템 관리자에 의해 웹 기반으로 리눅스 호스트를 관리하기 위해 사용되며, Redhat, CentOS, Fedora, Ubuntu 등의 대부분의 서버 상에서 실행되고, 표준 HTML을 지원하는 모든 브라우저에서 사용자 인터페이스를 실행할 수 있다. 서버, 가상머신, 컨테이너 등 모든 자원을 관리할 수 있다. 

또한 PatternFly 기반의 UI 디자인 패턴을 적용하고 있어, 쉽게 별도의 플러그인과 UI를 추가할 수 있다는 장점을 가지고 있다. 

### Cockpit 아키텍처

![](https://github.com/ablecloud-team/ablecloud-homepage/blob/master/wiki-img/cockpit-single-architecture.png?raw=true)

Cockpit은 시스템 관리를 위해 위와 같은 절차로 접속하여 시스템 API를 실행한다. SSH 클라이언트를 사용하는 것과 유사한 아키텍처를 가지며, 세분화 하여 아키텍처를 살펴보면 다음과 같다. 

* 사용자는 웹 브라우저를 이용해 Cockpit 웹 서버에 접속한다. 
* Cockpit 웹 서버는 9090 포트로 서비스를 제공하며, Web Socket 방식으로 작동한다. 
* Cockpit WebSocket은 내부에 사용자 연결 세션을 관리하고, 시스템 API을 호출하는 역할을 하는 Cockpit Bridge와 상호 작용한다. 
* Cockpit Bridge는 실제 System API를 호출한다. 

위의 아키텍처는 Single Server 상에서 Cockpit이 설치되어 운영되는 아키텍처를 묘사한 것이다. 
만약 2대 이상의 서버가 클러스터링 된 상태에서 Cockpit을 사용하고, 하나의 마스터 서버를 선정하여 해당 서버의 Cockpit에서 통합관리를 하는 경우가 있다면 이 때의 아키텍처는 위의 그림과는 다르게 될 것이다. Kubernetes Cluster를 구성한 3대의 서버를 예로 들어서 Cockpit의 아키텍처를 살펴보면 다음과 같다. 

![](https://github.com/ablecloud-team/ablecloud-homepage/blob/master/wiki-img/cockpit-3nodes-architecture.png?raw=true)

3개의 노드를 마스터노드의 Cockpit에서 통합 관리하는 경우의 아키텍처를 설명하면 다음과 같다. 

* 마스터 노드를 3개의 노드 중 어느 서버라도 될 수 있다. 이미지에서는 Kubernetes가 설치되어 있는 노드이다. 
* 각각의 노드에는 모두 Cockpit이 설치되고 실행 중이어야 한다. 
* 사용자는 마스터 노드의 Cockpit Websocket에 웹 브라우저를 이용해 접속한다. 접속은 SSL을 통해 이루어지며, 인증은 GSSAPI 또는 일반 인증 방식을 사용한다. 
* 마스터 노드의 Cockpit Websocket은 다른 2개 노드의 SSHD 서비스와 연결된다. 
* 마스터 노드가 다른 2개 노드의 SSHD에 연결할 때에는 GSSAPI-MIC 또는 Public Key를 이용하는 방식과 일반 인증 방식을 선택하여 사용한다. 
* 마스터 노드가 각 노드의 명령 전송은 각 노드의 Cockpit Bridge를 통해서 이루어진다. 
* 각 노드의 Cockpit Bridge는 Kernel 및 System API, 사용자 프로세스 등과 DBus, REST, Syscall 등의 인터페이스를 통해 상호작용한다. 

### Cockpit UI Pattern/Cockpit API

Cockpit은 Redhat의 오픈소스 UI 플랫폼인 PatternFly를 기반으로 개발되어 있다. 그리고 시스템 API와의 상호작용 및 사용자 플러그인 개발을 지원하기 위해 Cockpit API를 지원한다. 

PatternFly를 이용하면 빠르게 UI를 개발할 수 있고, 다양한 UI 구성요소를 사용할 수 있다. 일반적인 HTML 구성요소인 Button, List, Checkbox 등 뿐 아니라 다양한 차트 구성요소를 선택할 수 있고, 이러한 구성요소를 이용해 사용자가 원하는 UI를 Cockpit에 추가할 수 있다. 

또한 사용자가 개발한 UI를 통해 호스트를 컨트롤할 수 있도록 Cockpit API를 JavaScript로 제공한다. 일반 System API를 호출하거나, DBus API, REST API, System Command 호출, 파일 입출력, 지속적인 데이터 조회 등의 다양한 기능을 Cockpit API를 이용해 개발할 수 있으며, 이를 통해 호스트에 있는 다양한 시스템과 통합할 수 있다. 

## ABLESTACK Cockpit Plugin

ABLESTACK Cockpit Plugin은 Cockpit에 ABLESTACK 구성요소를 배포할 수 있는 배포 마법사를 제공하고, 구성요소를 조회, 모니터링, 관리할 수 있는 기능을 제공하기 위해서 개발된 플러그인이다. 

### Plugin Architecture

ABLESTACK Cockpit Plugin의 아키텍처는 다음과 같다. 

![](https://github.com/ablecloud-team/ablecloud-homepage/blob/master/wiki-img/cpa-architecture.png?raw=true)

* 관리자는 웹 브라우저를 이용해 Cockpit에 접속한다. 
* 표시된 Cockpit 화면에서 "ABLESTACK 어플라이언스" 메뉴를 클릭한다. 
* cockpit-ws는 ABLESTACK 어플라이언스 개요 페이지를 표시한다. 
* 관리자는 개요 페이지에서 스토리지 VM 배포 마법사, 관리플랫폼 VM 배포 마법사를 실행한다. 
* 마법사는 PCSD, LIBVIRTD, System Shell 등을 이용해 스토리지/관리플랫폼 VM을 관리자의 설정에 따라 배포한다. 

### Plugin 주요 기능

ABLESTACK Cockpit Plugin은 다음과 같은 기능을 제공한다. 

* ABLESTACK 가상어플라이언스의 상태 조회 및 모니터링
* ABLESTACK 스토리지 가상어플라이언스의 배포
* ABLESTACK 관리플랫폼 가상어플라이언스의 배포
* 기타 ABLESTACK 가상어플라이언스에 대한 관리 기능