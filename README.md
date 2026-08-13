
<html lang="ku" dir="rtl" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SAYD_55</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Arabic:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: { extend: { fontFamily: { kurdish: ['"Noto Sans Arabic"', 'sans-serif'] } } }
        }
    </script>
    <style>
        :root {
            --accent: #FF6B35; --accent-glow: rgba(255,107,53,0.4);
            --glass-bg: rgba(255,255,255,0.45); --glass-border: rgba(255,255,255,0.6);
            --glass-blur: 20px; --blob1: #ff6b35; --blob2: #f72585; --blob3: #4cc9f0;
        }
        .dark {
            --glass-bg: rgba(20,20,25,0.55); --glass-border: rgba(255,255,255,0.12);
            --blob1: #ff6b35; --blob2: #7b2ff7; --blob3: #00f5d4;
        }
        * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; scrollbar-width:none; }
        *::-webkit-scrollbar { display:none; }
        html, body { height:100%; overflow:hidden; font-family:'Noto Sans Arabic',sans-serif; }
        body { transition: background-color 0.5s, color 0.5s; }
        body.light-bg { background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%); color:#1a1a2e; }
        body.dark-bg { background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%); color:#e0e0e0; }

        /* Liquid Background Blobs */
        .blob { position:fixed; border-radius:50%; filter:blur(80px); opacity:0.5; z-index:0; pointer-events:none;
            animation: blobFloat 12s ease-in-out infinite alternate; }
        .blob-1 { width:300px; height:300px; background:var(--blob1); top:-50px; left:-50px; animation-delay:0s; }
        .blob-2 { width:350px; height:350px; background:var(--blob2); bottom:-80px; right:-60px; animation-delay:-4s; }
        .blob-3 { width:250px; height:250px; background:var(--blob3); top:40%; left:50%; animation-delay:-8s; }
        @keyframes blobFloat {
            0% { transform:translate(0,0) scale(1) rotate(0deg); border-radius:60% 40% 30% 70%/60% 30% 70% 40%; }
            33% { transform:translate(30px,-50px) scale(1.1) rotate(120deg); border-radius:30% 60% 70% 40%/50% 60% 30% 60%; }
            66% { transform:translate(-20px,20px) scale(0.9) rotate(240deg); border-radius:50% 60% 30% 60%/30% 50% 70% 60%; }
            100% { transform:translate(10px,-30px) scale(1.05) rotate(360deg); border-radius:40% 60% 50% 50%/60% 40% 60% 40%; }
        }

        /* Liquid Glass Effect */
        .liquid-glass {
            background: var(--glass-bg); backdrop-filter: blur(var(--glass-blur)) saturate(180%);
            -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(180%);
            border: 1px solid var(--glass-border);
            box-shadow: 0 8px 32px rgba(0,0,0,0.1), inset 0 1px 0 rgba(255,255,255,0.2);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .liquid-glass:hover { box-shadow: 0 12px 40px rgba(0,0,0,0.15), inset 0 1px 0 rgba(255,255,255,0.3); transform: translateY(-2px); }
        .liquid-glass:active { transform: scale(0.98); }

        /* Liquid Navbar */
        #bottomNav {
            backdrop-filter: blur(25px) saturate(200%); -webkit-backdrop-filter: blur(25px) saturate(200%);
            background: var(--glass-bg); border-top: 1px solid var(--glass-border);
            box-shadow: 0 -5px 30px rgba(0,0,0,0.1);
        }
        .nav-item { position:relative; transition: all 0.3s ease; }
        .nav-item.active .nav-icon { color: var(--accent); transform: translateY(-4px) scale(1.15); }
        .nav-item.active .nav-label { color: var(--accent); opacity:1; transform:translateY(0); }
        .nav-icon { transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); font-size:1.4rem; color:gray; }
        .nav-label { transition: all 0.3s ease; font-size:0.65rem; opacity:0.5; transform:translateY(5px); }
        .nav-indicator {
            position:absolute; top:-2px; left:50%; transform:translateX(-50%) scaleX(0);
            width:30px; height:4px; border-radius:0 0 10px 10px; background:var(--accent);
            transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
            box-shadow: 0 2px 10px var(--accent-glow);
        }
        .nav-item.active .nav-indicator { transform:translateX(-50%) scaleX(1); }

        /* Page Transitions */
        .page { position:absolute; inset:0; padding:70px 16px 90px; overflow-y:auto; z-index:1;
            opacity:0; transform:translateY(30px) scale(0.95); pointer-events:none;
            transition: opacity 0.5s cubic-bezier(0.4,0,0.2,1), transform 0.5s cubic-bezier(0.4,0,0.2,1); }
        .page.active { opacity:1; transform:translateY(0) scale(1); pointer-events:auto; }

        /* Header */
        #appHeader {
            backdrop-filter: blur(20px) saturate(180%); -webkit-backdrop-filter: blur(20px) saturate(180%);
            background: var(--glass-bg); border-bottom: 1px solid var(--glass-border);
        }

        /* Menu Item Cards */
        .menu-card { border-radius:20px; overflow:hidden; position:relative; }
        .menu-card img { width:100%; height:160px; object-fit:cover; transition:transform 0.5s ease; }
        .menu-card:hover img { transform:scale(1.08); }

        /* Quantity Controls */
        .qty-btn { width:32px; height:32px; border-radius:10px; display:flex; align-items:center; justify-content:center;
            font-weight:700; font-size:1.1rem; transition:all 0.2s; cursor:pointer; border:none; }
        .qty-btn:active { transform:scale(0.85); }

        /* Modal */
        #adminModal { transition: opacity 0.3s, visibility 0.3s; }
        #adminModal.show { opacity:1; visibility:visible; }
        #adminModal .modal-body { transition: transform 0.4s cubic-bezier(0.34,1.56,0.64,1), opacity 0.3s;
            transform:scale(0.8) translateY(40px); opacity:0; }
        #adminModal.show .modal-body { transform:scale(1) translateY(0); opacity:1; }

        /* Table Grid */
        .table-btn { aspect-ratio:1; border-radius:20px; font-size:1.5rem; font-weight:900;
            display:flex; flex-direction:column; align-items:center; justify-content:center; gap:4px; cursor:pointer; border:none; }

        /* Gallery Grid */
        .gallery-item { border-radius:16px; overflow:hidden; position:relative; cursor:pointer; }
        .gallery-item img { width:100%; height:100%; object-fit:cover; transition:transform 0.5s; }
        .gallery-item:active img { transform:scale(1.05); }
        .gallery-overlay { position:absolute; inset:0; background:linear-gradient(transparent 50%, rgba(0,0,0,0.7));
            opacity:0; transition:opacity 0.3s; display:flex; align-items:flex-end; justify-content:center; padding:12px; }
        .gallery-item:hover .gallery-overlay { opacity:1; }

        /* Toast */
        .toast { position:fixed; top:80px; left:50%; transform:translateX(-50%) translateY(-100px);
            z-index:9999; padding:12px 24px; border-radius:16px; font-weight:600; font-size:0.9rem;
            transition: transform 0.5s cubic-bezier(0.34,1.56,0.64,1); }
        .toast.show { transform:translateX(-50%) translateY(0); }

        /* Ripple Effect */
        .ripple { position:absolute; border-radius:50%; background:rgba(255,255,255,0.3); transform:scale(0);
            animation:rippleAnim 0.6s ease-out; pointer-events:none; }
        @keyframes rippleAnim { to { transform:scale(4); opacity:0; } }

        /* Floating Shapes */
        .float-shape { position:fixed; border-radius:50%; border:1px solid var(--glass-border); opacity:0.15; z-index:0; pointer-events:none; }
        .fs-1 { width:100px; height:100px; top:20%; right:-30px; animation:floatSpin 20s linear infinite; }
        .fs-2 { width:60px; height:60px; bottom:30%; left:-20px; animation:floatSpin 15s linear infinite reverse; }
        @keyframes floatSpin { to { transform:rotate(360deg) translateY(-20px); } }

        /* Category Chips */
        .cat-chip { padding:8px 20px; border-radius:50px; font-size:0.85rem; font-weight:600;
            transition:all 0.3s; cursor:pointer; white-space:nowrap; border:1px solid var(--glass-border);
            background:var(--glass-bg); backdrop-filter:blur(10px); }
        .cat-chip.active { background:var(--accent); color:white; border-color:var(--accent);
            box-shadow:0 4px 15px var(--accent-glow); }

        /* Admin Form */
        .admin-input { width:100%; padding:12px 16px; border-radius:14px; border:1px solid var(--glass-border);
            background:var(--glass-bg); backdrop-filter:blur(10px); color:inherit; font-family:inherit; font-size:0.9rem;
            outline:none; transition:border-color 0.3s; }
        .admin-input:focus { border-color:var(--accent); }

        select.admin-input { appearance:none; cursor:pointer; }

        /* Pulse animation for send button */
        @keyframes pulse { 0%,100%{box-shadow:0 0 0 0 var(--accent-glow)} 50%{box-shadow:0 0 0 12px transparent} }
        .pulse-send { animation:pulse 2s infinite; }

        /* Loading spinner */
        .spinner { width:40px; height:40px; border:3px solid var(--glass-border); border-top-color:var(--accent);
            border-radius:50%; animation:spin 0.8s linear infinite; }
        @keyframes spin { to{transform:rotate(360deg)} }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after { animation-duration:0.01ms!important; transition-duration:0.01ms!important; }
        }
    </style>
