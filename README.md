# Ex.05 Complex Problem: Restaurant Website
## Date: 4/11/26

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
1. index.html (HOME PAGE):html
<html>
<head><title>Shanmu's Spice Kitchen</title>
<style>
body{font-family:Arial;margin:0;background:#FFF8E7}
nav{background:#5D2A00;padding:15px;text-align:center}
nav a{color:white;margin:15px;text-decoration:none;font-weight:bold}
.banner{background:#FF6B00;color:white;text-align:center;padding:60px}
footer{background:#5D2A00;color:white;text-align:center;padding:15px}
</style></head>
<body>
<nav>
<a href="index.html">HOME</a>
<a href="menu.html">MENU</a>
<a href="admin.html">ADMINISTRATION</a>
<a href="contact.html">CONTACT US</a>
</nav>
<div class="banner">
<h1>SHANMU'S SPICE KITCHEN</h1>
<p>Authentic South Indian Taste | Chennai</p>
</div>
<div align="center">
<h2>Welcome to Our Restaurant</h2>
<p>Fresh, Hot & Homely Food. Idly to Biryani - Everything with Love!</p>
</div>
<footer>Designed by SHANMUGAPRIYA</footer>
</body></html>

2. menu.html (MENU PAGE):html
<html>
<head>
<title><Menu</title>
<style>
body{font-family:Arial;background:#FFF8E7}
nav{background:#5D2A00;padding:15px;text-align:center}
nav a{color:white;margin:15px;text-decoration:none;font-weight:bold}
.card{background:white;width:220px;display:inline-block;margin:10px;padding:10px;text-align:center}
</style></head>
<body>
<nav><a href="index.html">HOME</a>
<a href="menu.html">MENU</a>
<a href="admin.html">ADMINISTRATION</a>
<a href="contact.html">CONTACT US</a></nav>
<h1 align="center">OUR MENU - 12 Items</h1>
<div align="center">
<div class="card"><h3>Idly (2 Pcs)</h3><p>Rs.40</p></div>
<div class="card"><h3>Dosa</h3><p>Rs.60</p></div>
<div class="card"><h3>Poori</h3><p>Rs.50</p></div>
<div class="card"><h3>Pongal</h3><p>Rs.55</p></div>
<div class="card"><h3>Meals</h3><p>Rs.120</p></div>
<div class="card"><h3>Chicken Biryani</h3><p>Rs.180</p></div>
<div class="card"><h3>Mutton Biryani</h3><p>Rs.220</p></div>
<div class="card"><h3>Fried Rice</h3><p>Rs.110</p></div>
<div class="card"><h3>Parotta</h3><p>Rs.70</p></div>
<div class="card"><h3>Chicken 65</h3><p>Rs.150</p></div>
<div class="card"><h3>Ice Cream</h3><p>Rs.60</p></div>
<div class="card"><h3>Filter Coffee</h3><p>Rs.30</p></div>
</div></body></html>
  
  
  3. admin.html (ADMINISTRATION):html
<html>
<head><title>Admin</title>
<style>
body{font-family:Arial;background:#FFF8E7}
nav{background:#5D2A00;padding:15px;text-align:center}
nav a{color:white;margin:15px;text-decoration:none}
table{margin:20px auto;background:white;border-collapse:collapse}
td,th{border:1px solid #ccc;padding:8px}
</style></head>
<body>
<nav><a href="index.html">HOME</a>
<a href="menu.html">MENU</a>
<a href="admin.html">ADMINISTRATION</a>
<a href="contact.html">CONTACT US</a></nav>
<h1 align="center">ADMINISTRATION</h1>
<div align="center"><h3>Add New Item</h3>
<input placeholder="Item Name"><input placeholder="Price">
<button>ADD ITEM</button></div>
<table><tr><th>Item</th><th>Price</th><th>Action</th></tr>
<tr><td>Idly</td><td>Rs.40</td><td><button>Delete</button></td></tr>
<tr><td>Dosa</td><td>Rs.60</td><td><button>Delete</button></td></tr>
<tr><td>Biryani</td><td>Rs.180</td><td><button>Delete</button></td></tr>
</table></body></html>
4. contact.html (CONTACT US):html
<html>
<head><title>Contact</title>
<style>
body{font-family:Arial;background:#FFF8E7}
nav{background:#5D2A00;padding:15px;text-align:center}
nav a{color:white;margin:15px;text-decoration:none}
.box{background:white;width:400px;margin:30px auto;padding:20px}
</style></head>
<body>
<nav><a href="index.html">HOME</a>
<a href="menu.html">MENU</a>
<a href="admin.html">ADMINISTRATION</a>
<a href="contact.html">CONTACT US</a></nav>
<h1 align="center">CONTACT US</h1>
<div class="box">
<p><b>Address:</b>123,velammal classic city </p>
<p><b>Phone:</b> +91 7397522634</p>
<p><b>Email:</b> shanmuspice@gmail.com</p>
<h3>Send Message</h3>
<input placeholder="Your Name"><br><br>
<textarea placeholder="Your Message"></textarea><br><br>
<button>SEND</button></div>
</body></html>

## OUTPUT:
<img width="1906" height="797" alt="image" src="https://github.com/user-attachments/assets/416a4cad-8e75-4aae-ab75-180f2148b829" />

<img width="1892" height="787" alt="image" src="https://github.com/user-attachments/assets/f47d1153-36d7-4046-9c5c-488113db96b4" />

<img width="1916" height="787" alt="image" src="https://github.com/user-attachments/assets/fde267e4-4efa-4657-9f85-06ab6cffea8f" />

<img width="1917" height="766" alt="image" src="https://github.com/user-attachments/assets/6d41577c-6b69-4911-b684-84d56e9f22d7" />

<img width="1917" height="801" alt="image" src="https://github.com/user-attachments/assets/a500741e-5afa-43b3-9322-06c3ef86d91e" />




## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
