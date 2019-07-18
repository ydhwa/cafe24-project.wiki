## 작성일
2019.07.15. ~ 2019.07.26.

## 목차

<br>

## 1. 개요
작업 계획을 세우고 조정하며 API 개발을 진행해본다.

- Swagger를 통한 API 목록 명세
- TDD 사용
- [프로젝트 애플리케이션 저장소](https://github.com/ydhwa/shoppingmall)

<br>

## 2. 작업 계획
### 고객(구매자) 측면
API | URI | 예상<br>일정 | 예상<br>시간 | 개발<br>일정 | 개발<br>시간 | 작업<br>결과서
--- | --- | --- | --- | --- | --- | ---
회원가입 | `POST /api/members` | 07.12.~<br>07.15. | 4H | 07.12.~<br>07.17. | 9H | [링크](#회원가입-api)
아이디<br>중복검사 | `GET /api/members/username/{username}` | 07.12.~<br>07.15. | 4H | 07.12.~<br>07.17. | 9H | [링크](#아이디-중복검사-api)
로그인 | `POST /api/members/login` | 07.12.~<br>07.15. | 4H | 07.12.~<br>07.17. | 9H | [링크](#로그인-api)
상품조회 | `GET /api/products/page/{pagenumber}` | 07.18. | 2H | 07. | H | [링크](#)
상품<br>상세조회 | `GET /api/products/{no}` | 07.18. | 2H | 07. | H | [링크](#)
회원<br>장바구니<br>생성| `POST /api/buckets/member/{memberno}` | 07. | H | 07. | H | [링크](#)
비회원<br>장바구니<br>생성| `POST /api/buckets/non-member/{identifier}` | 07. | H | 07. | H | [링크](#)
장바구니<br>담기| `POST /api/buckets/{no}/{itemno}` | 07. | H | 07. | H | [링크](#)
장바구니<br>목록조회 | `GET /api/buckets/{no}` | 07. | H | 07. | H | [링크](#)
장바구니<br>수량수정 | `PUT /api/buckets/{no}/{listno}` | 07. | H | 07. | H | [링크](#)
장바구니<br>상품삭제 | `DELETE /api/buckets/{no}/{listno}` | 07. | H | 07. | H | [링크](#)
배송지<br>목록<br>조회 | `GET /api/shipping-addresses/member/{memberno}` | 07. | H | 07. | H | [링크](#)
회원<br>주문등록 | `POST /api/orders/member/{memberno}` | 07. | H | 07. | H | [링크](#)
비회원<br>주문등록 | `POST /api/orders/non-member/{identifier}` | 07. | H | 07. | H | [링크](#)
주문에<br>상품추가 | `POST /api/orders/{no}/{itemno}` | 07. | H | 07. | H | [링크](#)
회원<br>주문목록<br>조회 | `GET /api/orders/member/{username}/page/{pagenumber}` | 07. | H | 07. | H | [링크](#)
주문<br>상세조회 | `GET /api/orders/{no}` | 07. | H | 07. | H | [링크](#)
특정<br>주문의<br>상품목록<br>조회 | `GET /api/orders/{no}/products` | 07. | H | 07. | H | [링크](#)
　　　　|　　　　　　　　　　　|　　　|　　　|　　　|　　　|　　　

### 관리자(판매자) 측면
API | URI | 예상<br>일정 | 예상<br>시간 | 개발<br>일정 | 개발<br>시간 | 작업<br>결과서
--- | --- | --- | --- | --- | --- | ---
상품등록 | `POST /api/admin/products` | 07. | H | 07. | H | [링크](#)
상품조회 | `GET /api/admin/products/page/{pagenumber}` | 07. | H | 07. | H | [링크](#)
상품<br>상세조회 | `GET /api/admin/products/{no}` | 07. | H | 07. | H | [링크](#)
상품수정 | `PUT /api/admin/products/{no}` | 07. | H | 07. | H | [링크](#)
상품삭제 | `DELETE /api/admin/products/{no}` | 07. | H | 07. | H | [링크](#)
옵션등록 | `POST /api/admin/options/product/{productno}` | 07. | H | 07. | H | [링크](#)
옵션명<br>조회 | `GET /api/admin/option-names/products/{productno}` | 07. | H | 07. | H | [링크](#)
옵션값<br>조회 | `GET /api/admin/option-values/option-name/{optionnameno}` | 07. | H | 07. | H | [링크](#)
옵션명<br>수정 | `PUT /api/admin/option-names/{no}` | 07. | H | 07. | H | [링크](#)
옵션값<br>수정 | `PUT /api/admin/option-values/{no}` | 07. | H | 07. | H | [링크](#)
옵션명<br>삭제 | `DELETE /api/admin/option-names/{no}` | 07. | H | 07. | H | [링크](#)
옵션값<br>삭제 | `DELETE /api/admin/option-values/{no}` | 07. | H | 07. | H | [링크](#)
옵션품목<br>생성 | `PUT /api/admin/option-items` | 07. | H | 07. | H | [링크](#)
상품의<br>옵션품목<br>조회 | `GET /api/admin/option-items/product/{productno}` | 07. | H | 07. | H | [링크](#)
옵션품목<br>조회 | `GET /api/admin/option-items/{no}` | 07. | H | 07. | H | [링크](#)
옵션품목<br>수정 | `PUT /api/admin/option-items/{no}` | 07. | H | 07. | H | [링크](#)
상품의<br>옵션품목<br>삭제 | `DELETE /api/admin/option-items/product/{productno}` | 07. | H | 07. | H | [링크](#)
옵션품목<br>삭제 | `DELETE /api/admin/option-items/{no}` | 07. | H | 07. | H | [링크](#)
회원목록<br>조회 | `GET /api/admin/members/page/{pagenumber}` | 07. | H | 07. | H | [링크](#)
회원<br>상세조회 | `GET /api/admin/members/{no} ` | 07. | H | 07. | H | [링크](#)
회원정보<br>수정 | `PUT /api/admin/members/{no}` | 07. | H | 07. | H | [링크](#)
회원삭제 | `DELETE /api/admin/members/{no}` | 07. | H | 07. | H | [링크](#)
주문목록<br>조회 | `GET /api/admin/orders/page/{pagenumber}` | 07. | H | 07. | H | [링크](#)
주문<br>상세조회 | `GET /api/admin/orders/{no}` | 07. | H | 07. | H | [링크](#)
주문수정 | `PUT /api/admin/orders/{no}` | 07. | H | 07. | H | [링크](#)
주문삭제 | `DELETE /api/admin/orders/{no}` | 07. | H | 07. | H | [링크](#)
주문품목<br>조회 | `GET /api/admin/product-items/order/{orderno}` | 07. | H | 07. | H | [링크](#)
　　　　|　　　　　　　　　　　　　　　　　　　　　　　　　|　　　|　　　|　　　|　　　|　　　

<br>

-----

## 3. API 작업 결과
### 회원가입 API
```
POST /api/member/join
```
- request
   - POST
   - params
      - memberVo: 회원가입을 시도할 사용자 정보 객체(아이디, 비밀번호, 이름, 생년월일, 집전화번호, 휴대폰번호, 이메일)

- response
   - 200: 성공
      - case 1. 회원가입 성공
         - true
      - case 2. 회원가입 실패(애매해서 테스트케이스에 넣지 않음)
         - false
   - 400: 실패(잘못된 응답)
      - case 1. 필수 입력 사항 입력하지 않음
         - Validation 지정 메시지
      - case 2. 정규식에 맞지 않는 데이터를 입력함
         - Validation 지정 메시지
      - case 3. 중복된 아이디로 회원가입을 시도함
         - 해당 상황에 대한 에러 메시지

- 실제 동작 코드

   **MemberController.java**
   ```java
	/**
	 * 회원가입
	 * 
	 * @param memberVo      회원가입 할 정보가 담겨 있는 회원 정보 객체
	 * @param bindingResult 유효성 검사 결과
	 * @return 회원가입 성공여부(true/false)
	 */
	@RequestMapping(value = "", method = RequestMethod.POST)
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
			Boolean result = memberService.join(memberVo);
			return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
		} catch(DuplicateKeyException exception) {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.failure("이미 존재하는 아이디로는 회원가입을 할 수 없습니다."));
		}
	}
   ```

   **MemberService.java**
   ```java
	/**
	 * 회원가입
	 * 
	 * @param memberVo 회원가입 할 고객의 회원 정보
	 * @return 회원가입 성공여부
	 */
	public Boolean join(MemberVo memberVo) {
		// 남은 데이터 등록(회원번호, 등록일은 데이터베이스 단에서 처리)
		memberVo.setStatus(MemberStatus.ENABLE);
		memberVo.setRole(MemberRole.USER);
		
		return memberDao.insert(memberVo);
	}
   ```

- Test case 코드
   ```java
	/**
	 * 회원가입 성공 - 회원 테이블에 정보를 넣는 것까지 성공
	 * 
	 * @throws Exception
	 */
	@Test
	public void testJoinSuccessInsertSuccess() throws Exception {
		MemberVo memberVo = new MemberVo();
		memberVo.setUsername("userB01");
		memberVo.setPassword("asdf1234!");
		memberVo.setName("회원B");
		memberVo.setBirthDate("1990-01-01");
		memberVo.setHomeNumber("333-333-3333");
		memberVo.setPhoneNumber("333-3333-3333");
		memberVo.setEmail("userB01@test.com");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")))
				.andExpect(jsonPath("$.data", is(true)));
	}
	/**
	 * 중복된 아이디로 회원가입을 시도하여 회원가입 실패
	 * 
	 * @throws Exception
	 */
	@Test
	public void testJoinSuccessInsertFailure() throws Exception {
		MemberVo memberVo = new MemberVo("userA01", "asdf1234!", "회원B", "1990-01-01", "333-333-3333", "333-3333-3333", "userB01@test.com");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isBadRequest()).andDo(print());
	}
	/**
	 * 필수 입력 사항을 입력하지 않아 회원가입 실패
	 * (validation)
	 * 
	 * @throws Exception
	 */
	@Test
	public void testJoinFailureBecauseMissingData() throws Exception {
		MemberVo memberVo = new MemberVo("userB01", "asdf1234!", null, "1990-01-01", "333-333-3333", "333-3333-3333", "userB01@test.com");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isBadRequest()).andDo(print());

	}
	/**
	 * 정규식에서 벗어나는 데이터로 인해 회원가입 실패
	 * (validation)
	 * 
	 * @throws Exception
	 */
	@Test
	public void testJoinFailureBecauseInvalidData() throws Exception {
		MemberVo memberVo = new MemberVo("userB01", "asdf1!", "회원B-1", "1990-01-01", null, "333-3333-3333", "userB01@test.com");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isBadRequest()).andDo(print());
	}
   ```

---

### 아이디 중복검사 API
```
POST /api/member/username/{username}
```
- request
   - GET
   - params
      - username: 중복 검사를 할 아이디(유저이름)

- response
   - 200: 성공
      - case1. 중복 아이디 존재
         - true
      - case2. 중복 아이디 없음
         - false
   - 400: 실패(잘못된 응답)
      - case1. 정규식에 맞지 않는 아이디 입력함
         - Validation 지정 메시지

- 실제 동작 코드

   **MemberController.java**
   ```java
	/**
	 * 유저네임(=아이디) 중복검사
	 * 
	 * @param username 중복검사 할 아이디
	 * @return 중복검사 결과 (false(unique) / true(duplicated))
	 */
	@RequestMapping(value = "/username/{username:[a-zA-Z0-9_]{4,12}}", method = RequestMethod.GET)
	public ResponseEntity<JSONResult> checkUsername(@PathVariable("username") String username) {
		Object result = memberService.checkUsernameDuplication(username);

		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
	}
   ```

   **MemberService.java**
   ```java
	/**
	 * 유저네임(아이디) 중복 체크
	 * 
	 * @param memberVo 아이디만 담겨 있는 회원 정보
	 * @return 중복 아이디 존재 여부(true/false)
	 */
	public Boolean checkUsernameDuplication(String username) {
		
		return memberDao.get(username) != null;
	}
   ```

- Test case 코드
   ```java
	/**
	 * 아이디 중복체크 - 중복되는 닉네임이 없음
	 * 
	 * @throws Exception
	 */
	@Test
	public void testCheckUsernameDuplicationSuccessWithNotDuplicatedUsername() throws Exception {
		String username = "userB02";

		ResultActions resultActions = mockMvc.perform(get("/api/member/username/{username}", username).accept(MediaType.APPLICATION_JSON));

		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")))
				.andExpect(jsonPath("$.data", is(false)));
	}
	/**
	 * 아이디 중복체크 - 중복되는 아이디가 있음
	 * 
	 * @throws Exception
	 */
	@Test
	public void testCheckUsernameDuplicationSuccessWithDuplicatedUsername() throws Exception {
		String username = "userA01";

		ResultActions resultActions = mockMvc.perform(get("/api/member/username/{username}", username).accept(MediaType.APPLICATION_JSON));
		
		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")))
		.andExpect(jsonPath("$.data", is(true)));
	}
	/**
	 * 적절하지 않은 형식의 아이디 입력으로 중복체크 실패
	 * (validation)
	 * 
	 * @throws Exception
	 */
	@Test
	public void testCheckUsernameDuplicationFailureBecauseInvalidData() throws Exception {
		String username = "use";

		ResultActions resultActions = mockMvc.perform(get("/api/member/username/{username}", username).accept(MediaType.APPLICATION_JSON));
		
		resultActions.andExpect(status().isNotFound()).andDo(print());
	}
   ```

---

### 로그인 API
```
POST /api/member/login
```
- request
   - POST
   - params
      - memberVo: 로그인을 시도할 수 있는 최소한의 정보(아이디, 비밀번호)가 담겨 있는 회원 정보 객체

- response
   - 200: 성공
      - case 1. 로그인 성공
         - memberVo: 로그인 한 회원의 기본 정보(회원번호, 아이디, 이름)만 담긴 회원 정보 객체
      - case 2. 로그인 실패
         - null
   - 400: 실패(잘못된 응답)
      - case 1. 아이디나 비밀번호(혹은 둘 다) 입력하지 않아 로그인 실패
         - Validation 지정 메시지
      - case 2. 정규식에 맞지 않는 아이디나 비밀번호 입력함
         - Validation 지정 메시지

- 실제 동작 코드

   **MemberController.java**
   ```java
	/**
	 * 로그인
	 * 
	 * @param memberVo      로그인 할 최소한의 정보가 담겨 있는 회원 정보 객체
	 * @param bindingResult 유효성 검사 결과
	 * @return 로그인에 성공한 회원의 정보
	 */
	@RequestMapping(value = "/login", method = RequestMethod.POST)
	public ResponseEntity<JSONResult> login(@RequestBody @Validated(MemberGroups.Login.class) MemberVo memberVo, BindingResult bindingResult) {
		// Validation check
		if (bindingResult.hasErrors()) {
			List<ObjectError> errorList = bindingResult.getAllErrors();
			for (ObjectError error : errorList) {
				return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.failure(error.getDefaultMessage()));
			}
		}

		MemberVo result = memberService.login(memberVo);

		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
	}
   ```

   **MemberService.java**
   ```java
	/**
	 * 로그인
	 * 
	 * @param memberVo username과 password 가 담겨 있는 회원 정보
	 * @return 로그인에 성공한 회원의 간략한 정보(번호, 아이디, 이름) 
	 */
	public MemberVo login(MemberVo memberVo) {
		
		return memberDao.get(memberVo);
	}
   ```

- Test case 코드
   ```java
	/**
	 * 로그인 성공 - 아이디와 비밀번호에 맞는 회원이 있음
	 * 
	 * @throws Exception
	 */
	@Test
	public void testLoginSuccessWithMatchingAccount() throws Exception {
		MemberVo memberVo = new MemberVo();
		memberVo.setUsername("userA01");
		memberVo.setPassword("asdf1234!");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")))
				.andExpect(jsonPath("$.data.username", is(memberVo.getUsername())));
	}
	/**
	 * 로그인 실패 - 아이디와 비밀번호에 맞는 회원이 없음
	 * 
	 * @throws Exception
	 */
	@Test
	public void testLoginSuccessWithNotMatchingAccount() throws Exception {
		MemberVo memberVo = new MemberVo();
		memberVo.setUsername("userA01");
		memberVo.setPassword("asdf1234@");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")))
				.andExpect(jsonPath("$.data").doesNotExist());
	}
	/**
	 * 아이디나 비밀번호를 입력하지 않아 로그인 실패
	 * (validation)
	 * 
	 * @throws Exception
	 */
	@Test
	public void testLoginFailureBecauseMissingData() throws Exception {
		MemberVo memberVo = new MemberVo();
		memberVo.setUsername("");
		memberVo.setPassword("asdf1234!");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isBadRequest()).andDo(print());
	}
	/**
	 * 적절하지 않은 데이터 입력으로 로그인 실패
	 * (validation)
	 * 
	 * @throws Exception
	 */
	@Test
	public void testLoginFailureBecauseInvalidData() throws Exception {
		MemberVo memberVo = new MemberVo();
		memberVo.setUsername("userA01");
		memberVo.setPassword("asdf");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isBadRequest()).andDo(print());
	}
   ```

---

<br>

## 4. 시행착오
### #1 테스트케이스를 어디에 작성해야 할까?
API를 우선 회원 쪽부터 만들어보자는 생각으로 회원의 기본 서비스(회원가입, 아이디 중복검사, 로그인)와 관련된 부분을 개발하기 시작했다. 2주차 말미부터 시작하였는데, TDD를 제대로 적용시켜 보는 것은 처음이라 테스트케이스를 만드는 부분에 대해 혼동이 있었다.

컨트롤러에서는 단순히 연결이 잘 되는지 테스트해보고, 서비스에서는 주 비즈니스 로직이 잘 되는지 확인을 하면 되는 것이라 생각하여 이에 따라 테스트 케이스를 만들어보니, 서비스 자체의 동작에 대해서는 테스트를 무난히 할 수 있었지만 사용자 시나리오대로 테스트를 진행하는 데에는 많은 어려움이 따랐다. 또한, Validation을 컨트롤러 단에서 체크해야 하는데, 컨트롤러에서 제대로 응답을 받는지만 테스트하다보니 유효성 검사를 서비스에서 해버리는 문제점도 발생했다.

이 때문에 기존 작성했던 테스트케이스를 전부 수정하였다. 어떤 데이터를 가지고 API를 요청하는 일련의 과정을 컨트롤러 테스트로 만들어 동작시키니 기존에 작성했던 시나리오를 보다 편하게 반영할 수 있게 되었다.

### #2 Validation
지금까지 배웠던 Validation을 그대로 적용시키려면, @Valid 어노테이션을 이용하여 데이터를 받아올 때 해당 양식에 맞는 DTO를 각각 생성해줘야 한다는 문제점이 발생하였다. 이를테면 로그인과 회원가입을 할 때이다. 그냥 @Valid를 사용할 경우, 해당 VO에 설정해두었던 Validation Check 어노테이션에 따라 전부 검사해버린다. 따라서, 로그인은 그저 아이디와 비밀번호의 유효성 검사만 필요함에도 다른 부분에서 유효성 검사가 걸려버리는 것이다.

이에 대해 나름대로 내린 해결책이 MemberLoginDto와 MemberJoinDto를 새로 생성하여 Validation을 적용하는 방법이었다. 지금 프로젝트는 작기 때문에 이런 방법이 오히려 깔끔하게 보일 수도 있겠지만, 이렇게 사용하는 것은 확장성을 생각했을 때 별로 좋은 접근법이 아닌 것 같았다. 파라미터로 객체를 받아올 때 지정해야 하는 이름이 전부 다른 것도 문제점 중 하나라고 생각하였다.

Custom Validator를 만드는 과정에서, Groups를 지정해주는 부분이 있음을 확인하고 Groups를 지정해주는 방법을 찾아봤다. VO(혹은 DTO)에서 Validator 어노테이션을 지정해줄 때 groups 파라미터로 미리 만들어 둔 인터페이스를 지정해주면, @Valid 대신 @Validated(그룹.class)를 지정하여 유효성 검사를 하면 상황에 맞게 유효성 검사를 할 수 있다.

### #3 Validation message
messages.properties를 작성하고 이에 맞는 메시지를 적용시키려는 시도를 해봤는데, 생각만큼 잘 적용되지 않았다. 내가 아는 방법은 설정 파일 내에 이름으로 접근하는 방법인데, 그 방법을 사용하면 안 되는 상황이었기 때문이다. 여러 고민을 해봤지만, 결국에는 properties 파일을 사용하지 않고 Validator 어노테이션 지정 시 messages 파라미터에 직접 메시지를 지정해주었다.
