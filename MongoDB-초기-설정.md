## MongoDB

### MongoDB docker에서 설치

```bash
sudo docker pull mongo
sudo docker run --name mongo -d -p 3300:27017 mongo -auth
```

> mongo -auth : 보안접근을 위해 사용
> -v 옵션을 이용하여 볼륨을 외부로 연결할 수도 있다.

### MongoDB 실행하기

> sudo docker exec -it mongo bash 
> mongo


### Mongoose User 생성하기

- MongoDB는 처음에는 유저 구분 없이 로그인 됩니다.

#### 관리자 계정 생성

- adminDB 선택

> use admin

- 관리자 계정 생성

```
db.createUser({
	user: "admin",
	pwd: "admin",
	roles: [ { 
		role:"userAdminAnyDatabase", 
		db: "admin" 
	} ]
})
```

### 한번에 생성하기

```bash
docker run -d -p 27071:27071 --name mongodb \
    -e MONGO_INITDB_ROOT_USERNAME=아이디 \
    -e MONGO_INITDB_ROOT_PASSWORD=패스워드 \
    mongo
```

기타 설정 항목은 ' https://hub.docker.com/_/mongo ' 참조

#### 일반 유저 생성

- exit을 통해 db를 나간 후 admin으로 다시 접속합니다.

```
exit
mongo -u "admin" -p "admin" -authenticationDatabase "admin"
```

> -authenticationDatabase: 해당 계정이 권한을 가진 DB 이름

```
use testDB
db.createUser({
	user:"tester",
	pwd:"1234",
	roles: ["dbAdmin", "readWrite"]
})
```