# API 목록
|Title|Method|Path|Authorization|
|---|:---:|---|:---:|
|회원가입|`POST`|`/auth/sign-up`|X|
|로그인|`POST`|`/auth/sign-in`|X|
|사용자 정보 수정|`PATCH`|`/users`|O|
|사용자 위치 수정|`PATCH`|`/users/location`|O|
|시군구 목록 조회|`GET`|`/cities`|O|
|맛집 목록 조회|`GET`|`/restaurants`|O|
|맛집 상세정보 조회|`GET`|`/restaurants/{id}`|O|
|맛집 평가 생성|`POST`|`/restaurants/{id}/review`|O|

<br>

# 개요
- 로그인 성공 이후의 요청에는 Cookie 헤더로 JWT를 포함해서 요청합니다.

## 응답 형식 
### 성공
- 데이터가 여러 개인 경우
```json
{
  "message": "성공 메세지",
  "data": [ {}, {} ]
}
```
- 데이터가 한 개인 경우
```json
{
  "message": "성공 메세지",
  "data": {}
}
```
- 데이터가 없을 경우
```json
{
  "message": "성공 메세지"
}
```

### 실패(예시)
```json
{
  "message": "실패 메세지",
  "error": "Conflict",
  "statusCode": 409
}
```

<br>
---
<br>

# 사용자
## 사용자 회원가입
- 작성하기

### URL
```

```

### Request Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|


### Response Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|


### Success Response
```

```

### Fail Response
- 어떤 오류인지 작성하기
```

```

<br>

--- 

<br>


## 사용자 로그인
-  작성하기

### URL
```

```

### Request Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Success Response
```

```

### Fail Response
```

```

<br>

---

<br>

## 사용자 설정 업데이트
- 작성하기

### URL
```

```

### Request Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Response Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Success Response
```

```

### Fail Response
- 어떤 오류인지 작성하기
```

```

<br>

---

<br>

## 사용자 정보
- 작성하기

### URL
```

```

### Request Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Response Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Success Response
```

```

### Fail Response
- 어떤 오류인지 작성하기
```

```

# 시군구

## 시군구 목록 조회
- 작성하기

### URL
```

```

### Request Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Response Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Success Response
```

```

### Fail Response
- 어떤 오류인지 작성하기
```

```

# 맛집

## 맛집 목록 조회
- 작성하기

### URL
```

```

### Request Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Response Body
|Name|Type|Description|Required|
|---|:---:|---|:---:|
|작성하기|작성하기|작성하기|O|

### Success Response
```

```

### Fail Response
- 어떤 오류인지 작성하기
```

```

<br>

---

<br>

## 맛집 상세 조회
* 하나의 맛집에 대한 상세 정보를 전부 가져오고 맛집에 연결된 리뷰까지 불러온다.

### URL
```
GET /restaurants/{id}
Cookie: accessToken={JWT_TOKEN}
```

### Success Response
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  message: "맛집 상세 정보 불러오기 성공",  
  data: {
    "id": 2,
    "placeName": "이름2",
    "businessType": "타입2",
    "businessState": true,
    "roadNameAddress": "ㅇㅇㅇ",
    "cityName": "ㅇㅇㅇ",
    "latitude": 0,
    "longitude": 0,
    "totalRating": 0,
    "reviews": [
      {
        "id": 3,
        "rating": 5,
        "content": "ㅇㅇ",
        "createdAt": "2023-11-05T16:20:51.000Z",
        "user": {
          "id": 1,
          "username": "username1"
        }
      }
    ],
    "viewCount": 104
  }
}
```

### Fail Response
- 해당 `{id}`의 맛집이 존재하지 않음
```
HTTP/1.1 404 NOT FOUND
Content-Type: application/json

{
  "message": "음식점이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

<br>

---

<br>

## 평가 생성
- `{id}`에 해당하는 맛집에 대한 평가가 생성된다.
- 해당 맛집의 총평점이 함께 업데이트 된다.

### URL
```
POST /restaurants/{id}/review
Cookie: accessToken={JWT_TOKEN}
```

### Request  Body
|Name|Type|Description|Required|
|---|---|---|:---:|
|rating|number|평가 점수|O|
|content|string|평가 내용|O|

### Success Response
```

HTTP/1.1 201 OK
Content-Type: application/json

{
  "message": "리뷰 생성 성공."
}
```
### Fail Response
-  rating 값이 1 ~ 5 사이 값이 아님
```
HTTP/1.1 400 Bad Request

{
  "message": [
    "rating must not be greater than 5"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```
-  rating 값이 정수가 아님
```
HTTP/1.1 400 Bad Request

{
  "message": [
    "rating must be an integer number"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```
