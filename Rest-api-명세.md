[postman url](https://cbdb48fb-e2a8-40f3-9ffd-83efce75f54f.mock.pstmn.io/api/sidedish?more=false&category-id=1)

[swagger 실행 url](http://localhost:8080/swagger-ui/index.html) 

| URL                                            | 기능                    |
|------------------------------------------------|-----------------------|
| GET /api/sidedish/{special-menu-id}            | 첫 페이지 조회 + 추천메뉴(random) |
| GET /api/sidedish/exhibition/{special-menu-id} | 첫 페이지 내 다른 추천메뉴만 요청   |
| GET /api/sidedish/more                         | 첫화면 더보기 버튼 클릭         |
| GET /api/sidedish/menu/{menu-id}               | 메뉴 상세 보기              |
| POST /api/sidedish/menu/order/{menu-id}        | 주문하기                  |