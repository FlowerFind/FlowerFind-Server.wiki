## [POST]-로그인

| 메소드 | 경로          | 짧은 설명 |
| ------ | ------------- | --------- |
| POST   | /users/signin | 로그인    |

### 요청 헤더

```json
token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxLCJpZCI6Im55b3VuZyIsImlhdCI6MTU5NDA0Njk5NywiZXhwIjoxNTk0MDUwNTk3LCJpc3MiOiJhZG1pbiJ9.jnrgVWdrHLiRPVrAiks46t-Yr7Y7WlxwFWBZ_cDPQMM"
```

#### 요청 값 설명

| key  | 설명               | 타입   | 비고 |
| ---- | ------------------ | ------ | ---- |
| id   | user의 아이디 값   | String |      |
| pw   | user의 비밀번호 값 | String |      |

### 요청 바디

```json
{
    "id": "nyoung",
    "pw": "12345678"
}
```

### 응답 바디

#### 로그인 성공

```json
{
    "message": {
        "success": true,
        "message": "로그인 성공"
    },
    "useridx": {
        "userIdx": 1
    },
    "token": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxLCJpZCI6Im55b3VuZyIsImlhdCI6MTU5NDEwNTAwMiwiZXhwIjo4Nzk5NDEwNTAwMiwiaXNzIjoiYWRtaW4ifQ.mv1js-77YxxRwZfRdPxm5pEQMAU4k9hkMQkzZtWQsiA",
        "refreshToken": "rYaABAnADt0ommuv52YopITJoHnauuoGeijIv4vJMZw88osbRwlHWElPdBu1BbLsQwb5Ov7v9DCX0fyWYjtmXnpOsO2KqfCUuaePfOp6Sa4lxRC320MufHqymOkSjKy0QNdDDwZA1geu4qvM97ZThNM5XSHxG8EdSJ12QJ5fAu5QonHGrFRcpwY8jqFV2Mb63YKIWqjs4HB12yxn2yv0f2XtmOPbx6IkDQ8iqovpyX28YhDTuMCRU9rLGar4V4tU"
    }
}
```

#### 로그인 실패-아이디 없음

```json
{
    "success": false,
    "message": "존재하지 않는 유저 id 입니다."
}
```

#### 로그인 실패-잘못된 비밀번호

```json
{
    "success": false,
    "message": "비밀번호가 일치하지 않습니다"
    
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

------

