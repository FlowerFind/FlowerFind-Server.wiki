## [POST]-꽃-정보-디테일

| 메소드 | 경로               | 짧은 설명             |
| ------ | ------------------ | --------------------- |
| POST   | /flowers/flowerinfo | 판별된 꽃에 대한 정보와 검색한 이미지 DB에 저장 |



### 요청 헤더

```json
Content-Type: multipart/form-data
```

#### 요청 값 설명

| key        | 설명    | 타입   | 비고 |
| ---------- | ------- | ------ | ---- |
| image      | 이미지  | file   |      |
| name | 꽃 이름 | String |      |

### 요청 바디

```json
{
    "image": ".jpg",
    "name": "매리골드"
}
```



### 응답 바디

| key        | 설명                    | 타입   | 비고 |
| ---------- | ----------------------- | ------ | ---- |
| message    | 성공 여부               | String |      |
| imgUrl     | 해당 이미지 url         | String |      |
| flowerInfo | 꽃에 대한 정보          | String |      |
| flowerIdx  | 꽃 idx                  | Int    |      |
| name       | 꽃 이름                 | String |      |
| branch     | 꽃 가시, 가지           | String |      |
| breeding   | 번식 방법               | String |      |
| watering   | 물 주기                 | String |      |
| imgList    | 같은 종류의 이미지 list | String |      |

#### 성공

```json
{
    "message": "정보 가져오기 성공",
    "imgUrl": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594131457672.jpg",
    "flowerInfo": [
        {
            "flowerIdx": 10,
            "name": "매리골드",
            "branch": "0",
            "breeding": "0",
            "watering": "일주일에 한번"
        }
    ],
    "imgList": [
        {
            "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594131352126.jpg"
        },
        {
            "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594131387958.jpg"
        },
        {
            "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594131403253.jpg"
        },
        {
            "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594131425736.jpg"
        },
        {
            "url": "https://img-ff-server.s3.ap-northeast-2.amazonaws.com/1594131457672.jpg"
        }
    ]
}
```

#### 실패

* 서버 내부 에러

```json
{
    "status": 404,
    "message": "정보 가져오기 실패"
}
```

------