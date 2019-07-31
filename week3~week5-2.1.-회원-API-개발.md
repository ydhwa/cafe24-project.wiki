# API 개발 - 회원
## 완성도: 68%
- 기획했던 기능들이 '동작하도록'은 구현함
- 관리자 API 보안 적용 하지 않음
- 유효성 검사 미흡
- 쿼리 최적화 시키지 않음
- 상황에 맞는 다양한 에러 응답 코드를 반환시키지 않음
   - 전부 잘못된 요청(400)에 대해서만 반환시킴
- 회원가입, 로그인, 아이디 중복체크 기능을 제외하고 테스트케이스 작성 미흡
- 삭제 동작 시 회원 정보를 온전히 삭제하지 않고(쓰레기값을 넣는 등의 작업) 삭제 상태만 활성화 시켜둠

조회나 수정 등 관리자와 고객의 기능이 일치하는 경우가 있는데, 이런 경우에는 관리자가 고객보다 더 많은 정보를 조회하거나, 고객이 손댈 수 없는 정보까지 수정할 수 있다.

<br>

---
## 관리자 회원 API
![관리자 회원 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-admin-members.PNG?raw=true)

### 회원 검색목록 조회
<details>
<summary>내용 보기</summary>

```
GET /api/admin/members
```

#### 예상일정
2019.07.24. ~ 2019.07.25. (3H)

#### 개발일정
2019.07.29. (2H)

#### [ 작업 결과서 ]
#### 요청
> 모든 인자들은 기본적으로 string 타입으로 받아지나, 타입 string이 아니라 다른 타입으로 굳이 명시하는 이유는 각 매개변수 별로 변환되어야 하는 타입이 다르기 때문이다.

| 필수 매개변수 |
| --- |
||
| <center>**offset**</center> |
| `query - integer`<br>몇 번째 row부터 출력할 지 지정한다.<br>페이지네이션 및 한 번에 많은 정보를 가져오게 하는 것을 방지하기 위해 필수로 지정하게 하였다. |
| <center>**limit**</center> |
| `query - integer`<br>출력할 행의 수를 지정한다.<br>페이지네이션 및 한 번에 많은 정보를 가져오게 하는 것을 방지하기 위해 필수로 지정하게 하였다. |

