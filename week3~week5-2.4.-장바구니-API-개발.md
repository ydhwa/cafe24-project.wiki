# API 개발 - 장바구니
## 완성도: 70%
- 기획했던 기능들이 '동작하도록'은 구현함
- 유효성 검사 미흡
- 쿼리 최적화 시키지 않음
- 상황에 맞는 다양한 에러 응답 코드를 반환시키지 않음
   - 전부 잘못된 요청(400)에 대해서만 반환시킴
- 테스트케이스 작성 미흡

<br>

---
## 장바구니 API
![장바구니 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-buckets.PNG?raw=true)
### 회원의 장바구니 조회
<details>
<summary>내용 보기</summary>

```
GET /api/buckets/members/{memberno}
```

#### 예상일정
2019.07.22. ~ 2019.07.24. (3H)

#### 개발일정
2019.07.29. ~ 2019.07.30. (2H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**memberno**</center> |
| `path - long`<br>조회할 회원 장바구니의 회원 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　회원 번호에 해당하는 장바구니 정보를 가공하여(`BucketItemDto`) 리스트로 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 비회원의 장바구니 조회
<details>
<summary>내용 보기</summary>

```
GET /api/buckets/non-members/{identifier}
```

#### 예상일정
2019.07.22. ~ 2019.07.24. (2H)

#### 개발일정
2019.07.29. ~ 2019.07.30. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**identifier**</center> |
| `path - string`<br>조회할 비회원 장바구니의 식별자를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　식별자에 해당하는 장바구니 정보를 가공하여(`BucketItemDto`) 리스트로 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환 |

</details>
<br>

### 장바구니 담기
<details>
<summary>내용 보기</summary>

```
POST /api/buckets
```

#### 예상일정
2019.07.22. ~ 2019.07.24. (4H)

#### 개발일정
2019.07.26. (4H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**bucketMap**</center> |
| `body - Map`<br>장바구니에 상품을 등록하기 위한 정보를 담은 객체<br><br>1. 회원번호(memberNo)<br>2. 장바구니 식별자(identifier)<br>3. 장바구니에 담길 상품 리스트(BucketItemVo) |

| 선택적 매개변수 |
| --- |
||
| <center>**존재할 경우 productMap에 포함되나, 없어도 괜찮은 정보는 다음과 같다.**</center> |
| *회원번호가 존재할 경우 식별자가 없어도 되고, 식별자가 존재할 경우 회원번호가 없어도 된다.*<br>4. 중복되는 품목을 담을 경우 수량을 합칠지 대체할지 여부(all) |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 담기 성공<br>　　true<br>　**Case 2.** 담기 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 객체 존재하지 않음<br>　　에러 반환 |

</details>
<br>

### 장바구니 수량 수정
<details>
<summary>내용 보기</summary>

```
PUT /api/buckets
```

#### 예상일정
2019.07.22. ~ 2019.07.24. (3H)

#### 개발일정
2019.07.26. (2H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**bucketItemVo**</center> |
| `body - BucketItemVo`<br>장바구니에 상품을 수정하기 위한 정보(식별 정보, 수량 정보, 품목 정보)를 담은 객체(BucketItemVo) |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 수정 성공<br>　　true<br>　**Case 2.** 수정 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 객체가 하나라도 존재하지 않음<br>　　에러 반환 |

</details>
<br>

### 장바구니 물품들 삭제
<details>
<summary>내용 보기</summary>

```
DELETE /api/buckets
```

#### 예상일정
2019.07.23. ~ 2019.07.25. (2H)

#### 개발일정
2019.07.27. ~ 2019.07.30. (3H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**bucketMap**</center> |
| `body - Map`<br>장바구니에 상품을 삭제하기 위한 정보(식별 정보, 품목 정보)를 담은 객체(BucketItemVo) 리스트 |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 삭제 성공<br>　　true<br>　**Case 2.** 삭제 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 존재하지 않음<br>　　에러 반환 |

</details>
