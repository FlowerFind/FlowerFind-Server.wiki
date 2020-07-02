## [POST]-중복아이디확인

| 메소드 | 경로           | 짧은 설명       |
| ------ | -------------- | --------------- |
| POST   | /users/checkid | 중복아이디 체크 |

### 요청 헤더

```json
NONE
```

#### 요청 값 설명

| key  | 설명             | 타입   | 비고 |
| ---- | ---------------- | ------ | ---- |
| id   | user의 아이디 값 | String |      |

### 요청 바디

```json
{
    "id" : "nyoung"
}
```

### 응답 바디

#### 성공-사용 가능한 아이디

```json
{
    "success": true,
    "message": "사용가능한 ID 입니다."
}
```

#### 실패 - 중복된 아이디

```json
{
    "success": false,
    "message": "이미 존재하는 ID 입니다."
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