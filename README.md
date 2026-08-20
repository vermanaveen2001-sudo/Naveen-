# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hand Embroidery | Crafts by Neha</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,400&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #fbf8f5;
      --card-bg: #ffffff;
      --rose: #b86259;
      --rose-dark: #96473e;
      --sage: #7d8e78;
      --linen: #f0e8dc;
      --text: #2f2926;
      --muted: #6e645e;
      --border: #e8ded2;
      --radius: 12px;
      --whatsapp: #25D366;
      --whatsapp-dark: #128C7E;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    h1, h2, h3 {
      font-family: 'Playfair Display', serif;
    }

    header {
      background: rgba(251, 248, 245, 0.95);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .nav {
      max-width: 1100px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-family: 'Playfair Display', serif;
      font-weight: 700;
      font-size: 1.3rem;
      color: var(--rose);
      text-decoration: none;
    }

    .nav-links {
      display: flex;
      gap: 1.5rem;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--muted);
      font-weight: 500;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--rose);
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 3rem 1.5rem;
    }

    .hero {
      text-align: center;
      max-width: 700px;
      margin: 0 auto 4rem;
    }

    .hero span {
      color: var(--sage);
      text-transform: uppercase;
      letter-spacing: 2px;
      font-size: 0.8rem;
      font-weight: 600;
    }

    .hero h1 {
      font-size: 2.8rem;
      margin: 0.5rem 0 1rem;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.1rem;
    }

    /* Grid & Card Styles (Same as previous) */
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; margin-bottom: 4rem; }
    .card { background: var(--card-bg); border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; display: flex; flex-direction: column; transition: transform 0.2s, box-shadow 0.2s; }
    .card:hover { transform: translateY(-4px); box-shadow: 0 12px 24px rgba(0,0,0,0.06); }
    .card-img { height: 220px; background: var(--linen); display: flex; align-items: center; justify-content: center; color: var(--muted); font-style: italic; font-size: 0.9rem; }
    .card-body { padding: 1.25rem; display: flex; flex-direction: column; flex-grow: 1; }
    .tag { display: inline-block; background: #eef2ed; color: var(--sage); font-size: 0.75rem; padding: 0.2rem 0.6rem; border-radius: 20px; font-weight: 600; width: fit-content; margin-bottom: 0.5rem; }
    .card-body h3 { font-size: 1.2rem; margin-bottom: 0.4rem; }
    .card-body p { color: var(--muted); font-size: 0.9rem; margin-bottom: 1rem; flex-grow: 1; }
    .card-footer { display: flex; justify-content: space-between; align-items: center; border-top: 1px solid var(--border); padding-top: 0.75rem; }
    .price { font-weight: 700; color: var(--rose); }
    
    .btn { display: inline-block; background: var(--rose); color: #fff; padding: 0.5rem 1rem; border-radius: 20px; text-decoration: none; font-size: 0.85rem; font-weight: 600; border: none; cursor: pointer; transition: background 0.2s; text-align: center; }
    .btn:hover { background: var(--rose-dark); }
    
    .btn-whatsapp {
      background: var(--whatsapp);
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
    }
    .btn-whatsapp:hover { background: var(--whatsapp-dark); }

    /* Custom Order Form Section */
    .custom-section {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 3rem 2rem;
      max-width: 800px;
      margin: 0 auto;
      box-shadow: 0 10px 30px rgba(0,0,0,0.03);
    }

    .form-header {
      text-align: center;
      margin-bottom: 2rem;
    }

    .form-header h2 { font-size: 2rem; margin-bottom: 0.5rem; }
    .form-header p { color: var(--muted); }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.5rem;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .full-width { grid-column: 1 / -1; }

    .form-group label {
      font-size: 0.9rem;
      font-weight: 600;
    }

    .form-group input, 
    .form-group select, 
    .form-group textarea {
      padding: 0.8rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-family: inherit;
      font-size: 0.95rem;
      background: var(--bg);
    }

    .form-group input:focus, 
    .form-group select:focus, 
    .form-group textarea:focus {
      outline: 2px solid var(--rose);
      border-color: transparent;
    }
    
    .form-group input[type="file"] {
      padding: 0.6rem;
      background: var(--linen);
    }

    footer {
      border-top: 1px solid var(--border);
      text-align: center;
      padding: 2rem 1.5rem;
      color: var(--muted);
      font-size: 0.85rem;
      margin-top: 4rem;
    }

    @media (max-width: 768px) {
      .form-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <header>
    <nav class="nav">
      <a href="#" class="logo">Crafts by Neha</a>
      <ul class="nav-links">
        <li><a href="#collection">Collection</a></li>
        <li><a href="#custom">Custom Order</a></li>
      </ul>
    </nav>
  </header>

  <main class="container">
    <div class="hero">
      <span>Thread & Needle Collection</span>
      <h1>Handmade Embroidery Art</h1>
      <p>Intricate floral hoops, wedding date keepsakes, and personalized letter art stitched by hand on pure unbleached cotton and linen.</p>
    </div>

    <!-- Collection Grid -->
    <section id="collection" class="grid">
      <div class="card">
        <div class="card-img">[ Botanical Hoop Image ]</div>
        <div class="card-body">
          <span class="tag">Wall Art</span>
          <h3>Wildflower Meadow Hoop</h3>
          <p>Layered French knots and satin stitches featuring lavender and daisies on raw linen (8-inch hoop).</p>
          <div class="card-footer">
            <span class="price">₹1,199</span>
            <a href="https://wa.me/919876543210?text=Hi%20Neha!%20I'm%20interested%20in%20the%20Wildflower%20Meadow%20Hoop." target="_blank" class="btn btn-whatsapp">
              Order via WhatsApp
            </a>
          </div>
        </div>
      </div>
      
      <div class="card">
        <div class="card-img">[ Wedding Portrait Image ]</div>
        <div class="card-body">
          <span class="tag">Bestseller</span>
          <h3>Custom Wedding Date Hoop</h3>
          <p>Personalized floral wreath featuring couple initials and anniversary date in metallic floss.</p>
          <div class="card-footer">
            <span class="price">₹1,650</span>
            <a href="#custom" class="btn">Customize</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Custom Order Form -->
    <section id="custom" class="custom-section">
      <div class="form-header">
        <h2>Build Your Custom Hoop</h2>
        <p>Fill out the details below, and I'll send you a quote and design sketch.</p>
      </div>

      <!-- Note: Form action handles submission. For a static site, you would point this to a service like Formspree.io -->
      <form action="#" method="POST" onsubmit="event.preventDefault(); alert('Your custom request has been sent to Neha! She will contact you soon.');">
        <div class="form-grid">
          
          <div class="form-group">
            <label for="name">Your Name</label>
            <input type="text" id="name" required placeholder="e.g., Ananya Sharma">
          </div>
          
          <div class="form-group">
            <label for="contact">WhatsApp Number / Email</label>
            <input type="text" id="contact" required placeholder="+91 98765 43210">
          </div>

          <div class="form-group">
            <label for="hoopSize">Hoop Size</label>
            <select id="hoopSize" required>
              <option value="" disabled selected>Select a size...</option>
              <option value="4inch">4 Inches (Mini)</option>
              <option value="6inch">6 Inches (Standard)</option>
              <option value="8inch">8 Inches (Large)</option>
              <option value="10inch">10 Inches (Statement)</option>
            </select>
          </div>

          <div class="form-group">
            <label for="fabricColor">Fabric Color</label>
            <select id="fabricColor" required>
              <option value="" disabled selected>Select fabric...</option>
              <option value="unbleached">Unbleached Raw Cotton (Cream)</option>
              <option value="black">Black Cotton</option>
              <option value="navy">Navy Blue Linen</option>
              <option value="sage">Sage Green Linen</option>
            </select>
          </div>

          <div class="form-group full-width">
            <label for="inspiration">Upload Inspiration (Optional)</label>
            <input type="file" id="inspiration" accept="image/png, image/jpeg">
          </div>

          <div class="form-group full-width">
            <label for="details">Design Details & Text</label>
            <textarea id="details" rows="4" required placeholder="What would you like stitched? Mention specific colors, names, dates, or floral preferences..."></textarea>
          </div>

          <div class="form-group full-width">
            <button type="submit" class="btn" style="width: 100%; padding: 0.8rem; font-size: 1rem;">Submit Custom Request</button>
          </div>

        </div>
      </form>
    </section>
  </main>

  <footer>
    <p>© 2026 Crafts by Neha • Stitched by hand in Shimla, Himachal Pradesh</p>
  </footer>

</body>
</html>
