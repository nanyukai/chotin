<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>名前入り提灯 注文フォーム</title>
<style>
  body {
    font-family: sans-serif;
    background: #faf7f0;
    padding: 20px;
  }
  h1 {
    text-align: center;
    color: #d64545;
  }
  form {
    max-width: 500px;
    margin: 0 auto;
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
  }
  label {
    font-weight: bold;
    display: block;
    margin-top: 15px;
  }
  input, select, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 5px;
    border-radius: 5px;
    border: 1px solid #ccc;
  }
  button {
    width: 100%;
    padding: 12px;
    margin-top: 20px;
    background: #d64545;
    color: white;
    border: none;
    border-radius: 5px;
    font-size: 16px;
  }
  button:hover {
    background: #b73737;
  }
</style>
</head>
<body>

<h1>名前入り提灯 注文フォーム</h1>

<form id="orderForm">
  <label>お名前（注文者）</label>
  <input type="text" name="customerName" required>

  <label>メールアドレス</label>
  <input type="email" name="email" required>

  <label>電話番号</label>
  <input type="tel" name="tel">

  <label>提灯の種類</label>
  <select name="type" required>
    <option value="">選択してください</option>
    <option value="丸型（小）">丸型（小）</option>
    <option value="丸型（大）">丸型（大）</option>
    <option value="長型（小）">長型（小）</option>
    <option value="長型（大）">長型（大）</option>
  </select>

  <label>入れる名前（提灯に書く文字）</label>
  <input type="text" name="lanternName" required>

  <label>フォント（書体）</label>
  <select name="font">
    <option value="楷書">楷書</option>
    <option value="行書">行書</option>
    <option value="ゴシック">ゴシック</option>
    <option value="明朝">明朝</option>
  </select>

  <label>数量</label>
  <input type="number" name="quantity" min="1" value="1" required>

  <label>備考（希望や相談など）</label>
  <textarea name="note" rows="4"></textarea>

  <button type="submit">注文内容を送信</button>
</form>

<script>
document.getElementById("orderForm").addEventListener("submit", function(e) {
  e.preventDefault();
  alert("注文を受け付けました！\n担当者よりご連絡いたします。");
});
</script>

</body>
</html>
