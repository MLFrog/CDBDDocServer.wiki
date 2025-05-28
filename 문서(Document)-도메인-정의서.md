# 문서(Document) 도메인 정의서

## 1. 용어
- 문서(Document): 사용자가 등록하는 업무의 정보를 담는 단위이다.
- 문서 종류(kind): 문서의 종류(이력서, 품의서, 휴가계획서 .. 등) 
- 문서 상태(status): 문서의 상태( 완료 , 삭제, 작성중 ) 

## 2. 모델

### Entity: Document
- title: 문서 제목
- kind: 문서종류
- status: 문서상태
- createdBy: 생성자
- createdAt: 생성일시

## 3. 규칙
1. 문서 상태가 완료/삭제 시 문서 내 모든 수정 불가
2. Todo : 보존 연한