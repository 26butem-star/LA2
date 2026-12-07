<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Foodie Hub - Food Ordering Website</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fffaf3;
            color: #333;
        }

        /* Navbar */
        .navbar {
            background-color: #ffffff;
            padding: 15px 7%;
            box-shadow: 0 2px 10px rgba(0,0,0,0.08);
        }

        .navbar-brand {
            color: #f26b38;
            font-size: 27px;
            font-weight: bold;
        }

        .navbar-brand:hover {
            color: #d95120;
        }

        .nav-link {
            color: #333;
            font-weight: 500;
            margin-left: 15px;
        }

        .nav-link:hover {
            color: #f26b38;
        }

        /* Hero Section */
        .hero {
            min-height: 480px;
            display: flex;
            align-items: center;
            background: linear-gradient(90deg, rgba(0,0,0,0.7), rgba(0,0,0,0.15)),
            url("https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=1600&q=80");
            background-size: cover;
            background-position: center;
            padding: 60px 8%;
            color: white;
        }

        .hero-content {
            max-width: 600px;
        }

        .hero h1 {
            font-size: 52px;
            font-weight: bold;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 25px;
        }

        .search-box {
            display: flex;
            max-width: 500px;
            background: white;
            border-radius: 8px;
            overflow: hidden;
        }

        .search-box input {
            flex: 1;
            padding: 15px;
            border: none;
            outline: none;
        }

        .search-box button {
            background: #f26b38;
            color: white;
            border: none;
            padding: 0 25px;
            font-weight: bold;
        }

        /* Common Sections */
        .section {
            padding: 65px 8%;
        }

        .section-title {
            text-align: center;
            font-size: 34px;
            font-weight: bold;
            margin-bottom: 12px;
        }

        .section-subtitle {
            text-align: center;
            color: #777;
            margin-bottom: 40px;
        }

        /* Categories */
        .category-card {
            background: white;
            border-radius: 12px;
            padding: 25px 15px;
            text-align: center;
            box-shadow: 0 3px 15px rgba(0,0,0,0.06);
            transition: 0.3s;
        }

        .category-card:hover {
            transform: translateY(-6px);
        }

        .category-card img {
            width: 90px;
            height: 90px;
            object-fit: cover;
            border-radius: 50%;
            margin-bottom: 15px;
        }

        .category-card h5 {
            font-weight: bold;
        }

        /* Restaurant Cards */
        .restaurant-card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
            transition: 0.3s;
            height: 100%;
        }

        .restaurant-card:hover {
            transform: translateY(-6px);
        }

        .restaurant-card img {
            width: 100%;
            height: 210px;
            object-fit: cover;
        }

        .restaurant-info {
            padding: 20px;
        }

        .restaurant-info h5 {
            font-weight: bold;
        }

        .rating {
            color: #e99a16;
            font-weight: bold;
        }

        .order-btn {
            display: inline-block;
            background: #f26b38;
            color: white;
            padding: 10px 22px;
            border-radius: 6px;
            text-decoration: none;
            margin-top: 12px;
            font-weight: bold;
        }

        .order-btn:hover {
            background: #d95120;
            color: white;
        }

        /* Menu */
        .menu-card {
            background: white;
            border-radius: 12px;
            padding: 15px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.07);
            height: 100%;
        }

        .menu-card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 8px;
        }

        .menu-card h5 {
            margin-top: 15px;
            font-weight: bold;
        }

        .price {
            color: #f26b38;
            font-size: 19px;
            font-weight: bold;
        }

        /* About */
        .about {
            background: #fff0e5;
        }

        .about h2 {
            font-weight: bold;
            margin-bottom: 20px;
        }

        .about img {
            width: 100%;
            border-radius: 15px;
        }

        /* Footer */
        footer {
            background: #252525;
            color: white;
            padding: 45px 8% 20px;
        }

        footer h4 {
            color: #f26b38;
            margin-bottom: 15px;
        }

        footer p {
            color: #ccc;
        }

        .footer-bottom {
            border-top: 1px solid #555;
            margin-top: 25px;
            padding-top: 15px;
            text-align: center;
            color: #aaa;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .hero {
                min-height: 400px;
                padding: 45px 6%;
            }

            .hero h1 {
                font-size: 36px;
            }

            .hero p {
                font-size: 16px;
            }

            .section {
                padding: 45px 6%;
            }

            .section-title {
                font-size: 28px;
            }

            .search-box {
                flex-direction: column;
            }

            .search-box button {
                padding: 13px;
            }
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg sticky-top">
        <div class="container-fluid">

            <a class="navbar-brand" href="#">Foodie Hub</a>

            <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse" data-bs-target="#navbarMenu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarMenu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
                    <li class="nav-item"><a class="nav-link" href="#categories">Categories</a></li>
                    <li class="nav-item"><a class="nav-link" href="#restaurants">Restaurants</a></li>
                    <li class="nav-item"><a class="nav-link" href="#menu">Menu</a></li>
                    <li class="nav-item"><a class="nav-link" href="#about">About Us</a></li>
                    <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
                </ul>
            </div>

        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>Delicious Food, Delivered To You</h1>
            <p>
                Discover your favourite meals from the best restaurants
                around you. Fresh food, great taste, and amazing experiences.
            </p>

            <div class="search-box">
                <input type="text" placeholder="Search for food or restaurants">
                <button type="button">Search</button>
            </div>
        </div>
    </section>

    <!-- Categories Section -->
    <section class="section" id="categories">
        <h2 class="section-title">Explore Categories</h2>
        <p class="section-subtitle">Choose from your favourite food categories</p>

        <div class="row g-4">

            <div class="col-6 col-md-3">
                <div class="category-card">
                    <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400" alt="Pizza">
                    <h5>Pizza</h5>
                </div>
            </div>

            <div class="col-6 col-md-3">
                <div class="category-card">
                    <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400" alt="Burger">
                    <h5>Burgers</h5>
                </div>
            </div>

            <div class="col-6 col-md-3">
                <div class="category-card">
                    <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=400" alt="Biryani">
                    <h5>Biryani</h5>
                </div>
            </div>

            <div class="col-6 col-md-3">
                <div class="category-card">
                    <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=400" alt="Desserts">
                    <h5>Desserts</h5>
                </div>
            </div>

        </div>
    </section>

    <!-- Restaurants Section -->
    <section class="section bg-light" id="restaurants">
        <h2 class="section-title">Popular Restaurants</h2>
        <p class="section-subtitle">Discover the most loved restaurants near you</p>

        <div class="row g-4">

            <div class="col-md-4">
                <div class="restaurant-card">
                    <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?w=600" alt="Italian restaurant">
                    <div class="restaurant-info">
                        <h5>Italian Kitchen</h5>
                        <p>Italian, Pizza, Pasta</p>
                        <p class="rating">★ 4.8 | 25-35 min</p>
                        <a href="#menu" class="order-btn">View Menu</a>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="restaurant-card">
                    <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=600" alt="Restaurant">
                    <div class="restaurant-info">
                        <h5>Spice Garden</h5>
                        <p>Indian, North Indian, Biryani</p>
                        <p class="rating">★ 4.6 | 30-40 min</p>
                        <a href="#menu" class="order-btn">View Menu</a>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="restaurant-card">
                    <img src="https://images.unsplash.com/photo-1552566626-52f8b828add9?w=600" alt="Restaurant">
                    <div class="restaurant-info">
                        <h5>Burger House</h5>
                        <p>Burgers, Sandwiches, Fast Food</p>
                        <p class="rating">★ 4.5 | 20-30 min</p>
                        <a href="#menu" class="order-btn">View Menu</a>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- Food Menu Section -->
    <section class="section" id="menu">
        <h2 class="section-title">Our Popular Dishes</h2>
        <p class="section-subtitle">Enjoy delicious dishes prepared with love</p>

        <div class="row g-4">

            <div class="col-md-3 col-6">
                <div class="menu-card">
                    <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500" alt="Pizza">
                    <h5>Margherita Pizza</h5>
                    <p>Classic cheese pizza with fresh toppings.</p>
                    <p class="price">₹249</p>
                    <a href="#contact" class="order-btn">Order Now</a>
                </div>
            </div>

            <div class="col-md-3 col-6">
                <div class="menu-card">
                    <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500" alt="Burger">
                    <h5>Cheese Burger</h5>
                    <p>Juicy burger with cheese and fresh vegetables.</p>
                    <p class="price">₹149</p>
                    <a href="#contact" class="order-btn">Order Now</a>
                </div>
            </div>

            <div class="col-md-3 col-6">
                <div class="menu-card">
                    <img src="https://images.unsplash.com/photo-1563379091339-03246963d51a?w=500" alt="Biryani">
                    <h5>Chicken Biryani</h5>
                    <p>Traditional aromatic rice with spices.</p>
                    <p class="price">₹199</p>
                    <a href="#contact" class="order-btn">Order Now</a>
                </div>
            </div>

            <div class="col-md-3 col-6">
                <div class="menu-card">
                    <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=500" alt="Ice Cream">
                    <h5>Ice Cream</h5>
                    <p>Delicious and creamy dessert.</p>
                    <p class="price">₹99</p>
                    <a href="#contact" class="order-btn">Order Now</a>
                </div>
            </div>

        </div>
    </section>

    <!-- About Section -->
    <section class="section about" id="about">
        <div class="row align-items-center g-5">

            <div class="col-md-6">
                <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=800" alt="Food preparation">
            </div>

            <div class="col-md-6">
                <h2>About Foodie Hub</h2>
                <p>
                    Foodie Hub is a food discovery and ordering website
                    designed to make finding delicious meals easier.
                </p>
                <p>
                    Explore popular restaurants, discover different food
                    categories, and find dishes that match your taste.
                    Our goal is to make your food discovery experience
                    simple, convenient, and enjoyable.
                </p>
                <a href="#restaurants" class="order-btn">Explore Restaurants</a>
            </div>

        </div>
    </section>

    <!-- Contact Section -->
    <section class="section" id="contact">
        <h2 class="section-title">Contact Us</h2>
        <p class="section-subtitle">We would love to hear from you</p>

        <div class="row justify-content-center">
            <div class="col-md-6">

                <form>
                    <div class="mb-3">
                        <label class="form-label">Your Name</label>
                        <input type="text" class="form-control" placeholder="Enter your name">
                    </div>

                    <div class="mb-3">
                        <label class="form-label">Email Address</label>
                        <input type="email" class="form-control" placeholder="Enter your email">
                    </div>

                    <div class="mb-3">
                        <label class="form-label">Message</label>
                        <textarea class="form-control" rows="4" placeholder="Write your message"></textarea>
                    </div>

                    <button type="button" class="btn text-white"
                        style="background-color:#f26b38;">
                        Send Message
                    </button>
                </form>

            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="row">

            <div class="col-md-4 mb-4">
                <h4>Foodie Hub</h4>
                <p>Your favourite food, all in one place.</p>
            </div>

            <div class="col-md-4 mb-4">
                <h5>Quick Links</h5>
                <p><a href="#home" class="text-white text-decoration-none">Home</a></p>
                <p><a href="#restaurants" class="text-white text-decoration-none">Restaurants</a></p>
                <p><a href="#menu" class="text-white text-decoration-none">Menu</a></p>
            </div>

            <div class="col-md-4 mb-4">
                <h5>Contact Information</h5>
                <p>Email: support@foodiehub.com</p>
                <p>Phone: +91 98765 43210</p>
            </div>

        </div>

        <div class="footer-bottom">
            <p>©️ 2026 Foodie Hub. All Rights Reserved.</p>
        </div>
    </footer>

    <!-- Bootstrap JS only for mobile navigation menu -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>