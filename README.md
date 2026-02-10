v<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pause & Savor Café</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap');
        body { font-family: 'Poppins', sans-serif; scroll-behavior: smooth; }
        
        #loader {
            position: fixed; inset: 0; z-index: 9999; background: #fff;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
        }
        .spinner {
            width: 60px; height: 60px; border: 6px solid #f3f3f3;
            border-top: 6px solid #8B4513; border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        @media print {
            .no-print { display: none; }
            #receipt-print { display: block !important; }
            body { background: white; }
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800">

    <div id="loader">
        <div class="spinner"></div>
        <p class="mt-4 font-semibold text-amber-900">Brewing your experience...</p>
    </div>

    <nav class="bg-white shadow-md sticky top-0 z-50 p-4">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-2xl font-bold text-amber-900">Pause & Savor Café</h1>
            <div class="space-x-6 hidden md:flex">
                <a href="#home" class="hover:text-amber-600">Home</a>
                <a href="#menu" class="hover:text-amber-600">Menu</a>
                <a href="#cart" class="hover:text-amber-600 font-bold">🛒 Cart (<span id="cart-count">0</span>)</a>
            </div>
        </div>
    </nav>

    <header id="home" class="h-[50vh] flex items-center justify-center bg-cover bg-center text-white relative" style="background-image: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1507133750040-4a8f5700e35f?auto=format&fit=crop&w=1200');">
        <div class="text-center px-4">
            <h2 class="text-5xl font-bold mb-4">Pause & Savor</h2>
            <p class="text-sm opacity-90 mb-8 italic">📍 TS Cruz Almanza Dos, Camia Street Blk 16 Lot 17</p>
            <a href="#menu" class="bg-amber-700 hover:bg-amber-800 px-10 py-3 rounded-full font-semibold transition shadow-lg">View Full Menu</a>
        </div>
    </header>

    <section id="menu" class="container mx-auto py-12 px-4">
        <div class="flex justify-center flex-wrap gap-3 mb-12">
            <button onclick="showCategory('coffee')" class="bg-amber-800 text-white px-8 py-2 rounded-full shadow hover:bg-amber-900 transition">☕ Coffee</button>
            <button onclick="showCategory('pastries')" class="bg-amber-800 text-white px-8 py-2 rounded-full shadow hover:bg-amber-900 transition">🥐 Pastries</button>
            <button onclick="showCategory('cakes')" class="bg-amber-800 text-white px-8 py-2 rounded-full shadow hover:bg-amber-900 transition">🍰 Cakes</button>
        </div>

        <div id="product-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"></div>
    </section>

    <section id="cart" class="bg-stone-200 py-16 px-4">
        <div class="container mx-auto max-w-6xl grid lg:grid-cols-3 gap-8">
            <div class="lg:col-span-2 bg-white p-6 rounded-2xl shadow-sm">
                <h3 class="text-2xl font-bold mb-6 border-b pb-2">Order Summary</h3>
                <div id="cart-items" class="space-y-4 mb-6">
                    <p class="text-gray-400 italic text-center">Nothing here yet. Pick something delicious!</p>
                </div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-sm h-fit sticky top-24">
                <h3 class="text-xl font-bold mb-4 border-b pb-2">Checkout Details</h3>
                <div class="space-y-3 mb-6">
                    <div class="flex justify-between"><span>Subtotal:</span> <span id="subtotal">₱0.00</span></div>
                    <div class="flex justify-between text-xs text-gray-500"><span>12% VAT Included:</span> <span id="tax">₱0.00</span></div>
                    <div class="flex justify-between font-bold text-xl text-amber-900 border-t pt-2"><span>Total:</span> <span id="total">₱0.00</span></div>
                </div>
                <div class="space-y-4">
                    <textarea id="address" rows="2" class="w-full border rounded-lg p-2 text-sm" placeholder="Full Delivery Address..."></textarea>
                    <select id="payment" class="w-full border rounded-lg p-2 text-sm bg-gray-50">
                        <option value="GCash">GCash</option>
                        <option value="Maya">Maya</option>
                        <option value="Credit Card">Credit Card</option>
                        <option value="C
