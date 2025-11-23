<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Paddock Club | Ultra-Exclusive Equestrian Membership</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600;700&family=Montserrat:wght@200;300;400;500;600&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background: #000000;
            color: #ffffff;
            font-family: 'Montserrat', sans-serif;
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        h1, h2, h3 {
            font-family: 'Cormorant Garamond', serif;
            font-weight: 300;
            letter-spacing: 1px;
        }
        
        .gradient-gold {
            background: linear-gradient(135deg, #c9a961 0%, #e8d9b7 50%, #c9a961 100%);
        }
        
        .gradient-text {
            background: linear-gradient(135deg, #c9a961 0%, #e8d9b7 50%, #c9a961 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 40px;
        }
        
        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(0, 0, 0, 0.98);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(201, 169, 97, 0.1);
            z-index: 1000;
            padding: 32px 0;
        }
        
        nav .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-family: 'Cormorant Garamond', serif;
            font-weight: 300;
            font-size: 2rem;
            letter-spacing: 3px;
        }
        
        .nav-links {
            display: flex;
            gap: 56px;
            align-items: center;
        }
        
        .nav-links a {
            text-decoration: none;
            color: rgba(255, 255, 255, 0.7);
            transition: color 0.3s;
            font-weight: 300;
            letter-spacing: 2px;
            font-size: 12px;
            text-transform: uppercase;
        }
        
        .nav-links a:hover {
            color: #c9a961;
        }
        
        .btn {
            padding: 16px 40px;
            border: 1px solid rgba(201, 169, 97, 0.4);
            font-weight: 300;
            text-decoration: none;
            display: inline-block;
            transition: all 0.4s;
            letter-spacing: 2px;
            font-size: 11px;
            text-transform: uppercase;
            background: transparent;
            cursor: pointer;
        }
        
        .btn-primary {
            border-color: #c9a961;
            color: #c9a961;
        }
        
        .btn-primary:hover {
            background: #c9a961;
            color: #000000;
        }
        
        /* Hero */
        .hero {
            padding: 200px 40px 150px;
            background: linear-gradient(135deg, #000000 0%, #1a1510 100%);
            position: relative;
            min-height: 100vh;
            display: flex;
            align-items: center;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            width: 1px;
            height: 100%;
            background: linear-gradient(to bottom, transparent 0%, rgba(201, 169, 97, 0.2) 50%, transparent 100%);
        }
        
        .hero-content {
            position: relative;
            z-index: 1;
            text-align: center;
            max-width: 900px;
            margin: 0 auto;
        }
        
        .badge {
            display: inline-block;
            padding: 12px 32px;
            border: 1px solid rgba(201, 169, 97, 0.3);
            color: #c9a961;
            font-weight: 300;
            font-size: 10px;
            margin-bottom: 48px;
            letter-spacing: 3px;
            text-transform: uppercase;
        }
        
        h1 {
            font-size: 6rem;
            font-weight: 300;
            line-height: 1.2;
            margin-bottom: 40px;
            letter-spacing: 4px;
        }
        
        h2 {
            font-size: 4rem;
            font-weight: 300;
            margin-bottom: 32px;
            letter-spacing: 3px;
        }
        
        h3 {
            font-size: 2.5rem;
            font-weight: 300;
            margin-bottom: 24px;
            letter-spacing: 2px;
        }
        
        .hero-subtitle {
            font-size: 1.2rem;
            color: rgba(255, 255, 255, 0.6);
            margin-bottom: 56px;
            line-height: 2;
            font-weight: 300;
            letter-spacing: 1px;
        }
        
        .divider {
            width: 60px;
            height: 1px;
            background: #c9a961;
            margin: 0 auto 56px;
        }
        
        /* Membership Tiers */
        .tiers {
            padding: 150px 40px;
            background: #000000;
        }
        
        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 100px;
        }
        
        .section-subtitle {
            font-size: 1rem;
            color: rgba(255, 255, 255, 0.5);
            margin-top: 24px;
            font-weight: 300;
            letter-spacing: 1px;
        }
        
        .tiers-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2px;
            background: rgba(201, 169, 97, 0.2);
            margin-top: 100px;
            max-width: 1200px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .tier-card {
            background: #000000;
            padding: 80px 60px;
            text-align: center;
            transition: all 0.5s;
            position: relative;
        }
        
        .tier-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 1px;
            background: linear-gradient(90deg, transparent 0%, #c9a961 50%, transparent 100%);
            transform: scaleX(0);
            transition: transform 0.5s;
        }
        
        .tier-card:hover {
            background: rgba(201, 169, 97, 0.02);
        }
        
        .tier-card:hover::before {
            transform: scaleX(1);
        }
        
        .tier-name {
            font-size: 11px;
            letter-spacing: 3px;
            text-transform: uppercase;
            color: rgba(255, 255, 255, 0.5);
            margin-bottom: 32px;
            font-weight: 300;
        }
        
        .tier-price {
            font-family: 'Cormorant Garamond', serif;
            font-size: 4rem;
            font-weight: 300;
            margin-bottom: 48px;
            letter-spacing: 2px;
        }
        
        .tier-features {
            list-style: none;
            margin: 48px 0;
            text-align: left;
        }
        
        .tier-features li {
            margin-bottom: 20px;
            color: rgba(255, 255, 255, 0.7);
            font-size: 13px;
            font-weight: 300;
            letter-spacing: 0.5px;
            line-height: 1.8;
        }
        
        /* Benefits */
        .benefits {
            padding: 150px 40px;
            background: linear-gradient(135deg, #0a0a0a 0%, #000000 100%);
        }
        
        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 80px;
            margin-top: 100px;
            max-width: 1200px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .benefit-item {
            padding: 60px 0;
            border-top: 1px solid rgba(201, 169, 97, 0.2);
        }
        
        .benefit-number {
            font-family: 'Cormorant Garamond', serif;
            font-size: 1rem;
            color: #c9a961;
            margin-bottom: 24px;
            font-weight: 300;
            letter-spacing: 2px;
        }
        
        .benefit-text {
            font-size: 15px;
            color: rgba(255, 255, 255, 0.6);
            line-height: 2;
            font-weight: 300;
        }
        
        /* CTA */
        .cta-section {
            padding: 150px 40px;
            background: #000000;
            position: relative;
        }
        
        .cta-content {
            text-align: center;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .application {
            padding: 150px 40px;
            background: linear-gradient(135deg, #0a0a0a 0%, #000000 100%);
        }
        
        .application-form {
            max-width: 700px;
            margin: 100px auto 0;
            padding: 80px 60px;
            border: 1px solid rgba(201, 169, 97, 0.2);
        }
        
        .form-group {
            margin-bottom: 40px;
        }
        
        .form-group label {
            display: block;
            font-size: 10px;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: rgba(255, 255, 255, 0.5);
            margin-bottom: 16px;
            font-weight: 300;
        }
        
        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 20px 0;
            border: none;
            border-bottom: 1px solid rgba(201, 169, 97, 0.3);
            background: transparent;
            color: #ffffff;
            font-size: 16px;
            font-weight: 300;
            letter-spacing: 1px;
            transition: border-color 0.3s;
        }
        
        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-bottom-color: #c9a961;
        }
        
        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }
        
        /* Footer */
        footer {
            background: #000000;
            padding: 100px 40px 60px;
            border-top: 1px solid rgba(201, 169, 97, 0.1);
        }
        
        .footer-content {
            max-width: 600px;
            margin: 0 auto;
            text-align: center;
        }
        
        .footer-text {
            font-size: 11px;
            color: rgba(255, 255, 255, 0.3);
            letter-spacing: 2px;
            line-height: 2;
            font-weight: 300;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            h1 {
                font-size: 3rem;
            }
            
            h2 {
                font-size: 2.5rem;
            }
            
            .nav-links {
                display: none;
            }
            
            .tiers-grid,
            .benefits-grid {
                grid-template-columns: 1fr;
                gap: 1px;
            }
            
            .tier-card {
                padding: 60px 40px;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <div class="container">
            <div class="logo gradient-text">THE PADDOCK CLUB</div>
            <div class="nav-links">
                <a href="#membership">Membership</a>
                <a href="#benefits">Benefits</a>
                <a href="#apply" class="btn btn-primary">Apply</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="badge">Members Only</div>
                <h1>
                    <span class="gradient-text">The Paddock Club</span>
                </h1>
                <div class="divider"></div>
                <p class="hero-subtitle">
                    An ultra-exclusive membership for those who appreciate<br>
                    the finest in equestrian sport and lifestyle
                </p>
                <a href="#apply" class="btn btn-primary">Request Invitation</a>
            </div>
        </div>
    </section>

    <!-- Membership Tiers -->
    <section id="membership" class="tiers">
        <div class="container">
            <div class="section-header">
                <h2>Three Levels of Excellence</h2>
                <p class="section-subtitle">
                    Each membership tier offers unprecedented access to the elite world of equestrian sport
                </p>
            </div>

            <div class="tiers-grid">
                <!-- Silver -->
                <div class="tier-card">
                    <div class="tier-name">Silver</div>
                    <div class="tier-price gradient-text">$25K</div>
                    <div style="font-size: 10px; letter-spacing: 2px; color: rgba(255,255,255,0.4); margin-bottom: 48px;">ANNUALLY</div>
                    <ul class="tier-features">
                        <li>Private VIP lounge access</li>
                        <li>Priority seating at all events</li>
                        <li>Quarterly exclusive gatherings</li>
                        <li>Member directory access</li>
                        <li>Concierge email support</li>
                        <li>20% platform service discount</li>
                    </ul>
                    <a href="#apply" class="btn btn-primary" style="width: 100%;">Apply</a>
                </div>

                <!-- Gold -->
                <div class="tier-card">
                    <div class="tier-name">Gold</div>
                    <div class="tier-price gradient-text">$50K</div>
                    <div style="font-size: 10px; letter-spacing: 2px; color: rgba(255,255,255,0.4); margin-bottom: 48px;">ANNUALLY</div>
                    <ul class="tier-features">
                        <li>All Silver benefits</li>
                        <li>Family membership (4 members)</li>
                        <li>Private barn tours & training</li>
                        <li>Exclusive rider dinners</li>
                        <li>Annual Insider's Weekend</li>
                        <li>Concierge phone support</li>
                        <li>Complimentary genetic testing</li>
                        <li>25% platform service discount</li>
                    </ul>
                    <a href="#apply" class="btn btn-primary" style="width: 100%;">Apply</a>
                </div>

                <!-- Platinum -->
                <div class="tier-card">
                    <div class="tier-name">Platinum</div>
                    <div class="tier-price gradient-text">$75K</div>
                    <div style="font-size: 10px; letter-spacing: 2px; color: rgba(255,255,255,0.4); margin-bottom: 48px;">ANNUALLY</div>
                    <ul class="tier-features">
                        <li>All Gold benefits</li>
                        <li>Corporate membership (10 guests)</li>
                        <li>Private suite access</li>
                        <li>Dedicated account manager</li>
                        <li>Members' Cup VIP experience</li>
                        <li>Luxury brand partnerships</li>
                        <li>Pre-purchase screening included</li>
                        <li>30% platform service discount</li>
                    </ul>
                    <a href="#apply" class="btn btn-primary" style="width: 100%;">Apply</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefits -->
    <section id="benefits" class="benefits">
        <div class="container">
            <div class="section-header">
                <h2>Unparalleled Access</h2>
                <p class="section-subtitle">
                    Experience the world of elite equestrian sport from the inside
                </p>
            </div>

            <div class="benefits-grid">
                <div class="benefit-item">
                    <div class="benefit-number">01</div>
                    <h3>The Network</h3>
                    <p class="benefit-text">
                        Connect with ultra-high-net-worth individuals, Olympic champions, and industry leaders 
                        in an exclusive community built on shared passion and excellence.
                    </p>
                </div>

                <div class="benefit-item">
                    <div class="benefit-number">02</div>
                    <h3>The Access</h3>
                    <p class="benefit-text">
                        Experience behind-the-scenes access to world-class competitions, private training sessions, 
                        and intimate gatherings with the sport's most elite riders and owners.
                    </p>
                </div>

                <div class="benefit-item">
                    <div class="benefit-number">03</div>
                    <h3>The Service</h3>
                    <p class="benefit-text">
                        White-glove concierge service for all your equine needs. From pre-purchase screening 
                        to genetic testing to insurance, we handle every detail with discretion and expertise.
                    </p>
                </div>

                <div class="benefit-item">
                    <div class="benefit-number">04</div>
                    <h3>The Experience</h3>
                    <p class="benefit-text">
                        Curated experiences designed exclusively for members. From champagne in the VIP lounge 
                        to private dinners with Olympic riders, every moment is extraordinary.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Application -->
    <section id="apply" class="application">
        <div class="container">
            <div class="section-header">
                <h2>Request Invitation</h2>
                <div class="divider"></div>
                <p class="section-subtitle">
                    Membership is by invitation only. Complete this form to begin the process.
                </p>
            </div>

            <form class="application-form">
                <div class="form-group">
                    <label>Full Name *</label>
                    <input type="text" required>
                </div>

                <div class="form-group">
                    <label>Email Address *</label>
                    <input type="email" required>
                </div>

                <div class="form-group">
                    <label>Phone Number</label>
                    <input type="tel">
                </div>

                <div class="form-group">
                    <label>Preferred Membership Tier</label>
                    <select>
                        <option value="">Select tier</option>
                        <option value="silver">Silver – $25,000</option>
                        <option value="gold">Gold – $50,000</option>
                        <option value="platinum">Platinum – $75,000</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Tell Us About Your Interest in Equestrian Sport</label>
                    <textarea rows="4"></textarea>
                </div>

                <div class="form-group">
                    <label>How Did You Hear About The Paddock Club?</label>
                    <input type="text">
                </div>

                <button type="submit" class="btn btn-primary" style="width: 100%; padding: 24px;">
                    Submit Application
                </button>

                <div style="text-align: center; margin-top: 32px; font-size: 11px; color: rgba(255,255,255,0.4); letter-spacing: 1px;">
                    Applications are reviewed within 7 business days
                </div>
            </form>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
        <div class="container">
            <div class="cta-content">
                <h2>Join the Elite</h2>
                <div class="divider"></div>
                <p style="font-size: 1.1rem; margin: 40px 0 56px; color: rgba(255,255,255,0.6); font-weight: 300; letter-spacing: 1px; line-height: 2;">
                    The Paddock Club is limited to 500 members worldwide.<br>
                    Request your invitation today.
                </p>
                <a href="#apply" class="btn btn-primary" style="font-size: 12px; padding: 20px 48px;">Request Invitation</a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="logo gradient-text" style="font-size: 1.5rem; margin-bottom: 40px;">THE PADDOCK CLUB</div>
                <p class="footer-text">
                    WORLD EQUESTRIAN CENTER · OCALA, FLORIDA<br><br>
                    MEMBERSHIP@THEPADDOCKCLUB.COM · (352) 555-CLUB<br><br>
                    © 2024 THE PADDOCK CLUB. ALL RIGHTS RESERVED.
                </p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });

        // Form submission
        document.querySelector('.application-form').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for your interest. Our membership committee will review your application and contact you within 7 business days.');
            this.reset();
        });
    </script>
</body>
</html>
