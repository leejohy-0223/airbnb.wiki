### 1. 숙소 정보 
---
- [x] **가격정보 API**
- description : 가격 그래프를 그리기 위한 가격대 별 숙소 개수를 반환합니다.
- HTTP Method : ``GET``
- 요청 API : ``/api/houses/price``
- request : 위치 정보
- response : 가격대 별 숙소 개수

<br>

- [x] **숙소 리스트 검색 API**
- description : 입력된 조건에 해당하는 숙소 리스트를 반환합니다. 
- HTTP Method : ``GET``
- 요청 API : ``/api/houses``
- request : Search Condition
- response : House 별 상세 정보 리스트

<br>    

- [x] **숙소 상세 정보 리스트 API**
- description : 숙소 id를 받아 상세 정보를 반환합니다.
- HTTP Method : ``GET``
- 요청 API : ``/api/houses/{id}``
- request : 숙소 id
- response : House 상세 정보

<br>

### 2. 사용자(User)
---
**위시 리스트 조회 API**
- description : 사용자의 위시 리스트에 있는 숙소를 조회합니다.
- HTTP Method : ``GET``
- 요청 API : ``/api/users/wish``
- request : void
- response : ok

<br>

**위시 리스트 추가 API**
- description : 사용자의 위시 리스트에 숙소를 추가합니다.
- HTTP Method : ``POST``
- 요청 API : ``/api/users/wish``
- request : 숙소 id
- response : ok

<br>

**위시 리스트 삭제 API**
- description : 사용자의 위시 리스트에 있는 숙소를 삭제합니다.
- HTTP Method : ``DELETE``
- 요청 API : ``/api/users/wish/{id}``
- request : 숙소 id
- response : ok

<br>

- [x] **예약 요금 계산 API**
- description : 기간에 따른 요금을 계산합니다.
- HTTP Method : ``GET``
- 요청 API : ``/api/users/reservation``
- request : 숙소 id, 숙박 기간 정보
- response : 계산된 요금

<br>

**예약 진행 API**
- description : 숙소 예약을 진행합니다.
- HTTP Method : ``POST``
- 요청 API : ``/api/users/reservation``
- request : 숙소 예약 정보
- response : ok

<br>

**예약 확인 리스트 API**
- description : 예약된 숙소 리스트를 확인합니다.
- HTTP Method : ``GET``
- 요청 API : ``/api/users/reservation``
- request : void
- response : 예약된 숙소 리스트

<br>

**예약 상세 확인 API**
- description : 예약된 숙소 상세 정보를 확인합니다.
- HTTP Method : ``GET``
- 요청 API : ``/api/users/reservation/{id}``
- request : 예약 id
- response : 예약 상세 정보

<br>

**예약 취소 API**
- description : 숙소예약을 취소합니다.
- HTTP Method : ``DELETE``
- 요청 API : ``/api/users/reservation/{id}``
- request : 예약 id
- response : ok