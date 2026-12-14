# Ex02 Commercial Website
## Date:

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>Grand Palace Hotel</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>GRAND PALACE</h1>
    <p>Luxury & Comfort</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Rooms</a>
    <a href="#">Facilities</a>
    <a href="#">Gallery</a>
    <a href="#">Contact</a>
</nav>

<section class="banner">
    <h2>Experience Luxury Living</h2>
    <p>Enjoy your stay with world-class comfort.</p>
    <button>Book Your Stay</button>
</section>

<h2 class="heading">Our Luxury Rooms</h2>

<section class="rooms">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1611892440504-42a792e24d32?w=500">
        <h3>Deluxe Room</h3>
        <p>Comfortable room with beautiful interiors.</p>
        <h4>₹3,000 / Night</h4>
        <button>Book Now</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=500">
        <h3>Luxury Suite</h3>
        <p>Enjoy premium facilities and elegance.</p>
        <h4>₹5,000 / Night</h4>
        <button>Book Now</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1571896349842-33c89424de2d?w=500">
        <h3>Royal Suite</h3>
        <p>Experience a peaceful and royal stay.</p>
        <h4>₹8,000 / Night</h4>
        <button>Book Now</button>
    </div>

</section>

<footer>
    <h2>GRAND PALACE HOTEL</h2>
    <p>Luxury | Comfort | Hospitality</p>
    <p>Contact: 9876543210</p>
    <p>© 2026 Grand Palace Hotel</p>
</footer>

</body>
</html>
```
```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial;
    background: #f8f5f0;
}

header {
    background: #25352d;
    color: white;
    text-align: center;
    padding: 25px;
    letter-spacing: 3px;
}

nav {
    display: flex;
    justify-content: center;
    gap: 40px;
    background: #d6c2a1;
    padding: 18px;
}

nav a {
    text-decoration: none;
    color: #25352d;
    font-weight: bold;
}

.banner {
    background: linear-gradient(#0007, #0007),
    url("https://images.unsplash.com/photo-1566073771259-6a8506099945?w=1200");
    background-size: cover;
    background-position: center;
    color: white;
    text-align: center;
    padding: 110px 20px;
}

.banner h2 {
    font-size: 40px;
    margin-bottom: 15px;
}

button {
    background: #b68b50;
    color: white;
    border: none;
    padding: 12px 25px;
    margin-top: 20px;
    cursor: pointer;
    border-radius: 5px;
}

.heading {
    text-align: center;
    margin: 35px;
    color: #25352d;
}

.rooms {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    padding: 20px;
}

.card {
    background: white;
    width: 300px;
    text-align: center;
    padding-bottom: 25px;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 12px #0002;
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.card h3, .card p, .card h4 {
    margin: 12px;
}

.card h4 {
    color: #b68b50;
}

footer {
    background: #25352d;
    color: white;
    text-align: center;
    padding: 30px;
    margin-top: 40px;
    line-height: 2;
}

@media (max-width: 600px) {
    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

    .banner h2 {
        font-size: 28px;
    }
}

```


## OUTPUT
<img width="1917" height="1047" alt="image" src="https://github.com/user-attachments/assets/ee28d412-fcb6-4d14-8840-6c1c5c6b6b6d" />

<img width="1908" height="1022" alt="image" src="https://github.com/user-attachments/assets/7ddbe2ff-d9ac-4be8-b92a-cdf494ea15f9" />



## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
