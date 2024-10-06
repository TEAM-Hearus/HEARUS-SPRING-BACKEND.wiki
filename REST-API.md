## 1. Introduction
This is the official API documentation for the project. You can view the interactive Swagger UI for all the endpoints and details on how to use the API.

### 2. Base URL
- `https://www.hearus-spring-be.shop:8080`

## Authentication
All API calls require a valid JWT Bearer token in the `Authorization` header.

```http
Authorization: Bearer <token>
```
### 3. Endpoints Overview (엔드포인트 개요)

각 엔드포인트에 대한 간단한 리스트와 설명을 제공합니다.

- **User Endpoints**: `/users`, `/login`
- **Product Endpoints**: `/products`, `/products/{id}`
- **Order Endpoints**: `/orders`, `/orders/{id}`

각 엔드포인트에 대한 간단한 설명과 HTTP 메서드(GET, POST 등)를 포함합니다.

### 4. Error Handling (에러 처리)

공통적인 에러 코드들을 설명합니다.

- **400 Bad Request**: 클라이언트 요청 오류.
- **401 Unauthorized**: 인증 오류.
- **404 Not Found**: 리소스 미발견.
- **500 Internal Server Error**: 서버 오류.

### 5. Detailed API Documentation (상세 API 문서)

각 API 엔드포인트에 대한 상세 설명을 제공합니다. Swagger/OpenAPI 문서를 기반으로 작성하면 체계적으로 관리할 수 있습니다.

### 예시 구조:

- **Method**: `GET /users`
- **Description**: 모든 사용자를 조회합니다.
- **Request**:
  - **Headers**: 필요 시 인증 또는 기타 헤더 정보.
  - **Parameters**: 
    - `query` 파라미터 (예: `?page=1&size=10`)
- **Response**:
  - **Status Code**: `200 OK`
  - **Response Body**:
    ```json
    [
      {
        "id": 1,
        "name": "John Doe",
        "email": "john@example.com"
      }
    ]
    ```
- **Errors**:
  - `400 Bad Request`: 파라미터 유효성 검사 실패 시.
  - `401 Unauthorized`: 인증 실패 시.
  - `404 Not Found`: 해당 리소스를 찾을 수 없을 때.
