# BasicBot 버전업 패치하기

## BasicBot 버전업 개요

* BasicBot 에 치명적인 에러가 발견되었을 경우, 버전업 권고합니다

* BasicBot 에 중대한 개선이 이루어졌을 경우, 버전업을 권고합니다

## git 을 활용한 BasicBot 버전업 패치 방법

* git clone https://github.com/SamsungSDS-Contest/2017Guide.git 으로 BasicBot 을 설치한 경우

* 다음 명령어로 최신 소스를 GitHub 로부터 받아옵니다

  git fetch

* 다음 명령어로 최신 소스를 현재 git branch 에 반영합니다

  git merge v1.0

* BasicBot 버전업이 이루어진 소스파일 부분과 참가자가 변경한 소스파일 부분이 겹칠 경우 Conflict 가 발생합니다.

  이것은 Conflict 가 발생한 소스파일을 하나하나 열어서 어떤 코드를 선택할지 참가자가 결정해야 합니다


## 다음글 : (튜터리얼 0단계) 봇 프로그램 기본 구조 살펴보기 ([C++](./TutorialLevel0Bot_C) / [JAVA](./TutorialLevel0Bot_JAVA))

## [첫화면 : Wiki Home](./home)
