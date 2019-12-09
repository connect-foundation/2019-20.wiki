# API 명세

## 상품 조회

- url : products

### Request(query)

| 필드        | type   | 내용                                                         |
| ----------- | ------ | ------------------------------------------------------------ |
| keyword     | string | 검색어(정규식)                                               |
| page        | number | 페이지네이션 ( 1페이지, 2페이지...)                          |
| limits      | number | 한 페이지에 보여줄 리스트의 갯수(기본 10, 현재 최댓값 제한 없음) |
| category    | array  | 포함할 카테고리명들(,로 구분) ex: category=여성의류,전자기기 (사용가능한 목록은 하단 참조) |
| coordinates | string | 위도, 경도 값 ex)coordinates=37.774550925981245,128.91975687730707 |
| distance    | number | 현재 위치로부터의 거리범위/km단위 "coordinates사용시 필수항목"<br />ex)distance=1 |
| price       | array  | 가격 범위 (시작,끝) ex: price=1,2 (1원 이상 2원 이하)        |
| status      | string | 거래 상태 ex: status=거래중,대기 (사용가능한 몰고은 currentStatus 참조 (비공개 제외가능)) |
| order       | array  | 정렬순서 '-' 접두사가 있는경우 내림차순 정렬                 |

### Category

- 디지털/가전, 가구/인테리어, 유아동/유아도서, 생활/가공식품, 여성의류, 여성잡화, 뷰티/미용, 남성패션/잡화, 스포츠/레저, 게임/취미, 도서/티켓/음반, 반려동물용품, 기타 중고물품

 ### currentStatus

- 대기, 거래중, 거래완료, 비공개

### Request

- url : products/:id
- 특정 상품 조회

## 상품 등록

- url : products
- body : 데이터베이스 참조

## 상품 수정

- url: products/:id
- body: 데이터베이스 참조

## 상품 삭제

- url: products/:id

## 카테고리 조회

- url: info/category