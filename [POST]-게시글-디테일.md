## [POST]-게시글-디테일

| 메소드 | 경로                   | 짧은 설명     |
| ------ | ---------------------- | ------------- |
| POST   | /boards/getdetailboard | 게시글 디테일 |



### 요청 헤더

```json
X
```

#### 요청 값 설명

| key      | 설명       | 타입   | 비고 |
| -------- | ---------- | ------ | ---- |
| boardIdx | 게시글 idx | String |      |

### 요청 바디

```json
{
	"boardIdx": "1"
}
```



### 응답 바디

#### "board": [

| key       | 설명                    | 타입   | 비고       |
| --------- | ----------------------- | ------ | ---------- |
| boardIdx  | 게시글 번호             | String |            |
| date      | 게시글 업로드 날짜      | String |            |
| url       | 게시글 이미지 url       | String |            |
| oneormany | 꽃(0)인지 꽃다발(1)인지 | String |            |
| userIdx   | 게시글 작성자의 idx     | Int    | userIdx FK |
| text      | 게시 내용               | String |            |
| username  | 게시글 작성자 이름      | String |            |

#### ]

#### "comment": [

| key           | 설명              | 타입   | 비고       |
| ------------- | ----------------- | ------ | ---------- |
| commentIdx    | 댓글의 idx        | Int    |            |
| commenterIdx  | 댓글 작성자의 Idx | Int    | userIdx FK |
| date          | 댓글 작성 날짜    | String |            |
| text          | 댓글 내용         | String |            |
| boardIdx      | 게시글 번호       | Int    |            |
| commentername | 댓글 작성자 이름  | String |            |

#### ]

### 성공

```json
{
    "board": [
        {
            "boardIdx": 2,
            "date": "2020-07-04",
            "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1593790737257.jpg",
            "oneormany": 0,
            "userIdx": 2,
            "text": "이름이 궁금해요~~ ",
            "username": "song"
        }
    ],
    "comment": [
        {
            "commentIdx": 3,
            "commenterIdx": 1,
            "date": "2020-07-04",
            "text": "메리골드 같네요 ",
            "boardIdx": 2,
            "commentername": null
        },
        {
            "commentIdx": 4,
            "commenterIdx": 1,
            "date": "2020-07-04",
            "text": "메리골드 같네요 ",
            "boardIdx": 2,
            "commentername": "nyoung"
        },
        {
            "commentIdx": 5,
            "commenterIdx": 2,
            "date": "2020-07-04",
            "text": "메리골드",
            "boardIdx": 2,
            "commentername": "song"
        }
    ]
}
```

### 실패

요청 파라미터 없을 시

```json
{
    "board": [],
    "comment": []
}
```

------

