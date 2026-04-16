<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8">
  <title>Pro Food Website Ultra Pro</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  <!-- Bootstrap Icons -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

  <style>
    html { scroll-behavior: smooth; }

    body {
      background: linear-gradient(to bottom, #cce0ff, #ffffff);
      color: #000;
      transition: background-color 0.3s ease, color 0.3s ease;
    }
    body.dark-mode { background-color: #1c1c1c; color: #f0f0f0; }

    .navbar { position: sticky; top:0; z-index:999; box-shadow:0 4px 6px rgba(0,0,0,0.1); transition: background-color 0.3s; }
    .navbar.dark-mode { background-color:#111 !important; }
    .navbar .nav-link { color:#fff; text-align:center; transition: color 0.3s; position: relative; }
    .navbar .nav-link i { display:block; font-size:1.5rem; }
    .navbar .nav-link small {
      display:block; font-size:0.65rem; border-bottom:2px solid #0d6efd; width:40%; margin:2px auto 0 auto; transition: all 0.3s ease;
    }
    .navbar .nav-link:hover small { width:80%; border-color:#0dcaf0; }

    /* Cards */
    .card { border-radius:15px; box-shadow:0 8px 20px rgba(0,0,0,0.3); transition: all 0.5s; cursor:pointer; }
    .card:hover { transform:translateY(-15px) scale(1.05); box-shadow:0 20px 40px rgba(0,0,0,0.4); }
    .card-img-top { transition: transform 0.4s ease; }
    .card:hover .card-img-top { transform:scale(1.05); }
    body.dark-mode .card { background-color:#2a2a2a; color:#f0f0f0; }

    /* Food Animation */
    .food-item { transform: translateY(50px); opacity:0; animation: fadeUp 0.8s forwards; }
    .food-item:nth-child(1){animation-delay:0.1s;} 
    .food-item:nth-child(2){animation-delay:0.2s;} 
    .food-item:nth-child(3){animation-delay:0.3s;} 
    @keyframes fadeUp { to{ transform:translateY(0); opacity:1; } }

    /* Inputs Dark Mode */
    body.dark-mode input, body.dark-mode textarea, body.dark-mode select { background-color:#333; color:#f0f0f0; border:1px solid #555; }
    body.dark-mode input::placeholder, body.dark-mode textarea::placeholder { color:#ccc; }

    /* Hero Section */
    header {
      background: url('https://www.nicepng.com/png/detail/68-689198_pizza-download-png-image-meat-pizza-png.png') center/cover no-repeat;
      color:white; text-shadow:1px 1px 6px rgba(0,0,0,0.7);
    }
    header .container { background-color: rgba(0,0,0,0.25); padding:50px 20px; border-radius:10px; }

    /* Dark Mode Circle */
    .dark-toggle {
      position:fixed; top:20px; right:20px; width:40px; height:40px; border-radius:50%;
      background: linear-gradient(145deg,#f0f0f0,#ccc); box-shadow:2px 2px 5px rgba(0,0,0,0.2); display:flex; justify-content:center; align-items:center; cursor:pointer; z-index:1000; transition:all 0.3s;
    }
    .dark-toggle.dark { background: linear-gradient(145deg,#333,#555);}
    .dark-toggle::before { content:'☀'; color:#555; transition: all 0.3s; }
    .dark-toggle.dark::before { content:'🌙'; color:#fff; }

    .btn { transition: all 0.3s ease; }
    .btn:hover { transform:translateY(-3px) scale(1.05); box-shadow:0 5px 15px rgba(0,0,0,0.3); }

    /* Modal Animation */
    .modal.fade .modal-dialog { transform: translateY(-50px); transition: transform 0.5s, opacity 0.5s; }
    .modal.show .modal-dialog { transform: translateY(0); }
    .modal.show .modal-content { animation: popIn 0.3s forwards; }
    @keyframes popIn { 0%{ transform:scale(0.95); opacity:0;} 100%{ transform:scale(1); opacity:1;} }

    /* Scroll Animation */
    .scroll-section { opacity:0; transform:translateY(50px); transition: all 0.6s ease-out; }
    .scroll-section.visible { opacity:1; transform:translateY(0); }

  </style>
</head>
<body>

<!-- Dark Mode Toggle -->
<div id="darkModeToggle" class="dark-toggle"></div>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container justify-content-center">
    <ul class="navbar-nav d-flex flex-row text-center">
      <li class="nav-item mx-3">
        <a class="nav-link" href="#"><i class="bi bi-house-fill"></i><small>Home</small></a>
      </li>
      <li class="nav-item mx-3">
        <a class="nav-link" href="#foods"><i class="bi bi-card-list"></i><small>Menu</small></a>
      </li>
      <li class="nav-item mx-3">
        <a class="nav-link" href="#contact"><i class="bi bi-envelope-fill"></i><small>Contact</small></a>
      </li>
    </ul>
  </div>
</nav>

<!-- Hero Section -->
<header class="text-center py-5 scroll-section">
  <div class="container">
    <h1 class="fw-bold">Welcome to Our Pro Food Website</h1>
    <p class="lead">Delicious meals made with love 🍔🍕</p>
  </div>
</header>

<!-- Food Section -->
<section id="foods" class="py-5 scroll-section">
  <div class="container">
    <h2 class="text-center mb-4">Our Menu</h2>
    <div class="row mb-4">
      <div class="col-md-6 mx-auto">
        <input type="text" id="searchInput" class="form-control" placeholder="Search for food...">
      </div>
    </div>
    <div class="row g-4" id="foodCards">
      <!-- Pizza Card -->
      <div class="col-md-4 food-item" data-name="pizza">
        <div class="card h-100" data-bs-toggle="modal" data-bs-target="#pizzaModal">
          <img src="https://www.nicepng.com/png/detail/68-689198_pizza-download-png-image-meat-pizza-png.png" class="card-img-top" alt="Pizza">
          <div class="card-body">
            <h5 class="card-title">Pizza</h5>
            <span class="badge bg-success mb-2">$5</span>
            <p class="card-text">Italian pizza with fresh cheese and ingredients.</p>
            <button class="btn btn-primary w-100" onclick="addToCart('Pizza',5)">Order Now</button>
          </div>
        </div>
      </div>
      <!-- Burger Card -->
      <div class="col-md-4 food-item" data-name="burger">
        <div class="card h-100" data-bs-toggle="modal" data-bs-target="#burgerModal">
          <img src="https://images.unsplash.com/photo-1550547660-d9450f859349" class="card-img-top" alt="Burger">
          <div class="card-body">
            <h5 class="card-title">Burger</h5>
            <span class="badge bg-success mb-2">$4</span>
            <p class="card-text">Grilled beef burger with special sauce.</p>
            <button class="btn btn-primary w-100" onclick="addToCart('Burger',4)">Order Now</button>
          </div>
        </div>
      </div>
      <!-- Crepe Card -->
      <div class="col-md-4 food-item" data-name="crepe">
        <div class="card h-100" data-bs-toggle="modal" data-bs-target="#crepeModal">
          <img src="https://images.unsplash.com/photo-1628294895950-9805252327bc" class="card-img-top" alt="Crepe">
          <div class="card-body">
            <h5 class="card-title">Crepe</h5>
            <span class="badge bg-success mb-2">$3</span>
            <p class="card-text">Sweet and savory crepes made fresh.</p>
            <button class="btn btn-primary w-100" onclick="addToCart('Crepe',3)">Order Now</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Contact -->
<section id="contact" class="bg-light py-5 scroll-section">
  <div class="container">
    <h2 class="text-center mb-4">Contact Us</h2>
    <form class="col-md-6 mx-auto">
      <div class="mb-3">
        <label class="form-label">Name</label>
        <input type="text" class="form-control" placeholder="Your Name">
      </div>
      <div class="mb-3">
        <label class="form-label">Email</label>
        <input type="email" class="form-control" placeholder="Your Email">
      </div>
      <div class="mb-3">
        <label class="form-label">Message</label>
        <textarea class="form-control" rows="4" placeholder="Your Message"></textarea>
      </div>
      <button class="btn btn-success w-100">Send</button>
    </form>
  </div>
</section>

<!-- Footer -->
<footer class="bg-dark text-white text-center py-3 scroll-section">
  <p class="mb-0">© 2026 All Rights Reserved</p>
</footer>

<!-- Pizza Modal -->
<div class="modal fade" id="pizzaModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Your Cart</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body" id="cartBody">
        <p>Your cart is empty.</p>
      </div>
      <div class="modal-footer">
        <button class="btn btn-success w-100" onclick="checkout()">Checkout</button>
      </div>
    </div>
  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
<script>
  const searchInput = document.getElementById('searchInput');
  const foodItems = document.querySelectorAll('.food-item');
  const darkToggle = document.getElementById('darkModeToggle');

  searchInput.addEventListener('keyup', function () {
    const value = searchInput.value.toLowerCase();
    foodItems.forEach(item => {
      const name = item.getAttribute('data-name').toLowerCase();
      item.style.display = name.includes(value) ? 'block' : 'none';
    });
  });

  darkToggle.addEventListener('click', () => {
    document.body.classList.toggle('dark-mode');
    document.querySelector('.navbar').classList.toggle('dark-mode');
    darkToggle.classList.toggle('dark');
  });

  // Scroll Animation
  const sections = document.querySelectorAll('.scroll-section');
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => { if(entry.isIntersecting){entry.target.classList.add('visible');} });
  }, { threshold:0.1 });
  sections.forEach(sec => observer.observe(sec));

  // Live Cart
  let cart = [];
  function addToCart(name, price){
    let item = cart.find(i => i.name === name);
    if(item){item.qty++;} else {cart.push({name:name, price:price, qty:1});}
    showCart();
    const modal = new bootstrap.Modal(document.getElementById('pizzaModal'));
    modal.show();
  }
  function showCart(){
    const cartBody = document.getElementById('cartBody');
    if(cart.length===0){cartBody.innerHTML='<p>Your cart is empty.</p>'; return;}
    let html = '<ul class="list-group">';
    let total=0;
    cart.forEach(i=>{
      total+=i.price*i.qty;
      html+=`<li class="list-group-item d-flex justify-content-between align-items-center">
        ${i.name} x ${i.qty} <span>$${i.price*i.qty}</span>
      </li>`;
    });
    html+=`<li class="list-group-item d-flex justify-content-between align-items-center fw-bold">
      Total <span>$${total}</span>
    </li></ul>`;
    cartBody.innerHTML = html;
  }
  function checkout(){ alert('Thank you for your order!'); cart=[]; showCart();}
</script>

</body>
    </html>
