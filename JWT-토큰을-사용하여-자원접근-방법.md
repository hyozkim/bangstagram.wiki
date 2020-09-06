JWT 토큰을 사용하여 자원 접근
--- 
Spring Security `WebSecurityConfigure.java`에 접근할 URL `permitAll` 하지 않고 자원 접근하는 방법입니다.

### Mock 테스트 코드 작성할 때

`@WithMockUser(roles = "USER")` 사용


### POSTMAN 에서 호출할 때

1. jwt 토큰을 발급 받기
    - 회원가입하여 사용자 생성

        ![포스트맨 - 회원가입API](https://user-images.githubusercontent.com/18114790/84110592-1ab6ee80-aa60-11ea-84af-1e93b8b4fb6b.JPG)


     - 로그인하여 JwtToken 값 받기

        ![포스트맨 - 로그인API](https://user-images.githubusercontent.com/18114790/84110590-18ed2b00-aa60-11ea-92aa-d15f250f1c15.JPG)

2. 자원 요청시 헤더에 담기

✔ **헤더**

| Header Key | Header Body |
|:----------:|:----------:|
| api_key | Bearer `발급받은 jwtToken` |

![포스트맨 - 자원접근(타임라인) API](https://user-images.githubusercontent.com/18114790/84110591-1a1e5800-aa60-11ea-85c2-c94cc9fc481a.JPG)


### REST API 에서 호출할 때
**Example.**
```java
public ResponseDto methodName(@RequestBody @Valid RequestDto requestDto,
           @AuthenticationPrincipal JwtAuthentication authentication) {
    log.info("id: {}, name: {}, email: {}", authentication.getId(), authentication.getName(), authentication.getEmail());
    // business logic
}
```
Spring Security 3.2 이상부터 `@AuthenticationPrincipal` 어노테이션을 사용하여 Authentication 값을 가져올 수 있습니다.

> 여기서 Authentication은 Header에 담긴 jwtToken을 복호화하여 SecurityContext에 담겨있는 Authentication(인증된 사용자 정보) 입니다.

> 물론 client 쪽에서도 jwtToken을 벗겨서 요청할 때 `id`, `name`, `email` 값을 parameter로 넘겨줄 수 있지만 그러면 굳이 jwtToken를 암호화하고 Header에 담는 이유가 없기 때문에 @AuthenticationPrincipal 사용할 것을 권장한다고 합니다.