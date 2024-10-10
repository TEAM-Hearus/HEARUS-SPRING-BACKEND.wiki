## 1. Introduction
This is the official API documentation for the Hearus project. You can view the endpoints and details on how to use the API.

### Base URL
`https://www.hearus-spring-be.shop:8080`

## 2. Endpoints Overview

각 엔드포인트에 대한 간단한 리스트와 설명을 제공합니다.

- **User Endpoints**: `/users`, `/login`
- **Product Endpoints**: `/products`, `/products/{id}`
- **Order Endpoints**: `/orders`, `/orders/{id}`

각 엔드포인트에 대한 간단한 설명과 HTTP 메서드(GET, POST 등)를 포함합니다.

## 3. Error Handling

공통적인 에러 코드들을 설명합니다.

- **400 Bad Request**: 클라이언트 요청 오류.
- **401 Unauthorized**: 인증 오류.
- **404 Not Found**: 리소스 미발견.
- **500 Internal Server Error**: 서버 오류.

## 4. Basic Response
API 요청에 따른 기본적인 응답 구조는 다음과 같습니다.
| 이름       | 타입      | 설명                            | 필수         |
|------------|-----------|---------------------------------|--------------|
| status     | String    | HTTP 상태 메시지                | O            |
| msg        | String    | 요청에 대한 상세 메시지          | O            |
| obj    | Object   | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음                 | O    |
| success    | Boolean   | 요청의 성공 여부                 | O            |

### 응답 예시
```json
{
  "status": "200 OK",
  "msg": "요청이 성공적으로 처리되었습니다.",
  "obj":{
      "id": 1,
      "name": "Sample Object 1"
   },
  "success": true
}
```
```json
{
  "status": "404 NOT FOUND",
  "msg": "요청에 대한 자원이 없습니다.",
  "obj": null,
  "success": false
}
```

## 5. Detailed API Documentation

각 API 엔드포인트에 대한 상세 설명을 제공합니다. Swagger/OpenAPI 문서를 기반으로 작성하면 체계적으로 관리할 수 있습니다.

## Auth
### 1. 회원가입
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/auth/signup`           | 

#### - 요청
##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| userName    | String         | 회원가입할 사용자 이름    | O      |
| userEmail   | String         | 회원가입할 사용자 이메일 (이메일 형식)      | O      |
| userPassword    | String    | 회원가입할 사용자 비밀번호 (8자 이상)   | O      |
| userIsOAuth    | String    | OAuth 사용 여부    | X      |

#### - 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| status         | String           | Http 상태 메시지                | O         |
| msg         | String           | 요청 특이사항에 대한 메시지                | O         |
| obj    | Object   | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음                 | O    |
| success         | Boolean           | 요청 성공 여부                | O         |


#### - 예제
##### 요청
```bash
curl -X 'POST' \
  'http://localhost:8080/api/v1/auth/signup' \
  -H 'accept: application/hal+json' \
  -H 'Content-Type: application/json' \
  -d '{
  "userEmail": "kan020223@naver.com",
  "userPassword": "testtest123@",
  "userIsOAuth": false,
  "userName": "강찬욱"
}'
```
##### 응답
```json
{
  "status": "CREATED",
  "msg": "Signup Success",
  "object": null,
  "success": true
}
```
### 2. 로그인
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/auth/login`           | 

#### - 요청
##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| userEmail   | String         | 로그인할 사용자 이메일 (이메일 형식)      | O      |
| userPassword    | String    | 로그인할 사용자 비밀번호 (8자 이상)   | O      |
| userIsOAuth    | String    | OAuth 사용 여부    | X      |

#### - 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| status         | String           | Http 상태 메시지                | O         |
| msg         | String           | 요청 특이사항에 대한 메시지                | O         |
| obj    | TokenDTO   | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음      | O            |
| success         | Boolean           | 요청 성공 여부                | O         |

##### TokenDTO
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| grantType         | String           | Http 상태 메시지인증 방식, 여기는 "Bearer"로 accessToken을 사용한 인증을 의미                | O         |
| accessToken         | String           | 서버에 요청 시 사용하는 인증 토큰, 유효 기간이 있음                | O         |
| refreshToken    | String   | accessToken 만료 시 새로 발급받기 위한 토큰, 더 긴 유효 기간을 가짐      | O            |

#### - 예제
##### 요청
```bash
curl -X 'POST' \
  'http://localhost:8080/api/v1/auth/login' \
  -H 'accept: application/hal+json' \
  -H 'Content-Type: application/json' \
  -d '{
  "userEmail": "kan020223@naver.com",
  "userPassword": "testtest123@"
}'
```
##### 응답
```json
{
  "status": "OK",
  "msg": "Login Success",
  "object": {
    "grantType": "Bearer",
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxNjRiNTkwNy01ZTU2LTQyODMtYTdlYS00NWY3MzBlMTkzZDciLCJyb2xlIjoiVVNFUiIsImV4cCI6MTcyOTQzNDU2Nn0.Hh1y8nV3MnoQObaTaEWDTNZ26ub3qKgWD6KUWb9ij7g",
    "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE3Mjg2NTY5NjZ9.NIlH7ua6lsZN5ku88QzNJPiU2ny9xmpSlo4PtIgdAbI"
  },
  "success": true
}
```
