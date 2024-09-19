## API Documentation

### User APIs

| 기능            | HTTP Method | URL                                  | 권한    |
|----------------|-------------|--------------------------------------|---------|
| 회원 가입       | POST        | `/api/auth/sign-up`                  | ALL     |
| 로그인          | POST        | `/api/auth/sign-in`                  | ALL     |
| 유저 권한 변경   | PATCH       | `/api/users/{userId}/authority`      | MASTER  |
| 유저 삭제       | DELETE      | `/api/users/{userId}`                | MASTER  |
| 유저 단일 조회   | GET         | `/api/users/`                        | ALL     |
| 유저 전체 조회   | GET         | `/api/users?keyword&pageable`        | MASTER  |

<br>

## SHIPPING_MANAGER APIs

| 기능                  | HTTP Method | URL                                            | 권한                                 |
|-----------------------|-------------|------------------------------------------------|--------------------------------------|
| 배송 담당자 등록        | POST        | `/api/shipping-managers/{userId}`              | HUB_MANAGER, MASTER                 |
| 배송 담당자 수정        | PUT         | `/api/shipping-managers/{shippingManagerId}`   | HUB_MANAGER, HUB_SHIPPING_MANAGER, MASTER |
| 배송 담당자 단일 조회   | GET         | `/api/shipping-managers/{shippingManagerId}`   | HUB_MANAGER, HUB_SHIPPING_MANAGER, MASTER |
| 배송 담당자 전체 조회   | GET         | `/api/shipping-managers?keyword&pageable`      | HUB_SHIPPING_MANAGER, MASTER        |
| 배송 담당자 삭제        | DELETE      | `/api/shipping-managers/{shippingManagerId}`   | HUB_MANAGER, HUB_SHIPPING_MANAGER, MASTER |

<br>

## SLACK APIs

| 기능               | HTTP Method | URL                                            | 권한  |
|--------------------|-------------|------------------------------------------------|-------|
| 메시지 삭제         | DELETE      | `/api/slack-messages/{slackMessageId}`         | ALL   |
| 메시지 단일 조회     | GET         | `/api/slack-messages/{slackMessageId}`         | ALL   |
| 메시지 전체 조회     | GET         | `/api/slack-messages?keyword&pageable`         | ALL   |

<br>

## COMPANY APIs

| 기능               | HTTP Method | URL                                            | 권한                                  |
|--------------------|-------------|------------------------------------------------|---------------------------------------|
| 업체 등록          | POST        | `/api/companies`                               | HUB_MANAGER, MASTER                  |
| 업체 수정          | PUT         | `/api/companies/{companyId}`                   | HUB_COMPANY, HUB_MANAGER, MASTER      |
| 업체 삭제          | DELETE      | `/api/companies/{companyId}`                   | HUB_MANAGER, MASTER                  |
| 업체 단일 조회     | GET         | `/api/companies/{companyId}`                   | ALL                                  |
| 업체 전체 조회     | GET         | `/api/companies?keyword&pageable`              | ALL                                  |

<br>

## PRODUCT APIs

| 기능               | HTTP Method | URL                                            | 권한                                 |
|--------------------|-------------|------------------------------------------------|--------------------------------------|
| 상품 등록          | POST        | `/api/products`                                | HUB_COMPANY, HUB_MANAGER, MASTER     |
| 상품 수정          | PUT         | `/api/products/{productId}`                    | HUB_COMPANY, HUB_MANAGER, MASTER     |
| 상품 삭제          | DELETE      | `/api/products/{productId}`                    | HUB_COMPANY, HUB_MANAGER, MASTER     |
| 상품 단일 조회     | GET         | `/api/products/{productId}`                    | ALL                                  |
| 상품 전체 조회     | GET         | `/api/products?keyword&pageable`               | ALL                                  |

<br>

## HUB APIs

| 기능               | HTTP Method | URL                                            | 권한  |
|--------------------|-------------|------------------------------------------------|-------|
| Hub 등록           | POST        | `/api/hubs`                                    | MASTER |
| Hub 수정           | PUT         | `/api/hubs/{hubId}`                            | MASTER |
| Hub 삭제           | DELETE      | `/api/hubs/{hubId}`                            | MASTER |
| Hub 단일 조회      | GET         | `/api/hubs/{hubId}`                            | ALL    |
| Hub 전체 조회      | GET         | `/api/hubs?keyword&pageable`                   | ALL    |

<br>

## INTER_HUB APIs

| 기능                   | HTTP Method | URL                                            | 권한  |
|------------------------|-------------|------------------------------------------------|-------|
| 허브 간 이동정보 생성   | POST        | `/api/inter-hubs`                              | MASTER |
| 허브 간 이동정보 수정   | PUT         | `/api/inter-hubs/{interHubId}`                 | MASTER |
| 허브 간 이동정보 삭제   | DELETE      | `/api/inter-hubs/{interHubId}`                 | MASTER |
| 허브 간 이동정보 단일 조회 | GET      | `/api/inter-hubs/{interHubId}`                 | ALL    |
| 허브 간 이동정보 전체 조회 | GET      | `/api/inter-hubs?keyword&pageable`             | ALL    |

<br>

## ORDER APIs

| 기능                                 | HTTP Method | URL                                                  | 권한                                 |
|--------------------------------------|-------------|------------------------------------------------------|--------------------------------------|
| 주문 생성                            | POST        | `/api/orders`                                         | ALL                                  |
| 주문 수정                            | PUT         | `/api/orders/{orderId}`                               | HUB_MANAGER, MASTER                  |
| 주문 취소 (삭제)                     | DELETE      | `/api/orders/{orderId}`                               | MASTER                               |
| 주문 단일 조회                       | GET         | `/api/orders/{orderId}`                               | ALL                                  |
| 회사 기준으로 주문 목록 조회         | GET         | `/api/orders?companyId=&startDate=&endDate=`          | ALL                                  |
| 주문상품의 name을 키워드로 검색      | GET         | `/api/orders?keyword=&pageable=`                      | ALL                                  |

<br>

## DELIVERY APIs

| 기능                                  | HTTP Method | URL                                                    | 권한                                 |
|---------------------------------------|-------------|--------------------------------------------------------|--------------------------------------|
| 물류센터에 배송 요청 및 배송루트 생성    | POST        | `/api/deliveries/{deliveryId}/request`                  | HUB_MANAGER, HUB_SHIPPING_MANAGER    |
| 배송 수정                             | PUT         | `/api/deliveries/{deliveryId}`                          | HUB_MANAGER, HUB_SHIPPING_MANAGER, MASTER |
| 배송 취소 (삭제)                      | DELETE      | `/api/deliveries/{deliveryId}`                          | MASTER                               |
| 배송 단일 조회                        | GET         | `/api/deliveries/{deliveryId}`                          | ALL                                  |
| 배송 전체 조회                        | GET         | `/api/deliveries?keyword&pageable`                      | ALL                                  |
| 배송루트의 상태 변경                  | GET         | `/api/deliveries/{deliveryId}/routes`                   | ALL                                  |
