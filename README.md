<!DOCTYPE html>
<html lang="si">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>BizOrder - ඔබේ Business එක Online ගෙන යන්න</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f5f7fb;
      color: #1f2937;
    }

    /* Navigation */
    nav {
      background: white;
      padding: 18px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 10px rgba(0,0,0,0.08);
    }

    .logo {
      font-size: 25px;
      font-weight: bold;
      color: #2563eb;
    }

    .nav-buttons a {
      text-decoration: none;
      margin-left: 15px;
      padding: 10px 18px;
      border-radius: 8px;
    }

    .login {
      color: #2563eb;
    }

    .register {
      background: #2563eb;
      color: white;
    }

    /* Hero */
    .hero {
      min-height: 600px;
      padding: 80px 8%;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .hero h1 {
      font-size: 48px;
      max-width: 800px;
      margin-bottom: 20px;
    }

    .hero h1 span {
      color: #2563eb;
    }

    .hero p {
      font-size: 18px;
      color: #6b7280;
      max-width: 650px;
      line-height: 1.7;
      margin-bottom: 30px;
    }

    .main-button {
      display: inline-block;
      background: #2563eb;
      color: white;
      text-decoration: none;
      padding: 15px 30px;
      border-radius: 10px;
      font-size: 17px;
      font-weight: bold;
    }

    /* Features */
    .features {
      padding: 70px 8%;
      background: white;
      text-align: center;
    }

    .features h2 {
      font-size: 32px;
      margin-bottom: 40px;
    }

    .feature-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .card {
      padding: 30px 20px;
      background: #f8fafc;
      border-radius: 15px;
      border: 1px solid #e5e7eb;
    }

    .card .icon {
      font-size: 40px;
      margin-bottom: 15px;
    }

    .card h3 {
      margin-bottom: 12px;
    }

    .card p {
      color: #6b7280;
      line-height: 1.6;
    }

    /* Footer */
    footer {
      background: #111827;
      color: white;
      text-align: center;
      padding: 25px;
    }

    /* Mobile */
    @media (max-width: 600px) {
      nav {
        padding: 15px 5%;
      }

      .logo {
        font-size: 20px;
      }

      .nav-buttons a {
        margin-left: 5px;
        padding: 8px 10px;
      }

      .hero {
        padding: 60px 6%;
      }

      .hero h1 {
        font-size: 34px;
      }

      .hero p {
        font-size: 16px;
      }
    }
  </style>
</head>

<body>

  <!-- Navigation -->
  <nav>
    <div class="logo">BizOrder</div>

    <div class="nav-buttons">
      <a href="#" class="login">Login</a>
      <a href="#" class="register">Register</a>
    </div>
  </nav>

  <!-- Hero Section -->
  <section class="hero">
    <h1>
      ඔබේ Business එකට ඔබේම
      <span>Online Shop</span> එකක්
    </h1>

    <p>
      Products online දාන්න, Orders ලබාගන්න සහ Customerගේ order
      විස්තර ඔබේ WhatsApp සහ Email එකට සෘජුවම ලබාගන්න.
    </p>

    <a href="#" class="main-button">
      ඔබේ Business එක පටන් ගන්න 🚀
    </a>
  </section>

  <!-- Features -->
  <section class="features">
    <h2>BizOrder සමඟ ඔබට ලැබෙන දේ</h2>

    <div class="feature-grid">

      <div class="card">
        <div class="icon">🏪</div>
        <h3>ඔබේම Online Shop එක</h3>
        <p>ඔබේ Business එකට වෙනම Online Store එකක් ලබාගන්න.</p>
      </div>

      <div class="card">
        <div class="icon">📦</div>
        <h3>Products පහසුවෙන් Add කරන්න</h3>
        <p>Product photos, prices සහ විස්තර පහසුවෙන් දාන්න.</p>
      </div>

      <div class="card">
        <div class="icon">📱</div>
        <h3>WhatsApp Orders</h3>
        <p>අලුත් Order විස්තර ඔබේ WhatsApp එකට ලබාගන්න.</p>
      </div>

      <div class="card">
        <div class="icon">📧</div>
        <h3>Email Notifications</h3>
        <p>Order details ඔබේ Gmail address එකට ලබාගන්න.</p>
      </div>

      <div class="card">
        <div class="icon">🔒</div>
        <h3>Private & Secure</h3>
        <p>ඔබේ Business සහ Customer දත්ත ආරක්ෂිතව තබාගන්න.</p>
      </div>

      <div class="card">
        <div class="icon">💳</div>
        <h3>Simple Subscription</h3>
        <p>Subscription එකක් ගෙවා ඔබේ Online Shop එක භාවිතා කරන්න.</p>
      </div>

    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2026 BizOrder. All Rights Reserved.</p>
  </footer>

</body>
</html>
