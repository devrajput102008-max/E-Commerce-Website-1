
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ShopNow - Online Shopping</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f5f6fa;
    color: #222;
}

header {
    background: #172337;
    color: white;
    padding: 18px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #ffcc00;
}

nav {
    display: flex;
    gap: 20px;
    align-items: center;
}

nav a {
    color: white;
    text-decoration: none;
}

button {
    border: none;
    cursor: pointer;
    border-radius: 5px;
    padding: 10px 15px;
    background: #ff6600;
    color: white;
    font-weight: bold;
}

button:hover {
    background: #e65300;
}

.search-box {
    display: flex;
    justify-content: center;
    padding: 20px;
    gap: 10px;
}

.search-box input {
    width: 60%;
    max-width: 500px;
    padding: 13px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.hero {
    background: linear-gradient(120deg, #172337, #354f75);
    color: white;
    text-align: center;
    padding: 85px 20px;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 15px;
}

.hero p {
    margin-bottom: 25px;
}

.section {
    padding: 40px 5%;
}

.section h2 {
    text-align: center;
    margin-bottom: 25px;
}

.categories {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 30px;
}

.categories button {
    background: #172337;
}

.categories button.active {
    background: #ff6600;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 22px;
}

.product {
    background: white;
    border-radius: 10px;
    padding: 15px;
    text-align: center;
    box-shadow: 0 3px 12px #ddd;
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-5px);
}

.product img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 7px;
}

.product h3 {
    margin: 13px 0;
}

.price {
    color: #008000;
    font-size: 19px;
    font-weight: bold;
    margin: 10px;
}

.product button {
    width: 100%;
}

.cart-panel {
    display: none;
    position: fixed;
    z-index: 100;
    top: 0;
    right: 0;
    width: 380px;
    max-width: 100%;
    height: 100%;
    background: white;
    padding: 22px;
    box-shadow: -5px 0 20px #aaa;
    overflow-y: auto;
}

.cart-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 20px;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    padding: 15px 0;
    border-bottom: 1px solid #ddd;
}

.cart-item button {
    padding: 5px 10px;
    margin: 3px;
}

.cart-total {
    margin: 25px 0;
    font-size: 22px;
    font-weight: bold;
}

.checkout-btn {
    width: 100%;
    padding: 14px;
}

footer {
    background: #172337;
    color: white;
    text-align: center;
    padding: 30px;
    margin-top: 40px;
}

