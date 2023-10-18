## 1. 회원 가입 API
### Request
- **엔드포인트:** `POST /api/v1/users/join`

- **Request Body:**
    ```json
    {
        "userName" : "tester",
        "password" : "jooany!Test123",
        "nickname" : "테스터"
    }
    ```
    - `userName` (String, 필수)
      - 사용자의 아이디로, 4자 이상 10자 이하여야 합니다.
      - 영문자와 숫자로만 구성되어야 합니다.

    - `password` (String, 필수)
      - 사용자의 비밀번호로, 4자 이상 15자 이하여야 합니다.
      - 대문자, 소문자, 숫자, 특수문자 중 적어도 하나씩을 포함해야 합니다.

    - `nickname` (String, 필수)
      - 사용자의 닉네임으로, 2자 이상 10자 이하여야 합니다.
      - 한글, 영문자, 숫자, 특수문자(_)만으로 구성되어야 합니다.
### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": {
            "id": 15,
            "userName": "jooany3",
            "userRole": "USER"
        }
    }
    ```

## 2. 로그인 API
### Request

- **엔드포인트:** `POST /api/v1/users/login`

- **Request Body:**
    ```json
    {
        "userName" : "tester",
        "password" : "jooany!Test123"
    }
    ```
    - `userName` (String, 필수)
      - 사용자의 아이디입니다.

    - `password` (String, 필수)
      - 사용자의 비밀번호입니다.

### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": {
            "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyTmFtZSI6Impvb2FueTIiLCJpYXQiOjE2OTc2NKEyNTgsImV4cCI6MTY5NzY1ODQ1OH0.Lni9RYZKB98nYnPXpNW_QXP_8NkgtjBRnj_jN2P582o",
            "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyTmFtZSI6Impvb2FueTIiLCJpYXQiOjE2OTc2NKEyNTgsImV4cCI6MTcwMDI0MzI1OH0.yKaaUvud05ZLMbv6Ew7kCoZp_T8FQRw4y8K2TUO3z0g"
        }
    }
    ```

## 3. 비밀번호 변경 API
### Request
- **엔드포인트:** `POST /api/v1/users/updatePw`

- **Headers:**
  - `Authorization`: Bearer Token [AccessToken]
  
- **Request Body:**
    ```json
    {
        "beforePw": "string",
        "afterPw": "string"
    }
    ```
    - `beforePw` (String, 필수)
      - 이전 비밀번호입니다.
	  - 비어있을 수 없습니다.

    - `afterPw` (String, 필수)
      - 새로운 비밀번호입니다.
      - 4자 이상 15자 이하여야 합니다.
      - 대문자, 소문자, 숫자, 특수문자 중 적어도 하나씩을 포함해야 합니다.

### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": null
    }
    ```

## 4. 닉네임 변경 API

### Request
- **엔드포인트:** `POST /api/v1/users/updateNick`

- **Headers:**
  - `Authorization`: Bearer Token [AccessToken]
  
- **Request Body:**
    ```json
    {
        "nickname": "string"
    }
    ```
    - `nickname` (String, 필수)
      - 2자 이상 10자 이하여야 합니다.
	  - 한글, 영문자, 숫자, 특수문자(_)만으로 구성되어야 합니다.

### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": null
    }
    ```

## 5. 토큰 발급 API

### Request
- **엔드포인트:** `POST /api/v1/users/tokens`

- **Headers:**
  - `Authorization`: Bearer Token [AccessToken] b [RefreshToken]

### Response
- 성공 (200 OK)
    ```json
    {
        "resultCode": "SUCCESS",
        "result": {
            "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyTmFtZSI6Impvb2FueTIiLCJpYXQiOjE2OTc2NKEyNTgsImV4cCI6MTY5NzY1ODQ1OH0.Lni9RYZKB98nYnPXpNW_QXP_8NkgtjBRnj_jN2P582o",
            "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyTmFtZSI6Impvb2FueTIiLCJpYXQiOjE2OTc2NKEyNTgsImV4cCI6MTcwMDI0MzI1OH0.yKaaUvud05ZLMbv6Ew7kCoZp_T8FQRw4y8K2TUO3z0g"
        }
    }
    ```

## 6. 회원 탈퇴 API

### Request
- **엔드포인트:** `DELETE /api/v1/users`

- **Headers:**
  - `Authorization`: Bearer Token [AccessToken]


### Response
- 성공 (200 OK)
    ```json
	{
		"resultCode": "SUCCESS",
		"result": null
	}
    ```
