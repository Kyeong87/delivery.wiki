**LOGIN**
----
📌 회원가입   
  

* **Request URL**

  /join

* **Method:**

  `POST`

* **Success Response:**

    * **Code:** 200 

* **Response body:**

```
{
"status": "SUCCESS",
"data": null,
"message": "회원가입이 완료되었습니다."
}
```
----
📌 로그인  

* **Request URL**

  /login

* **Method:**

  `POST`

*  **Request Body**

   **Required:**

   `id=[string]`
   `password=[string]`

* **Success Response:**

    * **Code:** 200 

* **Response body:**

```
{
  "status": "SUCCESS",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzdHJpbmciLCJyb2xlcyI6WyJST0xFX1VTRVIiXSwiaWF0IjoxNjc0NDYwNjYyLCJleHAiOjE2NzQ0NjI0NjJ9.KKucHEw8rQN49Ipxmgtk5VIvojlns5aWe4FZNCwcX0c"
  },
  "message": null
}
```
----
📌 로그아웃
- Header에 Authorization 토큰 등록 필요

* **Request URL**

  /userLogout

* **Method:**

  `GET`

*  **Request Body**

   `none`

* **Success Response:**

    * **Code:** 200

* **Response body:**

```

  "status": "SUCCESS",
  "data": null,
  "message": "로그아웃이 완료되었습니다."
}
```

-----
**Delivery**
----

📌 배달 정보 등록
- Header에 Authorization 토큰 필요

* ** Request URL**

  /delivery

* **Method:**

  `POST`

*  **Request Body**

   **Required:**

   `memberId=[string]`
   `departAddress=[string]`
   `arrivalAddress=[string]`
* **Success Response:**

    * **Code:** 200

* **Response body:**

```
{
  "status": "SUCCESS",
  "data": null,
  "message": "배달 등록이 완료되었습니다."
}
```
----

📌 배달 정보 조회(최대 3일)
- Header에 Authorization 토큰 필요

* ** Request URL**

  /delivery

* **Method:**

  `GET`

*  ** Request Param**

   `period` : 0~3
* **Success Response:**

    * **Code:** 200

* **Response body:**

```
[
  {
    "seqNo": 1,
    "member": {
      "seqNo": 1,
      "id": "string",
      "name": "string",
      "phone": "string",
      "username": "string"
    },
    "departAddress": "string",
    "arrivalAddress": "string",
    "status": "WAIT",
    "createDate": "2023-01-23T17:04:45.593834"
  },
  {
    "seqNo": 2,
    "member": {
      "seqNo": 1,
      "id": "string",
      "name": "string",
      "phone": "string",
      "username": "string"
    },
    "departAddress": "string1",
    "arrivalAddress": "string1",
    "status": "WAIT",
    "createDate": "2023-01-23T17:04:49.553415"
  }
]
```
----

📌 배달 도착지 주소 변경
- Header에 Authorization 토큰 필요
- status가 WAIT일 경우에만 도착지주소 변경 가능

* ** Request URL**

  /delivery/address/{delivery_seqno}

*  **URL Params**

   **Required:**

   `delivery_seqno=[integer]`
*  **Request Body**

    **Required:**

    `memberId=[string]`
    `arrivalAddress=[string]`
* **Method:**

  `PATCH`

* **Success Response:**

    * **Code:** 200

* **Response body:**

```
{
  "status": "SUCCESS",
  "data": null,
  "message": "도착지 주소 변경이 완료되었습니다."
}
```
----

📌 배달 상태 변경
- Header에 Authorization 토큰 필요

* ** Request URL**

  /delivery/status/{delivery_seqno}

*  **URL Params**

   **Required:**

   `delivery_seqno=[integer]`
*  **Request Body**

   **Required:**

   `Status=[string]`

    **ex:**

   WAIT,PICKUP,DEPART,ARRIVAL;
* **Method:**

  `PATCH`

* **Success Response:**

    * **Code:** 200

* **Response body:**

```
{
  "status": "SUCCESS",
  "data": null,
  "message": "상태 변경이 완료되었습니다."
}
```
----