</head>
<body class="dark-bg font-kurdish">

    <!-- Animated Background -->
    <div class="blob blob-1"></div>
    <div class="blob blob-2"></div>
    <div class="blob blob-3"></div>
    <div class="float-shape fs-1"></div>
    <div class="float-shape fs-2"></div>

    <!-- Toast Notification -->
    <div id="toast" class="toast liquid-glass"></div>

    <!-- Header -->
    <header id="appHeader" class="fixed top-0 left-0 right-0 z-50 px-4 py-3 flex items-center justify-between">
        <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-2xl flex items-center justify-center text-white font-black text-sm"
                 style="background:linear-gradient(135deg,var(--accent),var(--blob2))">S</div>
            <div>
                <h1 class="text-lg font-black leading-tight" data-i18n="brandName">SAYD_55</h1>
                <p class="text-xs opacity-50" data-i18n="brandSub">کەیف و تامێکی جیاواز</p>
            </div>
        </div>
        <div class="flex items-center gap-2">
            <!-- Language Switcher -->
            <select id="langSwitcher" class="w-10 h-10 rounded-2xl liquid-glass text-center text-sm font-bold cursor-pointer bg-transparent outline-none" style="color:inherit">
                <option value="ku" style="background:#1a1a2e;color:white">ک</option>
                <option value="en" style="background:#1a1a2e;color:white">En</option>
                <option value="ar" style="background:#1a1a2e;color:white">ع</option>
            </select>
            <!-- Dark/Light Mode -->
            <button id="themeToggle" class="w-10 h-10 rounded-2xl liquid-glass flex items-center justify-center cursor-pointer" style="color:inherit" aria-label="Toggle theme">
                <i class="fas fa-moon text-sm"></i>
            </button>
            <!-- Admin Button -->
            <button id="adminBtn" class="w-10 h-10 rounded-2xl liquid-glass flex items-center justify-center cursor-pointer" style="color:inherit" aria-label="Admin">
                <i class="fas fa-lock text-sm"></i>
            </button>
        </div>
    </header>

    <!-- Main Content Area -->
    <main class="relative w-full h-full z-10">

        <!-- PAGE: Tables -->
        <section id="page-tables" class="page active">
            <div class="mb-6">
                <h2 class="text-2xl font-black mb-1" data-i18n="tablesTitle">مێزەکان</h2>
                <p class="text-sm opacity-60" data-i18n="tablesDesc">مێزێک هەڵبژێرە بۆ دەستپێکردنی ئۆردەر</p>
            </div>
            <div id="tablesGrid" class="grid grid-cols-3 gap-4"></div>
        </section>

        <!-- PAGE: Order -->
        <section id="page-order" class="page">
            <div class="mb-4 flex items-center justify-between">
                <div>
                    <h2 class="text-xl font-black" data-i18n="orderTitle">ئۆردەر</h2>
                    <p id="orderTableLabel" class="text-sm opacity-60"></p>
                </div>
                <button id="clearOrderBtn" class="px-4 py-2 rounded-2xl liquid-glass text-sm font-bold cursor-pointer" style="color:var(--accent)" data-i18n="clearAll">پاککردنەوە</button>
            </div>
            <!-- Category Chips -->
            <div id="categoryChips" class="flex gap-3 overflow-x-auto pb-3 mb-4"></div>
            <!-- Menu Items -->
            <div id="menuGrid" class="grid grid-cols-2 gap-4 mb-6"></div>
            <!-- Cart Summary -->
            <div id="cartSection" class="liquid-glass rounded-3xl p-5" style="display:none">
                <h3 class="font-black text-lg mb-3" data-i18n="yourCart">سەبەتەکەت</h3>
                <div id="cartItems" class="space-y-3 mb-4 max-h-60 overflow-y-auto"></div>
                <div class="border-t border-white/10 pt-3 flex items-center justify-between">
                    <span class="font-bold opacity-70" data-i18n="total">کۆی گشتی</span>
                    <span id="cartTotal" class="text-2xl font-black" style="color:var(--accent)">0 دینار</span>
                </div>
                <button id="sendOrderBtn" class="w-full mt-4 py-4 rounded-2xl text-white font-black text-lg pulse-send cursor-pointer border-none"
                        style="background:linear-gradient(135deg,var(--accent),var(--blob2))" data-i18n="sendOrder">
                    <i class="fas fa-paper-plane ml-2"></i>ناردن
                </button>
            </div>
        </section>

        <!-- PAGE: Gallery -->
        <section id="page-gallery" class="page">
            <div class="mb-6">
                <h2 class="text-2xl font-black mb-1" data-i18n="galleryTitle">گەلەری</h2>
                <p class="text-sm opacity-60" data-i18n="galleryDesc">وێنەی بەرزترین کوالێتی دانڵۆد بکە</p>
            </div>
            <div id="galleryGrid" class="grid grid-cols-2 gap-3"></div>
        </section>

        <!-- PAGE: Menu (Full 15-page-style menu) -->
        <section id="page-menu" class="page">
            <div id="menuFullContent"></div>
        </section>

    </main>

    <!-- Bottom Navigation (Apple Liquid Style) -->
    <nav id="bottomNav" class="fixed bottom-0 left-0 right-0 z-50 flex items-center justify-around py-2 px-4">
        <div class="nav-item active flex flex-col items-center gap-1 cursor-pointer py-2 px-4" data-page="tables">
            <div class="nav-indicator"></div>
            <i class="fas fa-chair nav-icon"></i>
            <span class="nav-label" data-i18n="navTables">مێزەکان</span>
        </div>
        <div class="nav-item flex flex-col items-center gap-1 cursor-pointer py-2 px-4" data-page="order">
            <div class="nav-indicator"></div>
            <i class="fas fa-clipboard-list nav-icon"></i>
            <span class="nav-label" data-i18n="navOrder">ئۆردەر</span>
        </div>
        <div class="nav-item flex flex-col items-center gap-1 cursor-pointer py-2 px-4" data-page="gallery">
            <div class="nav-indicator"></div>
            <i class="fas fa-images nav-icon"></i>
            <span class="nav-label" data-i18n="navGallery">گەلەری</span>
        </div>
    </nav>

    <!-- Admin Login Modal -->
    <div id="adminModal" class="fixed inset-0 z-[100] flex items-center justify-center p-6 opacity-0 invisible" style="background:rgba(0,0,0,0.6);backdrop-filter:blur(10px)">
        <div class="modal-body liquid-glass rounded-3xl p-6 w-full max-w-md max-h-[85vh] overflow-y-auto" style="color:inherit">
            <!-- Login View -->
            <div id="adminLogin">
                <div class="text-center mb-6">
                    <div class="w-16 h-16 rounded-3xl mx-auto mb-3 flex items-center justify-center text-white text-2xl"
                         style="background:linear-gradient(135deg,var(--accent),var(--blob2))"><i class="fas fa-shield-halved"></i></div>
                    <h3 class="text-xl font-black" data-i18n="adminLogin">چوونەژوورەوەی بەڕێوبەر</h3>
                </div>
                <input id="adminPassInput" type="password" class="admin-input mb-4 text-center" placeholder="پاسۆرد" data-i18n-placeholder="password">
                <button id="adminLoginBtn" class="w-full py-3 rounded-2xl text-white font-bold cursor-pointer border-none"
                        style="background:linear-gradient(135deg,var(--accent),var(--blob2))" data-i18n="login">چوونەژوورەوە</button>
                <button id="adminCloseBtn" class="w-full py-3 mt-2 rounded-2xl liquid-glass font-bold cursor-pointer" style="color:inherit" data-i18n="close">داخستن</button>
            </div>
            <!-- Admin Panel View -->
            <div id="adminPanel" style="display:none">
                <div class="flex items-center justify-between mb-6">
                    <h3 class="text-xl font-black" data-i18n="adminPanel">پانێلی بەڕێوبەر</h3>
                    <button id="adminLogoutBtn" class="w-10 h-10 rounded-2xl liquid-glass flex items-center justify-center cursor-pointer" style="color:var(--accent)">
                        <i class="fas fa-right-from-bracket"></i>
                    </button>
                </div>
                <!-- Add Item Form -->
                <div class="space-y-3 mb-6">
                    <select id="adminCat" class="admin-input">
                        <option value="cake" data-i18n="catCake">کێک</option>
                        <option value="sweet" data-i18n="catSweet">شیرینی</option>
                        <option value="coffee" data-i18n="catCoffee">قاوە</option>
                        <option value="cold" data-i18n="catCold">خواردنەوەی سارد</option>
                    </select>
                    <input id="adminNameKu" class="admin-input" placeholder="ناوی کوردی" data-i18n-placeholder="nameKu">
                    <input id="adminNameEn" class="admin-input" placeholder="Name (English)" data-i18n-placeholder="nameEn">
                    <input id="adminNameAr" class="admin-input" placeholder="الاسم (عربي)" data-i18n-placeholder="nameAr">
                    <input id="adminPrice" class="admin-input" type="number" placeholder="نرخ (دینار)" data-i18n-placeholder="price">
                    <input id="adminImage" class="admin-input" placeholder="لینکی وێنە" data-i18n-placeholder="imgUrl">
                    <button id="adminAddBtn" class="w-full py-3 rounded-2xl text-white font-bold cursor-pointer border-none"
                            style="background:linear-gradient(135deg,var(--accent),var(--blob2))">
                        <i class="fas fa-plus ml-2"></i><span data-i18n="addItem">زیادکردنی ئایتم</span>
                    </button>
                </div>
                <!-- Items List -->
                <h4 class="font-bold mb-3 opacity-70" data-i18n="existingItems">ئایتمەکانی ئێستا</h4>
                <div id="adminItemsList" class="space-y-3"></div>
            </div>
        </div>
    </div>

    <!-- Loading Overlay -->
    <div id="loadingOverlay" class="fixed inset-0 z-[200] flex flex-col items-center justify-center gap-4" style="background:rgba(0,0,0,0.8);backdrop-filter:blur(20px)">
        <div class="spinner"></div>
        <p class="font-bold opacity-70" data-i18n="loading">چاوەڕوان بە...</p>
    </div>

