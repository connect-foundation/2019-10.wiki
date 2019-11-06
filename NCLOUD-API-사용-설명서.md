## NCLOUD API

### 준비하기

- 인증키 생성

  - `Access Key ID` , `Secret Key` 를 확인합니다.
  - 포털의 [마이페이지 > 계정관리 > 인증키 관리](https://www.ncloud.com/mypage/manage/auth) 메뉴에서 '신규 API 인증키 생성'을 통해서 `Access Key ID`, `Secret Key`를 생성합니다.
  - sub account의 경우, 콘솔의 [Sub Account > Sub Accounts > 서브 계정 상세](https://console.ncloud.com/iam/users) 메뉴에서 'API Key' 탭에서 생성한 `Access Key ID`, `Secret Key`를 사용할 수도 있습니다.

- API Key 생성
  - `API Key`를 확인합니다.
  - 콘솔의 [API Gateway > API Key](https://console.ncloud.com/apigw/apiKeys) 메뉴에서 'API Key 생성' 을 통해서 `API Key`를 생성합니다.

### AUTHPARAMS 생성하기

- API를 사용하기 위해선 인증정보가 필요합니다.
- 각 요청에 아래와 같은 내용을 요청메시지 헤더에 첨부하여야 인증을 할 수 있다.

| Header                   | Description                                                                                                                                                          |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| x-ncp-apigw-timestamp    | 1970년 1월 1일 00:00:00 협정 세계시(UTC)부터의 경과 시간을 밀리초(millisecond)로 나타낸 것이다. APIGW 서버와 시간차가 5분 이상 나는 경우 유효하지 않은 요청으로 간주 |
| x-ncp-apigw-api-key      | API Gateway에서 발급받은 키 (primary key 또는 secondary key)                                                                                                         |
| x-ncp-iam-access-key     | 포털 또는 sub account에서 발급받은 Access Key ID                                                                                                                     |
| x-ncp-apigw-signature-v2 | 위 예제의 Body를 Access Key Id와 맵핑되는 SecretKey로 암호화한 서명 HMAC 암호화 알고리즘은 HmacSHA256 사용                                                           |

```
curl -i -X GET \
   -H "x-ncp-apigw-timestamp:1505290625682" \
   -H "x-ncp-apigw-api-key:cstWXuw4wqp1EfuqDwZeMz5fh0epaTykRRRuy5Ra" \
   -H "x-ncp-iam-access-key:D78BB444D6D3C84CA38A" \
   -H "x-ncp-apigw-signature-v1:WTPItrmMIfLUk/UyUIyoQbA/z5hq9o3G8eQMolUzTEo=" \
 'https://ncloud.apigw.ntruss.com/petStore/v1/pets'
```

### x-ncp-apigw-signature-v2

요청에 맞게 StringToSign를 생성하고 SecretKey로 HmacSHA256 알고리즘으로 암호화한 후 Base64로 인코딩합니다. 이 값을 x-ncp-apigw-signature-v1로 사용합니다.

- JavaScript 예제 코드

```javascript
function makeSignature({ secretKey, method, url, timestamp, accessKey }) {
  const space = " ";
  const newLine = "\n";

  const hmac = CryptoJS.algo.HMAC.create(CryptoJS.algo.SHA256, secretKey);

  hmac.update(method); // "GET"
  hmac.update(space);
  hmac.update(url); // "/api/v2/jobs"
  hmac.update(newLine);
  hmac.update(timestamp); // Date.now().toString()
  hmac.update(newLine);
  hmac.update(accessKey);

  const hash = hmac.finalize();

  return hash.toString(CryptoJS.enc.Base64);
}
```

