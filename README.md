<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ORS Dispatching</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: #0b1320;
      color: white;
      overflow-x: hidden;
    }

    html {
      scroll-behavior: smooth;
    }

    .hero {
      height: 100vh;
      background: linear-gradient(rgba(0,0,0,0.75), rgba(0,0,0,0.75)),
      url('https://images.unsplash.com/photo-1501706362039-c6e80948c7dd?q=80&w=1600&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 20px;
    }

    .hero-content h1 {
      font-size: 70px;
      margin-bottom: 20px;
      font-weight: 800;
    }

    .hero-content p {
      font-size: 24px;
      color: #ddd;
      margin-bottom: 35px;
      max-width: 900px;
    }

    .btn-group {
      display: flex;
      gap: 20px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn {
      padding: 16px 36px;
      border-radius: 14px;
      text-decoration: none;
      font-size: 18px;
      font-weight: 600;
      transition: 0.3s ease;
      display: inline-block;
    }

    .btn-primary {
      background: #ff7b00;
      color: white;
    }

    .btn-primary:hover {
      background: #e56d00;
      transform: translateY(-3px);
    }

    .btn-outline {
      border: 2px solid white;
      color: white;
    }

    .btn-outline:hover {
      background: white;
      color: black;
    }

    section {
      padding: 100px 8%;
    }

    .section-title {
      text-align: center;
      font-size: 48px;
      margin-bottom: 60px;
      color: #ff7b00;
      font-weight: 800;
    }

    .about {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 60px;
      align-items: center;
    }

    .about img {
      width: 100%;
      border-radius: 24px;
      box-shadow: 0 15px 40px rgba(0,0,0,0.4);
    }

    .about-text h2 {
      font-size: 42px;
      color: #ff7b00;
      margin-bottom: 20px;
    }

    .about-text p {
      color: #d1d5db;
      line-height: 1.9;
      margin-bottom: 20px;
      font-size: 18px;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }

    .card {
      background: #131d2f;
      border-radius: 24px;
      overflow: hidden;
      transition: 0.3s ease;
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    }

    .card:hover {
      transform: translateY(-10px);
    }

    .card img {
      width: 100%;
      height: 240px;
      object-fit: cover;
    }

    .card-content {
      padding: 30px;
    }

    .card-content h3 {
      font-size: 28px;
      margin-bottom: 15px;
      color: #ff7b00;
    }

    .card-content p {
      color: #d1d5db;
      line-height: 1.7;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 25px;
    }

    .feature-box {
      background: #131d2f;
      padding: 40px 25px;
      border-radius: 20px;
      text-align: center;
      font-weight: 600;
      font-size: 20px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.3);
    }

    .cta {
      background: #ff7b00;
      text-align: center;
      color: black;
      border-radius: 30px;
      margin: 0 5%;
      padding: 80px 30px;
    }

    .cta h2 {
      font-size: 52px;
      margin-bottom: 20px;
      font-weight: 800;
    }

    .cta p {
      font-size: 22px;
      margin-bottom: 35px;
    }

    footer {
      background: black;
      text-align: center;
      padding: 50px 20px;
      margin-top: 100px;
    }

    footer h3 {
      font-size: 30px;
      margin-bottom: 15px;
    }

    footer p {
      color: #bbb;
      margin-bottom: 10px;
    }

    @media(max-width: 768px) {
      .hero-content h1 {
        font-size: 42px;
      }

      .hero-content p {
        font-size: 18px;
      }

      .section-title {
        font-size: 36px;
      }

      .about-text h2 {
        font-size: 32px;
      }

      .cta h2 {
        font-size: 36px;
      }
    }
  </style>
</head>
<body>

  <section class="hero">
    <div class="hero-content">
      <h1>ORS Dispatching</h1>
      <p>
        Professional Dispatch Services For Owner Operators & Box Truck Drivers
      </p>

      <div class="btn-group">
        <a href="tel:5122701780" class="btn btn-primary">Call Now</a>
        <a href="mailto:orsdispatching@gmail.com" class="btn btn-outline">Email Us</a>
      </div>
    </div>
  </section>

  <section>
    <div class="about">
      <img src="https://images.unsplash.com/photo-1601584115197-04ecc0da31d7?q=80&w=1400&auto=format&fit=crop" alt="Dispatching">

      <div class="about-text">
        <h2>Reliable Truck Dispatching</h2>

        <p>
          ORS Dispatching helps owner operators and box truck carriers secure high-paying loads while managing dispatch operations professionally.
        </p>

        <p>
          We negotiate rates, communicate with brokers, manage paperwork, and keep your trucks moving so you can focus on growing your business.
        </p>
      </div>
    </div>
  </section>

  <section>
    <h2 class="section-title">Our Services</h2>

    <div class="services">
      <div class="card">
        <img src="https://images.unsplash.com/photo-1519003722824-194d4455a60c?q=80&w=1200&auto=format&fit=crop" alt="Box Truck">

        <div class="card-content">
          <h3>Box Truck Dispatching</h3>
          <p>
            We secure profitable box truck loads and maximize your weekly revenue.
          </p>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1520607162513-77705c0f0d4a?q=80&w=1200&auto=format&fit=crop" alt="Negotiation">

        <div class="card-content">
          <h3>Rate Negotiation</h3>
          <p>
            Our dispatch team negotiates the best possible rates with brokers.
          </p>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1494412651409-8963ce7935a7?q=80&w=1200&auto=format&fit=crop" alt="Support">

        <div class="card-content">
          <h3>24/7 Support</h3>
          <p>
            Dedicated support to keep your trucking business moving around the clock.
          </p>
        </div>
      </div>
    </div>
  </section>

  <section>
    <h2 class="section-title">Why Choose ORS Dispatching?</h2>

    <div class="features">
      <div class="feature-box">High Paying Loads</div>
      <div class="feature-box">Professional Dispatchers</div>
      <div class="feature-box">Fast Broker Communication</div>
      <div class="feature-box">Transparent Service</div>
    </div>
  </section>

  <section class="cta">
    <h2>Ready To Start Dispatching?</h2>

    <p>
      Let ORS Dispatching help you maximize your earnings and keep your truck moving every day.
    </p>

    <a href="tel:5122701780" class="btn btn-primary">
      Call: 512-270-1780
    </a>
  </section>

  <footer>
    <h3>ORS Dispatching</h3>

    <p>Phone: 512-270-1780</p>
    <p>Email: orsdispatching@gmail.com</p>
    <p>Email: orstransportationllc@gmail.com</p>

    <p style="margin-top:20px;">© 2026 ORS Dispatching. All Rights Reserved.</p>
  </footer>

</body>
</html>
