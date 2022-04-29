[postman url](https://cbdb48fb-e2a8-40f3-9ffd-83efce75f54f.mock.pstmn.io/api/sidedish?more=false&category-id=1)


[postman 메뉴 상세보기 mock server](https://d28c5ebc-e7fe-421b-be17-693bb8be4942.mock.pstmn.io/api/sidedish/menu/1)

[메뉴 상세보기 하단](https://cbdb48fb-e2a8-40f3-9ffd-83efce75f54f.mock.pstmn.io/api/sidedish/menu/category/1?page=1)


[swagger 실행 url](http://localhost:8080/swagger-ui/index.html) 


| URL                                                    | 기능                                        |
|--------------------------------------------------------|-------------------------------------------|
| GET /api/sidedish/{special-menu-id}?page=0             | 첫 페이지 조회 + 추천메뉴(random)                   |
| GET /api/sidedish/exhibition/{special-menu-id}         | 첫 페이지 내 다른 추천메뉴만 요청                       |
| GET /api/sidedish/more                                 | 첫화면 더보기 버튼 클릭                             |
| GET /api/sidedish/category/{category-id}?page=0        | 기획전 하단 카테고리별 다음 슬라이드(page=1) 요청           |
| GET /api/sidedish/menu/{menu-id}                       | 메뉴 상세 보기                                  |
| GET /api/sidedish/menu/category/{category-id}?page=1   | 메뉴 상세 보기 안 "함께하면 좋은 메뉴" 의 다음 슬라이드 요청      |
| POST /api/sidedish/menu/order                          | 주문하기                                      |