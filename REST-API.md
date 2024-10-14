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
| accessToken         | String           | 서버에 요청 시 사용하는 인증 토큰               | O         |
| refreshToken    | String   | accessToken 만료 시 새로 발급받기 위한 토큰  | O            |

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
## Lecture
### 1. 강의 추가
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/lecture/addLecture`           | 

#### - 요청
##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| name | String         | 회원가입할 사용자 이름    | O      |
| scheduleElementId   | String         |       | O      |
| id | String    | 회원가입할 사용자 비밀번호 (8자 이상)   | X      |
| processedScript    | String[]    | 녹음된 강의 스크립트   | X      |
| lectureDate | Date    | 강의 날짜    | X      |
| createdAt | Date    | 생성된 날짜    | X      |
| problems | Problem[]    | OAuth 사용 여부    | X      |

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
}'
```
##### 응답
```json
{
}
``` 
### 2. 문제 추가
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/lecture/addProblem`           | 

#### - 요청
##### 헤더
| 이름     | 설명                | 필수  |
|--------|---------------------|-------|
| Authorization | Authorization: Bearer ${ACCESS_TOKEN} 인증 방식, 액세스 토큰으로 인증 요청   | O      |

##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| lectureId | String         | 문제를 추가할 강의의 ID    | O      |
| problem | Problem         | 추가할 문제     | O      |

##### Problem
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| type | String         | 문제의 유형    | O      |
| direction | String         | 문제 내용      | O      |
| answer | String         | 문제의 답      | O      |
| options | String[]         | 문제의 선지    | X      |
| id | String         | 문제 ID      | X      |

    -type-
    MultipleChoice : 객관식, Option은 네개, 즉 사지선다형
    ShrotAnswer : 단답형
    BlanckQuestion : 빈칸 뚫기 문제
    OXChoice : O X 문제

#### - 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| status         | String           | Http 상태 메시지                | O         |
| msg         | String           | 요청 특이사항에 대한 메시지                | O         |
| obj    | Problem[]  | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음                 | O    |
| success         | Boolean           | 요청 성공 여부                | O         |

##### Problem
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| id         | String           | 추가된 문제의 ID                | O         |
| type         | String           | 추가된 문제의 타입      | O         |
| direction    | String  | 추가된 문제의 내용          | O    |
| option         | String           | 추가된 문제의 옵션                | O        |
| answer         | String           | 추가된 문제의 정답                | O         |

#### - 예제
##### 요청
```bash
curl -X 'POST' \
  'https://www.hearus-spring-be.shop:8080/api/v1/lecture/addProblem' \
  -H 'accept: application/hal+json' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI3NGI2MzY0NC05NTA3LTRiNjQtOTY3MC1hZTVkMGVhOGRjMzEiLCJyb2xlIjoiVVNFUiIsImV4cCI6MTcyOTc3Mzc2Nn0.ENuQLg6McYmBnso8nXC7IgM2hFAgKJwYYZfooCfgmOU' \
  -H 'Content-Type: application/json' \
  -d '{
  "lectureId": "6694b81c95105f1845ebf05a",
  "problem": {
    "type": "OXChoice",
    "direction": "기회비용은 선택에 따른 명시적 비용만을 고려한다.",
    "answer": "X"
  }
} '
```
##### 응답
```json
{
  "status": "OK",
  "msg": "Problem Added",
  "object": [
    {
      "id": "678c9ead-60ac-479d-a933-096671f684ff",
      "type": "OXChoice",
      "direction": "기회비용은 선택에 따른 명시적 비용만을 고려한다.",
      "options": null,
      "answer": "X"
    }
  ],
  "success": true
}
``` 
### 3. 강의 삭제
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/lecture/deleteLecture`           | 

#### - 요청
##### 헤더
| 이름     | 설명                | 필수  |
|--------|---------------------|-------|
| Authorization | Authorization: Bearer ${ACCESS_TOKEN} 인증 방식, 액세스 토큰으로 인증 요청   | O      |

