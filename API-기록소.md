# 편집기록

|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
| 2020-04-09 | sample api 기록 | 1.0 | Dingo |
| 2020-04-14 | crud card api 기록 | 1.1 | Dingo |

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

```
success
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