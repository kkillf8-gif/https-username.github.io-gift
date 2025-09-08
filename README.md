<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Розыгрыш</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    body { font-family: Arial, sans-serif; background: #f9f9f9; padding: 20px; }
    h1 { text-align: center; }
    table { width: 100%; border-collapse: collapse; margin-top: 20px; }
    th, td { border: 1px solid #ddd; padding: 10px; text-align: center; }
    button { margin-top: 20px; padding: 10px; width: 100%; background: #0088cc; color: white; border: none; cursor: pointer; }
    button:hover { background: #0077b3; }
  </style>
</head>
<body>
  <h1>Розыгрыш участников</h1>
  <table>
    <tr><th>№</th><th>Имя</th></tr>
    <tr><td>1</td><td>@user1</td></tr>
    <tr><td>2</td><td>@user2</td></tr>
    <tr><td>3</td><td>@user3</td></tr>
  </table>
  <button onclick="chooseWinner()">Выбрать победителя</button>
  <p id="result"></p>

  <script>
    function chooseWinner() {
      let rows = document.querySelectorAll("table tr");
      let max = rows.length - 1;
      let winner = Math.floor(Math.random() * max) + 1;
      let name = rows[winner].cells[1].innerText;
      document.getElementById("result").innerText = "🎉 Победитель: " + name;
    }
  </script>
</body>
</html>
