# -number-guess-game/
│
├── index.php       # 게임 화면
├── game.php        # 게임 로직 (PHP)
├── db.php          # DB 연결
└── style.css       # 스타일

CREATE DATABASE game;
USE game;

CREATE TABLE scores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    player_name VARCHAR(100) NOT NULL,
    score INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
<?php
$host = 'localhost'; // DB 서버
$dbname = 'game';    // DB 이름
$username = 'root';  // MySQL 사용자명
$password = '';      // MySQL 비밀번호 (XAMPP 기본 비밀번호 없음)

try {
    $pdo = new PDO("mysql:host=$host;dbname=$dbname", $username, $password);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    echo 'DB 연결 실패: ' . $e->getMessage();
}
?>
<?php
session_start();

include 'db.php';

// 게임 초기화
if (!isset($_SESSION['number'])) {
    $_SESSION['number'] = rand(1, 100);  // 1부터 100까지 랜덤 숫자
    $_SESSION['attempts'] = 0;            // 시도 횟수 초기화
}

// 게임 종료 처리
if (isset($_GET['end_game'])) {
    $name = $_GET['name'] ?? 'Player';
    $score = $_SESSION['attempts'];

    // 점수 기록
    $query = "INSERT INTO scores (player_name, score) VALUES (:name, :score)";
    $stmt = $pdo->prepare($query);
    $stmt->execute(['name' => $name, 'score' => $score]);

    // 세션 종료
    session_unset();
    session_destroy();

    header("Location: index.php?game_over=true");
    exit();
}

// 숫자 맞추기
$message = "";
if (isset($_POST['guess'])) {
    $guess = (int)$_POST['guess'];
    $_SESSION['attempts']++;

    if ($guess < $_SESSION['number']) {
        $message = "너무 낮습니다!";
    } elseif ($guess > $_SESSION['number']) {
        $message = "너무 높습니다!";
    } else {
        $message = "축하합니다! 숫자를 맞추셨습니다!";
        header("Location: game.php?end_game=true&name=" . urlencode($_POST['name']));
        exit();
    }
}
?>
<?php
include 'db.php';

// 게임 종료 후 점수 표시
$game_over = isset($_GET['game_over']) ? true : false;

// 이전에 기록된 점수 가져오기
$query = "SELECT * FROM scores ORDER BY score ASC LIMIT 10";
$stmt = $pdo->query($query);
$scores = $stmt->fetchAll(PDO::FETCH_ASSOC);
?>

<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>숫자 맞추기 게임</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>숫자 맞추기 게임</h1>

    <?php if ($game_over): ?>
        <h2>게임 종료!</h2>
        <p>당신의 점수는 <?= $_GET['score'] ?>점입니다.</p>
    <?php else: ?>
        <p>게임을 시작하려면 아래 버튼을 클릭하세요.</p>
        <a href="game.php">게임 시작</a>
    <?php endif; ?>

    <h2>Top 10 점수</h2>
    <table>
        <tr>
            <th>순위</th>
            <th>이름</th>
            <th>점수</th>
        </tr>
        <?php foreach ($scores as $index => $score): ?>
        <tr>
            <td><?= $index + 1 ?></td>
            <td><?= $score['player_name'] ?></td>
            <td><?= $score['score'] ?></td>
        </tr>
        <?php endforeach; ?>
    </table>
</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>숫자 맞추기 게임</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>숫자 맞추기 게임</h1>

    <form method="POST">
        <label for="guess">1부터 100까지의 숫자를 입력하세요:</label>
        <input type="number" name="guess" id="guess" required min="1" max="100">
        <button type="submit">제출</button>
    </form>

    <p><?= $message ?></p>

    <a href="game.php?end_game=true&name=<?= urlencode('Player') ?>">게임 종료</a>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 20px;
    background-color: #f4f4f9;
}

h1 {
    text-align: center;
}

form {
    text-align: center;
}

input {
    padding: 5px;
    font-size: 16px;
}

button {
    background-color: #28a745;
    color: white;
    padding: 5px 15px;
    border: none;
    cursor: pointer;
}

button:hover {
    background-color: #218838;
}

table {
    width: 100%;
    margin-top: 20px;
    border-collapse: collapse;
}

table th, table td {
    border: 1px solid #ddd;
    padding: 8px;
    text-align: center;
}

table th {
    background-color: #f4f4f9;
}
