<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Studio 19 | Caffeinate Your Creativity</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600&display=swap" rel="stylesheet">
  <style>
    /* Reset & Basic Styles */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Montserrat', sans-serif; color: #4b2e2e; background-color: #f5f0e6; line-height: 1.6; }
    a { text-decoration: none; color: inherit; }
    img { max-width: 100%; display: block; }

    /* Header */
    header { position: sticky; top: 0; background: #fffaf0; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 5px rgba(0,0,0,0.1); z-index: 1000; }
    header nav a { margin-left: 20px; font-weight: 600; }
    .cta-btn { background: #4b2e2e; color: #fffaf0; padding: 10px 20px; border-radius: 8px; transition: 0.3s; }
    .cta-btn:hover { background: #6b423e; }

    /* Hero */
    .hero { background: linear-gradient(to bottom, #fffaf0, #f5f0e6); text-align: center; padding: 100px 20px; }
    .hero h1 { font-size: 3em; margin-bottom: 20px; }
    .hero p { font-size: 1.2em; margin-bottom: 30px; }

    .hero .buttons a { margin: 0 10px; }

    /* Sections */
    section { padding: 80px 5%; }
    section h2 { text-align: center; margin-bottom: 40px; font-size: 2em; }
    section p { max-width: 800px; margin: 0 auto 20px auto; text-align: center; }

    .two-column { display: flex; flex-wrap: wrap; justify-content: center; gap: 40px; align-items: center; }
    .two-column img { flex: 1 1 400px; border-radius: 15px; }
    .two-column div { flex: 1 1 400px; }

    /* Values */
    .values { display: flex; flex-wrap: wrap; justify-content: center; gap: 30px; }
    .value-box { background: #fffaf0; padding: 30px; border-radius: 15px; flex: 1 1 200px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }

    /* Menu / Podcast */
    .offerings { display: flex; flex-wrap: wrap; gap: 30px; justify-content: center; }
    .offer-card { background: #fffaf0; padding: 20px; border-radius: 15px; flex: 1 1 250px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }

    /* Booking Form */
    .booking-form { max-width: 600px; margin: 0 auto; background: #fffaf0; padding: 40px; border-radius: 15px; box-shadow: 0 2px 15px rgba(0,0,0,0.1); }
    .booking-form input, .booking-form textarea, .booking-form select { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 8px; }
    .booking-form button { width: 100%; background: #4b2e2e; color: #fffaf0; padding: 12px; border: none; border-radius: 8px; font-size: 1em; cursor: pointer; transition: 0.3s; }
    .booking-form button:hover { background: #6b423e; }

    /* Footer */
    footer { background: #fffaf0; text-align: center; padding: 40px 5%; }
    footer a { margin: 0 10px; color: #4b2e2e; }

    @media(max-width:768px) {
      .two-column { flex-direction: column; }
      .values, .offerings { flex-direction: column; }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">
      <h3>Studio 19</h3>
    </div>
    <nav>
      <a href="#about">About</a>
      <a href="#menu">Menu</a>
      <a href="#podcast">Podcast</a>
      <a href="#community">Community</a>
      <a href="#contact">Contact</a>
      <a href="#booking" class="cta-btn">Book Podcast</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <h1>Caffeinate Your Creativity</h1>
    <p>A coffee shop, podcast studio, and creative hub in Lubbock</p>
    <div class="buttons">
      <a href="#menu" class="cta-btn">Grab a Latte</a>
      <a href="#booking" class="cta-btn">Book a Podcast Session</a>
    </div>
  </section>

  <!-- About Section -->
  <section id="about">
    <h2>About Studio 19</h2>
    <div class="two-column">
      <img src="https://via.placeholder.com/500x350.png?text=Studio+19+Coffee+and+Podcast" alt="Studio 19">
      <div>
        <p>Studio 19 started as a small coffee shop and podcast studio near the Texas Tech campus. While our coffee once got mixed reviews, we saw the opportunity to create more—a space where ideas are brewed as much as coffee. Today, Studio 19 is a place to grab a latte, record a podcast, brainstorm business ideas, or just hang out with friends.</p>
      </div>
    </div>
  </section>

  <!-- Values Section -->
  <section id="values">
    <h2>Our Core Values</h2>
    <div class="values">
      <div class="value-box">
        <h3>Creativity</h3>
        <p>Speak freely, record anything.</p>
      </div>
      <div class="value-box">
        <h3>Community</h3>
        <p>A home for students and locals.</p>
      </div>
      <div class="value-box">
        <h3>Authenticity</h3>
        <p>Real, approachable, passionate.</p>
      </div>
      <div class="value-box">
        <h3>Innovation</h3>
        <p>Coffee culture meets modern content creation.</p>
      </div>
    </div>
  </section>

  <!-- Menu / Podcast Section -->
  <section id="menu">
    <h2>Our Offerings</h2>
    <div class="offerings">
      <div class="offer-card">
        <h3>Latte</h3>
        <p>Classic espresso with steamed milk, creamy and smooth.</p>
      </div>
      <div class="offer-card">
        <h3>Cold Brew</h3>
        <p>Rich and bold, brewed for 12 hours for maximum flavor.</p>
      </div>
      <div class="offer-card">
        <h3>Podcast Studio</h3>
        <p>Fully equipped studio for your creative ideas. Book a session below!</p>
      </div>
    </div>
  </section>

  <!-- Booking Form Section -->
  <section id="booking">
    <h2>Book Your Podcast Session</h2>
    <p>Pick a date, time, and equipment you need. Let's create!</p>
    <form class="booking-form" action="mailto:yourstudio19email@example.com" method="post" enctype="text/plain">
      <input type="text" name="name" placeholder="Your Name" required>
      <input type="email" name="email" placeholder="Your Email" required>
      <input type="tel" name="phone" placeholder="Phone Number" required>
      <label for="date">Select Date & Time</label>
      <input type="datetime-local" name="date" required>
      <select name="equipment">
        <option value="">Select Equipment Needed</option>
        <option value="Microphone">Microphone</option>
        <option value="Mixer">Mixer</option>
        <option value="Camera">Camera</option>
        <option value="All">All</option>
      </select>
      <textarea name="notes" rows="4" placeholder="Special Requests or Notes"></textarea>
      <button type="submit">Submit Booking</button>
    </form>
  </section>

  <!-- Community Section -->
  <section id="community">
    <h2>Community & Events</h2>
    <p>Join student events, workshops, and creative meetups at Studio 19. Our space is for everyone looking to spark inspiration!</p>
  </section>

  <!-- Footer -->
  <footer id="contact">
    <p>Studio 19 | 123 Main St, Lubbock, TX | (123) 456-7890 | info@studio19.com</p>
    <p>
      <a href="#">Instagram</a> | 
      <a href="#">TikTok</a> | 
      <a href="#">X (Twitter)</a>
    </p>
    <p>&copy; 2025 Studio 19. All rights reserved.</p>
  </footer>

</body>
</html>
