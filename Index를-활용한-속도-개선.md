## 문제 상황

Jmeter로 조회 성능 테스트 중 속도가 느린 쿼리가 있었음

## 원인

데이터 조회시 조건 탐색을 할 때 테이블을 모두 스캔을 함

## 해결책

where절에 index를 적용하여 쿼리 성능을 개선함

![image](https://user-images.githubusercontent.com/81502140/194236019-73bdbf97-b49c-432d-b5bf-8de387c9fc28.png)

***

### 리포트 페이지 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059365-ce432564-2275-4765-82d0-31f9ae5c3b15.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059366-8c56ce91-b682-477b-9fb0-4a59b6012a04.png" width="47%"/>
</center>

-> 최대 속도는 확연한 개선 (Latency : 2325ms -> 1569ms, Average : 1095ms -> 1028ms)

***

### 일일, 주간, 월간, 연간 통계 페이지 조회
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194059382-93109839-7a0f-42fe-8d5a-4ca4b2480a77.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194059385-54d00de1-32c8-4954-8974-6c83d263207b.png" width="47%"/>
</center>
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194234286-213134c1-fa0f-4d15-929d-81f1ef7e2d79.png" width="15%"/>
->
    <img src="https://user-images.githubusercontent.com/81502140/194234326-c3c8ddd3-8df5-4db0-973f-d1114135d67d.png" width="15%"/>
</center>

### test 상황
### Query cost
1. index 제외 : 23.05

### 단일 index(1개)
2 - 1. 멤버만 단일 index : 5.65<br>
2 - 2. 단일 index : 5.65(member만 index한 것과 동일)

### 복합 index(2개)
3 - 1. start_date, period : 7.01<br>
3 - 2. period, start_date : 7.01

### 복합 index(3개)
4 - 1. period, start_date, member : 7.01<br>
4 - 2. period, member, start_date : 6.56<br>
4 - 3. start_date, member, period : 7.01<br>
4 - 4. start_date, period, member : 7.01<br>
4 - 5. member, start_date, period : 6.56<br>
4 - 6. member, period, start_date : 6.56

-> 확연한 개선 (Latency : 1083ms -> 617ms, Average : 563ms -> 282ms)
***