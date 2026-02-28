# Menovomart
E-commerce business 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menovo Mart - Get Sure Bro, We Are Always For You</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #800000;       /* LM100 Maroon */
            --secondary: #fffff0;     /* Ivory */
            --bg: #f8f8f8;            /* Soft Grey */
            --white: #ffffff;
            --text: #222;
            --accent: #600000;
        }
        * { margin:0; padding:0; box-sizing:border-box; }
        body {
            font-family: 'Poppins', sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.7;
        }
        .container { max-width: 1280px; margin: 0 auto; padding: 0 20px; }
        .btn {
            background: var(--primary);
            color: var(--secondary);
            padding: 14px 28px;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }
        .btn:hover { background: var(--accent); transform: translateY(-2px); }
        section { padding: 100px 0; }
        h1, h2 { font-weight: 700; color: var(--primary); }
        #hero {
            height: 90vh;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://i.ibb.co/TxVTg0T/IMG-1744.jpg') center/cover no-repeat;
            color: white;
            display: flex;
            align-items: center;
            text-align: center;
        }
        #hero h1 { font-size: 4.5rem; margin-bottom: 20px; text-shadow: 2px 2px 10px rgba(0,0,0,0.7); }
        #hero p { font-size: 1.8rem; margin-bottom: 40px; }
        #about { background: white; text-align: center; }
        #about h2 { font-size: 3rem; margin-bottom: 30px; }
        #about p { max-width: 800px; margin: 0 auto 25px; font-size: 1.15rem; }
        #products { text-align: center; }
        #products h2 { font-size: 3rem; margin-bottom: 60px; }
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }
        .product-card {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: all 0.4s ease;
        }
        .product-card:hover { transform: translateY(-12px); box-shadow: 0 20px 50px rgba(0,0,0,0.12); }
        .product-card img { width: 100%; height: 320px; object-fit: cover; }
        .product-info { padding: 25px; text-align: center; }
        .product-info h3 { font-size: 1.4rem; margin-bottom: 10px; }
        .product-info p { color: #555; margin-bottom: 15px; }
        .price { font-size: 1.8rem; font-weight: 700; color: var(--primary); margin: 15px 0; }
        .stars { color: #f4c430; font-size: 1.3rem; margin-bottom: 15px; }
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.75);
            align-items: center;
            justify-content: center;
            z-index: 2000;
            backdrop-filter: blur(5px);
        }
        .modal-content {
            background: white;
            max-width: 1000px;
            margin: 20px;
            border-radius: 16px;
            overflow: hidden;
            display: flex;
            position: relative;
        }
        .modal-content img { width: 50%; height: auto; object-fit: cover; }
        .modal-body { padding: 40px; flex: 1; }
        .close-modal { position: absolute; top: 20px; right: 30px; font-size: 3rem; cursor: pointer; color: #888; }
        #cart {
            position: fixed;
            top: 0; right: -450px;
            width: 450px;
            height: 100%;
            background: white;
            box-shadow: -10px 0 40px rgba(0,0,0,0.2);
            transition: right 0.5s cubic-bezier(0.4,0,0.2,1);
            z-index: 1500;
            padding: 30px;
            overflow-y: auto;
        }
        #cart.open { right: 0; }
        .cart-item { display: flex; margin-bottom: 25px; padding-bottom: 20px; border-bottom: 1px solid #eee; }
        .cart-item img { width: 100px; height: 100px; object-fit: cover; border-radius: 8px; margin-right: 20px; }
        .cart-qty { display: flex; align-items: center; margin: 10px 0; }
        .cart-qty button { width: 35px; height: 35px; background: var(--primary); color: white; border: none; cursor: pointer; }
        .cart-qty input { width: 60px; text-align: center; margin: 0 10px; border: 1px solid #ddd; padding: 8px; }
        .remove-item { color: #c00; cursor: pointer; font-size: 0.95rem; margin-top: 8px; display: block; }
        #cart-total { margin: 30px 0; font-size: 1.3rem; font-weight: 600; }
        #checkout-modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.75); align-items: center; justify-content: center; z-index: 2000; }
        #checkout-form {
            background: white;
            padding: 40px;
            border-radius: 16px;
            max-width: 550px;
            width: 90%;
        }
        #checkout-form input, #checkout-form textarea {
            width: 100%; padding: 14px; margin: 12px 0; border: 1px solid #ddd; border-radius: 8px; font-size: 1rem;
        }
        #confirmation { display: none; text-align: center; padding: 60px 20px; }
        .trust-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }
        .trust-card {
            background: white;
            padding: 30px;
            border-radius: 16px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.06);
            text-align: center;
        }
        .trust-card i { font-size: 3.5rem; color: var(--primary); margin-bottom: 20px; }
        footer {
            background: var(--primary);
            color: var(--secondary);
            padding: 80px 0 40px;
            text-align: center;
        }
        .whatsapp-float {
            position: fixed;
            bottom: 30px; right: 30px;
            background: #25D366;
            color: white;
            width: 70px; height: 70px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            box-shadow: 0 6px 20px rgba(0,0,0,0.25);
            z-index: 1000;
            transition: transform 0.3s;
        }
        .whatsapp-float:hover { transform: scale(1.1); }
        #cart-btn {
            position: fixed;
            top: 25px; right: 25px;
            background: var(--primary);
            color: white;
            padding: 14px 28px;
            border-radius: 50px;
            cursor: pointer;
            z-index: 1200;
            font-weight: 600;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }
        @media (max-width: 768px) {
            #hero h1 { font-size: 3rem; }
            #cart { width: 100%; right: -100%; }
            .modal-content { flex-direction: column; }
            .modal-content img { width: 100%; }
        }
        html { scroll-behavior: smooth; }
    </style>
