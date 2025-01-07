### 1. 무엇을 상속할까? `AbstractAuthenticationProcessingFilter`와 `UsernamePasswordAuthenticationFilter`

해당 템플릿의 요구사항은
폼 기반 인증이 아니고, username, password 외에 credential 이 추가될 수 있는 점, body에서 json 형식을 추출하는 로직 구현 등 더 세밀한 제어가 필요했기 때문에 추상클래스인 `AbstractAuthenticationProcessingFilter`를 상속하였습니다.

만약 폼 로그인 기반 인증을 수정/확장하고, 사용자 이름과 비밀번호 만을 기반으로 인증하면 되는 상황이라면 `UsernamePasswordAuthenticationFilter`를 상속하고 필요한 부분만 재정의하면 되기 때문에 더 간단하고 효율적입니다. 

```
➕ 폼 로그인으로 인증을 요청하면 데이터는 `application/x-www-form-urlencoded` 형식으로 인코딩되어 HTTP 요청의 본문에 담겨 전달됩니다.
UsesrnamePasswordAuthenticationFilter를 디버깅해보니 `org.apache.coyote.Request.coyoteRequest`의 메서드를 이용해 파라미터를 추출합니다.
```

그런데, 폼 로그인 기반도 아니고 새로운 인증 방식으로 구현하려 한다면 (username, password 외에 credential이 추가되어야 한다거나 요청 데이터를 추출하는 방식이 다르거나 등..) `AbstractAuthenticationProcessingFilter`를 상속하여 모든 동작을 커스터마이징하는 것이 낫습니다.


