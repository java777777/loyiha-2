<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kichik Sayt</title>
    <style>
        /* Umumiy stillar */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f6f9;
            color: #333;
            line-height: 1.6;
        }

        /* 1. NAVBAR SECTION */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: #ffffff;
            padding: 15px 10%;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .navbar .logo {
            font-size: 24px;
            font-weight: bold;
            color: #3498db;
            text-decoration: none;
        }

        .nav-links {
            list-style: none;
            display: flex;
        }

        .nav-links li {
            margin-left: 20px;
        }

        .nav-links a {
            text-decoration: none;
            color: #555;
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #3498db;
        }

        /* 2. HEADER SECTION */
        .header {
            background: linear-gradient(135deg, #3498db, #2c3e50);
            color: white;
            text-align: center;
            padding: 80px 20px;
        }

        .header h1 {
            font-size: 40px;
            margin-bottom: 15px;
        }

        .header p {
            font-size: 18px;
            max-width: 600px;
            margin: 0 auto 25px auto;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            background-color: #e74c3c;
            color: white;
            padding: 10px 25px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background 0.3s;
        }

        .btn:hover {
            background-color: #c0392b;
        }

        /* 3. CARDS SECTION */
        .main-container {
            padding: 60px 10%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 40px;
            font-size: 28px;
            color: #2c3e50;
        }

        .card-wrapper {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card-img {
            width: 100%;
            height: 200px;
            background-color: #bdc3c7; /* Rasm o'rniga vaqtincha rang */
            display: flex;
            align-items: center;
            justify-content: center;
            color: #7f8c8d;
            font-weight: bold;
        }

        .card-content {
            padding: 20px;
        }

        .card-content h3 {
            margin-bottom: 10px;
            color: #2c3e50;
        }

        .card-content p {
            font-size: 14px;
            color: #7f8c8d;
            margin-bottom: 15px;
        }

        /* 4. FOOTER SECTION */
        .footer {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <!-- 1. NAVBAR -->
    <nav class="navbar">
        <a href="#" class="logo">mening saytim</a>
        <ul class="nav-links">
            <li><a href="#">Bosh sahifa</a></li>
            <li><a href="#">Xizmatlar</a></li>
            <li><a href="#">Biz haqimizda</a></li>
            <li><a href="#">Aloqa</a></li>
        </ul>
    </nav>

    <!-- 2. HEADER -->
    <header class="header">
        <h1>kichik sayt loyihasiga hush kelibsz</h1>
    <p>bu sayt veb saytlar yaratish boshqa xizmatlar uchun yaratildi </p>
        <a href="#" class="btn">Batafsil ma'lumot</a>
    </header>

    <!-- 3. CARDS SECTION -->
    <main class="main-container">
        <h2 class="section-title">Bizning Xizmatlar</h2>
        
        <div class="card-wrapper">
            <!-- Card 1 -->
            <div class="card">
                <div class="card-img">Rasm joyi 1</div>
                <div class="card-content">
                    <h3>Veb Dasturlash</h3>
                    <p>Zamonaviy va tez ishlovchi veb-saytlarni noldan boshlab tayyorlab beramiz.</p>
                    <a href="#" style="color: #3498db; text-decoration: none; font-weight: bold;">Ko'proq...</a>
                </div>
            </div>

            <!-- Card 2 -->
            <div class="card">
                <div class="card-img">Rasm joyi 2</div>
                <div class="card-content">
                    <h3>UI/UX Dizayn</h3>
                    <p>Foydalanuvchilar uchun qulay va chiroyli interfeys dizaynlarini chizamiz.</p>
                    <a href="#" style="color: #3498db; text-decoration: none; font-weight: bold;">Ko'proq...</a>
                </div>
            </div>

            <!-- Card 3 -->
            <div class="card">
                <div class="card-img">Rasm joyi 3</div>
                <div class="card-content">
                    <h3>SMM & Marketing</h3>
                    <p>Ijtimoiy tarmoqlarda brendingizni taniqli qilishga yordam beramiz.</p>
                    <a href="#" style="color: #3498db; text-decoration: none; font-weight: bold;">Ko'proq...</a>
                </div>
            </div>
        </div>
    </main>

    <!-- 4. FOOTER -->
    <footer class="footer">
        <p>&copy; 2026 Kichik Sayt. Barcha huquqlar himoyalangan.</p>
    </footer>

</body>
</html>
