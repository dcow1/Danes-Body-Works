# Danes-Body-Works
Local Business
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Danes Body Works - Professional Auto Body & Collision Repair</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-black: #1a1a1a;
            --charcoal: #2d2d2d;
            --metallic-gray: #4a4a4a;
            --accent-red: #d32f2f;
            --light-gray: #f5f5f5;
            --white: #ffffff;
            --text-dark: #1a1a1a;
            --text-light: #666666;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: var(--text-dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: var(--primary-black);
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--accent-red);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: var(--white);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
            font-size: 0.95rem;
        }

        nav a:hover {
            color: var(--accent-red);
        }

        .nav-cta {
            background: var(--accent-red);
            color: var(--white);
            padding: 0.75rem 1.5rem;
            border-radius: 4px;
            transition: background 0.3s ease, transform 0.3s ease;
        }

        .nav-cta:hover {
            background: #b71c1c;
            transform: translateY(-2px);
        }

        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
            gap: 6px;
        }

        .hamburger span {
            width: 25px;
            height: 3px;
            background: var(--white);
            border-radius: 2px;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary-black) 0%, var(--charcoal) 100%);
            color: var(--white);
            padding: 120px 2rem 80px;
            text-align: center;
            position: relative;
            overflow: hidden;
            margin-top: 60px;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            right: -200px;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(211, 47, 47, 0.1) 0%, transparent 70%);
            border-radius: 50%;
            animation: pulse 4s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.1); opacity: 0.8; }
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 4rem;
            font-weight: 900;
            margin-bottom: 1rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            animation: slideDown 0.8s ease;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero-subtitle {
            font-size: 1.5rem;
            color: var(--light-gray);
            margin-bottom: 2rem;
            animation: slideDown 0.8s ease 0.2s both;
        }

        .rating-badge {
            display: inline-block;
            background: var(--accent-red);
            color: var(--white);
            padding: 1rem 2rem;
            border-radius: 8px;
            margin-bottom: 2rem;
            font-weight: 600;
            animation: slideDown 0.8s ease 0.4s both;
        }

        .rating-badge .stars {
            font-size: 1.3rem;
            margin-right: 0.5rem;
        }

        .cta-button {
            display: inline-block;
            background: var(--accent-red);
            color: var(--white);
            padding: 1rem 3rem;
            font-size: 1.1rem;
            font-weight: 700;
            text-decoration: none;
            border-radius: 4px;
            transition: all 0.3s ease;
            border: 2px solid var(--accent-red);
            cursor: pointer;
            text-transform: uppercase;
            letter-spacing: 1px;
            animation: slideDown 0.8s ease 0.6s both;
        }

        .cta-button:hover {
            background: transparent;
            color: var(--accent-red);
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(211, 47, 47, 0.3);
        }

        .cta-button.secondary {
            background: transparent;
            border: 2px solid var(--white);
            color: var(--white);
            margin-left: 1rem;
        }

        .cta-button.secondary:hover {
            background: var(--white);
            color: var(--accent-red);
        }

        /* Services Section */
        .services {
            padding: 80px 2rem;
            background: var(--light-gray);
        }

        .section-title {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 3rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--primary-black);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .service-card {
            background: var(--white);
            padding: 2rem;
            border-radius: 8px;
            text-align: center;
            transition: all 0.3s ease;
            border-left: 4px solid var(--accent-red);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }

        .service-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
            display: inline-block;
            color: var(--accent-red);
        }

        .service-card h3 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .service-card p {
            color: var(--text-light);
            line-height: 1.8;
        }

        /* Why Choose Us */
        .why-choose {
            padding: 80px 2rem;
            background: var(--primary-black);
            color: var(--white);
        }

        .why-choose-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .why-choose h2 {
            font-size: 2.5rem;
            margin-bottom: 2rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .why-choose-list {
            list-style: none;
        }

        .why-choose-list li {
            padding: 1rem 0;
            padding-left: 3rem;
            position: relative;
            font-size: 1.1rem;
            line-height: 1.8;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .why-choose-list li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--accent-red);
            font-weight: bold;
            font-size: 1.5rem;
        }

        .why-image {
            background: var(--charcoal);
            padding: 2rem;
            border-radius: 8px;
            text-align: center;
            color: var(--accent-red);
            font-size: 4rem;
        }

        /* Testimonials */
        .testimonials {
            padding: 80px 2rem;
            background: var(--light-gray);
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .testimonial-card {
            background: var(--white);
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
        }

        .testimonial-card:hover {
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
            transform: translateY(-5px);
        }

        .testimonial-stars {
            color: var(--accent-red);
            font-size: 1.2rem;
            margin-bottom: 1rem;
        }

        .testimonial-text {
            color: var(--text-dark);
            font-size: 1rem;
            margin-bottom: 1.5rem;
            line-height: 1.8;
            font-style: italic;
        }

        .testimonial-author {
            font-weight: 600;
            color: var(--accent-red);
            text-transform: uppercase;
            font-size: 0.9rem;
        }

        /* Contact Section */
        .contact {
            padding: 80px 2rem;
            background: var(--charcoal);
            color: var(--white);
        }

        .contact-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }

        .contact-info h3 {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .contact-item {
            margin-bottom: 2rem;
            display: flex;
            align-items: flex-start;
            gap: 1rem;
        }

        .contact-icon {
            font-size: 1.5rem;
            color: var(--accent-red);
            margin-top: 0.25rem;
        }

        .contact-details h4 {
            margin-bottom: 0.5rem;
            font-size: 1rem;
        }

        .contact-details p {
            color: var(--light-gray);
            font-size: 0.95rem;
        }

        .contact-details a {
            color: var(--accent-red);
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .contact-details a:hover {
            color: var(--white);
        }

        .business-hours {
            background: var(--primary-black);
            padding: 1.5rem;
            border-radius: 8px;
            margin-top: 2rem;
        }

        .business-hours h4 {
            margin-bottom: 1rem;
            color: var(--accent-red);
        }

        .business-hours p {
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
        }

        .map-placeholder {
            background: var(--metallic-gray);
            border-radius: 8px;
            min-height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1rem;
            color: var(--light-gray);
            border: 2px solid var(--accent-red);
        }

        /* Footer */
        footer {
            background: var(--primary-black);
            color: var(--light-gray);
            padding: 2rem;
            text-align: center;
            border-top: 2px solid var(--accent-red);
        }

        footer p {
            margin-bottom: 0.5rem;
        }

        footer a {
            color: var(--accent-red);
            text-decoration: none;
            transition: color 0.3s ease;
        }

        footer a:hover {
            color: var(--white);
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            z-index: 2000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.7);
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background-color: var(--white);
            margin: 5% auto;
            padding: 2rem;
            border: 1px solid var(--charcoal);
            border-radius: 8px;
            width: 90%;
            max-width: 500px;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .close {
            color: var(--text-dark);
            float: right;
            font-size: 2rem;
            font-weight: bold;
            cursor: pointer;
            transition: color 0.3s ease;
        }

        .close:hover {
            color: var(--accent-red);
        }

        .modal-content h2 {
            margin-bottom: 1.5rem;
            color: var(--primary-black);
            text-transform: uppercase;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--text-dark);
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid var(--metallic-gray);
            border-radius: 4px;
            font-family: inherit;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--accent-red);
            box-shadow: 0 0 5px rgba(211, 47, 47, 0.3);
        }

        .form-group button {
            background: var(--accent-red);
            color: var(--white);
            padding: 0.75rem 2rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 700;
            width: 100%;
            transition: background 0.3s ease, transform 0.3s ease;
            text-transform: uppercase;
        }

        .form-group button:hover {
            background: #b71c1c;
            transform: translateY(-2px);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hamburger {
                display: flex;
            }

            nav ul {
                display: none;
                position: absolute;
                top: 60px;
                left: 0;
                width: 100%;
                background: var(--charcoal);
                flex-direction: column;
                gap: 0;
            }

            nav ul.active {
                display: flex;
            }

            nav a {
                display: block;
                padding: 1rem 2rem;
                border-bottom: 1px solid var(--primary-black);
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero-subtitle {
                font-size: 1.1rem;
            }

            .hero {
                padding: 100px 1rem 60px;
            }

            .section-title {
                font-size: 1.8rem;
            }

            .why-choose-content,
            .contact-content {
                grid-template-columns: 1fr;
            }

            .cta-button.secondary {
                margin-left: 0;
                margin-top: 1rem;
                display: block;
            }

            .services-grid {
                grid-template-columns: 1fr;
            }

            .testimonials-grid {
                grid-template-columns: 1fr;
            }

            nav {
                padding: 1rem;
            }

            .logo {
                font-size: 1.2rem;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 2rem;
            }

            .hero-subtitle {
                font-size: 1rem;
            }

            .section-title {
                font-size: 1.5rem;
            }

            .cta-button {
                padding: 0.75rem 1.5rem;
                font-size: 0.9rem;
            }

            .services-grid {
                gap: 1rem;
            }

            .contact-content {
                gap: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <div class="logo">Danes</div>
        <ul id="navMenu">
            <li><a href="#services">Services</a></li>
            <li><a href="#why-choose">Why Choose Us</a></li>
            <li><a href="#testimonials">Reviews</a></li>
            <li><a href="#contact">Contact</a></li>
            <li><a href="#" class="nav-cta" onclick="openModal(event)">Request Estimate</a></li>
        </ul>
        <div class="hamburger" id="hamburger">
            <span></span>
            <span></span>
            <span></span>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h1>Professional Auto Body & Collision Repair</h1>
            <p class="hero-subtitle">Expert Service | Premium Results | Trusted Since Day One</p>
            
            <div class="rating-badge">
                <span class="stars">★★★★★</span> 4.9 Rating • 60+ Reviews
            </div>

            <div>
                <a href="#" class="cta-button" onclick="openModal(event)">Request An Estimate</a>
                <a href="#contact" class="cta-button secondary">Contact Us</a>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <h2 class="section-title">Our Services</h2>
        <div class="services-grid">
            <div class="service-card">
                <div class="service-icon">🔧</div>
                <h3>Collision Repair</h3>
                <p>Expert repair of collision damage with precision and care. We use state-of-the-art equipment to restore your vehicle to manufacturer specifications.</p>
            </div>
            <div class="service-card">
                <div class="service-icon">🚗</div>
                <h3>Auto Body Repair</h3>
                <p>Comprehensive body work services including dents, dings, and structural repairs. Our skilled technicians deliver flawless results every time.</p>
            </div>
            <div class="service-card">
                <div class="service-icon">🎨</div>
                <h3>Paint & Refinishing</h3>
                <p>Professional painting and refinishing services with color-matching expertise. We guarantee a perfect finish that matches your vehicle's original paint.</p>
            </div>
            <div class="service-card">
                <div class="service-icon">📋</div>
                <h3>Insurance Claims</h3>
                <p>Hassle-free insurance claim assistance. We work directly with your insurance company to streamline the repair process and minimize your costs.</p>
            </div>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section class="why-choose" id="why-choose">
        <div class="why-choose-content">
            <div>
                <h2>Why Choose Danes Body Works?</h2>
                <ul class="why-choose-list">
                    <li>20+ years of industry experience and expertise</li>
                    <li>Certified technicians with advanced training</li>
                    <li>State-of-the-art repair equipment and technology</li>
                    <li>Insurance partnerships for seamless claims</li>
                    <li>Competitive pricing and transparent quotes</li>
                    <li>Guaranteed workmanship on all repairs</li>
                    <li>Customer satisfaction is our priority</li>
                    <li>Same-day estimates available</li>
                </ul>
            </div>
            <div class="why-image">
                🏆
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials" id="testimonials">
        <h2 class="section-title">Customer Testimonials</h2>
        <div class="testimonials-grid">
            <div class="testimonial-card">
                <div class="testimonial-stars">★★★★★</div>
                <p class="testimonial-text">"Excellent service! The team at Danes Body Works fixed my car perfectly. They were professional, efficient, and the results exceeded my expectations."</p>
                <p class="testimonial-author">— Sarah M.</p>
            </div>
            <div class="testimonial-card">
                <div class="testimonial-stars">★★★★★</div>
                <p class="testimonial-text">"I've had my car serviced here multiple times. The quality of work is outstanding and their attention to detail is unmatched. Highly recommended!"</p>
                <p class="testimonial-author">— John T.</p>
            </div>
            <div class="testimonial-card">
                <div class="testimonial-stars">★★★★★</div>
                <p class="testimonial-text">"Best collision repair experience I've had. The team communicated with my insurance and got everything handled smoothly. Thank you Danes!"</p>
                <p class="testimonial-author">— Michael R.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="contact-content">
            <div class="contact-info">
                <h3>Get in Touch</h3>
                
                <div class="contact-item">
                    <div class="contact-icon">📍</div>
                    <div class="contact-details">
                        <h4>Location</h4>
                        <p>200 E 1st St<br>Janesville, MN 56048</p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">📞</div>
                    <div class="contact-details">
                        <h4>Phone</h4>
                        <p><a href="tel:(507)995-9856">(507) 995-9856</a></p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">🌐</div>
                    <div class="contact-details">
                        <h4>Website</h4>
                        <p><a href="https://danesmn.com">danesmn.com</a></p>
                    </div>
                </div>

                <div class="business-hours">
                    <h4>Business Hours</h4>
                    <p><strong>Monday - Friday:</strong> 8:00 AM - 5:00 PM</p>
                    <p><strong>Saturday:</strong> 9:00 AM - 2:00 PM</p>
                    <p><strong>Sunday:</strong> Closed</p>
                </div>
            </div>

            <div class="map-placeholder">
                📍 Google Maps Integration<br>
                <small style="margin-top: 1rem; display: block;">Replace this with embedded Google Maps</small>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2024 Danes Body Works. All rights reserved.</p>
        <p>Professional Auto Body & Collision Repair | Janesville, MN</p>
        <p><a href="tel:(507)995-9856">(507) 995-9856</a> | <a href="https://danesmn.com">danesmn.com</a></p>
    </footer>

    <!-- Modal -->
    <div id="estimateModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeModal()">&times;</span>
            <h2>Request An Estimate</h2>
            <form onsubmit="handleFormSubmit(event)">
                <div class="form-group">
                    <label for="name">Full Name *</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="phone">Phone Number *</label>
                    <input type="tel" id="phone" name="phone" required>
                </div>
                <div class="form-group">
                    <label for="email">Email Address</label>
                    <input type="email" id="email" name="email">
                </div>
                <div class="form-group">
                    <label for="vehicle">Vehicle Info</label>
                    <input type="text" id="vehicle" name="vehicle" placeholder="Year, Make, Model">
                </div>
                <div class="form-group">
                    <label for="details">Damage Details *</label>
                    <textarea id="details" name="details" rows="4" placeholder="Describe the damage or service needed..." required></textarea>
                </div>
                <div class="form-group">
                    <button type="submit">Submit Estimate Request</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // Mobile menu toggle
        const hamburger = document.getElementById('hamburger');
        const navMenu = document.getElementById('navMenu');

        hamburger.addEventListener('click', () => {
            navMenu.classList.toggle('active');
        });

        // Close mobile menu when link is clicked
        navMenu.querySelectorAll('a').forEach(link => {
            if (!link.classList.contains('nav-cta')) {
                link.addEventListener('click', () => {
                    navMenu.classList.remove('active');
                });
            }
        });

        // Modal functionality
        const modal = document.getElementById('estimateModal');

        function openModal(event) {
            event.preventDefault();
            modal.style.display = 'block';
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            modal.style.display = 'none';
            document.body.style.overflow = 'auto';
        }

        window.onclick = function(event) {
            if (event.target === modal) {
                closeModal();
            }
        }

        // Form submission
        function handleFormSubmit(event) {
            event.preventDefault();
            
            const name = document.getElementById('name').value;
            const phone = document.getElementById('phone').value;
            const email = document.getElementById('email').value;
            const vehicle = document.getElementById('vehicle').value;
            const details = document.getElementById('details').value;

            // Create WhatsApp or email link (you can customize this)
            const message = `New Estimate Request:\n\nName: ${name}\nPhone: ${phone}\nEmail: ${email}\nVehicle: ${vehicle}\nDetails: ${details}`;
            
            // Option 1: Log the submission (replace with actual backend integration)
            console.log(message);

            // Option 2: Create a mailto link
            const mailtoLink = `mailto:contact@danesmn.com?subject=Estimate%20Request&body=${encodeURIComponent(message)}`;
            
            // Option 3: Send via WhatsApp (if using WhatsApp Business)
            // const whatsappLink = `https://wa.me/1507995986...`;

            // For this demo, we'll show an alert and clear the form
            alert('Thank you for your estimate request! We will contact you shortly at ' + phone);
            
            // Clear the form
            document.querySelector('form').reset();
            
            // Close the modal
            closeModal();
        }

        // Smooth scroll enhancements
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                const href = this.getAttribute('href');
                if (href !== '#' && document.querySelector(href)) {
                    e.preventDefault();
                    document.querySelector(href).scrollIntoView({
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Add scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -100px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.service-card, .testimonial-card, .why-choose-content').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(el);
        });
    </script>
</body>
</html>
