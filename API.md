<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>API Documentation</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 20px;
        }
        h1, h2 {
            color: #333;
        }
        pre {
            background-color: #f4f4f4;
            padding: 10px;
            border-left: 3px solid #ccc;
            overflow: auto;
        }
        code {
            color: #c7254e;
            background-color: #f9f2f4;
            padding: 2px 4px;
            font-size: 90%;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 20px;
        }
        table, th, td {
            border: 1px solid #ddd;
        }
        th, td {
            padding: 8px;
            text-align: left;
        }
        .status-code {
            font-weight: bold;
        }
    </style>
</head>
<body>
    <h1>API Documentation</h1>

    <h2>Base URL</h2>
    <p>The base URL for all API endpoints is: <code>http://yourserver.com/api</code></p>

    <h2>Endpoints</h2>

    <!-- Login Endpoint -->
    <h3>Login</h3>
    <p>Authenticate a user with a username and password.</p>

    <table>
        <tr>
            <th>HTTP Method</th>
            <td>POST</td>
        </tr>
        <tr>
            <th>URL</th>
            <td><code>/login</code></td>
        </tr>
        <tr>
            <th>Headers</th>
            <td><code>Content-Type: application/json</code></td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <pre>{
    "username": "string",
    "password": "string"
}</pre>
            </td>
        </tr>
        <tr>
            <th>Success Response</th>
            <td>
                <p><span class="status-code">Status Code:</span> 200 OK</p>
                <pre>{
    "success": true,
    "message": "Login successful"
}</pre>
            </td>
        </tr>
        <tr>
            <th>Error Responses</th>
            <td>
                <p><span class="status-code">Status Code:</span> 400 Bad Request</p>
                <pre>{
    "success": false,
    "message": "Username and password required"
}</pre>
                <p><span class="status-code">Status Code:</span> 401 Unauthorized</p>
                <pre>{
    "success": false,
    "message": "Invalid username or password"
}</pre>
                <p><span class="status-code">Status Code:</span> 500 Internal Server Error</p>
                <pre>{
    "success": false,
    "message": "Database error"
}</pre>
            </td>
        </tr>
    </table>

    <!-- Save Score Endpoint -->
    <h3>Save Score</h3>
    <p>Save or update a user's high score for a specific game.</p>

    <table>
        <tr>
            <th>HTTP Method</th>
            <td>POST</td>
        </tr>
        <tr>
            <th>URL</th>
            <td><code>/save-score</code></td>
        </tr>
        <tr>
            <th>Headers</th>
            <td><code>Content-Type: application/json</code></td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <pre>{
    "username": "string",
    "game": "string",      // e.g., "mine" or other game names
    "score": number        // numerical score value
}</pre>
            </td>
        </tr>
        <tr>
            <th>Success Response</th>
            <td>
                <p><span class="status-code">Status Code:</span> 200 OK</p>
                <pre>{
    "success": true,
    "message": "Score updated successfully"
}</pre>
            </td>
        </tr>
        <tr>
            <th>Error Responses</th>
            <td>
                <p><span class="status-code">Status Code:</span> 400 Bad Request</p>
                <pre>{
    "success": false,
    "message": "Invalid input"
}</pre>
                <p><span class="status-code">Status Code:</span> 500 Internal Server Error</p>
                <pre>{
    "success": false,
    "message": "Database error"
}</pre>
            </td>
        </tr>
    </table>

    <!-- Get All Scores Endpoint -->
    <h3>Get All Scores</h3>
    <p>Retrieve the top 10 high scores for each game.</p>

    <table>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td><code>/get-all-scores</code></td>
        </tr>
        <tr>
            <th>Request Parameters</th>
            <td>None</td>
        </tr>
        <tr>
            <th>Success Response</th>
            <td>
                <p><span class="status-code">Status Code:</span> 200 OK</p>
                <pre>{
    "gameScores": [
        {
            "game": "string",
            "username": "string",
            "high_score": number,
            "rank": number
        },
        // ... up to top 10 scores per game
    ]
}</pre>
            </td>
        </tr>
        <tr>
            <th>Error Response</th>
            <td>
                <p><span class="status-code">Status Code:</span> 500 Internal Server Error</p>
                <pre>{
    "error": "Failed to fetch scores from database"
}</pre>
            </td>
        </tr>
    </table>

    <!-- Get User Scores Endpoint -->
    <h3>Get User Scores</h3>
    <p>Retrieve all high scores for a specific user across all games.</p>

    <table>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td><code>/get-user-scores</code></td>
        </tr>
        <tr>
            <th>Query Parameters</th>
            <td>
                <ul>
                    <li><code>username</code> (string) - <strong>Required</strong></li>
                </ul>
            </td>
        </tr>
        <tr>
            <th>Success Response</th>
            <td>
                <p><span class="status-code">Status Code:</span> 200 OK</p>
                <pre>{
    "success": true,
    "userScores": [
        {
            "game": "string",
            "high_score": number
        },
        // ... user's scores for each game
    ]
}</pre>
            </td>
        </tr>
        <tr>
            <th>Error Responses</th>
            <td>
                <p><span class="status-code">Status Code:</span> 400 Bad Request</p>
                <pre>{
    "success": false,
    "message": "Username required"
}</pre>
                <p><span class="status-code">Status Code:</span> 500 Internal Server Error</p>
                <pre>{
    "success": false,
    "message": "Failed to fetch user scores"
}</pre>
            </td>
        </tr>
    </table>

    <h2>Data Models</h2>
    <h3>User Score Object</h3>
    <pre>{
    "game": "string",
    "username": "string",
    "high_score": number,
    "rank": number  // Only in /get-all-scores endpoint
}</pre>

    <h2>Examples</h2>

    <h3>Login Example</h3>
    <p><strong>Request:</strong></p>
    <pre>
