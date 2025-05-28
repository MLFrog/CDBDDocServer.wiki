# 파일 버전(FIleVersion) 도메인 정의서

##. 1. 용어
- 파일버전(FileVersion): 사용자가 파일 등록 시 파일 변경을 기록하기 위한 것

## 2. 모델 

### Entity: FileVersion
- fileId: FileId
- version: 파일버전
- filePath: 파일경로
- fileSize: 파일크기
- serverFilePath : 서버에 저장될 파일 경로
- serverFileName : 서버에 저장될 파일명
- createdBy: 생성자
- createdAt: 생성일시

## 3. 규칙
1. 문서에 파일을 등록 시 같은 파일명을 등록하면 최신 파일 버전이 등록된다.
2. 파일 버전은 수정할 수 없고, 새 버전으로 등록 해야 한다.