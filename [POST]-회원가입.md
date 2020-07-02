## [POST]-회원 가입

| 메소드 | 경로          | 짧은 설명 |
| ------ | ------------- | --------- |
| POST   | /users/signup | 회원 가입 |

### 요청 헤더

```json
NONE
```

#### 요청 값 설명

| key  | 설명               | 타입   | 비고 |
| ---- | ------------------ | ------ | ---- |
| id   | user의 아이디 값   | String |      |
| pw   | user의 비밀번호 값 | String |      |
| name | user의 이름        | String |      |

### 요청 바디

```json
{
    "id" : "nyoung",
    "pw" : "12345678",
    "name" : "nyoung"
}
```

### 응답 바디

#### 회원 가입 성공

```json
{
    "success": true,
    "message": "회원가입 성공"
}
```

#### 회원 가입 실패 - 중복된 아이디

```json
{
    "success": false,
    "message": "이미 존재하는 ID 입니다."
}
```

#### 회원 가입 실패-요청파라미터 오류

```json
{
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 오류"
}
```

------