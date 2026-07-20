<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Microsoft - Official Home Page</title>
  <!-- Bootstrap 5 CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  <!-- Bootstrap Icons -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">
</head>
<body class="bg-white text-dark">

  <!-- 1. NAVBAR (Top of Page) -->
  <nav class="navbar navbar-expand-lg navbar-light bg-white border-bottom py-2">
    <div class="container-xxl">
      <!-- Microsoft Logo -->
      <a class="navbar-brand me-4 d-flex align-items-center" href="#">
        <svg xmlns="http://www.w3.org/2000/svg" width="108" height="23" viewBox="0 0 108 23" fill="none">
          <rect x="0" y="0" width="10.8" height="10.8" fill="#F25022"/>
          <rect x="11.8" y="0" width="10.8" height="10.8" fill="#7FBA00"/>
          <rect x="0" y="11.8" width="10.8" height="10.8" fill="#00A4EF"/>
          <rect x="11.8" y="11.8" width="10.8" height="10.8" fill="#FFB900"/>
          <text x="28" y="18" font-family="sans-serif" font-weight="600" font-size="19" fill="#737373">Microsoft</text>
        </svg>
      </a>

      <button class="navbar-toggler border-0" type="button" data-bs-toggle="collapse" data-bs-target="#navbarMS">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarMS">
        <ul class="navbar-nav me-auto mb-2 mb-lg-0 small">
          <li class="nav-item"><a class="nav-link text-dark px-2" href="#">Office</a></li>
          <li class="nav-item"><a class="nav-link text-dark px-2" href="#">Windows</a></li>
          <li class="nav-item"><a class="nav-link text-dark px-2" href="#">Surface</a></li>
          <li class="nav-item"><a class="nav-link text-dark px-2" href="#">Xbox</a></li>
          <li class="nav-item"><a class="nav-link text-dark px-2" href="#">Deals</a></li>
          <li class="nav-item"><a class="nav-link text-dark px-2" href="#">Support</a></li>
        </ul>

        <div class="d-flex align-items-center gap-3 small">
          <div class="dropdown">
            <a class="nav-link dropdown-toggle text-dark" href="#" role="button" data-bs-toggle="dropdown">
              All Microsoft
            </a>
            <ul class="dropdown-menu dropdown-menu-end shadow-sm border-0">
              <li><a class="dropdown-item" href="#">Software</a></li>
              <li><a class="dropdown-item" href="#">PCs & Devices</a></li>
              <li><a class="dropdown-item" href="#">Entertainment</a></li>
              <li><a class="dropdown-item" href="#">Business</a></li>
              <li><a class="dropdown-item" href="#">Developer & IT</a></li>
            </ul>
          </div>
          <a href="#" class="text-dark text-decoration-none"><i class="bi bi-search fs-6"></i></a>
          <a href="#" class="text-dark text-decoration-none"><i class="bi bi-cart3 fs-6"></i></a>
          <a href="#" class="text-dark text-decoration-none"><i class="bi bi-person-circle fs-5"></i></a>
        </div>
      </div>
    </div>
  </nav>

  <!-- 2. COVID-19 MESSAGE BAR (Directly After Navbar, Before Carousel) -->
  <div class="bg-primary text-white text-center py-2 px-3 small">
    Read how we're responding to the COVID-19 outbreak, and get resources to help 
    <a href="#" class="text-white fw-bold text-decoration-underline ms-1">&gt;</a>
  </div>

  <!-- MAIN CONTAINER -->
  <main class="container-xxl px-3 px-lg-4">

    <!-- 3. RUNNING HERO CAROUSEL SECTION (Directly After COVID-19 Message) -->
    <div id="heroMicrosoftCarousel" class="carousel slide bg-body-secondary position-relative my-3" data-bs-ride="carousel" data-bs-interval="3500">
      
      <!-- Carousel Slides -->
      <div class="carousel-inner">

        <!-- Slide 1: Work remotely with Microsoft Teams -->
        <div class="carousel-item active">
          <div class="row g-0 align-items-center" style="min-height: 440px;">
            <div class="col-lg-6 p-4 p-md-5">
              <h1 class="display-6 fw-bold mb-3 text-dark">Work remotely with Microsoft Teams</h1>
              <p class="fs-6 mb-4 text-dark">Chat, meet, call, and collaborate no matter where you are, for free.</p>
              <a href="#" class="btn btn-dark rounded-0 px-4 py-2 fw-semibold">LEARN MORE <i class="bi bi-chevron-right small"></i></a>
            </div>
            <div class="col-lg-6 d-none d-lg-block p-4">
              <div class="d-flex justify-content-end align-items-center pe-4">
                <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?q=80&w=600&auto=format&fit=crop" class="rounded-circle border border-4 border-white object-fit-cover me-n4 z-1" width="300" height="350" alt="Working on laptop">
                <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?q=80&w=600&auto=format&fit=crop" class="rounded-circle object-fit-cover" width="240" height="290" alt="Person using phone">
              </div>
            </div>
          </div>
        </div>

        <!-- Slide 2: Surface Laptop 3 -->
        <div class="carousel-item">
          <div class="row g-0 align-items-center" style="min-height: 440px;">
            <div class="col-lg-6 p-4 p-md-5">
              <h1 class="display-6 fw-bold mb-3 text-dark">Surface Laptop 3</h1>
              <p class="fs-6 mb-4 text-dark">Slim and stylish, available in 13.5” and 15” touchscreens and two durable finishes.</p>
              <a href="#" class="btn btn-dark rounded-0 px-4 py-2 fw-semibold">SHOP NOW <i class="bi bi-chevron-right small"></i></a>
            </div>
            <div class="col-lg-6 d-none d-lg-block p-4 text-end pe-5">
              <img src="https://images.unsplash.com/photo-1588872657578-7efd1f1555ed?q=80&w=600&auto=format&fit=crop" class="img-fluid object-fit-cover pe-4" width="480" height="320" alt="Surface Laptop 3">
            </div>
          </div>
        </div>

      </div>

      <!-- Carousel Slide Controls & Indicators -->
      <div class="position-absolute bottom-0 start-50 translate-middle-x mb-3 d-flex align-items-center gap-3 z-3">
        <button type="button" class="btn btn-link p-0 text-dark border-0" data-bs-target="#heroMicrosoftCarousel" data-bs-slide="prev" aria-label="Previous">
          <i class="bi bi-pause-fill fs-5"></i>
        </button>
        <div class="carousel-indicators position-relative m-0 d-flex gap-2">
          <button type="button" data-bs-target="#heroMicrosoftCarousel" data-bs-slide-to="0" class="active rounded-circle bg-dark p-1 border border-dark opacity-100" style="width: 10px; height: 10px;" aria-current="true" aria-label="Slide 1"></button>
          <button type="button" data-bs-target="#heroMicrosoftCarousel" data-bs-slide-to="1" class="rounded-circle bg-secondary p-1 border border-dark opacity-100" style="width: 10px; height: 10px;" aria-label="Slide 2"></button>
        </div>
      </div>

    </div>

    <!-- 4. QUICK LINKS STRIP (5 Columns) -->
    <section class="py-4">
      <div class="row row-cols-2 row-cols-md-3 row-cols-lg-5 g-4 text-center">
        <div class="col">
          <a href="#" class="text-decoration-none text-primary fw-semibold d-flex flex-column align-items-center">
            <svg class="mb-2" width="40" height="40" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
              <rect x="4" y="3" width="16" height="18" rx="2" stroke="#000" fill="none"/>
              <path stroke="#000" d="M8 7h8M8 11h8M8 15h4"/>
            </svg>
            <span class="small">Choose the right Office</span>
          </a>
        </div>
        <div class="col">
          <a href="#" class="text-decoration-none text-primary fw-semibold d-flex flex-column align-items-center">
            <svg class="mb-2" width="40" height="40" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
              <rect x="3" y="5" width="18" height="11" rx="1" stroke="#000"/>
              <path stroke="#000" d="M2 19h20"/>
            </svg>
            <span class="small">Shop Surface devices</span>
          </a>
        </div>
        <div class="col">
          <a href="#" class="text-decoration-none text-primary fw-semibold d-flex flex-column align-items-center">
            <svg class="mb-2" width="40" height="40" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 2a10 10 0 100 20 10 10 0 000-20zm0 2c1.8 0 3.5.5 4.9 1.4L13.8 8.5c-.5-.6-1.1-1-1.8-1s-1.3.4-1.8 1L7.1 5.4A9.9 9.9 0 0112 4zm-7.6 3.5l3.9 3.9C7.5 12.3 7 13.6 7 15c0 1.2.3 2.3.9 3.3L3.8 14.2A9.9 9.9 0 014.4 7.5zm15.2 0a9.9 9.9 0 01.6 6.7l-4.1 4.1c.6-1 .9-2.1.9-3.3 0-1.4-.5-2.7-1.3-3.6l3.9-3.9z"/>
            </svg>
            <span class="small">Buy Xbox games and consoles</span>
          </a>
        </div>
        <div class="col">
          <a href="#" class="text-decoration-none text-primary fw-semibold d-flex flex-column align-items-center">
            <svg class="mb-2" width="40" height="40" viewBox="0 0 24 24" fill="#000">
              <path d="M0 3.449L9.75 2.1v9.451H0V3.449zm0 17.102l9.75 1.35v-9.451H0v8.101zm10.75 1.5L24 24v-10.95H10.75v10.95zm0-22.1L24 0v10.95H10.75V0z"/>
            </svg>
            <span class="small">Shop Windows 10</span>
          </a>
        </div>
        <div class="col">
          <a href="#" class="text-decoration-none text-primary fw-semibold d-flex flex-column align-items-center">
            <svg class="mb-2" width="40" height="40" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
              <rect x="4" y="4" width="16" height="12" rx="1" stroke="#000"/>
              <path stroke="#000" d="M1 20h22"/>
            </svg>
            <span class="small">Find your next PC</span>
          </a>
        </div>
      </div>
    </section>

    <!-- 5. CONSUMER PRODUCT CARDS (4 Columns) -->
    <section class="my-3">
      <div class="row row-cols-1 row-cols-md-2 row-cols-lg-4 g-4">
        <!-- Card 1 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1541807084-5c52b6b3adef?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="Surface Deals">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">Surface deals</h3>
              <p class="card-text text-secondary small flex-grow-1">Select Surface are on sale now—save while supplies last.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">SHOP NOW <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
        <!-- Card 2 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1588872657578-7efd1f1555ed?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="New Surface Pro 7">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">New Surface Pro 7</h3>
              <p class="card-text text-secondary small flex-grow-1">More from the Pro you know. More powerful than ever, new Surface Pro 7 features a laptop-class Intel® Core™ processor.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">SHOP NOW <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
        <!-- Card 3 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1577896851231-70ef18881754?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="Free home and family resources">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">Free home and family resources</h3>
              <p class="card-text text-secondary small flex-grow-1">Discover tools, tips, and more from Microsoft to help you learn, play, and work from home.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">EXPLORE NOW <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
        <!-- Card 4 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1612287230202-1ff1d85d1bdf?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="Xbox Game Pass Ultimate">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">Xbox Game Pass Ultimate</h3>
              <p class="card-text text-secondary small flex-grow-1">Xbox Live Gold and over 100 high-quality console and PC games. Play together with friends and discover your next favorite game.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">JOIN NOW <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. HERO BANNER 2: Xbox One X -->
    <section class="bg-dark text-white my-5 p-4 p-md-5 position-relative overflow-hidden" style="background-image: linear-gradient(90deg, #111111 40%, rgba(0,0,0,0.3) 100%), url('https://images.unsplash.com/photo-1607604276583-eef5d076aa5f?q=80&w=1200&auto=format&fit=crop'); background-size: cover; background-position: center right; min-height: 400px;">
      <div class="row align-items-center py-4">
        <div class="col-lg-5">
          <h2 class="display-6 fw-bold mb-2">Xbox One X</h2>
          <p class="fs-6 mb-4">The world's most powerful console</p>
          <a href="#" class="btn btn-light rounded-0 px-4 py-2 fw-semibold">SHOP NOW <i class="bi bi-chevron-right small"></i></a>
        </div>
      </div>
    </section>

    <!-- 7. SECTION TITLE -->
    <h2 class="h4 fw-bold mt-5 mb-3 text-dark">For work</h2>

    <!-- 8. ENTERPRISE PRODUCT CARDS (4 Columns) -->
    <section class="mb-5">
      <div class="row row-cols-1 row-cols-md-2 row-cols-lg-4 g-4">
        <!-- Card 1 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="Office 365 for business">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">Office 365 for business</h3>
              <p class="card-text text-secondary small flex-grow-1">Run and grow your business with best-in-class Office apps, intelligent cloud services, and advanced security.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">SHOP NOW <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
        <!-- Card 2 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="Windows 10 Enterprise">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">Windows 10 Enterprise</h3>
              <p class="card-text text-secondary small flex-grow-1">Download the free 90-day evaluation for IT professionals.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">DOWNLOAD NOW <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
        <!-- Card 3 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1509062522246-3755977927d7?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="Create an online classroom">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">Create an online classroom</h3>
              <p class="card-text text-secondary small flex-grow-1">Get expert tips on how to use Microsoft Teams—free to educators and students—to create assignments, collaborate virtually, and more.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">LEARN MORE <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
        <!-- Card 4 -->
        <div class="col">
          <div class="card h-100 border-0 bg-transparent">
            <img src="https://images.unsplash.com/photo-1667372393119-3d4c48d07fc9?q=80&w=500&auto=format&fit=crop" class="card-img-top rounded-0 object-fit-cover" height="200" alt="Explore Kubernetes">
            <div class="card-body px-0 d-flex flex-column">
              <h3 class="card-title h5 fw-bold text-dark mb-2">Explore Kubernetes</h3>
              <p class="card-text text-secondary small flex-grow-1">Learn how Kubernetes works and get started with cloud native app development today.</p>
              <a href="#" class="text-primary fw-semibold text-decoration-none small">GET STARTED <i class="bi bi-chevron-right small"></i></a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 9. HERO BANNER 3: AI helps fight deforestation -->
    <section class="bg-body-secondary position-relative my-5">
      <div class="row g-0 align-items-center">
        <div class="col-lg-5 p-4 p-md-5">
          <h2 class="h3 fw-bold mb-3 text-dark">AI helps fight deforestation</h2>
          <p class="fs-6 mb-4 text-dark">See how Microsoft technology and SilviaTerra are preserving the future of our forests.</p>
          <a href="#" class="btn btn-dark rounded-0 px-4 py-2 fw-semibold">LEARN MORE <i class="bi bi-chevron-right small"></i></a>
        </div>
        <div class="col-lg-7">
          <img src="https://cdn-dynmedia-1.microsoft.com/is/image/microsoftcorp/Card-Horizontal-AI-Sustainability-Less-Plastic?resMode=sharp2&op_usm=1.5,0.65,15,0&wid=3840&hei=2160&qlt=95&fit=constrain" class="img-fluid w-100 object-fit-cover" style="height: 380px;" alt="Rainforest with AI technology">
        </div>
      </div>
      
    </section>

    <!-- 10. FOLLOW MICROSOFT -->
    <div class="d-flex align-items-center gap-3 my-4 text-secondary">
      <span class="small">Follow Microsoft</span>
      <a href="#" class="text-primary fs-4"><i class="bi bi-facebook"></i></a>
      <a href="#" class="text-primary fs-4"><i class="bi bi-twitter"></i></a>
      <a href="#" class="text-primary fs-4"><i class="bi bi-linkedin"></i></a>
    </div>

  </main>

  <!-- 11. FOOTER -->
  <footer class="bg-light text-secondary py-5 mt-5 small">
    <div class="container-xxl px-3 px-lg-4">
      <div class="row row-cols-1 row-cols-sm-2 row-cols-md-3 row-cols-lg-6 g-4">
        <div class="col">
          <h6 class="fw-bold text-secondary mb-3">What's new</h6>
          <ul class="list-unstyled mb-0">
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Surface Pro X</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Surface Laptop 3</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Surface Pro 7</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Windows 10 apps</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Office apps</a></li>
          </ul>
        </div>
        <div class="col">
          <h6 class="fw-bold text-secondary mb-3">Microsoft Store</h6>
          <ul class="list-unstyled mb-0">
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Account profile</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Download Center</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Microsoft Store Support</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Returns</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Order tracking</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Store locations</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Buy online, pick up in store</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">In-store events</a></li>
          </ul>
        </div>
        <div class="col">
          <h6 class="fw-bold text-secondary mb-3">Education</h6>
          <ul class="list-unstyled mb-0">
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Microsoft in education</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Office for students</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Office 365 for schools</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Deals for students & parents</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Microsoft Azure in education</a></li>
          </ul>
        </div>
        <div class="col">
          <h6 class="fw-bold text-secondary mb-3">Enterprise</h6>
          <ul class="list-unstyled mb-0">
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Azure</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">AppSource</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Automotive</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Government</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Healthcare</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Manufacturing</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Financial services</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Retail</a></li>
          </ul>
        </div>
        <div class="col">
          <h6 class="fw-bold text-secondary mb-3">Developer</h6>
          <ul class="list-unstyled mb-0">
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Microsoft Visual Studio</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Windows Dev Center</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Developer Network</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">TechNet</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Microsoft developer program</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Channel 9</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Office Dev Center</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Microsoft Garage</a></li>
          </ul>
        </div>
        <div class="col">
          <h6 class="fw-bold text-secondary mb-3">Company</h6>
          <ul class="list-unstyled mb-0">
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Careers</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">About Microsoft</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Company news</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Privacy at Microsoft</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Investors</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Diversity and inclusion</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Accessibility</a></li>
            <li class="mb-2"><a href="#" class="text-secondary text-decoration-none">Security</a></li>
          </ul>
        </div>
      </div>

      <div class="d-flex flex-wrap justify-content-between align-items-center pt-4 mt-4 border-top text-secondary small">
        <div class="d-flex align-items-center mb-2 mb-md-0">
          <i class="bi bi-globe me-2 fs-6"></i>
          <span>English (United States)</span>
        </div>
        <div class="d-flex flex-wrap gap-3">
          <a href="#" class="text-secondary text-decoration-none">Sitemap</a>
          <a href="#" class="text-secondary text-decoration-none">Contact Microsoft</a>
          <a href="#" class="text-secondary text-decoration-none">Privacy & cookies</a>
          <a href="#" class="text-secondary text-decoration-none">Terms of use</a>
          <a href="#" class="text-secondary text-decoration-none">Trademarks</a>
          <a href="#" class="text-secondary text-decoration-none">Safety & eco</a>
          <a href="#" class="text-secondary text-decoration-none">About our ads</a>
          <span>© Microsoft 2020</span>
        </div>
      </div>
    </div>
  </footer>

  <!-- Official Bootstrap 5 JS Bundle -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
