<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0284C7">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-title" content="Djorou Express">
    <title>Djorou Express — Livraison & Commandes à N'Djamena</title>
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%230284C7'/%3E%3Cstop offset='100%25' stop-color='%2338BDF8'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='64' height='64' rx='16' fill='url(%23g)'/%3E%3Cpath d='M18 14h15c11.5 0 19 7.2 19 18s-7.5 18-19 18H18V14zm10 9v18h5c6.2 0 10-3.7 10-9s-3.8-9-10-9h-5z' fill='%23ffffff'/%3E%3C/svg%3E">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #dbeafe;
            -webkit-tap-highlight-color: transparent;
        }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .bg-sky-djorou {
            background: linear-gradient(135deg, #0369A1 0%, #0284C7 52%, #0EA5E9 100%);
        }
        .fade-in { animation: fadeIn 0.2s ease-out forwards; }
        .slide-up { animation: slideUp 0.26s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
    </style>
</head>
<body class="text-slate-900">
    <div id="app" class="max-w-md mx-auto min-h-screen bg-[#F0F9FF] shadow-2xl relative overflow-x-hidden pb-28">
        <!-- En-tête Bleu Ciel -->
        <header class="bg-sky-djorou text-white px-4 pt-4 pb-4 sticky top-0 z-30 shadow-md">
            <div class="flex items-center justify-between mb-3.5">
                <button onclick="switchTab('accueil')" class="flex items-center gap-2.5 text-left">
                    <div class="w-9 h-9 rounded-xl bg-white shadow flex items-center justify-center shrink-0">
                        <span class="text-[#0284C7] font-extrabold text-xl leading-none">D</span>
                    </div>
                    <div class="flex flex-col leading-none">
                        <span class="text-[20px] font-extrabold tracking-tight">Djorou Express</span>
                        <span class="text-[9px] font-semibold uppercase tracking-wider text-sky-100 mt-0.5">N'Djamena • +235 66 19 77 66</span>
                    </div>
                </button>
                <div class="flex items-center gap-2">
                    <button onclick="openSupportModal()" class="p-1.5 bg-white/15 hover:bg-white/25 rounded-full text-xs font-bold px-2.5">WhatsApp</button>
                    <button onclick="openCartDrawer()" class="p-1.5 bg-white/15 hover:bg-white/25 rounded-full relative">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"></path>
                        </svg>
                        <span id="cart-badge" class="hidden absolute -top-1 -right-1 bg-sky-950 text-white text-[10px] font-bold min-w-[18px] h-[18px] rounded-full flex items-center justify-center px-1">0</span>
                    </button>
                </div>
            </div>

            <div class="flex items-center gap-2.5">
                <button onclick="switchTab('admin')" class="w-10 h-10 rounded-full bg-sky-950 border-2 border-sky-200 text-white font-extrabold text-sm shrink-0">D</button>
                <div class="flex-1 relative">
                    <input type="text" id="global-search" oninput="handleSearch(this.value)" placeholder="Que voulez-vous manger ?"
                        class="w-full h-11 rounded-full bg-white text-slate-800 placeholder-slate-400 pl-4 pr-10 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-sky-300">
                    <svg class="w-5 h-5 text-sky-600 absolute right-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"></path>
                    </svg>
                </div>
            </div>
        </header>

        <!-- Barre d'adresse -->
        <button onclick="openAddressModal()" class="w-full bg-white border-b border-sky-100 px-4 py-3 flex items-center justify-between text-left">
            <div class="flex items-center gap-2 truncate">
                <span class="text-[#0284C7] font-bold">📍</span>
                <span class="text-sm font-bold text-slate-900">Où livrer ?</span>
                <span id="current-address-display" class="text-sm font-semibold text-[#0284C7] truncate">Ajouter une adresse</span>
            </div>
            <span class="text-[#0284C7] font-bold">›</span>
        </button>

        <!-- Accueil -->
        <main id="view-accueil" class="fade-in">
            <section class="px-4 pt-4 pb-2">
                <div class="grid grid-cols-3 gap-2.5">
                    <button onclick="openReserveModal()" class="h-36 rounded-2xl bg-sky-djorou text-white p-3 flex flex-col justify-between text-left shadow-sm">
                        <span class="w-8 h-8 rounded-full bg-white/20 flex items-center justify-center">📅</span>
                        <div><p class="font-bold text-sm">Réserver</p><p class="text-[11px] text-sky-100">Une table</p></div>
                    </button>
                    <button onclick="openGroceryModal()" class="h-36 rounded-2xl bg-gradient-to-br from-sky-500 to-cyan-500 text-white p-3 flex flex-col justify-between text-left shadow-sm">
                        <span class="w-8 h-8 rounded-full bg-white/20 flex items-center justify-center">🛒</span>
                        <div><p class="font-bold text-sm">Courses</p><p class="text-[11px] text-sky-50">Épicerie</p></div>
                    </button>
                    <button onclick="openParcelModal()" class="h-36 rounded-2xl bg-gradient-to-br from-sky-700 to-sky-500 text-white p-3 flex flex-col justify-between text-left shadow-sm ring-2 ring-sky-300">
                        <span class="w-8 h-8 rounded-full bg-white/20 flex items-center justify-center">📦</span>
                        <div><p class="font-bold text-sm">Colis</p><p class="text-[11px] text-sky-100">Calcul / km</p></div>
                    </button>
                </div>
            </section>

            <section class="pt-4">
                <h2 class="px-4 text-lg font-extrabold text-slate-900 mb-2.5">Envie de quoi ?</h2>
                <div id="categories-row" class="flex gap-2.5 overflow-x-auto no-scrollbar px-4 pb-2"></div>
            </section>

            <section class="pt-4 px-4">
                <h2 class="text-lg font-extrabold text-slate-900 mb-2.5">Restaurants à N'Djamena</h2>
                <div class="flex gap-2 overflow-x-auto no-scrollbar pb-3">
                    <button onclick="setFilter('all')" data-filter="all" class="filter-pill px-4 py-2 rounded-full text-xs font-bold bg-sky-djorou text-white">Tous</button>
                    <button onclick="setFilter('open')" data-filter="open" class="filter-pill px-4 py-2 rounded-full text-xs font-semibold bg-white text-sky-900 border border-sky-200">Ouverts</button>
                    <button onclick="setFilter('top')" data-filter="top" class="filter-pill px-4 py-2 rounded-full text-xs font-semibold bg-white text-sky-900 border border-sky-200">Mieux notés</button>
                    <button onclick="setFilter('fast')" data-filter="fast" class="filter-pill px-4 py-2 rounded-full text-xs font-semibold bg-white text-sky-900 border border-sky-200">30 min max</button>
                </div>
                <div id="restaurants-list" class="space-y-3"></div>
            </section>
        </main>

        <!-- Commandes -->
        <main id="view-commandes" class="hidden fade-in px-4 pt-5">
            <div class="flex items-center justify-between mb-3">
                <h2 class="text-lg font-extrabold text-slate-900">Mes commandes</h2>
                <button onclick="openParcelModal()" class="text-xs font-bold text-white bg-sky-djorou px-3 py-1.5 rounded-full">+ Colis</button>
            </div>
            <div id="orders-history-list" class="space-y-3"></div>
        </main>

        <!-- Admin -->
        <main id="view-admin" class="hidden fade-in px-4 pt-5 space-y-4">
            <div id="admin-lock-screen" class="bg-white rounded-2xl border border-sky-100 p-6 text-center space-y-3 shadow-sm">
                <h2 class="text-lg font-extrabold text-slate-900">Espace Admin (PIN : 1234)</h2>
                <input type="password" id="adminPinInput" maxlength="4" placeholder="••••" class="w-40 mx-auto block text-center tracking-[0.4em] text-xl font-bold px-3 py-2 rounded-xl border border-sky-200">
                <button onclick="unlockAdmin()" class="bg-sky-djorou text-white font-bold px-6 py-2.5 rounded-xl text-sm">Déverrouiller</button>
            </div>
            <div id="admin-dashboard" class="hidden space-y-3">
                <div class="bg-white rounded-2xl border border-sky-100 p-4 space-y-2.5 shadow-sm">
                    <div class="flex items-center justify-between">
                        <h3 class="font-extrabold text-sm text-slate-900">Grille tarifaire (FCFA)</h3>
                        <button onclick="lockAdmin()" class="text-xs font-bold text-sky-700">Verrouiller</button>
                    </div>
                    <div class="grid grid-cols-3 gap-2 text-xs">
                        <label class="space-y-1"><span>Base</span><input id="cfg-base" type="number" class="w-full px-2 py-1.5 rounded-lg border border-sky-200"></label>
                        <label class="space-y-1"><span>/ km</span><input id="cfg-km" type="number" class="w-full px-2 py-1.5 rounded-lg border border-sky-200"></label>
                        <label class="space-y-1"><span>Minimum</span><input id="cfg-min" type="number" class="w-full px-2 py-1.5 rounded-lg border border-sky-200"></label>
                    </div>
                    <button onclick="savePricingConfig()" class="w-full bg-sky-djorou text-white font-bold py-2 rounded-xl text-xs">Enregistrer les tarifs</button>
                </div>
                <div id="admin-orders-list" class="space-y-2.5"></div>
            </div>
        </main>

        <!-- Navigation flottante -->
        <nav class="fixed bottom-4 left-1/2 -translate-x-1/2 w-[92%] max-w-sm bg-white/95 backdrop-blur rounded-full shadow-lg border border-sky-100 p-1.5 flex items-center justify-between z-40">
            <button onclick="switchTab('accueil')" id="nav-accueil" class="px-4 py-2 rounded-full bg-sky-djorou text-white font-bold text-xs">Accueil</button>
            <button onclick="switchTab('commandes')" id="nav-commandes" class="px-4 py-2 rounded-full text-slate-600 font-semibold text-xs">Commandes</button>
            <button onclick="switchTab('admin')" id="nav-admin" class="px-4 py-2 rounded-full text-slate-600 font-semibold text-xs">Admin</button>
        </nav>

        <!-- Backdrop & Modales -->
        <div id="modal-backdrop" onclick="closeAllModals()" class="fixed inset-0 bg-slate-950/50 z-50 hidden"></div>

        <!-- Colis avec calcul par distance -->
        <div id="modal-parcel" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white rounded-t-3xl p-5 z-50 hidden slide-up max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-3">
                <h3 class="text-lg font-extrabold text-slate-900">📦 Colis — Calcul par distance</h3>
                <button onclick="closeAllModals()" class="w-8 h-8 rounded-full bg-sky-50 font-bold text-sky-800">✕</button>
            </div>
            <form onsubmit="submitParcel(event)" class="space-y-2.5">
                <input id="parcel-name" required placeholder="Votre nom" class="w-full px-3.5 py-2.5 rounded-xl border border-sky-200 text-sm">
                <input id="parcel-phone" required placeholder="Téléphone WhatsApp" class="w-full px-3.5 py-2.5 rounded-xl border border-sky-200 text-sm">
                <input id="parcel-pickup" required placeholder="Adresse de récupération" class="w-full px-3.5 py-2.5 rounded-xl border border-sky-200 text-sm">
                <input id="parcel-delivery" required placeholder="Adresse de livraison" class="w-full px-3.5 py-2.5 rounded-xl border border-sky-200 text-sm">
                <div class="flex gap-2">
                    <input id="parcel-km" type="number" step="0.1" min="0" value="3" oninput="updateParcelFeePreview()" placeholder="Distance (km)" class="flex-1 px-3.5 py-2.5 rounded-xl border border-sky-200 text-sm font-bold">
                    <button type="button" onclick="estimateGPSDistance()" class="px-3.5 py-2.5 rounded-xl bg-sky-100 text-sky-800 text-xs font-bold">GPS auto</button>
                </div>
                <div id="parcel-fee-preview" class="p-3 rounded-xl bg-sky-50 border border-sky-200 text-xs font-bold text-sky-900"></div>
                <button type="submit" class="w-full bg-sky-djorou text-white font-bold py-3 rounded-xl text-sm">Commander via WhatsApp</button>
            </form>
        </div>

        <!-- Panier -->
        <div id="modal-cart" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white rounded-t-3xl p-5 z-50 hidden slide-up max-h-[85vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-3">
                <h3 class="text-lg font-extrabold text-slate-900">Panier</h3>
                <button onclick="closeAllModals()" class="w-8 h-8 rounded-full bg-sky-50 font-bold text-sky-800">✕</button>
            </div>
            <div id="cart-items-container" class="space-y-2 mb-3"></div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Distance estimée (km)</label>
            <input id="cart-km" type="number" step="0.1" min="0" value="3" oninput="renderCart()" class="w-full px-3 py-2 rounded-xl border border-sky-200 text-sm font-bold mb-3">
            <div id="cart-summary" class="text-xs font-bold text-sky-900 bg-sky-50 p-3 rounded-xl mb-3"></div>
            <button onclick="checkoutCart()" class="w-full bg-[#25D366] text-white font-bold py-3 rounded-xl text-sm">Valider & Envoyer sur WhatsApp</button>
        </div>

        <!-- Adresse & Modales simples -->
        <div id="modal-address" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white rounded-t-3xl p-5 z-50 hidden slide-up">
            <h3 class="text-base font-extrabold mb-2">Quartier à N'Djamena</h3>
            <input id="custom-address-input" placeholder="Ex: Sabangali, Farcha, Chagoua..." class="w-full px-3.5 py-2.5 rounded-xl border border-sky-200 text-sm mb-2.5">
            <button onclick="saveCustomAddress()" class="w-full bg-sky-djorou text-white font-bold py-2.5 rounded-xl text-sm">Valider</button>
        </div>
        <div id="modal-menu" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white rounded-t-3xl p-5 z-50 hidden slide-up max-h-[85vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-3">
                <h3 id="menu-resto-name" class="text-lg font-extrabold"></h3>
                <button onclick="closeAllModals()" class="w-8 h-8 rounded-full bg-sky-50 font-bold text-sky-800">✕</button>
            </div>
            <div id="menu-items-list" class="space-y-2.5"></div>
        </div>
        <div id="modal-reserve" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white rounded-t-3xl p-5 z-50 hidden slide-up">
            <h3 class="text-base font-extrabold mb-2">Réserver une table</h3>
            <input id="res-contact" placeholder="Restaurant, date, heure, nom" class="w-full px-3.5 py-2.5 rounded-xl border border-sky-200 text-sm mb-2.5">
            <button onclick="submitSimpleWA('Réservation', document.getElementById('res-contact').value)" class="w-full bg-sky-djorou text-white font-bold py-2.5 rounded-xl text-sm">Envoyer sur WhatsApp</button>
        </div>
        <div id="modal-grocery" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white rounded-t-3xl p-5 z-50 hidden slide-up">
            <h3 class="text-base font-extrabold mb-2">Courses & Épicerie</h3>
            <div id="grocery-items-list" class="space-y-2"></div>
        </div>
        <div id="modal-support" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white rounded-t-3xl p-5 z-50 hidden slide-up">
            <h3 class="text-base font-extrabold mb-2">Support Djorou Express</h3>
            <a href="https://wa.me/23566197766?text=Bonjour%20Djorou%20Express%2C%20j%27ai%20besoin%20d%27aide." target="_blank" rel="noopener noreferrer" class="block text-center bg-[#25D366] text-white font-bold py-3 rounded-xl text-sm">Ouvrir WhatsApp (+235 66 19 77 66)</a>
        </div>
    </div>

    <script>
        const WA_NUMBER = '23566197766';
        const DEFAULT_CFG = { base: 500, perKm: 200, min: 1000 };
        const CATEGORIES = ['Poulet', 'Pizza', 'Burgers', 'Chawarma', 'Grillades'];
        const RESTAURANTS = [
            { id: 'azur', name: 'Azur Garden', tags: 'Poulet, pizza', rating: 4.3, time: 25, open: true, menu: [{ name: 'Poulet rôti + frites', price: 6500 }, { name: 'Pizza Margherita', price: 5000 }] },
            { id: 'hijaz', name: 'Al-Hijaz', tags: 'Poulet, chawarma', rating: 4.5, time: 20, open: true, menu: [{ name: 'Chawarma poulet', price: 2000 }, { name: 'Assiette chawarma', price: 4500 }] },
            { id: 'carnivore', name: 'Le Carnivore', tags: 'Grillades, burgers', rating: 4.8, time: 30, open: true, menu: [{ name: 'Double Burger', price: 4500 }, { name: 'Brochettes bœuf', price: 3500 }] }
        ];
        const GROCERIES = [{ name: 'Pack Eau (6x1.5L)', price: 2500 }, { name: 'Riz 5kg', price: 4500 }];

        let state = {
            address: localStorage.getItem('djorou_address') || '',
            cfg: JSON.parse(localStorage.getItem('djorou_cfg_sky') || JSON.stringify(DEFAULT_CFG)),
            cart: JSON.parse(localStorage.getItem('djorou_cart_sky') || '[]'),
            orders: JSON.parse(localStorage.getItem('djorou_orders_sky') || '[]'),
            filter: 'all',
            category: null,
            search: ''
        };

        const fmt = n => Number(n).toLocaleString('fr-FR') + ' FCFA';
        function calcFee(km) {
            const d = Math.max(0, parseFloat(km) || 0);
            const raw = state.cfg.base + d * state.cfg.perKm;
            return Math.max(state.cfg.min, Math.ceil(raw / 100) * 100);
        }
        function save() {
            localStorage.setItem('djorou_address', state.address);
            localStorage.setItem('djorou_cfg_sky', JSON.stringify(state.cfg));
            localStorage.setItem('djorou_cart_sky', JSON.stringify(state.cart));
            localStorage.setItem('djorou_orders_sky', JSON.stringify(state.orders));
            const qty = state.cart.reduce((s, i) => s + i.qty, 0);
            const b = document.getElementById('cart-badge');
            b.textContent = qty;
            b.classList.toggle('hidden', qty === 0);
        }
        function switchTab(tab) {
            ['accueil', 'commandes', 'admin'].forEach(t => {
                document.getElementById('view-' + t).classList.toggle('hidden', t !== tab);
                document.getElementById('nav-' + t).className = t === tab
                    ? 'px-4 py-2 rounded-full bg-sky-djorou text-white font-bold text-xs'
                    : 'px-4 py-2 rounded-full text-slate-600 font-semibold text-xs';
            });
            if (tab === 'commandes') renderOrders();
            if (tab === 'admin') syncAdminInputs();
        }
        function openModal(id) {
            document.getElementById('modal-backdrop').classList.remove('hidden');
            document.getElementById(id).classList.remove('hidden');
        }
        function closeAllModals() {
            document.getElementById('modal-backdrop').classList.add('hidden');
            ['modal-parcel', 'modal-cart', 'modal-address', 'modal-menu', 'modal-reserve', 'modal-grocery', 'modal-support'].forEach(id => document.getElementById(id).classList.add('hidden'));
        }
        function renderCategories() {
            document.getElementById('categories-row').innerHTML = CATEGORIES.map(c =>
                `<button onclick="state.category = state.category === '${c}' ? null : '${c}'; renderRestaurants();" class="px-4 py-2.5 rounded-2xl text-xs font-bold shrink-0 ${state.category === c ? 'bg-sky-djorou text-white' : 'bg-white text-sky-900 border border-sky-200'}">${c}</button>`
            ).join('');
        }
        function setFilter(f) {
            state.filter = f;
            document.querySelectorAll('.filter-pill').forEach(btn => {
                btn.className = btn.dataset.filter === f
                    ? 'filter-pill px-4 py-2 rounded-full text-xs font-bold bg-sky-djorou text-white'
                    : 'filter-pill px-4 py-2 rounded-full text-xs font-semibold bg-white text-sky-900 border border-sky-200';
            });
            renderRestaurants();
        }
        function handleSearch(v) { state.search = v.toLowerCase().trim(); renderRestaurants(); }
        function renderRestaurants() {
            const list = RESTAURANTS.filter(r => {
                if (state.filter === 'open' && !r.open) return false;
                if (state.filter === 'top' && r.rating < 4.5) return false;
                if (state.filter === 'fast' && r.time > 30) return false;
                if (state.category && !r.tags.toLowerCase().includes(state.category.toLowerCase())) return false;
                if (state.search && !`${r.name} ${r.tags}`.toLowerCase().includes(state.search)) return false;
                return true;
            });
            document.getElementById('restaurants-list').innerHTML = list.map(r => `
                <div onclick="openMenu('${r.id}')" class="bg-white rounded-2xl p-3.5 border border-sky-100 shadow-sm flex items-center justify-between cursor-pointer">
                    <div>
                        <h3 class="font-extrabold text-sm text-slate-900">${r.name}</h3>
                        <p class="text-xs text-slate-500">${r.tags} • ★ ${r.rating} • ${r.time} min</p>
                    </div>
                    <span class="text-xs font-bold text-[#0284C7] bg-sky-50 px-3 py-1.5 rounded-full">Menu</span>
                </div>`).join('');
        }
        function openMenu(id) {
            const r = RESTAURANTS.find(x => x.id === id);
            document.getElementById('menu-resto-name').textContent = r.name;
            document.getElementById('menu-items-list').innerHTML = r.menu.map(m => `
                <div class="flex items-center justify-between p-3 rounded-xl bg-sky-50">
                    <div><p class="text-sm font-bold">${m.name}</p><p class="text-xs text-[#0284C7] font-bold">${fmt(m.price)}</p></div>
                    <button onclick="addCart('${m.name.replace(/'/g, "\\'")}', ${m.price})" class="bg-sky-djorou text-white text-xs font-bold px-3 py-1.5 rounded-lg">+ Ajouter</button>
                </div>`).join('');
            openModal('modal-menu');
        }
        function openGroceryModal() {
            document.getElementById('grocery-items-list').innerHTML = GROCERIES.map(g => `
                <div class="flex items-center justify-between p-3 rounded-xl bg-sky-50">
                    <div><p class="text-sm font-bold">${g.name}</p><p class="text-xs text-[#0284C7] font-bold">${fmt(g.price)}</p></div>
                    <button onclick="addCart('${g.name.replace(/'/g, "\\'")}', ${g.price})" class="bg-sky-djorou text-white text-xs font-bold px-3 py-1.5 rounded-lg">+ Ajouter</button>
                </div>`).join('');
            openModal('modal-grocery');
        }
        function addCart(name, price) {
            const item = state.cart.find(x => x.name === name);
            if (item) item.qty++; else state.cart.push({ name, price, qty: 1 });
            save();
            closeAllModals();
            openCartDrawer();
        }
        function openCartDrawer() { renderCart(); openModal('modal-cart'); }
        function renderCart() {
            const sub = state.cart.reduce((s, i) => s + i.price * i.qty, 0);
            const km = parseFloat(document.getElementById('cart-km').value) || 0;
            const fee = state.cart.length ? calcFee(km) : 0;
            document.getElementById('cart-items-container').innerHTML = state.cart.length
                ? state.cart.map(i => `<div class="flex justify-between text-xs font-bold bg-sky-50 p-2.5 rounded-xl"><span>${i.qty}× ${i.name}</span><span>${fmt(i.price * i.qty)}</span></div>`).join('')
                : '<p class="text-xs text-slate-400">Panier vide.</p>';
            document.getElementById('cart-summary').textContent = `Sous-total : ${fmt(sub)} • Livraison (${km} km) : ${fmt(fee)} • Total : ${fmt(sub + fee)}`;
        }
        function checkoutCart() {
            if (!state.cart.length) return;
            const sub = state.cart.reduce((s, i) => s + i.price * i.qty, 0);
            const km = parseFloat(document.getElementById('cart-km').value) || 0;
            const fee = calcFee(km);
            const summary = state.cart.map(i => `${i.qty}× ${i.name}`).join(', ');
            state.orders.unshift({ id: 'DE-' + Date.now().toString().slice(-4), summary, total: sub + fee, status: 'En attente' });
            save();
            const msg = `Commande Djorou Express: ${summary} | ${km} km (${fmt(fee)}) | Total: ${fmt(sub + fee)} | Adresse: ${state.address || "N'Djamena"}`;
            window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
            state.cart = [];
            save();
            closeAllModals();
        }
        function openParcelModal() { updateParcelFeePreview(); openModal('modal-parcel'); }
        function updateParcelFeePreview() {
            const km = parseFloat(document.getElementById('parcel-km').value) || 0;
            document.getElementById('parcel-fee-preview').textContent = `Livraison estimée (${km} km) : ${fmt(calcFee(km))} (${state.cfg.base} + ${state.cfg.perKm}/km, min ${fmt(state.cfg.min)})`;
        }
        function estimateGPSDistance() {
            if (!navigator.geolocation) return;
            navigator.geolocation.getCurrentPosition(() => {
                document.getElementById('parcel-km').value = '4.5';
                updateParcelFeePreview();
            });
        }
        function submitParcel(e) {
            e.preventDefault();
            const km = parseFloat(document.getElementById('parcel-km').value) || 0;
            const fee = calcFee(km);
            const summary = `Colis ${document.getElementById('parcel-pickup').value} → ${document.getElementById('parcel-delivery').value} (${km} km)`;
            state.orders.unshift({ id: 'DE-' + Date.now().toString().slice(-4), summary, total: fee, status: 'En attente' });
            save();
            const msg = `Colis Djorou Express: ${document.getElementById('parcel-name').value} (${document.getElementById('parcel-phone').value}) | ${summary} | Tarif: ${fmt(fee)}`;
            window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
            closeAllModals();
        }
        function submitSimpleWA(type, text) {
            window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(type + ': ' + text)}`, '_blank');
            closeAllModals();
        }
        function saveCustomAddress() {
            state.address = document.getElementById('custom-address-input').value.trim();
            document.getElementById('current-address-display').textContent = state.address || 'Ajouter une adresse';
            save();
            closeAllModals();
        }
        function renderOrders() {
            document.getElementById('orders-history-list').innerHTML = state.orders.length
                ? state.orders.map(o => `<div class="bg-white rounded-2xl p-3.5 border border-sky-100 text-xs space-y-1"><div class="flex justify-between font-extrabold"><span>#${o.id}</span><span class="text-[#0284C7]">${fmt(o.total)}</span></div><p class="text-slate-600">${o.summary}</p></div>`).join('')
                : '<p class="text-xs text-slate-400">Aucune commande enregistrée.</p>';
        }
        function unlockAdmin() {
            if (document.getElementById('adminPinInput').value.trim() === '1234') {
                document.getElementById('admin-lock-screen').classList.add('hidden');
                document.getElementById('admin-dashboard').classList.remove('hidden');
                syncAdminInputs();
            }
        }
        function lockAdmin() {
            document.getElementById('admin-dashboard').classList.add('hidden');
            document.getElementById('admin-lock-screen').classList.remove('hidden');
        }
        function syncAdminInputs() {
            document.getElementById('cfg-base').value = state.cfg.base;
            document.getElementById('cfg-km').value = state.cfg.perKm;
            document.getElementById('cfg-min').value = state.cfg.min;
            renderOrders();
        }
        function savePricingConfig() {
            state.cfg = {
                base: parseInt(document.getElementById('cfg-base').value, 10) || 500,
                perKm: parseInt(document.getElementById('cfg-km').value, 10) || 200,
                min: parseInt(document.getElementById('cfg-min').value, 10) || 1000
            };
            save();
            updateParcelFeePreview();
        }
        window.addEventListener('DOMContentLoaded', () => {
            if (state.address) document.getElementById('current-address-display').textContent = state.address;
            renderCategories();
            renderRestaurants();
            save();
        });
    </script>
</body>
</html>
