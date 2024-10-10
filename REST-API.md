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

## 4. Detailed API Documentation

각 API 엔드포인트에 대한 상세 설명을 제공합니다. Swagger/OpenAPI 문서를 기반으로 작성하면 체계적으로 관리할 수 있습니다.
<html>
<body>
<!--StartFragment--><h3>기본 응답 구조</h3><h4>- 응답</h4><h5>본문</h5>
이름 | 타입 | 설명 | 필수
-- | -- | -- | --
status | String | HTTP 상태 메시지 | O
msg | String | 요청에 대한 상세 메시지 | O
success | Boolean | 요청의 성공 여부 | O

<h4>응답 예시</h4><pre class="!overflow-visible"><div class="dark bg-gray-950 contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative"><div class="flex items-center text-token-text-secondary bg-token-main-surface-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9">json</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-main-surface-secondary px-2 font-sans text-xs text-token-text-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>코드 복사</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-json"><span class="hljs-punctuation">{</span>
  <span class="hljs-attr">"status"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"200 OK"</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"msg"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"요청이 성공적으로 처리되었습니다."</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"success"</span><span class="hljs-punctuation">:</span> <span class="hljs-literal"><span class="hljs-keyword">true</span></span>
<span class="hljs-punctuation">}</span>
</code></div></div></pre><p>이 구조는 각 API 엔드포인트에서 기본적으로 사용할 수 있는 공통 응답 형식으로, 상태 메시지, 상세 메시지, 성공 여부 등을 포함합니다.</p><!--EndFragment-->
</body>
</html>

## Auth

### 1. 회원가입
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/auth/signup`           | 

Description Description

#### - 요청
##### 헤더
| 이름 | 설명           | 필수                     |
|-------------|--------------------|---------------------------------|
| GET         | `/users`           | 모든 사용자 조회                |

##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| userName    | String         | 모든 사용자 조회    | O      |
| userEmail   | String         | 새 사용자 생성      | O      |
| userPassword    | String    | 특정 사용자 조회    | O      |
| userIsOAuth    | String    | 사용자 정보 수정    | X      |


#### - 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| status         | String           | Http 상태 메시지                |          |
| msg         | String           | 요청 특이사항에 대한 메시지                |          |
| success         | Boolean           | 요청 성공 여부                |          |

#### 에러
| 상태코드 | 설명           | ??                     |
|-------------|--------------------|---------------------------------|
| 400 (Bad Request)         | `/users`           | 모든 사용자 조회                |

#### 예제