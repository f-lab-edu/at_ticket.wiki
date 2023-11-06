# User API 문서

Table of Contents

- [회원가입](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
    - [Request](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_request)
    - [Request Fields](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_request_fields)
    - [Response](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_response)
    - [Response Fields](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_response_fields)
- [로그인](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_%EB%A1%9C%EA%B7%B8%EC%9D%B8)
    - [Request](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_request_2)
    - [Request Fields](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_request_fields_2)
    - [Response](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_response_2)
    - [Response Fields](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_response_fields_2)
- [유저 정보 조회](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_%EC%9C%A0%EC%A0%80_%EC%A0%95%EB%B3%B4_%EC%A1%B0%ED%9A%8C)
    - [Request](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_request_3)
    - [Request Fields](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_request_fields_3)
    - [Response](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_response_3)
    - [Response Fields](notion://www.notion.so/kimjunbo-log/Template-Contents-1-02f15acd068b49f38dd6e2ea03e7fb83#_response_fields_3)

## 회원가입

### Request

```jsx
POST /users **HTTP/1.1**Content-Type: application/json;charset=UTF-8
Accept: application/json
Content-Length: 142
Host: localhost:8080

{
  "username" : "kimjunbo",
  "password" : "atticket",
  "email" : "kimjunbo@test.com",
  "name" : "김준영",
  "phone" : "010-1234-1234"
}
```

### Request Fields

| Path | Type | Description |
| --- | --- | --- |
| username | String | 유저 아이디 |
| password | String | 비밀번호 |
| email | String | 이메일 |
| name | String | 이름 |
| phone | String | 전화번호 |

### Response

```jsx
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 68

{
  "code" : 200,
  "message" : "요청에 성공하셨습니다."
}
```

### Response Fields

| Path | Type | Description |
| --- | --- | --- |
| code | Number | 결과코드 |
| message | String | 결과 메세지 |

## 로그인

### Request

```jsx
POST /users/token **HTTP/1.1**Content-Type: application/json;charset=UTF-8
Accept: application/json
Content-Length: 56
Host: localhost:8080

{
  "username" : "kimjunbo",
  "password" : "atticket"
}
```

### Request Fields

| Path | Type | Description |
| --- | --- | --- |
| username | String | 유저 아이디 |
| password | String | 비밀번호 |

### Response

```jsx
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 327

{
  "code" : 200,
  "message" : "요청에 성공하셨습니다.",
  "data" : {
    "access_token" : "eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lk...",
    "expires_in" : 3600,
    "refresh_expires_in" : 604800,
    "refresh_token" : "eyJhbGciOiJIUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJh...",
    "token_type" : "Bearer"
  }
}
```

### Response Fields

| Path | Type | Description |
| --- | --- | --- |
| code | Number | 결과코드 |
| message | String | 결과 메세지 |
| data.access_token | String | access 토큰 |
| data.expires_in | Number | access 토큰 만료시간 |
| data.refresh_expires_in | Number | refresh 토큰 만료시간 |
| data.refresh_token | String | refresh 토큰 |
| data.token_type | String | 토큰 타입 |

## 유저 정보 조회

### Request

```jsx
GET /users **HTTP/1.1**Authorization: eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lk...
Host: localhost:8080
```

### Request Fields

| Name | Description |
| --- | --- |
| Authorization | Basic auth credentials |

### Response

```jsx
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 218

{
  "code" : 200,
  "message" : "요청에 성공하셨습니다.",
  "data" : {
    "userId" : "keycloak-uuid",
    "email" : "keycloak-email",
    "name" : "keycloak-name",
    "phone" : "keycloak-phone_number"
  }
}
```

### Response Fields

| Path | Type | Description |
| --- | --- | --- |
| code | Number | 결과코드 |
| message | String | 결과 메세지 |
| data.userId | String | 유저 아이디 |
| data.email | String | 이메일 |
| data.name | String | 이름 |
| data.phone | String | 전화번호 |