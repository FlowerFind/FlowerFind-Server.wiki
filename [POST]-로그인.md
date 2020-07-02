## [POST]-로그인

| 메소드 | 경로          | 짧은 설명 |
| ------ | ------------- | --------- |
| POST   | /users/signin | 로그인    |

### 요청 헤더

```json
NONE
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
    "useridx": [
        {
            "userIdx": 1
        }
    ]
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