<script>


// ======= CONFIGURATION =======
const SUPABASE_URL = 'sb_publishable_l9fAkejMv_zRp-QhySnl2Q_idqYm41i';
const SUPABASE_KEY = 'sb_secret_xlPMSlKLzWYfrii1RthR1g_M7qrBp_k';
const WHATSAPP_NUMBER = '9647505850338';
const ADMIN_PASSWORD = 'sayd';

// ======= INIT SUPABASE =======
let supabase;
try {
    supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
} catch(e) {
    console.warn('Supabase not loaded, using fallback data');
}

// ======= STATE =======
let currentLang = localStorage.getItem('sayd_lang') || 'ku';
let isDark = localStorage.getItem('sayd_theme') !== 'light';
let selectedTable = null;
let currentCategory = 'all';
let cart = {}; // { itemId: quantity }
let menuData = [];
let galleryData = [];
let isAdminLoggedIn = false;

// ======= I18N TRANSLATIONS =======
const translations = {
    ku: {
        brandName: 'SAYD_55', brandSub: 'کەیف و تامێکی جیاواز',
        tablesTitle: 'مێزەکان', tablesDesc: 'مێزێک هەڵبژێرە بۆ دەستپێکردنی ئۆردەر',
        table: 'مێز', orderTitle: 'ئۆردەر', orderForTable: 'ئۆردەر بۆ مێزی',
        clearAll: 'پاککردنەوە', yourCart: 'سەبەتەکەت', total: 'کۆی گشتی',
        currency: 'دینار', sendOrder: 'ناردن', galleryTitle: 'گەلەری',
        galleryDesc: 'وێنەی بەرزترین کوالێتی دانڵۆد بکە', download: 'دانڵۆد',
        navTables: 'مێزەکان', navOrder: 'ئۆردەر', navGallery: 'گەلەری',
        adminLogin: 'چوونەژوورەوەی بەڕێوبەر', password: 'پاسۆرد', login: 'چوونەژوورەوە',
        close: 'داخستن', adminPanel: 'پانێلی بەڕێوبەر', addItem: 'زیادکردنی ئایتم',
        existingItems: 'ئایتمەکانی ئێستا', nameKu: 'ناوی کوردی', nameEn: 'Name (English)',
        nameAr: 'الاسم (عربي)', price: 'نرخ (دینار)', imgUrl: 'لینکی وێنە',
        edit: 'دەستکاری', delete: 'سڕینەوە', save: 'پاشەکەوت', cancel: 'هەڵوەشاندنەوە',
        loading: 'چاوەڕوان بە...', noData: 'هیچ داتایەک نییە', selectTable: 'تکایە سەرەتا مێزێک هەڵبژێرە',
        orderSent: 'ئۆردەرەکەت نێردرا!', wrongPass: 'پاسۆرد هەڵەیە!', added: 'زیادکرا',
        deleted: 'سڕایەوە', updated: 'نوێکرایەوە', catAll: 'هەمووی',
        catCake: 'کێک', catSweet: 'شیرینی', catCoffee: 'قاوە', catCold: 'خواردنەوەی سارد',
        menuPage: 'مینیۆ', menuWelcome: 'بەخێربێیت بۆ SAYD_55',
        fullMenu: 'مینیۆی تەواو', emptyCart: 'سەبەتەکەت بەتاڵە',
        changeImg: 'گۆڕینی وێنە', confirmDelete: 'دڵنیای لە سڕینەوە؟',
        orderMsg: 'ئۆردەری نوێ بۆ SAYD_55'
    },
    en: {
        brandName: 'SAYD_55', brandSub: 'A Unique Taste & Vibe',
        tablesTitle: 'Tables', tablesDesc: 'Choose a table to start ordering',
        table: 'Table', orderTitle: 'Order', orderForTable: 'Order for Table',
        clearAll: 'Clear All', yourCart: 'Your Cart', total: 'Total',
        currency: 'IQD', sendOrder: 'Send Order', galleryTitle: 'Gallery',
        galleryDesc: 'Download highest quality images', download: 'Download',
        navTables: 'Tables', navOrder: 'Order', navGallery: 'Gallery',
        adminLogin: 'Admin Login', password: 'Password', login: 'Login',
        close: 'Close', adminPanel: 'Admin Panel', addItem: 'Add Item',
        existingItems: 'Existing Items', nameKu: 'Name (Kurdish)', nameEn: 'Name (English)',
        nameAr: 'Name (Arabic)', price: 'Price (IQD)', imgUrl: 'Image URL',
        edit: 'Edit', delete: 'Delete', save: 'Save', cancel: 'Cancel',
        loading: 'Loading...', noData: 'No data available', selectTable: 'Please select a table first',
        orderSent: 'Your order has been sent!', wrongPass: 'Wrong password!', added: 'Added',
        deleted: 'Deleted', updated: 'Updated', catAll: 'All',
        catCake: 'Cake', catSweet: 'Sweets', catCoffee: 'Coffee', catCold: 'Cold Drinks',
        menuPage: 'Menu', menuWelcome: 'Welcome to SAYD_55',
        fullMenu: 'Full Menu', emptyCart: 'Your cart is empty',
        changeImg: 'Change Image', confirmDelete: 'Are you sure to delete?',
        orderMsg: 'New order for SAYD_55'
    },
    ar: {
        brandName: 'SAYD_55', brandSub: 'طعم وأجواء فريدة',
        tablesTitle: 'الطاولات', tablesDesc: 'اختر طاولة لبدء الطلب',
        table: 'طاولة', orderTitle: 'الطلب', orderForTable: 'طلب لطاولة',
        clearAll: 'مسح الكل', yourCart: 'سلتك', total: 'المجموع',
        currency: 'دينار', sendOrder: 'إرسال الطلب', galleryTitle: 'المعرض',
        galleryDesc: 'تحميل صور بأعلى جودة', download: 'تحميل',
        navTables: 'الطاولات', navOrder: 'الطلب', navGallery: 'المعرض',
        adminLogin: 'تسجيل دخول المدير', password: 'كلمة المرور', login: 'تسجيل الدخول',
        close: 'إغلاق', adminPanel: 'لوحة المدير', addItem: 'إضافة عنصر',
        existingItems: 'العناصر الحالية', nameKu: 'الاسم (كوردي)', nameEn: 'الاسم (إنجليزي)',
        nameAr: 'الاسم (عربي)', price: 'السعر (دينار)', imgUrl: 'رابط الصورة',
        edit: 'تعديل', delete: 'حذف', save: 'حفظ', cancel: 'إلغاء',
        loading: 'جاري التحميل...', noData: 'لا توجد بيانات', selectTable: 'يرجى اختيار طاولة أولاً',
        orderSent: 'تم إرسال طلبك!', wrongPass: 'كلمة مرور خاطئة!', added: 'تمت الإضافة',
        deleted: 'تم الحذف', updated: 'تم التحديث', catAll: 'الكل',
        catCake: 'كيك', catSweet: 'حلويات', catCoffee: 'قهوة', catCold: 'مشروبات باردة',
        menuPage: 'القائمة', menuWelcome: 'مرحباً بك في SAYD_55',
        fullMenu: 'القائمة الكاملة', emptyCart: 'سلتك فارغة',
        changeImg: 'تغيير الصورة', confirmDelete: 'هل أنت متأكد من الحذف؟',
        orderMsg: 'طلب جديد لـ SAYD_55'
    }
};

