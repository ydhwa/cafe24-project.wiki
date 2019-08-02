# API 개발 개요

![API 개요](https://github.com/ydhwa/cafe24-project/blob/master/week3-5/swagger-summary.PNG?raw=true)

> 배송지와 관련된 기능은 가급적 구현하고 싶었지만, 여건이 충분치 않아 과감하게 제외했다.

## 초기 기능 구상
> ★: access token에 따라 제공되는 정보를 다르게 만들 예정<br>
> ☆: 관리자 권한에서만 작동해야 할 것

### 회원
API | URI
--- | ---
회원가입 | `POST /members`
아이디<br>중복검사 | `GET /members/duplicate?username={username}`
로그인 | `POST /members/login`
수정<br>(★) | `PUT /members`
삭제<br>(★) | `DELETE /members/{no}`
검색결과<br>조회(☆) | `GET /members?field={field}&keyword={keyword}&offset={offset}&limit={limit}`
상세<br>조회(★) | `GET /members/{no}`
배송지<br>목록<br>조회 | `GET /shipping-addresses/members/{memberno}`
배송지<br>조회 | `GET /shipping-addresses/{no}`

### 카테고리
API | URI
--- | ---
추가(☆) | `POST /categories`
전부<br>조회 | `GET /categories`
최상위<br>카테고리<br>조회 | `GET /categories/parents`
하위<br>카테고리<br>포함한<br>조회 | `GET /categories/{no}/children`
특정<br>카테고리<br>조회 | `GET /categories/{no}`
수정(☆) | `PUT /categories`
삭제(☆) | `DELETE /categories/{no}`

### 상품
API | URI
--- | ---
추가(☆) | `POST /products`
검색결과<br>조회(★) | `GET /products?field={field}&keyword={keyword}&offset={offset}&limit={limit}`
상세<br>조회(★) | `GET /products/{no}`
수정(☆) | `PUT /products`
삭제(☆) | `DELETE /products/{no}`

### 장바구니
API | URI
--- | ---
추가 | `POST /buckets`
조회<br>(회원) | `GET /buckets/members/{memberno}`
조회<br>(비회원) | `GET /buckets/non-members/{identifier}`
수량수정 | `PUT /buckets`
삭제 | `DELETE /buckets/{no}`

### 주문
API | URI
--- | ---
추가 | `POST /orders`
검색결과<br>조회(☆) | `GET /orders?field={field}&keyword={keyword}&offset={offset}&limit={limit}`
상세조회 | `GET /orders/{no}`
수정(☆) | `PUT /orders`
삭제(☆) | `DELETE /orders/{no}`

<br>

## 총평 및 소감문
[EXERD 항목](https://github.com/ydhwa/cafe24-project/wiki/week3~week5-1.-EXERD,-%EC%9C%A0%EC%8A%A4%EC%BC%80%EC%9D%B4%EC%8A%A4.md)에 적어놨듯이 개발 중 데이터베이스 변경이 굉장히 잦았다. 따라서, 전체적으로 원래 계획했던 일정보다 상당히 미뤄지게 되었고, 개발을 마쳤다고 명시해놓은 이후에 다시 수정하는 경우도 있었다. 이런 작업으로 인해 정확한 개발시간을 측정할 수 없었음을 미리 밝힌다.

개발하면서 어려웠던 점은, 어디까지 클라이언트를 고려하며 API를 작성해야 하는가에 대한 부분이었다. 너무 깊게 생각하자니 프론트엔드까지 고려하게 되었고, 아예 분리하여 생각하자니 너무 많은 기능을 프론트엔드 맡겨버리는 문제점이 발생하였다.

또한, 익숙하지 않은 서비스에 대한 미흡한 유스케이스 작성도 발목을 잡았다. 이전에 작성했던 유스케이스를 토대로 API를 구상하였는데, 쇼핑몰을 제대로 이용해본 적 없는 상태에서 작성한 미흡한 유스케이스를 통해 API를 구상하는 과정에서 많은 시행착오가 발생하였다. 이에 레퍼런스 사이트를 잡아두고 여러 시도를 해보면서 어떻게 구성하면 좋을지 다시 고려해야만 했고, 복잡한 서비스들은 이렇게 다시 분석해 본 뒤에야 작성할 수 있었다.

시간에 쫓겨 API 보안과 입력값의 유효성 검증을 제대로 구현하지 못한 것이 굉장히 아쉽다. 유효성 검증의 경우 사실 모든 입력값에 대해서 실시했어야 하지만, 초반에 작성한 회원가입, 로그인, 아이디 중복검사 기능에 대해서만 적용하였다. 초반에 유효성 검증 기술을 적용하는 과정에서 너무 많은 시간을 소비한 것이 가장 큰 이유였다.

이후 7월 29일부터 31일까지 있었던 데이터베이스 강의를 들으면서는, 지금까지 너무 '결과에만 치중한' 쿼리를 작성했다는 생각이 들었다. 쇼핑몰은 여러 사람이 접속하여 사용하는 것을 전제로 하고 공유 자원 접근 이슈 등에 대해 고려해야 하는데, 일단 '되게 하는 것'에 급급하여 중요한 부분을 고려하지 못한 것이 아쉬웠다.

데이터 모델링에 대해서도 다시 한 번 생각해보게 되었다. 강의를 통해 UPDATE문의 실행이 전체적인 레코드에 영향을 미친다는 것을 처음 알았고, 이로 인해 자주 변경되는 정보와 자주 변경되지 않는 정보가 분리시킬 필요가 있다는 것을 알게 되었다. 그 외에도 강의를 통해 동적 쿼리를 사용하기보다는 정적으로 작성하여 빠르게 동작시킬 수 있도록 하면서, 동시에 보안적인 부분도 챙길 수 있도록 하는 것이 좋다는 사실을 배웠지만, 흥미로운 내용들을 과제들에 막상 적용해볼 수 있는 시간이 부족했던 점이 아쉬웠다.

테스트를 위한 데이터를 집어넣을 때 특히나 많은 시간을 소비하였고, 쓰면서도 헷갈려서 노트 몇 장에 거쳐 테스트 데이터에 대해 명시해두었다. 솔직히 개발 자체보다 부담이 되었던 것은 테스트 데이터를 작성하는 일이었다. 실무에서도 API를 개발하는 개발자가 스스로 테스트 데이터를 작성하는 것인지 궁금해졌다. 요구사항을 명확하게 명시해 둔 명세서와, 이에 대한 간략한 테스트 시나리오가 있으면 개발을 하는 데 훨씬 편해질 것 같다는 생각이 들었다.
