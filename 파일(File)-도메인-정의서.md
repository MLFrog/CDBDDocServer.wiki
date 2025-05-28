# 파일(File) 도메인 정의서 

## 1. 용어
- 파일 (File): 사용자가 문서 등록 시 등록 하는 파일
- 현재 파일 버전(CurrentVersion) : 문서에 등록된 파일의 버전

## 2. 모델 

### Entity: File
- docId : DocumentId
- name: 파일명
- currentVersionId: 현재 파일 버전
- createdBy: 생성자
- createdAt: 생성일시

## 3. 규칙
1. 문서에 지정할 파일의 버전은 문서의 상태가 완료/ 삭제 일 경우 수정 불가능
2. 파일은 최소 1개의 버전을 가져야 한다.