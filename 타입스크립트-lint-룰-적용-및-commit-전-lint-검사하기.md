# 타입스크립트 lint 룰 적용 및 commit 전 lint 검사하기

## 1. lerna를 활용하여 모노레포에서 복수개의 프로젝트 관리하기

lerna 라이브러리를 통해 모노레포에서 복수개의 프로젝트를 관리할 수 있습니다. wedev 서비스의 경우에는 한개의 레포지터리에 클라이언트와 서버 프로젝트 두 가지가 공존합니다. 이 때, lerna 를 활용하면 복수의 프로젝트를 손쉽게 관리할 수 있습니다.

### 사용하기

먼저, 레포지터리의 root에서 npm 프로젝트를 생성합니다.

```
npm init
```

그 다음 lerna를 설치합니다.

```
npm install lerna -D
```

그리고 lerna 프로젝트를 생성합니다.

```
lerna init
```

다음과 같은 디렉토리 구조가 생성됩니다.

```
repo/
  packages/
  package.json
  lerna.json
```

### 프로젝트 구성하기

저희가 구성할 프로젝트 client와 server를 생성해야합니다. lerna로 관리되는 프로젝트는 생성된 `packages`디렉토리에 생성합니다. 

해당 디렉토리에 각각의 프로젝트를 작성합니다.

```
repo/
  packages/
    client/
      ...
      package.json
    server/
      ...
      package.json
  package.json
  lerna.json
```

## 2. 프로젝트에 tslint 규칙 작성하기

## 3. husky를 통해 커밋 전 작업 설정하기