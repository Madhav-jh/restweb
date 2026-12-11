# Ex.07 Restaurant Website
## Date:10/12/2026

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
Publish the website in the given URL.

## PROGRAM:
```
{% load static %}
<!DOCTYPE html>
<html>
<head>
  <title>Food Paradise</title>
  <style>
    html { scroll-behavior: smooth; }
    body { font-family: Arial; margin: 0; background: #fff8f0; }

    /* Navbar */
    nav { background: #222; padding: 15px; text-align: center; position: sticky; top: 0; }
    nav a { color: white; margin: 0 15px; text-decoration: none; font-weight: bold; }
    nav a:hover { color: orange; }

    /* Banner */
    .hero { background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('{% static "hero.jpg" %}'); background-size: cover; background-position: center; height: 380px; color: white; text-align: center; padding-top: 120px; }
    .hero h1 { font-size: 48px; margin: 0; letter-spacing: 2px; }
    .btn { background: #e65100; color: white; padding: 10px 25px; text-decoration: none; border-radius: 25px; display: inline-block; margin-top: 15px; }
    .btn:hover { background: #bf360c; }

    /* Common */
    h2 { text-align: center; color: #e65100; margin: 50px 0 20px; font-size: 32px; }
    .cards { display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; padding: 0 20px; }
    .card { background: white; width: 200px; border-radius: 15px; text-align: center; box-shadow: 0 4px 10px rgba(0,0,0,0.2); overflow: hidden; padding-bottom: 15px; position: relative; transition: 0.3s; }
    .card:hover { transform: scale(1.05); }
    .card img { width: 100%; height: 140px; object-fit: cover; }
    .chef { font-size: 60px; padding-top: 15px; }
    .c1 { border-top: 6px solid red; }
    .c2 { border-top: 6px solid green; }
    .c3 { border-top: 6px solid blue; }
    .c4 { border-top: 6px solid orange; }

    /* About */
    .about { display: flex; justify-content: center; align-items: center; gap: 30px; flex-wrap: wrap; padding: 0 20px; }
    .about img { width: 300px; height: 200px; object-fit: cover; border-radius: 15px; }
    .about p { width: 350px; font-size: 18px; line-height: 1.6; }

    /* Price badge */
    .price { position: absolute; top: 10px; right: 10px; background: #e65100; color: white; padding: 5px 10px; border-radius: 15px; font-weight: bold; }

    /* Offer */
    .offer { background: linear-gradient(to right, #ff6f00, #d81b60, #6a1b9a); color: white; text-align: center; padding: 40px 20px; margin-top: 50px; }
    .offer h2 { color: white; margin: 0 0 10px; }

    /* Gallery */
    .gallery img { width: 200px; height: 150px; object-fit: cover; border-radius: 10px; transition: 0.3s; }
    .gallery img:hover { transform: scale(1.1); }

    /* Reviews */
    .review { width: 250px; padding: 20px; }
    .stars { color: gold; font-size: 22px; }

    /* Contact and footer */
    .contact { text-align: center; font-size: 18px; line-height: 1.8; }
    footer { background: #222; color: white; text-align: center; padding: 15px; margin-top: 40px; }

    /* Mobile */
    @media (max-width: 600px) {
      .hero h1 { font-size: 30px; }
      .about p { width: 100%; }
    }
  </style>
</head>
<body>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#chefs">Chefs</a>
    <a href="#menu">Menu</a>
    <a href="#reviews">Reviews</a>
    <a href="#contact">Contact</a>
  </nav>

  <div class="hero" id="home">
    <h1>Welcome to Food Paradise</h1>
    <p>Enjoy delicious food with us!</p>
    <a class="btn" href="#menu">View Menu</a>
  </div>

  <h2 id="about">About Us</h2>
  <div class="about">
    <img src="{% static 'burger.jpg' %}">
    <p>At Food Paradise we cook fresh food every day. From cheesy pizza to sweet ice cream, every dish is made with love by our chefs.</p>
  </div>

  <h2 id="chefs">Meet Our Chefs</h2>
  <div class="cards">
    <div class="card c1"><div class="chef">👨‍🍳</div><h3>Chef Raj</h3><p>Pizza Expert</p></div>
    <div class="card c2"><div class="chef">👩‍🍳</div><h3>Chef Meena</h3><p>Pasta Expert</p></div>
    <div class="card c3"><div class="chef">🧑‍🍳</div><h3>Chef Arun</h3><p>Burger Expert</p></div>
  </div>

  <h2 id="menu">Our Menu</h2>
  <div class="cards">
    <div class="card c1"><span class="price">₹199</span><img src="{% static 'pizza.jpg' %}"><h3>Pizza</h3><p>Hot and cheesy</p></div>
    <div class="card c2"><span class="price">₹99</span><img src="{% static 'burger.jpg' %}"><h3>Burger</h3><p>Juicy and tasty</p></div>
    <div class="card c3"><span class="price">₹149</span><img src="{% static 'pasta.jpg' %}"><h3>Pasta</h3><p>Creamy and fresh</p></div>
    <div class="card c4"><span class="price">₹79</span><img src="{% static 'icecream.jpg' %}"><h3>Ice Cream</h3><p>Cool and sweet</p></div>
  </div>

  <div class="offer">
    <h2>Special Offer</h2>
    <p>Buy any Pizza and get an Ice Cream free this weekend!</p>
  </div>

  <h2>Gallery</h2>
  <div class="cards gallery">
    <img src="{% static 'pizza.jpg' %}">
    <img src="{% static 'burger.jpg' %}">
    <img src="{% static 'pasta.jpg' %}">
    <img src="{% static 'icecream.jpg' %}">
  </div>

  <h2 id="reviews">What Our Customers Say</h2>
  <div class="cards">
    <div class="card review c1"><div class="stars">★★★★★</div><p>Best pizza in town!</p></div>
    <div class="card review c2"><div class="stars">★★★★★</div><p>Lovely food and friendly chefs.</p></div>
    <div class="card review c4"><div class="stars">★★★★☆</div><p>Great ice cream, will come again.</p></div>
  </div>

  <h2 id="contact">Contact Us</h2>
  <div class="contact">
    <p>📍 Chennai, Tamil Nadu</p>
    <p>🕒 Open daily: 10 AM to 10 PM</p>
    <a class="btn" href="#home">Back to Top</a>
  </div>

  <footer>© 2026 Food Paradise</footer>
</body>
</html>

contact.html

<!DOCTYPE html>
<html>
<head>
    <title>Contact Us</title>
</head>
<body>
    <h1>Contact Us</h1>

    <p>Email: foodparadise@gmail.com</p>
    <p>Phone: 9876543210</p>

    <a href="/">Back to Home</a>
</body>
</html>

style.css
html { scroll-behavior: smooth; }
body { font-family: Arial; margin: 0; background: #fff8f0; }
nav { background: #222; padding: 15px; text-align: center; position: sticky; top: 0; }
nav a { color: white; margin: 0 15px; text-decoration: none; font-weight: bold; }
nav a:hover { color: orange; }
.hero { background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('hero.jpg'); background-size: cover; background-position: center; height: 350px; color: white; text-align: center; padding-top: 110px; }
.hero h1 { font-size: 45px; margin: 0; }
.btn { background: #e65100; color: white; padding: 10px 25px; text-decoration: none; border-radius: 25px; display: inline-block; margin-top: 15px; }
h2 { text-align: center; color: #e65100; margin: 40px 0 20px; }
.cards { display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; padding: 0 20px; }
.card { background: white; width: 200px; border-radius: 15px; text-align: center; box-shadow: 0 4px 10px rgba(0,0,0,0.2); overflow: hidden; padding-bottom: 15px; }
.card img { width: 100%; height: 140px; object-fit: cover; }
.chef { font-size: 60px; padding-top: 15px; }
.c1 { border-top: 6px solid red; }
.c2 { border-top: 6px solid green; }
.c3 { border-top: 6px solid blue; }
.c4 { border-top: 6px solid orange; }
footer { background: #222; color: white; text-align: center; padding: 15px; margin-top: 40px; }
```

## OUTPUT:
![alt text](<Screenshot 2026-12-11 194448.png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