POST /login
Content-Type: application/json

{
    "username": "player1",
    "password": "securepassword"
}
    </pre>
    <p><strong>Response:</strong></p>
    <pre>
200 OK

{
    "success": true,
    "message": "Login successful"
}
    </pre>

    <h3>Save Score Example</h3>
    <p><strong>Request:</strong></p>
    <pre>
POST /save-score
Content-Type: application/json

{
    "username": "player1",
    "game": "mine",
    "score": 1500
}
    </pre>
    <p><strong>Response:</strong></p>
    <pre>
200 OK

{
    "success": true,
    "message": "Score updated successfully"
}
    </pre>

    <h3>Get All Scores Example</h3>
    <p><strong>Request:</strong></p>
    <pre>
GET /get-all-scores
    </pre>
    <p><strong>Response:</strong></p>
    <pre>
200 OK

{
    "gameScores": [
        {
            "game": "mine",
            "username": "player2",
            "high_score": 1200,
            "rank": 1
        },
        {
            "game": "mine",
            "username": "player1",
            "high_score": 1500,
            "rank": 2
        },
        // ... more scores
    ]
}
    </pre>

    <h3>Get User Scores Example</h3>
    <p><strong>Request:</strong></p>
    <pre>
GET /get-user-scores?username=player1
    </pre>
    <p><strong>Response:</strong></p>
    <pre>
200 OK

{
    "success": true,
    "userScores": [
        {
            "game": "mine",
            "high_score": 1500
        },
        {
            "game": "another_game",
            "high_score": 3000
        }
    ]
}
    </pre>

    <h2>Error Handling</h2>
    <p>The API uses standard HTTP status codes to indicate the success or failure of an API request. In general:</p>
    <ul>
        <li><strong>2xx Success</strong> - The request was successful.</li>
        <li><strong>4xx Client Error</strong> - There was a problem with the request (e.g., missing parameters, invalid data).</li>
        <li><strong>5xx Server Error</strong> - The server encountered an error processing the request.</li>
    </ul>

    <h2>Notes</h2>
    <ul>
        <li>All request and response bodies are in JSON format.</li>
        <li>The <code>Content-Type: application/json</code> header must be included in all POST requests.</li>
        <li>The <code>/save-score</code> endpoint updates the high score based on the game:
            <ul>
                <li>For the game named <code>"mine"</code>, a lower score is better, so it keeps the lowest score.</li>
                <li>For other games, higher scores are better, so it keeps the highest score.</li>
            </ul>
        </li>
    </ul>
</body>
</html>
