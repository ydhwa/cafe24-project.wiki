# 시행착오
## 1. 테스트케이스를 어디에 작성해야 할까?
API를 우선 회원 쪽부터 만들어보자는 생각으로 회원의 기본 서비스(회원가입, 아이디 중복검사, 로그인)와 관련된 부분을 개발하기 시작했다. 2주차 말미부터 시작하였는데, TDD를 제대로 적용시켜 보는 것은 처음이라 테스트케이스를 만드는 부분에 대해 혼동이 있었다.

컨트롤러에서는 단순히 연결이 잘 되는지 테스트해보고, 서비스에서는 주 비즈니스 로직이 잘 되는지 확인을 하면 되는 것이라 생각하여 이에 따라 테스트 케이스를 만들어보니, 서비스 자체의 동작에 대해서는 테스트를 무난히 할 수 있었지만 사용자 시나리오대로 테스트를 진행하는 데에는 많은 어려움이 따랐다. 또한, Validation을 컨트롤러 단에서 체크해야 하는데, 컨트롤러에서 제대로 응답을 받는지만 테스트하다보니 유효성 검사를 서비스에서 해버리는 문제점도 발생했다.

이 때문에 기존 작성했던 테스트케이스를 전부 수정하였다. 어떤 데이터를 가지고 API를 요청하는 일련의 과정을 컨트롤러 테스트로 만들어 동작시키니 기존에 작성했던 시나리오를 보다 편하게 반영할 수 있게 되었다.

## 2. Validation
지금까지 배웠던 Validation을 그대로 적용시키려면, @Valid 어노테이션을 이용하여 데이터를 받아올 때 해당 양식에 맞는 DTO를 각각 생성해줘야 한다는 문제점이 발생하였다. 이를테면 로그인과 회원가입을 할 때이다. 그냥 @Valid를 사용할 경우, 해당 VO에 설정해두었던 Validation Check 어노테이션에 따라 전부 검사해버린다. 따라서, 로그인은 그저 아이디와 비밀번호의 유효성 검사만 필요함에도 다른 부분에서 유효성 검사가 걸려버리는 것이다.

이에 대해 나름대로 내린 해결책이 MemberLoginDto와 MemberJoinDto를 새로 생성하여 Validation을 적용하는 방법이었다. 지금 프로젝트는 작기 때문에 이런 방법이 오히려 깔끔하게 보일 수도 있겠지만, 이렇게 사용하는 것은 확장성을 생각했을 때 별로 좋은 접근법이 아닌 것 같았다. 파라미터로 객체를 받아올 때 지정해야 하는 이름이 전부 다른 것도 문제점 중 하나라고 생각하였다.

Custom Validator를 만드는 과정에서, Groups를 지정해주는 부분이 있음을 확인하고 Groups를 지정해주는 방법을 찾아봤다. VO(혹은 DTO)에서 Validator 어노테이션을 지정해줄 때 groups 파라미터로 미리 만들어 둔 인터페이스를 지정해주면, @Valid 대신 @Validated(그룹.class)를 지정하여 유효성 검사를 하면 상황에 맞게 유효성 검사를 할 수 있다.

Groups는 다음과 같이 지정해주었다.

```java
public interface MemberGroups {
	interface Join { }		// 회원가입 시
	interface Login { }		// 로그인 시
	interface Modify { }	// 회원정보 수정 시
}
```

미리 이렇게 Group을 정해두고, VO 클래스에서 유효성 검사를 적용하고 싶은 필드에 각각 지정해주면 된다. getter, setter, toString, 생성자는 생략하겠다.

```java
public class MemberVo {
	@NotNull(groups={MemberGroups.Modify.class}, message="회원번호는 필수적으로 포함되어야 합니다.")
	private Long no;				// 회원번호
	@NotBlank(groups={MemberGroups.Join.class, MemberGroups.Login.class}, message="아이디는 필수 입력 항목입니다.")
	@ValidUsername(groups={MemberGroups.Join.class, MemberGroups.Login.class})
	private String username;		// 아이디
	@NotBlank(groups={MemberGroups.Join.class, MemberGroups.Login.class, MemberGroups.Modify.class}, message="비밀번호는 필수 입력 항목입니다.")
	@ValidPassword(groups={MemberGroups.Join.class, MemberGroups.Login.class, MemberGroups.Modify.class})
	private String password;		// 비밀번호
	private String regDate;			// 가입일
	@NotBlank(groups={MemberGroups.Join.class, MemberGroups.Modify.class}, message="이름은 필수 입력 항목입니다.")
	private String name;			// 이름
	@NotBlank(groups={MemberGroups.Join.class, MemberGroups.Modify.class}, message="생년월일은 필수 입력 항목입니다.")
	private String birthDate;		// 생년월일
	private String homeNumber;		// 유선전화번호
	@NotBlank(groups={MemberGroups.Join.class, MemberGroups.Modify.class}, message="휴대전화번호는 필수 입력 항목입니다.")
	@ValidPhoneNumber(groups={MemberGroups.Join.class, MemberGroups.Modify.class})
	private String phoneNumber;		// 휴대전화번호
	@NotBlank(groups={MemberGroups.Join.class, MemberGroups.Modify.class}, message="이메일은 필수 입력 항목입니다.")
	@Email(groups={MemberGroups.Join.class, MemberGroups.Modify.class}, message="이메일 형식이 아닙니다.")
	private String email;			// 이메일
	private MemberStatus status;	// 계정상태
	private String delStatus;		// 삭제여부(Y/N)

  ...
}
```

