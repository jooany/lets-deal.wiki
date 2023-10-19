# 판매 API
### Common Request
- **Headers:**
  - `Authorization`: Bearer Token [AccessToken]

## 1. 판매글 목록 조회 API
- 전체 판매글 목록 조회
- 판매 상태별 판매글 목록 조회
- 검색 키워드별 판매글 목록 조회
- 카테고리별 판매글 목록 조회
- 특정 사용자의 판매글 목록 조회
- 현재 사용자의 판매글 목록 조회
- 현재 사용자가 가격제안한 판매글 목록 조회

### Request
- **엔드포인트:** `GET /api/v1/sales`
- **Parameter:**
    - `saleStatus` (String)
      - 판매 상태입니다.
    - `keyword` (String)
      - 검색 키워드입니다. 
    - `categoryId` (Long)
      - 카테고리 ID 입니다. 
    - `targetedUserName` (String)
      - 특정 사용자의 로그인ID입니다.
    - `currentUserName` (String)
      - 현재 로그인한 사용자의 로그인ID입니다.
    - `isCurrentUserSale` (Boolean)
      - 현재 로그인한 사용자의 판매글 조회인지 아닌지를 나타냅니다.
    - `isCurrentUserOfferedProposal` (Boolean)
      - 현재 로그인한 사용자가 가격제안을 남긴 판매글 조회인지 아닌지를 나타냅니다.
### Response
- 성공 (200 OK)
    ```json 
    {   
        "resultCode": "SUCCESS",
        "result": {
        "content": [
            {
                "id": 54,
                "imageUrl": "https://awsbucket.image2.JPG",
                "title": "주연의 테스트인테리어",
                "sellerPrice": 7000,
                "saleStatus": "SELLING",
                "maxBuyerPrice": 9000,
                "isSeller": false,
                "registeredAt": "2023-06-06T19:50:26.537+00:00",
                "updateAt": null
            },
            {
                "id": 202,
                "imageUrl": "https://awsbucket.image2.JPG",
                "title": "무소음 벽시계 상태 좋음 .",
                "sellerPrice": 6000,
                "saleStatus": "SELLING",
                "maxBuyerPrice": 8000,
                "isSeller": false,
                "registeredAt": "2023-07-26T11:26:04.783+00:00",
                "updateAt": "2023-07-26T11:27:57.805+00:00"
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
        "totalElements": 2,
        "totalPages": 1,
        "last": true,
        "size": 10,
        "number": 0,
        "sort": {
            "empty": true,
            "unsorted": true,
            "sorted": false
        },
        "numberOfElements": 2,
        "first": true,
        "empty": false
    }
}
    ```
## 2. 판매글 상세 조회 API
### Request
- **엔드포인트:** `GET /api/v1/sales/{id}`
- **Parameter:**
	- id (Long, path)
	- 조회할 판매 정보의 ID입니다.
### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": {
            "id": 602,
            "userId": 1,
            "userName": "test",
            "categoryId": 3,
            "categoryName": "가구",
            "images": [
                {
                    "id": 45,
                    "imageUrl": "https://awsbucket.image2.JPG",
                    "sortOrder": 1
                },
                {
                    "id": 46,
                    "imageUrl": "https://awsbucket.image2.JPG",
                    "sortOrder": 2
                }
            ],
           "maxBuyerPrice": null,
            "title": "화이트 트롤리 ",
            "contents": "현재 품절이라 구매도 못해요..",
            "sellerPrice": 6000,
            "saleStatus": "SELLING",
            "registeredAt": "2023-08-03T18:07:21.751+00:00",
            "updateAt": null,
            "isSeller": null
        }
    }
    ```

## 3. 판매글 등록 API
### Request
- **엔드포인트:** `POST /api/v1/sales`
  
- **Request Body(multipart/form-data):**
  - `saleCreateReq` (Object, 필수)
    - JSON 형식의 문자열을 입력해주세요.
    - 예시 : 
      ```json
      {
        "categoryId": 3,
        "title": "갈색 곰인형",
        "contents": "15cm 갈색 곰인형 팝니다. 깨끗해요.",
        "sellerPrice": 20000
      }
      ```
    - `categoryId` (Long, 필수)
      - 카테고리 ID입니다.
    - `title` (String, 필수)
      - 판매 제목입니다. (최대 30자)
    - `contents` (String, 필수)
      - 판매 내용입니다. (최대 300자)
    - `sellerPrice` (Integer)
      - 판매자 희망 가격입니다.
  - `imageFiles` (File, optional)
    - 업로드할 이미지 파일입니다. 3장까지만 등록 가능합니다.

### Response
- 성공 (200 OK)
    ```json
    {
      "resultCode": "SUCCESS",
      "result": null
    }
    ```

## 4. 판매글 수정 API
### Request
- **엔드포인트:** `PATCH /api/v1/sales/{id}`
- **Parameter:**
	- id (Long, path)
	- 수정할 판매글의 ID입니다.
  
- **Request Body(multipart/form-data):**
	- `saleCreateReq` (Object, 필수)
	- JSON 형식의 문자열을 입력해주세요.
	- 예시 : 
    ```json
    {
	  "categoryId": 3,
	  "title": "갈색 곰인형",
	  "contents": "15cm 갈색 곰인형 팝니다. 깨끗해요.",
	  "sellerPrice": 20000
    }
    ```
    - `categoryId` (Long, 필수)
      - 수정할 카테고리 ID입니다.

    - `title` (String, 필수)
      - 판매 제목입니다. (최대 30자)
	  
    - `contents` (String, 필수)
      - 판매 내용입니다. (최대 300자)
	  
    - `sellerPrice` (Integer)
      - 판매자 희망 가격입니다.
	- imageFiles (File, optional)
	  - 업로드할 이미지 파일입니다. 3장까지만 등록 가능합니다.

### Response
- 성공 (200 OK)
    ```json
    {
      "resultCode": "SUCCESS",
      "result": null
    }
    ```

## 5. 판매글 삭제 API
### Request
- **엔드포인트:** `DELETE /api/v1/sales/{id}`
	- id (Long, path)
	  - 삭제할 판매글의 ID입니다.
  
### Response
- 성공 (200 OK)
    ```json
    {
      "resultCode": "SUCCESS",
      "result": null
    }
    ```
## 5. 판매글의 가격제안 목록 조회 API
### Request
- **엔드포인트:** `GET /api/v1/sales/{id}/proposals`
- **Parameter:**
	- `id` (Long, 필수)
  	  - 조회할 판매글의 ID입니다.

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
        "proposalList": {
            "content": [
                    {
                        "id": 2,
                        "saleId": 54,
                        "userId": 1,
                        "userName": "test",
                        "buyerPrice": 4500,
                        "proposalStatus": "REQUESTING",
                        "registeredAt": "2023-07-26T11:26:04.783+00:00",
                        "proposedByCurrentUser": false
                    },
                    {
                        "id": 1,
                        "saleId": 54,
                        "userId": 1,
                        "userName": "test",
                        "buyerPrice": 3000,
                        "proposalStatus": "REQUESTING",
                        "registeredAt": "2023-06-06T19:50:26.537+00:00",
                        "proposedByCurrentUser": false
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
                "totalElements": 5,
                "size": 10,
                "number": 0,
                "sort": {
                    "empty": true,
                    "unsorted": true,
                    "sorted": false
                },
                "first": true,
                "numberOfElements": 5,
                "empty": false
            },
            "myProposalList": []
        }
    }
    ```
## 6. 판매글에 가격제안 등록 API
### Request
- **엔드포인트:** `POST /api/v1/sales/{id}/proposals`
- **Parameter:**
	- `id` (Long, 필수)
  	  - 가격제안을 등록할 판매글의 ID입니다.

- **Request Body(json):**
    ```json
    {
      "buyerPrice": 15000
    }
    ```
	- `buyerPrice` (Integer, 필수)
	  - 구매자가 제안하는 가격입니다.

### Response
- 성공 (200 OK)
    ```json
    {
      "resultCode": "SUCCESS",
      "result": null
    }
    ```
## 7. 판매글에 가격제안 삭제 API
### Request
- **엔드포인트:** `DELETE /api/v1/sales/{id}/proposals/{proposalId}`
- **Parameter:**
	- `id` (Long, 필수)
  	  - 가격제안이 등록된 판매글의 ID입니다.

	- `proposalId` (Long, 필수)
  	  - 삭제할 가격제안의 ID입니다.
### Response
- 성공 (200 OK)
    ```json
    {
      "resultCode": "SUCCESS",
      "result": null
    }
    ```

## 7. 판매글에 가격제안 삭제 API
### Request
- **엔드포인트:** `PATCH /api/v1/sales/{id}/proposals/{proposalId}`
- **Parameter:**
	- `id` (Long, 필수)
  	  - 가격제안이 등록된 판매글의 ID입니다.
	- `proposalId` (Long, 필수)
  	  - 거절 처리할 가격제안의 ID입니다.

### Response
- 성공 (200 OK)
    ```json
    {
      "resultCode": "SUCCESS",
      "result": null
    }
    ```