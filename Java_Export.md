# JAVA 봇 프로그램 배포 및 실행하기

## JAVA 봇 프로그램 배포하기

* Eclipse 나 IntelliJ 에서 프로젝트에 우클릭 -> Export.. -> Runnable JAR 선택

  -> Export destination 에서 생성될 봇 프로그램 경로 및 이름를 확인합니다

  -> Extract required libraries into generated JAR file 체크 후 Finish 클릭합니다

     (bwapi_bridge2_5.dll, libgmp-10.dll, libmpfr-4.dll 등 필요 파일을 JAR 파일에 함께 넣는 옵션입니다)

## JAVA 봇 프로그램 실행하기

* C:\StarCraft 폴더에 bwapi_bridge2_5.dll, libgmp-10.dll, libmpfr-4.dll 있는지 확인합니다

  어떤 JAVA 봇 프로그램은 Package required libraries into generated JAR file 옵션으로 만들었을 수 있는데,

  이 경우 봇 프로그램 실행 위치에 위 3개 dll 파일이 있어야 하기 때문입니다

* 봇 프로그램을 적당한 폴더에 복사합니다 

  (ex: C:\StarCraft\bwapi-data\AI)

* 명령 프롬프트에서 다음과 같은 명령어를 통해 C:\StarCraft 위치로 이동하여 봇 프로그램을 실행하는 것이 좋습니다

  실행 위치\bwapi-data\BWTA 폴더가 맵 분석결과 파일을 저장하고 로딩하는 폴더가 되기 때문입니다

  cd C:\StarCraft

* 명령 프롬프트에서 다음과 같이 봇 프로그램을 실행합니다

  java -jar C:\StarCraft\bwapi-data\AI\봇.jar
