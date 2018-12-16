1. A5_현재매점/전체메뉴/NoOrder
  - GET /v1/api/stores/{storeId}
  - GET /v1/api/stores/{storeId}/categories
  - GET /v1/api/stores/{storeId}/menus

2. A6_주문상세
  - GET /v1/api/stores/{storeId}/menus/{menuId}
  - POST /v1/api/stores/{storeId}/seats/{seatId}/orders

3. A7_현재식당/전체메뉴/YesOrder
  - GET /v1/api/stores/{storeId}
  - GET /v1/api/stores/{storeId}/categories
  - GET /v1/api/stores/{storeId}/menus
  - GET /v1/api/stores/{storeId}/seats/{seatId}/orders/{orderId}

4. A8_주문확인
  - GET /v1/api/stores/{storeId}/seats/{seatId}orders/{orderId}