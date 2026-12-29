<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0284C7">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-title" content="Djorou Express">
    <title>Djorou Express — Livraison & Commandes à N'Djamena</title>
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%230369A1'/%3E%3Cstop offset='100%25' stop-color='%230EA5E9'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='64' height='64' rx='16' fill='url(%23g)'/%3E%3Cpath d='M18 14h15c11.5 0 19 7.2 19 18s-7.5 18-19 18H18V14zm10 9v18h5c6.2 0 10-3.7 10-9s-3.8-9-10-9h-5z' fill='%23ffffff'/%3E%3C/svg%3E">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif; background-color: #dbeafe; -webkit-tap-highlight-color: transparent; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .bg-sky-djorou { background: linear-gradient(135deg, #0369A1 0%, #0284C7 55%, #0EA5E9 100%); }
        .fade-in { animation: fadeIn 0.2s ease-out forwards; }
        .slide-up { animation: slideUp 0.26s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
    </style>
</head>
<body class="text-slate-900">
    <div id="app" class="max-w-md mx-auto min-h-screen bg-[#F8FAFC] shadow-2xl relative overflow-x-hidden pb-28">
        <!-- En-tête bleu ciel (structure image 2) -->
        <header class="bg-sky-djorou text-white px-4 pt-4 pb-4 sticky top-0 z-30 shadow-md">
            <div class="flex items-center justify-between mb-3.5">
                <button onclick="switchTab('accueil')" class="flex items-center gap-2.5 text-left">
                    <div class="w-9 h-9 rounded-xl bg-white text-[#0284C7] font-extrabold text-xl flex items-center justify-center shadow">D</div>
                    <div class="leading-none">
                        <span class="text-[21px] font-extrabold tracking-tight block">Djorou Express</span>
                        <span class="text-[9px] font-semibold uppercase tracking-wider text-sky-100">N'Djamena • +235 66 19 77 66</span>
                    </div>
                </button>
                <div class="flex items-center gap-2">
                    <button onclick="openSupportModal()" class="text-[11px] font-bold bg-white/15 hover:bg-white/25 px-2.5 py-1 rounded-full">WhatsApp</button>
                    <button onclick="openCartDrawer()" class="p-1.5 hover:bg-white/15 rounded-full relative" title="Panier">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"></path></svg>
                        <span id="cart-badge" class="hidden absolute -top-0.5 -right-0.5 bg-sky-950 text-white text-[10px] font-bold min-w-[18px] h-[18px] rounded-full flex items-center justify-center px-1">0</span>
                    </button>
                </div>
            </div>

            <div class="flex items-center gap-3">
                <button onclick="switchTab('admin')" class="w-10 h-10 rounded-full bg-sky-950 border-2 border-white text-white font-extrabold text-sm shrink-0" title="Admin">D</button>
                <div class="flex-1 relative">
                    <input type="text" id="global-search" oninput="handleSearch(this.value)" placeholder="Que voulez-vous manger ?"
                        class="w-full h-11 rounded-full bg-white text-slate-800 placeholder-slate-400 pl-4 pr-10 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-white/60">
                    <svg class="w-5 h-5 text-slate-400 absolute right-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"></path></svg>
                </div>
            </div>
        </header>

        <!-- Barre d'adresse -->
        <button onclick="openAddressModal()" class="w-full bg-white border-b border-slate-200/80 px-4 py-3 flex items-center justify-between text-left">
            <div class="flex items-center gap-2 truncate">
                <span class="text-[#0284C7] font-bold">📍</span>
                <span class="text-sm font-bold text-slate-900">Où livrer ?</span>
                <span id="current-address-display" class="text-sm font-bold text-[#0284C7] truncate">Ajouter une adresse</span>
            </div>
            <span class="text-[#0284C7] font-bold">›</span>
        </button>

        <!-- Vue Accueil -->
        <main id="view-accueil" class="fade-in">
            <!-- 3 cartes photo verticales -->
            <section class="px-4 pt-4 pb-2">
                <div class="grid grid-cols-3 gap-2.5">
                    <button onclick="openReserveModal()" class="relative h-44 rounded-2xl overflow-hidden text-left group shadow-sm">
                        <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=500&q=80" onerror="this.src='https://placehold.co/300x450/0369a1/ffffff?text=Reserver'" alt="Réserver" class="w-full h-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-t from-slate-950/85 via-slate-900/20 to-transparent"></div>
                        <div class="absolute top-2.5 left-2.5 w-9 h-9 rounded-full bg-sky-djorou border-2 border-white text-white flex items-center justify-center text-sm shadow">📅</div>
                        <div class="absolute bottom-2.5 left-2.5 right-2 text-white">
                            <p class="font-bold text-[15px] leading-tight">Réserver</p>
                            <p class="text-[11px] text-white/90">Une table</p>
                        </div>
                    </button>
                    <button onclick="openGroceryModal()" class="relative h-44 rounded-2xl overflow-hidden text-left group shadow-sm">
                        <img src="https://images.unsplash.com/photo-1542838132-92c53300491e?auto=format&fit=crop&w=500&q=80" onerror="this.src='https://placehold.co/300x450/0284c7/ffffff?text=Courses'" alt="Courses" class="w-full h-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-t from-slate-950/85 via-slate-900/20 to-transparent"></div>
                        <div class="absolute top-2.5 left-2.5 w-9 h-9 rounded-full bg-sky-djorou border-2 border-white text-white flex items-center justify-center text-sm shadow">🛒</div>
                        <div class="absolute bottom-2.5 left-2.5 right-2 text-white">
                            <p class="font-bold text-[15px] leading-tight">Courses</p>
                            <p class="text-[11px] text-white/90">Épicerie livrée</p>
                        </div>
                    </button>
                    <button onclick="openParcelModal()" class="relative h-44 rounded-2xl overflow-hidden text-left group shadow-sm ring-2 ring-[#0EA5E9]/40">
                        <img src="https://images.unsplash.com/photo-1616401784845-180882ba9ba8?auto=format&fit=crop&w=500&q=80" onerror="this.src='https://placehold.co/300x450/0ea5e9/ffffff?text=Colis'" alt="Colis" class="w-full h-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-t from-slate-950/85 via-slate-900/20 to-transparent"></div>
                        <div class="absolute top-2.5 left-2.5 w-9 h-9 rounded-full bg-sky-djorou border-2 border-white text-white flex items-center justify-center text-sm shadow">📦</div>
                        <div class="absolute bottom-2.5 left-2.5 right-2 text-white">
                            <p class="font-bold text-[15px] leading-tight">Colis</p>
                            <p class="text-[11px] text-white/90">Envoyer en ville</p>
                        </div>
                    </button>
                </div>
            </section>

            <!-- Catégories avec vignettes -->
            <section class="pt-5">
                <div class="px-4 flex items-center justify-between mb-3">
                    <h2 class="text-xl font-extrabold text-slate-900 tracking-tight">Envie de quoi ?</h2>
                    <button id="clear-cat-btn" onclick="selectCategory(null)" class="hidden text-xs font-bold text-[#0284C7]">Tout afficher</button>
                </div>
                <div id="categories-row" class="flex gap-3 overflow-x-auto no-scrollbar px-4 pb-2"></div>
            </section>

            <!-- Restaurants -->
            <section class="pt-5 px-4">
                <h2 class="text-xl font-extrabold text-slate-900 tracking-tight mb-3">Restaurants à N'Djamena</h2>
                <div class="flex gap-2 overflow-x-auto no-scrollbar pb-4">
                    <button onclick="setFilter('all')" data-filter="all" class="filter-pill px-4 py-2 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap bg-sky-djorou text-white shadow-sm">Tous</button>
                    <button onclick="setFilter('open')" data-filter="open" class="filter-pill px-4 py-2 rounded-full text-xs sm:text-sm font-semibold whitespace-nowrap bg-slate-200/70 text