</head>
<body>

    <button id="cart-btn">Cart (<span id="cart-count">0</span>)</button>

    <section id="hero">
        <div class="container">
            <h1>Menovo Mart</h1>
            <p>Get sure bro we are always for you</p>
            <a href="#products" class="btn">Shop Now</a>
        </div>
    </section>

    <section id="about">
        <div class="container">
            <h2>About Us</h2>
            <p>Menovo Mart is a premium youth-focused brand founded by LUCKY in New Delhi, Delhi, India.</p>
            <p>We are committed to delivering confident, trustworthy, and high-quality products that stand with you every step of the way.</p>
            <p>Our mission: Bring premium style and reliability to the modern Indian youth – because we are always for you.</p>
        </div>
    </section>

    <section id="products">
        <div class="container">
            <h2>Our Premium Collection</h2>
            <div class="product-grid">
                <div class="product-card">
                    <img src="https://i.ibb.co/pjNpzN87/image.jpg" alt="Premium T-Shirt" loading="lazy">
                    <div class="product-info">
                        <h3>Premium T-Shirt</h3>
                        <p>Soft, breathable everyday essential</p>
                        <div class="price">₹499</div>
                        <div class="stars">★★★★☆</div>
                        <button class="btn add-cart" data-id="1">Add to Cart</button>
                        <button class="btn view-detail" data-id="1" style="background:#444;">View Details</button>
                    </div>
                </div>
                <!-- Repeat similar for other 5 products - same structure, change data-id, image, name, desc, price -->
                <div class="product-card">
                    <img src="https://i.ibb.co/G4bnbY6n/image.jpg" alt="Stylish Hoodie" loading="lazy">
                    <div class="product-info">
                        <h3>Stylish Hoodie</h3>
                        <p>Cozy & trendy for casual vibes</p>
                        <div class="price">₹999</div>
                        <div class="stars">★★★★★</div>
                        <button class="btn add-cart" data-id="2">Add to Cart</button>
                        <button class="btn view-detail" data-id="2" style="background:#444;">View Details</button>
                    </div>
                </div>
                <div class="product-card">
                    <img src="https://i.ibb.co/ycF96WhH/image.jpg" alt="Casual Jeans" loading="lazy">
                    <div class="product-info">
                        <h3>Casual Jeans</h3>
                        <p>Durable comfort with style</p>
                        <div class="price">₹1499</div>
                        <div class="stars">★★★★☆</div>
                        <button class="btn add-cart" data-id="3">Add to Cart</button>
                        <button class="btn view-detail" data-id="3" style="background:#444;">View Details</button>
                    </div>
                </div>
                <!-- Add remaining 3 similarly with data-id 4,5,6 and images repeating or new if you have -->
                <div class="product-card"> <!-- 4 --> ... </div>
                <div class="product-card"> <!-- 5 --> ... </div>
                <div class="product-card"> <!-- 6 --> ... </div>
            </div>
        </div>
    </section>

    <!-- Product Modal -->
    <div id="prod-modal" class="modal">
        <div class="modal-content">
            <span class="close-modal">&times;</span>
            <img id="mod-img" src="" alt="Product">
            <div class="modal-body">
                <h2 id="mod-title"></h2>
                <p id="mod-full-desc"></p>
                <h3>Features:</h3>
                <ul id="mod-features"></ul>
                <h3>Specifications:</h3>
                <p id="mod-specs"></p>
                <div class="price" id="mod-price"></div>
                <button class="btn add-cart" id="mod-add-cart">Add to Cart</button>
            </div>
        </div>
    </div>

    <!-- Cart Sidebar -->
    <div id="cart">
        <h2>Your Cart</h2>
        <div id="cart-list"></div>
        <div id="cart-total">
            Subtotal: ₹<span id="sub">0</span><br>
            Grand Total: ₹<span id="grand">0</span><br>
            <small style="color:green;">Free Delivery Nationwide!</small>
        </div>
        <button class="btn" id="proceed-checkout" style="width:100%; margin:20px 0;">Proceed to Checkout</button>
        <button class="btn" id="close-cart" style="background:#555; width:100%;">Close Cart</button>
    </div>

    <!-- Checkout Modal -->
    <div id="checkout-modal" class="modal">
        <form id="order-form" action="https://formspree.io/f/xzdawywd" method="POST">
            <div class="modal-content" style="max-width:600px; padding:0;">
                <span class="close-modal" onclick="document.getElementById('checkout-modal').style.display='none'">&times;</span>
                <div class="modal-body">
                    <h2>Checkout</h2>
                    <input name="name" placeholder="Full Name" required>
                    <input name="phone" type="tel" placeholder="Phone Number" required>
                    <input name="address" placeholder="Full Address" required>
                    <input name="pincode" placeholder="Pincode" required>
                    <textarea name="notes" placeholder="Order Notes (optional)" rows="3"></textarea>
                    <input type="hidden" name="order_details" id="hidden-order">
                    <button type="submit" class="btn" style="width:100%; margin-top:20px;">Place Order</button>
                </div>
            </div>
        </form>
        <div id="success-msg" style="display:none; color:white; text-align:center; padding:50px;">
            <h2>Order Placed!</h2>
            <p>Thank you! We'll contact you soon.</p>
            <a href="https://wa.me/919811789645?text=I%20just%20placed%20an%20order%20on%20Menovo%20Mart%20website" class="btn" style="background:#25D366;">Chat on WhatsApp</a>
        </div>
    </div>

    <section id="trust">
        <div class="container">
            <h2>Why Menovo Mart?</h2>
            <div class="trust-grid">
                <div class="trust-card"><i>🚚</i><h3>Free Delivery</h3><p>Pan India - No minimum order</p></div>
                <div class="trust-card"><i>🔒</i><h3>Secure Packaging</h3><p>100% Safe & Discreet</p></div>
                <div class="trust-card"><i>🇮🇳</i><h3>Made in India</h3><p>Proudly Local Craftsmanship</p></div>
                <div class="trust-card"><i>🔄</i><h3>Easy Returns</h3><p>7 Days Hassle-Free</p></div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <h3>Menovo Mart</h3>
            <p>Founded by LUCKY | New Delhi, Delhi, India</p>
            <p>WhatsApp: <a href="https://wa.me/919811789645" style="color:var(--secondary);">+91 98117 89645</a> | Email: punitkiemail@gmail.com</p>
            <p>© 2026 Menovo Mart. All Rights Reserved.</p>
        </div>
    </footer>

    <a href="https://wa.me/919811789645" class="whatsapp-float" target="_blank">💬</a>

    <script>
        const products = {
            1: {name:"Premium T-Shirt", short:"Soft everyday essential", full:"High-quality cotton, breathable & durable", features:["180 GSM", "Bio-washed", "No-shrink"], specs:"Sizes: S-XXL | Colors: Multiple", price:499, img:"https://i.ibb.co/pjNpzN87/image.jpg"},
            2: {name:"Stylish Hoodie", short:"Cozy casual wear", full:"Fleece lined, kangaroo pocket", features:["Warm fleece", "Drawstring hood", "Ribbed cuffs"], specs:"Sizes: M-XXL", price:999, img:"https://i.ibb.co/G4bnbY6n/image.jpg"},
            3: {name:"Casual Jeans", short:"Durable & stylish", full:"Stretch denim for comfort", features:["Slim fit", "5 pockets", "Fade resistant"], specs:"Waist: 28-38", price:1499, img:"https://i.ibb.co/ycF96WhH/image.jpg"},
            // Add 4,5,6 similarly...
            4: {name:"Sporty Shorts", ... price:399, img:"https://i.ibb.co/pjNpzN87/image.jpg"},
            5: {name:"Elegant Shirt", ... price:799, img:"https://i.ibb.co/G4bnbY6n/image.jpg"},
            6: {name:"Comfort Joggers", ... price:899, img:"https://i.ibb.co/ycF96WhH/image.jpg"}
        };

        let cart = JSON.parse(localStorage.getItem('menovoCart')) || [];

        function saveCart() { localStorage.setItem('menovoCart', JSON.stringify(cart)); updateUI(); }

        function updateUI() {
            let count = cart.reduce((sum, i) => sum + i.qty, 0);
            document.getElementById('cart-count').innerText = count;

            const list = document.getElementById('cart-list');
            list.innerHTML = '';
            let sub = 0;
            cart.forEach(item => {
                let p = products[item.id];
                sub += p.price * item.qty;
                list.innerHTML += `
                    <div class="cart-item">
                        <img src="${p.img}" alt="${p.name}">
                        <div>
                            <strong>${p.name}</strong><br>₹${p.price} × ${item.qty}
                            <div class="cart-qty">
                                <button onclick="qtyChange(${item.id}, -1)">-</button>
                                <span>${item.qty}</span>
                                <button onclick="qtyChange(${item.id}, 1)">+</button>
                            </div>
                            <span class="remove-item" onclick="removeItem(${item.id})">Remove</span>
                        </div>
                    </div>`;
            });
            document.getElementById('sub').innerText = sub;
            document.getElementById('grand').innerText = sub;
        }

        function addItem(id) {
            let exist = cart.find(i => i.id === id);
            if (exist) exist.qty++;
            else cart.push({id: parseInt(id), qty: 1});
            saveCart();
        }

        function removeItem(id) {
            cart = cart.filter(i => i.id !== id);
            saveCart();
        }

        function qtyChange(id, delta) {
            let item = cart.find(i => i.id === id);
            if (item) {
                item.qty = Math.max(1, item.qty + delta);
                saveCart();
            }
        }

        // Event Listeners
        document.querySelectorAll('.add-cart').forEach(b => b.onclick = () => addItem(b.dataset.id));
        document.querySelectorAll('.view-detail').forEach(b => {
            b.onclick = () => {
                let p = products[b.dataset.id];
                document.getElementById('mod-img').src = p.img;
                document.getElementById('mod-title').innerText = p.name;
                document.getElementById('mod-full-desc').innerText = p.full;
                document.getElementById('mod-features').innerHTML = p.features.map(f => `<li>${f}</li>`).join('');
                document.getElementById('mod-specs').innerText = p.specs;
                document.getElementById('mod-price').innerText = `₹${p.price}`;
                document.getElementById('mod-add-cart').dataset.id = b.dataset.id;
                document.getElementById('prod-modal').style.display = 'flex';
            };
        });
        document.getElementById('mod-add-cart').onclick = e => addItem(e.target.dataset.id);
        document.querySelectorAll('.close-modal').forEach(c => c.onclick = () => {
            document.getElementById('prod-modal').style.display = 'none';
            document.getElementById('checkout-modal').style.display = 'none';
        });

        document.getElementById('cart-btn').onclick = () => document.getElementById('cart').classList.add('open');
        document.getElementById('close-cart').onclick = () => document.getElementById('cart').classList.remove('open');

        document.getElementById('proceed-checkout').onclick = () => {
            if (cart.length === 0) return alert("Cart empty bro!");
            document.getElementById('cart').classList.remove('open');

            let summary = "Order from Menovo Mart:\n\n";
            let total = 0;
            cart.forEach(i => {
                let p = products[i.id];
                let amt = p.price * i.qty;
                summary += `${p.name} x ${i.qty} = ₹${amt}\n`;
                total += amt;
            });
            summary += `\nTotal: ₹${total}\nDate: ${new Date().toLocaleString()}`;
            document.getElementById('hidden-order').value = summary;

            document.getElementById('checkout-modal').style.display = 'flex';
        };

        document.getElementById('order-form').onsubmit = async e => {
            e.preventDefault();
            let form = e.target;
            let data = new FormData(form);
            let resp = await fetch(form.action, {method:'POST', body:data, headers:{'Accept':'application/json'}});
            if (resp.ok) {
                form.style.display = 'none';
                document.getElementById('success-msg').style.display = 'block';
                cart = [];
                saveCart();
            } else alert("Order submit issue – try WhatsApp direct!");
        };

        updateUI(); // Init
    </script>
</body>
</html>