이를 컨트롤러에 적용한 모습이다. 회원가입 시 거치는 컨트롤러 메소드인데, 여기에 `@RequestBody @Validate(MemberGroups.Join.class)`에 주목하자.

```java
@ApiOperation(value="회원가입")
@ApiImplicitParams({
  @ApiImplicitParam(name="memberVo", value="가입할 회원 정보", dataType="MemberVo")
})
@RequestMapping(value="", method=RequestMethod.POST)
public ResponseEntity<JSONResult> join(@RequestBody @Validated(MemberGroups.Join.class) MemberVo memberVo, BindingResult bindingResult) {
  // Validation check
  if (bindingResult.hasErrors()) {
    List<ObjectError> errorList = bindingResult.getAllErrors();
    for (ObjectError error : errorList) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.failure(error.getDefaultMessage()));
    }
  }

  // DuplicateKeyException
  try {
    Boolean registResult = memberService.join(memberVo);
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(registResult));
  } catch(DuplicateKeyException exception) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.failure("이미 존재하는 아이디로는 회원가입을 할 수 없습니다."));
  }
}
```

VO 클래스를 보면, 제공되는 Validation 어노테이션뿐만 아니라 직접 만든 어노테이션을 확인할 수 있을 것이다.

`@NotBlank`같은 Validation 어노테이션을 지정해주기 위해서는 직접 인터페이스와 이에 맞는 Validator를 작성해줘야 한다. 나는 아이디, 비밀번호, 휴대전화번호에 대해 Custom Validtor를 만들었는데, 그 중 비밀번호는 다음과 같이 작성하였다.

```java
@Constraint(validatedBy = PasswordPatternValidator.class)
@Retention(RUNTIME)
@Target(FIELD)
public @interface ValidPassword {
	String message() default "비밀번호는 8자 이상 20자 이하의 알파벳, 숫자, 특수문자를 조합하여 작성해야 합니다.";
	Class<?>[] groups() default {};
	Class<? extends Payload>[] payload() default {};
}
```

해당 어노테이션에서 사용하는 Validator 클래스는 다음과 같다.

```java
public class PasswordPatternValidator implements ConstraintValidator<ValidPassword, String> {
	private Pattern pattern = Pattern.compile("(?=.*[A-Za-z])(?=.*\\d)(?=.*[$@$!%*#?&])[A-Za-z\\d$@$!%*#?&]{8,20}");

	@Override
	public void initialize(ValidPassword constraintAnnotation) {
	}

	@Override
	public boolean isValid(String value, ConstraintValidatorContext context) {
		return value != null && value.length() > 0 && !"".contentEquals(value) && pattern.matcher(value).matches();
	}
}
```

이렇게 Custom Validator를 사용하면 좋은 점은, 필드에 Validation 어노테이션을 따로 붙이지 않아도 필요할 때 유효성 검사를 할 수 있다는 점이다. 다음은 아이디 중복검사를 할 때의 메소드인데, 여기서는 파라미터로 받은 아이디를 중복검사를 하기 전에 Validator를 통해 진행시킨 것을 확인할 수 있다.

```java
@ApiOperation(value="아이디 중복 검사")
@ApiImplicitParams({
  @ApiImplicitParam(name="username", value="중복검사할 아이디", dataType="string", paramType="query")
})
@RequestMapping(value="/duplicate", method=RequestMethod.GET)
public ResponseEntity<JSONResult> checkUsername(@RequestParam("username") String username) {
  // Validation check
  UsernamePatternValidator validator = new UsernamePatternValidator();
  if(!validator.isValid(username, null)) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.failure("적절한 형식의 데이터가 아닙니다."));
  }

  Boolean result = memberService.checkUsernameDuplication(username);

  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
}
```

## 3. Validation message
messages.properties를 작성하고 이에 맞는 메시지를 적용시키려는 시도를 해봤는데, 생각만큼 잘 적용되지 않았다. 내가 아는 방법은 설정 파일 내에 이름으로 접근하는 방법인데, 그 방법을 사용하면 안 되는 상황이었기 때문이다. 여러 고민을 해봤지만, 결국에는 properties 파일을 사용하지 않고 Validator 어노테이션 지정 시 messages 파라미터에 직접 메시지를 지정해주었다.

