<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Newsletter Signup</title>
</head>
<body>
  <h1>Join our newsletter</h1>
  <form method="POST" action="/subscribe">
    <label>
      Full name:
      <input name="name" type="text" required>
    </label><br><br>
    <label>
      Email:
      <input name="email" type="email" required>
    </label><br><br>
    <label>
      <input name="consent" type="checkbox" required>
      I consent to receive emails and agree to the privacy policy.
    </label><br><br>
    <button type="submit">Subscribe</button>
  </form>
</body>
</html>
