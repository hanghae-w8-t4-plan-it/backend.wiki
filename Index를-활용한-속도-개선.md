## 문제 상황

Jmeter로 조회 성능 테스트 중 속도가 느린 쿼리가 있었음

## 원인

데이터 조회시 조건 탐색을 할 때 테이블을 모두 스캔을 함

## 해결책

where절에 index를 적용하여 쿼리 성능을 개선함

![Index를 적용한 테이블](https://user-images.githubusercontent.com/81502140/194060997-3e14c332-424b-4302-8b40-a2d2901f3044.png)

몇 몇 페이지에서 확연한 속도 차이를 보였으나 일부 페이지에서는 약간의 느린 현상도 나타남

### Day탭 내 카테고리와 toDO 조회
![Todo페이지내 카테고리조회(index 전)](https://user-images.githubusercontent.com/81502140/194059343-0520d829-e73a-48f8-a0be-bbc2000038c2.png)
![Todo페이지내 카테고리조회(index 후, 줄지 않음)](https://user-images.githubusercontent.com/81502140/194059347-7f696ac3-56a5-4961-bfab-8933e7e62dfb.png)
### Day탭 내 행성 조회
![Todo페이지내 행성조회(index 전achieve)](https://user-images.githubusercontent.com/81502140/194059353-31b16909-8755-4984-b0d8-558f65c29efa.png)
![Todo페이지내 행성조회(index 후achieve, 줄지 않음)](https://user-images.githubusercontent.com/81502140/194059355-f303163a-6b53-4708-bfd4-591b07c1349d.png)
### Week탭 조회
![Weekly페이지(메인페이지)내 행성조회(index 전todo)](https://user-images.githubusercontent.com/81502140/194059356-63c47c3a-5984-4c3f-9c05-16a4cc4841b1.png)
![Weekly페이지(메인페이지)내 행성조회(index 후todo, 줄지 않음)](https://user-images.githubusercontent.com/81502140/194059363-d390cbb7-efe3-4825-8d55-636ed351f883.png)
### 리포트 페이지 조회
![리포트 페이지(index 전)](https://user-images.githubusercontent.com/81502140/194059365-ce432564-2275-4765-82d0-31f9ae5c3b15.png)
![리포트 페이지(index 후, 줄음)](https://user-images.githubusercontent.com/81502140/194059366-8c56ce91-b682-477b-9fb0-4a59b6012a04.png)
### 일일 통계 페이지 조회
![일일 통계 페이지(index 전)](https://user-images.githubusercontent.com/81502140/194059382-93109839-7a0f-42fe-8d5a-4ca4b2480a77.png)
![일일 통계 페이지(index 후, 줄음)](https://user-images.githubusercontent.com/81502140/194059385-54d00de1-32c8-4954-8974-6c83d263207b.png)
### 주간 통계 페이지 조회
![주간 통계 페이지(index 전)](https://user-images.githubusercontent.com/81502140/194059389-4d3ea067-fd94-46b9-95b5-15fd30ba444d.png)
![주간 통계 페이지(index 후, 줄음)](https://user-images.githubusercontent.com/81502140/194059393-9a107256-a332-4096-9f01-2deaba219fda.png)
### 월간 통계 페이지 조회
![월간 통계 페이지(index 전)](https://user-images.githubusercontent.com/81502140/194059376-6677d52d-75d5-45f7-a786-684138c7a83b.png)
![월간 통계 페이지(index 후, 일부 줄음)](https://user-images.githubusercontent.com/81502140/194059378-ddeaafb0-bceb-4d64-acd8-a67cefb06948.png)
### 연간 통계 페이지 조회
![연간 통계 페이지(index 전)](https://user-images.githubusercontent.com/81502140/194059368-06378643-529b-43f7-ac81-0e3b6465f61d.png)
![연간 통계 페이지(index 후, 일부 줄음)](https://user-images.githubusercontent.com/81502140/194059369-8087abed-d334-4a42-b6ad-da1add23b599.png)



