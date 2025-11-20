<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bihar Exam Prep - BPSC प्रीलिम्स, मेन्स और इंटरव्यू तैयारी</title>
    <meta name="description" content="BPSC प्रीलिम्स, GS1, GS2, निबंध और इंटरव्यू की संपूर्ण तैयारी। बिहार एक्जाम के लिए विशेष अध्ययन सामग्री।">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* Reset और Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #2563eb;
            --primary-dark: #1d4ed8;
            --secondary: #7c3aed;
            --accent: #f59e0b;
            --success: #10b981;
            --danger: #ef4444;
            --dark: #1e293b;
            --darker: #0f172a;
            --light: #f8fafc;
            --gray: #64748b;
            --news: #dc2626;
        }

        body {
            font-family: 'Inter', sans-serif;
            line-height: 1.7;
            color: var(--dark);
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Header Styles */
        header {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 30px rgba(0,0,0,0.1);
            border-bottom: 1px solid rgba(255,255,255,0.2);
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .logo-icon {
            width: 55px;
            height: 55px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 1.4rem;
            box-shadow: 0 4px 15px rgba(37, 99, 235, 0.3);
        }

        .logo-text h1 {
            color: var(--darker);
            font-size: 2rem;
            font-weight: 800;
            margin-bottom: 0.2rem;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .logo-text p {
            color: var(--gray);
            font-size: 0.9rem;
            font-weight: 500;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2.5rem;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            padding: 0.7rem 1.5rem;
            border-radius: 50px;
            transition: all 0.3s ease;
            position: relative;
        }

        .nav-links a:hover {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(37, 99, 235, 0.3);
        }

        .nav-links a.active {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
        }

        /* Hero Section */
        .hero {
            padding: 160px 5% 100px;
            text-align: center;
            color: white;
            position: relative;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 800"><path fill="rgba(255,255,255,0.05)" d="M0,0 Q600,150 1200,0 L1200,800 Q600,650 0,800 Z"/></svg>') no-repeat bottom;
        }

        .hero-content h1 {
            font-size: 4rem;
            font-weight: 800;
            margin-bottom: 1.5rem;
            text-shadow: 2px 4px 8px rgba(0,0,0,0.3);
            background: linear-gradient(135deg, #fff 0%, #e2e8f0 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-content p {
            font-size: 1.5rem;
            margin-bottom: 2.5rem;
            opacity: 0.9;
            font-weight: 300;
        }

        .cta-buttons {
            display: flex;
            gap: 1.5rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        /* Button Styles */
        .btn {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 15px 35px;
            border-radius: 50px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            font-size: 1.1rem;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(37, 99, 235, 0.4);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            color: white;
            border: 2px solid rgba(255,255,255,0.3);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-3px);
        }

        /* Quick Links Section */
        .quick-links {
            padding: 80px 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .quick-links-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin-bottom: 4rem;
        }

        .quick-link-card {
            background: rgba(255, 255, 255, 0.95);
            padding: 2rem 1.5rem;
            border-radius: 15px;
            text-align: center;
            text-decoration: none;
            color: var(--dark);
            transition: all 0.3s ease;
            border: 1px solid rgba(255,255,255,0.3);
            backdrop-filter: blur(10px);
        }

        .quick-link-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.2);
            background: white;
        }

        .quick-link-icon {
            width: 60px;
            height: 60px;
            margin: 0 auto 1rem;
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
        }

        .quick-link-card h3 {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .quick-link-card p {
            color: var(--gray);
            font-size: 0.9rem;
        }

        /* Exam Sections Grid */
        .exam-sections {
            padding: 80px 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            color: white;
            margin-bottom: 4rem;
        }

        .section-title h2 {
            font-size: 3rem;
            font-weight: 800;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, #fff 0%, #e2e8f0 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .section-title p {
            font-size: 1.3rem;
            opacity: 0.8;
            font-weight: 300;
        }

        .sections-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
            gap: 2.5rem;
            margin-bottom: 5rem;
        }

        .section-card {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 25px;
            padding: 3rem 2.5rem;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            transition: all 0.4s ease;
            border: 1px solid rgba(255,255,255,0.3);
            backdrop-filter: blur(10px);
            position: relative;
            overflow: hidden;
        }

        .section-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
        }

        .section-card:hover {
            transform: translateY(-15px) scale(1.02);
            box-shadow: 0 30px 60px rgba(0,0,0,0.2);
        }

        .card-icon {
            width: 90px;
            height: 90px;
            margin: 0 auto 2rem;
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: white;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }

        .prelims .card-icon { background: linear-gradient(135deg, var(--success), #059669); }
        .gs1 .card-icon { background: linear-gradient(135deg, var(--primary), var(--primary-dark)); }
        .gs2 .card-icon { background: linear-gradient(135deg, var(--secondary), #6d28d9); }
        .essay .card-icon { background: linear-gradient(135deg, var(--accent), #d97706); }
        .interview .card-icon { background: linear-gradient(135deg, #8b5cf6, #7c3aed); }
        .news .card-icon { background: linear-gradient(135deg, var(--news), #b91c1c); }

        .section-card h3 {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            color: var(--darker);
        }

        .section-card p {
            color: var(--gray);
            margin-bottom: 2rem;
            line-height: 1.8;
            font-size: 1.1rem;
        }

        .features-list {
            text-align: left;
            margin-bottom: 2.5rem;
        }

        .features-list li {
            margin-bottom: 0.8rem;
            padding-left: 2rem;
            position: relative;
            color: var(--dark);
            font-weight: 500;
        }

        .features-list li:before {
            content: "✓";
            position: absolute;
            left: 0;
            color: var(--success);
            font-weight: bold;
            font-size: 1.1rem;
        }

        .btn-card {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 12px 30px;
            border-radius: 25px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s ease;
            display: inline-block;
            box-shadow: 0 5px 15px rgba(37, 99, 235, 0.3);
        }

        .btn-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(37, 99, 235, 0.4);
        }

        /* Stats Section */
        .stats {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(20px);
            padding: 5rem 5%;
            border-radius: 30px;
            margin: 4rem auto;
            text-align: center;
            color: white;
            border: 1px solid rgba(255,255,255,0.2);
        }

        .stats h2 {
            font-size: 2.5rem;
            margin-bottom: 3rem;
            font-weight: 700;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 3rem;
            margin-top: 2rem;
        }

        .stat-item {
            padding: 2rem;
        }

        .stat-item h3 {
            font-size: 3.5rem;
            font-weight: 800;
            margin-bottom: 0.5rem;
            background: linear-gradient(135deg, #fff, #e2e8f0);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .stat-item p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        /* Features Section */
        .features {
            padding: 100px 5%;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            margin: 5rem 0;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .feature-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 2.5rem;
            border-radius: 20px;
            text-align: center;
            color: white;
            border: 1px solid rgba(255,255,255,0.2);
            transition: all 0.3s ease;
        }

        .feature-item:hover {
            transform: translateY(-10px);
            background: rgba(255, 255, 255, 0.15);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            opacity: 0.9;
        }

        /* Footer */
        footer {
            background: linear-gradient(135deg, var(--darker), #0a0f1c);
            color: white;
            padding: 4rem 5% 2rem;
            margin-top: 5rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            margin-bottom: 3rem;
        }

        .footer-section h3 {
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 700;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.8rem;
        }

        .footer-links a {
            color: #cbd5e1;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-links a:hover {
            color: white;
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }

        .social-links a {
            width: 45px;
            height: 45px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .social-links a:hover {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            transform: translateY(-3px);
        }

        .designer-credit {
            text-align: center;
            padding: 1.5rem;
            background: rgba(255,255,255,0.05);
            border-radius: 15px;
            margin-top: 2rem;
        }

        .designer-credit p {
            color: #94a3b8;
            font-size: 1rem;
        }

        .designer-credit .highlight {
            background: linear-gradient(135deg, var(--accent), #d97706);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 600;
        }

        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: #94a3b8;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                gap: 1.5rem;
            }

            .nav-links {
                gap: 1rem;
                flex-wrap: wrap;
                justify-content: center;
            }

            .hero-content h1 {
                font-size: 2.8rem;
            }

            .sections-grid {
                grid-template-columns: 1fr;
            }

            .section-card {
                padding: 2rem;
            }

            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }

            .btn {
                width: 100%;
                max-width: 300px;
                justify-content: center;
            }

            .quick-links-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 480px) {
            .quick-links-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="navbar">
            <div class="logo">
                <div class="logo-icon">
                    <i class="fas fa-graduation-cap"></i>
                </div>
                <div class="logo-text">
                    <h1>Bihar Exam Prep</h1>
                    <p>BPSC Success Pathway</p>
                </div>
            </div>
            <ul class="nav-links">
                <li><a href="#home" class="active"><i class="fas fa-home"></i> होम</a></li>
                <li><a href="#quick-links"><i class="fas fa-rocket"></i> त्वरित एक्सेस</a></li>
                <li><a href="#sections"><i class="fas fa-layer-group"></i> सेक्शन</a></li>
                <li><a href="#features"><i class="fas fa-star"></i> विशेषताएं</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>BPSC परीक्षा की संपूर्ण तैयारी</h1>
            <p>प्रीलिम्स से लेकर इंटरव्यू तक - एक ही प्लेटफॉर्म पर</p>
            <div class="cta-buttons">
                <a href="#quick-links" class="btn btn-primary">
                    <i class="fas fa-rocket"></i> अभी शुरू करें
                </a>
                <a href="#sections" class="btn btn-secondary">
                    <i class="fas fa-play-circle"></i> सेक्शन देखें
                </a>
            </div>
        </div>
    </section>

    <!-- Quick Links Section -->
    <section class="quick-links" id="quick-links">
        <div class="section-title">
            <h2>त्वरित एक्सेस</h2>
            <p>सीधे अपने पसंदीदा सेक्शन पर जाएं</p>
        </div>
        <div class="quick-links-grid">
            <a href="prelims.html" class="quick-link-card">
                <div class="quick-link-icon" style="background: linear-gradient(135deg, var(--success), #059669);">
                    <i class="fas fa-file-alt"></i>
                </div>
                <h3>प्रीलिम्स</h3>
                <p>MCQ प्रैक्टिस और मॉक टेस्ट</p>
            </a>
            
            <a href="gs1/index.html" class="quick-link-card">
                <div class="quick-link-icon" style="background: linear-gradient(135deg, var(--primary), var(--primary-dark));">
                    <i class="fas fa-landmark"></i>
                </div>
                <h3>जीएस 1</h3>
                <p>इतिहास, भूगोल, संस्कृति</p>
            </a>
            
            <a href="gs2/index.html" class="quick-link-card">
                <div class="quick-link-icon" style="background: linear-gradient(135deg, var(--secondary), #6d28d9);">
                    <i class="fas fa-balance-scale"></i>
                </div>
                <h3>जीएस 2</h3>
                <p>संविधान, शासन, अंतर्राष्ट्रीय संबंध</p>
            </a>
            
            <a href="essay.html" class="quick-link-card">
                <div class="quick-link-icon" style="background: linear-gradient(135deg, var(--accent), #d97706);">
                    <i class="fas fa-edit"></i>
                </div>
                <h3>निबंध</h3>
                <p>लेखन कौशल विकास</p>
            </a>
            
            <a href="interview.html" class="quick-link-card">
                <div class="quick-link-icon" style="background: linear-gradient(135deg, #8b5cf6, #7c3aed);">
                    <i class="fas fa-user-tie"></i>
                </div>
                <h3>इंटरव्यू</h3>
                <p>पर्सनालिटी टेस्ट तैयारी</p>
            </a>
            
            <a href="news.html" class="quick-link-card">
                <div class="quick-link-icon" style="background: linear-gradient(135deg, var(--news), #b91c1c);">
                    <i class="fas fa-newspaper"></i>
                </div>
                <h3>एग्जाम न्यूज़</h3>
                <p>ताज़ा अपडेट और नोटिफिकेशन</p>
            </a>
        </div>
    </section>

    <!-- Exam Sections -->
    <section class="exam-sections" id="sections">
        <div class="section-title">
            <h2>विस्तृत अध्ययन सेक्शन</h2>
            <p>BPSC के सभी चरणों के लिए विस्तृत तैयारी सामग्री</p>
        </div>

        <div class="sections-grid">
            <!-- Prelims Card -->
            <div class="section-card prelims">
                <div class="card-icon">
                    <i class="fas fa-file-alt"></i>
                </div>
                <h3>प्रीलिम्स</h3>
                <p>सामान्य अध्ययन के लिए त्वरित संशोधन और अभ्यास</p>
                <ul class="features-list">
                    <li>विषयवार MCQ प्रैक्टिस</li>
                    <li>त्वरित संशोधन नोट्स</li>
                    <li>मॉक टेस्ट सीरीज</li>
                    <li>करेंट अफेयर्स अपडेट</li>
                </ul>
                <a href="prelims.html" class="btn-card">
                    <i class="fas fa-arrow-right"></i> एक्सप्लोर करें
                </a>
            </div>

            <!-- GS1 Card -->
            <div class="section-card gs1">
                <div class="card-icon">
                    <i class="fas fa-landmark"></i>
                </div>
                <h3>जीएस 1</h3>
                <p>इतिहास, भूगोल, संस्कृति और समाज का गहन अध्ययन</p>
                <ul class="features-list">
                    <li>विस्तृत टॉपिक नोट्स</li>
                    <li>पिछले वर्षों के प्रश्न</li>
                    <li>मानचित्र आधारित अध्ययन</li>
                    <li>बिहार विशेष सामग्री</li>
                </ul>
                <a href="gs1/index.html" class="btn-card">
                    <i class="fas fa-arrow-right"></i> एक्सप्लोर करें
                </a>
            </div>

            <!-- GS2 Card -->
            <div class="section-card gs2">
                <div class="card-icon">
                    <i class="fas fa-balance-scale"></i>
                </div>
                <h3>जीएस 2</h3>
                <p>संविधान, शासन और अंतर्राष्ट्रीय संबंध</p>
                <ul class="features-list">
                    <li>संवैधानिक लेख विश्लेषण</li>
                    <li>शासन व्यवस्था के मुद्दे</li>
                    <li>अंतर्राष्ट्रीय संबंध</li>
                    <li>सामाजिक न्याय विषय</li>
                </ul>
                <a href="gs2/index.html" class="btn-card">
                    <i class="fas fa-arrow-right"></i> एक्सप्लोर करें
                </a>
            </div>

            <!-- Essay Card -->
            <div class="section-card essay">
                <div class="card-icon">
                    <i class="fas fa-edit"></i>
                </div>
                <h3>निबंध</h3>
                <p>मुख्य परीक्षा के लिए निबंध लेखन कौशल विकास</p>
                <ul class="features-list">
                    <li>निबंध लेखन टिप्स</li>
                    <li>मॉडल निबंध</li>
                    <li>विषयवार आइडिया बैंक</li>
                    <li>उत्तर लेखन शैली</li>
                </ul>
                <a href="essay.html" class="btn-card">
                    <i class="fas fa-arrow-right"></i> एक्सप्लोर करें
                </a>
            </div>

            <!-- Interview Card -->
            <div class="section-card interview">
                <div class="card-icon">
                    <i class="fas fa-user-tie"></i>
                </div>
                <h3>इंटरव्यू</h3>
                <p>अंतिम चरण की विशेष तैयारी और मार्गदर्शन</p>
                <ul class="features-list">
                    <li>संभावित प्रश्न</li>
                    <li>पर्सनालिटी टेस्ट टिप्स</li>
                    <li>मॉक इंटरव्यू</li>
                    <li>सफल उम्मीदवारों के अनुभव</li>
                </ul>
                <a href="interview.html" class="btn-card">
                    <i class="fas fa-arrow-right"></i> एक्सप्लोर करें
                </a>
            </div>

            <!-- Exam News Card -->
            <div class="section-card news">
                <div class="card-icon">
                    <i class="fas fa-newspaper"></i>
                </div>
                <h3>एग्जाम न्यूज़</h3>
                <p>ताज़ा अपडेट, नोटिफिकेशन और महत्वपूर्ण सूचनाएं</p>
                <ul class="features-list">
                    <li>BPSC नोटिफिकेशन</li>
                    <li>परीक्षा तिथियाँ</li>
                    <li>सिलेबस अपडेट</li>
                    <li>महत्वपूर्ण सूचनाएं</li>
                </ul>
                <a href="news.html" class="btn-card">
                    <i class="fas fa-arrow-right"></i> एक्सप्लोर करें
                </a>
            </div>
        </div>

        <!-- Stats Section -->
        <div class="stats">
            <h2>हमारी उपलब्धियाँ</h2>
            <div class="stats-grid">
                <div class="stat-item">
                    <h3>500+</h3>
                    <p><i class="fas fa-file-pdf"></i> विषयवार नोट्स</p>
                </div>
                <div class="stat-item">
                    <h3>1000+</h3>
                    <p><i class="fas fa-question-circle"></i> प्रैक्टिस प्रश्न</p>
                </div>
                <div class="stat-item">
                    <h3>50+</h3>
                    <p><i class="fas fa-chart-bar"></i> मॉक टेस्ट</p>
                </div>
                <div class="stat-item">
                    <h3>24/7</h3>
                    <p><i class="fas fa-clock"></i> एक्सेसिबिलिटी</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="section-title">
            <h2>हमारी विशेषताएं</h2>
            <p>क्यों चुनें Bihar Exam Prep को?</p>
        </div>
        <div class="features-grid">
            <div class="feature-item">
                <div class="feature-icon">
                    <i class="fas fa-bolt"></i>
                </div>
                <h3>त्वरित अध्ययन</h3>
                <p>संक्षिप्त और प्रभावी नोट्स</p>
            </div>
            <div class="feature-item">
                <div class="feature-icon">
                    <i class="fas fa-mobile-alt"></i>
                </div>
                <h3>मोबाइल फ्रेंडली</h3>
                <p>कहीं भी, कभी भी पढ़ें</p>
            </div>
            <div class="feature-item">
                <div class="feature-icon">
                    <i class="fas fa-chart-line"></i>
                </div>
                <h3>प्रगति ट्रैकिंग</h3>
                <p>अपनी तैयारी को मॉनिटर करें</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="footer-content">
            <div class="footer-section">
                <h3>Bihar Exam Prep</h3>
                <p>BPSC परीक्षा की संपूर्ण तैयारी का विश्वसनीय स्रोत</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-telegram"></i></a>
                    <a href="#"><i class="fab fa-youtube"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                </div>
            </div>
            
            <div class="footer-section">
                <h3>त्वरित लिंक</h3>
                <ul class="footer-links">
                    <li><a href="#home">होम</a></li>
                    <li><a href="#quick-links">त्वरित एक्सेस</a></li>
                    <li><a href="#sections">अध्ययन सेक्शन</a></li>
                    <li><a href="#features">विशेषताएं</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>संपर्क करें</h3>
                <ul class="footer-links">
                    <li><i class="fas fa-envelope"></i> contact@biharexamprep.com</li>
                    <li><i class="fas fa-phone"></i> +91 XXXXX XXXXX</li>
                    <li><i class="fas fa-map-marker-alt"></i> पटना, बिहार</li>
                </ul>
            </div>
        </div>

        <!-- Designer Credit -->
        <div class="designer-credit">
            <p>Designed with <i class="fas fa-heart" style="color: #ef4444;"></i> by <span class="highlight">Anurag</span></p>
        </div>
        
        <div class="footer-bottom">
            <p>&copy; 2024 Bihar Exam Prep. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Header Background on Scroll
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = 'rgba(255, 255, 255, 0.98)';
                header.style.boxShadow = '0 10px 30px rgba(0,0,0,0.15)';
            } else {
                header.style.background = 'rgba(255, 255, 255, 0.95)';
                header.style.boxShadow = '0 4px 30px rgba(0,0,0,0.1)';
            }
        });

        // Add animation to cards on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all section cards and quick links
        document.querySelectorAll('.section-card, .quick-link-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(30px)';
            card.style.transition = 'all 0.6s ease';
            observer.observe(card);
        });
    </script>
</body>
</html>
