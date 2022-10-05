## 문제 상황

Jmeter로 조회 성능 테스트 중 속도가 느린 쿼리가 있었음

## 원인

데이터 조회시 조건 탐색을 할 때 테이블을 모두 스캔을 함

## 해결책

where절에 index를 적용하여 쿼리 성능을 개선함

![Index를 적용한 테이블](https://user-images.githubusercontent.com/81502140/194060997-3e14c332-424b-4302-8b40-a2d2901f3044.png)

몇 몇 페이지에서 확연한 속도 차이를 보였으나 일부 페이지에서는 약간의 느린 현상도 나타남

테이블에 insert나 update 및 delete가 포함된 경우에는 인덱싱의 효과가 상쇄되는 것으로 보임

***

### Day탭 내 카테고리와 ToDo 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059343-0520d829-e73a-48f8-a0be-bbc2000038c2.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059347-7f696ac3-56a5-4961-bfab-8933e7e62dfb.png" width="47%"/>
</center>

-> 개선 x (Latency : 1650ms -> 1779ms, Average : 1080ms -> 1156ms)

***

### Day탭 내 행성 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059353-31b16909-8755-4984-b0d8-558f65c29efa.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059355-f303163a-6b53-4708-bfd4-591b07c1349d.png" width="47%"/>
</center>

-> 개선 x (Latency : 631ms -> 766ms, Average : 388ms -> 381ms)

***

### Week탭 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059356-63c47c3a-5984-4c3f-9c05-16a4cc4841b1.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059363-d390cbb7-efe3-4825-8d55-636ed351f883.png" width="47%"/>
</center>

-> 개선 x (Latency : 1120ms -> 1205ms, Average : 579ms -> 588ms)

***

### 리포트 페이지 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059365-ce432564-2275-4765-82d0-31f9ae5c3b15.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059366-8c56ce91-b682-477b-9fb0-4a59b6012a04.png" width="47%"/>
</center>

-> 최대 속도는 확연한 개선 (Latency : 2325ms -> 1569ms, Average : 1095ms -> 1028ms)

***

### 일일 통계 페이지 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059382-93109839-7a0f-42fe-8d5a-4ca4b2480a77.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059385-54d00de1-32c8-4954-8974-6c83d263207b.png" width="47%"/>
</center>

-> 확연한 개선 (Latency : 1083ms -> 617ms, Average : 563ms -> 282ms)

***

### 주간 통계 페이지 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059389-4d3ea067-fd94-46b9-95b5-15fd30ba444d.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059393-9a107256-a332-4096-9f01-2deaba219fda.png" width="47%"/>
</center>

-> 약간 개선 (Latency : 679ms -> 597ms, Average : 325ms -> 284ms)

***

### 월간 통계 페이지 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059376-6677d52d-75d5-45f7-a786-684138c7a83b.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059378-ddeaafb0-bceb-4d64-acd8-a67cefb06948.png" width="47%"/>
</center>

-> 약간 개선 (Latency : 664ms -> 610ms, Average : 302ms -> 283ms)

***

### 연간 통계 페이지 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059368-06378643-529b-43f7-ac81-0e3b6465f61d.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059369-8087abed-d334-4a42-b6ad-da1add23b599.png" width="47%"/>
</center>

-> 약간 개선 (Latency : 693ms -> 579ms, Average : 308ms -> 278ms)



