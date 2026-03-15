# Lumiere-Food-Menu
Food Menu Website for Web-design
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumière | Modern Dining</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #1a1a1a;
            --accent: #d4af37;
            --bg-warm: #faf8f5;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-warm);
            color: var(--primary);
        }
        
        .font-display {
            font-family: 'Playfair Display', serif;
        }
        
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        ::-webkit-scrollbar-thumb {
            background: #d4af37;
            border-radius: 4px;
        }
        
        /* Animations */
        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        
        .animate-fade-up {
            animation: fadeUp 0.8s ease-out forwards;
        }
        
        .animate-float {
            animation: float 3s ease-in-out infinite;
        }
        
        /* Card Hover Effects */
        .menu-card {
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .menu-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        /* Image Zoom */
        .img-container {
            overflow: hidden;
        }
        .img-container img {
            transition: transform 0.6s ease;
        }
        .menu-card:hover .img-container img {
            transform: scale(1.1);
        }
        
        /* Tab Active State */
        .tab-btn {
            position: relative;
            transition: all 0.3s ease;
        }
        .tab-btn::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent);
            transition: width 0.3s ease;
        }
        .tab-btn.active::after {
            width: 100%;
        }
        .tab-btn.active {
            color: var(--accent);
        }
        
        /* Grain Texture Overlay */
        .grain {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 50;
            opacity: 0.03;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }
        
        /* Loader */
        .loader {
            border-top-color: #d4af37;
            -webkit-animation: spinner 1.5s linear infinite;
            animation: spinner 1.5s linear infinite;
        }
        @keyframes spinner {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* Price Tag Animation */
        .price-tag {
            transition: all 0.3s ease;
        }
        .menu-card:hover .price-tag {
            background: #d4af37;
            color: white;
            transform: scale(1.1);
        }
    </style>
</head>
<body class="antialiased overflow-x-hidden">

    <!-- Grain Texture -->
    <div class="grain"></div>

    <!-- Navigation -->
    <nav class="fixed w-full z-40 bg-white/80 backdrop-blur-md border-b border-stone-200 transition-all duration-300" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex items-center space-x-2">
                    <div class="w-10 h-10 bg-stone-900 rounded-full flex items-center justify-center">
                        <span class="text-amber-400 font-display text-xl font-bold">L</span>
                    </div>
                    <span class="font-display text-2xl font-bold tracking-tight">Lumière</span>
                </div>
                
                <div class="hidden md:flex space-x-8">
                    <a href="#menu" class="text-stone-600 hover:text-amber-600 transition-colors">Menu</a>
                    <a href="#about" class="text-stone-600 hover:text-amber-600 transition-colors">Our Story</a>
                    <a href="#contact" class="text-stone-600 hover:text-amber-600 transition-colors">Reservations</a>
                </div>

                <button class="bg-stone-900 text-white px-6 py-2 rounded-full hover:bg-amber-600 transition-colors duration-300 transform hover:scale-105">
                    Book a Table
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative h-screen flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80" 
                 alt="Restaurant ambiance" 
                 class="w-full h-full object-cover opacity-90">
            <div class="absolute inset-0 bg-gradient-to-b from-black/40 via-black/20 to-stone-50"></div>
        </div>

        <div class="relative z-10 text-center px-4 max-w-4xl mx-auto">
            <p class="text-amber-400 font-medium tracking-[0.3em] uppercase mb-4 animate-fade-up" style="animation-delay: 0.1s">
                Est. 2024
            </p>
            <h1 class="font-display text-5xl md:text-7xl lg:text-8xl font-bold text-white mb-6 leading-tight animate-fade-up" style="animation-delay: 0.3s">
                Taste the <span class="italic text-amber-400">Extraordinary</span>
            </h1>
            <p class="text-lg md:text-xl text-stone-200 mb-10 max-w-2xl mx-auto font-light animate-fade-up" style="animation-delay: 0.5s">
                Where culinary artistry meets seasonal ingredients in an atmosphere of understated elegance.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center animate-fade-up" style="animation-delay: 0.7s">
                <a href="#menu" class="bg-amber-500 text-white px-8 py-4 rounded-full font-medium hover:bg-amber-600 transition-all transform hover:scale-105 shadow-lg hover:shadow-amber-500/30">
                    View Menu
                </a>
                <button class="border-2 border-white text-white px-8 py-4 rounded-full font-medium hover:bg-white hover:text-stone-900 transition-all">
                    Our Story
                </button>
            </div>
        </div>

        <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-float">
            <svg class="w-6 h-6 text-white/70" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path>
            </svg>
        </div>
    </section>

    <!-- Menu Section -->
    <section id="menu" class="py-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="text-center mb-16">
            <span class="text-amber-600 font-medium tracking-wider uppercase text-sm">Curated Selection</span>
            <h2 class="font-display text-4xl md:text-5xl font-bold mt-2 mb-4">Our Menu</h2>
            <div class="w-24 h-1 bg-amber-500 mx-auto rounded-full"></div>
        </div>

        <!-- Category Tabs -->
        <div class="flex flex-wrap justify-center gap-8 mb-12 border-b border-stone-200 pb-4">
            <button onclick="filterMenu('all')" class="tab-btn active text-lg font-medium pb-2" data-category="all">All</button>
            <button onclick="filterMenu('starters')" class="tab-btn text-lg font-medium pb-2 text-stone-500 hover:text-stone-900" data-category="starters">Starters</button>
            <button onclick="filterMenu('mains')" class="tab-btn text-lg font-medium pb-2 text-stone-500 hover:text-stone-900" data-category="mains">Main Courses</button>
            <button onclick="filterMenu('desserts')" class="tab-btn text-lg font-medium pb-2 text-stone-500 hover:text-stone-900" data-category="desserts">Desserts</button>
            <button onclick="filterMenu('drinks')" class="tab-btn text-lg font-medium pb-2 text-stone-500 hover:text-stone-900" data-category="drinks">Drinks</button>
        </div>

        <!-- Menu Grid -->
        <div id="menu-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Items will be populated by JavaScript -->
        </div>
    </section>

    <!-- Featured Section -->
    <section class="py-24 bg-stone-900 text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-20">
            <img src="https://images.unsplash.com/photo-1559339352-11d035aa65de?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80" 
                 class="w-full h-full object-cover" alt="Background">
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="space-y-6">
                    <span class="text-amber-400 font-medium tracking-wider uppercase">Chef's Special</span>
                    <h2 class="font-display text-4xl md:text-5xl font-bold leading-tight">
                        Truffle Infused <br>
                        <span class="italic text-amber-400">Risotto Bianco</span>
                    </h2>
                    <p class="text-stone-300 text-lg leading-relaxed">
                        Arborio rice slowly cooked to perfection with white truffle oil, aged Parmigiano-Reggiano, 
                        and finished with freshly shaved black truffle. A symphony of earthy flavors and creamy textures.
                    </p>
                    <div class="flex items-center gap-4 pt-4">
                        <span class="text-3xl font-display font-bold text-amber-400">$42</span>
                        <button class="bg-white text-stone-900 px-6 py-3 rounded-full font-medium hover:bg-amber-400 transition-colors">
                            Order Now
                        </button>
                    </div>
                </div>
                <div class="relative">
                    <div class="absolute -inset-4 bg-amber-500/20 rounded-full blur-3xl"></div>
                    <img src="https://images.unsplash.com/photo-1476124369491-e7addf5db371?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" 
                         alt="Truffle Risotto" 
                         class="relative rounded-2xl shadow-2xl transform hover:rotate-2 transition-transform duration-500">
                </div>
            </div>
        </div>
    </section>

    <!-- Contact/Reservation Section -->
    <section id="contact" class="py-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="grid md:grid-cols-2 gap-16">
            <div>
                <span class="text-amber-600 font-medium tracking-wider uppercase text-sm">Visit Us</span>
                <h2 class="font-display text-4xl font-bold mt-2 mb-6">Make a Reservation</h2>
                <p class="text-stone-600 mb-8 text-lg">
                    Join us for an unforgettable dining experience. For parties larger than 8, please contact us directly.
                </p>
                
                <div class="space-y-6">
                    <div class="flex items-start space-x-4">
                        <div class="w-12 h-12 bg-amber-100 rounded-full flex items-center justify-center flex-shrink-0">
                            <svg class="w-6 h-6 text-amber-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                            </svg>
                        </div>
                        <div>
                            <h3 class="font-bold text-lg">Location</h3>
                            <p class="text-stone-600">123 Culinary Avenue<br>New York, NY 10001</p>
                        </div>
                    </div>
                    
                    <div class="flex items-start space-x-4">
                        <div class="w-12 h-12 bg-amber-100 rounded-full flex items-center justify-center flex-shrink-0">
                            <svg class="w-6 h-6 text-amber-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            </svg>
                        </div>
                        <div>
                            <h3 class="font-bold text-lg">Hours</h3>
                            <p class="text-stone-600">Mon-Thu: 5pm - 10pm<br>Fri-Sun: 5pm - 11pm</p>
                        </div>
                    </div>
                </div>
            </div>

            <form class="space-y-6 bg-white p-8 rounded-2xl shadow-xl border border-stone-100">
                <div class="grid grid-cols-2 gap-6">
                    <div>
                        <label class="block text-sm font-medium text-stone-700 mb-2">Date</label>
                        <input type="date" class="w-full px-4 py-3 rounded-lg border border-stone-300 focus:ring-2 focus:ring-amber-500 focus:border-transparent outline-none transition-all">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-stone-700 mb-2">Time</label>
                        <select class="w-full px-4 py-3 rounded-lg border border-stone-300 focus:ring-2 focus:ring-amber-500 focus:border-transparent outline-none transition-all">
                            <option>5:00 PM</option>
                            <option>6:00 PM</option>
                            <option>7:00 PM</option>
                            <option>8:00 PM</option>
                            <option>9:00 PM</option>
                        </select>
                    </div>
                </div>
                <div>
                    <label class="block text-sm font-medium text-stone-700 mb-2">Party Size</label>
                    <select class="w-full px-4 py-3 rounded-lg border border-stone-300 focus:ring-2 focus:ring-amber-500 focus:border-transparent outline-none transition-all">
                        <option>2 People</option>
                        <option>3 People</option>
                        <option>4 People</option>
                        <option>5-8 People</option>
                    </select>
                </div>
                <div>
                    <label class="block text-sm font-medium text-stone-700 mb-2">Special Requests</label>
                    <textarea rows="3" class="w-full px-4 py-3 rounded-lg border border-stone-300 focus:ring-2 focus:ring-amber-500 focus:border-transparent outline-none transition-all" placeholder="Allergies, special occasions..."></textarea>
                </div>
                <button type="submit" class="w-full bg-stone-900 text-white py-4 rounded-lg font-medium hover:bg-amber-600 transition-all duration-300 transform hover:scale-[1.02]">
                    Confirm Reservation
                </button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-stone-950 text-stone-400 py-12 border-t border-stone-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-4 gap-8 mb-8">
                <div class="col-span-2">
                    <div class="flex items-center space-x-2 mb-4">
                        <div class="w-8 h-8 bg-stone-800 rounded-full flex items-center justify-center">
                            <span class="text-amber-400 font-display font-bold">L</span>
                        </div>
                        <span class="font-display text-xl font-bold text-white">Lumière</span>
                    </div>
                    <p class="max-w-sm">Crafting memorable dining experiences through innovative cuisine and warm hospitality.</p>
                </div>
                <div>
                    <h4 class="text-white font-bold mb-4">Quick Links</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-amber-400 transition-colors">Menu</a></li>
                        <li><a href="#" class="hover:text-amber-400 transition-colors">Reservations</a></li>
                        <li><a href="#" class="hover:text-amber-400 transition-colors">Private Events</a></li>
                        <li><a href="#" class="hover:text-amber-400 transition-colors">Gift Cards</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="text-white font-bold mb-4">Follow Us</h4>
                    <div class="flex space-x-4">
                        <a href="#" class="w-10 h-10 bg-stone-800 rounded-full flex items-center justify-center hover:bg-amber-500 hover:text-white transition-all">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/></svg>
                        </a>
                        <a href="#" class="w-10 h-10 bg-stone-800 rounded-full flex items-center justify-center hover:bg-amber-500 hover:text-white transition-all">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2