function t(key) { return (translations[currentLang] && translations[currentLang][key]) || translations.ku[key] || key; }

// ======= FALLBACK DATA =======
const fallbackMenu = [
    {id:'f1',category:'cake',name_ku:'کێکی چکلات',name_en:'Chocolate Cake',name_ar:'كيك شوكولاتة',price:3500,image_url:'https://picsum.photos/seed/chocake/400/300'},
    {id:'f2',category:'cake',name_ku:'کێکی توت',name_en:'Berry Cake',name_ar:'كيك توت',price:4000,image_url:'https://picsum.photos/seed/berrycake/400/300'},
    {id:'f3',category:'cake',name_ku:'کێکی vanilla',name_en:'Vanilla Cake',name_ar:'كيك فانيلا',price:3000,image_url:'https://picsum.photos/seed/vancake/400/300'},
    {id:'f4',category:'cake',name_ku:'کێکی مورابا',name_en:'Jam Cake',name_ar:'كيك مربا',price:3200,image_url:'https://picsum.photos/seed/jamcake/400/300'},
    {id:'f5',category:'sweet',name_ku:'باقلوا',name_en:'Baklava',name_ar:'باقلوا',price:2500,image_url:'https://picsum.photos/seed/baklava/400/300'},
    {id:'f6',category:'sweet',name_ku:'کنافە',name_en:'Kunafa',name_ar:'كنافة',price:3000,image_url:'https://picsum.photos/seed/kunafa/400/300'},
    {id:'f7',category:'sweet',name_ku:'بلەبورەک',name_en:'Bleeborek',name_ar:'بليبورك',price:2000,image_url:'https://picsum.photos/seed/bleeb/400/300'},
    {id:'f8',category:'sweet',name_ku:'شیرینی نۆئەوڵ',name_en:'Noel Sweet',name_ar:'حلوى نويل',price:1800,image_url:'https://picsum.photos/seed/noel/400/300'},
    {id:'f9',category:'coffee',name_ku:'ئێسپرێسۆ',name_en:'Espresso',name_ar:'اسبريسو',price:1500,image_url:'https://picsum.photos/seed/espresso/400/300'},
    {id:'f10',category:'coffee',name_ku:'کاپوچینۆ',name_en:'Cappuccino',name_ar:'كابتشينو',price:2000,image_url:'https://picsum.photos/seed/cappuc/400/300'},
    {id:'f11',category:'coffee',name_ku:'لاتێ',name_en:'Latte',name_ar:'لاتيه',price:2500,image_url:'https://picsum.photos/seed/latte/400/300'},
    {id:'f12',category:'coffee',name_ku:'موکا',name_en:'Mocha',name_ar:'موكا',price:2500,image_url:'https://picsum.photos/seed/mocha/400/300'},
    {id:'f13',category:'cold',name_ku:'لیمۆنادە',name_en:'Lemonade',name_ar:'ليمونادة',price:1500,image_url:'https://picsum.photos/seed/lemon/400/300'},
    {id:'f14',category:'cold',name_ku:'ئاوی میوە',name_en:'Fruit Juice',name_ar:'عصير فواكه',price:2000,image_url:'https://picsum.photos/seed/fruitj/400/300'},
    {id:'f15',category:'cold',name_ku:'مۆهیتۆ',name_en:'Mojito',name_ar:'موهيتو',price:2500,image_url:'https://picsum.photos/seed/mojito/400/300'}
];
const fallbackGallery = [
    {id:'g1',image_url:'https://picsum.photos/seed/cafe1/800/600',caption_ku:'ناوەوەی کافێ'},
    {id:'g2',image_url:'https://picsum.photos/seed/cafe2/800/600',caption_ku:'کێکە تازەکان'},
    {id:'g3',image_url:'https://picsum.photos/seed/cafe3/800/600',caption_ku:'ئامادەکردنی قاوە'},
    {id:'g4',image_url:'https://picsum.photos/seed/cafe4/800/600',caption_ku:'شیرینییەکان'},
    {id:'g5',image_url:'https://picsum.photos/seed/cafe5/800/600',caption_ku:'خواردنەوەی سارد'},
    {id:'g6',image_url:'https://picsum.photos/seed/cafe6/800/600',caption_ku:'دیکۆر'}
];

