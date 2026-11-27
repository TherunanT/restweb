# Ex.06 Complex Problem: Restaurant Website
## Date: 27-11-2026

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
        <title>Home</title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
        <header>
            <div class="container">
                <h2 class="logo">FoodCraft</h2>
                <div class="navi">
                    <ul>
                        <a href="home.html"><li>HOME</li></a>
                        <a href="menu.html"><li>MENU</li></a>
                        <a href="administration.html"><li>ADMINISTRATION</li></a>
                        <a href="contact.html"><li>CONTACT US</li></a>
                    </ul>
                </div>
            </div>
        </header>
        <div class="content">
            <h2>Welcome to FoodCraft</h2>
            <h3>"Eat Well, Waste Less."</h3>
            <p>Discover a world of delicious flavours, freshly prepared dishes and unforgettable dining experiences.<br> 
                Good food brings people together!</p>
        </div>
        <div class="image">
            
            
        </div>
        <footer>
            <h3>&copy; Therunan T (26019307) </h3>
        </footer>

    </body>
</html>

home.css

*{
    margin: 0;
    padding:0;
    box-sizing: border-box;
    font-family: Georgia;
}
body{
    margin:0;
    width: 100%;
    min-height: 100vh;
    background: url(1.jpeg);
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
    display:flex;
    flex-direction: column;
}
header{
    width: 100%;
    height: 60px;
    background-color: rgb(60, 91, 54);
    color: lightgoldenrodyellow;
    display: flex;
    align-items: center;
    position: fixed;
}
.container{
    width: 90%;
    margin: 0 auto;
    display:flex;
    align-items: center;
    justify-content: space-between;
}
.navi ul a li{
    list-style: none;
    display:inline;
    margin-right: 20px;
    font-family:cursive;
}
.logo{
    font-size: 40px;
    font-family:cursive;
    font-weight: bolder;
    letter-spacing: 1px;
    text-indent: -20px;
}
footer{
    background-color: rgb(60, 91, 54);
    color: lightgoldenrodyellow;
    text-align: center;
    padding: 10px 0;
    margin-top: auto;
}
a{
    text-decoration: none;
    color: burlywood;
    font-size: medium;
    font-weight: bold;
}
.content{
    color: goldenrod;
    text-align:center;
    margin-top: 100px;
}
.content h2{
    font-size: 45px;
    font-weight: bolder; 
    font-family: monospace;
    margin-top: 10px;
    
}
.content h3{
    font-size: 30px;
    font-weight: bold; 
    padding: 30px;
    color: coral;
    
}
.content p{
    font-size: 20px;
    margin-top: 10px;
    letter-spacing: 1px;
    word-spacing: 2px;
    margin-bottom: 10px;
    color: lightgoldenrodyellow;
    font-weight: bold;
    text-align: center;

}
.image{
    
    height: 300px;
    margin-left: 35%;
    margin-right: 35%;
    background-image: url(r.jpg);
    background-position: center;
    background-size: cover;
    margin-top: 20px;
}

menu.html

<html>
    <head>
        <title>Menu</title>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body>
        
        <header>
            <div class="container">
                <h2 class="logo">FoodCraft</h2>
                <div class="navi">
                    <ul>
                        <a href="home.html"><li>HOME</li></a>
                        <a href="menu.html"><li>MENU</li></a>
                        <a href="administration.html"><li>ADMINISTRATION</li></a>
                        <a href="contact.html"><li>CONTACT US</li></a>
                    </ul>
                </div>
            </div>
        </header>
        <div class="recipes">
            <h1>Explore Our Menu</h1>
            <p class="text">Handcrafted dishes made fresh to order with authentic flavours</p>
            <div class="container2">
                <div class="card">
                    <div class="card-image item1"></div>
                    <h2>Pizza</h2>
                    <p>₹299</p>
                </div>
                <div class="card">
                    <div class="card-image item2"></div>
                    <h2>Pasta</h2>
                    <p>₹249</p>
                </div>
                <div class="card">
                    <div class="card-image item3"></div>
                    <h2>Spaghetti</h2>
                    <p>₹269</p>
                </div>
                <div class="card">
                    <div class="card-image item4"></div>
                    <h2>Chicken Biryani</h2>
                    <p>₹279</p>
                </div>
                <div class="card">
                    <div class="card-image item5"></div>
                    <h2>Lasagna</h2>
                    <p>₹259</p>
                </div>
                <div class="card">
                    <div class="card-image item6"></div>
                    <h2>French Fries</h2>
                    <p>₹129</p>
                </div>
                <div class="card">
                    <div class="card-image item7"></div>
                    <h2>Chicken Tikka</h2>
                    <p>₹229</p>
                </div>
                <div class="card">
                    <div class="card-image item8"></div>
                    <h2>Tiramisu</h2>
                    <p>₹179</p>
                </div>
                </div>
            </div>
        </div>
        <footer>
            <h3>&copy; Therunan T (26019307) </h3>
        </footer>
    </body>
