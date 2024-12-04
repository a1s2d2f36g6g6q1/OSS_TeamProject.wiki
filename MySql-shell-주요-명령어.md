

<body>
    <table>
        <thead>
            <tr>
                <th>번호</th>
                <th>명령어</th>
                <th>기능</th>
            </tr>
        </thead>
        <tbody>
<tr>
                <td>1</td>
                <td>\sql</td>
                <td>sql모드로 전환</td>
            </tr>
            <tr>
                <td>2</td>
                <td>\connect root@localhost</td>
                <td>로컬호스트 접속</td>
            </tr>
            <tr>
                <td>3</td>
                <td> mysql -u 아이디 -p 비번</td>
                <td>아이디, 비번으로 연결</td>
            </tr>
            <tr>
                <td>4</td>
                <td>SHOW DATABASES;  </td>
                <td>DB 탐색</td>
            </tr>
<tr>
                <td>5</td>
                <td>USE DB이름;</td>
                <td>DB이름으로 접근</td>
            </tr>
<tr>
                <td>6</td>
                <td>DESCRIBE 테이블이름;</td>
                <td>테이블이름 구성 확인</td>
            </tr>
<tr>
                <td>7</td>
                <td>SELECT * FROM 테이블이름;  </td>
                <td>테이블 이름의 데이터 확인 </td>
            </tr>
<tr>
                <td>8</td>
                <td> DROP TABLE 테이블이름; </td>
                <td> 테이블이름 삭제 </td>
            </tr>
<tr>
                <td>9</td>
                <td> INSERT INTO users (username, password) VALUES ('아이디', '비밀번호');
 </td>
                <td> 아이디와 비밀번호로 유저 생성 </td>
            </tr>
<tr>
                <td>10</td>
                <td> SELECT id FROM users WHERE username = '아이디';
 </td>
                <td> 아이디의 user_id확인 </td>
            </tr>
<tr>
                <td>11</td>
                <td> INSERT INTO scores (user_id, username, game, high_score) VALUES (유저아이디, '아이디', '게임', 점수);
 </td>
                <td> user_id의 아이디에 게임 점수 생성 </td>
            </tr>
<tr>
                <td>12</td>
                <td> + </td>
                <td> + </td>
            </tr>
        </tbody>
    </table>
</body>
</html>