// ======= UTILITY FUNCTIONS =======
function getItemName(item) {
    if (currentLang === 'en' && item.name_en) return item.name_en;
    if (currentLang === 'ar' && item.name_ar) return item.name_ar;
    return item.name_ku;
}
function formatPrice(p) { return p.toLocaleString() + ' ' + t('currency'); }

function showToast(msg, type='success') {
    const toast = document.getElementById('toast');
    toast.textContent = msg;
    toast.style.background = type === 'error' ? 'rgba(220,38,38,0.9)' : 'rgba(16,185,129,0.9)';
    toast.style.color = '#fff';
    toast.classList.add('show');
    setTimeout(() => toast.classList.remove('show'), 2500);
}

function addRipple(e, el) {
    const ripple = document.createElement('span');
    ripple.classList.add('ripple');
    const rect = el.getBoundingClientRect();
    const size = Math.max(rect.width, rect.height);
    ripple.style.width = ripple.style.height = size + 'px';
    ripple.style.left = (e.clientX - rect.left - size/2) + 'px';
    ripple.style.top = (e.clientY - rect.top - size/2) + 'px';
    el.style.position = 'relative'; el.style.overflow = 'hidden';
    el.appendChild(ripple);
    setTimeout(() => ripple.remove(), 600);
}

// ======= DATA FETCHING =======
async function fetchMenu() {
    if (supabase) {
        try {
            const { data, error } = await supabase.from('menu_items').select('*').order('category');
            if (!error && data && data.length > 0) { menuData = data; return; }
        } catch(e) { console.warn('Supabase fetch failed, using fallback'); }
    }
    menuData = fallbackMenu;
}

async function fetchGallery() {
    if (supabase) {
        try {
            const { data, error } = await supabase.from('gallery_images').select('*').order('created_at', {ascending:false});
            if (!error && data && data.length > 0) { galleryData = data; return; }
        } catch(e) { console.warn('Supabase gallery fetch failed'); }
    }
    galleryData = fallbackGallery;
}

// ======= NAVIGATION =======
function navigateTo(pageName) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    const target = document.getElementById('page-' + pageName);
    if (target) target.classList.add('active');

    document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
    const navItem = document.querySelector(`.nav-item[data-page="${pageName}"]`);
    if (navItem) navItem.classList.add('active');

    if (pageName === 'menu') renderFullMenu();
}

document.querySelectorAll('.nav-item').forEach(item => {
    item.addEventListener('click', (e) => {
        addRipple(e, item);
        navigateTo(item.dataset.page);
    });
});

// ======= THEME =======
function applyTheme() {
    const body = document.body;
    const icon = document.querySelector('#themeToggle i');
    if (isDark) {
        body.classList.remove('light-bg'); body.classList.add('dark-bg');
        document.documentElement.classList.add('dark');
        icon.className = 'fas fa-moon text-sm';
    } else {
        body.classList.remove('dark-bg'); body.classList.add('light-bg');
        document.documentElement.classList.remove('dark');
        icon.className = 'fas fa-sun text-sm';
    }
    localStorage.setItem('sayd_theme', isDark ? 'dark' : 'light');
}

