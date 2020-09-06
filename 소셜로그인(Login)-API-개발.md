NAVER
--- 
### 1. 네이버 로그인 인증 요청

✔ **요청**

| HTTP 메서드 | 요청 URL | 응답형식 | HTTP 결과 |
|:----------:|:----------:|:----------:|:----------:|
| GET/POST | https://nid.naver.com/oauth2.0/authorize | URL 리다이렉트 | [HTTP 302 Redirect](https://nsinc.tistory.com/168) |

✔ **요청 파라메터**

| 요청 변수명 | 타입 | 필수 여부 | 기본값 |
|:----------:|:----------:|:----------:|:----------:|
| response_type | String | Y | code |
| client_id | String | Y | - |
| state | String | Y | - |
| redirect_uri | String | Y | {REST API url 정보} |
| scope | String | N | - |

```
GET/POST 
https://nid.naver.com/oauth2.0/authorize?response_type=code&state=cd272c7f-50d6-4483-b1a3-9a937536a9d8&redirect_uri=http://localhost:9090/oauth/naver&client_id=XtF1W2Q5emLFga3N4wv0&oauth_os=&inapp_view=&locale=ko_KR&oauth_token=DfLaVWsB1QUNVeQJMq
```

### 2. 네이버 로그인 인증 리다이렉트

소셜 로그인 API를 사용하기 위해 직접 작성한 부분

✔ **요청**

| HTTP 메서드 | 요청 URL | 응답형식 | HTTP 결과 |
|:----------:|:----------:|:----------:|:----------:|
| GET | http://localhost:9090/oauth/naver | json | success: 200 |

✔ **요청 파라메터**

| 요청 변수명 | 타입 | 필수 여부 | 기본값 |
|:----------:|:----------:|:----------:|:----------:|
| code| String | Y | {code 값} |
| state | String | Y | {state 값} |

```
GET http://localhost:9090/oauth/naver?code=i1JdPz2H5abJBQB18e&state=616e13a8-c394-443f-aac9-9170d4d32dbc
```

**성공시 User, JwtToken을 반환**

| 변수명 | 타입 | 필수 여부 |
|:----------:|:----------:|:----------:|
| user | User | Y | 
| jwtToken | String | Y |

```json
{
    "user" : {
        "id":"~~~",
        "name":"~~~~",
        "email":"~~~~@gmail.com",
        "loginCount":1,
        "lastLoginAt":[2020,5,28,16,8,16,244915400],
        "createAt":[2020,5,28,16,8,9,696997000]
    },
    "jwtToken":"~~~암호화된 JWT 토큰~~~"
}
```

KAKAO
---
네이버와 비슷한 비지니스 로직 처리함.

### 1. 카카오 로그인 인증 요청
```
GET https://kauth.kakao.com/oauth/authorize?client_id={app_key}&redirect_uri={redirect_uri}&response_type=code
```

### 2. 카카오 로그인 인증 리다이렉트
```
GET http://localhost:9090/oauth/kakao?code={code}
```
**성공시 User, JwtToken을 반환**

| 변수명 | 타입 | 필수 여부 |
|:----------:|:----------:|:----------:|
| user | User | Y | 
| jwtToken | String | Y |

```json
{
    "user" : {
        "id":"~~~",
        "name":"~~~~",
        "email":"~~~~@gmail.com",
        "loginCount":1,
        "lastLoginAt":[2020,5,28,16,8,16,244915400],
        "createAt":[2020,5,28,16,8,9,696997000]
    },
    "jwtToken":"~~~암호화된 JWT 토큰~~~"
}
```