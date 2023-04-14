# Rocky Linux 8 에 Nodejs 최신 버전 설치 방법

next.js 를 사용하기 위해서는 Node.js 14.6.0 or newer 버전을 사용해야 하나
Rocky Linux 8 의 기본 모듈 스트림은 nodejs 10입니다.

Rocky Linux 8에 최신 Node.js 설치하기 위해서는 아래 방법을 이용해 진행해야 합니다.

1. 아래 명령어를 실행하여 나오는 node.js 목록을 확인합니다.

`dnf module list nodejs`

![Screenshot_2023-04-14 10 23 09_Wa5U87](https://user-images.githubusercontent.com/5581961/231917175-f79d174f-ddf5-4d7e-84e2-c7ab5a3dfe8b.png)

2. 아래 명령어를 실행하여 Node.js 18 버전 모듈을 설치 합니다.

`dnf module install nodejs:18

3. 아래 명령어를 실행하여 Node.js 18 버전을 설치 합니다.

`dnf install nodejs

4. 아래 명령어를 실행하여 설치된 Node.js 버전을 확인합니다.

`node -v`