## 스타크래프트 설치

* 스타크래프트 게임을 설치하고 패치를 적용하는 방법에 대해 설명합니다

## 스타크래프트 버전

* 알고리즘 경진대회에서는 StarCraft : Broodwar 버전 1.16.1.1 을 사용합니다

* 스타크래프트를 아래 설명드리는 방법으로 설치하시길 바랍니다

* 알고리즘 경진대회에서 사용하는 버전으로는 스타크래프트 정식 배틀넷 (battle.net) 접속이 불가능합니다

## 스타크래프트 게임 설치

* StarCraft Install Package를 다운 받아 압축 해제합니다

* 사외망 다운로드 URL : [StarCraft Install Package](https://drive.google.com/open?id=1qzbP7FAGAurj9XDHCGQNlqb5tmQPc18z)

**01.StarCraft Brood War 폴더에 있는 Installer.exe 파일을 실행 한 후 아래의 경로에 설치 합니다**

    C:\StarCraft

## 스타크래프트 1.16.1.1 패치 설치

**01.StarCraft Brood War 폴더에 있는 BW-1161.exe 파일을 실행합니다**

## BWAPI 라이브러리 설치

**02.BWAPI_412 폴더에 있는 BWAPI-4.1.2_Setup.exe 를 실행합니다**

## 추가 파일 설치

**03.Copyfiles 폴더에 있는 Copyfiles.bat.zip 파일을 압축해제 후 copyfiles.bat 을 실행합니다**

1. copyfiles.bat 파일은 다음과 같은 일을 수행합니다

    * 다음 dll 파일들을 C:\Windows 에 복사해넣습니다

      gmp-vc90-mt.dll, gmp-vc90-mt-gd.dll, libgmp-10.dll, libmpfr-4.dll, mpfr-vc90-mt.dll, mpfr-vc90-mt-gd.dll

    * 다음 dll 파일들을 C:\StarCraft 에 복사해넣습니다

      libgmp-10.dll, libmpfr-4.dll, bwapi_bridge2_5.dll

    * 다음 개발 라이브러리 파일들을 C:\StarCraft\bwlibrary 에 복사해넣습니다

      BWTA 2.2 (맵 분석 라이브러리)
      BWMirror 2.5 (JAVA와 BWAPI간 연결 라이브러리)

    * 대회 맵 파일들을 C:\StarCraft\Maps 에 복사해넣습니다

    * 다음 샘플 봇 프로그램들을 C:\StarCraft\bwapi-data\AI 에 복사해넣습니다

      Wuli (프로토스 봇), ZZZKBot (저그 봇), Steamhammer (저그 봇), Iron (테란 봇), UAlbertaBot (랜덤 종족 봇)

1. 방화벽 설정이나 Proxy 설정은 각자 상황에 맞게 하시길 바랍니다

## ChaosLauncher 를 사용하여 스타크래프트 실행시켜보기

1. C:\StarCraft\bwlibrary\BWAPI412\Chaoslauncher\Chaoslauncher - MultiInstance.exe 파일을 실행합니다

    ※ 일부 컴퓨터의 경우, 파일 우클릭 - 관리자 권한으로 실행 을 클릭하여 실행시켜야 합니다

1. Settings 탭의 Launcher 그룹에 있는 모든 체크박스를 체크해제한 후 OK 버튼을 클릭합니다

1. Plugins 탭의 wmodefix 항목 체크박스를 체크합니다

1. Plugins 탭의 BWAPI 4.1.2 Injector [RELEASE] 항목 체크박스를 체크합니다

1. Plugins 탭의 W-MODE 1.02 항목 체크박스를 체크합니다

1. 하단의 Start 버튼을 클릭하여 스타크래프트를 실행시킵니다





## [다음글 : BasicBot 설치](./Install-BasicBot)

## [첫화면 : Wiki Home](./home)
