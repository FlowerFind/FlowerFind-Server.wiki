## [GET]-게시글-사용자별-마이페이지

| 메소드 | 경로             | 짧은 설명            |
| ------ | ---------------- | -------------------- |
| GET    | /boards/getboard | 사용자 각자의 게시글 |



### 요청 헤더

```json
X
```

#### 요청 값 설명

| key     | 설명              | 타입 | 비고 |
| ------- | ----------------- | ---- | ---- |
| userIdx | 게시글 작성자 Idx | Int  |      |

### 요청 url

```json
http://e979a4ac53f6.ngrok.io/boards/getboard?userIdx=2
```



### 응답 바디

| key       | 설명                    | 타입   | 비고       |
| --------- | ----------------------- | ------ | ---------- |
| boardIdx  | 게시글 번호             | String |            |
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
        "boardIdx": 2,
        "date": "2020-07-04",
        "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1593790737257.jpg",
        "oneormany": 0,
        "userIdx": 2,
        "text": "이름이 궁금해요~~ ",
        "username": "song"
    }
]
```

#### 실패

요청 파라미터 없을 시

```json
[]
```

------