##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| lectureId | String         | 삭제할 강의의 ID    | O      |

#### - 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| status         | String           | Http 상태 메시지                | O         |
| msg         | String           | 요청 특이사항에 대한 메시지                | O         |
| obj    | Object  | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음                 | O    |
| success         | Boolean           | 요청 성공 여부                | O         |

#### - 예제
##### 요청
```bash
curl -X 'DELETE' \
  'https://www.hearus-spring-be.shop:8080/api/v1/lecture/deleteLecture' \
  -H 'accept: application/hal+json' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI3NGI2MzY0NC05NTA3LTRiNjQtOTY3MC1hZTVkMGVhOGRjMzEiLCJyb2xlIjoiVVNFUiIsImV4cCI6MTcyOTc3NTg1Nn0.GpyInbVf4nmIzm45mspSv6bsN1hw8Cl0Zut3nOEi-0k' \
  -H 'Content-Type: application/json' \
  -d '{
  "lectureId": "66aa36b14771e246390c5b95"
}'
```
##### 응답
```json
{
  "status": "OK",
  "msg": "Lecture Deleted successfully",
  "object": null,
  "success": true
}
``` 

### 4. 문제 삭제
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/lecture/deleteProblem`           | 

#### - 요청
##### 헤더
| 이름     | 설명                | 필수  |
|--------|---------------------|-------|
| Authorization | Authorization: Bearer ${ACCESS_TOKEN} 인증 방식, 액세스 토큰으로 인증 요청   | O      |

##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| lectureId | String         | 삭제할 문제가 포함된 강의의 ID    | O      |
| problemId| String         | 삭제할 문제의 ID    | O      |

#### - 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| status         | String           | Http 상태 메시지                | O         |
| msg         | String           | 요청 특이사항에 대한 메시지                | O         |
| obj    | Problem[] | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음. 삭제 후 남은 Problem들을 가짐.                 | O    |
| success         | Boolean           | 요청 성공 여부                | O         |
##### Problem
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| id         | String           | 추가된 문제의 ID                | O         |
| type         | String           | 추가된 문제의 타입      | O         |
| direction    | String  | 추가된 문제의 내용          | O    |
| option         | String           | 추가된 문제의 옵션                | O        |
| answer         | String           | 추가된 문제의 정답                | O         |
#### - 예제
##### 요청
```bash
curl -X 'DELETE' \
  'https://www.hearus-spring-be.shop:8080/api/v1/lecture/deleteProblem' \
  -H 'accept: application/hal+json' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI3NGI2MzY0NC05NTA3LTRiNjQtOTY3MC1hZTVkMGVhOGRjMzEiLCJyb2xlIjoiVVNFUiIsImV4cCI6MTcyOTc3NTg1Nn0.GpyInbVf4nmIzm45mspSv6bsN1hw8Cl0Zut3nOEi-0k' \
  -H 'Content-Type: application/json' \
  -d '{
  "lectureId": "6694b81c95105f1845ebf05a",
  "problemId": "678c9ead-60ac-479d-a933-096671f684ff"
}'
```
##### 응답
```json
{
  "status": "OK",
  "msg": "Lecture Updated",
  "object": [
    {
      "id": "e83564dd-3e3d-490b-a6fc-af90682d4775",
      "type": "OXChoice",
      "direction": "기회비용은 선택에 따른 명시적 비용만을 고려한다.",
      "options": null,
      "answer": "X"
    },
    {
      "id": "74dcb2b4-7d9d-452c-8ac9-64f3fc8b1a28",
      "type": "OXChoice",
      "direction": "기회비용은 선택에 따른 명시적 비용만을 고려한다.",
      "options": [],
      "answer": "X"
    },
    {
      "id": "3c1ff98e-4f4c-4877-8a41-d1e4807ecaf1",
      "type": "OXChoice",
      "direction": "기회비용은 선택에 따른 명시적 비용만을 고려한다.",
      "options": [],
      "answer": "X"
    }
  ],
  "success": true
}
``` 
