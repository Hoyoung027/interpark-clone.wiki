### 배경

JWT 기반 인증/인가를 구현할 때마다, 토큰의 유효성 문제를 상황별로 구분해서 응답에 반영하는 방법을 고민해왔다. 그동안은 대체로 `JwtAuthenticationFilter`에서 토큰을 검증하다 문제가 생기면 그 사유를 서버 측 로그로만 구분해서 남기고, 응답은 전부 `UNAUTHORIZED(401, "인증이 필요합니다.")` 하나로 뭉뚱그려 `AuthenticationEntryPoint`에 넘기는 식으로 간단히 구현하곤 했다.

이 방식은 "인증되지 않았다"는 사실 자체는 명확히 전달하지만, 토큰이 유효하지 않은 것인지 / 만료된 것인지 / 애초에 없는 것인지를 구분하지 못해 프론트엔드에서 에러 코드 기반으로 분기 처리(예: 만료된 경우에만 조용히 재발급을 시도하고, 그 외에는 재로그인으로 유도)하기가 어려웠다. 그래서 이번에는 "지원하지 않는 토큰 형식", "서명 오류"처럼 지나치게 세부적인 사유는 로그로만 남기되, 실무적으로 의미 있는 아래 세 가지 상황만큼은 응답에서도 구분되도록 만들고자 했다.

- 토큰이 없음 (`TOKEN_EMPTY`)
- 토큰이 만료됨 (`TOKEN_EXPIRED`)
- 토큰이 유효하지 않음 (`TOKEN_INVALID`)

아래는 그 결과로 만들어진 구조다. `JwtAuthenticationFilter`가 요청마다 `accessToken` 쿠키를 검증해 `SecurityContext`를 채우는데, 이 검증이 실패했을 때 그 사유가 어떻게 Spring Security의 예외 처리 훅(`AuthenticationEntryPoint`)까지 손실 없이 전달되는지를 정리한다.

### 전체 흐름

```mermaid
sequenceDiagram
    participant Client
    participant Filter as JwtAuthenticationFilter
    participant Provider as JwtTokenProvider
    participant Context as SecurityContextHolder
    participant EntryPoint as CustomAuthenticationEntryPoint

    Client->>Filter: HTTP 요청 (+ accessToken 쿠키)
    Filter->>Filter: shouldNotFilter() - PERMIT_ALL_PATHS 매칭?
    alt PERMIT_ALL_PATHS 매칭
        Filter-->>Client: 필터 자체를 스킵하고 그대로 통과
    else 필터 적용 대상
        Filter->>Provider: validateToken(accessToken)
        alt 토큰 유효
            Provider-->>Filter: OK
            Filter->>Context: setAuthentication(...)
            Filter->>Client: filterChain.doFilter() - 다음 단계로 진행
        else 토큰 무효 (만료 / 변조 / 형식오류 / 빈값)
            Provider-->>Filter: throw JwtAuthenticationException(errorCode)
            Filter->>Context: clearContext()
            Filter->>EntryPoint: commence(request, response, e)
            EntryPoint->>EntryPoint: e instanceof JwtAuthenticationException 확인, errorCode 추출
            EntryPoint-->>Client: 401 + {errorCode, message} JSON
        end
    end
```

### 핵심 구성요소

**1. `JwtAuthenticationException` — 실패 사유를 담아 다니는 커스텀 예외**

```java
// src/main/java/com/interpark_clone/global/exception/JwtAuthenticationException.java
public class JwtAuthenticationException extends AuthenticationException {
    private final GeneralErrorCode errorCode;

    public JwtAuthenticationException(GeneralErrorCode generalErrorCode) {
        super(generalErrorCode.getMessage());
        this.errorCode = generalErrorCode;
    }
}
```
Spring Security의 `AuthenticationException`을 상속하면서 실패 사유(`GeneralErrorCode`)를 함께 들고 다닌다. "인증에 실패했다"는 사실뿐 아니라 "왜 실패했는지"까지 예외 객체 하나로 전달하기 위한 타입이다.

**2. `JwtTokenProvider.validateToken` — 저수준 JWT 예외를 도메인 에러코드로 정규화**

```java
// src/main/java/com/interpark_clone/global/jwt/JwtTokenProvider.java (발췌)
public void validateToken(String token) {
    try {
        parseClaims(token);
    } catch (ExpiredJwtException e) {
        throw new JwtAuthenticationException(GeneralErrorCode.TOKEN_EXPIRED);
    } catch (MalformedJwtException | UnsupportedJwtException | SecurityException e) {
        throw new JwtAuthenticationException(GeneralErrorCode.TOKEN_INVALID);
    } catch (IllegalArgumentException e) {
        throw new JwtAuthenticationException(GeneralErrorCode.TOKEN_EMPTY);
    }
}
```
JJWT 라이브러리가 던지는 여러 저수준 예외를 여기서 `TOKEN_EXPIRED` / `TOKEN_INVALID` / `TOKEN_EMPTY` 중 하나로 정규화한다.

**3. `JwtAuthenticationFilter` — 검증 실패 시 체인을 진행하지 않고 즉시 EntryPoint로 위임**