document.getElementById('themeToggle').addEventListener('click', function(e) {
    addRipple(e, this);
    isDark = !isDark; applyTheme();
});

// ======= LANGUAGE =======
function applyLanguage() {
    const dir = currentLang === 'en' ? 'ltr' : 'rtl';
    document.documentElement.lang = currentLang;
    document.documentElement.dir = dir;
    document.getElementById('langSwitcher').value = currentLang;

    document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (translations[currentLang][key]) el.textContent = translations[currentLang][key];
    });
    document.querySelectorAll('[data-i18n-placeholder]').forEach(el => {
        const key = el.getAttribute('data-i18n-placeholder');
        if (translations[currentLang][key]) el.placeholder = translations[currentLang][key];
    });

    localStorage.setItem('sayd_lang', currentLang);
    renderTables(); renderOrderPage(); renderGallery(); renderFullMenu();
}

document.getElementById('langSwitcher').addEventListener('change', function() {
    currentLang = this.value; applyLanguage();
});

// ======= TABLES =======
function renderTables() {
    const grid = document.getElementById('tablesGrid');
    grid.innerHTML = '';
    const colors = [
        'linear-gradient(135deg,#FF6B35,#f72585)',
        'linear-gradient(135deg,#4cc9f0,#4361ee)',
        'linear-gradient(135deg,#06d6a0,#118ab2)',
        'linear-gradient(135deg,#ffd166,#ef476f)',
        'linear-gradient(135deg,#7209b7,#3a0ca3)',
        'linear-gradient(135deg,#f72585,#b5179e)',
        'linear-gradient(135deg,#00f5d4,#00bbf9)',
        'linear-gradient(135deg,#fb5607,#ff006e)',
        'linear-gradient(135deg,#8338ec,#3a86ff)',
        'linear-gradient(135deg,#ffbe0b,#fb5607)',
        'linear-gradient(135deg,#06d6a0,#ffd166)',
        'linear-gradient(135deg,#e63946,#457b9d)',
        'linear-gradient(135deg,#2a9d8f,#264653)',
        'linear-gradient(135deg,#e76f51,#f4a261)',
        'linear-gradient(135deg,#606c38,#283618)'
    ];
    for (let i = 1; i <= 15; i++) {
        const btn = document.createElement('button');
        btn.className = 'table-btn liquid-glass text-white';
        btn.style.background = colors[(i-1) % colors.length];
        btn.innerHTML = `<i class="fas fa-utensils text-lg"></i><span class="text-sm">${t('table')} ${i}</span>`;
        if (selectedTable === i) {
            btn.style.boxShadow = `0 0 0 3px var(--accent), 0 0 25px var(--accent-glow)`;
            btn.style.transform = 'scale(1.05)';
        }
        btn.addEventListener('click', (e) => {
            addRipple(e, btn);
            selectedTable = i;
            cart = {};
            renderTables();
            navigateTo('order');
        });
        grid.appendChild(btn);
    }
}

// ======= ORDER PAGE =======
function renderOrderPage() {
    // Table label
    const label = document.getElementById('orderTableLabel');
    label.textContent = selectedTable ? `${t('orderForTable')} ${selectedTable}` : t('selectTable');

    // Category chips
    const chipsEl = document.getElementById('categoryChips');
    chipsEl.innerHTML = '';
    const cats = ['all','cake','sweet','coffee','cold'];
    cats.forEach(cat => {
        const chip = document.createElement('div');
        chip.className = 'cat-chip' + (currentCategory === cat ? ' active' : '');
        chip.textContent = t('cat' + cat.charAt(0).toUpperCase() + cat.slice(1));
        chip.addEventListener('click', () => { currentCategory = cat; renderOrderPage(); });
        chipsEl.appendChild(chip);
    });

    // Menu grid
    const grid = document.getElementById('menuGrid');
    grid.innerHTML = '';
    const filtered = currentCategory === 'all' ? menuData : menuData.filter(i => i.category === currentCategory);

    if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-2 text-center py-12 opacity-50"><i class="fas fa-box-open text-4xl mb-3 block"></i>${t('noData')}</div>`;
    }

    filtered.forEach(item => {
        const qty = cart[item.id] || 0;
        const card = document.createElement('div');
        card.className = 'menu-card liquid-glass';
        card.innerHTML = `
            <div class="overflow-hidden">
                <img src="${item.image_url || 'https://picsum.photos/seed/default/400/300'}" alt="${getItemName(item)}" loading="lazy"
                     onerror="this.src='https://picsum.photos/seed/fallback/400/300'">
            </div>
            <div class="p-3">
                <h4 class="font-bold text-sm mb-1 truncate">${getItemName(item)}</h4>
                <p class="text-xs font-black mb-2" style="color:var(--accent)">${formatPrice(item.price)}</p>
                <div class="flex items-center justify-center gap-3">
                    <button class="qty-btn" style="background:rgba(239,68,68,0.2);color:#ef4444" data-action="dec" data-id="${item.id}">-</button>
                    <span class="font-black text-lg w-6 text-center">${qty}</span>
                    <button class="qty-btn" style="background:rgba(16,185,129,0.2);color:#10b981" data-action="inc" data-id="${item.id}">+</button>
                </div>
            </div>`;
        card.querySelectorAll('.qty-btn').forEach(btn => {
            btn.addEventListener('click', (e) => {
                e.stopPropagation(); addRipple(e, btn);
                const id = btn.dataset.id;
                const action = btn.dataset.action;
                if (action === 'inc') { cart[id] = (cart[id] || 0) + 1; }
                else { if (cart[id] > 0) cart[id]--; if (cart[id] === 0) delete cart[id]; }
                renderOrderPage();
            });
        });
        grid.appendChild(card);
    });

    // Cart
    renderCart();
}

function renderCart() {
    const section = document.getElementById('cartSection');
    const itemsEl = document.getElementById('cartItems');
    const totalEl = document.getElementById('cartTotal');
    const cartIds = Object.keys(cart).filter(k => cart[k] > 0);

    if (cartIds.length === 0) {
        section.style.display = 'none';
        return;
    }
    section.style.display = 'block';
    itemsEl.innerHTML = '';

    let total = 0;
    cartIds.forEach(id => {
        const item = menuData.find(m => m.id === id);
        if (!item) return;
        const subtotal = item.price * cart[id];
        total += subtotal;
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between py-2 border-b border-white/10';
        row.innerHTML = `
            <div class="flex-1 min-w-0">
                <p class="font-bold text-sm truncate">${getItemName(item)}</p>
                <p class="text-xs opacity-50">${formatPrice(item.price)} x ${cart[id]}</p>
            </div>
            <div class="flex items-center gap-2">
                <span class="font-black text-sm" style="color:var(--accent)">${formatPrice(subtotal)}</span>
                <button class="w-7 h-7 rounded-lg flex items-center justify-center text-xs" style="background:rgba(239,68,68,0.2);color:#ef4444;border:none;cursor:pointer"
                        data-remove="${id}"><i class="fas fa-trash-alt"></i></button>
            </div>`;
        row.querySelector('[data-remove]').addEventListener('click', function() {
            delete cart[id]; renderOrderPage();
        });
        itemsEl.appendChild(row);
    });
    totalEl.textContent = formatPrice(total);
}

