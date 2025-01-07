## 구현 내용 설명
> `AuthenticationProvider`를 구현하였으며 `DaoAuthenticationProvider` 클래스, `AbstractUserDetailsAuthenticationProvider` 추상 클래스를 참고하였습니다.<br>
> [참고 문서](https://www.baeldung.com/spring-security-multiple-auth-providers)

1. 인증 처리 후 인증된 `Authentication` 객체를 반환하는 `authenticate()` 메서드 구현
- 사용자가 제공한 credentials (username, password)를 포함하는 `Authentication` 객체를 매개변수로 받습니다.

2. 인증 토큰을 인증할 수 있는 (support할 수 있는) Authentication 타입인지 확인하는 `supports()` 메서드 구현    ex) `UsernamePasswordAuthenticationToken.class`


---

### 1. 구현
### 2. 설정 방법
`SecurityConfig.java` :