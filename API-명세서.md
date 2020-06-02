# API 명세서

## 목차

1. [GET `/api/users/{userId}`](#사용자-가져오기)
2. [GET `/api/users`](#사용자-리스트-가져오기)


## 사용자 가져오기

| method | url |
| --- | --- |
| GET | `/api/users/{userId}` |

### Request
* curl -X GET http://localhost/api/users/1

### Response
```json
{
  "data": {
    "name": "haha"
  }
}
```

## 사용자 리스트 가져오기

| method | url |
| --- | --- |
| GET | `/api/users` |

### Request
* curl -X GET http://localhost/api/users

### Response
```json
{
  "data": [
    {
      "name": "haha"
    },
    {
      "name": "soso"
    }
  ]
}
```