# Ex.05 Complex Problem: Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
name:Gopinath n
ref no:26007691

```<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden Restaurant</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, sans-serif;
      color: #2d211b;
      background: #fffaf4;
      line-height: 1.6;
    }

    header {
      background: #fff;
      padding: 16px 8%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      box-shadow: 0 2px 12px #00000012;
    }

    .logo {
      color: #b84020;
      font-size: 23px;
      font-weight: bold;
    }

    nav a {
      color: #382821;
      text-decoration: none;
      margin-left: 24px;
      font-weight: 600;
    }

    nav a:hover {
      color: #c34b27;
    }

    .hero {
      min-height: 460px;
      padding: 70px 8%;
      display: flex;
      align-items: center;
      color: white;
      background:
        linear-gradient(90deg, #24140ee8, #24140e55),
        url("https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1600&q=85")
        center/cover;
    }

    .hero-content {
      max-width: 570px;
    }

    .hero h1 {
      font-size: clamp(40px, 6vw, 64px);
      line-height: 1.1;
      margin: 12px 0 18px;
    }

    .hero p {
      font-size: 18px;
      margin-bottom: 26px;
    }

    .button {
      display: inline-block;
      background: #d6572d;
      color: white;
      padding: 12px 22px;
      border-radius: 6px;
      text-decoration: none;
      font-weight: bold;
    }

    .button:hover {
      background: #ad3f1d;
    }

    section {
      padding: 64px 8%;
    }

    .section-heading {
      text-align: center;
      margin-bottom: 34px;
    }

    .section-heading h2 {
      color: #a83d20;
      font-size: 34px;
      margin-bottom: 7px;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .food-card {
      overflow: hidden;
      background: white;
      border-radius: 12px;
      box-shadow: 0 5px 18px #44210d12;
    }

    .food-card img {
      width: 100%;
      height: 210px;
      object-fit: cover;
      display: block;
    }

    .food-info {
      padding: 18px;
    }

    .food-info h3 {
      font-size: 20px;
      margin-bottom: 5px;
    }

    .food-info p {
      color: #75665e;
      min-height: 48px;
    }

    .price {
      color: #b84020;
      font-weight: bold;
      font-size: 18px;
      margin-top: 10px;
    }

    .services {
      background: #f6e8db;
    }

    .service-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
      text-align: center;
    }

    .service-card {
      background: white;
      border-radius: 12px;
      padding: 25px 18px;
    }

    .service-card .icon {
      font-size: 38px;
    }

    .service-card h3 {
      margin: 8px 0;
      color: #a83d20;
    }

    .about {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 36px;
      align-items: center;
    }

    .about img {
      width: 100%;
      height: 320px;
      object-fit: cover;
      border-radius: 12px;
    }

    .about h2 {
      color: #a83d20;
      font-size: 32px;
      margin-bottom: 12px;
    }

    .contact {
      text-align: center;
      background: #3b2118;
      color: white;
    }

    .contact h2 {
      font-size: 32px;
      margin-bottom: 10px;
    }

    .contact p {
      margin: 6px 0;
    }

    footer {
      background: #24140e;
      color: #f7e9df;
      text-align: center;
      padding: 16px;
    }

    @media (max-width: 800px) {
      header {
        flex-direction: column;
        gap: 12px;
      }

      nav a {
        margin: 0 8px;
      }

      .menu-grid,
      .service-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .about {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 540px) {
      .menu-grid,
      .service-grid {
        grid-template-columns: 1fr;
      }

      section {
        padding: 48px 6%;
      }
    }
  </style>
</head>

<body>
  <header>
    <div class="logo">🍽 Spice Garden</div>

    <nav>
      <a href="#home">Home</a>
      <a href="#menu">Menu</a>
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content">
        <p>FRESH FOOD · WARM HOSPITALITY</p>
        <h1>Good food brings us together.</h1>
        <p>
          Enjoy freshly prepared meals made with quality ingredients
          and served with care.
        </p>
        <a class="button" href="#menu">Explore Our Menu</a>
      </div>
    </section>

    <section id="menu">
      <div class="section-heading">
        <h2>Popular Dishes</h2>
        <p>Some of our guests’ favourite meals</p>
      </div>

      <div class="menu-grid">
        <article class="food-card">
          <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=900&q=80" alt="Freshly baked pizza">
          <div class="food-info">
            <h3>Garden Pizza</h3>
            <p>Cheese, fresh vegetables and our house tomato sauce.</p>
            <div class="price">₹249</div>
          </div>
        </article>

        <article class="food-card">
          <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=900&q=80" alt="Burger with lettuce and tomato">
          <div class="food-info">
            <h3>Classic Veg Burger</h3>
            <p>A crispy vegetable patty with lettuce and house sauce.</p>
            <div class="price">₹179</div>
          </div>
        </article>

        <article class="food-card">
          <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=900&q=80" alt="Fresh salad bowl">
          <div class="food-info">
            <h3>Fresh Salad Bowl</h3>
            <p>A colourful bowl of greens, vegetables and light dressing.</p>
            <div class="price">₹149</div>
          </div>
        </article>
      </div>
    </section>

    <section class="services" id="services">
      <div class="section-heading">
        <h2>Our Services</h2>
        <p>Good food, served the way you like it</p>
      </div>

      <div class="service-grid">
        <div class="service-card">
          <div class="icon">🪑</div>
          <h3>Dine In</h3>
          <p>Enjoy a relaxed meal in our welcoming restaurant.</p>
        </div>

        <div class="service-card">
          <div class="icon">🛍️</div>
          <h3>Takeaway</h3>
          <p>Pick up your favourite dishes and enjoy them anywhere.</p>
        </div>

        <div class="service-card">
          <div class="icon">🛵</div>
          <h3>Delivery</h3>
          <p>Freshly prepared food delivered to your doorstep.</p>
        </div>
      </div>
    </section>

    <section class="about" id="about">
      <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=1000&q=80" alt="Restaurant dining area">
      <div>
        <h2>Welcome to Spice Garden</h2>
        <p>
          We are a neighbourhood restaurant serving tasty food in a
          friendly setting. Our menu brings together familiar favourites
          and freshly prepared dishes for the whole family.
        </p>
        <br>
        <p>
          Visit us for lunch, dinner or a special meal with friends.
          We look forward to welcoming you.
        </p>
      </div>
    </section>

    <section class="contact" id="contact">
      <h2>Visit Us</h2>
      <p>12, Main Road, Chennai</p>
      <p>Open every day: 11:00 AM – 10:00 PM</p>
      <p>Phone: +91 98765 43210</p>
    </section>
  </main>

  <footer>
    <p>© 2026 Spice Garden Restaurant</p>
  </footer>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden Restaurant</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, sans-serif;
      color: #2d211b;
      background: #fffaf4;
      line-height: 1.6;
    }

    header {
      background: #fff;
      padding: 16px 8%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      box-shadow: 0 2px 12px #00000012;
    }

    .logo {
      color: #b84020;
      font-size: 23px;
      font-weight: bold;
    }

    nav a {
      color: #382821;
      text-decoration: none;
      margin-left: 24px;
      font-weight: 600;
    }

    nav a:hover {
      color: #c34b27;
    }

    .hero {
      min-height: 460px;
      padding: 70px 8%;
      display: flex;
      align-items: center;
      color: white;
      background:
        linear-gradient(90deg, #24140ee8, #24140e55),
        url("https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1600&q=85")
        center/cover;
    }

    .hero-content {
      max-width: 570px;
    }

    .hero h1 {
      font-size: clamp(40px, 6vw, 64px);
      line-height: 1.1;
      margin: 12px 0 18px;
    }

    .hero p {
      font-size: 18px;
      margin-bottom: 26px;
    }

    .button {
      display: inline-block;
      background: #d6572d;
      color: white;
      padding: 12px 22px;
      border-radius: 6px;
      text-decoration: none;
      font-weight: bold;
    }

    .button:hover {
      background: #ad3f1d;
    }

    section {
      padding: 64px 8%;
    }

    .section-heading {
      text-align: center;
      margin-bottom: 34px;
    }

    .section-heading h2 {
      color: #a83d20;
      font-size: 34px;
      margin-bottom: 7px;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .food-card {
      overflow: hidden;
      background: white;
      border-radius: 12px;
      box-shadow: 0 5px 18px #44210d12;
    }

    .food-card img {
      width: 100%;
      height: 210px;
      object-fit: cover;
      display: block;
    }

    .food-info {
      padding: 18px;
    }

    .food-info h3 {
      font-size: 20px;
      margin-bottom: 5px;
    }

    .food-info p {
      color: #75665e;
      min-height: 48px;
    }

    .price {
      color: #b84020;
      font-weight: bold;
      font-size: 18px;
      margin-top: 10px;
    }

    .services {
      background: #f6e8db;
    }

    .service-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
      text-align: center;
    }

    .service-card {
      background: white;
      border-radius: 12px;
      padding: 25px 18px;
    }

    .service-card .icon {
      font-size: 38px;
    }

    .service-card h3 {
      margin: 8px 0;
      color: #a83d20;
    }

    .about {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 36px;
      align-items: center;
    }

    .about img {
      width: 100%;
      height: 320px;
      object-fit: cover;
      border-radius: 12px;
    }

    .about h2 {
      color: #a83d20;
      font-size: 32px;
      margin-bottom: 12px;
    }

    .contact {
      text-align: center;
      background: #3b2118;
      color: white;
    }

    .contact h2 {
      font-size: 32px;
      margin-bottom: 10px;
    }

    .contact p {
      margin: 6px 0;
    }

    footer {
      background: #24140e;
      color: #f7e9df;
      text-align: center;
      padding: 16px;
    }

    @media (max-width: 800px) {
      header {
        flex-direction: column;
        gap: 12px;
      }

      nav a {
        margin: 0 8px;
      }

      .menu-grid,
      .service-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .about {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 540px) {
      .menu-grid,
      .service-grid {
        grid-template-columns: 1fr;
      }

      section {
        padding: 48px 6%;
      }
    }
  </style>
</head>

<body>
  <header>
    <div class="logo">🍽 Spice Garden</div>

    <nav>
      <a href="#home">Home</a>
      <a href="#menu">Menu</a>
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content">
        <p>FRESH FOOD · WARM HOSPITALITY</p>
        <h1>Good food brings us together.</h1>
        <p>
          Enjoy freshly prepared meals made with quality ingredients
          and served with care.
        </p>
        <a class="button" href="#menu">Explore Our Menu</a>
      </div>
    </section>

    <section id="menu">
      <div class="section-heading">
        <h2>Popular Dishes</h2>
        <p>Some of our guests’ favourite meals</p>
      </div>

      <div class="menu-grid">
        <article class="food-card">
          <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=900&q=80" alt="Freshly baked pizza">
          <div class="food-info">
            <h3>Garden Pizza</h3>
            <p>Cheese, fresh vegetables and our house tomato sauce.</p>
            <div class="price">₹249</div>
          </div>
        </article>

        <article class="food-card">
          <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=900&q=80" alt="Burger with lettuce and tomato">
          <div class="food-info">
            <h3>Classic Veg Burger</h3>
            <p>A crispy vegetable patty with lettuce and house sauce.</p>
            <div class="price">₹179</div>
          </div>
        </article>

        <article class="food-card">
          <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=900&q=80" alt="Fresh salad bowl">
          <div class="food-info">
            <h3>Fresh Salad Bowl</h3>
            <p>A colourful bowl of greens, vegetables and light dressing.</p>
            <div class="price">₹149</div>
          </div>
        </article>
      </div>
    </section>

    <section class="services" id="services">
      <div class="section-heading">
        <h2>Our Services</h2>
        <p>Good food, served the way you like it</p>
      </div>

      <div class="service-grid">
        <div class="service-card">
          <div class="icon">🪑</div>
          <h3>Dine In</h3>
          <p>Enjoy a relaxed meal in our welcoming restaurant.</p>
        </div>

        <div class="service-card">
          <div class="icon">🛍️</div>
          <h3>Takeaway</h3>
          <p>Pick up your favourite dishes and enjoy them anywhere.</p>
        </div>

        <div class="service-card">
          <div class="icon">🛵</div>
          <h3>Delivery</h3>
          <p>Freshly prepared food delivered to your doorstep.</p>
        </div>
      </div>
    </section>

    <section class="about" id="about">
      <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=1000&q=80" alt="Restaurant dining area">
      <div>
        <h2>Welcome to Spice Garden</h2>
        <p>
          We are a neighbourhood restaurant serving tasty food in a
          friendly setting. Our menu brings together familiar favourites
          and freshly prepared dishes for the whole family.
        </p>
        <br>
        <p>
          Visit us for lunch, dinner or a special meal with friends.
          We look forward to welcoming you.
        </p>
      </div>
    </section>

    <section class="contact" id="contact">
      <h2>Visit Us</h2>
      <p>12, Main Road, Chennai</p>
      <p>Open every day: 11:00 AM – 10:00 PM</p>
      <p>Phone: +91 98765 43210</p>
    </section>
  </main>

  <footer>
    <p>© 2026 Spice Garden Restaurant</p>
  </footer>
</body>
</html>
```


## OUTPUT:
<img width="1847" height="838" alt="image" src="https://github.com/user-attachments/assets/88e7cefd-3cac-4f44-bc75-97df8a56db8e" />
<img width="1887" height="895" alt="image" src="https://github.com/user-attachments/assets/77cfa768-1583-4c2b-818e-b15b783c2571" />
<img width="1827" height="896" alt="image" src="https://github.com/user-attachments/assets/77b91f38-93a5-4f30-828c-19233a3b815b" />
<img width="1077" height="532" alt="image" src="https://github.com/user-attachments/assets/3d770f36-bcd9-45e3-9ec1-ffb926345b4f" />



## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