```java
// src/main/java/com/interpark_clone/global/jwt/JwtAuthenticationFilter.java (발췌)
try {
    String accessToken = cookieUtil.getCookieValue(request, "accessToken");
    if (accessToken != null) {
        jwtTokenProvider.validateToken(accessToken);
        Authentication authentication = jwtTokenProvider.getAuthentication(accessToken);
        SecurityContextHolder.getContext().setAuthentication(authentication);
    }
    filterChain.doFilter(request, response);
} catch (JwtAuthenticationException e) {
    SecurityContextHolder.clearContext();
    authenticationEntryPoint.commence(request, response, e);
}
```
토큰이 무효하면 `filterChain.doFilter()`를 호출하지 않고 그 자리에서 바로 `CustomAuthenticationEntryPoint`를 호출해 응답을 확정짓는다.

**4. `CustomAuthenticationEntryPoint` — 에러코드를 꺼내 응답에 반영**

```java
// src/main/java/com/interpark_clone/global/security/CustomAuthenticationEntryPoint.java (발췌)
GeneralErrorCode errorCode = GeneralErrorCode.UNAUTHORIZED;
if (authException instanceof JwtAuthenticationException jwtException) {
    errorCode = jwtException.getErrorCode();
}
// ...
objectMapper.writeValue(response.getWriter(), Response.fail(errorCode));
```
`AuthenticationException`을 `JwtAuthenticationException`으로 다운캐스팅해 원래 실패 사유를 꺼낸다. 이 빈은 `SecurityConfig`에서 전역 `authenticationEntryPoint`로도 등록되어 있어(`exceptionHandling().authenticationEntryPoint(jwtAuthenticationEntryPoint)`), 필터가 직접 호출하는 경로와 인가 단계에서 `AuthenticationException`이 자연 발생하는 경로가 최종적으로 동일한 응답 포맷으로 수렴한다.

### 이 구조의 장점

- **에러 사유가 손실 없이 끝까지 전달됨**: JJWT의 저수준 예외 → `GeneralErrorCode` → `JwtAuthenticationException` → `CustomAuthenticationEntryPoint`로 이어지는 체인 내내 "왜 실패했는지"가 타입 안전하게 보존된다. 클라이언트는 `TOKEN_EXPIRED`/`TOKEN_INVALID`/`TOKEN_EMPTY`를 구분해서, 예를 들어 만료면 조용히 `/auth/reissue`를 시도하고 그 외에는 재로그인을 유도하는 식으로 분기할 수 있다.
- **응답 포맷의 일원화**: 필터가 직접 부르는 경로와 Spring Security 인가 단계에서 예외가 자연 발생하는 경로 모두 동일한 `CustomAuthenticationEntryPoint`로 수렴하므로, 코드베이스 전체에서 "인증 실패 응답"이 하나의 포맷으로 통일된다.
- **관심사 분리**: 토큰 파싱/검증(`JwtTokenProvider`), 실패 판단과 `SecurityContext` 관리(`JwtAuthenticationFilter`), 응답 포맷팅(`CustomAuthenticationEntryPoint`)이 분리되어 있어 각각 독립적으로 테스트·수정할 수 있다.

### 향후 과제: 선택적 인증(Optional Authentication) 미대응

`JwtAuthenticationFilter.shouldNotFilter()`는 `SecurityConfig.PERMIT_ALL_PATHS`에 매칭되는 경로에 대해 필터 자체를 건너뛴다.

```java
// src/main/java/com/interpark_clone/global/jwt/JwtAuthenticationFilter.java
@Override
protected boolean shouldNotFilter(HttpServletRequest request) {
    String path = request.getServletPath();
    return Arrays.stream(SecurityConfig.PERMIT_ALL_PATHS)
            .anyMatch(pattern -> PATH_MATCHER.match(pattern, path));
}
```

이 방식은 무효한 토큰 때문에 공개 API가 막히는 문제는 해결하지만, 다음 상황에는 대응이 안 된다.

> 유효한 토큰을 가진 로그인 사용자가 공개 엔드포인트(예: 상품 조회 API)에 접근해도 필터 자체가 실행되지 않으므로 `SecurityContext`가 항상 비어 있다. 즉 로그인 여부에 따라 다른 응답(찜한 상품 표시, 맞춤 추천 등)을 주고 싶어도 컨트롤러에서 로그인 사용자를 구분할 방법이 없다.

**원인**: `PERMIT_ALL_PATHS` 하나의 목록이 "필터를 태울지 말지"와 "인증 없이 접근을 허용할지"라는 서로 다른 두 결정을 동시에 내리고 있기 때문이다. 선택적 인증을 지원하려면 이 목록을 분리해야 한다.

- 필터 자체를 스킵할 경로 (`/swagger-ui/**`, `/health` 등 신원과 무관한 경로) → `shouldNotFilter`에서만 사용
- 인증은 필수가 아니지만(permitAll) 필터는 통과해야 하는 경로 (선택적 인증 대상 공개 API) → `authorizeHttpRequests().permitAll()`에만 등록하고 `shouldNotFilter`에서는 제외

이렇게 분리하면 선택적 인증 경로에서도 유효한 토큰이면 `SecurityContext`가 채워지고, 토큰이 없으면 익명으로 통과한다. 다만 토큰이 있는데 무효한 경우(만료/변조)는 지금처럼 `CustomAuthenticationEntryPoint`를 즉시 호출해 에러로 끊는 편이 일관적이다 — "선택적 인증"은 "토큰이 없어도 되는 것"이지 "무효한 토큰까지 허용하는 것"은 아니기 때문이다.

현재는 선택적 인증이 필요한 엔드포인트가 없어 구현하지 않았고, 실제로 필요해지는 시점에 위 방식으로 확장할 예정이다.