</html>

menu.css

*{
    margin: 0;
    padding:0;
    box-sizing: border-box;
    font-family: Georgia;
}
body{
    margin:0;
    width: 100%;
    min-height: 100vh;
    background: url(1.jpeg);
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
    display:flex;
    flex-direction: column;
}
header{
    width: 100%;
    height: 60px;
    background-color: rgb(60, 91, 54);
    color: lightgoldenrodyellow;
    display: flex;
    align-items: center;
    position: fixed;
}
.container{
    width: 90%;
    margin: 0 auto;
    display:flex;
    align-items: center;
    justify-content: space-between;
}
.navi ul a li{
    list-style: none;
    display:inline;
    margin-right: 20px;
    font-family:cursive;
}
.logo{
    font-size: 40px;
    font-family:cursive;
    font-weight: bolder;
    letter-spacing: 1px;
    text-indent: -20px;
}
footer{
    background-color: rgb(60, 91, 54);
    color: lightgoldenrodyellow;
    text-align: center;
    padding: 10px 0;
    margin-top: auto;
}
a{
    text-decoration: none;
    color: burlywood;
    font-size: medium;
    font-weight: bold;
}
.container2{
    max-width: 1100px;
    margin: 25px auto 10px;
    display: flex;
    justify-content: space-between;   
    flex-wrap: wrap;
    row-gap: 20px;
    column-gap: 35px;
}
.card{
    
    background-color:lemonchiffon;
    width: 190px;
    height: 230px;
    margin: 5px;
    border-radius:25px 0 25px 0;
}
.card-image{
    background-color: olivedrab;
    height: 160px;
    margin-bottom: 10px;
    background-size: cover;
    background-position: center;
    border-radius: 25px;
}
.item1{
    background-image: url(2.jpeg);
    width: 170px;
    margin: 10px;
}
.item2{
    background-image: url(3.jpeg);
    width: 170px;
    margin: 10px;
}
.item3{
    background-image: url(4.jpeg);
    width: 170px;
    margin: 10px;
}
.item4{
    background-image: url(5.jpeg);
    width: 170px;
    margin: 10px;
}
.item5{
    background-image: url(6.jpeg);
    width: 170px;
    margin: 10px;
}
.item6{
    background-image: url(8.jpeg);
    width: 170px;
    margin: 10px;
}
.item7{
    background-image: url(9.jpeg);
    width: 170px;
    margin: 10px;
}
.item8{
    background-image: url(11.jpeg);
    width: 170px;
    margin: 10px;
}

.card h2{  
    margin-top: 0px;
    text-align: center;
    font-size: 20px;
    font-weight:900;
    color:maroon;
    font-family: 'Gill Sans;
}
.card p{
    padding: 2px;
    text-align: center;
    font-weight: 600;
    font-size: 18px;
    font-family: 'Times New Roman';
    color:darkgreen;
    
}
h1{
    margin-top: 75px;
    color: darksalmon;
    text-align: center;
    font-family: 'Franklin Gothic Medium';
    font-size: 35px;
}
.text{
    margin-top: 8px;
    color:lightcyan;
    text-align: center;
    font-size: 20px;
}

administration.html

<html>
    <head>
        <title>Administration</title>
        <link rel="stylesheet" href="administration.css">
    </head>
    <body>
        
        <header>
            <div class="container">
                <h2 class="logo">FoodCraft</h2>
                <div class="navi">
                    <ul>
                        <a href="home.html"><li>HOME</li></a>
                        <a href="menu.html"><li>MENU</li></a>
                        <a href="administration.html"><li>ADMINISTRATION</li></a>
                        <a href="contact.html"><li>CONTACT US</li></a>
                    </ul>
                </div>
            </div>
        </header>
        <div class="recipes">
            <div class="container2">
                <div class="card">
                    <div class="card-image item1"></div>
                    <h2>Founder & CEO</h2>
                </div>
                <div class="card">
                    <div class="card-image item2"></div>
                    <h2>Cheif Rocket Delivery Officer</h2>
                </div>
                <div class="card">
                    <div class="card-image item3"></div>
                    <h2>Complaint Handler</h2>
                </div>
                <div class="card">
                    <div class="card-image item4"></div>
                    <h2>Cheif Vibe Officer</h2>
                </div>
                <div class="card">
                    <div class="card-image item5"></div>
                    <h2>Head Chef</h2>
                </div>
                <div class="card">
                    <div class="card-image item6"></div>
                    <h2>Stress Manager</h2>
                </div>
            </div>
        </div>
        <footer>
            <h3>&copy; Therunan T (26019307) </h3>
        </footer>
    </body>
</html>

administration.css

