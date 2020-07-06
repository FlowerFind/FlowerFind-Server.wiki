## [POST]-게시글-댓글

| 메소드 | 경로                 | 짧은 설명   |
| ------ | -------------------- | ----------- |
| POST   | /boards/writecomment | 게시글 댓글 |



### 요청 헤더

```json
token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxLCJpZCI6Im55b3VuZyIsImlhdCI6MTU5NDA0Njk5NywiZXhwIjoxNTk0MDUwNTk3LCJpc3MiOiJhZG1pbiJ9.jnrgVWdrHLiRPVrAiks46t-Yr7Y7WlxwFWBZ_cDPQMM"
```

#### 요청 값 설명

| key      | 설명            | 타입   | 비고 |
| -------- | --------------- | ------ | ---- |
| userIdx  | 댓글 작성자 Idx | Int    |      |
| text     | 댓글 내용       | String |      |
| boardIdx | 게시글 idx      | Int    |      |

### 요청 바디

```json
{
	"userIdx": "2",
    "text": "메리골드",
    "boardIdx": "2"
}
```



### 응답 바디

| key     | 설명                    | 타입   | 비고 |
| ------- | ----------------------- | ------ | ---- |
| success | 성공 여부               | String |      |
| message | 성공 여부에 따른 메시지 | String |      |

#### 성공

```json
{
    "success": true,
    "message": "댓글 달기 성공"
}
```

#### 실패

요청 파라미터 없을 시

```json
{
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

------