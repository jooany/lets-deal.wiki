## API 명세서

### 1. 회원 가입 API

- **엔드포인트:** `POST /join`

- **요청 예시:**
    ```json
    {
      "userName": "exampleUser",
      "password": "Password123!",
      "nickname": "JohnDoe"
    }
    ```

- **요청 파라미터:**
    - `userName` (String, 필수)
      - 사용자의 아이디로, 4자 이상 10자 이하여야 합니다.
      - 영문자와 숫자로만 구성되어야 합니다.

    - `password` (String, 필수)
      - 사용자의 비밀번호로, 4자 이상 15자 이하여야 합니다.
      - 대문자, 소문자, 숫자, 특수문자 중 적어도 하나씩을 포함해야 합니다.

    - `nickname` (String, 필수)
      - 사용자의 닉네임으로, 2자 이상 10자 이하여야 합니다.
      - 한글, 영문자, 숫자, 특수문자(_)만으로 구성되어야 합니다.

- **응답 예시:**
    ```json
    {
      "data": {
        "userName": "exampleUser",
        "nickname": "JohnDoe"
      },
      "message": "회원 가입이 성공적으로 완료되었습니다.",
      "success": true
    }
    ```

### 2. 로그인 API

- **엔드포인트:** `POST /login`

- **요청 예시:**
    ```json
    {
      "userName": "exampleUser",
      "password": "Password123!"
    }
    ```

- **요청 파라미터:**
    - `userName` (String, 필수)
      - 사용자의 아이디입니다.

    - `password` (String, 필수)
      - 사용자의 비밀번호입니다.

- **응답 예시:**
    ```json
    {
      "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
      },
      "message": "로그인에 성공했습니다.",
      "success": true
    }


    ```