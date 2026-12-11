# Ex.05 Restaurant Website
# Date:16.11.2026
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
<!DOCTYPE html>
<html>
<head>
    <title>Menu - Tasty Bites</title>
    <link rel="stylesheet" href="style.css">
    <style>
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
            padding: 20px;
            max-width: 1100px;
            margin: auto;
        }

        .food {
            background: white;
            border-radius: 20px;
            padding: 12px;
            position: relative;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
            transition: 0.3s;
        }

        .food:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
        }

        .food h3 {
            font-size: 19px;
            margin: 10px 0 4px;
        }

        .food p {
            color: #777;
            font-size: 14px;
        }

        .food b {
            color: #c0392b;
            font-size: 18px;
        }

        .badge {
            position: absolute;
            top: 20px;
            left: 20px;
            background: #ff4757;
            color: white;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: bold;
        }

        .badge.veg {
            background: #2ed573;
        }

        .add-btn {
            float: right;
            background: #8B0000;
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
    </nav>

    <h2 style="text-align:center; margin-top:20px;">Our Menu 🍽️</h2>

    <div class="menu-grid">

        <div class="food">
            <span class="badge">BESTSELLER</span>
            <h3>Margherita Pizza</h3>
            <p>Cheese, tomato sauce & basil</p>
            <b>₹249</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>Paneer Tikka Pizza</h3>
            <p>Paneer, capsicum & onion</p>
            <b>₹299</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>Veg Burger</h3>
            <p>Crispy patty, cheese & mayo</p>
            <b>₹129</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge">SPICY</span>
            <h3>Chicken Burger</h3>
            <p>Grilled chicken, lettuce & sauce</p>
            <b>₹179</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>Alfredo Pasta</h3>
            <p>White sauce, cheese & veggies</p>
            <b>₹219</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>Red Sauce Pasta</h3>
            <p>Tomato & herbs</p>
            <b>₹199</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>Paneer Tikka</h3>
            <p>Grilled paneer with mint chutney</p>
            <b>₹220</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge">SPICY</span>
            <h3>Chicken Wings</h3>
            <p>Spicy grilled wings</p>
            <b>₹240</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>Hakka Noodles</h3>
            <p>Veg noodles with sauces</p>
            <b>₹160</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>Manchurian</h3>
            <p>Veg balls in Manchurian gravy</p>
            <b>₹180</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge veg">VEG</span>
            <h3>French Fries</h3>
            <p>Crispy golden fries</p>
            <b>₹99</b>
            <button class="add-btn">ADD +</button>
        </div>

        <div class="food">
            <span class="badge">SWEET</span>
            <h3>Choco Brownie</h3>
            <p>Warm brownie with ice-cream</p>
            <b>₹149</b>
            <button class="add-btn">ADD +</button>
        </div>

    </div>

</body>
</html>

# OUTPUT:
                                                                                                                                            
<img width="1911" height="990" alt="Screenshot 2026-12-05 120812" src="https://github.com/user-attachments/assets/c16140eb-8cb4-45ee-8469-2c7e7560604d" />
<img width="1902" height="993" alt="Screenshot 2026-12-05 120844" src="https://github.com/user-attachments/assets/2bfe1952-25c5-43ad-9b11-dd7a23a89ad8" />
                                                                                                                                                     
# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
