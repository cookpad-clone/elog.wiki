# API 명세서

## 목차
### * 사용자

 1. [GET `/api/users/{userId}`](#사용자-가져오기)
 2. [GET `/api/users`](#사용자-리스트-가져오기)
 3. [POST `/api/users`](#사용자-회원가입)
 4. [DELETE `/api/users/{userId}`](#사용자-회원탈퇴)
### * 게시글

 1. [GET `/api/users/{userId}/boards`](#사용자-게시글-리스트-가져오기)
 2. [GET `/api/boards`](#게시글-리스트-가져오기)
 3. [GET `/api/boards/{boardId}`](#게시글-가져오기)
 4. [GET `/api/boards/series/{postParentId}`](#시리즈-게시글-리스트-가져오기)
 5. [GET `/api/boards/type/{postType}`](#종류별-게시글-리스트-가져오기)
 6. [POST `/api/boards`](#게시글-등록)
 7. [DELETE `/api/boards/{boardId}`](#게시글-삭제)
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


## 사용자 게시글 리스트 가져오기

| method | url |
| --- | --- |
| GET | `/api/users/{userId}/boards` |

### Request cURL
* curl -X GET http://localhost/api/users/1/boards

### Request Query
| Query Name | value | optional | description |
| --- | --- | --- | --- |
| sortType | desc | true | 정렬 |

### Request Body

### Response
```json
[
 {
   "data": {
     "id" : 0,
     "title" : "string",
     "content" : "string",
     "user" : {
         "id": 0 ,
         "name" : "string"
     },
     "postType" : {
          "id" : 0
     },
     "cntVisitor" : 1111,
     "cntAccuVisitor" : 11,
     "tags" : [
       {
          "id" : 0 ,
          "name" : "#string0"
       },
       {
          "id" : 1,
          "name" : "#string1"
       },
       {
          "id" : 2,
          "name" : "#string2"
       }
     ],
     "postParent" : {
         "id": 0
     }

   }
 }
]
```

## 게시글 리스트 가져오기

| method | url |
| --- | --- |
| GET | `/api/boards` |

### Request cURL
* curl -X GET http://localhost/api/boards

### Request Query
| Query Name | value | optional | description |
| --- | --- | --- | --- |
| sortType | desc | true | 정렬 |
### Request Body

### Response
```json
[
  {
   "data": {
     "title" : "string",
     "content" : "string",
     "user" : {
         "id": 0 ,
         "name" : "string"
     },
     "postType" : {
          "id" : 0
     },
     "cntVisitor" : 1111,
     "cntAccuVisitor" : 11,
     "tags" : [
       {
          "id" : 0 ,
          "name" : "#string0"
       },
       {
          "id" : 1,
          "name" : "#string1"
       },
       {
          "id" : 2,
          "name" : "#string2"
       }
     ],
     "postParent" : {
         "id": 0
     }

   }
  }
]
```

## 게시글 가져오기

| method | url |
| --- | --- |
| GET | `/api/boards/{boardId}` |

### Request cURL
* curl -X GET http://localhost/api/boards/1

### Request Query

### Request Body

### Response
```json
{
   "data": {
     "title" : "string",
     "content" : "string",
     "user" : {
         "id": 0 ,
         "name" : "string"
     },
     "postType" : {
          "id" : 0
     },
     "cntVisitor" : 1111,
     "cntAccuVisitor" : 11,
     "tags" : [
       {
          "id" : 0 ,
          "name" : "#string0"
       },
       {
          "id" : 1,
          "name" : "#string1"
       },
       {
          "id" : 2,
          "name" : "#string2"
       }
     ],
     "postParent" : {
         "id": 0
     }
   }
}
```

## 시리즈 게시글 리스트 가져오기

| method | url |
| --- | --- |
| GET | `/api/boards/series/{postParentId}` |

### Request cURL
* curl -X GET http://localhost/api/boards/1

### Request Query
| Query Name | value | optional | description |
| --- | --- | --- | --- |
| sortType | desc | true | 정렬 |

### Request Body

### Response
```json
[
{
   "data": {
     "title" : "string",
     "content" : "string",
     "user" : {
         "id": 0 ,
         "name" : "string"
     },
     "postType" : {
          "id" : 0
     },
     "cntVisitor" : 1111,
     "cntAccuVisitor" : 11,
     "tags" : [
       {
          "id" : 0 ,
          "name" : "#string0"
       },
       {
          "id" : 1,
          "name" : "#string1"
       },
       {
          "id" : 2,
          "name" : "#string2"
       }
     ],
     "postParent" : {
         "id": 0
     }
   }
}
]
```
 5. [GET `/api/boards/type/{postType}`](#종류별-게시글-리스트-가져오기)

## 종류별 게시글 리스트 가져오기

| method | url |
| --- | --- |
| GET | `/api/boards/series/{postParentId}` |

### Request cURL
* curl -X GET http://localhost/api/boards/series/1

### Request Query
| Query Name | value | optional | description |
| --- | --- | --- | --- |
| sortType | desc | true | 정렬 |

### Request Body

### Response
```json
[
 {
   "data": {
     "title" : "string",
     "content" : "string",
     "user" : {
         "id": 0 ,
         "name" : "string"
     },
     "postType" : {
          "id" : 0
     },
     "cntVisitor" : 1111,
     "cntAccuVisitor" : 11,
     "tags" : [
       {
          "id" : 0 ,
          "name" : "#string0"
       },
       {
          "id" : 1,
          "name" : "#string1"
       },
       {
          "id" : 2,
          "name" : "#string2"
       }
     ],
     "postParent" : {
         "id": 0
     }
   }
 }
]
```
 6. [POST `/api/boards`](#게시글-등록)
## 게시글 등록

| method | url |
| --- | --- |
| GET | `/api/boards` |

### Request cURL
* curl -X POST http://localhost/api/boards
* --header 'Content-Type: application/json'
* --data-raw '{
  "name": "haha"
}'

### Request Query

### Request Body
Content-Type: application/x-www-form-urlencoded;charset=utf-8

### Response
```json
{
   "data": {
     "id":0,
     "createdTime":"string",
     "modifiedTime":"string"
   }
}
```

## 게시글 삭제

| method | url |
| --- | --- |
| DELETE | `/api/boards/{boardId}` |

## Request cURL

```shell script
curl --location --request DELETE 'http://localhost:8080/api/boards/1'
```

### Request

### Response

