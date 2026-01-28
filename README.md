<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prodigy Pawn - Elite Chess Academy</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            color: #fff;
            overflow-x: hidden;
        }

        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(15, 12, 41, 0.95);
            backdrop-filter: blur(10px);
            padding: 1.5rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3);
        }

        .logo {
            font-size: 2rem;
            font-weight: bold;
            background: linear-gradient(45deg, #f093fb, #f5576c);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { filter: drop-shadow(0 0 5px rgba(240, 147, 251, 0.5)); }
            to { filter: drop-shadow(0 0 20px rgba(245, 87, 108, 0.8)); }
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: #fff;
            text-decoration: none;
            transition: all 0.3s;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(45deg, #f093fb, #f5576c);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .cta-btn {
            background: linear-gradient(45deg, #f093fb, #f5576c);
            padding: 0.75rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            color: #fff;
            font-weight: bold;
            transition: all 0.3s;
        }

        .cta-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(245, 87, 108, 0.4);
        }

        .hero {
            margin-top: 100px;
            padding: 4rem 5%;
            text-align: center;
            position: relative;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            background: linear-gradient(45deg, #fff, #f093fb);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: slideDown 1s ease-out;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero p {
            font-size: 1.5rem;
            color: #ddd;
            margin-bottom: 2rem;
            animation: fadeIn 1.5s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            padding: 4rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .stat-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s;
            animation: float 3s ease-in-out infinite;
        }

        .stat-card:nth-child(2) { animation-delay: 0.5s; }
        .stat-card:nth-child(3) { animation-delay: 1s; }
        .stat-card:nth-child(4) { animation-delay: 1.5s; }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .stat-card:hover {
            transform: translateY(-15px) scale(1.05);
            box-shadow: 0 20px 60px rgba(240, 147, 251, 0.3);
        }

        .stat-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            background: linear-gradient(45deg, #f093fb, #f5576c);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .stat-label {
            color: #ddd;
            margin-top: 0.5rem;
        }

        .testimonials {
            padding: 4rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 3rem;
            text-align: center;
            margin-bottom: 3rem;
            background: linear-gradient(45deg, #fff, #f093fb);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .testimonial-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 2rem;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .testimonial-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            transition: left 0.5s;
        }

        .testimonial-card:hover::before {
            left: 100%;
        }

        .testimonial-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 50px rgba(240, 147, 251, 0.3);
        }

        .testimonial-text {
            font-style: italic;
            margin-bottom: 1.5rem;
            line-height: 1.6;
            color: #e0e0e0;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(45deg, #f093fb, #f5576c);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.5rem;
        }

        .author-info h4 {
            color: #fff;
        }

        .author-info p {
            color: #aaa;
            font-size: 0.9rem;
        }

        .success-stories {
            padding: 4rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .story-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .story-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s;
        }

        .story-card:hover {
            transform: scale(1.05);
            box-shadow: 0 20px 60px rgba(240, 147, 251, 0.4);
        }

        .story-image {
            width: 100%;
            height: 250px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            font-weight: bold;
        }

        .story-content {
            padding: 2rem;
        }

        .story-name {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #fff;
        }

        .rating-change {
            display: flex;
            justify-content: space-between;
            margin-top: 1rem;
        }

        .rating-item {
            text-align: center;
        }

        .rating-label {
            color: #aaa;
            font-size: 0.9rem;
        }

        .rating-value {
            font-size: 1.5rem;
            font-weight: bold;
            background: linear-gradient(45deg, #f093fb, #f5576c);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .cta-section {
            text-align: center;
            padding: 6rem 5%;
            background: linear-gradient(135deg, rgba(240, 147, 251, 0.2), rgba(245, 87, 108, 0.2));
            margin: 4rem 0;
        }

        .cta-section h2 {
            font-size: 3rem;
            margin-bottom: 2rem;
        }

        .cta-section .cta-btn {
            font-size: 1.2rem;
            padding: 1rem 3rem;
        }

        footer {
            background: rgba(15, 12, 41, 0.95);
            padding: 3rem 5%;
            text-align: center;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }

        .footer-links a {
            color: #aaa;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: #f093fb;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .nav-links { display: none; }
            .stats { grid-template-columns: 1fr; }
            .testimonial-grid { grid-template-columns: 1fr; }
            .story-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <nav>
        <div class="logo">♟️ Prodigy Pawn</div>
        <ul class="nav-links">
            <li><a href="#about">About</a></li>
            <li><a href="#testimonials">Reviews</a></li>
            <li><a href="#stories">Success Stories</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
        <a href="#enroll" class="cta-btn">Enroll Now</a>
    </nav>

    <section class="hero">
        <h1>5,000+ Families Trust Prodigy Pawn</h1>
        <p>Unlock Your Chess Potential with Elite Coaching</p>
        <div style="font-size: 1.5rem; margin-top: 2rem;">
            ⭐ 9.8/10 Rating | 1,500+ Reviews | 5,000+ Happy Students
        </div>
    </section>

    <section class="stats">
        <div class="stat-card">
            <div class="stat-icon">👥</div>
            <div class="stat-number">5000+</div>
            <div class="stat-label">Students Enrolled</div>
        </div>
        <div class="stat-card">
            <div class="stat-icon">⏱️</div>
            <div class="stat-number">750,000+</div>
            <div class="stat-label">Class Hours Delivered</div>
        </div>
        <div class="stat-card">
            <div class="stat-icon">🏆</div>
            <div class="stat-number">60+</div>
            <div class="stat-label">Titled Coaches</div>
        </div>
        <div class="stat-card">
            <div class="stat-icon">⭐</div>
            <div class="stat-number">450+</div>
            <div class="stat-label">FIDE Rated Students</div>
        </div>
    </section>

    <section class="testimonials" id="testimonials">
        <h2 class="section-title">What Students & Parents Say</h2>
        <div class="testimonial-grid">
            <div class="testimonial-card">
                <div class="testimonial-text">
                    "The teaching methodology at Prodigy Pawn is exceptional. My understanding of chess principles and tactics has grown tremendously. The coaches are patient, knowledgeable, and truly invested in student success."
                </div>
                <div class="testimonial-author">
                    <div class="author-avatar">AK</div>
                    <div class="author-info">
                        <h4>Aditya Kumar</h4>
                        <p>Player, India</p>
                    </div>
                </div>
            </div>

            <div class="testimonial-card">
                <div class="testimonial-text">
                    "My daughter's chess game has improved dramatically since joining Prodigy Pawn. The structured curriculum, personalized attention, and regular feedback have made all the difference. Highly recommend!"
                </div>
                <div class="testimonial-author">
                    <div class="author-avatar">PS</div>
                    <div class="author-info">
                        <h4>Priya Sharma</h4>
                        <p>Parent, USA</p>
                    </div>
                </div>
            </div>

            <div class="testimonial-card">
                <div class="testimonial-text">
                    "Prodigy Pawn took my rating from 900 to 1850 in just 8 months! The combination of GM sessions, AI analysis, and tournament practice is unbeatable. This platform is a game-changer."
                </div>
                <div class="testimonial-author">
                    <div class="author-avatar">RM</div>
                    <div class="author-info">
                        <h4>Rahul Mehta</h4>
                        <p>Player, UK</p>
                    </div>
                </div>
            </div>

            <div class="testimonial-card">
                <div class="testimonial-text">
                    "The coaches at Prodigy Pawn are world-class. They break down complex concepts into simple, digestible lessons. The platform's features like game analysis and puzzle training are excellent tools for improvement."
                </div>
                <div class="testimonial-author">
                    <div class="author-avatar">SJ</div>
                    <div class="author-info">
                        <h4>Sarah Johnson</h4>
                        <p>Player, Canada</p>
                    </div>
                </div>
            </div>

            <div class="testimonial-card">
                <div class="testimonial-text">
                    "As a working parent, I appreciate the flexible scheduling and online format. My son loves his coach and looks forward to every session. His confidence and skills have grown immensely."
                </div>
                <div class="testimonial-author">
                    <div class="author-avatar">DP</div>
                    <div class="author-info">
                        <h4>David Park</h4>
                        <p>Parent, Australia</p>
                    </div>
                </div>
            </div>

            <div class="testimonial-card">
                <div class="testimonial-text">
                    "Prodigy Pawn has created a complete chess ecosystem. The combination of expert coaching, AI-powered analysis, and a supportive community makes this the best chess learning platform available."
                </div>
                <div class="testimonial-author">
                    <div class="author-avatar">MG</div>
                    <div class="author-info">
                        <h4>Maria Garcia</h4>
                        <p>Player, Spain</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="success-stories" id="stories">
        <h2 class="section-title">Student Success Stories</h2>
        <div class="story-grid">
            <div class="story-card">
                <div class="story-image">🏆</div>
                <div class="story-content">
                    <div class="story-name">Arjun Patel</div>
                    <div class="rating-change">
                        <div class="rating-item">
                            <div class="rating-label">Before</div>
                            <div class="rating-value">No Rating</div>
                        </div>
                        <div style="font-size: 2rem; color: #f093fb;">→</div>
                        <div class="rating-item">
                            <div class="rating-label">After</div>
                            <div class="rating-value">1620</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="story-card">
                <div class="story-image">⭐</div>
                <div class="story-content">
                    <div class="story-name">Emma Chen</div>
                    <div class="rating-change">
                        <div class="rating-item">
                            <div class="rating-label">Before</div>
                            <div class="rating-value">No Rating</div>
                        </div>
                        <div style="font-size: 2rem; color: #f093fb;">→</div>
                        <div class="rating-item">
                            <div class="rating-label">After</div>
                            <div class="rating-value">1580</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="story-card">
                <div class="story-image">🎯</div>
                <div class="story-content">
                    <div class="story-name">Vikram Singh</div>
                    <div class="rating-change">
                        <div class="rating-item">
                            <div class="rating-label">Before</div>
                            <div class="rating-value">No Rating</div>
                        </div>
                        <div style="font-size: 2rem; color: #f093fb;">→</div>
                        <div class="rating-item">
                            <div class="rating-label">After</div>
                            <div class="rating-value">1750</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="cta-section" id="enroll">
        <h2>This Could Be Your Story Next</h2>
        <a href="#contact" class="cta-btn">Join Prodigy Pawn Today</a>
    </section>

    <footer id="contact">
        <div class="footer-links">
            <a href="#about">About Us</a>
            <a href="#testimonials">Testimonials</a>
            <a href="#stories">Success Stories</a>
            <a href="#careers">Careers</a>
            <a href="#contact">Contact</a>
        </div>
        <p style="color: #aaa;">© 2026 Prodigy Pawn Academy. All rights reserved.</p>
        <p style="color: #888; margin-top: 1rem;">📧 contact@prodigypawn.com | 📱 +1-800-CHESS-PRO</p>
    </footer>

    <script>
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });

        // Intersection Observer for animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -100px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.testimonial-card, .story-card, .stat-card').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'all 0.6s ease-out';
            observer.observe(el);
        });
    </script>
</body>
</html>
