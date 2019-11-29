# Elastic Search

> 우리는 프로젝트 도입에 앞서 핵심 기능을 검색에 초점을 맞추기로 합의했습니다.
> 이에 가장 유명한 검색 엔진인 Elasticsearch를 도입하고자 했습니다.

## What is Elasticsearch

- 일반적으로 검색엔진이라고 알려졌다. 하지만 공식문서에도 언급되었고 일종의 NoSQL이라고 봐도 무방하다.
	- 하지만 7.0.0 이후 타입의 개념이 deprecated 되며 이전의 index = Database, type=Table, document=tuple 이라고 공식문서상 제시되었던 내용도 공식적으로 취소한다고 선언되었다.
	- [이유](https://www.elastic.co/guide/en/elasticsearch/reference/current/removal-of-types.html)는 일반 DB에서와 같이 테이블간 완전한 독립이 보장이 안된다고 한다.
- 또 다른 말로는 하나의 DB이자 하나의 거대한 Hash Table처럼 볼 수도 있다고 한다.(사실은 해시랑은 상관 없다.)
- [How would you describe elastic search](https://www.youtube.com/watch?v=sKnkQSec1U0)
	- 아직 elasticsearch를 0.1% 정도 이해한 입장인 나와 아마도 꽤나 elasticsearch를 잘 알고 이해하고 익숙한(그러니까 인터뷰 하겠지?) 사람들의 의견이 거의 차이가 없는 것 같다.
	- 그냥 쓰기 편하고 엄청난 성능의 DB 이정도로 정리되는 것 같았다.
		- 여담이지만 이 영상을 통해 영국에서는 data를 데이터라고 발음한다는 것을 처음 알았다.

### Elasticsearch Pros & Cons

#### 장점

- 분산과 확장성 병렬처리
	- 일반적으로 3개 이상으로 구성하고 클러스터로 묶어서 처리하기 때문에 하나의 shard가 깨져도 복제되어있는 다른 곳으로 이동할 수 있다.
	- 데이터 분산과 병렬처리가 되므로 실시간 검색 및 분석이 가능
	- 수평적 확장이 가능한 설계이므로 더 많은 용량 필요시 노드를 추가하고 클러스터에 추가 후 추가적인 하드웨어로 이용할 수 있도록 해주면 된다.
- 고가용성
	- 동작중 죽은 노드를 감지하고 삭제하며 사용자의 데이터가 안전하고 접근가능하도록 유지하기 때문에 일부 노드에 문제가 생기더라도 문제가 없다.
- Muti-Tenancy
	- 클러스터는 여러개의 인덱스를 저장하고 관리할 수 있으며 독립된 하나의 쿼리 혹은 그룹쿼리로 여러 인덱스의 데이터를 검색할 수 있다.
- 전문검색
	- 강력한 full text search를 지원
- 문서중심
	- 복잡한 현실의 요소를 구조화된 JSON 형태로 저장
	- 모든 필드는 기본적으로 인덱싱 되고 모든 인덱스들은 단잉쿼리로 빠르게 사용할 수 있다.
- Schema free
	- JSON 문서구조를 통해 데이터를 인덱싱하고 검색 가능하게 한다.
	- NoSQL 과 같이 스키마 개념이 없다.
- 플러그인 형태 구현
	- 검색엔진을 직접 수행하지 않고 필요한 기능에 대한 플러그인을 적용하여 기능을 확장할 수 있다.
	- 외부에서 제공하는 형태소 분석기나 REST API를 구현하여 적용할 수 있다.

#### 단점

- 복잡한 비즈니스 로직을 처리하는 데에는 한계가 있다.
- 러닝 커브가 높다.(뭐든 좋은건 다 어렵다.)
	- 지금은 뭐를 모르는 지 조차 감이 잡히기 힘든 단계라 큰 단점은 아니다.
- 사실 단점은 찾아도 잘 안나온다. 

### Elastisearch 기본 개념

#### NRT(Near RealTime)

- Elastisearch는 NRT 검색 플랫폼이다.
- 문서를 색인화 하는 시점부터 문서가 검색 가능해 지는 시점까지 약간의 대기시간(평균 1초)이 있다.

#### 클러스터

- 클러스터는 하나 이상의 노드가 모인 것이며 이를 통해 전체 데이터베이스를 저장하고 모든 노드를 통합 색인화 및 검색 기능을 제공한다.
- 서로 다른 클러스터는 데이터의 접근, 교환을 할 수 없는 독립적인 시스템으로 유지된다
- 여러 대의 서버(노드)가 하나의 클러스터를 구성할 수 있고, 한 서버에 여러 개의 클러스터가 존재할수도 있습니다.

#### 노드

- Elasticsearch를 구성하는 하나의 단위 프로세스를 의미한다.
- 그 역할에 따라 Master-eligible, Data, Ingest, Tribe 노드로 구분할 수 있습니다.
- 노드 구성은 All-round가 될 수도, 각각의 기능을 살릴수도 있다.

[참고](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-node.html)

##### master-eligible node

- 클러스터를 제어하는 마스터로 선택할 수 있는 노드
> 역할
> 인덱스 생성, 삭제
> 클러스더 노드들의 추적, 관리
> 데이터 입력 시 어느 샤드에 할당할 것인지

##### Data node

- 데이터와 관련된 CRUD 작업과 관련있는 노드
- CPU, 메모리 등 자원을 많이 소모하므로 모니터링이 필요하며, master 노드와 분리되는 것이 좋다.

##### Ingest node

- 데이터를 변환하는 등 사전 처리 파이프라인을 실행하는 역할.

##### Coordination only node

- data node와 master-eligible node의 일을 대신하는 이 노드는 대규모 클러스터에서 큰 이점이 있다.
- 즉 로드밸런서와 비슷한 역할을 한다고 보시면 됩니다.


####  Index / Shard / Replica 

- Elasticsearch에서 index는 RDBMS에서 Database와 대응하는 개념(이었다).
- 또한 shard와 replica는 Elasticsearch에만 존재하는 개념이 아니라, 분산 데이터베이스 시스템에도 존재하는 개념.

- 샤딩 : 데이터를 분산해서 저장하는 기법.
- Elasticsearch에서는 스케일 아웃을 위해 index를 여러 shard로 쪼갠다.
- 기본적으로 1개의 인덱스에 5개의 샤드가 존재하며, 검색 성능 향상을 위해 클러스터의 샤드 갯수를 조정하는 튜닝을 하기도 한다.

- replica는 또 다른 형태의 shard.
- 노드를 손실했을 경우 데이터의 신뢰성을 위해 샤드들을 복제하는 것이다.
- 따라서 replica는 서로 다른 노드에 존재해야 된다.


#### 역색인(inverted index)

- 어떠한 키워드가 주어졌을때에, 어떠한 문서에서 나타났는지를 알려주는 자료구조
- index가 문서들에서 키워드를 뽑아내는 과정이라면 역색인은 어떠한 키워드에대해 요청(찾아달라고)이 들어왔을때 그 뽑아낸 키워드들을 바탕으로 그 키워드가 포함된 문서를 찾아내는 것이다.
- Elasticsearch가 빠른 이유
	- 전문검색에 적합
	- 개발에 용이
	- 검색시스템에 있어 가장 인기있고 관련자료도 많으며 성능 좋은 기술
- index와 inverted index의 차이
	- 책에서 맨 앞에 볼 수 있는 목차가 index
	- 책 맨 뒤에 키워드마다 찾아볼 수 있도록 찾아보기가 inverted index
- Elasticsearch는 텍스트를 파싱해서 검색어 사전을 만든 다음에 inverted index 방식으로 텍스트를 저장한다.

> "Lorem Ipsum is simply dummy text of the printing and typesetting industry"
> ex) 이 문장을 모두 파싱해서 각 단어들( Lorem, Ipsum, is, simply .... )을 저장하고,
> 대문자는 소문자 처리하고, 유사어도 체크하고... 등의 작업을 통해 텍스트를 저장.
> 때문에 RDBMS보다 전문검색( Full Text Search )에 빠른 성능을 보인다.

##### 역색인 구축의 과정

1. 원문에서 색인어를 추출한다. { (docid, tokenid, kwd) }
2. 원문에서 각 문서당 색인어수를 센다. { (docid, kwd count) }
3. 키워드 순서로 정렬한다. { (kwd, docid, tokenid) }
4. 키워드당 역색인 벡터를 만든다. ( Lexicon, Posting )
5. 역색인 벡터를 압축한다.
6. 키워드당 검색 순위를 미리 만든다.
7. Lexicon을 Hashing, Btree, TRIE등의 자료구조로 색인한다.
8. 키워드가 요청되면 열심히 찾는다.


[ref]: (https://giyatto.tistory.com/2)


## Why Elasticsearch

### 일반적으로 elastic search를 어떨 때(왜) 도입할까?

- 구조화 여부와 상관없고, 지리 및 metrics 데이터 유형을 포함한 데이터 유형에도 관계없이 다양한 종류의 검색을 수행하고 결합 할 수 있다.
- 필요한 형식으로 쿼리를 검색 할 수 있다.
- 몇 초 만에 수십억 개의 레코드를 분석 할 수 있다.
- 또한 데이터의 추세와 패턴을 탐색 할 수있는 집계 기능을 제공한다.
- 직접적이고, 쉽고 빠른 액세스를 위해
- 검색 엔진의 확장성
	- Elasticsearch에는 분산 아키텍처가 있으므로 최대 수천 대의 서버를 확장하고 페타바이트 이상의 데이터도 수용가능하다. 
	- 자동으로 분산설계가 수행됨으로써 구현 시 분산 설계의 복잡성을 관리 할 필요가 없다.

> 사실 위에서 언급한 장점과도 많이 일치한다.(할 수 밖에 없다.)

### 우리가 원하는 기능에서 Elasticsearch가 빛을 낼수 있는 요소

- 기본 검색
	- 특정 단어 검색이 아닌 문장 구조 분석을 통한 검색
- 추천검색어 제공
	- 동의어사전 및 연관검색어 데이터를 이용한 추천 검색어 제공
- 가격 추천
	- 상품의 품목 및 상태에 따른 평균 가격을 구매자 및 판매자 모두에게 제공
- 자동완성
	- 검색 혹은 상품 업로드 시 상품이름에 대한 자동완성 제공
	- 오탈자 시 이에 대한 보정 자동 반영
- 필터링
	- 인기상품
	- 가격범위
	- 카테고리

> reference
> [ref1](https://www.elastic.co/guide/kr/elasticsearch/reference/current/gs-basic-concepts.html)
> 한글 번역 내용으로 5버전 기준이다. deprecated 된 내용도 섞여있다.
> [ref2](https://victorydntmd.tistory.com/308)
> [ref3](https://medium.com/@AIMDekTech/what-is-elasticsearch-why-elasticsearch-advantages-of-elasticsearch-47b81b549f4d)
> [ref4](https://marutitech.com/elasticsearch-can-helpful-business/) 