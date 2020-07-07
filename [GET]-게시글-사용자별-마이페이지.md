## [GET]-게시글-사용자별-마이페이지

| 메소드 | 경로             | 짧은 설명            |
| ------ | ---------------- | -------------------- |
| GET    | /boards/getboard | 사용자 각자의 게시글 |



### 요청 헤더

```json
token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4Ijo1LCJpZCI6ImZpbmRmbG93ZXIiLCJpYXQiOjE1OTQxNDM2ODgsImV4cCI6ODc5OTQxNDM2ODgsImlzcyI6ImFkbWluIn0.2oLeenpJtxuWVxduJ9Db20NLK8c9O0MZ0kk14YDtsxE"
```

### 요청 url

```json
http://e979a4ac53f6.ngrok.io/boards/getboard
```



### 응답 바디

| key       | 설명                    | 타입   | 비고       |
| --------- | ----------------------- | ------ | ---------- |
| boardIdx  | 게시글 번호             | Int |            |
| date      | 게시글 업로드 날짜      | String |            |
| url       | 게시글 이미지 url       | String |            |
| oneormany | 꽃(0)인지 꽃다발(1)인지 | String |            |
| userIdx   | 게시글 작성자의 idx     | Int    | userIdx FK |
| text      | 게시 내용               | String |            |
| username  | 게시글 작성자 이름      | String |            |

#### 성공

```json
[
    {
        "boardIdx": 5,
        "date": "2020-07-08",
        "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594143448358.jpg",
        "oneormany": 0,
        "userIdx": 5,
        "text": "작약인 거 같은데... 맞나요?",
        "username": "find"
    },
    {
        "boardIdx": 6,
        "date": "2020-07-08",
        "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594143481937.jpg",
        "oneormany": 0,
        "userIdx": 5,
        "text": "이 꽃은 무엇인가요?",
        "username": "find"
    }
]
```

#### 실패

요청 파라미터 없을 시

```json
[]
```

------