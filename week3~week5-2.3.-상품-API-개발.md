# API 개발 - 상품
## 완성도: 55%
- 기획했던 기능들이 '동작하도록'은 구현함
- 관리자 API 보안 적용 하지 않음
- 유효성 검사 적용 하지 않음
- 쿼리 최적화 시키지 않음
- 상황에 맞는 다양한 에러 응답 코드를 반환시키지 않음
   - 전부 잘못된 요청(400)에 대해서만 반환시킴
- 테스트케이스 작성 미흡

조회 기능은 관리자와 고객에서 각각 호출하는데, 이런 경우에는 관리자가 고객보다 더 많은 정보를 조회하거나 더 많은 조건에 대하여 검색할 수 있다.

<br>

---
## 관리자 상품 API
![관리자 상품 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-admin-products.PNG?raw=true)
### 상품 등록
<details>
<summary>내용 보기</summary>

```
POST /api/admin/products
```

#### 예상일정
2019.07.18. ~ 2019.07.22. (4H)

#### 개발일정
2019.07.25. (8H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**productMap**</center> |
| `body - Map`<br>등록할 상품의 정보를 담은 객체<br><br>1. 상품정보(ProductVo)<br>2. 옵션정보 리스트(ProductOptionVo)<br>3. 옵션 품목 리스트(ProductOptionItemVo) |

| 선택적 매개변수 |
| --- |
||
| <center>**존재할 경우 productMap에 포함되나, 없어도 괜찮은 정보는 다음과 같다.**</center> |
| 4. 카테고리 리스트(CategoryVo)<br>5. 상품 이미지 리스트(ProductImageVo) |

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

### 상품 검색목록 조회
<details>
<summary>내용 보기</summary>

```
GET /api/admin/products
```

#### 예상일정
2019.07.18. ~ 2019.07.22. (4H)

#### 개발일정
2019.07.28. ~ 2019.07.30. (7H)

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
| <center>**no**</center> |
| `query - long`<br>번호로 검색한다. |
| <center>**code**</center> |
| `query - string`<br>상품코드로 검색한다. |
| <center>**name**</center> |
| `query - string`<br>상품명으로 검색한다. |
| <center>**sellPrice**</center> |
| `query - integer`<br>판매가로 검색한다.<br>이 필터에 값을 넣으면, 값에 해당하는 금액 이상의 상품들을 검색한다. |
| <center>**regDate**</center> |
| `query - date`<br>가입일자로 검색한다.<br>이 필터에 값을 넣으면, 값에 해당하는 일자부터 등록된 상품들을 검색한다. |
| <center>**delStatus**</center> |
| `query - string`<br>삭제 여부로 검색한다. 즉, 삭제했던 물품들도 마음만 먹으면 검색할 수 있다.<br>[Y/N] |
| <center>**displayStatus**</center> |
| `query - string`<br>진열 상태로 검색한다.<br>[MAIN/EVENT/NONE] |
| <center>**availability**</center> |
| `query - boolean`<br>판매가능여부로 검색한다. |
| <center>**manageStatus**</center> |
| `query - string`<br>관리 상태로 검색한다.<br>[STOCK/NON_STOCK] |
| <center>**category**</center> |
| `query - string`<br>카테고리로 검색한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 검색 성공<br>　　검색 결과에 해당하는 상품 정보 리스트(`List<ProductSummaryDto>`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수에 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 상품 상세조회
<details>
<summary>내용 보기</summary>

```
GET /api/admin/products/{no}
```

#### 예상일정
2019.07.18. ~ 2019.07.22. (3H)

#### 개발일정
2019.07.28. ~ 2019.07.30. (4H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>상세조회할 상품의 상품 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　상품 번호에 해당하는 상품 정보를 가공하여(`ProductDetailsDto`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 상품 수정
<details>
<summary>내용 보기</summary>

```
PUT /api/admin/products
```

#### 예상일정
2019.07.19. ~ 2019.07.23. (3H)

#### 개발일정
2019.07.29. ~ 2019.07.30. (6H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**productMap**</center> |
| `body - Map`<br>수정할 상품의 정보를 담은 객체<br><br>1. 상품정보(ProductVo)<br>2. 옵션정보 리스트(ProductOptionVo)<br>3. 옵션 품목 리스트(ProductOptionItemVo) |

| 선택적 매개변수 |
| --- |
||
| <center>**존재할 경우 productMap에 포함되나, 없어도 괜찮은 정보는 다음과 같다.**</center> |
| 4. 카테고리 리스트(CategoryVo)<br>5. 상품 이미지 리스트(ProductImageVo) |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 수정 성공<br>　　true<br>　**Case 2.** 등록 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 상품 번호 존재하지 않음<br>　　에러 반환<br>　**Case 3.** 필수 객체 존재하지 않음<br>　　에러 반환 |

</details>
<br>

### 상품 삭제
<details>
<summary>내용 보기</summary>

```
DELETE /api/admin/products/{no}
```

#### 예상일정
2019.07.19. ~ 2019.07.23. (2H)

#### 개발일정
2019.07.30. (2H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>삭제할 상품의 상품 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 삭제 성공<br>　　true<br>　**Case 2.** 삭제 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>

<br><hr>

## 상품 API
![상품 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-products.PNG?raw=true)
### 상품 검색목록 조회
<details>
<summary>내용 보기</summary>

```
GET /api/products
```

#### 예상일정
2019.07.18. ~ 2019.07.22. (4H)

#### 개발일정
2019.07.30. (1H)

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
| <center>**no**</center> |
| `query - long`<br>번호로 검색한다. |
| <center>**name**</center> |
| `query - string`<br>상품명으로 검색한다. |
| <center>**displayStatus**</center> |
| `query - string`<br>진열 상태로 검색한다.<br>[MAIN/EVENT/NONE] |
| <center>**category**</center> |
| `query - string`<br>카테고리로 검색한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 검색 성공<br>　　검색 결과에 해당하는 상품 정보 리스트(`List<ProductVo>`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수에 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 상품 상세조회
<details>
<summary>내용 보기</summary>

```
GET /api/products/{no}
```

#### 예상일정
2019.07.18. ~ 2019.07.22. (3H)

#### 개발일정
2019.07.30. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>상세조회할 상품의 상품 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　상품 번호에 해당하는 상품 정보를 가공하여(`ProductDetailsDto`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>
