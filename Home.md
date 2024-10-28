Welcome to the HEARUS-SPRING-BACKEND wiki!

## API Document
[REST API Document](https://github.com/TEAM-Hearus/HEARUS-SPRING-BACKEND/wiki/REST-API)

## 프로젝트 구조
```
/main/java/com/hearus/hearusspring
│
├── common/
│   ├── enumType/ # 프로젝트에 필요한 다양한 enumType들을 정의
│   ├── environment/ # 환경변수 (DB, JWT) 등을 프로젝트에 import
│   ├── exception/ # 프로젝트에서 발생하는 예외 처리 관련 Class 정의
│   ├── ffmpeg/ # ffmpeg 라이브러리 사용을 위한 Class 정의
│   ├── security/ # JWTProvider 등 Security 관련 클래스 정의
│   └── CommonResponse.java # 일관된 형태로 응답을 보내기 위한 Class
│
├── controller/
│   └── # API 서버를 구축하기 위한 RESTful Controller 정의
│
├── data/
│   ├── dao/ # Entity, Repository를 통해 DB 작업 관련 Class 정의
│   ├── dto/ # FE Req를 받아들이기 위한 Data Transfer Object
│   ├── entity/ # DB와의 작업을 위한 데이터 Class 정의
│   ├── model/ # NoSQL DB와의 작업을 위한 Model Class 정의
│   ├── oauth/ # OAuth 구현 관련 데이터 Class 정의
│   └── repository/ # JPA를 통해 Query를 실행하는 Class 정의
│
├── service/
│   └── # Controller와 DAO Class 사이에서 작업을 수행하는 Class 정의
│
└── webrtcProxy/
    ├── SocketIOCommandLineRunner.java # SocketIO 서버 구동 Class
    ├── SockerIOConfig.java # SocketIO 서버와 관련된 설정을 정의하는 Class
    ├── WebRTCProxy.java # WebRTC 형태를 차용하여 실시간 연결을 중재
    └── WebSocketUtil.java # WebSocket 관련 설정을 정의하는 Class
```

## Entitiy-Relationship-Diagram
![image](https://github.com/user-attachments/assets/9f5b7d43-2c31-444d-bd72-578293aa8edc)

## 시작하기
### 필수 요구사항
- Java OpenJDK 21.0.2
- Gradle
- MariaDB, MongoDB
- ffmpeg

### 설치 및 실행
1. 레포지토리 clone
   ```
   git clone https://github.com/TEAM-Hearus/HEARUS-SPRING-BACKEND
   ```

2. 프로젝트 디렉터리로 이동
   ```
   cd HEARUS-SPRING-BACKEND
   ```

3. Gradle을 사용하여 프로젝트 빌드
   ```
   ./gradlew build
   ```

4. 애플리케이션 실행
   ```
   java -jar build/libs/hearus-0.0.1-SNAPSHOT.jar
   ```

</br>

## 🤝 기여하기

Hearus의 발전에 기여해 주셔서 감사합니다!
</br>
우리는 모든 형태의 기여를 환영합니다.

1. Issue 생성: 버그 리포트, 기능 제안, 또는 질문
2. Pull Request: 코드 개선, 문서화, 또는 새로운 기능 구현
3. Code Review: 다른 기여자의 PR을 리뷰하고 피드백 제공
4. Documentation: README, 위키, 또는 코드 주석 개선

자세한 기여 가이드라인은 [CONTRIBUTING.md](https://github.com/TEAM-Hearus/.github/blob/main/CONTRIBUTING.md)를 참조해 주세요. </br>
또한 프로젝트에 대한 문의사항이 있으시다면 [ISSUE](https://github.com/TEAM-Hearus/.github/tree/main/ISSUE_TEMPLATE)를 생성해 주세요.