| 선택적 매개변수 |
| --- |
||
| <center>**username**</center> |
| `query - string`<br>아이디로 검색한다. |
| <center>**regDate**</center> |
| `query - date`<br>가입일자로 검색한다.<br>이 필터에 값을 넣으면, 값에 해당하는 일자부터 가입한 회원들을 검색한다. |
| <center>**name**</center> |
| `query - string`<br>이름으로 검색한다. |
| <center>**birthDate**</center> |
| `query - date`<br>생년월일로 검색한다. |
| <center>**homeNumber**</center> |
| `query - string`<br>집전화번호(NN-NNN-NNNN or NNN-NNN-NNNN)로 검색한다. |
| <center>**phoneNumber**</center> |
| `query - string`<br>휴대전화번호(NNN-NNNN-NNNN)로 검색한다. |
| <center>**email**</center> |
| `query - string`<br>이메일로 검색한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 검색 성공<br>　　검색 결과에 해당하는 회원 정보 리스트(`List<MemberVo>`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수에 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 회원 상세조회
<details>
<summary>내용 보기</summary>

```
GET /api/admin/members/{no}
```

#### 예상일정
2019.07.24. ~ 2019.07.25. (2H)

#### 개발일정
2019.07.29. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>상세조회할 회원의 회원 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　회원 번호에 해당하는 회원 정보(`MemberVo`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 회원 수정
<details>
<summary>내용 보기</summary>

```
PUT /api/admin/members
```

#### 예상일정
2019.07.24. ~ 2019.07.25. (3H)

#### 개발일정
2019.07.29. (1H 30m)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**memberVo**</center> |
| `body - MemberVo`<br>수정할 회원 정보가 담겨있는 객체이다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 수정 성공<br>　　true<br>　**Case 2.** 수정 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 객체가 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수 객체에 회원 번호 값이 존재하지 않음<br>　　에러 반환 |

</details>

<br><hr><br>

## 회원 API
![회원 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-members.PNG?raw=true)
### 회원 상세조회
<details>
<summary>내용 보기</summary>

```
GET /api/members/{no}
```

#### 예상일정
2019.07.24. ~ 2019.07.25. (1H 30m)

#### 개발일정
2019.07.29. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>상세조회할 회원의 회원 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　회원 번호에 해당하는 회원 정보(`MemberVo`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 아이디 중복 검사
<details>
<summary>내용 보기</summary>

```
GET /api/members/duplicate
```

#### 예상일정
2019.07.12. ~ 2019.07.15. (4H)

#### 개발일정
2019.07.15. ~ 2019.07.21. (7H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**username**</center> |
| `query - string`<br>중복체크할 아이디를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 중복 아이디 존재<br>　　true<br>　**Case 1.** 중복 아이디 없음<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 정규식에 맞지 않는 아이디 입력함<br>　　에러와 함께 Validation 지정 메시지 반환 |

</details>
<br>

### 회원가입
<details>
<summary>내용 보기</summary>

```
POST /api/members
```

#### 예상일정
2019.07.12. ~ 2019.07.16. (4H)

#### 개발일정
2019.07.15. ~ 2019.07.21. (9H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**memberVo**</center> |
| `body - MemberVo`<br>등록할 회원 정보가 담겨있는 객체이다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 회원가입 성공<br>　　true<br>　**Case 2.** 회원가입 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 객체가 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 입력 사항 입력하지 않음<br>　　에러와 함께 Validation 지정 메시지 반환<br>　**Case 3.** 정규식에 맞지 않는 데이터를 입력함<br>　　에러와 함께 Validation 지정 메시지 반환<br>　**Case 4.** 중복된 아이디로 회원가입을 시도함<br>　　에러와 함께 해당 상황에 대한 에러 메시지 반환 |

</details>
<br>

### 로그인
<details>
<summary>내용 보기</summary>

```
POST /api/members/login
```

> 조회하는 기능은 보통 GET 방식을 사용해야 하지만, 보안 상 문제 때문에 POST 방식으로 개발하였다.

#### 예상일정
2019.07.12. ~ 2019.07.16. (4H)

#### 개발일정
2019.07.16. ~ 2019.07.21. (8H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**memberVo**</center> |
| `body - MemberVo`<br>로그인에 필요한 정보가 담겨 있는 회원 객체이다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 로그인 성공<br>　　로그인 한 회원의 정보가 담긴 회원 정보 객체(`MemberVo`) 반환<br>　**Case 2.** 로그인 실패<br>　　null |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 입력사항(아이디나 비밀번호, 혹은 둘 다) 입력하지 않음<br>　　에러와 함께 Validation 지정 메시지 반환<br>　**Case 2.** 정규식에 맞지 않는 아이디나 비밀번호 입력함<br>　　에러와 함께 Validation 지정 메시지 반환 |

</details>
<br>

### 회원 정보 수정
<details>
<summary>내용 보기</summary>

```
PUT /api/members
```

#### 예상일정
2019.07.18. ~ 2019.07.21. (3H)

#### 개발일정
2019.07.29. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**memberVo**</center> |
| `body - MemberVo`<br>수정할 회원 정보가 담겨있는 객체이다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 수정 성공<br>　　true<br>　**Case 2.** 수정 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 객체가 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 입력 사항을 비워둠<br>　　에러와 함께 Validation 지정 메시지 반환<br>　**Case 3.** 정규식에 맞지 않는 데이터를 입력함<br>　　에러와 함께 Validation 지정 메시지 반환 |

</details>
<br>

### 회원 정보 삭제
<details>
<summary>내용 보기</summary>

```
DELETE /api/members/{no}
```

#### 예상일정
2019.07.18. ~ 2019.07.21. (3H)

#### 개발일정
2019.07.29. (30m)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>삭제할 회원의 회원 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 삭제 성공<br>　　true<br>　**Case 2.** 삭제 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
