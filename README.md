# BlueCore
Energy Company website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CoreBlue - Modern Energy Solutions</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700&display=swap');
        
        body {
            font-family: 'Montserrat', sans-serif;
            scroll-behavior: smooth;
        }
        
        .hero-gradient {
            background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 100%);
        }
        
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        
        .transition-all {
            transition: all 0.3s ease;
        }
        
        .contact-form input:focus, .contact-form textarea:focus {
            outline: none;
            box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.5);
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="bg-white shadow-lg sticky top-0 z-50">
        <div class="max-w-6xl mx-auto px-4">
            <div class="flex justify-between">
                <div class="flex space-x-7">
                    <div>
                        <a href="#" class="flex items-center py-4 px-2">
                            <span class="text-2xl font-bold text-blue-800">Core<span class="text-blue-600">Blue</span></span>
                        </a>
                    </div>
                </div>
                <div class="hidden md:flex items-center space-x-1">
                    <a href="#home" class="py-4 px-3 text-gray-700 hover:text-blue-500 transition-all">Home</a>
                    <a href="#about" class="py-4 px-3 text-gray-700 hover:text-blue-500 transition-all">About</a>
                    <a href="#services" class="py-4 px-3 text-gray-700 hover:text-blue-500 transition-all">Services</a>
                    <a href="#projects" class="py-4 px-3 text-gray-700 hover:text-blue-500 transition-all">Projects</a>
                    <a href="#contact" class="py-4 px-3 text-gray-700 hover:text-blue-500 transition-all">Contact</a>
                </div>
                <div class="md:hidden flex items-center">
                    <button class="outline-none mobile-menu-button">
                        <svg class="w-6 h-6 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
        <div class="hidden mobile-menu">
            <ul>
                <li><a href="#home" class="block text-sm px-2 py-4 hover:bg-blue-500 hover:text-white transition-all">Home</a></li>
                <li><a href="#about" class="block text-sm px-2 py-4 hover:bg-blue-500 hover:text-white transition-all">About</a></li>
                <li><a href="#services" class="block text-sm px-2 py-4 hover:bg-blue-500 hover:text-white transition-all">Services</a></li>
                <li><a href="#projects" class="block text-sm px-2 py-4 hover:bg-blue-500 hover:text-white transition-all">Projects</a></li>
                <li><a href="#contact" class="block text-sm px-2 py-4 hover:bg-blue-500 hover:text-white transition-all">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero-gradient text-white py-20">
        <div class="container mx-auto px-6 text-center">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-10 md:mb-0">
                    <h1 class="text-4xl md:text-5xl font-bold mb-6">Powering the Future with <span class="text-blue-200">Sustainable</span> Energy</h1>
                    <p class="text-xl mb-8 opacity-90">CoreBlue delivers innovative energy solutions for businesses and communities, reducing costs while protecting our planet.</p>
                    <div class="flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-4">
                        <a href="#services" class="bg-white text-blue-800 px-6 py-3 rounded-lg font-semibold hover:bg-blue-100 transition-all">Our Services</a>
                        <a href="#contact" class="bg-transparent border-2 border-white px-6 py-3 rounded-lg font-semibold hover:bg-white hover:text-blue-800 transition-all">Contact Us</a>
                    </div>
                </div>
                <div class="md:w-1/2">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/c9793ac1-0a42-42f1-a61e-71c64d48d4e3.png" alt="Solar panels and wind turbines in a green field with blue sky background representing clean energy solutions" class="rounded-lg shadow-xl">
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-16 bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-800 mb-4">About CoreBlue</h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0 pr-0 md:pr-10">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/1159c3cd-b304-4f58-8f1b-7d7602e10e94.png" alt="CoreBlue team members on a construction site reviewing plans for a solar energy project" class="rounded-lg shadow-md">
                </div>
                <div class="md:w-1/2">
                    <h3 class="text-2xl font-semibold text-gray-800 mb-4">Our Mission</h3>
                    <p class="text-gray-600 mb-6">At CoreBlue, we're committed to accelerating the transition to sustainable energy through innovative solutions that reduce costs, increase efficiency, and minimize environmental impact.</p>
                    
                    <h3 class="text-2xl font-semibold text-gray-800 mb-4">Our Story</h3>
                    <p class="text-gray-600 mb-4">Founded in 2015, CoreBlue has grown from a small startup to a leading energy solutions provider, serving clients across multiple industries. Our team of experts brings together decades of experience in energy engineering, project management, and sustainability consulting.</p>
                    
                    <div class="mt-8">
                        <div class="flex items-center mb-4">
                            <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center mr-4">
                                <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                                </svg>
                            </div>
                            <div>
                                <h4 class="text-lg font-semibold text-gray-800">10,000+</h4>
                                <p class="text-gray-600">Projects Completed</p>
                            </div>
                        </div>
                        <div class="flex items-center mb-4">
                            <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center mr-4">
                                <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"></path>
                                </svg>
                            </div>
                            <div>
                                <h4 class="text-lg font-semibold text-gray-800">150+</h4>
                                <p class="text-gray-600">Energy Experts</p>
                            </div>
                        </div>
                        <div class="flex items-center">
                            <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center mr-4">
                                <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z"></path>
                                </svg>
                            </div>
                            <div>
                                <h4 class="text-lg font-semibold text-gray-800">25M+</h4>
                                <p class="text-gray-600">Tons of CO2 Reduced</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-800 mb-4">Our Services</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Comprehensive energy solutions tailored to your business needs</p>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-
