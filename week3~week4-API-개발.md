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

## 작업 계획
API | URI | 예상일정 | 예상소요시간 | 개발일정 | 개발시간 | 작업결과서
--- | --- | --- | --- | --- | --- | ---
회원가입 | `POST /api/member` | 2019.07.12.~<br>2019.07.15. | 4H | 2019.07.12.~<br>2019.07.16. | 7H | [링크](#회원가입-api)
아이디<br>중복검사 | `GET /api/member/username/{username}` | 2019.07.12.~<br>2019.07.15. | 4H | 2019.07.12.~<br>2019.07.16. | 7H | [링크](#아이디-중복검사-api)
로그인 | `POST /api/member/login` | 2019.07.12.~<br>2019.07.15. | 4H | 2019.07.12.~<br>2019.07.16. | 7H | [링크](#로그인-api)

<br>

-----

## API 작업 결과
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
         - memberVo: 회원가입에 성공한 회원의 아이디만 담긴 사용자 정보 객체
   - 400: 실패(잘못된 응답)
      - case 1. 필수 입력 사항 입력하지 않음
         - Validation 지정 메시지
      - case 2. 정규식에 맞지 않는 데이터를 입력함
         - Validation 지정 메시지

- 실제 동작 코드

   **MemberController.java**
   ```java
	/**
	 * 회원가입
	 * 
	 * @param memberVo      회원가입 할 정보가 담겨 있는 회원 정보 객체
	 * @param bindingResult 유효성 검사 결과
	 * @return 회원가입에 성공한 회원의 아이디만 담긴 정보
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

		Object result = memberService.join(memberVo);

		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
	}
   ```

- Test case 코드
   ```java
	/**
	 * 회원가입 성공
	 * 
	 * @throws Exception
	 */
	@Test
	public void testJoinSuccess() throws Exception {
		MemberVo memberVo = new MemberVo("user01", "asdf1234!", "유저1", "1996-09-18", "031-111-1111", "010-1111-1111", "test1@test1.com");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")))
				.andExpect(jsonPath("$.data.username", is(memberVo.getUsername())));
	}
	/**
	 * 필수 입력 사항을 입력하지 않아 회원가입 실패
	 * (validation)
	 * 
	 * @throws Exception
	 */
	@Test
	public void testJoinFailureBecauseMissingData() throws Exception {
		MemberVo memberVo = new MemberVo("user01", "asdf1234!", null, "1996-09-18", "031-111-1111", "010-1111-1111", "test1@test1.com");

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
		MemberVo memberVo = new MemberVo("user01", "1234asdf!", "이름", "1996-09-18", "", "010-1111-111", "test1@test1.com");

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

- Test case 코드
   ```java
	/**
	 * 아이디 중복체크 - 중복되는 닉네임이 없음
	 * 
	 * @throws Exception
	 */
	@Test
	public void testCheckUsernameDuplicationSuccessWithNotDuplicatedUsername() throws Exception {
		String username = "user02";

		ResultActions resultActions = mockMvc.perform(get("/api/member/username/{username}", username).accept(MediaType.APPLICATION_JSON));

		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")))
				.andExpect(jsonPath("$.data", is(false)));
	}
	/**
	 * 아이디 중복체크 - 중복되는 닉네임이 있음
	 * 
	 * @throws Exception
	 */
	@Test
	public void testCheckUsernameDuplicationSuccessWithDuplicatedUsername() throws Exception {
		String username = "user";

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
      - memberVo: 로그인을 시도할 수 있는 최소한의 정보(아이디, 비밀번호)가 담겨 있는 사용자 정보 객체

- response
   - 200: 성공
      - case 1. 로그인 성공
         - memberVo: 로그인 한 회원의 기본 정보(회원번호, 아이디, 이름)만 담긴 사용자 정보 객체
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

		Object result = memberService.login(memberVo);

		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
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
		memberVo.setUsername("user");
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
		memberVo.setUsername("testuser");
		memberVo.setPassword("asdf1234!");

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
		memberVo.setPassword("asdf1");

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
		memberVo.setUsername("user1");
		memberVo.setPassword("asdf1");

		ResultActions resultActions = mockMvc.perform(
				post("/api/member/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(memberVo)));

		resultActions.andExpect(status().isBadRequest()).andDo(print());
	}
   ```

---
