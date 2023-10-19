# 메시지 API
## Common Request
- **Headers:**
  - `Authorization`: Bearer Token
## 1. 메시지 목록 조회 API

### Request
- **엔드포인트:** `GET /api/v1/messages`

- **Parameter:**
- `page` (Integer, 선택)
  - 페이지 번호 (기본값: 0)

- `size` (Integer, 선택)
  - 페이지당 항목 수 (기본값: 10)

### Response

- 성공 (200 OK)

  ```json
  {
    "resultCode": "SUCCESS",
    "result": {
        "content": [
            {
                "id": 6,
                "saleId": 602,
                "title": "기분 좋아지는 무드등",
                "thumbnailImageUrl": "https://bucket-aws-test1.JPG",
                "saleStatus": "SELLING",
                "wasSaleDeleted": false,
                "opponentId": 3,
                "opponentNickname": "ADMIN",
                "lastMessageContent": "TEST!",
                "lastMessageRegisteredAt": "2023-10-05T19:56:24.155+00:00",
                "unreadMessageCount": 0,
                "registeredAt": "2023-08-15T10:02:26.870+00:00"
            },
            {
                "id": 1,
                "saleId": 602,
                "title": "기분 좋아지는 무드등",
                "thumbnailImageUrl": "https://bucket-aws-test1.JPG",
                "saleStatus": "SELLING",
                "wasSaleDeleted": false,
                "opponentId": 2,
                "opponentNickname": "b",
                "lastMessageContent": "앗 죄송해요ㅠㅠ 배터리가 꺼져서 CU로 할게요!!",
                "lastMessageRegisteredAt": "2023-08-15T09:42:31.869+00:00",
                "unreadMessageCount": 1,
                "registeredAt": "2023-08-08T05:15:16.321+00:00"
            }
        ],
        "pageable": {
            "sort": {
                "empty": true,
                "unsorted": true,
                "sorted": false
            },
            "offset": 0,
            "pageSize": 10,
            "pageNumber": 0,
            "paged": true,
            "unpaged": false
        },
        "last": true,
        "totalPages": 1,
        "totalElements": 3,
        "size": 10,
        "number": 0,
        "sort": {
            "empty": true,
            "unsorted": true,
            "sorted": false
        },
        "first": true,
        "numberOfElements": 3,
        "empty": false
    }
  }

## 2. 1:1 메시지 조회 API
### Request
- **엔드포인트:** `POST /api/v1/messages/{messageGroupId}`
- **Parameter:**
	- `messageGroupId` (Long, 필수)
  	  - 조회할 메시지 그룹 ID입니다.
- **Request Body(json):**
    ```json
   {
      "opponentId": 1
   }   
    ```
	- `opponentId` (Long, 필수)
  	  - 상대방의 ID입니다.
### Response
- 성공 (200 OK)
    ```json
    {
       "resultCode": "SUCCESS",
       "result": {
           "isOpponentWithdrawn": false,
           "messageList": [
               {
                   "id": 28,
                   "messageContent": "안녕하세요, 최저 얼마까지 가능해요?",
                   "isSender": true,
                   "wasReadBySender": true,
                   "registeredAt": "2023-08-15T10:02:26.870+00:00"
               },
               {
                   "id": 32,
                   "messageContent": "아 아니에요",
                   "isSender": true,
                   "wasReadBySender": true,
                   "registeredAt": "2023-08-15T10:12:13.616+00:00"
               },
               {
                   "id": 33,
                   "messageContent": "아 아직 안팔렸으면 구매 가능한가요?",
                   "isSender": true,
                   "wasReadBySender": true,
                   "registeredAt": "2023-08-15T10:15:50.763+00:00"
               },
               {
                   "id": 44,
                   "messageContent": "TEST!",
                   "isSender": false,
                   "wasReadBySender": false,
                   "registeredAt": "2023-10-05T19:56:24.155+00:00"
               }
           ]
       }
    }
    ```
## 3. 메시지 전송 API
### Request
- **엔드포인트:** `POST /api/v1/messages`
- **Request Body(json):**
    ```json
   {
      "sellerId": 1,
      "messageContent": "빨리 거래하고 싶습니다.",
      "messageGroupId": 6,
      "opponentId": 3
   }   
    ```
- `sellerId` (Long, 필수)
  - 판매자의 ID입니다.

- `messageContent` (String, 필수, 최대 100자)
  - 전송할 메시지 내용입니다.
- `messageGroupId` (Long)
  - 메시지 그룹 ID입니다.
  - 처음 메시지를 보낸다면, NULL
  - 이미 상대방과 나눈 메시지가 있다면, 필수 지정
- `opponentId` (Long, 필수)
  - 상대방의 ID입니다.
### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": {
            "messageGroupId": 6
        }
    }
    ```
## 4. 전체 메시지 삭제 API
### Request
- **엔드포인트:** `POST /api/v1/messages/delete`

- **Request Body(json):**
    ```json
    {
        "messageGroupId": 6,
        "messageIds" : [28,32,33,44],
        "opponentId": 3
    }
    ```
	- `messageGroupId` (Long, 필수)
	  - 삭제할 메시지 그룹 ID입니다.
	- `messageIds` (List of Long, 필수, 최소 1개)
	  - 삭제할 메시지의 ID들입니다.
	- `opponentId` (Long, 필수)
	  - 상대방의 ID입니다.	  

### Response
- 성공 (200 OK)
    ```json
    {
      "resultCode": "SUCCESS",
      "result": null
    }
    ```