# interne-web
Create a website for me on the internet, cod  under
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShopHub - Online Shopping</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f5f5f5;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 28px;
            font-weight: bold;
        }

        .search-bar {
            flex: 1;
            max-width: 500px;
            margin: 0 30px;
        }

        .search-bar input {
            width: 100%;
            padding: 12px 20px;
            border: none;
            border-radius: 25px;
            font-size: 14px;
        }

        .header-icons {
            display: flex;
            gap: 20px;
        }

        .icon-btn {
            background: rgba(255,255,255,0.2);
            padding: 10px 20px;
            border-radius: 20px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .icon-btn:hover {
            background: rgba(255,255,255,0.3);
        }

        /* Navigation */
        nav {
            background: white;
            padding: 15px 0;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .nav-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            gap: 30px;
            overflow-x: auto;
        }

        .nav-item {
            white-space: nowrap;
            cursor: pointer;
            color: #333;
            transition: color 0.3s;
        }

        .nav-item:hover {
            color: #667eea;
        }

        /* Banner */
        .banner {
            max-width: 1200px;
            margin: 20px auto;
            padding: 0 20px;
        }

        .banner-image {
            width: 100%;
            height: 300px;
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 32px;
            font-weight: bold;
        }

        /* Products Section */
        .products-section {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
        }

        .section-title {
            font-size: 24px;
            margin-bottom: 20px;
            color: #333;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 20px;
        }

        .product-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }

        .product-image {
            width: 100%;
            height: 220px;
            background: linear-gradient(135deg, #e0c3fc 0%, #8ec5fc 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
        }

        .product-info {
            padding: 15px;
        }

        .product-title {
            font-size: 14px;
            color: #333;
            margin-bottom: 10px;
            height: 40px;
            overflow: hidden;
        }

        .product-price {
            font-size: 20px;
            font-weight: bold;
            color: #f5576c;
            margin-bottom: 5px;
        }

        .product-old-price {
            font-size: 14px;
            color: #999;
            text-decoration: line-through;
        }

        .product-rating {
            margin-top: 10px;
            color: #ffa500;
        }

        /* Footer */
        footer {
            background: #333;
            color: white;
            padding: 40px 20px;
            margin-top: 50px;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
        }

        .footer-section h3 {
            margin-bottom: 15px;
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section ul li {
            margin-bottom: 10px;
            cursor: pointer;
            transition: color 0.3s;
        }

        .footer-section ul li:hover {
            color: #667eea;
        }

        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 15px;
            }

            .search-bar {
                margin: 0;
                max-width: 100%;
            }

            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-content">
            <div class="logo">🛍️ ShopHub</div>
            <div class="search-bar">
                <input type="text" placeholder="Search for products...">
            </div>
            <div class="header-icons">
                <div class="icon-btn">🛒 Cart</div>
                <div class="icon-btn">👤 Account</div>
            </div>
        </div>
    </header>

    <!-- Navigation -->
    <nav>
        <div class="nav-content">
            <div class="nav-item">🔥 Flash Deals</div>
            <div class="nav-item">👕 Fashion</div>
            <div class="nav-item">📱 Electronics</div>
            <div class="nav-item">🏠 Home & Garden</div>
            <div class="nav-item">⚽ Sports</div>
            <div class="nav-item">🎮 Toys & Games</div>
            <div class="nav-item">💄 Beauty</div>
            <div class="nav-item">📚 Books</div>
        </div>
    </nav>

    <!-- Banner -->
    <div class="banner">
        <div class="banner-image">
            🎉 Super Sale - Up to 70% Off!
        </div>
    </div>

    <!-- Products Section -->
    <div class="products-section">
        <h2 class="section-title">🔥 Hot Deals</h2>
        <div class="products-grid">
            <div class="product-card">
                <div class="product-image">👕</div>
                <div class="product-info">
                    <div class="product-title">Premium Cotton T-Shirt - Comfortable Fit</div>
                    <div class="product-price">$12.99</div>
                    <div class="product-old-price">$29.99</div>
                    <div class="product-rating">⭐⭐⭐⭐⭐ (1.2k)</div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">📱</div>
                <div class="product-info">
                    <div class="product-title">Wireless Bluetooth Earbuds - HD Sound</div>
                    <div class="product-price">$24.99</div>
                    <div class="product-old-price">$59.99</div>
                    <div class="product-rating">⭐⭐⭐⭐⭐ (3.5k)</div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">⌚</div>
                <div class="product-info">
                    <div class="product-title">Smart Watch - Fitness Tracker</div>
                    <div class="product-price">$39.99</div>
                    <div class="product-old-price">$99.99</div>
                    <div class="product-rating">⭐⭐⭐⭐ (890)</div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">👟</div>
                <div class="product-info">
                    <div class="product-title">Running Shoes - Lightweight & Breathable</div>
                    <div class="product-price">$34.99</div>
                    <div class="product-old-price">$79.99</div>
                    <div class="product-rating">⭐⭐⭐⭐⭐ (2.1k)</div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">💄</div>
                <div class="product-info">
                    <div class="product-title">Makeup Set - Professional Quality</div>
                    <div class="product-price">$19.99</div>
                    <div class="product-old-price">$49.99</div>
                    <div class="product-rating">⭐⭐⭐⭐ (567)</div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">🎒</div>
                <div class="product-info">
                    <div class="product-title">Travel Backpack - Water Resistant</div>
                    <div class="product-price">$29.99</div>
                    <div class="product-old-price">$69.99</div>
                    <div class="product-rating">⭐⭐⭐⭐⭐ (1.8k)</div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">🎧</div>
                <div class="product-info">
                    <div class="product-title">Gaming Headset - Surround Sound</div>
                    <div class="product-price">$44.99</div>
                    <div class="product-old-price">$99.99</div>
                    <div class="product-rating">⭐⭐⭐⭐⭐ (4.2k)</div>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">📷</div>
                <div class="product-info">
                    <div class="product-title">Digital Camera - 4K Video Recording</div>
                    <div class="product-price">$149.99</div>
                    <div class="product-old-price">$299.99</div>
                    <div class="product-rating">⭐⭐⭐⭐ (723)</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>Customer Service</h3>
                <ul>
                    <li>Help Center</li>
                    <li>Track Order</li>
                    <li>Returns & Refunds</li>
                    <li>Contact Us</li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>About Us</h3>
                <ul>
                    <li>Company Info</li>
                    <li>Careers</li>
                    <li>Press</li>
                    <li>Blog</li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Shop</h3>
                <ul>
                    <li>All Categories</li>
                    <li>Flash Deals</li>
                    <li>New Arrivals</li>
                    <li>Best Sellers</li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Follow Us</h3>
                <ul>
                    <li>Facebook</li>
                    <li>Instagram</li>
                    <li>Twitter</li>
                    <li>YouTube</li>
                </ul>
            </div>
        </div>
    </footer>

    <script>
        // Add click handlers for product cards
        document.querySelectorAll('.product-card').forEach(card => {
            card.addEventListener('click', function() {
                alert('Product clicked! In a real website, this would open the product details page.');
            });
        });

        // Add search functionality
        document.querySelector('.search-bar input').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                alert('Searching for: ' + this.value);
            }
        });
    </script>
</body>
</html>