// Clear order
document.getElementById('clearOrderBtn').addEventListener('click', function(e) {
    addRipple(e, this); cart = {}; renderOrderPage();
});

// Send order via WhatsApp
document.getElementById('sendOrderBtn').addEventListener('click', function(e) {
    addRipple(e, this);
    if (!selectedTable) { showToast(t('selectTable'), 'error'); return; }
    const cartIds = Object.keys(cart).filter(k => cart[k] > 0);
    if (cartIds.length === 0) { showToast(t('emptyCart'), 'error'); return; }

    let msg = `*${t('orderMsg')}*\n`;
    msg += `*${t('table')}:* ${selectedTable}\n`;
    msg += `-------------------\n`;
    let total = 0;
    cartIds.forEach(id => {
        const item = menuData.find(m => m.id === id);
        if (!item) return;
        const sub = item.price * cart[id];
        total += sub;
        msg += `*${getItemName(item)}* x${cart[id]} = ${formatPrice(sub)}\n`;
    });
    msg += `-------------------\n`;
    msg += `*${t('total')}:* ${formatPrice(total)}\n`;

    const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`;
    window.open(url, '_blank');
    showToast(t('orderSent'));
    cart = {};
    renderOrderPage();
});

// ======= GALLERY =======
function renderGallery() {
    const grid = document.getElementById('galleryGrid');
    grid.innerHTML = '';
    if (galleryData.length === 0) {
        grid.innerHTML = `<div class="col-span-2 text-center py-12 opacity-50"><i class="fas fa-image text-4xl mb-3 block"></i>${t('noData')}</div>`;
        return;
    }
    galleryData.forEach(img => {
        const item = document.createElement('div');
        item.className = 'gallery-item';
        item.style.height = '200px';
        const caption = img['caption_' + currentLang] || img.caption_ku || '';
        item.innerHTML = `
            <img src="${img.image_url}" alt="${caption}" loading="lazy"
                 onerror="this.src='https://picsum.photos/seed/galfallback/400/300'">
            <div class="gallery-overlay">
                <button class="px-4 py-2 rounded-xl text-white text-sm font-bold flex items-center gap-2" style="background:var(--accent);border:none;cursor:pointer">
                    <i class="fas fa-download"></i> ${t('download')}
                </button>
            </div>`;
        item.querySelector('button').addEventListener('click', (e) => {
            e.stopPropagation();
            downloadImage(img.image_url, caption);
        });
        grid.appendChild(item);
    });
}

async function downloadImage(url, name) {
    try {
        showToast(t('loading'), 'info');
        const response = await fetch(url);
        const blob = await response.blob();
        const blobUrl = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = blobUrl;
        a.download = (name || 'sayd55_gallery') + '.jpg';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(blobUrl);
        showToast(t('download') + ' ✓');
    } catch(e) {
        // Fallback: open in new tab
        window.open(url, '_blank');
    }
}

// ======= FULL MENU PAGE (15 pages concept) =======
function renderFullMenu() {
    const container = document.getElementById('menuFullContent');
    const categories = [
        { key: 'cake', icon: 'fa-birthday-cake', color: '#f72585' },
        { key: 'sweet', icon: 'fa-cookie-bite', color: '#ff6b35' },
        { key: 'coffee', icon: 'fa-mug-hot', color: '#8338ec' },
        { key: 'cold', icon: 'fa-glass-water', color: '#00bbf9' }
    ];

    let html = `
        <div class="text-center mb-8">
            <div class="w-20 h-20 rounded-3xl mx-auto mb-4 flex items-center justify-center text-white text-3xl"
                 style="background:linear-gradient(135deg,var(--accent),var(--blob2))">
                <i class="fas fa-book-open"></i>
            </div>
            <h2 class="text-3xl font-black mb-2">${t('fullMenu')}</h2>
            <p class="opacity-60">${t('menuWelcome')}</p>
        </div>`;

    let pageNum = 1;
    categories.forEach(cat => {
        const items = menuData.filter(m => m.category === cat.key);
        if (items.length === 0) return;

        html += `
            <div class="liquid-glass rounded-3xl p-5 mb-6">
                <div class="flex items-center gap-3 mb-4">
                    <div class="w-10 h-10 rounded-2xl flex items-center justify-center text-white" style="background:${cat.color}">
                        <i class="fas ${cat.icon}"></i>
                    </div>
                    <div>
                        <h3 class="text-lg font-black">${t('cat' + cat.key.charAt(0).toUpperCase() + cat.key.slice(1))}</h3>
                        <span class="text-xs opacity-40">پەڕە ${pageNum} لە 4</span>
                    </div>
                </div>
                <div class="space-y-3">`;

        items.forEach(item => {
            html += `
                <div class="flex items-center gap-3 p-3 rounded-2xl" style="background:rgba(255,255,255,0.05)">
                    <img src="${item.image_url || 'https://picsum.photos/seed/def/100/100'}" class="w-16 h-16 rounded-2xl object-cover flex-shrink-0"
                         onerror="this.src='https://picsum.photos/seed/def/100/100'" alt="${getItemName(item)}">
                    <div class="flex-1 min-w-0">
                        <h4 class="font-bold text-sm">${getItemName(item)}</h4>
                        <p class="font-black text-sm mt-1" style="color:var(--accent)">${formatPrice(item.price)}</p>
                    </div>
                </div>`;
        });

        html += `</div></div>`;
        pageNum++;
    });

    container.innerHTML = html;
}

// ======= ADMIN =======
const adminModal = document.getElementById('adminModal');

document.getElementById('adminBtn').addEventListener('click', () => {
    if (isAdminLoggedIn) {
        document.getElementById('adminLogin').style.display = 'none';
        document.getElementById('adminPanel').style.display = 'block';
        renderAdminItems();
    } else {
        document.getElementById('adminLogin').style.display = 'block';
        document.getElementById('adminPanel').style.display = 'none';
    }
    adminModal.classList.add('show');
});

document.getElementById('adminCloseBtn').addEventListener('click', () => adminModal.classList.remove('show'));
adminModal.addEventListener('click', (e) => { if (e.target === adminModal) adminModal.classList.remove('show'); });

document.getElementById('adminLoginBtn').addEventListener('click', () => {
    const pass = document.getElementById('adminPassInput').value;
    if (pass === ADMIN_PASSWORD) {
        isAdminLoggedIn = true;
        document.getElementById('adminLogin').style.display = 'none';
        document.getElementById('adminPanel').style.display = 'block';
        renderAdminItems();
        showToast(t('login') + ' ✓');
    } else {
        showToast(t('wrongPass'), 'error');
    }
});

document.getElementById('adminLogoutBtn').addEventListener('click', () => {
    isAdminLoggedIn = false;
    adminModal.classList.remove('show');
});

// Add item
document.getElementById('adminAddBtn').addEventListener('click', async () => {
    const cat = document.getElementById('adminCat').value;
    const nameKu = document.getElementById('adminNameKu').value.trim();
    const nameEn = document.getElementById('adminNameEn').value.trim();
    const nameAr = document.getElementById('adminNameAr').value.trim();
    const price = parseInt(document.getElementById('adminPrice').value) || 0;
    const imgUrl = document.getElementById('adminImage').value.trim();

    if (!nameKu || price <= 0) { showToast('ناو و نرخ پێویستە', 'error'); return; }

    const newItem = { category: cat, name_ku: nameKu, name_en: nameEn || null, name_ar: nameAr || null, price, image_url: imgUrl || null };

    if (supabase) {
        try {
            const { data, error } = await supabase.from('menu_items').insert(newItem).select();
            if (!error && data) { menuData.push(data[0]); }
            else { menuData.push({ ...newItem, id: 'local_' + Date.now() }); }
        } catch(e) { menuData.push({ ...newItem, id: 'local_' + Date.now() }); }
    } else {
        menuData.push({ ...newItem, id: 'local_' + Date.now() });
    }

    // Clear inputs
    ['adminNameKu','adminNameEn','adminNameAr','adminPrice','adminImage'].forEach(id => document.getElementById(id).value = '');
    renderAdminItems(); renderOrderPage(); renderFullMenu();
    showToast(t('added') + ' ✓');
});

// Render admin items list
function renderAdminItems() {
    const list = document.getElementById('adminItemsList');
    list.innerHTML = '';

    menuData.forEach(item => {
        const row = document.createElement('div');
        row.className = 'liquid-glass rounded-2xl p-3 flex items-center gap-3';
        row.innerHTML = `
            <img src="${item.image_url || 'https://picsum.photos/seed/def/80/80'}" class="w-12 h-12 rounded-xl object-cover flex-shrink-0"
                 onerror="this.src='https://picsum.photos/seed/def/80/80'">
            <div class="flex-1 min-w-0">
                <p class="font-bold text-sm truncate">${getItemName(item)}</p>
                <p class="text-xs opacity-50">${formatPrice(item.price)}</p>
            </div>
            <div class="flex gap-2 flex-shrink-0">
                <button class="admin-edit-btn w-8 h-8 rounded-xl flex items-center justify-center text-xs" style="background:rgba(59,130,246,0.2);color:#3b82f6;border:none;cursor:pointer" data-id="${item.id}">
                    <i class="fas fa-pen"></i>
                </button>
                <button class="admin-del-btn w-8 h-8 rounded-xl flex items-center justify-center text-xs" style="background:rgba(239,68,68,0.2);color:#ef4444;border:none;cursor:pointer" data-id="${item.id}">
                    <i class="fas fa-trash"></i>
                </button>
            </div>`;

        // Edit button
        row.querySelector('.admin-edit-btn').addEventListener('click', () => showEditModal(item));
        // Delete button
        row.querySelector('.admin-del-btn').addEventListener('click', async () => {
            if (!confirm(t('confirmDelete'))) return;
            if (supabase) {
                try { await supabase.from('menu_items').delete().eq('id', item.id); } catch(e) {}
            }
            menuData = menuData.filter(m => m.id !== item.id);
            renderAdminItems(); renderOrderPage(); renderFullMenu();
            showToast(t('deleted') + ' ✓');
        });

        list.appendChild(row);
    });
}

// Edit modal
function showEditModal(item) {
    const overlay = document.createElement('div');
    overlay.className = 'fixed inset-0 z-[150] flex items-center justify-center p-6';
    overlay.style.cssText = 'background:rgba(0,0,0,0.7);backdrop-filter:blur(10px)';
    overlay.innerHTML = `
        <div class="liquid-glass rounded-3xl p-6 w-full max-w-sm space-y-3" style="color:inherit">
            <h4 class="font-black text-lg text-center">${t('edit')}</h4>
            <input class="admin-input edit-nameKu" value="${item.name_ku || ''}" placeholder="${t('nameKu')}">
            <input class="admin-input edit-nameEn" value="${item.name_en || ''}" placeholder="${t('nameEn')}">
            <input class="admin-input edit-nameAr" value="${item.name_ar || ''}" placeholder="${t('nameAr')}">
            <input class="admin-input edit-price" type="number" value="${item.price || 0}" placeholder="${t('price')}">
            <input class="admin-input edit-img" value="${item.image_url || ''}" placeholder="${t('imgUrl')}">
            <div class="flex gap-3">
                <button class="flex-1 py-3 rounded-2xl text-white font-bold cursor-pointer border-none" style="background:var(--accent)">${t('save')}</button>
                <button class="flex-1 py-3 rounded-2xl liquid-glass font-bold cursor-pointer" style="color:inherit">${t('cancel')}</button>
            </div>
        </div>`;

    const saveBtn = overlay.querySelectorAll('button')[0];
    const cancelBtn = overlay.querySelectorAll('button')[1];

    saveBtn.addEventListener('click', async () => {
        const updates = {
            name_ku: overlay.querySelector('.edit-nameKu').value.trim(),
            name_en: overlay.querySelector('.edit-nameEn').value.trim() || null,
            name_ar: overlay.querySelector('.edit-nameAr').value.trim() || null,
            price: parseInt(overlay.querySelector('.edit-price').value) || 0,
            image_url: overlay.querySelector('.edit-img').value.trim() || null
        };
        if (supabase) {
            try { await supabase.from('menu_items').update(updates).eq('id', item.id); } catch(e) {}
        }
        Object.assign(item, updates);
        overlay.remove();
        renderAdminItems(); renderOrderPage(); renderFullMenu();
        showToast(t('updated') + ' ✓');
    });

    cancelBtn.addEventListener('click', () => overlay.remove());
    overlay.addEventListener('click', (e) => { if (e.target === overlay) overlay.remove(); });
    document.body.appendChild(overlay);
}

// ======= INITIALIZE APP =======
async function initApp() {
    applyTheme();
    await Promise.all([fetchMenu(), fetchGallery()]);
    applyLanguage();
    renderTables();
    renderOrderPage();
    renderGallery();
    renderFullMenu();
    document.getElementById('loadingOverlay').style.opacity = '0';
    setTimeout(() => document.getElementById('loadingOverlay').style.display = 'none', 500);
}

initApp();
</script>
</body>
</html>
