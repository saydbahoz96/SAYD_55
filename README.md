<!DOCTYPE html>
<html lang="ku" dir="rtl" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SAYD_55</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Arabic:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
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
            --text-primary: #1a1a2e; --text-muted: rgba(26,26,46,0.6);
        }
        .dark {
            --glass-bg: rgba(20,20,25,0.6); --glass-border: rgba(255,255,255,0.12);
            --blob1: #ff6b35; --blob2: #7b2ff7; --blob3: #00f5d4;
            --text-primary: #e8e8f0; --text-muted: rgba(232,232,240,0.5);
        }
        * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; scrollbar-width:none; }
        *::-webkit-scrollbar { display:none; }
        html, body { height:100%; overflow:hidden; font-family:'Noto Sans Arabic',sans-serif; }
        body { transition: background-color 0.5s, color 0.5s; color: var(--text-primary); }
        body.light-bg { background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%); }
        body.dark-bg { background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%); }

        .blob { position:fixed; border-radius:50%; filter:blur(80px); opacity:0.45; z-index:0; pointer-events:none;
            animation: blobFloat 12s ease-in-out infinite alternate; }
        .blob-1 { width:300px; height:300px; background:var(--blob1); top:-50px; left:-50px; }
        .blob-2 { width:350px; height:350px; background:var(--blob2); bottom:-80px; right:-60px; animation-delay:-4s; }
        .blob-3 { width:250px; height:250px; background:var(--blob3); top:40%; left:50%; animation-delay:-8s; }
        @keyframes blobFloat {
            0% { transform:translate(0,0) scale(1) rotate(0deg); border-radius:60% 40% 30% 70%/60% 30% 70% 40%; }
            33% { transform:translate(30px,-50px) scale(1.1) rotate(120deg); border-radius:30% 60% 70% 40%/50% 60% 30% 60%; }
            66% { transform:translate(-20px,20px) scale(0.9) rotate(240deg); border-radius:50% 60% 30% 60%/30% 50% 70% 60%; }
            100% { transform:translate(10px,-30px) scale(1.05) rotate(360deg); border-radius:40% 60% 50% 50%/60% 40% 60% 40%; }
        }

        .liquid-glass {
            background: var(--glass-bg); backdrop-filter: blur(var(--glass-blur)) saturate(180%);
            -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(180%);
            border: 1px solid var(--glass-border);
            box-shadow: 0 8px 32px rgba(0,0,0,0.08), inset 0 1px 0 rgba(255,255,255,0.15);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .liquid-glass:active { transform: scale(0.97); }

        #bottomNav {
            backdrop-filter: blur(25px) saturate(200%); -webkit-backdrop-filter: blur(25px) saturate(200%);
            background: var(--glass-bg); border-top: 1px solid var(--glass-border);
            box-shadow: 0 -5px 30px rgba(0,0,0,0.08);
        }
        .nav-item { position:relative; transition: all 0.3s ease; }
        .nav-item.active .nav-icon { color: var(--accent); transform: translateY(-4px) scale(1.15); }
        .nav-item.active .nav-label { color: var(--accent); opacity:1; transform:translateY(0); }
        .nav-icon { transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); font-size:1.4rem; color: var(--text-muted); }
        .nav-label { transition: all 0.3s ease; font-size:0.65rem; opacity:0.5; transform:translateY(5px); color: var(--text-muted); }
        .nav-indicator {
            position:absolute; top:-2px; left:50%; transform:translateX(-50%) scaleX(0);
            width:30px; height:4px; border-radius:0 0 10px 10px; background:var(--accent);
            transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
            box-shadow: 0 2px 10px var(--accent-glow);
        }
        .nav-item.active .nav-indicator { transform:translateX(-50%) scaleX(1); }

        .page { position:absolute; inset:0; padding:70px 16px 90px; overflow-y:auto; z-index:1;
            opacity:0; transform:translateY(30px) scale(0.95); pointer-events:none;
            transition: opacity 0.5s cubic-bezier(0.4,0,0.2,1), transform 0.5s cubic-bezier(0.4,0,0.2,1); }
        .page.active { opacity:1; transform:translateY(0) scale(1); pointer-events:auto; }

        #appHeader {
            backdrop-filter: blur(20px) saturate(180%); -webkit-backdrop-filter: blur(20px) saturate(180%);
            background: var(--glass-bg); border-bottom: 1px solid var(--glass-border);
        }

        .menu-card { border-radius:20px; overflow:hidden; position:relative; }
        .menu-card img { width:100%; height:150px; object-fit:cover; transition:transform 0.5s ease; }

        .qty-btn { width:34px; height:34px; border-radius:12px; display:flex; align-items:center; justify-content:center;
            font-weight:700; font-size:1.2rem; transition:all 0.2s; cursor:pointer; border:none; }
        .qty-btn:active { transform:scale(0.8); }

        #adminModal { transition: opacity 0.3s, visibility 0.3s; }
        #adminModal.show { opacity:1; visibility:visible; }
        #adminModal .modal-body { transition: transform 0.4s cubic-bezier(0.34,1.56,0.64,1), opacity 0.3s;
            transform:scale(0.8) translateY(40px); opacity:0; }
        #adminModal.show .modal-body { transform:scale(1) translateY(0); opacity:1; }

        .table-btn { aspect-ratio:1; border-radius:20px; font-size:1.5rem; font-weight:900;
            display:flex; flex-direction:column; align-items:center; justify-content:center; gap:4px; cursor:pointer; border:none;
            transition: transform 0.3s, box-shadow 0.3s; }
        .table-btn:active { transform:scale(0.93)!important; }

        .gallery-item { border-radius:16px; overflow:hidden; position:relative; cursor:pointer; }
        .gallery-item img { width:100%; height:100%; object-fit:cover; transition:transform 0.5s; }
        .gallery-overlay {
            position:absolute; inset:0; background:linear-gradient(transparent 40%, rgba(0,0,0,0.75));
            display:flex; align-items:flex-end; justify-content:center; padding:12px;
            opacity:0; transition:opacity 0.3s;
        }
        .gallery-item.touched .gallery-overlay { opacity:1; }

        .toast { position:fixed; top:80px; left:50%; transform:translateX(-50%) translateY(-100px);
            z-index:9999; padding:12px 24px; border-radius:16px; font-weight:600; font-size:0.9rem;
            transition: transform 0.5s cubic-bezier(0.34,1.56,0.64,1); pointer-events:none; }
        .toast.show { transform:translateX(-50%) translateY(0); }

        .ripple { position:absolute; border-radius:50%; background:rgba(255,255,255,0.3); transform:scale(0);
            animation:rippleAnim 0.6s ease-out; pointer-events:none; z-index:5; }
        @keyframes rippleAnim { to { transform:scale(4); opacity:0; } }

        .float-shape { position:fixed; border-radius:50%; border:1px solid var(--glass-border); opacity:0.12; z-index:0; pointer-events:none; }
        .fs-1 { width:100px; height:100px; top:20%; right:-30px; animation:floatSpin 20s linear infinite; }
        .fs-2 { width:60px; height:60px; bottom:30%; left:-20px; animation:floatSpin 15s linear infinite reverse; }
        @keyframes floatSpin { to { transform:rotate(360deg) translateY(-20px); } }

        .cat-chip { padding:8px 20px; border-radius:50px; font-size:0.82rem; font-weight:600;
            transition:all 0.3s; cursor:pointer; white-space:nowrap; border:1px solid var(--glass-border);
            background:var(--glass-bg); backdrop-filter:blur(10px); color: var(--text-primary); }
        .cat-chip.active { background:var(--accent); color:white; border-color:var(--accent);
            box-shadow:0 4px 15px var(--accent-glow); }

        .admin-input { width:100%; padding:12px 16px; border-radius:14px; border:1px solid var(--glass-border);
            background:var(--glass-bg); backdrop-filter:blur(10px); color:var(--text-primary); font-family:inherit; font-size:0.9rem;
            outline:none; transition:border-color 0.3s; }
        .admin-input:focus { border-color:var(--accent); }
        .admin-input::placeholder { color: var(--text-muted); }
        select.admin-input { appearance:none; cursor:pointer; }

        @keyframes pulse { 0%,100%{box-shadow:0 0 0 0 var(--accent-glow)} 50%{box-shadow:0 0 0 12px transparent} }
        .pulse-send { animation:pulse 2s infinite; }

        .spinner { width:40px; height:40px; border:3px solid var(--glass-border); border-top-color:var(--accent);
            border-radius:50%; animation:spin 0.8s linear infinite; }
        @keyframes spin { to{transform:rotate(360deg)} }

        .edit-overlay { position:fixed; inset:0; z-index:150; display:flex; align-items:center; justify-content:center; padding:24px;
            background:rgba(0,0,0,0.7); backdrop-filter:blur(10px); opacity:0; pointer-events:none; transition:opacity 0.3s; }
        .edit-overlay.show { opacity:1; pointer-events:auto; }
        .edit-overlay .edit-box { transform:scale(0.85) translateY(30px); transition:transform 0.4s cubic-bezier(0.34,1.56,0.64,1); }
        .edit-overlay.show .edit-box { transform:scale(1) translateY(0); }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after { animation-duration:0.01ms!important; transition-duration:0.01ms!important; }
        }
    </style>
