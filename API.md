# API Documentation

## Base URL
The base URL for all API endpoints is: `http://yourserver.com/api`

## Endpoints

### Login
Authenticate a user with a username and password.

| HTTP Method   | POST                |
|---------------|---------------------|
| URL           | `/login`            |
| Headers       | `Content-Type: application/json` |
| Request Body  | `{ "username": "string", "password": "string" }` |
| Success Response | **Status Code:** 200 OK |
| Response Body | `{ "success": true, "message": "Login successful" }` |

**Error Responses:**

- **Status Code:** 400 Bad Request  
  `{ "success": false, "message": "Username and password required" }`
  
- **Status Code:** 401 Unauthorized  
  `{ "success": false, "message": "Invalid username or password" }`
  
- **Status Code:** 500 Internal Server Error  
  `{ "success": false, "message": "Database error" }`

### Save Score
Save or update a user's high score for a specific game.

| HTTP Method   | POST                |
|---------------|---------------------|
| URL           | `/save-score`       |
| Headers       | `Content-Type: application/json` |
| Request Body  | `{ "username": "string", "game": "string", "score": number }` |
| Success Response | **Status Code:** 200 OK |
| Response Body | `{ "success": true, "message": "Score updated successfully" }` |

**Error Responses:**

- **Status Code:** 400 Bad Request  
  `{ "success": false, "message": "Invalid input" }`
  
- **Status Code:** 500 Internal Server Error  
  `{ "success": false, "message": "Database error" }`

### Get All Scores
Retrieve the top 10 high scores for each game.

| HTTP Method   | GET                |
|---------------|---------------------|
| URL           | `/get-all-scores`   |
| Request Parameters | None           |
| Success Response | **Status Code:** 200 OK |
| Response Body | `{ "gameScores": [ { "game": "string", "username": "string", "high_score": number, "rank": number } ] }` |

**Error Response:**

- **Status Code:** 500 Internal Server Error  
  `{ "error": "Failed to fetch scores from database" }`

### Get User Scores
Retrieve all high scores for a specific user across all games.

| HTTP Method   | GET                |
|---------------|---------------------|
| URL           | `/get-user-scores`  |
| Query Parameters | `username` (string) - **Required** |
| Success Response | **Status Code:** 200 OK |
| Response Body | `{ "success": true, "userScores": [ { "game": "string", "high_score": number } ] }` |

**Error Responses:**

- **Status Code:** 400 Bad Request  
  `{ "success": false, "message": "Username required" }`
  
- **Status Code:** 500 Internal Server Error  
  `{ "success": false, "message": "Failed to fetch user scores" }`

## Notes
- All request and response bodies are in JSON format.
- The `Content-Type: application/json` header must be included in all POST requests.
- The `/save-score` endpoint updates the high score based on the game:
  - For the game named `"mine"`, a lower score is better, so it keeps the lowest score.
  - For other games, higher scores are better, so it keeps the highest score.