@media(max-width: 600px) {
    header {
        justify-content: center;
    }

    nav {
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero h1 {
        font-size: 30px;
    }

    .search-box input {
        width: 100%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">ShopNow</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#products">Products</a>
        <a href="#contact">Contact</a>
        <button onclick="openCart()">
            🛒 Cart (<span id="cartCount">0</span>)
        </button>
    </nav>
</header>

<section class="hero" id="home">
    <h1>Welcome to ShopNow</h1>
    <p>Discover Amazing Products At Best Prices!</p>
    <button onclick="document.getElementById('products').scrollIntoView()">
        Shop Now
    </button>
</section>

<div class="search-box">
    <input
        type="text"
        id="search"
        placeholder="Search products..."
        oninput="displayProducts()"
    >
</div>

<section class="section" id="products">
    <h2>Our Products</h2>

    <div class="categories">
        <button class="active" onclick="filterCategory('All',this)">All</button>
        <button onclick="filterCategory('Electronics',this)">Electronics</button>
        <button onclick="filterCategory('Fashion',this)">Fashion</button>
        <button onclick="filterCategory('Accessories',this)">Accessories</button>
    </div>

    <div class="products" id="productList"></div>
</section>

<!-- Shopping Cart -->

<div class="cart-panel" id="cartPanel">

    <div class="cart-header">
        <h2>🛒 My Cart</h2>
        <button onclick="closeCart()">✕</button>
    </div>

    <div id="cartItems"></div>

    <div class="cart-total">
        Total: ₹<span id="total">0</span>
    </div>

    <button class="checkout-btn" onclick="checkout()">
        Proceed to Checkout
    </button>

</div>

<footer id="contact">
    <h3>ShopNow Online Store</h3>
    <p>Contact: support@shopnow.com</p>
    <p>© 2026 ShopNow. All Rights Reserved.</p>
</footer>

<script>

// PRODUCTS

const products = [
    {
        id: 1,
        name: "Smart Watch",
        price: 1999,
        category: "Electronics",
        image: "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500"
    },
    {
        id: 2,
        name: "Headphones",
        price: 1499,
        category: "Electronics",
        image: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500"
    },
    {
        id: 3,
        name: "Running Shoes",
        price: 2499,
        category: "Fashion",
        image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"
    },
    {
        id: 4,
        name: "Backpack",
        price: 999,
        category: "Accessories",
        image: "https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=500"
    },
    {
        id: 5,
        name: "Sunglasses",
        price: 799,
        category: "Accessories",
        image: "https://images.unsplash.com/photo-1511499767150-a48a237f0083?w=500"
    },
    {
        id: 6,
        name: "Camera",
        price: 15999,
        category: "Electronics",
        image: "https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=500"
    }
];

// CART

let cart = [];
let selectedCategory = "All";

// DISPLAY PRODUCTS

function displayProducts() {

    const list = document.getElementById("productList");

    const search = document
        .getElementById("search")
        .value.toLowerCase();

    const filtered = products.filter(product => {

        const matchSearch =
            product.name.toLowerCase().includes(search);

        const matchCategory =
            selectedCategory === "All" ||
            product.category === selectedCategory;

        return matchSearch && matchCategory;

    });

    list.innerHTML = "";

    if (filtered.length === 0) {
        list.innerHTML = "<p>No products found.</p>";
        return;
    }

    filtered.forEach(product => {

        list.innerHTML += `
            <div class="product">

                <img src="${product.image}" alt="${product.name}">

                <h3>${product.name}</h3>

                <p class="price">₹${product.price}</p>

                <button onclick="addToCart(${product.id})">
                    Add To Cart
                </button>

            </div>
        `;

    });

}

// CATEGORY FILTER

function filterCategory(category, button) {

    selectedCategory = category;

    document.querySelectorAll(".categories button")
        .forEach(btn => btn.classList.remove("active"));

    button.classList.add("active");

    displayProducts();

}

// ADD TO CART

function addToCart(id) {

    const product = products.find(p => p.id === id);

    const existing = cart.find(p => p.id === id);

    if (existing) {
        existing.quantity++;
    } else {
        cart.push({
            ...product,
            quantity: 1
        });
    }

    updateCart();

}

// UPDATE CART

function updateCart() {

    const items = document.getElementById("cartItems");

    items.innerHTML = "";

    let total = 0;
    let count = 0;

    cart.forEach(item => {

        total += item.price * item.quantity;
        count += item.quantity;

        items.innerHTML += `

            <div class="cart-item">

                <div>
                    <strong>${item.name}</strong>
                    <p>₹${item.price}</p>
                    <p>Quantity: ${item.quantity}</p>
                </div>

                <div>
                    <button onclick="changeQuantity(${item.id},1)">+</button>

                    <button onclick="changeQuantity(${item.id},-1)">-</button>
                </div>

            </div>

        `;

    });

    document.getElementById("total").innerText = total;

    document.getElementById("cartCount").innerText = count;

}

// CHANGE QUANTITY

function changeQuantity(id, amount) {

    const item = cart.find(p => p.id === id);

    if (!item) return;

    item.quantity += amount;

    if (item.quantity <= 0) {
        cart = cart.filter(p => p.id !== id);
    }

    updateCart();

}

// OPEN CART

function openCart() {
    document.getElementById("cartPanel").style.display = "block";
}

// CLOSE CART

function closeCart() {
    document.getElementById("cartPanel").style.display = "none";
}

// CHECKOUT

function checkout() {

    if (cart.length === 0) {
        alert("Your cart is empty!");
        return;
    }

    const total = cart.reduce(
        (sum, item) => sum + item.price * item.quantity,
        0
    );

    alert(
        "Order Total: ₹" + total +
        "\nThis is a demo checkout. No payment has been made."
    );

}

// INITIALIZE

displayProducts();
updateCart();

</script>

</body>
</html>
