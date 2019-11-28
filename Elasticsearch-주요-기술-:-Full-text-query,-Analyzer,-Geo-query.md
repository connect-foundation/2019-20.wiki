# Full text query

## Match query

- 제공된 text, number, date, boolean value등과 매치되는 document를 리턴
- 제공받은 text는 매치전 analyzed 된다.
- match query는 fuzzy matching 옵션을 포함하여 full text search에 있어 표준 쿼리다.

### Example

```
GET /_search
{
    "query": {
        "match" : {
            "message" : {
                "query" : "this is a test"
            }
        }
    }
}
```

### Top-level parameters for match

- <field>
	- 필수, object
	- 검색을 원하는 필드

### Parameters for <field>

- query
	- 필수요소
	-  text, number, boolean value, date 등 제공된 field 내에서 찾고 싶은 것
	- match query는 검색 전 제공된 텍스트를 analyze 한다.
	- match query가 정확한 용어가 아닌 분석 된 토큰의 텍스트 필드를 검색 할 수 있음을 의미한다.
- analyzer
	- Optioner
	- Analyzer은 query value를 토큰으로 변환시켜 준다.
	- <field>에 매핑된 index-time 분석기가 디폴트
	- 매핑된 analyzer가 없다면 인덱스의 디폴트 analyzer가 사용된다.
> [기타 옵션](https://www.elastic.co/guide/en/elasticsearch/reference/7.4/query-dsl-match-query.html)

### Notes

#### Short request example

- <field> 와 query parameter를 결합하여 match query syntax를 단순화 할 수 있다.

#### How the match query works

- match query는 boolean 타입이다.
- 제공된 텍스트가 analyzed 되고 analyzed process가 제공된 텍스트에서 boolean query를 구성한다는 말이다.


# Analysis

- analysis는 text converting의 프로세스다. 
- analysis는 보통의 이메일 본문과 같은 텍스트를 토큰 또는 term으로 변환하여 검색을 위해 역색인에 추가한다.
- analysis는 인덱스마다 built-in된 혹은 커스텀된 analyzer에 의해 수행된다.

## Index time analysis

> index time : in the context of tokenizing document contents.

	- document contents를 tokenizing한 데이터 집합
	- 여기서 time은 레벨 정도로 이해해도 될 것 같다.

- 예로 index time에서는 내장된 영어 analyzer가 먼저 문장을 변환한다.

```
"The QUICK brown foxes jumped over the lazy dog!"
```

- 각각의 중복되지 않은 토큰에 대해 소문자로 바꾸고 잦은 stop word ( "the")를 제거하고, 단어를 기본형?(word stem)으로 ("foxes" → "fox", "jumped" → "jump", "lazy" → "lazi")으로 변환하는 작업을 수행한다. 

```
[ quick, brown, fox, jump, over, lazi, dog ]
```

- 그러고 나면 이와 같은 용어들이 역색인에 추가된다.

## index time analyzer을 specify 하기

- 각각의 text field는 특정한 analyzer와 매핑될 수 있다.(밑은 예시)

```
PUT my_index
{
  "mappings": {
    "properties": {
      "title": {
        "type":     "text",
        "analyzer": "standard"
      }
    }
  }
}
```

- index time에서는 아무런 analyzer가 specify되지 않았을 때, 인덱스 세팅의 디폴트를 찾는다.
- 실패 시 standard analyzer을 사용한다.

## Search time analyzer

- 이 same analysis process는 search time에 match 쿼리와 같은 full text query를 역색인(inverted index)에 저장된 용어와 같은 형태로 변환하기 위해 적용하는 것
- 쉽게 말해 검색시 바로 분석하는 것

### Specifying a search time analyzer

- 보통 index time과 search time에서 같은 analyzer을 사용할 것이 권장된다.
- match query와 같은 full text query에서는 각각의 필드에 매핑된 analyzer이 사용된다.
 
 ## Testing analyzer

 - analyzer API는 analyzer에 의해 생성된 용어를 보기에 매우 유용한 도구
 - 내장된 analyzer은 요청에 specified 될 수 있다.

```
POST _analyze
{
  "analyzer": "standard",
  "text": "The 2 QUICK Brown-Foxes jumped over the lazy dog's bone."
}
```

![](https://i.imgur.com/GkTxd6k.png)


# Geo query

- Elasticsearch는 두가지 타입의 geo 타입을 지원한다.
	1. geo_point : lat/log pair을 지원 
	2. geo_shape : point, line, circle, polygon, multi-polygon 등을 지원

## Queries

### geo_bounding_box query
- geo-point을 기반으로 특정 직사각형 모양 반경의 document를 찾는다.

### geo_distance query
- 한 점을 중심으로 특정 거리에 있는 geo-point가 있는 document 탐색
- 우리가 사용할 기술

### 그 외

- geo_polygon query, geo_shape query

## geo_distance query

- geo_point로 부터 특정 반경 내의 document만 필터링한다.

```
PUT /my_locations
{
    "mappings": {
        "properties": {
            "pin": {
                "properties": {
                    "location": {
                        "type": "geo_point"
                    }
                }
            }
        }
    }
}

PUT /my_locations/_doc/1
{
    "pin" : {
        "location" : {
            "lat" : 40.12,
            "lon" : -71.34
        }
    }
}
```

- geo_distance 필터를 통해 쿼리를 실행 할 수 있습니다.

```
GET /my_locations/_search
{
    "query": {
        "bool" : {
            "must" : {
                "match_all" : {}
            },
            "filter" : {
                "geo_distance" : {
                    "distance" : "200km",
                    "pin.location" : {
                        "lat" : 40,
                        "lon" : -70
                    }
                }
            }
        }
    }
}
```

![](https://i.imgur.com/tJWjDBL.png)

> latitude, longitude를 표기하는 방법은 위와 같은 property 표기법 이외에도 array, string, hash 등으로 표현할 수 있다.