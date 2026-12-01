# Ex.05 Complex Problem: Restaurant Website
## Date: 1-12-2026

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
```
home.html

 <html>
<head>
    
    <title>Maison Francaise - Home</title>

    <link rel="stylesheet" href="home.css">
</head>
<body>

    <div class="page">

        
        <nav class="navbar">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>

        
        <main class="home-content">

            <h1>MAISON FRANCAISE</h1>

            <h2>The elegance of French cuisine!</h2>

            <p class="quote">
                "A little taste of Paris, in every bite."
            </p>

            <p class="intro">
                Experience the charm of France with classic recipes,
                fresh ingredients, and warm hospitality.
            </p>

            
            <div class="home-images">

                <img src="images.jpg"
                     alt="French restaurant interior">

                <img src="images (2).jpg"
                     alt="French cuisine">

            </div>

        </main>

        
        <footer>
            &copy; Designed by S.Surajkanth (26014162)
        </footer>

    </div>

</body>
</html>

home.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Georgia, "Times New Roman", serif;
    
    
}

.page {
    width: calc(100% - 26px);
    min-height: calc(100vh - 26px);
    margin: 13px;
    padding: 25px 20px 50px;
    position: relative;

    background:
        linear-gradient(rgba(20, 15, 12, 0.4),
        rgba(20, 15, 12, 0.5)),
        url("images (3).jpg");

    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}



.navbar {
    width: 600px;
    max-width: 100%;
    margin-left: auto;

    display: flex;
    justify-content: space-around;
    align-items: center;

    padding: 15px;
    background-color: #f2f5f7;
    border: 2px solid black;
}

.navbar a {
    color: #392b3c;
    font-size: 16px;
    font-weight: bold;
}

 

h1 {
    color: #a8f0ec;
    font-family: Arial, sans-serif;
    font-size: 85px;
    font-weight: bold;
    margin-top: 25px;
    margin-bottom: 0;
}

h2 {
    font-family: Arial, sans-serif;
    font-size: 35px;
    font-weight: normal;
    margin-top: 0;
    color: #fff3d7;
}

.quote {
    text-align: center;
    font-size: 23px;
    font-style: italic;
    color: #fff3d7;
}

.intro {
    text-align: center;
    font-family: Arial, sans-serif;
    font-size: 20px;
    margin: 25px 0;
    color: #fff3d7;
}



.home-images {
    display: flex;
    justify-content: space-around;
    gap: 6%;
    width: 92%;
    margin: auto;
}

.home-images img {
    width: 48%;
    height: 300px;
    object-fit: cover;
}



footer {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;

    background-color: gray;
    color: black;
    text-align: center;
    padding: 5px;
}



menu.html

<html>
<head>
    
    <title>Maison Française - Menu</title>

    <link rel="stylesheet" href="menu.css">
</head>
<body>

    <div class="page">

        
        <nav class="navbar">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>

        
        <main>
    <h1 class="page-title">MENU</h1>
    <section class="menu-grid">
      <div class="food-card">
                    <img src="images (1).jpg" alt="Ratatouille">
                    <h3>Ratatouille</h3>
                    <p>Rs. 190/-</p>
                </div>

                <div class="food-card">
                    <img src="IMGES.jpg" alt="Beef Bourguignon">
                    <h3>Bourguignon</h3>
                    <p>Rs. 180/-</p>
                </div>

                <div class="food-card">
                    <img src="Coq Au Vin.jpg" alt="Coq au Vin">
                    <h3>Coq au Vin</h3>
                    <p>Rs. 200/-</p>
                </div>

                <div class="food-card">
                    <img src="Onion soup.jpg" alt="French Onion Soup">
                    <h3>Onion Soup</h3>
                    <p>Rs. 220/-</p>
                </div>

                <div class="food-card">
                    <img src="Quiche Lorraine.jpg" alt="Quiche Lorraine">
                    <h3>Quiche</h3>
                    <p>Rs. 170/-</p>
                </div>

                <div class="food-card">
                    <img src="Bouillabaisse.jpg" alt="Bouillabaisse">
                    <h3>Bouillabaisse</h3>
                    <p>Rs. 210/-</p>
                </div>

                <div class="food-card">
                    <img src="Crepes.jpg" alt="Crêpes">
                    <h3>Crêpes</h3>
                    <p>Rs. 150/-</p>
                </div>

                <div class="food-card">
                    <img src="Creme.jpg" alt="Crème Brûlée">
                    <h3>Crème Brûlée</h3>
                    <p>Rs. 200/-</p>
                </div>
      
    </section>
  </main>

        
        <footer>
            &copy; Designed by S. Surajkanth (26014162)
        </footer>

    </div>

</body>
</html>

menu.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Georgia, "Times New Roman", serif;
    background-color: #241a16;
    color: white;
}

.page {
    width: calc(100% - 26px);
    min-height: calc(100vh - 26px);
    margin: 13px;
    padding: 25px 20px 50px;

    background:
        linear-gradient(rgba(20, 15, 12, 0.35),
        rgba(20, 15, 12, 0.45)),
        url("images (3).jpg");

    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}



.navbar {
    width: 600px;
    max-width: 100%;
    margin-left: auto;

    display: flex;
    justify-content: space-around;
    align-items: center;

    padding: 15px;
    background-color: #f2f5f7;
    border: 2px solid black;
}

.navbar a {
    color: #392b3c;
    font-size: 16px;
    font-weight: bold;
}



.page-title {
    color: #a8f0ec;
    font-family: Arial, sans-serif;
    font-size: 85px;
    font-weight: bold;
    margin: 25px 0 45px;
}



.menu-grid {
    display: grid;
    grid-template-columns: repeat(8, 1fr);
    gap: 12px;
}

.food-card {
    background-color: #f4f2d7;
    color: black;
    text-align: center;
    border-radius: 12px;
    padding: 18px 12px;
}

.food-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 9px;
}

.food-card h2 {
    font-size: 22px;
    margin: 14px 0;
}

.food-card p {
    font-size: 16px;
    margin: 10px 0;
}



footer {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;

    background-color: gray;
    color: black;
    text-align: center;
    padding: 5px;
}

admin.html

<html>
<head>
    
    <title>Maison Francaise - Administration</title>

    <link rel="stylesheet" href="admin.css">
</head>
<body>

    <div class="page">

        
        <nav class="navbar">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>

      
  <main>
    <h1 class="page-title">ADMINISTRATION</h1>
    <section class="team-grid">
      <div class="team-card"><img src="Surajkanth.jpeg" alt="S.Surajkanth"><h3>Surajkanth</h3><p>CEO, Co-Founder</p></div>
      <div class="team-card"><img src="Remy.webp" alt="Remy"><h3>Remy</h3><p>Head Chef</p></div>
      <div class="team-card"><img src="hero.webp" alt="Alfredo Linguini"><h3>Alfredo Linguini</h3><p>Operations Manager</p></div>
      <div class="team-card"><img src="tatou.webp" alt="Colette Tatou"><h3>Colette Tatou</h3><p>Customer Service Manager</p></div>
      <div class="team-card"><img src="ego.webp" alt="Anton Ego"><h3>Anton Ego</h3><p>Marketing Manager</p></div>
      <div class="team-card"><img src="Auguste.webp" alt="Auguste Gusteau"><h3>Auguste Gusteau</h3><p>Co-Founder</p></div>
    </section>
  </main>

        
        <footer>
            &copy; Designed by S. Surajkanth (26014162)
        </footer>

    </div>

</body>
</html>

admin.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Georgia, "Times New Roman", serif;
    background-color: #241a16;
    color: white;
}

.page {
    width: calc(100% - 26px);
    min-height: calc(100vh - 26px);
    margin: 13px;
    padding: 25px 20px 50px;

    background:
        linear-gradient(rgba(20, 15, 12, 0.35),
        rgba(20, 15, 12, 0.45)),
        url("images (3).jpg");

    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}



.navbar {
    width: 600px;
    max-width: 100%;
    margin-left: auto;

    display: flex;
    justify-content: space-around;
    align-items: center;

    padding: 15px;
    background-color: #f2f5f7;
    border: 2px solid black;
}

.navbar a {
    color: #392b3c;
    font-size: 16px;
    font-weight: bold;
}



.page-title {
    color: #a8f0ec;
    font-family: Arial, sans-serif;
    font-size: 85px;
    font-weight: bold;
    margin: 25px 0 45px;
}



.team-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 12px;
}

.team-card {
    background-color: #f4f2d7;
    color: black;
    text-align: center;
    border-radius: 12px;
    padding: 18px 12px;
}

.team-card img {
    width: 100%;
    max-width: 210px;
    height: 230px;
    object-fit: cover;
    border-radius: 50%;
}

.team-card h2 {
    font-size: 22px;
    margin: 14px 0;
}

.team-card p {
    font-size: 16px;
    margin: 10px 0;
}



footer {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;

    background-color: gray;
    color: black;
    text-align: center;
    padding: 5px;
}

contact.html

<html>
<head>
    
    <title>Maison Francaise - Contact</title>

    <link rel="stylesheet" href="contact .css">
</head>
<body>

    <div class="page">

        
        <nav class="navbar">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>

        
        <main class="contact-content">
            <h1 class="page-title">CONTACT</h1>
            <section class="contact-details">
                <h2>Visit us at:</h2>
                <p>Maison Francaise,<br>Rue de Rivoli, Ile-de-France<br>France</p>
                <h2>Opening Hours:</h2>
                <p>10:00 am - 10:00 pm</p>
                <h2>Phone:</h2>
                <p>9840194311</p>
                <h2>Email ID:</h2>
                <p>maisonfrancaise10@gmail.com</p>
            </section>
        </main>

        
        <footer>
            &copy; Designed by S. Surajkanth (26014162)
        </footer>

    </div>

</body>
</html>

contact.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Georgia, "Times New Roman", serif;
    background-color: #241a16;
    color: white;
}

.page {
    width: calc(100% - 26px);
    min-height: calc(100vh - 26px);
    margin: 13px;
    padding: 25px 20px 50px;

    background:
        linear-gradient(rgba(20, 15, 12, 0.35),
        rgba(20, 15, 12, 0.45)),
        url("images (3).jpg");

    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}


.navbar {
    width: 600px;
    max-width: 100%;
    margin-left: auto;

    display: flex;
    justify-content: space-around;
    align-items: center;

    padding: 15px;
    background-color: #f2f5f7;
    border: 2px solid black;
}

.navbar a {
    color: #392b3c;
    font-size: 16px;
    font-weight: bold;
}



.page-title {
    color: #a8f0ec;
    font-family: Arial, sans-serif;
    font-size: 85px;
    font-weight: bold;
    margin: 25px 0 45px;
}



.contact-content {
    min-height: 620px;
}

.contact-details {
    margin: 35px 0 0 4%;
    max-width: 430px;
}

.contact-details h2 {
    font-size: 28px;
    margin: 30px 0 12px;
    color: #fff3d7;
}

.contact-details p {
    font-size: 17px;
    line-height: 1.5;
}

.contact-details a {
    color: white;
}



footer {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;

    background-color: gray;
    color: black;
    text-align: center;
    padding: 5px;
}

```


## OUTPUT:
![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
