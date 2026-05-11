# tollss22.github.io
pranasatya.projeck
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prana Satya | Premium Rattan Furniture Indonesia</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700&family=Playfair+Display:wght@700&display=swap');
        
        :root {
            --brand-primary: #4A3728; /* Deep Wood */
            --brand-secondary: #C19A6B; /* Golden Rattan */
            --brand-accent: #F5F2ED; /* Light Sand */
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            scroll-behavior: smooth;
        }

        h1, h2, h3 {
            font-family: 'Playfair Display', serif;
        }

        .hero-gradient {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.3));
        }

        .nav-scrolled {
            background: white;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .product-card {
            transition: all 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-10px);
        }

        .product-image-container {
            overflow: hidden;
            position: relative;
        }

        .product-image-container img {
            transition: transform 0.5s ease;
        }

        .product-card:hover img {
            transform: scale(1.1);
        }

        .category-badge {
            background: rgba(193, 154, 107, 0.1);
            color: #C19A6B;
        }
    </style>
</head>
<body class="bg-white text-gray-800">

    <!-- Navigation -->
    <nav id="navbar" class="fixed w-full z-50 transition-all duration-300 py-4 px-6 md:px-12 flex justify-between items-center bg-white/90 backdrop-blur-sm border-b border-gray-100">
        <div class="flex items-center space-x-2">
            <div class="h-10 w-auto">
                <svg viewBox="0 0 100 100" class="h-full fill-current text-[#4A3728]">
                    <path d="M40 30h20c11 0 20 9 20 20s-9 20-20 20H40V30zm10 10v20h10c5.5 0 10-4.5 10-10s-4.5-10-10-10H50zM35 30v40h5V30h-5z"/>
                </svg>
            </div>
            <span class="text-xl font-bold tracking-wider uppercase text-[#4A3728]">Prana Satya</span>
        </div>

        <div class="hidden md:flex space-x-8 font-medium">
            <a href="#home" class="hover:text-[#C19A6B] transition">Beranda</a>
            <a href="#koleksi" class="hover:text-[#C19A6B] transition">Produk Kami</a>
            <a href="#layanan" class="hover:text-[#C19A6B] transition">Layanan</a>
            <a href="#kontak" class="hover:text-[#C19A6B] transition">Kontak</a>
        </div>

        <div class="flex items-center space-x-4">
            <a href="https://wa.me/6289652757547" class="bg-[#4A3728] text-white px-5 py-2 rounded-full text-sm font-semibold hover:bg-[#C19A6B] transition duration-300">
                Inquiry Sekarang
            </a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative h-[80vh] flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1540518614846-7eded433c457?auto=format&fit=crop&q=80&w=2000" alt="Koleksi Rotan Prana Satya" class="w-full h-full object-cover">
            <div class="absolute inset-0 hero-gradient"></div>
        </div>
        
        <div class="relative z-10 text-center text-white px-4 max-w-4xl">
            <h1 class="text-5xl md:text-6xl mb-6">Katalog Produk Lengkap</h1>
            <p class="text-lg md:text-xl opacity-90 font-light">Jelajahi berbagai pilihan furnitur rotan sintetis dan alami yang dirancang khusus untuk ketahanan dan estetika tinggi.</p>
        </div>
    </section>

    <!-- Full Product Catalog -->
    <section id="koleksi" class="py-24 bg-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16">
                <span class="text-[#C19A6B] font-bold tracking-widest uppercase text-sm">Katalog 2024</span>
                <h2 class="text-4xl mt-2">Seluruh Koleksi Kami</h2>
                <p class="text-gray-500 mt-4 max-w-2xl mx-auto">Dari area santai keluarga hingga fasilitas komersial hotel dan resort, kami menyediakan solusi furnitur rotan terlengkap.</p>
            </div>

            <!-- Category Filter Tabs (Visual Only) -->
            <div class="flex flex-wrap justify-center gap-4 mb-12">
                <button class="bg-[#4A3728] text-white px-6 py-2 rounded-full text-sm font-semibold">Semua</button>
                <button class="border border-gray-200 text-gray-600 px-6 py-2 rounded-full text-sm hover:border-[#C19A6B] transition">Outdoor</button>
                <button class="border border-gray-200 text-gray-600 px-6 py-2 rounded-full text-sm hover:border-[#C19A6B] transition">Indoor</button>
                <button class="border border-gray-200 text-gray-600 px-6 py-2 rounded-full text-sm hover:border-[#C19A6B] transition">Sintetis</button>
                <button class="border border-gray-200 text-gray-600 px-6 py-2 rounded-full text-sm hover:border-[#C19A6B] transition">Alami</button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
                
                <!-- 1. Sofa Set / Living Set -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1519947486511-46149fa0a254?auto=format&fit=crop&q=80&w=800" alt="Sofa Set Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">LIVING SET</span>
                        <h3 class="text-xl mt-3 mb-2">Modern Rattan Sofa Set</h3>
                        <p class="text-gray-500 text-sm mb-6">Paduan anyaman sintetis dengan cushion premium yang tahan air.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 2. Dining Set -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1541123356219-284ebe98ae3b?auto=format&fit=crop&q=80&w=800" alt="Dining Set Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">DINING SET</span>
                        <h3 class="text-xl mt-3 mb-2">Elegant Rattan Dining</h3>
                        <p class="text-gray-500 text-sm mb-6">Set meja makan 6 kursi dengan rangka aluminium kokoh.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 3. Lounger / Poolside -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1590073844006-3a78a7e4b2d3?auto=format&fit=crop&q=80&w=800" alt="Lounger Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">POOL SIDE</span>
                        <h3 class="text-xl mt-3 mb-2">Luxury Sun Lounger</h3>
                        <p class="text-gray-500 text-sm mb-6">Kursi santai tepi kolam dengan sandaran yang dapat diatur.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 4. Hanging Chair -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1581539250439-c96689b516dd?auto=format&fit=crop&q=80&w=800" alt="Kursi Gantung Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">ACCENT CHAIR</span>
                        <h3 class="text-xl mt-3 mb-2">Egg Hanging Chair</h3>
                        <p class="text-gray-500 text-sm mb-6">Ikonik dan nyaman, memberikan sentuhan seni pada ruangan.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 5. Bar Set -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1538688543417-3604f3780c86?auto=format&fit=crop&q=80&w=800" alt="Bar Set Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">BAR SET</span>
                        <h3 class="text-xl mt-3 mb-2">Rattan Bar Stool & Table</h3>
                        <p class="text-gray-500 text-sm mb-6">Desain tinggi yang ramping, cocok untuk kafe atau bar rumah.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 6. Cabinet & Storage -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1617103996702-96ff29b1c467?auto=format&fit=crop&q=80&w=800" alt="Kabinet Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">STORAGE</span>
                        <h3 class="text-xl mt-3 mb-2">Natural Rattan Cabinet</h3>
                        <p class="text-gray-500 text-sm mb-6">Penyimpanan estetik dengan anyaman rotan alami yang bernapas.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 7. Garden Set / Patio -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1600210492493-09449159adbb?auto=format&fit=crop&q=80&w=800" alt="Garden Set Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">OUTDOOR SET</span>
                        <h3 class="text-xl mt-3 mb-2">Bistro Patio Set</h3>
                        <p class="text-gray-500 text-sm mb-6">Set meja kecil dengan 2 kursi untuk balkon atau taman kecil.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 8. Daybed -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1544161515-4af65f5a8baf?auto=format&fit=crop&q=80&w=800" alt="Daybed Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">RELAXATION</span>
                        <h3 class="text-xl mt-3 mb-2">Luxury Rattan Daybed</h3>
                        <p class="text-gray-500 text-sm mb-6">Tempat tidur siang luar ruangan dengan kanopi pelindung panas.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

                <!-- 9. Accessories -->
                <div class="product-card group bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-sm">
                    <div class="product-image-container aspect-[4/3]">
                        <img src="https://images.unsplash.com/photo-1594026112284-02bb6f3352fe?auto=format&fit=crop&q=80&w=800" alt="Aksesoris Rotan" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6 text-center">
                        <span class="category-badge px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-tighter">ACCESSORIES</span>
                        <h3 class="text-xl mt-3 mb-2">Decor & Lamps</h3>
                        <p class="text-gray-500 text-sm mb-6">Lampu gantung dan keranjang anyaman untuk mempercantik interior.</p>
                        <a href="https://wa.me/6289652757547" class="block w-full py-3 border border-[#4A3728] text-[#4A3728] font-bold rounded-lg hover:bg-[#4A3728] hover:text-white transition">Detail Produk</a>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Services / Layanan Section -->
    <section id="layanan" class="py-24 bg-[#4A3728] text-white">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center gap-16">
                <div class="md:w-1/2">
                    <img src="https://images.unsplash.com/photo-1586023492125-27b2c045efd7?auto=format&fit=crop&q=80&w=1200" alt="Layanan Prana Satya" class="rounded-2xl shadow-2xl">
                </div>
                <div class="md:w-1/2">
                    <span class="text-[#C19A6B] font-bold uppercase tracking-widest text-sm">Kemampuan Produksi</span>
                    <h2 class="text-4xl mt-2 mb-8 leading-tight">Solusi Furnitur Skala Besar</h2>
                    <div class="space-y-6">
                        <div class="flex gap-4">
                            <i class="fas fa-hotel text-[#C19A6B] text-2xl mt-1"></i>
                            <div>
                                <h4 class="text-xl font-bold">Proyek Hotel & Resort</h4>
                                <p class="opacity-70">Suplai furnitur kamar dan area publik dengan standar durabilitas komersial.</p>
                            </div>
                        </div>
                        <div class="flex gap-4">
                            <i class="fas fa-pencil-ruler text-[#C19A6B] text-2xl mt-1"></i>
                            <div>
                                <h4 class="text-xl font-bold">Custom Desain (OEM)</h4>
                                <p class="opacity-70">Kami dapat memproduksi furnitur berdasarkan gambar teknis atau desain dari Anda.</p>
                            </div>
                        </div>
                        <div class="flex gap-4">
                            <i class="fas fa-ship text-[#C19A6B] text-2xl mt-1"></i>
                            <div>
                                <h4 class="text-xl font-bold">Layanan Ekspor Global</h4>
                                <p class="opacity-70">Pengaturan logistik profesional untuk pengiriman LCL maupun FCL ke seluruh dunia.</p>
                            </div>
                        </div>
                    </div>
                    <a href="https://wa.me/6289652757547" class="mt-10 inline-block bg-[#C19A6B] text-white px-8 py-3 rounded-lg font-bold hover:scale-105 transition">Konsultasi Proyek</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="kontak" class="bg-white border-t border-gray-100 pt-24 pb-12">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
                <!-- Brand Info -->
                <div class="md:col-span-1">
                    <div class="flex items-center space-x-2 mb-6">
                        <div class="h-8 w-auto">
                            <svg viewBox="0 0 100 100" class="h-full fill-current text-[#4A3728]">
                                <path d="M40 30h20c11 0 20 9 20 20s-9 20-20 20H40V30zm10 10v20h10c5.5 0 10-4.5 10-10s-4.5-10-10-10H50zM35 30v40h5V30h-5z"/>
                            </svg>
                        </div>
                        <span class="text-xl font-bold text-[#4A3728]">Prana Satya</span>
                    </div>
                    <p class="text-gray-500 text-sm leading-relaxed mb-6">
                        Produsen tangan pertama furnitur rotan kualitas ekspor. Dari jantung industri rotan Cirebon untuk dunia.
                    </p>
                    <div class="flex space-x-4">
                        <a href="https://instagram.com/pranasatya.id" class="text-gray-400 hover:text-[#C19A6B] transition text-xl"><i class="fab fa-instagram"></i></a>
                        <a href="https://wa.me/6289652757547" class="text-gray-400 hover:text-[#25D366] transition text-xl"><i class="fab fa-whatsapp"></i></a>
                    </div>
                </div>

                <!-- Fast Links -->
                <div>
                    <h4 class="text-lg font-bold mb-6">Produk</h4>
                    <ul class="space-y-4 text-sm text-gray-500">
                        <li><a href="#" class="hover:text-[#C19A6B]">Sofa Set</a></li>
                        <li><a href="#" class="hover:text-[#C19A6B]">Dining Set</a></li>
                        <li><a href="#" class="hover:text-[#C19A6B]">Sun Lounger</a></li>
                        <li><a href="#" class="hover:text-[#C19A6B]">Bar Furniture</a></li>
                    </ul>
                </div>

                <!-- Company -->
                <div>
                    <h4 class="text-lg font-bold mb-6">Perusahaan</h4>
                    <ul class="space-y-4 text-sm text-gray-500">
                        <li><a href="#tentang" class="hover:text-[#C19A6B]">Tentang Kami</a></li>
                        <li><a href="#layanan" class="hover:text-[#C19A6B]">Layanan Proyek</a></li>
                        <li><a href="#" class="hover:text-[#C19A6B]">Katalog PDF</a></li>
                        <li><a href="#" class="hover:text-[#C19A6B]">FAQ</a></li>
                    </ul>
                </div>

                <!-- Contact Info -->
                <div>
                    <h4 class="text-lg font-bold mb-6">Kontak</h4>
                    <ul class="space-y-4 text-sm text-gray-500">
                        <li class="flex items-center space-x-3">
                            <i class="fas fa-phone text-[#C19A6B]"></i>
                            <span>+62 89652757547</span>
                        </li>
                        <li class="flex items-center space-x-3">
                            <i class="fas fa-envelope text-[#C19A6B]"></i>
                            <span>pranasatya.id@gmail.com</span>
                        </li>
                        <li class="flex items-start space-x-3">
                            <i class="fas fa-map-marker-alt text-[#C19A6B] mt-1"></i>
                            <span>Cirebon, Jawa Barat, Indonesia</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="border-t border-gray-100 pt-8 text-center text-gray-400 text-xs">
                <p>&copy; 2024 Prana Satya Indonesia. Seluruh hak cipta dilindungi.</p>
            </div>
        </div>
    </footer>

    <!-- Floating WhatsApp -->
    <a href="https://wa.me/6289652757547" class="fixed bottom-6 right-6 z-50 bg-[#25D366] text-white w-14 h-14 rounded-full flex items-center justify-center text-2xl shadow-xl hover:scale-110 transition duration-300">
        <i class="fab fa-whatsapp"></i>
    </a>

    <script>
        window.onscroll = function() {
            var navbar = document.getElementById("navbar");
            if (window.pageYOffset > 50) {
                navbar.classList.add("nav-scrolled");
                navbar.classList.remove("py-4");
                navbar.classList.add("py-2");
            } else {
                navbar.classList.remove("nav-scrolled");
                navbar.classList.add("py-4");
                navbar.classList.remove("py-2");
            }
        };
    </script>
</body>
</html>
