# API 명세서

## 목차
* 사용자
========
 1. [GET `/api/users/{userId}`](#사용자-가져오기)
 2. [GET `/api/users`](#사용자-리스트-가져오기)
 3. [POST `/api/users`](#사용자-회원가입)
 4. [DELETE `/api/users/{userId}`](#사용자-회원탈퇴)
* 게시글
========
 1. [GET `/api/boards/{userId}`](#사용자-게시글-리스트-가져오기)
 2. [GET `/api/boards`](#게시글-리스트-가져오기)
 3. [GET `/api/boards/{boardId}`](#게시글-가져오기)
 4. [GET `/api/boards/{postParentId}`](#시리즈-게시글-가져오기)
 5. [GET `/api/boards/{postType}`](#종류별-게시글-리스트-가져오기)
 6. [POST `/api/boards`](#게시글-업로드)
## 사용자 가져오기

| method | url |
| --- | --- |
| GET | `/api/users/{userId}` |

### Request cURL
* curl -X GET http://localhost/api/users/1

### Request Query
| Query Name | value | optional | description |
| --- | --- | --- | --- |
| sortType | desc | true | 정렬 |

### Request Body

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

### Request cURL
* curl -X GET http://localhost/api/users

### Request Query
### Request Body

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

## 사용자 회원가입

| method | url |
| --- | --- |
| POST | `/api/users` |

### Request cURL

```shell script
curl --location --request POST 'http://localhost:8080/api/users' \
--header 'Content-Type: application/json' \
--data-raw '{
  "name": "haha"
}'
```

### Request Query
### Request Body
```
{
  "name": "haha"
}
```

### Response
```
{
  "execute": "true"
}
```
### Response Headers

* Http Status Code: 201

## 사용자 회원탈퇴

| method | url |
| --- | --- |
| DELETE | `/api/users/{userId}` |

## Request cURL

```shell script
curl --location --request DELETE 'http://localhost:8080/api/users/1'
```

### Request

### Response