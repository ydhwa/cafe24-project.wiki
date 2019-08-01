# API 개발 - 카테고리
## 완성도: 60%
- 기획했던 기능들이 '동작하도록'은 구현함
- 관리자 API 보안 적용 하지 않음
- 유효성 검사 적용 하지 않음
- 쿼리 최적화 시키지 않음
- 상황에 맞는 다양한 에러 응답 코드를 반환시키지 않음
   - 전부 잘못된 요청(400)에 대해서만 반환시킴
- 테스트케이스 작성 미흡
- 특정 카테고리를 선택하면 그 카테고리의 최상위 카테고리까지 조회하는 기능을 추가하고 싶었는데 추가하지 못함

<br>

---
## 관리자 카테고리 API
![관리자 카테고리 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-admin-categories.PNG?raw=true)
### 카테고리 등록
<details>
<summary>내용 보기</summary>

```
POST /api/admin/categories
```

#### 예상일정
2019.07.16. ~ 2019.07.17. (3H)

#### 개발일정
2019.07.22. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**categoryVo**</center> |
| `body - CategoryVo`<br>등록할 카테고리의 정보를 담은 객체 |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 등록 성공<br>　　true<br>　**Case 2.** 등록 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환 |

</details>
<br>

### 카테고리 수정
<details>
<summary>내용 보기</summary>

```
PUT /api/admin/categories
```

#### 예상일정
2019.07.16. ~ 2019.07.17. (3H)

#### 개발일정
2019.07.22. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**categoryVo**</center> |
| `body - CategoryVo`<br>수정할 카테고리의 정보를 담은 객체 |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 수정 성공<br>　　true<br>　**Case 2.** 수정 실패<br>　　false |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 객체가 존재하지 않음<br>　　에러 반환<br>　**Case 2.** 수정하고자 하는 카테고리의 번호 정보를 함께 보내지 않음<br>　　에러와 함께 Validation 지정 메시지 반환 |

</details>
<br>

### 카테고리 삭제
<details>
<summary>내용 보기</summary>

```
DELETE /api/admin/categories/{no}
```

#### 예상일정
2019.07.16. ~ 2019.07.17. (3H)

#### 개발일정
2019.07.22. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>삭제할 카테고리의 카테고리 번호를 지정한다. |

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

## 카테고리 API
![카테고리 API](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-categories.PNG?raw=true)
### 카테고리 전부 조회
<details>
<summary>내용 보기</summary>

```
GET /api/categories
```

#### 예상일정
2019.07.17. ~ 2019.07.18. (2H)

#### 개발일정
2019.07.24. (2H)

#### [ 작업 결과서 ]
#### 요청


#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　카테고리들을 계층 관계에 맞춰 정렬한 리스트(`List<CategoryVo>`) 형태로 반환 |

</details>
<br>

### 최상위 카테고리 전부 조회
<details>
<summary>내용 보기</summary>

```
GET /api/categories/parents
```

#### 예상일정
2019.07.17. ~ 2019.07.18. (1H)

#### 개발일정
2019.07.24. (30m)

#### [ 작업 결과서 ]
#### 요청


#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　최상위 카테고리 리스트(`List<CategoryVo>`) 반환 |

</details>
<br>

### 하위 카테고리까지 포함하여 조회
<details>
<summary>내용 보기</summary>

```
GET /api/categories/{no}/children
```

#### 예상일정
2019.07.17. ~ 2019.07.18. (2H)

#### 개발일정
2019.07.24. (1H)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>하위 카테고리까지 조회할 카테고리의 카테고리 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　지정한 카테고리의 하위 카테고리를 모두 포함한 리스트(`List<CategoryVo>`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
<br>

### 카테고리 조회
<details>
<summary>내용 보기</summary>

```
GET /api/categories/{no}
```

#### 예상일정
2019.07.17. ~ 2019.07.18. (1H)

#### 개발일정
2019.07.24. (30m)

#### [ 작업 결과서 ]
#### 요청
| 필수 매개변수 |
| --- |
||
| <center>**no**</center> |
| `path - long`<br>상세조회할 카테고리의 카테고리 번호를 지정한다. |

#### 응답
| 응답 형태 |
| --- |
||
| <center>**200**</center> |
| `성공적인 응답`<br>　**Case 1.** 조회 성공<br>　　카테고리 번호에 해당하는 카테고리 정보(`CategoryVo`) 반환 |
| <center>**400**</center> |
| `잘못된 요청에 대한 응답`<br>　**Case 1.** 필수 매개변수 입력하지 않음<br>　　에러 반환<br>　**Case 2.** 필수 매개변수를 잘못된 타입으로 입력<br>　　에러 반환 |

</details>
