<div align="center">
  <img alt="DEV" src="https://user-images.githubusercontent.com/17868599/70886819-c6d2cc00-201f-11ea-85e0-e6cee0ebe4ce.png" width="500px">
  <h1>wedev.tv 👩‍💻👨‍💻</h1>
  <strong>개발자의, 개발자들에 의한, 개발자를 위한 동영상 스트리밍.</strong>
</div>

## wedev.tv는 무엇인가요?

## 목차

- [로컬 머신에서 실행하기](#로컬-머신에서-실행하기)
- [기술 스택](#기술-스택)
- [Git 커밋 및 브랜치 전략](#git-커밋-및-브랜치-전략)
- [Mobile First Approach](#mobile-first-approach)
- [서버사이드 렌더링](#서버사이드-렌더링)
- [클라이언트 API 데이터 요청](#클라이언트-api-데이터-요청)
- [HTTP Adaptive Streaming](#http-adaptive-streaming)
- [동영상 업로드 및 인코딩 파이프라인](#동영상-업로드-및-인코딩-파이프라인)
- [서버리스 인프라](#서버리스-아키텍쳐)
- [모듈 기반의 서버 아키텍쳐](#모듈-기반의-서버-아키텍쳐)
- [인증 아키텍쳐 구성](#인증-아키텍쳐-구성)

## 로컬 머신에서 실행하기
## 기술 스택
- 클라이언트
- 서버

## Git 커밋 및 브랜치 전략
- Git 커밋 전략
- 브랜치 전략

## Mobile First Approach
- Mobile First Approach란?
- Mobile First 디자인
- Mobile First 스타일링

## 서버사이드 렌더링
- SEO를 위한 고민
- Next.js

## 클라이언트 API 데이터 요청
- 클라이언트 캐싱 기능
- 간결한 interface
- react-fetching-library

## HTTP Adaptive Streaming
- MPEG-DASH란?
- shaka player로 동영상 재생

## 동영상 업로드 및 인코딩 파이프라인

## 서버리스 아키텍쳐

AWS Lambda를 활용하여 서버리스 아키텍쳐를 구축했습니다. 서버리스란 클라우드가 제공하는 FaaS의 일종인데, 특정 비즈니스 로직을 함수로 작성하여 특정 이벤트가 발생했을 때 함수를 호출하여 로직을 수행할 수 있는 서비스 입니다. HTTP 요청이 생성되면 함수가 실행되어 비즈니스 로직을 처리하고 종료되는 특징이 있습니다.

서버리스 아키텍쳐를 사용하면 비용을 대폭 줄일 수 있고, 인프라 관리나 보안에 대해 신경쓰지 않고 비즈니스 로직에 집중할 수 있습니다. 또, 일반적으로 대용량 트래픽에 대해 auto scaling과 같이 서버를 증설하는 테크닉을 사용하지만, 서버리스 아키텍쳐의 경우에는 요청이 발생할 때 함수를 호출하는 특성상 별도의 트래픽 처리를 할 필요가 없다는 장점이 있습니다.

### 클라이언트

Wedev 클라이언트 애플리케이션은 다음과 같은 아키텍쳐를 가집니다.

![](https://user-images.githubusercontent.com/17868599/70891944-8f6a1c80-202b-11ea-8f8b-eb7c4d565fdc.png)

사용자가 cloudfront를 가르키는 주소에 접근하면 cloudfront에서 설정된 lambda@edge를 호출하게 됩니다. lamdba@edge는 사용자와 가장 가까운 위치에서 lambda 코드를 호출하여 빠르게 연산을 처리할 수 있는 서비스 입니다.

여기서 사용자가 요청한 페이지가 서버사이드 렌더링 연산이 필요한 경우에는 람다 함수를 통해 ssr을 처리합니다. 이미지와 같은 static 파일은 람다 함수를 거치지 않고 s3에서 가져오게 됩니다.

### 서버

Wedev 서버 애플리케이션은 다음과 같은 아키텍쳐를 가집니다.

![](https://user-images.githubusercontent.com/17868599/70904095-e54abe80-2043-11ea-94a3-a1dd517a3e06.png)

먼저, 서버 로직을 수행하는 람다는 연결된 API Gateway를 통해 호출하게 됩니다. 이때, API Gateway 앞에 cloudfront를 놓고, cloudfront 주소에 연결된 wedev.tv 도메인을 통해 유저가 람다 애플리케이션을 호출할 수 있습니다.

람다 함수는, VPC내부에 구성된 private subnet 내부에 구성됩니다. 본 private subnet에는 리소스 저장을 위한 mysql과 인메모리 데이터 저장을 위한 redis가 함께 구성되어 있어서 람다가 각 데이터베이스에 접근할 수 있습니다. 

때떄로 람다 함수는 외부 3자 API에 접근해야하는 경우가 있습니다. Wedev 앱은 github의 3자 인증을 사용하고 있기 때문에 람다가 외부 API에 요청을 생성할 수 있어야 합니다. 이때, NAT 인스턴스를 생성하여 내부 네트워크 주소만을 가지고있는 람다에게 외부 네트워크 주소를 생성해 줌으로써 외부 API요청을 생성할 수 있게 매핑합니다.

## 모듈 기반의 서버 아키텍쳐
- 

## 인증 아키텍쳐 구성
- 사용자가 로그인 버튼을 클릭하면, GitHub 로그인 페이지가 나옵니다.
- 깃헙 로그인을 성공하게되면 콜백 URL로 요청을 보냅니다.
- 콜백 URL은 Auth Module입니다.
- Auth Module은 code라는 string값을 받습니다.
- Auth Module은 얻은 code로 Third Party Module에게 AccessToken을 달라고 요청합니다. 
- AccessToken을 달라고 요청받은 Third Party Module은 GitHub API Module에게 요청을합니다. 
- GitHub API Module은 GitHub API에게 Access Token을 요청합니다.
- Auth Module은 응답받은 Access Token을 토대로 GitHub API에게 User 정보를 달라고 요청합니다. 이때 요청과정은 Auth Module -> Third Party Module -> GitHub API Module -> GitHub API 입니다.
- 받은 user 정보가 우리 DB에 있는지 AuthService와 UserRepository를 통해 확인합니다.
- 