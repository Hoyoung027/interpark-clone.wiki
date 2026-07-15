
JWT 인증 구조를 설계하면서 `CustomUserDetails`에는 어떤 값을 담아야 하는지, Access Token에는 어떤 Claim을 포함해야 하는지를 항상 고민했다. 
여태껏 대부분의 경우, `CustomUserDetails`에 Member 객체 자체를 담거나 Member의 다양한 정보를 넣어왔고 이로 인해 Security 필터의 동작과정에서 DB 조회가 항상 발생해왔다.
다만, 아래와 같은 질문이 항상 떠오르곤 했다.

> 허나 과연 이 조회가 유의미했는가?

> 조회를 통해 Security의 Authentication에 보관하는 정보를 비즈니스 로직에서 잘 활용해왔는가? 


Access Token에 `memberKey`(member 식별자), `role`만 담고 이를 기반으로 인증 객체를 만든다면 매 요청마다 DB를 조회하지 않아도 된다. 반면 `memberId`, `status`처럼 DB의 현재 상태에 의존하는 값을 항상 최신으로 보장하려면 인증 필터에서 회원을 다시 조회해야 한다.

#### DB 조회를 수행하는 방식

```java
String memberKey = jwtTokenProvider.getMemberKey(accessToken);

Member member = memberRepository.findByMemberKey(memberKey)
        .orElseThrow(() -> new BusinessException(MEMBER_NOT_FOUND));

CustomUserDetails userDetails = CustomUserDetails.builder()
        .memberId(member.getId())
        .memberKey(member.getMemberKey())
        .role(member.getRole())
        .status(member.getStatus())
        .build();
```

이 방식은 회원의 탈퇴, 정지, 권한 변경을 요청 시점에 즉시 반영할 수 있다. 반면 인증이 필요한 모든 요청마다 DB 조회가 발생하므로, 트래픽이 많아질수록 인증 필터가 DB 부하의 원인이 될 수 있다.

#### Token Claim만 사용하는 방식

```java
String memberKey = jwtTokenProvider.getMemberKey(accessToken);
Role role = jwtTokenProvider.getRole(accessToken);

CustomUserDetails userDetails = CustomUserDetails.builder()
        .memberKey(memberKey)
        .role(role)
        .build();
```

이 방식은 매 요청마다 DB를 조회하지 않아 인증 처리가 가볍고, JWT의 stateless 특성을 살릴 수 있다. 반면 이미 발급된 Access Token이 만료되기 전까지는 회원 상태나 권한 변경이 즉시 반영되지 않는다.

#### 현재 판단

현재 서비스에서는 예약, 결제, 취소 등 민감한 기능에서 예약자와 회원 상태를 서비스 로직에서 충분히 검증할 수 있다고 판단했다. 또한 Access Token 만료 이전에 유저의 권한 변경이나 상태 변경을 즉시 전파해야 하는 요구가 아직 크지 않다.

따라서 인증 필터에서는 우선 Token Claim 기반으로 `memberKey`, `role`을 사용해 인증 객체를 구성하고, 매 요청마다 회원 DB를 조회하지 않는 방향을 기본으로 한다.

다만 탈퇴/정지 회원을 즉시 차단해야 하는 요구가 생길 수 있으므로, 이후 민감 API에는 `@PreAuthorize`와 별도 Checker Bean을 조합해 필요한 시점에만 DB 조회를 수행하는 방식을 추가할 계획이다.

```java
@PreAuthorize("hasRole('USER') and @memberSecurityChecker.isActive(authentication)")
public void reserve() {
    // 예약 처리
}
```

이렇게 하면 일반 인증 요청은 가볍게 유지하면서, 예매/결제/취소처럼 회원 상태 검증이 중요한 유스케이스에는 선택적으로 강한 검증을 적용할 수 있다.
