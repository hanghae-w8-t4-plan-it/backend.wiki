## 문제 상황

많은 수의 요청이 동시에 이루어지는 경우 Latency와 응답속도 문제가 발생할 수 있다고 판단하여 Jmeter로 조회 성능 테스트를 하였고 속도가 느린 쿼리가 있었음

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
    <img src="https://user-images.githubusercontent.com/81502140/194234286-213134c1-fa0f-4d15-929d-81f1ef7e2d79.png" width="17%"/>
->
    <img src="https://user-images.githubusercontent.com/81502140/194234326-c3c8ddd3-8df5-4db0-973f-d1114135d67d.png" width="17%"/>
</center>

### test 상황
### Query cost
1. index 제외 : 23.05

### 단일 index(1개)
2 - 1. member만 : 5.65<br>
2 - 2. 단일 index(전체) : 5.65(member만 index한 것과 동일)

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

### 메인 페이지 조회(행성, 달성 개수, 좋아요 개수 조회)
<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194279562-17c37cb5-1ef6-4336-8b53-ceafab056ef2.png" width="47%"/>
    <img src="https://user-images.githubusercontent.com/81502140/194279785-02f49666-02e5-4e56-bb3c-a7b73a4c9403.png" width="47%"/>
</center>
-> 확연한 개선 (Latency : 1120ms -> 894ms, Average : 579ms -> 380ms)

## 1번 쿼리 - todo_list 조회
![image](https://user-images.githubusercontent.com/108917552/194292301-bfe04a48-915d-4406-886e-94d6f84e2cf4.png)

<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194272689-a7692f8c-248d-47de-91e4-1aaa091b30ad.png" width="17%"/>
->
    <img src="https://user-images.githubusercontent.com/81502140/194272917-894cbb89-7ab2-4874-a1bb-df05eceb02ae.png" width="17%"/>
</center>


#### Query cost
### index 제외 : 100.45

### 단일 index
1. member만 : 12.35<br>
2. start_date만 : 109.61

### 복합 index(2개)
1. member, start_date : 3.41<br>
2. start_date, member : 102.86

## 2번 쿼리 - 달성 개수 조회(2번 join이 들어감)
![image](https://user-images.githubusercontent.com/108917552/194293038-e5aabdc1-55a1-498d-be8f-3249f91fad08.png)

<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194273496-ccacf696-dd49-47aa-be9b-c7dd38eda9c3.png" width="30%"/>
->
    <img src="https://user-images.githubusercontent.com/81502140/194273685-d480a894-9836-4c6d-adf6-5fa0eb7869b7.png" width="30%"/>
</center>

#### Query cost
- todo_list에서
  - index 제외 : 101.74
  - 단일 index
    - member만 : 34.23<br>
    - start_date만 : 113.64<br>
    - member, start_date : 61.08
  - 복합 index(2개)
    - member, start_date : 18.53<br>
    - start_date, member : 67.75

* todo에서
  - 단일 index(todo에서)
    - is_achieved : 19.44(전체 상황에서 동일)


## 3번 쿼리 - 좋아요 개수 조회(1번 join이 들어감)

![image](https://user-images.githubusercontent.com/108917552/194293070-2ed8b8f8-5317-4abf-b77e-89d7c9a5c46d.png)

<center class="half">
    <img src="https://user-images.githubusercontent.com/81502140/194273823-34d01866-64bc-461b-88e2-64e7b873e9b7.png" width="33%"/>
->
    <img src="https://user-images.githubusercontent.com/81502140/194273984-5154fe9a-b927-4162-9ce8-6b91b8aa263e.png" width="33%"/>
</center>

#### Query cost
todo_list에서는 위에 비용이 적은 복합 index(2개, member, start_date를 적용)
1. index 제외 : 10.60

### 단일 index
2. todo_list : 6.05

## Visual Explain 다이어그램 정보
![image](https://user-images.githubusercontent.com/81502140/195512485-bf1dc0cc-f55a-4edc-adc5-5cb6b7383d69.png)