*{
    margin: 0;
    padding:0;
    box-sizing: border-box;
    font-family: Georgia;
}
body{
    margin:0;
    width: 100%;
    min-height: 100vh;
    background: url(1.jpeg);
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
    display:flex;
    flex-direction: column;
}
header{
    width: 100%;
    height: 60px;
    background-color: rgb(60, 91, 54);
    color: lightgoldenrodyellow;
    display: flex;
    align-items: center;
    position: fixed;
}
.container{
    width: 90%;
    margin: 0 auto;
    display:flex;
    align-items: center;
    justify-content: space-between;
}
.navi ul a li{
    list-style: none;
    display:inline;
    margin-right: 20px;
    font-family:cursive;
}
.logo{
    font-size: 40px;
    font-family:cursive;
    font-weight: bolder;
    letter-spacing: 1px;
    text-indent: -20px;
}
footer{
    background-color: rgb(60, 91, 54);
    color:lightgoldenrodyellow;
    text-align: center;
    padding: 10px 0;
    margin-top: auto;
}
a{
    text-decoration: none;
    color: burlywood;
    font-size: medium;
    font-weight: bold;
}
.container2 {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    width: 100%;
    gap: 40px;
    margin-top: 13%;
    margin-bottom: 60px;
}
.card{
    
    background-color:mistyrose;
    width: 200px;
    height: 265px;
    margin-bottom: 80px;
    border-radius:100px;
}
.card-image{
    background-color: olivedrab;
    height: 250px;
    width: 185;
    margin: 7.5px;
    background-size: cover;
    background-position: center;
    border-radius: 100px;
}
.item1{
    background-image: url(t.jpeg);
}
.item2{
    background-image: url(e.jpeg);
}
.item3{
    background-image: url(k.jpeg);
}
.item4{
    background-image: url(v.jpeg);
}
.item5{
    background-image: url(c.jpeg);
}
.item6{
    background-image: url(g.jpeg);
}

.card h2{  
    text-align: center;
    font-size: 25px;
    font-weight: lighter;
    color: coral;
    margin-top: 20px;
    font-family: 'Franklin Gothic Medium';
}

contact.html

<html>
    <head>
        <title>Home</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
        <header>
            <div class="container">
                <h2 class="logo">FoodCraft</h2>
                <div class="navi">
                    <ul>
                        <a href="home.html"><li>HOME</li></a>
                        <a href="menu.html"><li>MENU</li></a>
                        <a href="administration.html"><li>ADMINISTRATION</li></a>
                        <a href="contact.html"><li>CONTACT US</li></a>
                    </ul>
                </div>
            </div>
        </header>
        <div class="content">
            <h2>We're Here for You</h2>
            <p>Your feedback matter to us</p>
        </div>
        <div class="container2">
            <div class="address">
                <h2>Visit us at</h2>
                <p>
                FoodCraft<br>
                123, Anna Nagar,<br>
                Chennai, Tamil Nadu,<br>
                India
                </p>
            </div>
            <div class="phone">
                <h2>Phone Number</h2>
                <p>+91 1234567890</p>
            </div>
            <div class="email">
                <h2>Email</h2>
                <p>foodcraft@gmail.com</p>
            </div>
        </div>
       <footer>
            <h3>&copy; Therunan T (26019307) </h3>
       </footer>

    </body>
</html>

contact.css

*{
    margin: 0;
    padding:0;
    box-sizing: border-box;
    font-family: Georgia;
}
body{
    margin:0;
    width: 100%;
    min-height: 100vh;
    background: url(1.jpeg);
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
    display:flex;
    flex-direction: column;
}
header{
    width: 100%;
    height: 60px;
    background-color: rgb(60, 91, 54);
    color: lightgoldenrodyellow;
    display: flex;
    align-items: center;
    position: fixed;
}
.container{
    width: 90%;
    margin: 0 auto;
    display:flex;
    align-items: center;
    justify-content: space-between;
    color: antiquewhite;
}
.navi ul a li{
    list-style: none;
    display:inline;
    margin-right: 20px;
    font-family:cursive;
}
.logo{
    font-size: 40px;
    font-family:cursive;
    font-weight: bolder;
    letter-spacing: 1px;
    text-indent: -20px;
}
footer{
    background-color: rgb(60, 91, 54);
    color: lightgoldenrodyellow;
    text-align: center;
    padding: 10px 0;
    margin-top: auto;
}
a{
    text-decoration: none;
    color:burlywood;
    font-size: medium;
    font-weight: bold;
}
.content{
    color:white;
    text-align:center;
    margin: 80px 0 10px 0;
    color: khaki;
}
.container2{
    color: beige;
    margin-left: 14%;
}
.container2 h2{
    font-size: xx-large;
    padding: 15px 0 15px 0;
    font-family: 'Franklin Gothic Medium';
}
.container2 p{
    padding: 2px;
    font-family: 'Franklin Gothic Medium';
    font-size: large;
    margin-bottom: 20px;
}
.content{
    text-align: center;
    margin-bottom: 5px;
    padding: 10px;
}
.content h2{
    font-size: xx-large;

}
.content p{
    font-size: larger;
    padding: 20px;
}
```


## OUTPUT:

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
