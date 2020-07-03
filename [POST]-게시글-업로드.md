## [POST]-게시글-업로드

| 메소드 | 경로           | 짧은 설명     |
| ------ | -------------- | ------------- |
| POST   | /boards/upload | 게시글 업로드 |



### 요청 헤더

```json
Content-Type: multipart/form-data
```

#### 요청 값 설명

| key     | 설명                        | 타입   | 비고 |
| ------- | --------------------------- | ------ | ---- |
| image   | 이미지                      | file   |      |
| oom     | 꽃(0)인지 꽃다발(1)인지     | String |      |
| userIdx | 게시글을 올린 사람의 DB Idx | String |      |
| text    | 게시글 내용                 | String |      |

### 요청 바디

```json
{
    "image": ".jpg"
    "oom": "0",
    "userIdx": "1",
    "text": "이 꽃은 무엇인가요?"
}
```



### 응답 바디

| key     | 설명      | 타입   | 비고 |
| ------- | --------- | ------ | ---- |
| message | 성공 여부 | String |      |

#### 성공

```json
{
    "message": "게시글 업로드 성공"
}
```

#### 실패

요청 파라미터 없을 시

```json
{
    "success": false,
    "message": "게시글 업로드 실패"
}
```

------