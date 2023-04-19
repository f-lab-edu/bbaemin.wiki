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