# 편집기록

|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
| 2020-04-09 | sample api 기록 | 1.0 | Dingo |
| 2020-04-14 | crud card api 기록 | 1.1 | Dingo |
| 2020-04-16 | delete card api 추가 | 1.2 | Dingo |
| 2020-04-16 | card 이동 api 추가 | 1.3 | Poogle |
| 2020-04-17 | token 발행 api 추가 | 1.4 | Poogle |

# API 목록

## 1. Project 세부사항 fetch

### Method & Path

GET **/projects/{projectId}**

### Content-type

application/json

---

### Success response

Status code: 200

```json
{
    "id": 1,
    "title": "Todo Project",
    "categories": [
        {
            "id": 1,
            "title": "해야 할 일",
            "cards": [
                {
                    "id": 1,
                    "contents": "할 일 1"
                },
                {
                    "id": 2,
                    "contents": "할 일 2"
                }
            ]
        },
        {
            "id": 2,
            "title": "하고 있는 일",
            "cards": [
                {
                    "id": 3,
                    "contents": "하는 중 1"
                }
            ]
        },
        {
            "id": 3,
            "title": "완료된 일",
            "cards": [
                {
                    "id": 4,
                    "contents": "다함 1"
                }
            ]
        }
    ]
}
```

### Fail response

Status code: 404

```json
{
    "timestamp": "2020-04-14T11:31:56.009+0000",
    "status": 404,
    "error": "Not Found",
    "message": "Project 4 does not exist"
}
```

## 2. Card 생성

### Method & Path

POST **/projects/{projectId}/categories/{categoryId}/cards**

### Content type

application/json

### Request body

```json
{
    "title": "타이틀",
    "contents": "컨텐츠"
}
```

---

### Success response

Status code: 201

```json
{
    "id": {newCardId},
    "title": "타이틀",
    "contents": "컨텐츠",
    "position": 0
}
```

### Fail response

Status code: 404

```json
{
    "timestamp": "2020-04-14T11:31:56.009+0000",
    "status": 404,
    "error": "Not Found",
    "message": "Project 4 does not exist"
}
```

## 3. Card 내용 수정

### Method & Path

PUT **/projects/{projectId}/categories/{categoryId}/cards/{cardId}**

### Content type

application/json

### Request body

```json
{
    "title": "타이틀",
    "contents": "컨텐츠"
}
```

---

### Success response

Status code: 202

```json
{
    "id": {cardId},
    "title": "타이틀",
    "contents": "컨텐츠",
    "position": 0
}
```

### Fail response

Status code: 404

```json
{
    "timestamp": "2020-04-14T11:31:56.009+0000",
    "status": 404,
    "error": "Not Found",
    "message": "Project 4 does not exist"
}
```

## 4. Card 삭제

### Method & Path

DELETE **/projects/{projectId}/categories/{categoryId}/cards/{cardId}**

---

### Success response

Status code: 202

### Fail response

Status code: 404

```json
{
    "timestamp": "2020-04-14T11:31:56.009+0000",
    "status": 404,
    "error": "Not Found",
    "message": "Project 4 does not exist"
}
```

## 5. Card 이동

### Method & Path

PUT **/projects/{projectId}/categories/{categoryId}/cards**

### Content-type

application/json

### Request Body

```
{
	"cardId": 1,
	"prevCardId": 2 or null
}
```

### Description

옮기고 싶은 card id를 request body `cardId` value로 추가한다. 카드를 옮기고 싶은 위치는 {categoryId}를 path 변수에 추가하고, 카드 위치는 넣고 싶은 위치 이전 카드의 id를 `prevCardId`에 넣는다.

---

### Success response

Status code: 200

```json
{
    "id": 1,
    "title": "Todo Project",
    "categories": [
        {
            "id": 1,
            "title": "해야 할 일",
            "cards": [
                {
                    "id": 2,
                    "contents": "할 일 2"
                }
            ]
        },
        {
            "id": 2,
            "title": "하고 있는 일",
            "cards": [
                {
                    "id": 1,
                    "contents": "할 일 1"
                }
            ]
        },
        {
            "id": 3,
            "title": "완료된 일",
            "cards": []
        }
    ]
}
```

### Fail response

Status code: 404

```json
{
    "timestamp": "2020-04-14T11:31:56.009+0000",
    "status": 404,
    "error": "Not Found",
    "message": "Project 4 does not exist"
}
```
## 6. Token 발행

### Method & Path

GET **/auth/{userId}**

### Description

최초 로그인 시 발행되는 토큰. Response Header의 Authorization에 토큰이 발행된다.

---

### Success response

Status code: 202

```
HTTP/1.1 202
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Authorization: 발행된 토큰
```
