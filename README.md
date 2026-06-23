<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EXP-Store13 | Jasa Desain & Ketik Profesional</title>
    <style>
        /* CSS Styling */
        :root {
            --primary-blue: #0044cc;
            --secondary-blue: #007bff;
            --dark-bg: #1a1a1a;
            --light-bg: #f4f7f6;
            --white: #ffffff;
            --text-dark: #333333;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--light-bg);
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* Header / Hero Section */
        header {
            background: linear-gradient(135deg, var(--dark-bg) 0%, #001a4d 100%);
            color: var(--white);
            padding: 80px 20px;
            text-align: center;
        }

        header h1 {
            font-size: 3rem;
            margin-bottom: 10px;
            letter-spacing: 2px;
        }
        
        header h1 span {
            color: var(--secondary-blue);
        }

        header h2 {
            font-size: 1.8rem;
            font-weight: 400;
            margin-bottom: 20px;
        }

        header p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            font-style: italic;
        }

        .cta-btn {
            background-color: var(--secondary-blue);
            color: var(--white);
            padding: 15px 30px;
            text-decoration: none;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 5px;
            transition: background 0.3s;
            display: inline-block;
        }

        .cta-btn:hover {
            background-color: var(--primary-blue);
        }

        /* Services Section */
        .services-section {
            padding: 60px 20px;
            max-width: 1200px;
            margin: auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            margin-bottom: 40px;
            color: var(--primary-blue);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
        }

        .service-card {
            background: var(--white);
            padding: 30px 20px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            border-top: 5px solid var(--secondary-blue);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-card h3 {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: var(--dark-bg);
        }

        .service-card p {
            font-size: 0.95rem;
            color: #555;
        }

        /* Features Section */
        .features {
            background-color: var(--white);
            padding: 50px 20px;
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
            text-align: center;
        }

        .feature-item {
            flex: 1;
            min-width: 200px;
            font-weight: bold;
            color: var(--primary-blue);
        }

        /* Pricing Banner */
        .pricing-banner {
            background-color: var(--primary-blue);
            color: var(--white);
            text-align: center;
            padding: 40px 20px;
        }

        .pricing-banner h3 {
            font-size: 1.5rem;
        }

        .pricing-banner h2 {
            font-size: 3.5rem;
            margin: 10px 0;
        }

        /* Footer / Contact */
        footer {
            background-color: var(--dark-bg);
            color: var(--white);
            text-align: center;
            padding: 40px 20px 20px;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 40px;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }

        .contact-item {
            font-size: 1rem;
        }

        .contact-item a {
            color: var(--secondary-blue);
            text-decoration: none;
        }

        .footer-bottom {
            border-top: 1px solid #444;
            padding-top: 20px;
            font-size: 0.9rem;
            color: #aaa;
        }
    </style>
</head>
<body>

    <header>
        <h1><span>EXP</span>-Store13</h1>
        <h2>OPEN JASA DESAIN & KETIK</h2>
        <p>"Solusi Cepat, Hasil Hebat!"</p>
        <a href="https://wa.me/628179166613" class="cta-btn" target="_blank">Hubungi Kami via WhatsApp</a>
    </header>

    <section class="features">
        <div class="feature-item">✔️ Desain Profesional</div>
        <div class="feature-item">⏱️ Cepat & Tepat Waktu</div>
        <div class="feature-item">⭐ Hasil Berkualitas</div>
        <div class="feature-item">🔄 Revisi Sampai Puas</div>
    </section>

    <section class="services-section">
        <h2 class="section-title">Layanan Kami</h2>
        <div class="services-grid">
            <div class="service-card">
                <h3>Buat CV</h3>
                <p>Desain profesional, ATS Friendly, menarik & berkesan. Siap lamar kerja!</p>
            </div>
            <div class="service-card">
                <h3>PowerPoint</h3>
                <p>Presentasi menarik, profesional, efektif, dan mudah dipahami.</p>
            </div>
            <div class="service-card">
                <h3>Undangan Digital</h3>
                <p>Desain elegan, modern & kekinian. Praktis dan siap dibagikan.</p>
            </div>
            <div class="service-card">
                <h3>Design Undangan</h3>
                <p>Undangan cetak custom, unik, dan berkelas untuk Pernikahan, Ulang Tahun, Aqiqah, dll.</p>
            </div>
            <div class="service-card">
                <h3>Jasa Ketik</h3>
                <p>Ketik cepat, rapi, dan akurat. Cocok untuk Dokumen, Makalah, Laporan, dll.</p>
            </div>
        </div>
    </section>

    <section class="pricing-banner">
        <h3>HARGA TERJANGKAU</h3>
        <h2>Mulai Dari 10.000 SAJA!</h2>
        <p>Kualitas terbaik tidak harus mahal.</p>
    </section>

    <footer>
        <h3 style="margin-bottom: 20px;">More Info Hubungi:</h3>
        <div class="contact-info">
            <div class="contact-item">
                <strong>WhatsApp:</strong> <br>
                <a href="https://wa.me/628179166613" target="_blank">+62 817 9166 613</a>
            </div>
            <div class="contact-item">
                <strong>Email:</strong> <br>
                <a href="mailto:arieilham35@gmail.com">arieilham35@gmail.com</a>
            </div>
            <div class="contact-item">
                <strong>Instagram:</strong> <br>
                Coming Soon
            </div>
        </div>
        <div class="footer-bottom">
            <p>PERCAYAKAN KEPADA EXP STORE, KEPUASAN ANDA PRIORITAS KAMI!</p>
            <p style="margin-top: 10px;">&copy; 2026 EXP-Store13. All rights reserved.</p>
        </div>
    </footer>

</body>
</html>
