# Business-website
Business and Call Center Website

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Call Center</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            color: #222;
        }

        header {
            background: #102a43;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background: #243b53;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 10px;
        }

        .hero {
            background: #eaf4ff;
            text-align: center;
            padding: 70px 20px;
        }

        .hero h2 {
            font-size: 32px;
            margin-bottom: 15px;
        }

        .hero p {
            margin-bottom: 25px;
        }

        .btn {
            display: inline-block;
            background: #087e8b;
            color: white;
            padding: 13px 25px;
            border-radius: 6px;
            text-decoration: none;
        }

        section {
            padding: 40px 20px;
            text-align: center;
        }

        footer {
            background: #102a43;
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>
<body>

<header>
    <h1>My Call Center</h1>
    <p>Welcome to Our Business</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<div class="hero" id="home">
    <h2>Professional Call Center Services</h2>
    <p>We are here to help your business grow.</p>
    <a class="btn" href="#contact">Contact Us</a>
</div>

<section id="about">
    <h2>About Us</h2>
    <p>We provide professional customer support services.</p>
</section>

<section id="services">
    <h2>Our Services</h2>
    <p>Customer Support | Telecalling | Business Support</p>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Call us for more information.</p>
    <br>
    <a class="btn" href="tel:+910000000000">Call Now</a>
</section>

<footer>
    <p>Copyright © 2026 My Call Center</p>
</footer>

</body>
</html>
