# API 개발 - 주문
## 완성도: 55%
- 기획했던 기능들이 '동작하도록'은 구현함
- 관리자 API 보안 적용 하지 않음
- 유효성 검사 미흡
- 쿼리 최적화 시키지 않음
- 상황에 맞는 다양한 에러 응답 코드를 반환시키지 않음
   - 전부 잘못된 요청(400)에 대해서만 반환시킴
- 테스트케이스 작성 미흡
- 주소 정보는 엄연한 개인정보임에도 데이터베이스 단에서 암호화 작업 하지 않음(암호화 작업을 진행한 회원 API와 비교됨)

조회나 수정 등 관리자와 고객의 기능이 일치하는 경우가 있는데, 이런 경우에는 관리자가 고객보다 더 많은 정보를 조회하거나, 고객이 손댈 수 없는 정보까지 수정할 수 있다.

<br>

---
## 관리자 주문 API
![관리자 주문 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-admin-orders.PNG?raw=true)
### 주문 검색목록 조회
<details>
<summary>내용 보기</summary>

```
GET /api/admin/orders
```

#### 예상일정
2019.07.24. ~ 2019.07.26. (4H)

#### 개발일정
2019.07.28. ~ 2019.07.29. (5H)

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
| <center>**memberNo**</center> |
| `query - long`<br>회원번호로 검색한다. |
| <center>**code**</center> |
| `query - string`<br>주문코드로 검색한다. |
| <center>**date**</center> |
| `query - date`<br>주문일자로 검색한다.<br>이 필터에 값을 넣으면, 값에 해당하는 일자부터 등록된 주문들을 검색한다. |
| <center>**memo**</center> |
| `query - string`<br>메모 내용으로 검색한다. |
| <center>**ordererName**</center> |
| `query - string`<br>주문자명으로 검색한다. |
| <center>**ordererHomeNumber**</center> |
| `query - string`<br>주문자 집전화번호로 검색한다. |
| <center>**ordererPhoneNumber**</center> |
| `query - string`<br>주문자 휴대전화번호로 검색한다. |
| <center>**ordererEmail**</center> |
| `query - string`<br>주문자 이메일주소로 검색한다. |
| <center>**ordererPostalCode**</center> |
| `query - string`<br>주문자 배송지 우편번호로 검색한다. |
| <center>**ordererBaseAddress**</center> |
| `query - string`<br>주문자 배송지 기본주소로 검색한다. |
| <center>**ordererDetailAddress**</center> |
| `query - string`<br>주문자 배송지 상세주소로 검색한다. |
| <center>**receiverName**</center> |
| `query - string`<br>수령자명으로 검색한다. |
| <center>**receiverHomeNumber**</center> |
| `query - string`<br>수령자 집전화번호로 검색한다. |
| <center>**receiverPhoneNumber**</center> |
| `query - string`<br>수령자 휴대전화번호로 검색한다. |
| <center>**receiverPostalCode**</center> |
| `query - string`<br>수령자 배송지 우편번호로 검색한다. |
| <center>**receiverBaseAddress**</center> |
| `query - string`<br>수령자 배송지 기본주소로 검색한다. |
| <center>**receiverDetailAddress**</center> |
| `query - string`<br>수령자 배송지 상세주소로 검색한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 검색 성공<br>　　검색 결과에 해당하는 주문 정보 리스트(`List<OrdersSummaryDto>`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수에 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 주문 상세조회
<details>
<summary>내용 보기</summary>

```
GET /api/admin/orders/{no}
```

#### 예상일정
2019.07.24. ~ 2019.07.26. (3H)

#### 개발일정
2019.07.28. ~ 2019.07.29. (4H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>상세조회할 주문의 주문 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　주문 번호에 해당하는 주문 정보를 가공하여(`OrdersDetailsDto`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 주문 상태 수정
<details>
<summary>내용 보기</summary>

```
PUT /api/admin/orders
```

#### 예상일정
2019.07.24. ~ 2019.07.26. (3H)

#### 개발일정
2019.07.28. ~ 2019.07.29. (1H 30m)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**ordersVo**</center> |
| `body - OrdersVo`<br>수정할 주문 정보(주문 번호, 주문 상태)가 담겨있는 객체이다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 수정 성공<br>　　true<br>　**Case 2.** 수정 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 객체가 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수 객체에 주문 번호 값이 존재하지 않음<br>　　에러 반환 |

</details>

<br><hr>

## 주문 API
![주문 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-orders.PNG?raw=true)
### 주문 등록
<details>
<summary>내용 보기</summary>

```
POST /api/orders
```

#### 예상일정
2019.07.24. ~ 2019.07.26. (5H)

#### 개발일정
2019.07.24. ~ 2019.07.27. (8H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**ordersMap**</center> |
| `body - Map`<br>등록할 주문의 정보를 담은 객체<br><br>1. 주문정보(OrdersVo)<br>2. 구매할 품목 정보가 담긴 리스트(BucketItemVo) |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 등록 성공<br>　　true<br>　**Case 2.** 등록 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 객체 존재하지 않음<br>　　에러 반환 |

</details>
<br>

### 회원의 주문 내역 조회
<details>
<summary>내용 보기</summary>

```
GET /api/orders/members/{memberNo}
```

#### 예상일정
2019.07.24. ~ 2019.07.26. (3H)

#### 개발일정
2019.07.28. ~ 2019.07.29. (4H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**memberNo**</center> |
| `path - long`<br>주문 내역을 상세조회할 회원의 회원 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　회원 번호에 맞는 회원의 주문 정보를 가공하여(`OrdersDetailsDto`) 리스트로 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>


### 주문 상세 조회
<details>
<summary>내용 보기</summary>

```
POST /api/orders/{no}
```

> 원래대로라면 조회 기능이므로 GET 방식을 사용해야 하지만, 인증 관련된 부분을 고려하여 POST 방식으로 명시하였다. 인증과 열람을 동시에 처리하고자 한 것인데, 좋은 방법이 아닌 것 같다.

#### 예상일정
2019.07.24. ~ 2019.07.26. (3H)

#### 개발일정
2019.07.28. ~ 2019.07.29. (4H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>상세조회할 주문의 주문 번호를 지정한다. |
| <center>**ordersVo**</center> |
| `body - OrdersVo`<br>상세조회할 주문을 인증할 수단(회원 번호, 혹은 패스워드)을 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　인증 수단과 주문 번호에 맞는 주문 정보를 가공하여(`OrdersDetailsDto`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 주문 취소
<details>
<summary>내용 보기</summary>

```
PUT /api/orders/{no}
```

#### 예상일정
2019.07.24. ~ 2019.07.26. (2H)

#### 개발일정
2019.07.28. ~ 2019.07.29. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>취소할 주문의 주문 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 취소 상태로 수정 성공<br>　　true<br>　**Case 2.** 취소 상태로 수정 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
