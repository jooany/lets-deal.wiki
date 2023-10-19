## 1. 카테고리 목록 조회 API
### Request
- **엔드포인트:** `GET "/api/v1/categories"`
- **Headers:**
  - `Authorization`: Bearer Token [AccessToken]

### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": [
            {
                "id": 3,
                "categoryName": "가구",
                "sortOrder": 1,
                "registeredAt": null,
                "updateAt": null,
                "deletedAt": null
            },
            {
                "id": 4,
                "categoryName": "여성의류",
                "sortOrder": 2,
                "registeredAt": null,
                "updateAt": null,
                "deletedAt": null
            }
        ]
    }
    ```