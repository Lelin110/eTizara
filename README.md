# eTizara
Build Sale. Scale. Online
index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>eTizara - Build. Sell. Scale Online.</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        * {
            font-family: 'Inter', sans-serif;
        }
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        .hover-scale {
            transition: transform 0.3s ease;
        }
        .hover-scale:hover {
            transform: scale(1.05);
        }
        .feature-card {
            transition: all 0.3s ease;
        }
        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0px); }
        }
        .float-animation {
            animation: float 6s ease-in-out infinite;
        }
        .step-connector {
            background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
            height: 2px;
            width: 100%;
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            z-index: -1;
        }
        .pricing-card {
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }
        .pricing-card:hover {
            border-color: #667eea;
            transform: translateY(-10px);
        }
        .nav-scroll {
            transition: all 0.3s ease;
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Navigation -->
    <nav id="navbar" class="fixed w-full z-50 bg-white shadow-sm nav-scroll">
        <div class="container mx-auto px-4 py-4">
            <div class="flex justify-between items-center">
                <div class="text-2xl font-bold text-purple-700">eTizara</div>
                <div class="hidden md:flex space-x-6">
                    <a href="#features" class="text-gray-600 hover:text-purple-700 transition">Features</a>
                    <a href="#how-it-works" class="text-gray-600 hover:text-purple-700 transition">How it Works</a>
                    <a href="#pricing" class="text-gray-600 hover:text-purple-700 transition">Pricing</a>
                    <a href="#contact" class="text-gray-600 hover:text-purple-700 transition">Contact</a>
                </div>
                <div class="flex space-x-4">
                    <button class="px-4 py-2 text-purple-700 border border-purple-700 rounded-lg hover:bg-purple-50 transition">Login</button>
                    <button class="px-4 py-2 bg-purple-700 text-white rounded-lg hover:bg-purple-800 transition">Start Free Trial</button>
                </div>
                <button id="mobile-menu" class="md:hidden text-gray-600">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="pt-24 pb-16 gradient-bg text-white">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto text-center">
                <h1 class="text-5xl md:text-6xl font-bold mb-6">Build. Sell. Scale Online.</h1>
                <p class="text-xl mb-8 opacity-90">Start selling online—without complexity.</p>
                <p class="text-lg mb-10 max-w-2xl mx-auto opacity-80">eTizara helps businesses launch, manage, and grow powerful online stores with smart tools for products, payments, and order management.</p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center">
                    <button class="px-8 py-4 bg-white text-purple-700 rounded-lg font-semibold hover-scale shadow-lg">
                        👉 Start Free Trial
                    </button>
                    <button class="px-8 py-4 bg-transparent border-2 border-white text-white rounded-lg font-semibold hover:bg-white hover:text-purple-700 transition">
                        👉 Request a Demo
                    </button>
                </div>
            </div>
            <div class="mt-16 max-w-5xl mx-auto">
                <img src="https://via.placeholder.com/1000x600/ffffff/667eea?text=E-Commerce+Dashboard" alt="Dashboard" class="rounded-lg shadow-2xl float-animation">
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto text-center">
                <h2 class="text-4xl font-bold mb-6 text-gray-800">About eTizara</h2>
                <p class="text-lg text-gray-600 mb-8">eTizara is a modern e-commerce platform built for entrepreneurs, SMEs, and growing brands.</p>
                <p class="text-gray-600 mb-8">We remove the technical barriers of online selling by providing an all-in-one solution—from store setup and product management to payments, orders, and analytics.</p>
                <p class="text-xl font-semibold text-purple-700">Our goal is simple: help businesses sell online faster, smarter, and at scale.</p>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">What We Offer</h2>
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="feature-card bg-white p-6 rounded-lg shadow-lg">
                    <div class="text-3xl mb-4">🔹</div>
                    <h3 class="text-xl font-semibold mb-3 text-gray-800">Easy Store Setup</h3>
                    <p class="text-gray-600">Create your online store in minutes—no technical skills required.</p>
                </div>
                <div class="feature-card bg-white p-6 rounded-lg shadow-lg">
                    <div class="text-3xl mb-4">🔹</div>
                    <h3 class="text-xl font-semibold mb-3 text-gray-800">Product & Inventory Management</h3>
                    <p class="text-gray-600">Manage products, categories, pricing, stock, and variations from a single dashboard.</p>
                </div>
                <div class="feature-card bg-white p-6 rounded-lg shadow-lg">
                    <div class="text-3xl mb-4">🔹</div>
                    <h3 class="text-xl font-semibold mb-3 text-gray-800">Secure Payment Integration</h3>
                    <p class="text-gray-600">Accept payments via bKash, Nagad, cards, and other supported gateways.</p>
                </div>
                <div class="feature-card bg-white p-6 rounded-lg shadow-lg">
                    <div class="text-3xl mb-4">🔹</div>
                    <h3 class="text-xl font-semibold mb-3 text-gray-800">Order & Delivery Management</h3>
                    <p class="text-gray-600">Track orders, update statuses, and manage deliveries seamlessly.</p>
                </div>
                <div class="feature-card bg-white p-6 rounded-lg shadow-lg">
                    <div class="text-3xl mb-4">🔹</div>
                    <h3 class="text-xl font-semibold mb-3 text-gray-800">Customizable Storefront</h3>
                    <p class="text-gray-600">Choose modern themes, customize layouts, and use your own domain name.</p>
                </div>
                <div class="feature-card bg-white p-6 rounded-lg shadow-lg">
                    <div class="text-3xl mb-4">🔹</div>
                    <h3 class="text-xl font-semibold mb-3 text-gray-800">Sales Analytics & Reports</h3>
                    <p class="text-gray-600">Get real-time insights into sales, revenue, and customer behavior.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section id="how-it-works" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">How eTizara Works</h2>
            <div class="max-w-5xl mx-auto">
                <div class="relative">
                    <div class="step-connector"></div>
                    <div class="grid md:grid-cols-4 gap-8 relative">
                        <div class="text-center">
                            <div class="w-16 h-16 bg-purple-700 text-white rounded-full flex items-center justify-center mx-auto mb-4 text-xl font-bold">1</div>
                            <h3 class="font-semibold mb-2">Create Your Store</h3>
                            <p class="text-gray-600 text-sm">Sign up and set up your store details</p>
                        </div>
                        <div class="text-center">
                            <div class="w-16 h-16 bg-purple-700 text-white rounded-full flex items-center justify-center mx-auto mb-4 text-xl font-bold">2</div>
                            <h3 class="font-semibold mb-2">Add Products</h3>
                            <p class="text-gray-600 text-sm">Upload product images, descriptions, prices, and stock</p>
                        </div>
                        <div class="text-center">
                            <div class="w-16 h-16 bg-purple-700 text-white rounded-full flex items-center justify-center mx-auto mb-4 text-xl font-bold">3</div>
                            <h3 class="font-semibold mb-2">Set Payments & Delivery</h3>
                            <p class="text-gray-600 text-sm">Enable payment gateways and delivery options</p>
                        </div>
                        <div class="text-center">
                            <div class="w-16 h-16 bg-purple-700 text-white rounded-full flex items-center justify-center mx-auto mb-4 text-xl font-bold">4</div>
                            <h3 class="font-semibold mb-2">Start Selling Online</h3>
                            <p class="text-gray-600 text-sm">Receive orders, manage customers, and grow your business</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Section -->
    <section class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">Why Choose eTizara</h2>
            <div class="max-w-3xl mx-auto">
                <div class="space-y-4">
                    <div class="flex items-center space-x-3">
                        <span class="text-green-500 text-2xl">✅</span>
                        <span class="text-lg text-gray-700">Simple & user-friendly platform</span>
                    </div>
                    <div class="flex items-center space-x-3">
                        <span class="text-green-500 text-2xl">✅</span>
                        <span class="text-lg text-gray-700">Built for local and global sellers</span>
                    </div>
                    <div class="flex items-center space-x-3">
                        <span class="text-green-500 text-2xl">✅</span>
                        <span class="text-lg text-gray-700">Fast, secure, and scalable</span>
                    </div>
                    <div class="flex items-center space-x-3">
                        <span class="text-green-500 text-2xl">✅</span>
                        <span class="text-lg text-gray-700">Mobile-first storefronts</span>
                    </div>
                    <div class="flex items-center space-x-3">
                        <span class="text-green-500 text-2xl">✅</span>
                        <span class="text-lg text-gray-700">Local payment & delivery support</span>
                    </div>
                    <div class="flex items-center space-x-3">
                        <span class="text-green-500 text-2xl">✅</span>
                        <span class="text-lg text-gray-700">Dedicated customer support</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Who Is It For -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">Who Is eTizara For</h2>
            <div class="max-w-4xl mx-auto grid md:grid-cols-3 gap-6 text-center">
                <div class="p-6">
                    <div class="text-4xl mb-4">🛍️</div>
                    <p class="text-gray-700">New Online Sellers</p>
                </div>
                <div class="p-6">
                    <div class="text-4xl mb-4">🏢</div>
                    <p class="text-gray-700">Small & Medium Businesses</p>
                </div>
                <div class="p-6">
                    <div class="text-4xl mb-4">📱</div>
                    <p class="text-gray-700">Facebook & Social Commerce Sellers</p>
                </div>
                <div class="p-6">
                    <div class="text-4xl mb-4">🏪</div>
                    <p class="text-gray-700">Retail & Wholesale Stores</p>
                </div>
                <div class="p-6">
                    <div class="text-4xl mb-4">📈</div>
                    <p class="text-gray-700">Growing E-commerce Brands</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing Section -->
    <section id="pricing" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">Pricing Plans</h2>
            <div class="max-w-5xl mx-auto grid md:grid-cols-3 gap-8">
                <div class="pricing-card bg-white p-8 rounded-lg shadow-lg">
                    <h3 class="text-2xl font-bold mb-2">Starter</h3>
                    <p class="text-gray-600 mb-6">Perfect for beginners</p>
                    <div class="space-y-3 mb-8">
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Limited products</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Order management</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Basic sales reports</span>
                        </div>
                    </div>
                    <button class="w-full py-3 bg-purple-700 text-white rounded-lg hover:bg-purple-800 transition">Get Started</button>
                </div>
                <div class="pricing-card bg-white p-8 rounded-lg shadow-lg transform scale-105">
                    <div class="bg-purple-700 text-white px-3 py-1 rounded-full text-sm inline-block mb-4">POPULAR</div>
                    <h3 class="text-2xl font-bold mb-2">Professional</h3>
                    <p class="text-gray-600 mb-6">Best for growing businesses</p>
                    <div class="space-y-3 mb-8">
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Unlimited products</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Multiple payment gateways</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Advanced analytics</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Custom domain support</span>
                        </div>
                    </div>
                    <button class="w-full py-3 bg-purple-700 text-white rounded-lg hover:bg-purple-800 transition">Get Started</button>
                </div>
                <div class="pricing-card bg-white p-8 rounded-lg shadow-lg">
                    <h3 class="text-2xl font-bold mb-2">Enterprise</h3>
                    <p class="text-gray-600 mb-6">For large-scale operations</p>
                    <div class="space-y-3 mb-8">
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Custom features & integrations</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Priority support</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Advanced reporting</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-green-500 mr-2">✔</span>
                            <span>Dedicated account manager</span>
                        </div>
                    </div>
                    <button class="w-full py-3 bg-purple-700 text-white rounded-lg hover:bg-purple-800 transition">Contact Sales</button>
                </div>
            </div>
            <div class="text-center mt-8">
                <button class="text-purple-700 font-semibold hover:underline">👉 View Pricing</button>
            </div>
        </div>
    </section>

    <!-- Consultation CTA -->
    <section class="py-16 gradient-bg text-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold mb-4">Free Store Consultation</h2>
            <p class="mb-6">Not sure how to start your e-commerce journey?</p>
            <p class="mb-8 max-w-2xl mx-auto">Get a FREE Store Consultation and discover:</p>
            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-4 max-w-4xl mx-auto mb-8">
                <div class="bg-white/10 p-4 rounded-lg">
                    <p>The best store setup for your business</p>
                </div>
                <div class="bg-white/10 p-4 rounded-lg">
                    <p>Product & pricing strategies</p>
                </div>
                <div class="bg-white/10 p-4 rounded-lg">
                    <p>Tools to increase conversions</p>
                </div>
                <div class="bg-white/10 p-4 rounded-lg">
                    <p>Growth strategies to scale your store</p>
                </div>
            </div>
            <button class="px-8 py-4 bg-white text-purple-700 rounded-lg font-semibold hover-scale">👉 Request Free Consultation</button>
        </div>
    </section>

    <!-- Key Features Grid -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">Key Platform Features</h2>
            <div class="grid md:grid-cols-4 gap-6 max-w-4xl mx-auto">
                <div class="text-center">
                    <div class="text-3xl mb-3">📱</div>
                    <p class="text-gray-700">Mobile-responsive design</p>
                </div>
                <div class="text-center">
                    <div class="text-3xl mb-3">🔍</div>
                    <p class="text-gray-700">SEO-friendly pages</p>
                </div>
                <div class="text-center">
                    <div class="text-3xl mb-3">🔒</div>
                    <p class="text-gray-700">Secure checkout system</p>
                </div>
                <div class="text-center">
                    <div class="text-3xl mb-3">⚡</div>
                    <p class="text-gray-700">Fast loading performance</p>
                </div>
                <div class="text-center">
                    <div class="text-3xl mb-3">👥</div>
                    <p class="text-gray-700">Customer management tools</p>
                </div>
                <div class="text-center">
                    <div class="text-3xl mb-3">🎫</div>
                    <p class="text-gray-700">Discount & coupon management</p>
                </div>
                <div class="text-center">
                    <div class="text-3xl mb-3">📊</div>
                    <p class="text-gray-700">Detailed sales & order reports</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="max-w-2xl mx-auto text-center">
                <h2 class="text-4xl font-bold mb-6 text-gray-800">Contact Us</h2>
                <p class="text-lg text-gray-600 mb-8">Let's build your online store—professionally and efficiently.</p>
                <div class="space-y-4">
                    <div class="flex items-center justify-center space-x-3">
                        <span class="text-2xl">📧</span>
                        <span class="text-gray-700">Email: support@etizara.com</span>
                    </div>
                    <div class="flex items-center justify-center space-x-3">
                        <span class="text-2xl">📞</span>
                        <span class="text-gray-700">Phone: +880-XXXXXXXXXX</span>
                    </div>
                    <div class="flex items-center justify-center space-x-3">
                        <span class="text-2xl">🌐</span>
                        <span class="text-gray-700">Location: Bangladesh</span>
                    </div>
                </div>
                <button class="mt-8 px-8 py-4 bg-purple-700 text-white rounded-lg font-semibold hover:bg-purple-800 transition">Get In Touch</button>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="text-center">
                <div class="text-2xl font-bold mb-4">eTizara</div>
                <p class="text-gray-400 mb-4">Build. Sell. Scale Online.</p>
                <div class="flex justify-center space-x-6 mb-8">
                    <a href="#" class="text-gray-400 hover:text-white transition">Terms</a>
                    <a href="#" class="text-gray-400 hover:text-white transition">Privacy</a>
                    <a href="#" class="text-gray-400 hover:text-white transition">Support</a>
                    <a href="#" class="text-gray-400 hover:text-white transition">Blog</a>
                </div>
                <p class="text-gray-400">© 2024 eTizara. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Navbar background on scroll
        window.addEventListener('scroll', function() {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('shadow-lg');
            } else {
                navbar.classList.remove('shadow-lg');
            }
        });

        // Mobile menu toggle
        document.getElementById('mobile-menu').addEventListener('click', function() {
            // Mobile menu implementation
        });
    </script>
</body>
</html>
