## 문제점

네이티브 쿼리를 사용하는 경우 MYSQL의 문법을 사용하게 되는데 이 경우 DB에 의존적이게 되는 문제가 있음

## 의견 결정

데이터베이스가 바뀌는 경우를 대비하여 불가피한 경우가 아니면 DB에 의존하는 네이티브 쿼리를 지양하기로 함

## 기존

![image](https://user-images.githubusercontent.com/81502140/192082781-25a35e65-7438-4f00-9532-dcb0cdcbb456.png)

## 변경 후

QueryDSL을 사용
![image](https://user-images.githubusercontent.com/81502140/192082772-3203cbd3-b989-42a0-9647-b34df04169b9.png)
