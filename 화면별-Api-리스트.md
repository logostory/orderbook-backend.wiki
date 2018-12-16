1. A5_현재매점/전체메뉴/NoOrder
  - 완료 GET /v1/api/stores/{storeId}
  - 완료 GET /v1/api/stores/{storeId}/categories
  - 완료 GET /v1/api/stores/{storeId}/menus

2. A6_주문상세
  - 완료 GET /v1/api/stores/{storeId}/menus/{menuId}
  - 준비 POST /v1/api/stores/{storeId}/seats/{seatId}/orders

3. A7_현재식당/전체메뉴/YesOrder
  - 완료 GET /v1/api/stores/{storeId}
  - 완료 GET /v1/api/stores/{storeId}/categories
  - 완료 GET /v1/api/stores/{storeId}/menus
  - 준비 GET /v1/api/stores/{storeId}/seats/{seatId}/orders/{orderId}

4. A8_주문확인
  - 준비 GET /v1/api/stores/{storeId}/seats/{seatId}orders/{orderId}
