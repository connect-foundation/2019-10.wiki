## VOD Transcoder

[서비스 설명](https://www.ncloud.com/product/media/vodTranscoder)

[API 설명](https://apidocs.ncloud.com/ko/media/vod_transcoder/)

[Node.js HTTPS](https://nodejs.org/api/https.html)

[Example Source](https://github.com/Atercatus/ncloud-example)

[SWAGGER](https://vodtranscoder.apigw.ntruss.com/apigw/swagger-ui?productId=68t7ynk7rs&apiId=0wkol9llac&stageId=ppn5jlcb3p#/v2/post_jobs)


### 공통 설정

#### VOD Transcoder API URL

```
https://vodtranscoder.apigw.ntruss.com/api/v2
```

#### 요청 헤더

| 헤더 명                  | 설명                                                                                                                                                                                                     |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| x-ncp-apigw-timestamp    | 1970년 1월 1일 00:00:00 협정 세계시(UTC)부터의 경과 시간을 밀리초(Millisecond)로 나타내며 API Gateway 서버와 시간차가 5분 이상 나는 경우 유효하지 않은 요청으로 간주 `x-ncp-apigw-timestamp:{Timestamp}` |
| x-ncp-apigw-api-key      | API Gateway에서 발급받은 키 `x-ncp-apigw-api-key:{API Gateway API Key}`                                                                                                                                  |
| x-ncp-iam-access-key     | 네이버 클라우드 플랫폼 포털에서 발급받은 Access Key ID `x-ncp-iam-access-key:{Sub Account Access Key}`                                                                                                   |
| x-ncp-apigw-signature-v2 | Access Key ID 와 맵핑되는 Secret Key로 암호화한 서명 HMAC 암호화 알고리즘은 HmacSHA256 사용 `x-ncp-apigw-signature-v2:{API Gateway Signature}`                                                           |
| Content-Type             | Request body가 포함된 요청의 경우 Content type을 application/json 으로 요청 `Content-Type: application/json`                                                                                             |

#### 인증 헤더

VOD Transcoder API를 사용하기 위해서는 API Gateway 인증이 필요합니다.

상세한 API Gateway 인증 관련 가이드는 [NAVER CLOUD PLATFORM API](https://apidocs.ncloud.com/ko/common/ncpapi/) 참고 부탁드립니다.

#### HELPER 함수 작성

```javascript
const CryptoJS = require("crypto-js");

function makeOption({
  host,
  method,
  path,
  timestamp,
  apiKey,
  accessKey,
  secretKey
}) {
  const signature = makeSignature({
    secretKey,
    method,
    url: path,
    timestamp,
    accessKey
  });

  return {
    host,
    method,
    path,
    headers: {
      "Content-Type": "application/json",
      "x-ncp-apigw-timestamp": timestamp,
      "x-ncp-apigw-api-key": apiKey,
      "x-ncp-iam-access-key": accessKey,
      "x-ncp-apigw-signature-v2": signature
    }
  };
}

function makeSignature({ secretKey, method, url, timestamp, accessKey }) {
  const space = " ";
  const newLine = "\n";

  const hmac = CryptoJS.algo.HMAC.create(CryptoJS.algo.SHA256, secretKey);

  hmac.update(method);
  hmac.update(space);
  hmac.update(url);
  hmac.update(newLine);
  hmac.update(timestamp);
  hmac.update(newLine);
  hmac.update(accessKey);

  const hash = hmac.finalize();

  return hash.toString(CryptoJS.enc.Base64);
}

module.exports = {
  makeSignature,
  makeOption
};
```

### JOB 조회

#### 예제 코드

```javascript
require("dotenv").config();
const https = require("https");

const { makeOption } = require("../ncloud/helper");

const vodTranscoder = { host: "vodtranscoder.apigw.ntruss.com" };
const now = Date.now().toString();

const option = makeOption({
  host: vodTranscoder.host,
  method: "GET",
  path: "/api/v2/jobs",
  timestamp: now,
  apiKey: process.env.API_KEY_PRI,
  accessKey: process.env.ACCESS_KEY_ID,
  secretKey: process.env.SECRET_KEY
});

const req = https.request(option, res => {
  console.log(`STATUS: ${res.statusCode}`);
  console.log(`HEADERS: ${JSON.stringify(res.headers)}`);
  res.setEncoding("utf8");
  res.on("data", chunk => {
    console.log(`BODY: ${chunk}`);
  });
  res.on("end", () => {
    console.log("No more data in response.");
  });
});

req.on("error", e => {
  console.error(`problem with request: ${e.message}`);
});

// req.write();

req.end();
```

### JOB 작성

#### Notification URL

Job 생성시 Notification URL 을 등록해두면 Job 상태 변경(Progressing, Success, Failed)에 대한 콜백을 받을 수 있습니다.

선택 옵션이므로 반드시 설정할 필요는 없으며, 이벤트가 발생하면 아래와 같은 형태로 callback 이 발송됩니다. (HTTP POST 로 발송)

```json
{
  "jobId": "JOB_ID",
  "status": "FAILED|PROGRESSING|SUCCESS"
}
```

#### 예제 코드

```javascript
require("dotenv").config();
const https = require("https");

const { makeOption } = require("../ncloud/helper");

const vodTranscoder = { host: "vodtranscoder.apigw.ntruss.com" };
const now = Date.now().toString();

const fileName = "sample";
const ext = "png";
const body = JSON.stringify({
  jobName: "apitest3",
  storageType: "object", // object storage
  notificationUrl: "http://101.101.163.58:4040/test", // 완료 응답 받을 서버의 주소
  inputs: [
    {
      inputBucketName: process.env.BUCKET_NAME, // bucket의 이름
      inputFilePath: "/sample.mp4"
    }
  ],
  output: {
    outputBucketName: process.env.BUCKET_NAME,
    outputFilePath: "/dest",
    thumbnailOn: "false",
    // thumbnailBucketName: "api-guide",
    // thumbnailFilePath: "/vodtr/",
    // thumbnailFileFormat: "PNG",
    // thumbnailAccessControl: "PRIVATE",
    outputFiles: [
      {
        presetId: process.env.GENERIC_360P_16_9_ID, // presetID
        outputFileName: `${fileName}360`,
        accessControl: "private"
      },
      {
        presetId: process.env.GENERIC_480P_16_9_ID,
        outputFileName: `${fileName}480`,
        accessControl: "private"
      },
      {
        presetId: process.env.GENERIC_720P_ID,
        outputFileName: `${fileName}720`,
        accessControl: "private"
      },
      {
        presetId: process.env.GENERIC_1080_ID,
        outputFileName: `${fileName}1080`,
        accessControl: "private"
      }
    ]
  }
});

const option = makeOption({
  host: vodTranscoder.host,
  method: "POST",
  path: "/api/v2/jobs",
  timestamp: now,
  apiKey: process.env.API_KEY_PRI,
  accessKey: process.env.ACCESS_KEY_ID,
  secretKey: process.env.SECRET_KEY
});

const req = https.request(option, res => {
  console.log(`STATUS: ${res.statusCode}`);
  console.log(`HEADERS: ${JSON.stringify(res.headers)}`);
  res.setEncoding("utf8");
  res.on("data", chunk => {
    console.log(`BODY: ${chunk}`);
  });
  res.on("end", () => {
    console.log("No more data in response.");
  });
});

req.on("error", e => {
  console.error(`problem with request: ${e.message}`);
});

req.write(body);

req.end();
```