## 4. API의 접근 권한에 따른 URI 설정
예전에 API를 사용해봤을 때, 접근 권한에 대해(Sandbox, 또 하나는 기억이 나지 않는데 Sandbox보다 상위의 권한이였다.) 제공하는 정보가 달랐던 것이 떠올랐다. API를 작성하면서도, 대표적으로 상품에 대한 정보를 제공할 때 관리자가 확인할 수 있는 상품의 정보와 고객이 확인할 수 있는 상품의 정보는 달라야 했다. 이런 점 때문에 처음에는 액세스 토큰을 보고 권한을 조회해본 다음, 관리자 권한에 해당하면 더 많은 정보를, 아니면 한정된 정보를 제공하려고 했는데, 이 점에 대해 질문을 해보니 보통 어플리케이션 자체를 나눈다고 하며, 한 어플리케이션으로 구성한다면 URI를 다르게 한다고 한다.

어차피 똑같은 조회 기능인데 왜 URI를 다르게 할지 생각을 해봤는데, 컨트롤러를 탈 때 드는 비용 문제인 것 같았다. 또한, 이렇게 URI를 다르게 구성하는 것이 보안을 적용할 때에도 훨씬 편할 것 같다는 생각이 들었다.

그래서 [애초에 합쳐둔 상태로 구상했던 API의 URI](https://github.com/ydhwa/cafe24-project/wiki/week3~week5-2.-API-%EA%B0%9C%EB%B0%9C-%EA%B0%9C%EC%9A%94.md)를 다시 분리하기 시작했다. 관리자가 사용하는 API의 경우, `/api/admin`으로 시작하고, 고객이 사용하는 API는 `/api`로 시작하도록 분리하고, 이에 따라 컨트롤러와 테스트도 전부 분리하였다.

## 5. 자잘한 API를 여러 번 호출 vs 여러 기능을 하나의 API로 구성
상품 등록 API를 개발하던 중, 상품 하나를 등록하기 위해서는 같이 수반되어야 할 여러 기능이 있어 이들을 분리하여 각각의 API로 만들어야 할 지, 아니면 합친 후 하나의 API로 구성해야 할 지 고민하였다. 질문을 해보니, 이런 경우 수반되어야 하는 여러 기능을 하나의 API로 구성하는 것이 일반적이라고 한다. 그 이유는 성능과 보안, 편의성 때문인데, API를 여러 번 호출할 경우 기본적으로 성능과 편의성에 문제가 생기고, 기능 구현 과정에서도 다양한 예외 케이스가 나와 개발비용을 높인다고 한다.

## 6. Spring Rest Docs
초기 구상을 할 때 URI를 작성해보고, 구현하려는 기능을 적절하게 반영하는 URI를 작성하는 것이 생각보다 어렵다는 것을 알게 되었다. 이 때문에 구상을 해본 다음 날 곧장 어떤 식으로 작성하는 것이 좋을지 찾아보았다. [이 문서](https://meetup.toast.com/posts/92)를 참고하였고, 리소스명을 명시할 때 복수형으로 표현해야 한다는 점을 알게 되어 수정하였다.

URI를 설계할 때 Path Variable을 사용하는 것을 보고, 초기에 구상할 때는 대책없이 Path Variable만 사용하여 설계하려고 했다. 그러다보니 검색 등과 같은 부분에서 문제가 발생하였고, GET방식의 경우 query string으로 값을 넘길 수 있도록 설계하는 것이 좋다는 것을 깨닫게 되었다.

## 7. 여러 개의 RequestParam
한두 개의 RequestParameter는 직접 명시해도 괜찮을 것이다. 하지만 대표적으로 검색 기능을 구현하려고 할 경우, 검색 조건에 들어가야 하는 너무 많은 파라미터들이 발생한다. 이를 일일이 Controller 메소드에 지정해주려고 하니, 더 좋은 방법이 있을 것만 같았다.

[이 게시글](https://heavenly-appear.tistory.com/302)을 참고하여 여러 개의 RequestParam을 HashMap으로 받아 한 번에 처리하는 방법이 있다는 것을 알게 되어, 번거로운 작업을 할 필요가 없게 되었다. 다음은 적용한 부분의 코드이다.

```java
// swagger로는 테스트 할 수 없다.
@ApiOperation(value="상품 검색목록 조회", response=ProductSummaryDto.class)
@ApiImplicitParams({
  @ApiImplicitParam(name="paramMap", value="검색조건", dataType="string", paramType="query")
})
@RequestMapping(value = "", method = RequestMethod.GET)
public ResponseEntity<JSONResult> showProductsSearchResult(@RequestParam HashMap<String, String> paramMap) {
  if (paramMap == null || !paramMap.containsKey("offset") || !paramMap.containsKey("limit")) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.failure("상품 검색에 실패했습니다."));
  }

  List<ProductSummaryDto> productList = productService.searchProducts(paramMap);

  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(productList));
}
```

단점이 있다면 swagger로는 테스트를 해볼 수 없다는 점이다. 여러 파라미터를 받을 수 있게 하는 대신, paramMap에 값을 지정하여 테스트 할 수 있도록 명시된다. 또한, 이렇게 한 번에 Map으로 받을 경우, 이 URI로 어떤 파라미터를 query string으로 넘겨야 하는지 따로 명시해줘야 알아보기 쉽다.

## 8. Enum
```java
public class Enum {
	/**
	 * 고객 상태에 대한 enum 클래스
	 * ENABLE(활성)/DISABLE(비활성)
	 *
	 * @author YDH
	 *
	 */
	public enum MemberStatus {
		ENABLE,
		DISABLE;

		public String getValue() { return super.toString(); }
	}

	/**
	 * 고객 권한 역할에 대한 enum 클래스
	 * ROLE_USER(유저)/ROLE_ADMIN(관리자)
	 *
	 * @author YDH
	 *
	 */
	public enum AuthorityRole {
		ROLE_USER,
		ROLE_ADMIN;

		public String getValue() { return super.toString(); }
	}

	/**
	 * 주문 상태에 대한 enum 클래스
	 * CANCEL(취소)/EXCHANGE(교환)/RETURN(환불)/ORDER_COMPLETE(주문완료)/SHIPMENT_COMPLETE(배송완료)
	 *
	 * @author YDH
	 *
	 */
	public enum OrdersStatus {
		CANCEL,
		EXCHANGE,
		RETURN,
		ORDER_COMPLETE,
		SHIPMENT_COMPLETE;

		public String getValue() { return super.toString(); }
	}

	/**
	 * 상품 진열 상태에 대한 enum 클래스
	 * MAIN(메인진열)/EVENT(이벤트진열)/NONE(해당사항없음)
	 *
	 * @author YDH
	 *
	 */
	public enum ProductDisplayStatus {
		MAIN,
		EVENT,
		NONE;

		public String getValue() { return super.toString(); }
	}

	/**
	 * 상품 관리 상태에 대한 enum 클래스
	 * STOCK(재고에 따라 상품 판매 여부 결정)/NON_STOCK(재고에 상관 없이 판매)
	 *
	 * @author YDH
	 *
	 */
	public enum ProductManageStatus {
		STOCK,
		NON_STOCK;

		public String getValue() { return super.toString(); }
	}

	/**
	 * 상품 이미지 상태에 대한 enum 클래스
	 * MAIN(메인이미지)/SUB(서브이미지)
	 *
	 * @author YDH
	 *
	 */
	public enum ProductImageStatus {
		MAIN,
		SUB;

		public String getValue() { return super.toString(); }
	}
}
```

Enum 형식으로 지정해야 하는 여러 상태에 대해 데이터베이스 상에서는 새로운 타입을 생성하는 방식으로 해결하였다. 그리고 Java 코드에서는 Enum으로 표현하였는데, Enum으로 표현한 것을 Mybatis에서 string 타입으로 표현해야 할 필요가 생겨, getValue 메소드를 만들어 값을 표현할 수 있도록 하였다. 위의 코드는 Enum 클래스이고, 다음 코드는 Mabatis에서 enum타입을 문자열로 뽑아내어 데이터를 삽입하는 과정이다. (회원정보 삽입 부분) `${ status.value }` 부분을 보자.

```xml
<insert id="insert" parameterType="membervo">
  <![CDATA[
    insert
    into member(no, username, password, reg_date, name, birth_date, home_number, phone_number, email, status, del_status)
    values(
      nextval('seq_member_no'),
      '${ username }',
      encode(digest('${ password }', 'SHA512'), 'hex'),
      now(),
      encode(encrypt(convert_to('${ name }', 'utf-8'), 'key', 'AES'), 'hex'),
      encode(encrypt(convert_to('${ birthDate }', 'utf-8'), 'key', 'AES'), 'hex'),
  ]]>
  <if test="homeNumber != null">
    <![CDATA[
      encode(encrypt(convert_to('${ homeNumber }', 'utf-8'), 'key', 'AES'), 'hex'),
    ]]>
  </if>
  <![CDATA[
      encode(encrypt(convert_to('${ phoneNumber }', 'utf-8'), 'key', 'AES'), 'hex'),
      encode(encrypt(convert_to('${ email }', 'utf-8'), 'key', 'AES'), 'hex'),
      '${ status.value }',
      'N'
    );
  ]]>
</insert>
```
