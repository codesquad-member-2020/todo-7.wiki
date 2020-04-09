# 편집기록

|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
|2020-04-09| sample api 기록 | 1.0 | Dingo |

# API 목록

## 1. Project 세부사항 fetch

### Request form

GET /projects/{id}  

###### [request parameter]
| Name | Type | Description | required |
|:-:|:-:|:-:|:-:|
| - | - |  - | - |

### Response form

#### Sample response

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

<hr/>