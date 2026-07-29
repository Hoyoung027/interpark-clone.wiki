사용자 입력 파라미터의 1차 검증 책임은 Request DTO에 둔다. 컨트롤러와 서비스는 이미 검증된 요청 객체를 받는 것을 전제로 하고, 입력값 자체의 형식 오류나 조합 오류는 Bean Validation을 통해 `VALIDATION_ERROR`로 반환되도록 구현한다.

### Request DTO 책임

- 필수값 검증: `@NotNull`, `@NotBlank`
- 숫자 범위 검증: `@Min`, `@Max`, `@Positive`
- 요청 필드 간 조합 검증: `@AssertTrue` 또는 class-level validator
- API별 허용 enum 값 검증: 공용 enum 중 특정 API에서 일부 값만 허용하는 경우
- 기본값이 있는 optional query parameter의 정규화: `pageValue()`, `sizeValue()`, `fromValue()` 등

예를 들어 오픈 예정 목록 조회에서 `from == null`은 에러가 아니라 "기본 시작일을 사용한다"는 유효한 요청 상태다. 따라서 `@NotNull`로 막지 않고 DTO 내부에서 기본값을 계산한 뒤, 기본값이 반영된 값으로 날짜 조합을 검증한다.

```java
@AssertTrue(message = "유효하지 않은 기간입니다.")
@Schema(hidden = true)
public boolean isValidDateOrder() {
    return !toValue().isBefore(fromValue());
}

@AssertTrue(message = "조회 기간은 120일을 초과할 수 없습니다.")
@Schema(hidden = true)
public boolean isValidPeriod() {
    return ChronoUnit.DAYS.between(fromValue(), toValue()) <= LIMIT_DAYS;
}
```

`@AssertTrue` 메서드는 Swagger query parameter로 노출되지 않도록 `@Schema(hidden = true)`를 함께 붙인다. 검증 메서드 안에서는 예외를 던지지 말고 boolean만 반환한다.

### GET Query Parameter와 null

GET query parameter는 OpenAPI 3.0에서 기본적으로 optional이며, 필수 파라미터만 `required: true`로 명시한다. Path parameter는 URL 경로를 구성하므로 항상 필수다. 참고: [Swagger - Required and Optional Parameters](https://swagger.io/docs/specification/v3_0/describing-parameters/#required-and-optional-parameters)

이 프로젝트의 목록/검색 API query parameter는 대체로 "없으면 기본 동작"이라는 의미를 가진다. 따라서 `null`은 항상 잘못된 입력이 아니라 다음과 같은 유효 상태가 될 수 있다.

```java
LocalDate from; // null 허용: 기본 시작일 사용
Integer page;   // null 허용: 0페이지 사용
SortType sort;  // null 허용: 기본 정렬 사용
```

반대로 요청 body에 포함되는 필수 식별자나 생성/수정에 반드시 필요한 값은 이 규칙과 무관하게 `@NotNull`, `@NotBlank` 등으로 필수 여부를 명시한다.

### Service 책임

서비스 계층에서는 사용자 입력 자체의 형식 오류를 우선적으로 검증하지 않는다. 서비스는 다음처럼 도메인 처리 중 발생하는 문제를 다룬다.

- DB 조회 이후 대상 데이터가 존재하지 않는 경우
- DB 저장 또는 상태 변경 과정에서 도메인 정합성이 깨지는 경우
- 외부 시스템, 결제, 락, 트랜잭션 등 애플리케이션 처리 중 실패하는 경우
- 검증된 입력을 기반으로 비즈니스 흐름을 선택하고 실행하는 경우

즉, 사용자가 보낸 요청값의 유효성은 Request DTO에서 최대한 검증하고, 서비스 계층의 예외는 조회/저장/상태 변경 이후의 데이터 문제와 비즈니스 처리 실패에 집중한다.

