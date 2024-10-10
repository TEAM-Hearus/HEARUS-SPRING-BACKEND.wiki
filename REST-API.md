## 1. Introduction
This is the official API documentation for the project. You can view the interactive Swagger UI for all the endpoints and details on how to use the API.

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

## 4. Detailed API Documentation

각 API 엔드포인트에 대한 상세 설명을 제공합니다. Swagger/OpenAPI 문서를 기반으로 작성하면 체계적으로 관리할 수 있습니다.

## Auth

### 1. 회원가입
#### 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/auth/signup`           | 

Description Description

#### 요청
##### 헤더
| 이름 | 설명           | 필수                     |
|-------------|--------------------|---------------------------------|
| GET         | `/users`           | 모든 사용자 조회                |

##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| userName    | `/users`         | 모든 사용자 조회    |       |
| userEmail   | `/users`         | 새 사용자 생성      |       |
| userPassword    | `/users/{id}`    | 특정 사용자 조회    |       |
| userRole    | `/users/{id}`    | 사용자 정보 수정    |       |
| DELETE | `/users/{id}`    | 사용자 삭제         |       |


#### 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| GET         | `/users`           | 모든 사용자 조회                |          |

#### 에러
| 상태코드 | 설명           | ??                     |
|-------------|--------------------|---------------------------------|
| GET         | `/users`           | 모든 사용자 조회                |

#### 예제