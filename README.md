# Ex.05 Restaurant Website
# Date:
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
home.html
```
<html>
<head>
    <title>ANU HOTEL - Home</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fff8ed;
            color: #39251c;
        }

        header {
            background-color: #641e16;
            color: white;
            text-align: center;
            padding: 30px;
        }

        header h1 {
            font-size: 42px;
            letter-spacing: 3px;
        }

        header p {
            margin-top: 10px;
            color: #f5d6a5;
        }

        nav {
            background-color: #3b1712;
            text-align: center;
            padding: 17px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: #f4c56b;
        }

        .hero {
            min-height: 430px;
            background: linear-gradient(
                rgba(0,0,0,0.5),
                rgba(0,0,0,0.5)
            ),
            url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1400");
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 130px 20px;
        }

        .hero h2 {
            font-size: 42px;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 19px;
            margin-bottom: 30px;
        }

        .btn {
            background-color: #d99a35;
            color: #30150e;
            padding: 13px 25px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }

        .btn:hover {
            background-color: #f5c56c;
        }

        section {
            padding: 45px 25px;
            text-align: center;
        }

        section h2 {
            color: #641e16;
            margin-bottom: 20px;
            font-size: 30px;
        }

        .about p {
            max-width: 800px;
            margin: auto;
            line-height: 1.8;
            font-size: 17px;
        }

        .features {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            margin-top: 25px;
        }

        .feature {
            background-color: white;
            padding: 25px;
            width: 250px;
            border-radius: 10px;
            box-shadow: 0 3px 12px #d9c5ae;
        }

        .feature h3 {
            color: #8b4513;
            margin-bottom: 12px;
        }

        footer {
            background-color: #3b1712;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 30px;
        }
    </style>
</head>

<body>

    <header>
        <h1>ANU HOTEL</h1>
        <p>Delicious Food • Wonderful Moments</p>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/menu/">Menu</a>
        <a href="/administration/">Administration</a>
        <a href="/contact/">Contact Us</a>
        <a href="/register/">Register</a>
    </nav>

    <div class="hero">
        <h2>Welcome to ANU HOTEL</h2>
        <p>Enjoy Fresh Food and Unforgettable Taste</p>
        <a href="/menu/" class="btn">Explore Our Menu</a>
    </div>

    <section class="about">
        <h2>About Our Restaurant</h2>

        <p>
            ANU HOTEL is a welcoming restaurant that offers
            delicious food prepared with fresh ingredients.
            We provide a comfortable dining experience with
            tasty dishes, friendly service and affordable prices.
            Visit us with your family and friends to enjoy
            wonderful food and happy moments.
        </p>
    </section>

    <section>
        <h2>Why Choose ANU HOTEL?</h2>

        <div class="features">

            <div class="feature">
                <h3>Fresh Ingredients</h3>
                <p>We prepare our food using fresh and quality ingredients.</p>
            </div>

            <div class="feature">
                <h3>Delicious Taste</h3>
                <p>Enjoy a variety of tasty dishes made with care.</p>
            </div>

            <div class="feature">
                <h3>Friendly Service</h3>
                <p>We make every customer feel welcome and comfortable.</p>
            </div>

        </div>
    </section>

    <footer>
        <p>© 2026 ANU HOTEL. All Rights Reserved.</p>
    </footer>

</body>
</html>
```
menu.html
```
{% load static %}
<html>
<head>
    <title>ANU HOTEL - Menu</title>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fff8ed;
            color: #39251c;
        }

        header {
            background-color: #641e16;
            color: white;
            text-align: center;
            padding: 30px;
        }

        header h1 {
            font-size: 38px;
        }

        nav {
            background-color: #3b1712;
            text-align: center;
            padding: 17px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 12px;
            font-weight: bold;
        }

        nav a:hover {
            color: #f4c56b;
        }

        h2 {
            text-align: center;
            color: #641e16;
            margin: 35px 0 25px;
        }

        .food-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 25px;
            padding: 20px;
        }

        .food {
            background-color: white;
            width: 260px;
            border-radius: 12px;
            overflow: hidden;
            text-align: center;
            box-shadow: 0 3px 12px #d9c5ae;
            padding-bottom: 20px;
        }

        .food img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .food h3 {
            margin: 15px 5px 10px;
            color: #641e16;
        }

        .food p {
            color: #a36a19;
            font-weight: bold;
            font-size: 19px;
        }

        footer {
            background-color: #3b1712;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 30px;
        }
    </style>
</head>

<body>

<header>
    <h1>ANU HOTEL</h1>
    <p>Explore Our Delicious Food Menu</p>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/menu/">Menu</a>
    <a href="/administration/">Administration</a>
    <a href="/contact/">Contact Us</a>
    <a href="/register/">Register</a>
</nav>

<h2>Our Special Food Menu</h2>

<div class="food-container">

    <div class="food">
        <img src="{% static 'images/Chicken Biriyani.jpg' %}" alt="Chicken Biryani">
        <h3>Chicken Biryani</h3>
        <p>₹220</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Paneer Butter Masala.jpg' %}" alt="Paneer Butter Masala">
        <h3>Paneer Butter Masala</h3>
        <p>₹180</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Mushroom Fried Rice.jpg' %}" alt="Mushroom Fried Rice">
        <h3>Mushroom Fried Rice</h3>
        <p>₹160</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Masala Dosa.jpg' %}" alt="Masala Dosa">
        <h3>Masala Dosa</h3>
        <p>₹90</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Idli.jpg' %}" alt="Idli">
        <h3>Idli</h3>
        <p>₹50</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Pani Puri.jpg' %}" alt="Pani Puri">
        <h3>Pani Puri</h3>
        <p>₹60</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Chocolate Ice Cream.jpg' %}" alt="Ice Cream">
        <h3>Chocolate Ice Cream</h3>
        <p>₹80</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Chocolate Milkshake.jpg' %}" alt="Milkshake">
        <h3>Chocolate Milkshake</h3>
        <p>₹110</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Fresh Orange Juice.jpg' %}" alt="Fresh Juice">
        <h3>Fresh Orange Juice</h3>
        <p>₹70</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Rasmalai.jpg' %}" alt="Rasmalai">
        <h3>Rasmalai</h3>
        <p>₹90</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Egg Kothu Parotta.jpg' %}" alt="Egg Kothu Parotta">
        <h3>Egg Kothu Parotta</h3>
        <p>₹140</p>
    </div>

    <div class="food">
        <img src="{% static 'images/Veg Fried Rice.jpg' %}" alt="Veg Fried Rice">
        <h3>Veg Fried Rice</h3>
        <p>₹130</p>
    </div>

</div>

<footer>
    <p>© 2026 ANU HOTEL. All Rights Reserved.</p>
</footer>

</body>
</html>

```
adminstration.html
```
<html>
<head>
    <title>ANU HOTEL - Administration</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fff8ed;
            color: #39251c;
        }

        header {
            background-color: #641e16;
            color: white;
            text-align: center;
            padding: 30px;
        }

        nav {
            background-color: #3b1712;
            text-align: center;
            padding: 17px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 12px;
            font-weight: bold;
        }

        nav a:hover {
            color: #f4c56b;
        }

        h2 {
            color: #641e16;
            text-align: center;
            margin: 30px;
        }

        .dashboard {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 25px;
            padding: 20px;
        }

        .card {
            background-color: white;
            width: 230px;
            padding: 30px;
            text-align: center;
            border-radius: 10px;
            box-shadow: 0 3px 12px #d9c5ae;
        }

        .card h3 {
            color: #8b4513;
            margin-bottom: 15px;
        }

        .card h1 {
            color: #641e16;
            font-size: 35px;
        }

        .details {
            background-color: white;
            max-width: 700px;
            margin: 20px auto;
            padding: 25px;
            border-radius: 10px;
            line-height: 2;
            box-shadow: 0 3px 12px #d9c5ae;
        }

        footer {
            background-color: #3b1712;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<header>
    <h1>ANU HOTEL</h1>
    <p>Administration Dashboard</p>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/menu/">Menu</a>
    <a href="/administration/">Administration</a>
    <a href="/contact/">Contact Us</a>
    <a href="/register/">Register</a>
</nav>

<h2>Restaurant Management Dashboard</h2>

<div class="dashboard">

    <div class="card">
        <h3>Total Food Items</h3>
        <h1>12</h1>
    </div>

    <div class="card">
        <h3>Total Orders</h3>
        <h1>85</h1>
    </div>

    <div class="card">
        <h3>Registered Customers</h3>
        <h1>60</h1>
    </div>

</div>

<h2>Restaurant Information</h2>

<div class="details">
    <h3>Hotel Management</h3>
    <p><b>Restaurant Name:</b> ANU HOTEL</p>
    <p><b>Food Categories:</b> Vegetarian and Non-Vegetarian</p>
    <p><b>Menu Items:</b> 12</p>
    <p><b>Service:</b> Dine-in and Takeaway</p>
    <p><b>Working Hours:</b> 9:00 AM – 10:00 PM</p>
    <p><b>Management:</b> Restaurant Administration Team</p>
</div>

<footer>
    <p>© 2026 ANU HOTEL. All Rights Reserved.</p>
</footer>

</body>
</html>

```
contact.html
```
<html>
<head>
    <title>ANU HOTEL - Contact Us</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fff8ed;
            color: #39251c;
        }

        header {
            background-color: #641e16;
            color: white;
            text-align: center;
            padding: 30px;
        }

        nav {
            background-color: #3b1712;
            text-align: center;
            padding: 17px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 12px;
            font-weight: bold;
        }

        nav a:hover {
            color: #f4c56b;
        }

        h2 {
            text-align: center;
            color: #641e16;
            margin: 30px;
        }

        .contact-box {
            max-width: 650px;
            background-color: white;
            padding: 30px;
            margin: 20px auto;
            border-radius: 12px;
            box-shadow: 0 3px 12px #d9c5ae;
            line-height: 2;
        }

        .contact-box h3 {
            color: #8b4513;
            margin-top: 12px;
        }

        form {
            max-width: 650px;
            margin: 20px auto;
            padding: 30px;
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 3px 12px #d9c5ae;
        }

        input, textarea {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 1px solid #c8a58c;
            border-radius: 5px;
        }

        button {
            background-color: #641e16;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        footer {
            background-color: #3b1712;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<header>
    <h1>ANU HOTEL</h1>
    <p>We Are Happy to Hear From You</p>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/menu/">Menu</a>
    <a href="/administration/">Administration</a>
    <a href="/contact/">Contact Us</a>
    <a href="/register/">Register</a>
</nav>

<h2>Contact Information</h2>

<div class="contact-box">

    <h3>Email Address</h3>
    <p>anuhotel@example.com</p>

    <h3>Phone Number</h3>
    <p>9876543210</p>

    <h3>Our Location</h3>
    <p>Chennai, Tamil Nadu, India</p>

    <h3>Opening Hours</h3>
    <p>Monday to Sunday – 9:00 AM to 10:00 PM</p>

</div>

<h2>Send Your Feedback</h2>

<form onsubmit="alert('Thank you for your feedback!'); return false;">

    <input type="text" placeholder="Enter Your Name" required>

    <input type="email" placeholder="Enter Your Email" required>

    <textarea rows="5" placeholder="Write Your Message" required></textarea>

    <button type="submit">Submit Feedback</button>

</form>

<footer>
    <p>© 2026 ANU HOTEL. All Rights Reserved.</p>
</footer>

</body>
</html>

```
register.html
```
<html>
<head>
    <title>ANU HOTEL - Register</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fff8ed;
            color: #39251c;
        }

        header {
            background-color: #641e16;
            color: white;
            text-align: center;
            padding: 30px;
        }

        nav {
            background-color: #3b1712;
            text-align: center;
            padding: 17px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 12px;
            font-weight: bold;
        }

        nav a:hover {
            color: #f4c56b;
        }

        h2 {
            text-align: center;
            color: #641e16;
            margin: 30px;
        }

        form {
            max-width: 550px;
            margin: 25px auto;
            padding: 30px;
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 3px 12px #d9c5ae;
        }

        label {
            font-weight: bold;
            color: #641e16;
        }

        input, select {
            width: 100%;
            padding: 12px;
            margin: 10px 0 18px;
            border: 1px solid #c8a58c;
            border-radius: 5px;
        }

        button {
            background-color: #641e16;
            color: white;
            padding: 13px;
            width: 100%;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
        }

        button:hover {
            background-color: #9b3829;
        }

        footer {
            background-color: #3b1712;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<header>
    <h1>ANU HOTEL</h1>
    <p>Join Our Restaurant Family</p>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/menu/">Menu</a>
    <a href="/administration/">Administration</a>
    <a href="/contact/">Contact Us</a>
    <a href="/register/">Register</a>
</nav>

<h2>Customer Registration</h2>

<form onsubmit="alert('Registration completed successfully!'); return false;">

    <label>Full Name:</label>
    <input type="text" placeholder="Enter Your Full Name" required>

    <label>Email Address:</label>
    <input type="email" placeholder="Enter Your Email" required>

    <label>Phone Number:</label>
    <input type="tel" placeholder="Enter Your Phone Number" required>

    <label>Gender:</label>
    <select required>
        <option value="">Select Gender</option>
        <option>Male</option>
        <option>Female</option>
        <option>Other</option>
    </select>

    <label>Date of Birth:</label>
    <input type="date" required>

    <label>Address:</label>
    <input type="text" placeholder="Enter Your Address" required>

    <button type="submit">Register Now</button>

</form>

<footer>
    <p>© 2026 ANU HOTEL. All Rights Reserved.</p>
</footer>

</body>
</html>
```
# OUTPUT:
<img width="1919" height="918" alt="Screenshot 2026-12-07 111232" src="https://github.com/user-attachments/assets/d36654df-fab8-4f13-8886-c31a7f5e5d0f" />

<img width="1920" height="1014" alt="Screenshot 2026-12-07 111256" src="https://github.com/user-attachments/assets/0827629e-b0ff-461c-9820-b699dbbcee3a" />

<img width="1920" height="993" alt="Screenshot 2026-12-07 111310" src="https://github.com/user-attachments/assets/e9846ef1-5437-4f9e-881e-39adaef66f66" />

<img width="1920" height="1028" alt="Screenshot 2026-12-07 111353" src="https://github.com/user-attachments/assets/8b7aec3a-abc7-4311-9658-598dd1f336c6" />

<img width="1915" height="1025" alt="Screenshot 2026-12-07 111417" src="https://github.com/user-attachments/assets/0290fdb4-6d14-4cee-b77d-ba95d3ca34cb" />

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
