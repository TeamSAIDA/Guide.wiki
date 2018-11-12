# Encoding

## CP-949 / EUC-KR : 제외
* 윈도우 기본 텍스트파일 인코딩
* Github.com 에 업로드시 텍스트 깨짐
* Sublime Editor 등에서 텍스트 깨짐

## UTF-8 without signiture (BOM) : JAVA 에서 사용
* JAVA / eclipse 기본 encoding
* Visual Studio 2013 등에서 컴파일 오류

## UTF-8 with signiture (BOM) : C++ 에서 사용
* JAVA / eclipse 에서 BOM 표시문제
* Visual Studio 2013 등에서 UTF-8 기본 encoding

## UTF-16 LE : 제외
* Visual Studio 2013 등에서 Unicode 기본 encoding
* Github.com 에 업로드시 텍스트가 아니라 바이너리로 인식, git merge 시 어려움 발생


