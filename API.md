# API 문서

## 기본 URL
모든 API 엔드포인트의 기본 URL: `http://yourserver.com/api`

## 엔드포인트

### 로그인
사용자 이름과 비밀번호로 사용자를 인증합니다.

| HTTP 메소드  | POST                |
|--------------|---------------------|
| URL          | `/login`            |
| 헤더         | `Content-Type: application/json` |
| 요청 본문    | `{ "username": "string", "password": "string" }` |
| 성공 응답    | **상태 코드:** 200 OK |
| 응답 본문    | `{ "success": true, "message": "Login successful" }` |

**오류 응답:**

- **상태 코드:** 400 Bad Request  
  `{ "success": false, "message": "Username and password required" }`
  
- **상태 코드:** 401 Unauthorized  
  `{ "success": false, "message": "Invalid username or password" }`
  
- **상태 코드:** 500 Internal Server Error  
  `{ "success": false, "message": "Database error" }`

### 점수 저장
특정 게임에 대한 사용자의 최고 점수를 저장하거나 업데이트합니다.

| HTTP 메소드  | POST                |
|--------------|---------------------|
| URL          | `/save-score`       |
| 헤더         | `Content-Type: application/json` |
| 요청 본문    | `{ "username": "string", "game": "string", "score": number }` |
| 성공 응답    | **상태 코드:** 200 OK |
| 응답 본문    | `{ "success": true, "message": "Score updated successfully" }` |

**오류 응답:**

- **상태 코드:** 400 Bad Request  
  `{ "success": false, "message": "Invalid input" }`
  
- **상태 코드:** 500 Internal Server Error  
  `{ "success": false, "message": "Database error" }`

### 전체 점수 조회
각 게임에 대한 상위 10개의 점수를 조회합니다.

| HTTP 메소드  | GET                |
|--------------|---------------------|
| URL          | `/get-all-scores`   |
| 요청 매개변수 | 없음               |
| 성공 응답    | **상태 코드:** 200 OK |
| 응답 본문    | `{ "gameScores": [ { "game": "string", "username": "string", "high_score": number, "rank": number } ] }` |

**오류 응답:**

- **상태 코드:** 500 Internal Server Error  
  `{ "error": "Failed to fetch scores from database" }`

### 사용자 점수 조회
특정 사용자의 모든 게임에 대한 최고 점수를 조회합니다.

| HTTP 메소드  | GET                |
|--------------|---------------------|
| URL          | `/get-user-scores`  |
| 쿼리 매개변수 | `username` (string) - **필수** |
| 성공 응답    | **상태 코드:** 200 OK |
| 응답 본문    | `{ "success": true, "userScores": [ { "game": "string", "high_score": number } ] }` |

**오류 응답:**

- **상태 코드:** 400 Bad Request  
  `{ "success": false, "message": "Username required" }`
  
- **상태 코드:** 500 Internal Server Error  
  `{ "success": false, "message": "Failed to fetch user scores" }`

## 참고 사항
- 모든 요청 및 응답 본문은 JSON 형식입니다.
- 모든 POST 요청에는 `Content-Type: application/json` 헤더가 포함되어야 합니다.
- `/save-score` 엔드포인트는 게임에 따라 최고 점수를 업데이트합니다:
  - 게임 이름이 `"mine"`인 경우 낮은 점수가 더 좋으므로 가장 낮은 점수를 유지합니다.
  - 다른 게임의 경우 높은 점수가 더 좋으므로 가장 높은 점수를 유지합니다.
