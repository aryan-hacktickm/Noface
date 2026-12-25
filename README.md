# Noface
E-commercial jewellery
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>E-Commercial Jewelleries about India</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400&family=Montserrat:wght@200;300;400;500&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background-color: #faf8f5;
            font-family: 'Montserrat', sans-serif;
            font-weight: 300;
            color: #1f1f1f;
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
        }
        h1, h2, h3, h4, .serif { font-family: 'Cormorant Garamond', serif; font-weight: 400; letter-spacing: 0.02em; }
        a { text-decoration: none; color: inherit; }
        img { max-width: 100%; display: block; }
        .container { max-width: 1440px; margin: 0 auto; padding: 0 40px; }

        /* ====== AUTH GATE ====== */
        .auth-gate {
            position: fixed; top: 0; left: 0;
            width: 100%; height: 100%;
            background: linear-gradient(135deg, #f3ede6 0%, #e6ddd2 100%);
            display: flex; align-items: center; justify-content: center;
            z-index: 1000; overflow-y: auto; padding: 30px 20px;
        }
        .auth-gate.hidden { display: none; }
        .auth-gate::before {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background-image: url('https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?q=80&w=1974&auto=format&fit=crop');
            background-size: cover; background-position: center;
            opacity: 0.18; filter: grayscale(30%);
        }
        .auth-card {
            position: relative; z-index: 2;
            background: #faf8f5; width: 100%; max-width: 460px;
            padding: 55px 45px 45px;
            border: 1px solid #e7d9c4;
            box-shadow: 0 30px 70px rgba(0,0,0,0.12);
        }
        .auth-brand { text-align: center; margin-bottom: 35px; }
        .auth-brand .brand-name {
            font-family: 'Cormorant Garamond', serif;
            font-size: 1.9rem; font-weight: 500;
            letter-spacing: 0.15em; text-transform: uppercase;
            color: #1f1f1f; line-height: 1.3;
        }
        .auth-brand .brand-sub {
            font-size: 0.7rem; letter-spacing: 0.35em;
            text-transform: uppercase; color: #9b7e5c;
            margin-top: 8px; font-weight: 400;
        }
        .auth-brand .brand-divider { width: 50px; height: 1px; background: #b89b7b; margin: 22px auto 0; }

        .auth-tabs { display: flex; margin-bottom: 30px; border-bottom: 1px solid #e7d9c4; }
        .auth-tab {
            flex: 1; text-align: center; padding: 14px 0;
            font-size: 0.75rem; text-transform: uppercase;
            letter-spacing: 0.2em; font-weight: 400;
            color: #9b8c7a; cursor: pointer;
            border-bottom: 2px solid transparent;
            transition: all 0.3s; background: none;
            font-family: 'Montserrat', sans-serif;
        }
        .auth-tab.active { color: #1f1f1f; border-bottom-color: #b89b7b; }

        .auth-panel { display: none; }
        .auth-panel.active { display: block; }
        .auth-panel h3 {
            font-family: 'Cormorant Garamond', serif;
            font-size: 1.7rem; font-weight: 400;
            margin-bottom: 6px; text-align: center;
        }
        .auth-panel .panel-sub {
            text-align: center; font-size: 0.78rem;
            letter-spacing: 0.08em; color: #7a7a7a;
            margin-bottom: 28px;
        }
        .auth-input {
            width: 100%; padding: 15px 16px; margin-bottom: 16px;
            border: 1px solid #d9cfc2; background: transparent;
            font-family: 'Montserrat', sans-serif;
            font-size: 0.85rem; outline: none; color: #1f1f1f;
            transition: border-color 0.3s;
        }
        .auth-input:focus { border-color: #b89b7b; }
        .auth-input::placeholder {
            color: #9b8c7a; font-weight: 300;
            font-size: 0.78rem; letter-spacing: 0.08em;
            text-transform: uppercase;
        }
        .auth-submit {
            width: 100%; padding: 17px;
            background: #1f1f1f; color: #faf8f5;
            border: none; font-size: 0.8rem;
            text-transform: uppercase; letter-spacing: 0.25em;
            cursor: pointer; transition: background 0.3s;
            font-family: 'Montserrat', sans-serif; margin-top: 8px;
        }
        .auth-submit:hover { background: #b89b7b; }
        .auth-error {
            color: #c0392b; font-size: 0.75rem;
            margin-bottom: 14px; display: none;
            text-align: center; letter-spacing: 0.03em;
        }
        .auth-note {
            text-align: center; margin-top: 22px;
            font-size: 0.68rem; letter-spacing: 0.1em;
            color: #9b8c7a; text-transform: uppercase;
        }

        /* ====== MAIN SITE ====== */
        .main-site { display: none; }
        .main-site.visible { display: block; }

        .announcement {
            background-color: #1a1a1a; color: #e7d9c4;
            text-align: center; padding: 10px 0;
            font-size: 0.75rem; letter-spacing: 0.2em;
            text-transform: uppercase; font-weight: 300;
            border-bottom: 1px solid #333;
        }
        .header {
            background-color: #faf8f5; padding: 25px 0;
            border-bottom: 1px solid rgba(0,0,0,0.05);
            position: sticky; top: 0; z-index: 100;
            backdrop-filter: blur(2px);
        }
        .header .container { display: flex; align-items: center; justify-content: space-between; }
        .logo {
            font-family: 'Cormorant Garamond', serif;
            font-size: 1.4rem; font-weight: 500;
            letter-spacing: 0.12em; text-transform: uppercase;
            color: #1f1f1f; line-height: 1.2;
        }
        .logo span {
            font-weight: 300; font-size: 0.7rem;
            display: block; letter-spacing: 0.35em;
            margin-top: 3px; color: #9b7e5c;
        }
        .nav-links {
            display: flex; gap: 36px; font-size: 0.82rem;
            text-transform: uppercase; letter-spacing: 0.15em; font-weight: 400;
        }
        .nav-links a { transition: color 0.3s; position: relative; padding-bottom: 5px; }
        .nav-links a::after {
            content: ''; position: absolute; bottom: 0; left: 0;
            width: 0; height: 1px; background-color: #b89b7b; transition: width 0.3s;
        }
        .nav-links a:hover { color: #b89b7b; }
        .nav-links a:hover::after { width: 100%; }

        .header-icons { display: flex; gap: 20px; font-size: 1.05rem; color: #1f1f1f; align-items: center; }
        .header-icons i { transition: color 0.3s; cursor: pointer; }
        .header-icons i:hover { color: #b89b7b; }

        .user-badge {
            display: flex; align-items: center; gap: 10px;
            font-size: 0.72rem; letter-spacing: 0.05em;
            color: #1f1f1f; margin-left: 8px;
            padding-left: 18px; border-left: 1px solid #e7d9c4;
        }
        .user-badge i { font-size: 0.95rem; color: #b89b7b; }
        .logout-btn {
            background: none; border: none; color: #9b7e5c;
            font-size: 0.68rem; text-transform: uppercase;
            letter-spacing: 0.15em; cursor: pointer;
            text-decoration: underline; text-underline-offset: 4px;
            font-family: 'Montserrat', sans-serif;
        }
        .logout-btn:hover { color: #1f1f1f; }

        .hero {
            position: relative; height: 82vh; min-height: 560px;
            background: linear-gradient(135deg, #f3ede6 0%, #e6ddd2 100%);
            display: flex; align-items: center; overflow: hidden;
        }
        .hero::before {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background-image: url('https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?q=80&w=1974&auto=format&fit=crop');
            background-size: cover; background-position: center 30%;
            opacity: 0.25; filter: grayscale(20%);
        }
        .hero-content {
            position: relative; z-index: 2; max-width: 700px;
            padding: 55px 55px 55px 70px;
            background-color: rgba(250, 248, 245, 0.82);
            backdrop-filter: blur(6px);
            border-left: 2px solid #b89b7b;
            margin-left: 40px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.03);
        }
        .hero-subtitle {
            font-size: 0.85rem; letter-spacing: 0.4em;
            text-transform: uppercase; color: #9b7e5c;
            margin-bottom: 18px; font-weight: 400;
        }
        .hero-title {
            font-size: 3.8rem; font-weight: 400;
            line-height: 1.1; margin-bottom: 22px; color: #1f1f1f;
        }
        .hero-title em { font-style: italic; font-weight: 300; color: #b89b7b; }
        .hero-text {
            font-size: 0.98rem; max-width: 450px; margin-bottom: 36px;
            color: #3a3a3a; letter-spacing: 0.02em; line-height: 1.8;
        }
        .btn {
            display: inline-block; background-color: transparent;
            border: 1px solid #1f1f1f; color: #1f1f1f;
            padding: 15px 40px; font-size: 0.78rem;
            text-transform: uppercase; letter-spacing: 0.25em;
            font-weight: 400; transition: all 0.4s; cursor: pointer;
            font-family: 'Montserrat', sans-serif;
        }
        .btn:hover { background-color: #1f1f1f; color: #faf8f5; border-color: #1f1f1f; }
        .btn-gold { border-color: #b89b7b; color: #b89b7b; }
        .btn-gold:hover { background-color: #b89b7b; color: #1f1f1f; }

        .section-title { text-align: center; margin: 75px 0 55px; }
        .section-title h2 { font-size: 2.6rem; font-weight: 400; margin-bottom: 12px; }
        .section-title .divider { width: 60px; height: 1px; background-color: #b89b7b; margin: 18px auto; }
        .section-title p { font-size: 0.85rem; letter-spacing: 0.2em; text-transform: uppercase; color: #7a7a7a; font-weight: 300; }

        /* ====== JEWELLERY SHOWCASE (clickable links) ====== */
        .product-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 28px; margin-bottom: 40px; }
        .product-card {
            background-color: #ffffff; transition: transform 0.4s, box-shadow 0.4s;
            border: 1px solid rgba(0,0,0,0.03); padding: 18px 18px 28px;
            text-align: center; position: relative; display: block;
        }
        .product-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 30px -10px rgba(0,0,0,0.08);
            border-color: #e7d9c4;
        }
        .product-image {
            background-color: #f5f0ea; margin-bottom: 18px;
            overflow: hidden; aspect-ratio: 1 / 1;
            display: flex; align-items: center; justify-content: center;
        }
        .product-image img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.7s; }
        .product-card:hover .product-image img { transform: scale(1.05); }
        .product-name { font-family: 'Cormorant Garamond', serif; font-size: 1.25rem; font-weight: 500; margin-bottom: 5px; letter-spacing: 0.02em; }
        .product-category { font-size: 0.66rem; text-transform: uppercase; letter-spacing: 0.2em; color: #9b7e5c; margin-bottom: 10px; font-weight: 400; }
        .product-price { font-family: 'Cormorant Garamond', serif; font-size: 1.3rem; font-weight: 400; color: #1f1f1f; letter-spacing: 0.02em; }
        .product-link-hint {
            margin-top: 10px; font-size: 0.6rem; letter-spacing: 0.15em;
            text-transform: uppercase; color: #b89b7b; font-weight: 400;
        }
        .product-link-hint i { font-size: 0.55rem; margin-left: 4px; }

        /* ====== INDIAN SITES SECTION ====== */
        .india-sites { background-color: #f3ede6; padding: 70px 0; margin: 55px 0; border-top: 1px solid #e7d9c4; border-bottom: 1px solid #e7d9c4; }
        .india-sites .section-title { margin-top: 0; }
        .site-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 28px; }
        .site-card {
            background: #ffffff; border: 1px solid #e7d9c4;
            padding: 22px; text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
            display: flex; flex-direction: column; display: block;
        }
        .site-card:hover { transform: translateY(-6px); box-shadow: 0 15px 25px -10px rgba(0,0,0,0.08); }
        .site-image {
            height: 150px; background-size: cover; background-position: center;
            margin-bottom: 16px; border: 1px solid #f0e8dd;
        }
        .site-name { font-family: 'Cormorant Garamond', serif; font-size: 1.4rem; font-weight: 500; margin-bottom: 5px; }
        .site-desc { font-size: 0.78rem; color: #6b6b6b; letter-spacing: 0.03em; margin-bottom: 16px; flex: 1; line-height: 1.6; }
        .site-link {
            display: inline-block; padding: 9px 26px;
            border: 1px solid #b89b7b; color: #b89b7b;
            font-size: 0.66rem; text-transform: uppercase;
            letter-spacing: 0.2em; transition: all 0.3s; align-self: center;
        }
        .site-link:hover { background: #b89b7b; color: #1f1f1f; }

        .banner-split { display: flex; margin: 90px 0; gap: 2px; background-color: #faf8f5; }
        .banner-item {
            flex: 1; background-size: cover; background-position: center;
            min-height: 460px; display: flex; align-items: flex-end;
            padding: 50px 45px; position: relative;
        }
        .banner-item::before {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(to top, rgba(0,0,0,0.45) 0%, rgba(0,0,0,0.05) 100%);
            z-index: 1;
        }
        .banner-content { position: relative; z-index: 2; color: #ffffff; max-width: 350px; }
        .banner-content h3 { font-size: 2.5rem; font-weight: 400; margin-bottom: 12px; text-shadow: 0 2px 10px rgba(0,0,0,0.2); }
        .banner-content p { font-size: 0.85rem; letter-spacing: 0.1em; margin-bottom: 22px; opacity: 0.92; text-shadow: 0 1px 5px rgba(0,0,0,0.2); }
        .banner-content .btn { border-color: #ffffff; color: #ffffff; padding: 12px 28px; }
        .banner-content .btn:hover { background-color: #ffffff; color: #1f1f1f; }

        .editorial { display: flex; align-items: center; gap: 55px; margin: 90px 0; }
        .editorial-image { flex: 1; height: 550px; background-size: cover; background-position: center; border: 1px solid #e7d9c4; }
        .editorial-text { flex: 1; padding-right: 55px; }
        .editorial-text h3 { font-size: 2.6rem; font-weight: 400; margin-bottom: 18px; line-height: 1.2; }
        .editorial-text h3 em { font-style: italic; color: #b89b7b; }
        .editorial-text p { font-size: 0.95rem; margin-bottom: 18px; color: #4a4a4a; line-height: 1.9; letter-spacing: 0.01em; font-weight: 300; }

        .newsletter {
            background-color: #f3ede6; padding: 70px 0;
            text-align: center; margin: 70px 0;
            border-top: 1px solid #e7d9c4; border-bottom: 1px solid #e7d9c4;
        }
        .newsletter h3 { font-size: 2rem; font-weight: 400; margin-bottom: 10px; }
        .newsletter p { font-size: 0.85rem; letter-spacing: 0.1em; color: #6b6b6b; margin-bottom: 30px; }
        .newsletter-form { display: flex; justify-content: center; max-width: 480px; margin: 0 auto; }
        .newsletter-form input {
            flex: 1; padding: 15px 22px; border: 1px solid #b89b7b;
            background-color: transparent; font-family: 'Montserrat', sans-serif;
            font-size: 0.85rem; letter-spacing: 0.05em;
            outline: none; color: #1f1f1f; border-right: none;
        }
        .newsletter-form input::placeholder {
            color: #9b8c7a; font-weight: 300;
            text-transform: uppercase; font-size: 0.7rem; letter-spacing: 0.2em;
        }
        .newsletter-form button {
            background-color: #1f1f1f; color: #faf8f5;
            border: none; padding: 0 40px; font-size: 0.75rem;
            text-transform: uppercase; letter-spacing: 0.2em;
            cursor: pointer; transition: background 0.3s;
            font-family: 'Montserrat', sans-serif; font-weight: 400;
        }
        .newsletter-form button:hover { background-color: #b89b7b; }

        .footer { background-color: #1a1a1a; color: #d9d2c7; padding: 60px 0 28px; }
        .footer-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 36px; margin-bottom: 50px; }
        .footer h4 { font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; font-weight: 500; margin-bottom: 22px; color: #faf8f5; letter-spacing: 0.05em; }
        .footer ul { list-style: none; }
        .footer ul li { margin-bottom: 11px; font-size: 0.8rem; letter-spacing: 0.05em; font-weight: 300; color: #b0a89e; transition: color 0.3s; }
        .footer ul li:hover { color: #e7d9c4; cursor: pointer; }
        .footer-bottom {
            border-top: 1px solid #2a2a2a; padding-top: 28px;
            display: flex; justify-content: space-between;
            font-size: 0.66rem; letter-spacing: 0.15em;
            text-transform: uppercase; color: #7a7a7a; font-weight: 300;
        }
        .social-icons { display: flex; gap: 18px; font-size: 1rem; color: #b0a89e; }
        .social-icons i:hover { color: #e7d9c4; cursor: pointer; }

        @media (max-width: 1100px) {
            .product-grid { grid-template-columns: repeat(2, 1fr); }
            .editorial { flex-direction: column; padding: 0; }
            .editorial-text { padding-right: 0; }
            .editorial-image { width: 100%; height: 420px; }
            .site-grid { grid-template-columns: repeat(2, 1fr); }
        }
        @media (max-width: 800px) {
            .container { padding: 0 20px; }
            .header .container { flex-wrap: wrap; gap: 15px; }
            .nav-links { order: 3; width: 100%; justify-content: center; gap: 22px; flex-wrap: wrap; font-size: 0.72rem; }
            .hero-content { margin-left: 20px; padding: 35px 25px; }
            .hero-title { font-size: 2.8rem; }
            .banner-split { flex-direction: column; }
            .banner-item { min-height: 380px; }
            .footer-grid { grid-template-columns: repeat(2, 1fr); }
            .site-grid { grid-template-columns: 1fr; }
            .user-badge { margin-left: 0; padding-left: 0; border-left: none; }
        }
        @media (max-width: 550px) {
            .product-grid { grid-template-columns: 1fr; }
            .hero-title { font-size: 2.2rem; }
            .newsletter-form { flex-direction: column; }
            .newsletter-form input { border-right: 1px solid #b89b7b; border-bottom: none; }
            .newsletter-form button { padding: 15px; }
            .footer-grid { grid-template-columns: 1fr; }
            .footer-bottom { flex-direction: column; gap: 14px; align-items: center; }
            .auth-card { padding: 40px 28px 35px; }
            .auth-brand .brand-name { font-size: 1.5rem; }
        }
    </style>
</head>
<body>

    <!-- ========== AUTH GATE (appears first) ========== -->
    <div class="auth-gate" id="authGate">
        <div class="auth-card">
            <div class="auth-brand">
                <div class="brand-name">E-Commercial<br>Jewelleries about India</div>
                <div class="brand-sub">Haute Joaillerie · India</div>
                <div class="brand-divider"></div>
            </div>

