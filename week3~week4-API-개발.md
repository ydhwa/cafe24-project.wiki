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
아이디<br>중복검사 | `POST /api/member/username/{username}` | 2019.07.12.~<br>2019.07.15. | 4H | 2019.07.12.~<br>2019.07.16. | 7H | [링크](#아이디-중복검사-api)
로그인 | `POST /api/member/login` | 2019.07.12.~<br>2019.07.15. | 4H | 2019.07.12.~<br>2019.07.16. | 7H | [링크](#로그인-api)

<br>

-----

## API 작업 결과
### 회원가입 API
```
POST /api/member/login
```
- request


- response
   - 200: 성공
      - case1. 로그인 성공
      - 로그인 실패: 
   - 400: 실패(잘못된 응답)
      - case1. 

- 실제 동작 코드
   ```java
   ```

- Test case 코드
   ```java
   ```

---
### 아이디 중복검사 API
```
POST /api/member/login
```
- request


- response
   - 200: 성공
      - case1. 로그인 성공
      - 로그인 실패: 
   - 400: 실패(잘못된 응답)
      - case1. 

- 실제 동작 코드
   ```java
   ```

- Test case 코드
   ```java
   ```

---

### 로그인 API
```
POST /api/member/login
```
- request


- response
   - 200: 성공
      - case1. 로그인 성공
      - 로그인 실패: 
   - 400: 실패(잘못된 응답)
      - case1. 

- 실제 동작 코드
   ```java
   ```

- Test case 코드
   ```java
   ```

---
