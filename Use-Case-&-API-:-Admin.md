## Cart
#### 1. 장바구니 조회
```
GET /api/v1/cart
```

#### 2. 장바구니에 추가
```
POST /api/v1/cart/items
```

#### 3. 수량 변경
```
PATCH /api/v1/cart/items
```

#### 4. 장바구니에서 삭제
```
DELETE /api/v1/cart/items/{cartItemId}
```

#### 5. 장바구니에서 선택 삭제
```
DELETE /api/v1/cart/items
```

#### 6. 장바구니 비우기
```
DELETE /api/v1/cart
```

## Category
#### 1. 카테고리 리스트
```
GET /api/v1/categories
```

#### 2. 카테고리 상세
```
GET /api/v1/categories/{categoryId}
```

#### 3. 카테고리 등록
```
POST /api/v1/categories
```

#### 4. 카테고리 수정
```
PUT /api/v1/categories/{categoryId}
```

#### 5. 카테고리 삭제
```
DELETE /api/v1/categories/{categoryId}
```

## Item
#### 1. 상품 리스트
```
GET /api/v1/items
```

#### 2. 상품 조회
```
GET /api/v1/items/{itemId}
```

#### 3. 상품 등록
```
POST /api/v1/items
```

#### 4. 상품 수정
```
PUT /api/v1/items/{itemId}
```

#### 5. 상품 삭제
```
DELETE /api/v1/items/{itemId}
```

## Order
#### 1. 주문 내역 조회
```
GET /api/v1/orders
```

#### 2. 주문 내역 상세
```
GET /api/v1/orders/{orderId}
```

#### 3. 주문
```
POST /api/v1/orders
```

#### 4. 주문 내역 삭제
```
DELETE /api/v1/orders/{orderId}
```

#### 5. 주문 취소
```
PATCH /api/v1/orders/{orderId}
```

## Review
#### 1. 리뷰 조회
```
GET /api/v1/reviews
```

#### 2. 리뷰 상세
```
GET /api/v1/reviews/{reviewId}
```

#### 3. 리뷰 등록
```
POST /api/v1/reviews/orders/{orderId}/orderItems/{orderItemId}
```

#### 4. 리뷰 수정
```
PATCH /api/v1/reviews/{reviewId}
```

#### 5. 리뷰 삭제
```
DELETE /api/v1/reviews/{reviewId}
```

## Store
#### 1. 가게 조회
```
GET /api/v1/stores
```

#### 2. 가게 상세
```
GET /api/v1/stores/{storeId}
```

#### 3. 가게 등록
```
POST /api/v1/stores
```

#### 4. 가게 수정
```
PUT /api/v1/stores/{storeId}
```

#### 5. 가게 삭제
```
DELETE /api/v1/stores/{storeId}
```

## User
#### 1. 회원 조회
```
GET /api/v1/users
```

#### 2. 회원 상세
```
GET /api/v1/users/{userId}
```

#### 3. 회원 등록 (회원 가입)
```
POST /api/v1/users
```

#### 4. 회원정보 수정
```
PATCH /api/v1/users/{userId}
```

#### 5. 회원 탈퇴
```
PATCH /api/v1/users/{userId}/quit
```