</head>
<body class="dark-bg font-kurdish">

    <div class="blob blob-1"></div>
    <div class="blob blob-2"></div>
    <div class="blob blob-3"></div>
    <div class="float-shape fs-1"></div>
    <div class="float-shape fs-2"></div>

    <div id="toast" class="toast liquid-glass"></div>

    <header id="appHeader" class="fixed top-0 left-0 right-0 z-50 px-4 py-3 flex items-center justify-between">
        <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-2xl flex items-center justify-center text-white font-black text-sm"
                 style="background:linear-gradient(135deg,var(--accent),var(--blob2))">S</div>
            <div>
                <h1 class="text-lg font-black leading-tight" data-i18n="brandName">SAYD_55</h1>
                <p class="text-xs" style="color:var(--text-muted)" data-i18n="brandSub">کەیف و تامێکی جیاواز</p>
            </div>
        </div>
        <div class="flex items-center gap-2">
            <select id="langSwitcher" class="w-10 h-10 rounded-2xl liquid-glass text-center text-sm font-bold cursor-pointer bg-transparent outline-none" style="color:var(--text-primary)">
                <option value="ku" style="background:#1a1a2e;color:white">ک</option>
                <option value="en" style="background:#1a1a2e;color:white">En</option>
                <option value="ar" style="background:#1a1a2e;color:white">ع</option>
            </select>
            <button id="themeToggle" class="w-10 h-10 rounded-2xl liquid-glass flex items-center justify-center cursor-pointer" style="color:var(--text-primary)" aria-label="Toggle theme">
                <i class="fas fa-moon text-sm"></i>
            </button>
            <button id="adminBtn" class="w-10 h-10 rounded-2xl liquid-glass flex items-center justify-center cursor-pointer" style="color:var(--text-primary)" aria-label="Admin">
                <i class="fas fa-lock text-sm"></i>
            </button>
        </div>
    </header>

    <main class="relative w-full h-full z-10">
        <section id="page-tables" class="page active">
            <div class="mb-6">
                <h2 class="text-2xl font-black mb-1" data-i18n="tablesTitle">مێزەکان</h2>
                <p class="text-sm" style="color:var(--text-muted)" data-i18n="tablesDesc">مێزێک هەڵبژێرە بۆ دەستپێکردنی ئۆردەر</p>
            </div>
            <div id="tablesGrid" class="grid grid-cols-3 gap-4"></div>
        </section>

        <section id="page-order" class="page">
            <div class="mb-4 flex items-center justify-between">
                <div>
                    <h2 class="text-xl font-black" data-i18n="orderTitle">ئۆردەر</h2>
                    <p id="orderTableLabel" class="text-sm" style="color:var(--text-muted)"></p>
                </div>
                <button id="clearOrderBtn" class="px-4 py-2 rounded-2xl liquid-glass text-sm font-bold cursor-pointer" style="color:var(--accent)" data-i18n="clearAll">پاککردنەوە</button>
            </div>
            <div id="categoryChips" class="flex gap-3 overflow-x-auto pb-3 mb-4"></div>
            <div id="menuGrid" class="grid grid-cols-2 gap-4 mb-6"></div>
            <div id="cartSection" class="liquid-glass rounded-3xl p-5" style="display:none">
                <h3 class="font-black text-lg mb-3" data-i18n="yourCart">سەبەتەکەت</h3>
                <div id="cartItems" class="space-y-3 mb-4 max-h-60 overflow-y-auto"></div>
                <div class="border-t pt-3 flex items-center justify-between" style="border-color:var(--glass-border)">
                    <span class="font-bold" style="color:var(--text-muted)" data-i18n="total">کۆی گشتی</span>
                    <span id="cartTotal" class="text-2xl font-black" style="color:var(--accent)">0 دینار</span>
                </div>
                <button id="sendOrderBtn" class="w-full mt-4 py-4 rounded-2xl text-white font-black text-lg pulse-send cursor-pointer border-none"
                        style="background:linear-gradient(135deg,var(--accent),var(--blob2))">
                    <i class="fas fa-paper-plane ml-2"></i><span data-i18n="sendOrder">ناردن</span>
                </button>
            </div>
        </section>

        <section id="page-gallery" class="page">
            <div class="mb-6">
                <h2 class="text-2xl font-black mb-1" data-i18n="galleryTitle">گەلەری</h2>
                <p class="text-sm" style="color:var(--text-muted)" data-i18n="galleryDesc">گرتە بکە لەسەر وێنە بۆ دانڵۆد</p>
            </div>
            <div id="galleryGrid" class="grid grid-cols-2 gap-3"></div>
        </section>

        <section id="page-menu" class="page">
            <div id="menuFullContent"></div>
        </section>
    </main>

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

    <!-- Admin Modal -->
    <div id="adminModal" class="fixed inset-0 z-[100] flex items-center justify-center p-6 opacity-0 invisible" style="background:rgba(0,0,0,0.6);backdrop-filter:blur(10px)">
        <div class="modal-body liquid-glass rounded-3xl p-6 w-full max-w-md max-h-[85vh] overflow-y-auto">
            <div id="adminLogin">
                <div class="text-center mb-6">
                    <div class="w-16 h-16 rounded-3xl mx-auto mb-3 flex items-center justify-center text-white text-2xl"
                         style="background:linear-gradient(135deg,var(--accent),var(--blob2))"><i class="fas fa-shield-halved"></i></div>
                    <h3 class="text-xl font-black" data-i18n="adminLogin">چوونەژوورەوەی بەڕێوبەر</h3>
                </div>
                <input id="adminPassInput" type="password" class="admin-input mb-4 text-center" placeholder="پاسۆرد" data-i18n-placeholder="password">
                <button id="adminLoginBtn" class="w-full py-3 rounded-2xl text-white font-bold cursor-pointer border-none"
                        style="background:linear-gradient(135deg,var(--accent),var(--blob2))" data-i18n="login">چوونەژوورەوە</button>
                <button id="adminCloseBtn" class="w-full py-3 mt-2 rounded-2xl liquid-glass font-bold cursor-pointer" style="color:var(--text-primary)" data-i18n="close">داخستن</button>
            </div>
            <div id="adminPanel" style="display:none">
                <div class="flex items-center justify-between mb-6">
                    <h3 class="text-xl font-black" data-i18n="adminPanel">پانێلی بەڕێوبەر</h3>
                    <button id="adminLogoutBtn" class="w-10 h-10 rounded-2xl liquid-glass flex items-center justify-center cursor-pointer" style="color:var(--accent)">
                        <i class="fas fa-right-from-bracket"></i>
                    </button>
                </div>
                <div class="space-y-3 mb-6">
                    <select id="adminCat" class="admin-input">
                        <option value="cake">کێک</option>
                        <option value="sweet">شیرینی</option>
                        <option value="coffee">قاوە</option>
                        <option value="cold">خواردنەوەی سارد</option>
                    </select>
                    <input id="adminNameKu" class="admin-input" placeholder="ناوی کوردی">
                    <input id="adminNameEn" class="admin-input" placeholder="Name (English)">
                    <input id="adminNameAr" class="admin-input" placeholder="الاسم (عربي)">
                    <input id="adminPrice" class="admin-input" type="number" placeholder="نرخ (دینار)">
                    <input id="adminImage" class="admin-input" placeholder="لینکی وێنە">
                    <button id="adminAddBtn" class="w-full py-3 rounded-2xl text-white font-bold cursor-pointer border-none"
                            style="background:linear-gradient(135deg,var(--accent),var(--blob2))">
                        <i class="fas fa-plus ml-2"></i><span data-i18n="addItem">زیادکردنی ئایتم</span>
                    </button>
                </div>
                <h4 class="font-bold mb-3" style="color:var(--text-muted)" data-i18n="existingItems">ئایتمەکانی ئێستا</h4>
                <div id="adminItemsList" class="space-y-3"></div>
            </div>
        </div>
    </div>

    <!-- Edit Modal (separate so it doesn't nest badly) -->
    <div id="editOverlay" class="edit-overlay">
        <div class="edit-box liquid-glass rounded-3xl p-6 w-full max-w-sm space-y-3">
            <h4 class="font-black text-lg text-center" data-i18n="edit">دەستکاری</h4>
            <input id="editNameKu" class="admin-input" placeholder="ناوی کوردی">
            <input id="editNameEn" class="admin-input" placeholder="Name (English)">
            <input id="editNameAr" class="admin-input" placeholder="الاسم (عربي)">
            <input id="editPrice" class="admin-input" type="number" placeholder="نرخ">
            <input id="editImg" class="admin-input" placeholder="لینکی وێنە">
            <div class="flex gap-3 pt-2">
                <button id="editSaveBtn" class="flex-1 py-3 rounded-2xl text-white font-bold cursor-pointer border-none" style="background:var(--accent)" data-i18n="save">پاشەکەوت</button>
                <button id="editCancelBtn" class="flex-1 py-3 rounded-2xl liquid-glass font-bold cursor-pointer" style="color:var(--text-primary)" data-i18n="cancel">هەڵوەشاندنەوە</button>
            </div>
        </div>
    </div>

    <!-- Loading -->
    <div id="loadingOverlay" class="fixed inset-0 z-[200] flex flex-col items-center justify-center gap-4" style="background:rgba(0,0,0,0.85);backdrop-filter:blur(20px)">
        <div class="spinner"></div>
        <p class="font-bold" style="color:var(--text-muted)" data-i18n="loading">چاوەڕوان بە...</p>
    </div>

<script>
/* =====================================================
   SUPABASE SQL — ئەمە لە SQL Editor ی Supabase جێبەجێ بکە
   =====================================================

CREATE TABLE IF NOT EXISTS menu_items (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    category TEXT NOT NULL CHECK (category IN ('cake','sweet','coffee','cold')),
    name_ku TEXT NOT NULL,
    name_en TEXT,
    name_ar TEXT,
    price INTEGER NOT NULL DEFAULT 0,
    image_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS gallery_images (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    image_url TEXT NOT NULL,
    caption_ku TEXT,
    caption_en TEXT,
    caption_ar TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

INSERT INTO menu_items (category, name_ku, name_en, name_ar, price, image_url) VALUES
('cake','کێکی چکلات','Chocolate Cake','كيك شوكولاتة',3500,'https://picsum.photos/seed/chocake/400/300'),
('cake','کێکی توت','Berry Cake','كيك توت',4000,'https://picsum.photos/seed/berrycake/400/300'),
('cake','کێکی vanilla','Vanilla Cake','كيك فانيلا',3000,'https://picsum.photos/seed/vancake/400/300'),
('cake','کێکی مورابا','Jam Cake','كيك مربا',3200,'https://picsum.photos/seed/jamcake/400/300'),
('sweet','باقلوا','Baklava','باقلوا',2500,'https://picsum.photos/seed/baklava/400/300'),
('sweet','کنافە','Kunafa','كنافة',3000,'https://picsum.photos/seed/kunafa/400/300'),
('sweet','بلەبورەک','Bleeborek','بليبورك',2000,'https://picsum.photos/seed/bleeb/400/300'),
('sweet','شیرینی نۆئەوڵ','Noel Sweet','حلوى نويل',1800,'https://picsum.photos/seed/noel/400/300'),
('coffee','ئێسپرێسۆ','Espresso','اسبريسو',1500,'https://picsum.photos/seed/espresso/400/300'),
('coffee','کاپوچینۆ','Cappuccino','كابتشينو',2000,'https://picsum.photos/seed/cappuc/400/300'),
('coffee','لاتێ','Latte','لاتيه',2500,'https://picsum.photos/seed/latte/400/300'),
('coffee','موکا','Mocha','موكا',2500,'https://picsum.photos/seed/mocha/400/300'),
('cold','لیمۆنادە','Lemonade','ليمونادة',1500,'https://picsum.photos/seed/lemon/400/300'),
('cold','ئاوی میوە','Fruit Juice','عصير فواكه',2000,'https://picsum.photos/seed/fruitj/400/300'),
('cold','مۆهیتۆ','Mojito','موهيتو',2500,'https://picsum.photos/seed/mojito/400/300');

INSERT INTO gallery_images (image_url, caption_ku, caption_en, caption_ar) VALUES
('https://picsum.photos/seed/cafe1/800/600','ناوەوەی کافێ','Cafe Interior','داخل الكافي'),
('https://picsum.photos/seed/cafe2/800/600','کێکە تازەکان','Fresh Cakes','كيك طازجة'),
('https://picsum.photos/seed/cafe3/800/600','ئامادەکردنی قاوە','Coffee Prep','تحضير القهوة'),
('https://picsum.photos/seed/cafe4/800/600','شیرینییەکان','Sweets','حلويات'),
('https://picsum.photos/seed/cafe5/800/600','خواردنەوەی سارد','Cold Drinks','مشروبات باردة'),
('https://picsum.photos/seed/cafe6/800/600','دیکۆر','Decoration','ديكور');

ALTER TABLE menu_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE gallery_images ENABLE ROW LEVEL SECURITY;
CREATE POLICY "pub_read_menu" ON menu_items FOR SELECT USING (true);
CREATE POLICY "pub_read_gallery" ON gallery_images FOR SELECT USING (true);
CREATE POLICY "full_menu" ON menu_items FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "full_gallery" ON gallery_images FOR ALL USING (true) WITH CHECK (true);

   ===================================================== */

// ======= CONFIG =======
// تەنها ئەم دوو دێڕە بگۆڕە بە URL و ANON KEY ی خۆت
// شێوازی دروست: https://xxxxx.supabase.co
var SUPABASE_URL = 'https://YOUR_PROJECT_ID.supabase.co';
var SUPABASE_KEY = 'YOUR_ANON_KEY_HERE';
var WHATSAPP_NUMBER = '9647505850338';
var ADMIN_PASSWORD = 'sayd';

// ======= INIT SUPABASE =======
var sb = null;
try {
    if (typeof window.supabase !== 'undefined' && SUPABASE_URL.indexOf('YOUR_PROJECT') === -1) {
        sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
    }
} catch(e) {
    sb = null;
}

// ======= STATE =======
var currentLang = localStorage.getItem('sayd_lang') || 'ku';
var isDark = localStorage.getItem('sayd_theme') !== 'light';
var selectedTable = null;
var currentCategory = 'all';
var cart = {};
var menuData = [];
var galleryData = [];
var isAdminLoggedIn = false;
var editingItemId = null;

// ======= TRANSLATIONS =======
var T = {
    ku: {
        brandName:'SAYD_55', brandSub:'کەیف و تامێکی جیاواز',
        tablesTitle:'مێزەکان', tablesDesc:'مێزێک هەڵبژێرە بۆ دەستپێکردنی ئۆردەر',
        table:'مێز', orderTitle:'ئۆردەر', orderForTable:'ئۆردەر بۆ مێزی',
        clearAll:'پاککردنەوە', yourCart:'سەبەتەکەت', total:'کۆی گشتی',
        currency:'دینار', sendOrder:'ناردن', galleryTitle:'گەلەری',
        galleryDesc:'گرتە بکە لەسەر وێنە بۆ دانڵۆد', download:'دانڵۆد',
        navTables:'مێزەکان', navOrder:'ئۆردەر', navGallery:'گەلەری',
        adminLogin:'چوونەژوورەوەی بەڕێوبەر', password:'پاسۆرد', login:'چوونەژوورەوە',
        close:'داخستن', adminPanel:'پانێلی بەڕێوبەر', addItem:'زیادکردنی ئایتم',
        existingItems:'ئایتمەکانی ئێستا', edit:'دەستکاری', delete:'سڕینەوە',
        save:'پاشەکەوت', cancel:'هەڵوەشاندنەوە',
        loading:'چاوەڕوان بە...', noData:'هیچ داتایەک نییە',
        selectTable:'تکایە سەرەتا مێزێک هەڵبژێرە',
        orderSent:'ئۆردەرەکەت نێردرا!', wrongPass:'پاسۆرد هەڵەیە!',
        added:'زیادکرا', deleted:'سڕایەوە', updated:'نوێکرایەوە',
        catAll:'هەمووی', catCake:'کێک', catSweet:'شیرینی', catCoffee:'قاوە', catCold:'خواردنەوەی سارد',
        fullMenu:'مینیۆی تەواو', menuWelcome:'بەخێربێیت بۆ SAYD_55',
        emptyCart:'سەبەتەکەت بەتاڵە', confirmDelete:'دڵنیای لە سڕینەوە؟',
        orderMsg:'ئۆردەری نوێ بۆ SAYD_55', page:'پەڕە', of:'لە'
    },
    en: {
        brandName:'SAYD_55', brandSub:'A Unique Taste & Vibe',
        tablesTitle:'Tables', tablesDesc:'Choose a table to start ordering',
        table:'Table', orderTitle:'Order', orderForTable:'Order for Table',
        clearAll:'Clear All', yourCart:'Your Cart', total:'Total',
        currency:'IQD', sendOrder:'Send Order', galleryTitle:'Gallery',
        galleryDesc:'Tap image to download', download:'Download',
        navTables:'Tables', navOrder:'Order', navGallery:'Gallery',
        adminLogin:'Admin Login', password:'Password', login:'Login',
        close:'Close', adminPanel:'Admin Panel', addItem:'Add Item',
        existingItems:'Existing Items', edit:'Edit', delete:'Delete',
        save:'Save', cancel:'Cancel',
        loading:'Loading...', noData:'No data available',
        selectTable:'Please select a table first',
        orderSent:'Your order has been sent!', wrongPass:'Wrong password!',
        added:'Added', deleted:'Deleted', updated:'Updated',
        catAll:'All', catCake:'Cake', catSweet:'Sweets', catCoffee:'Coffee', catCold:'Cold Drinks',
        fullMenu:'Full Menu', menuWelcome:'Welcome to SAYD_55',
        emptyCart:'Your cart is empty', confirmDelete:'Are you sure to delete?',
        orderMsg:'New order for SAYD_55', page:'Page', of:'of'
    },
    ar: {
        brandName:'SAYD_55', brandSub:'طعم وأجواء فريدة',
        tablesTitle:'الطاولات', tablesDesc:'اختر طاولة لبدء الطلب',
        table:'طاولة', orderTitle:'الطلب', orderForTable:'طلب لطاولة',
        clearAll:'مسح الكل', yourCart:'سلتك', total:'المجموع',
        currency:'دينار', sendOrder:'إرسال الطلب', galleryTitle:'المعرض',
        galleryDesc:'اضغط على الصورة للتحميل', download:'تحميل',
        navTables:'الطاولات', navOrder:'الطلب', navGallery:'المعرض',
        adminLogin:'تسجيل دخول المدير', password:'كلمة المرور', login:'تسجيل الدخول',
        close:'إغلاق', adminPanel:'لوحة المدير', addItem:'إضافة عنصر',
        existingItems:'العناصر الحالية', edit:'تعديل', delete:'حذف',
        save:'حفظ', cancel:'إلغاء',
        loading:'جاري التحميل...', noData:'لا توجد بيانات',
        selectTable:'يرجى اختيار طاولة أولاً',
        orderSent:'تم إرسال طلبك!', wrongPass:'كلمة مرور خاطئة!',
        added:'تمت الإضافة', deleted:'تم الحذف', updated:'تم التحديث',
        catAll:'الكل', catCake:'كيك', catSweet:'حلويات', catCoffee:'قهوة', catCold:'مشروبات باردة',
        fullMenu:'القائمة الكاملة', menuWelcome:'مرحباً بك في SAYD_55',
        emptyCart:'سلتك فارغة', confirmDelete:'هل أنت متأكد من الحذف؟',
        orderMsg:'طلب جديد لـ SAYD_55', page:'صفحة', of:'من'
    }
};

function t(k) { return (T[currentLang] && T[currentLang][k]) || T.ku[k] || k; }

// ======= FALLBACK DATA =======
var fallbackMenu = [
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
var fallbackGallery = [
    {id:'g1',image_url:'https://picsum.photos/seed/cafe1/800/600',caption_ku:'ناوەوەی کافێ'},
    {id:'g2',image_url:'https://picsum.photos/seed/cafe2/800/600',caption_ku:'کێکە تازەکان'},
    {id:'g3',image_url:'https://picsum.photos/seed/cafe3/800/600',caption_ku:'ئامادەکردنی قاوە'},
    {id:'g4',image_url:'https://picsum.photos/seed/cafe4/800/600',caption_ku:'شیرینییەکان'},
    {id:'g5',image_url:'https://picsum.photos/seed/cafe5/800/600',caption_ku:'خواردنەوەی سارد'},
    {id:'g6',image_url:'https://picsum.photos/seed/cafe6/800/600',caption_ku:'دیکۆر'}
];

// ======= HELPERS =======
function itemName(item) {
    if (currentLang === 'en' && item.name_en) return item.name_en;
    if (currentLang === 'ar' && item.name_ar) return item.name_ar;
    return item.name_ku || '';
}
function fmtPrice(p) { return p.toLocaleString() + ' ' + t('currency'); }
function safeImg(url, w, h) { return url || 'https://picsum.photos/seed/def' + w + '/' + h; }

function showToast(msg, type) {
    var el = document.getElementById('toast');
    el.textContent = msg;
    el.style.background = (type === 'error') ? 'rgba(220,38,38,0.92)' : 'rgba(16,185,129,0.92)';
    el.style.color = '#fff';
    el.classList.add('show');
    clearTimeout(el._timer);
    el._timer = setTimeout(function() { el.classList.remove('show'); }, 2500);
}

function addRipple(e, el) {
    var r = document.createElement('span');
    r.className = 'ripple';
    var rect = el.getBoundingClientRect();
    var s = Math.max(rect.width, rect.height);
    r.style.width = r.style.height = s + 'px';
    var cx = (e.touches ? e.touches[0].clientX : e.clientX);
    var cy = (e.touches ? e.touches[0].clientY : e.clientY);
    r.style.left = (cx - rect.left - s / 2) + 'px';
    r.style.top = (cy - rect.top - s / 2) + 'px';
    el.style.position = 'relative';
    el.style.overflow = 'hidden';
    el.appendChild(r);
    setTimeout(function() { if (r.parentNode) r.parentNode.removeChild(r); }, 600);
}

// ======= DATA =======
function fetchMenu() {
    if (sb) {
        return sb.from('menu_items').select('*').order('category').then(function(res) {
            if (!res.error && res.data && res.data.length > 0) { menuData = res.data; }
            else { menuData = fallbackMenu.slice(); }
        }).catch(function() { menuData = fallbackMenu.slice(); });
    }
    return Promise.resolve().then(function() { menuData = fallbackMenu.slice(); });
}

function fetchGallery() {
    if (sb) {
        return sb.from('gallery_images').select('*').order('created_at', {ascending:false}).then(function(res) {
            if (!res.error && res.data && res.data.length > 0) { galleryData = res.data; }
            else { galleryData = fallbackGallery.slice(); }
        }).catch(function() { galleryData = fallbackGallery.slice(); });
    }
    return Promise.resolve().then(function() { galleryData = fallbackGallery.slice(); });
}

// ======= NAVIGATION =======
function navigateTo(name) {
    var pages = document.querySelectorAll('.page');
    for (var i = 0; i < pages.length; i++) pages[i].classList.remove('active');
    var target = document.getElementById('page-' + name);
    if (target) target.classList.add('active');

    var navs = document.querySelectorAll('.nav-item');
    for (var i = 0; i < navs.length; i++) navs[i].classList.remove('active');
    var nav = document.querySelector('.nav-item[data-page="' + name + '"]');
    if (nav) nav.classList.add('active');

    if (name === 'menu') renderFullMenu();
}

var navItems = document.querySelectorAll('.nav-item');
for (var i = 0; i < navItems.length; i++) {
    (function(item) {
        item.addEventListener('click', function(e) {
            addRipple(e, item);
            navigateTo(item.getAttribute('data-page'));
        });
    })(navItems[i]);
}

// ======= THEME =======
function applyTheme() {
    var body = document.body;
    var icon = document.querySelector('#themeToggle i');
    if (isDark) {
        body.classList.remove('light-bg');
        body.classList.add('dark-bg');
        document.documentElement.classList.add('dark');
        icon.className = 'fas fa-moon text-sm';
    } else {
        body.classList.remove('dark-bg');
        body.classList.add('light-bg');
        document.documentElement.classList.remove('dark');
        icon.className = 'fas fa-sun text-sm';
    }
    localStorage.setItem('sayd_theme', isDark ? 'dark' : 'light');
}

document.getElementById('themeToggle').addEventListener('click', function(e) {
    addRipple(e, this);
    isDark = !isDark;
    applyTheme();
});

// ======= LANGUAGE =======
function applyLanguage() {
    var dir = currentLang === 'en' ? 'ltr' : 'rtl';
    document.documentElement.lang = currentLang;
    document.documentElement.dir = dir;
    document.getElementById('langSwitcher').value = currentLang;

    var els = document.querySelectorAll('[data-i18n]');
    for (var i = 0; i < els.length; i++) {
        var k = els[i].getAttribute('data-i18n');
        if (T[currentLang][k]) els[i].textContent = T[currentLang][k];
    }
    var pls = document.querySelectorAll('[data-i18n-placeholder]');
    for (var i = 0; i < pls.length; i++) {
        var k = pls[i].getAttribute('data-i18n-placeholder');
        if (T[currentLang][k]) pls[i].placeholder = T[currentLang][k];
    }
    localStorage.setItem('sayd_lang', currentLang);
    renderTables();
    renderOrderPage();
    renderGallery();
    renderFullMenu();
}

document.getElementById('langSwitcher').addEventListener('change', function() {
    currentLang = this.value;
    applyLanguage();
});

// ======= TABLES =======
function renderTables() {
    var grid = document.getElementById('tablesGrid');
    grid.innerHTML = '';
    var colors = [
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
    for (var i = 1; i <= 15; i++) {
        (function(num) {
            var btn = document.createElement('button');
            btn.className = 'table-btn liquid-glass text-white';
            btn.style.background = colors[(num - 1) % colors.length];
            btn.innerHTML = '<i class="fas fa-utensils text-lg"></i><span class="text-sm">' + t('table') + ' ' + num + '</span>';
            if (selectedTable === num) {
                btn.style.boxShadow = '0 0 0 3px var(--accent), 0 0 25px var(--accent-glow)';
                btn.style.transform = 'scale(1.05)';
            }
            btn.addEventListener('click', function(e) {
                addRipple(e, btn);
                selectedTable = num;
                cart = {};
                renderTables();
                navigateTo('order');
            });
            grid.appendChild(btn);
        })(i);
    }
}

// ======= ORDER PAGE =======
function renderOrderPage() {
    document.getElementById('orderTableLabel').textContent = selectedTable ? (t('orderForTable') + ' ' + selectedTable) : t('selectTable');

    // Chips
    var chipsEl = document.getElementById('categoryChips');
    chipsEl.innerHTML = '';
    var cats = ['all','cake','sweet','coffee','cold'];
    for (var c = 0; c < cats.length; c++) {
        (function(cat) {
            var chip = document.createElement('div');
            chip.className = 'cat-chip' + (currentCategory === cat ? ' active' : '');
            var key = 'cat' + cat.charAt(0).toUpperCase() + cat.slice(1);
            chip.textContent = t(key);
            chip.addEventListener('click', function() {
                currentCategory = cat;
                renderOrderPage();
            });
            chipsEl.appendChild(chip);
        })(cats[c]);
    }

    // Menu grid
    var grid = document.getElementById('menuGrid');
    grid.innerHTML = '';
    var filtered = currentCategory === 'all' ? menuData : menuData.filter(function(it) { return it.category === currentCategory; });

    if (filtered.length === 0) {
        grid.innerHTML = '<div class="col-span-2 text-center py-12" style="color:var(--text-muted)"><i class="fas fa-box-open text-4xl mb-3 block"></i>' + t('noData') + '</div>';
    }

    for (var i = 0; i < filtered.length; i++) {
        (function(item) {
            var qty = cart[item.id] || 0;
            var card = document.createElement('div');
            card.className = 'menu-card liquid-glass';
            card.innerHTML =
                '<div class="overflow-hidden">' +
                    '<img src="' + safeImg(item.image_url, 400, 300) + '" alt="' + itemName(item) + '" loading="lazy" onerror="this.src=\'https://picsum.photos/seed/fallback/400/300\'">' +
                '</div>' +
                '<div class="p-3">' +
                    '<h4 class="font-bold text-sm mb-1 truncate">' + itemName(item) + '</h4>' +
                    '<p class="text-xs font-black mb-2" style="color:var(--accent)">' + fmtPrice(item.price) + '</p>' +
                    '<div class="flex items-center justify-center gap-3">' +
                        '<button class="qty-btn" style="background:rgba(239,68,68,0.2);color:#ef4444" data-action="dec" data-id="' + item.id + '">-</button>' +
                        '<span class="font-black text-lg w-6 text-center">' + qty + '</span>' +
                        '<button class="qty-btn" style="background:rgba(16,185,129,0.2);color:#10b981" data-action="inc" data-id="' + item.id + '">+</button>' +
                    '</div>' +
                '</div>';

            var btns = card.querySelectorAll('.qty-btn');
            for (var b = 0; b < btns.length; b++) {
                (function(btn) {
                    btn.addEventListener('click', function(e) {
                        e.stopPropagation();
                        addRipple(e, btn);
                        var id = btn.getAttribute('data-id');
                        var action = btn.getAttribute('data-action');
                        if (action === 'inc') {
                            cart[id] = (cart[id] || 0) + 1;
                        } else {
                            if (cart[id] > 0) cart[id]--;
                            if (cart[id] === 0) delete cart[id];
                        }
                        renderOrderPage();
                    });
                })(btns[b]);
            }
            grid.appendChild(card);
        })(filtered[i]);
    }

    renderCart();
}

function renderCart() {
    var section = document.getElementById('cartSection');
    var itemsEl = document.getElementById('cartItems');
    var totalEl = document.getElementById('cartTotal');
    var ids = [];
    for (var k in cart) { if (cart[k] > 0) ids.push(k); }

    if (ids.length === 0) {
        section.style.display = 'none';
        return;
    }
    section.style.display = 'block';
    itemsEl.innerHTML = '';

    var total = 0;
    for (var i = 0; i < ids.length; i++) {
        (function(id) {
            var item = null;
            for (var j = 0; j < menuData.length; j++) {
                if (menuData[j].id === id) { item = menuData[j]; break; }
            }
            if (!item) return;
            var sub = item.price * cart[id];
            total += sub;

            var row = document.createElement('div');
            row.className = 'flex items-center justify-between py-2';
            row.style.borderBottom = '1px solid var(--glass-border)';
            row.innerHTML =
                '<div class="flex-1 min-w-0">' +
                    '<p class="font-bold text-sm truncate">' + itemName(item) + '</p>' +
                    '<p class="text-xs" style="color:var(--text-muted)">' + fmtPrice(item.price) + ' x ' + cart[id] + '</p>' +
                '</div>' +
                '<div class="flex items-center gap-2">' +
                    '<span class="font-black text-sm" style="color:var(--accent)">' + fmtPrice(sub) + '</span>' +
                    '<button class="w-7 h-7 rounded-lg flex items-center justify-center text-xs" style="background:rgba(239,68,68,0.2);color:#ef4444;border:none;cursor:pointer" data-remove="' + id + '">' +
                        '<i class="fas fa-trash-alt"></i>' +
                    '</button>' +
                '</div>';

            row.querySelector('[data-remove]').addEventListener('click', function() {
                delete cart[id];
                renderOrderPage();
            });
            itemsEl.appendChild(row);
        })(ids[i]);
    }
    totalEl.textContent = fmtPrice(total);
}

document.getElementById('clearOrderBtn').addEventListener('click', function(e) {
    addRipple(e, this);
    cart = {};
    renderOrderPage();
});

document.getElementById('sendOrderBtn').addEventListener('click', function(e) {
    addRipple(e, this);
    if (!selectedTable) { showToast(t('selectTable'), 'error'); return; }
    var ids = [];
    for (var k in cart) { if (cart[k] > 0) ids.push(k); }
    if (ids.length === 0) { showToast(t('emptyCart'), 'error'); return; }

    var msg = '*' + t('orderMsg') + '*\n';
    msg += '*' + t('table') + ':* ' + selectedTable + '\n';
    msg += '-------------------\n';
    var total = 0;
    for (var i = 0; i < ids.length; i++) {
        var item = null;
        for (var j = 0; j < menuData.length; j++) {
            if (menuData[j].id === ids[i]) { item = menuData[j]; break; }
        }
        if (!item) continue;
        var sub = item.price * cart[ids[i]];
        total += sub;
        msg += '*' + itemName(item) + '* x' + cart[ids[i]] + ' = ' + fmtPrice(sub) + '\n';
    }
    msg += '-------------------\n';
    msg += '*' + t('total') + ':* ' + fmtPrice(total) + '\n';

    window.open('https://wa.me/' + WHATSAPP_NUMBER + '?text=' + encodeURIComponent(msg), '_blank');
    showToast(t('orderSent'));
    cart = {};
    renderOrderPage();
});

// ======= GALLERY =======
function renderGallery() {
    var grid = document.getElementById('galleryGrid');
    grid.innerHTML = '';
    if (galleryData.length === 0) {
        grid.innerHTML = '<div class="col-span-2 text-center py-12" style="color:var(--text-muted)"><i class="fas fa-image text-4xl mb-3 block"></i>' + t('noData') + '</div>';
        return;
    }
    for (var i = 0; i < galleryData.length; i++) {
        (function(img) {
            var item = document.createElement('div');
            item.className = 'gallery-item';
            item.style.height = '200px';
            var caption = img['caption_' + currentLang] || img.caption_ku || '';
            item.innerHTML =
                '<img src="' + img.image_url + '" alt="' + caption + '" loading="lazy" onerror="this.src=\'https://picsum.photos/seed/gf/400/300\'">' +
                '<div class="gallery-overlay">' +
                    '<button class="dl-btn px-4 py-2 rounded-xl text-white text-sm font-bold flex items-center gap-2" style="background:var(--accent);border:none;cursor:pointer">' +
                        '<i class="fas fa-download"></i> ' + t('download') +
                    '</button>' +
                '</div>';

            // Touch support for mobile
            item.addEventListener('click', function(e) {
                // Toggle overlay
                var wasTouched = item.classList.contains('touched');
                // Remove touched from all
                var all = document.querySelectorAll('.gallery-item');
                for (var g = 0; g < all.length; g++) all[g].classList.remove('touched');
                if (!wasTouched) {
                    item.classList.add('touched');
                }
            });

            item.querySelector('.dl-btn').addEventListener('click', function(e) {
                e.stopPropagation();
                downloadImage(img.image_url, caption);
            });
            grid.appendChild(item);
        })(galleryData[i]);
    }
}

function downloadImage(url, name) {
    showToast(t('loading'));
    fetch(url).then(function(res) {
        return res.blob();
    }).then(function(blob) {
        var blobUrl = URL.createObjectURL(blob);
        var a = document.createElement('a');
        a.href = blobUrl;
        a.download = (name || 'sayd55') + '.jpg';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(blobUrl);
        showToast(t('download') + ' \u2713');
    }).catch(function() {
        window.open(url, '_blank');
    });
}

// ======= FULL MENU =======
function renderFullMenu() {
    var container = document.getElementById('menuFullContent');
    var categories = [
        {key:'cake', icon:'fa-birthday-cake', color:'#f72585'},
        {key:'sweet', icon:'fa-cookie-bite', color:'#ff6b35'},
        {key:'coffee', icon:'fa-mug-hot', color:'#8338ec'},
        {key:'cold', icon:'fa-glass-water', color:'#00bbf9'}
    ];

    var html =
        '<div class="text-center mb-8">' +
            '<div class="w-20 h-20 rounded-3xl mx-auto mb-4 flex items-center justify-center text-white text-3xl" style="background:linear-gradient(135deg,var(--accent),var(--blob2))">' +
                '<i class="fas fa-book-open"></i>' +
            '</div>' +
            '<h2 class="text-3xl font-black mb-2">' + t('fullMenu') + '</h2>' +
            '<p style="color:var(--text-muted)">' + t('menuWelcome') + '</p>' +
        '</div>';

    var pageNum = 1;
    for (var c = 0; c < categories.length; c++) {
        var cat = categories[c];
        var items = menuData.filter(function(m) { return m.category === cat.key; });
        if (items.length === 0) continue;

        var catKey = 'cat' + cat.key.charAt(0).toUpperCase() + cat.key.slice(1);
        html +=
            '<div class="liquid-glass rounded-3xl p-5 mb-6">' +
                '<div class="flex items-center gap-3 mb-4">' +
                    '<div class="w-10 h-10 rounded-2xl flex items-center justify-center text-white" style="background:' + cat.color + '">' +
                        '<i class="fas ' + cat.icon + '"></i>' +
                    '</div>' +
                    '<div>' +
                        '<h3 class="text-lg font-black">' + t(catKey) + '</h3>' +
                        '<span class="text-xs" style="color:var(--text-muted)">' + t('page') + ' ' + pageNum + ' ' + t('of') + ' 4</span>' +
                    '</div>' +
                '</div>' +
                '<div class="space-y-3">';

        for (var i = 0; i < items.length; i++) {
            var it = items[i];
            html +=
                '<div class="flex items-center gap-3 p-3 rounded-2xl" style="background:rgba(128,128,128,0.08)">' +
                    '<img src="' + safeImg(it.image_url, 100, 100) + '" class="w-16 h-16 rounded-2xl object-cover flex-shrink-0" onerror="this.src=\'https://picsum.photos/seed/def/100/100\'" alt="' + itemName(it) + '">' +
                    '<div class="flex-1 min-w-0">' +
                        '<h4 class="font-bold text-sm">' + itemName(it) + '</h4>' +
                        '<p class="font-black text-sm mt-1" style="color:var(--accent)">' + fmtPrice(it.price) + '</p>' +
                    '</div>' +
                '</div>';
        }

        html += '</div></div>';
        pageNum++;
    }

    container.innerHTML = html;
}

// ======= ADMIN =======
var adminModal = document.getElementById('adminModal');

document.getElementById('adminBtn').addEventListener('click', function() {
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

document.getElementById('adminCloseBtn').addEventListener('click', function() {
    adminModal.classList.remove('show');
});

adminModal.addEventListener('click', function(e) {
    if (e.target === adminModal) adminModal.classList.remove('show');
});

document.getElementById('adminLoginBtn').addEventListener('click', function() {
    var pass = document.getElementById('adminPassInput').value;
    if (pass === ADMIN_PASSWORD) {
        isAdminLoggedIn = true;
        document.getElementById('adminLogin').style.display = 'none';
        document.getElementById('adminPanel').style.display = 'block';
        renderAdminItems();
        showToast(t('login') + ' \u2713');
    } else {
        showToast(t('wrongPass'), 'error');
    }
});

document.getElementById('adminLogoutBtn').addEventListener('click', function() {
    isAdminLoggedIn = false;
    adminModal.classList.remove('show');
});

// Add item
document.getElementById('adminAddBtn').addEventListener('click', function() {
    var cat = document.getElementById('adminCat').value;
    var nameKu = document.getElementById('adminNameKu').value.trim();
    var nameEn = document.getElementById('adminNameEn').value.trim();
    var nameAr = document.getElementById('adminNameAr').value.trim();
    var price = parseInt(document.getElementById('adminPrice').value) || 0;
    var imgUrl = document.getElementById('adminImage').value.trim();

    if (!nameKu || price <= 0) { showToast('ناو و نرخ پێویستە', 'error'); return; }

    var newItem = {
        category: cat,
        name_ku: nameKu,
        name_en: nameEn || null,
        name_ar: nameAr || null,
        price: price,
        image_url: imgUrl || null
    };

    if (sb) {
        sb.from('menu_items').insert(newItem).select().then(function(res) {
            if (!res.error && res.data) {
                menuData.push(res.data[0]);
            } else {
                newItem.id = 'local_' + Date.now();
                menuData.push(newItem);
            }
            afterAdd();
        }).catch(function() {
            newItem.id = 'local_' + Date.now();
            menuData.push(newItem);
            afterAdd();
        });
    } else {
        newItem.id = 'local_' + Date.now();
        menuData.push(newItem);
        afterAdd();
    }

    function afterAdd() {
        document.getElementById('adminNameKu').value = '';
        document.getElementById('adminNameEn').value = '';
        document.getElementById('adminNameAr').value = '';
        document.getElementById('adminPrice').value = '';
        document.getElementById('adminImage').value = '';
        renderAdminItems();
        renderOrderPage();
        renderFullMenu();
        showToast(t('added') + ' \u2713');
    }
});

// Render admin list
function renderAdminItems() {
    var list = document.getElementById('adminItemsList');
    list.innerHTML = '';

    for (var i = 0; i < menuData.length; i++) {
        (function(item) {
            var row = document.createElement('div');
            row.className = 'liquid-glass rounded-2xl p-3 flex items-center gap-3';
            row.innerHTML =
                '<img src="' + safeImg(item.image_url, 80, 80) + '" class="w-12 h-12 rounded-xl object-cover flex-shrink-0" onerror="this.src=\'https://picsum.photos/seed/def/80/80\'">' +
                '<div class="flex-1 min-w-0">' +
                    '<p class="font-bold text-sm truncate">' + itemName(item) + '</p>' +
                    '<p class="text-xs" style="color:var(--text-muted)">' + fmtPrice(item.price) + '</p>' +
                '</div>' +
                '<div class="flex gap-2 flex-shrink-0">' +
                    '<button class="aed-btn w-8 h-8 rounded-xl flex items-center justify-center text-xs" style="background:rgba(59,130,246,0.2);color:#3b82f6;border:none;cursor:pointer"><i class="fas fa-pen"></i></button>' +
                    '<button class="adel-btn w-8 h-8 rounded-xl flex items-center justify-center text-xs" style="background:rgba(239,68,68,0.2);color:#ef4444;border:none;cursor:pointer"><i class="fas fa-trash"></i></button>' +
                '</div>';

            row.querySelector('.aed-btn').addEventListener('click', function() {
                openEditModal(item);
            });

            row.querySelector('.adel-btn').addEventListener('click', function() {
                if (!confirm(t('confirmDelete'))) return;
                if (sb) {
                    sb.from('menu_items').delete().eq('id', item.id).then(function() {});
                }
                menuData = menuData.filter(function(m) { return m.id !== item.id; });
                renderAdminItems();
                renderOrderPage();
                renderFullMenu();
                showToast(t('deleted') + ' \u2713');
            });

            list.appendChild(row);
        })(menuData[i]);
    }
}

// ======= EDIT MODAL =======
var editOverlay = document.getElementById('editOverlay');

function openEditModal(item) {
    editingItemId = item.id;
    document.getElementById('editNameKu').value = item.name_ku || '';
    document.getElementById('editNameEn').value = item.name_en || '';
    document.getElementById('editNameAr').value = item.name_ar || '';
    document.getElementById('editPrice').value = item.price || 0;
    document.getElementById('editImg').value = item.image_url || '';
    editOverlay.classList.add('show');
}

document.getElementById('editCancelBtn').addEventListener('click', function() {
    editOverlay.classList.remove('show');
    editingItemId = null;
});

editOverlay.addEventListener('click', function(e) {
    if (e.target === editOverlay) {
        editOverlay.classList.remove('show');
        editingItemId = null;
    }
});

document.getElementById('editSaveBtn').addEventListener('click', function() {
    if (!editingItemId) return;

    var updates = {
        name_ku: document.getElementById('editNameKu').value.trim(),
        name_en: document.getElementById('editNameEn').value.trim() || null,
        name_ar: document.getElementById('editNameAr').value.trim() || null,
        price: parseInt(document.getElementById('editPrice').value) || 0,
        image_url: document.getElementById('editImg').value.trim() || null
    };

    if (sb) {
        sb.from('menu_items').update(updates).eq('id', editingItemId).then(function() {});
    }

    // Update local data
    for (var i = 0; i < menuData.length; i++) {
        if (menuData[i].id === editingItemId) {
            menuData[i].name_ku = updates.name_ku;
            menuData[i].name_en = updates.name_en;
            menuData[i].name_ar = updates.name_ar;
            menuData[i].price = updates.price;
            menuData[i].image_url = updates.image_url;
            break;
        }
    }

    editOverlay.classList.remove('show');
    editingItemId = null;
    renderAdminItems();
    renderOrderPage();
    renderFullMenu();
    showToast(t('updated') + ' \u2713');
});

// ======= INIT =======
function initApp() {
    applyTheme();
    Promise.all([fetchMenu(), fetchGallery()]).then(function() {
        applyLanguage();
        renderTables();
        renderOrderPage();
        renderGallery();
        renderFullMenu();
        var overlay = document.getElementById('loadingOverlay');
        overlay.style.opacity = '0';
        overlay.style.transition = 'opacity 0.5s';
        setTimeout(function() { overlay.style.display = 'none'; }, 500);
    });
}

initApp();
</script>
</body>
</html>
