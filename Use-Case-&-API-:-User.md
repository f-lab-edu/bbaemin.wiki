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