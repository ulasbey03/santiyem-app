# santiyem-app
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Şantiyem - İş Makineleri & Toprak Yönetimi</title>
    <!-- Telegram WebApp SDK -->
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Inter Font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            margin: 0;
            padding: 0;
            background-color: #111318;
            color: #F3F4F6;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            display: flex;
            justify-content: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Telegram Mobil Uygulama Çerçevesi */
        #app-container {
            width: 100%;
            max-width: 480px;
            min-height: 100vh;
            background-color: #181A20;
            display: flex;
            flex-direction: column;
            position: relative;
        }

        /* Sade Kart Tasarımı */
        .flat-card {
            background-color: #222630;
            border: 1px solid #2D323F;
            border-radius: 16px;
        }

        .flat-card-subtle {
            background-color: #1D2029;
            border: 1px solid #292E3B;
            border-radius: 14px;
        }

        /* Yumuşak Üretim Göstergesi Animasyonu */
        @keyframes softFloat {
            0% { opacity: 0; transform: translateY(4px); }
            30% { opacity: 1; transform: translateY(0px); }
            80% { opacity: 1; transform: translateY(-4px); }
            100% { opacity: 0; transform: translateY(-8px); }
        }
        .float-tick {
            animation: softFloat 1.6s ease-out forwards;
        }

        /* Kaydırma Çubuğu Gizle */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        /* Alt Menü Aktif Sekme */
        .nav-btn.active {
            color: #3B82F6;
        }
        .nav-btn.active .nav-icon-wrap {
            background-color: rgba(59, 130, 246, 0.14);
            color: #3B82F6;
        }
    </style>
</head>
<body>

<div id="app-container">

    <!-- ==================== ÜST BİLGİ ÇUBUĞU ==================== -->
    <header class="sticky top-0 z-30 bg-[#181A20]/95 backdrop-blur-md border-b border-[#262A35] px-4 py-3">
        <div class="flex items-center justify-between gap-2 mb-2.5">
            <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                <h1 class="text-sm font-bold text-white tracking-tight">Şantiyem</h1>
            </div>

            <div class="flex items-center gap-1.5">
                <button onclick="fastForwardOneHour()" class="bg-[#252A36] hover:bg-[#2E3442] active:scale-95 text-blue-400 border border-[#323949] rounded-full px-3 py-1 text-xs font-semibold transition" title="1 Saatlik Kazıyı Simüle Et">
                    +1 Saat İleri Sar
                </button>
                <button onclick="switchTab('menu')" class="bg-[#222630] hover:bg-[#2A2F3C] active:scale-95 text-gray-300 border border-[#2F3543] rounded-full w-7 h-7 flex items-center justify-center text-xs font-bold transition" title="Şantiye Bilgileri ve Ayarlar">
                    i
                </button>
            </div>
        </div>

        <div class="flex items-center justify-between gap-2">
            <!-- Bakiye Hapları -->
            <div class="flex items-center gap-2">
                <!-- Altın Bakiye -->
                <div class="bg-[#222630] border border-[#2F3543] rounded-full px-3 py-1.5 flex items-center gap-1.5">
                    <span class="w-4 h-4 rounded-full bg-amber-500/20 text-amber-400 flex items-center justify-center text-[10px] font-bold">●</span>
                    <span class="text-xs text-gray-400 font-medium">Altın:</span>
                    <span id="top-gold" class="text-xs font-bold text-amber-400 tabular-nums">150</span>
                </div>

                <!-- Gümüş Bakiye -->
                <div class="bg-[#222630] border border-[#2F3543] rounded-full px-3 py-1.5 flex items-center gap-1.5">
                    <span class="w-4 h-4 rounded-full bg-slate-400/20 text-slate-300 flex items-center justify-center text-[10px] font-bold">●</span>
                    <span class="text-xs text-gray-400 font-medium">Gümüş:</span>
                    <span id="top-silver" class="text-xs font-bold text-gray-100 tabular-nums">110</span>
                </div>
            </div>

            <span id="header-active-machines" class="text-[11px] text-gray-400 font-medium tabular-nums">34 Makine</span>
        </div>
    </header>

    <!-- ==================== ANA İÇERİK ALANI ==================== -->
    <main class="flex-1 px-4 pt-4 pb-24 overflow-y-auto no-scrollbar">

        <!-- 1. SEKME: MAKİNELER (VARSAYILAN ANA SAYFA - SADE VE DÜZENLİ) -->
        <section id="tab-machines" class="page-section space-y-4">
            
            <!-- Üst Özet Kartı: Toplam Saatlik Kazı & Sahada Biriken Toprak -->
            <div class="flat-card p-4">
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <span class="text-xs text-gray-400 font-medium block">Toplam Kazı Hızı</span>
                        <div class="flex items-baseline gap-1.5 mt-0.5">
                            <span id="machines-hourly-rate" class="text-xl font-bold text-white tabular-nums">+3 934</span>
                            <span class="text-xs font-medium text-amber-400">Toprak / saat</span>
                        </div>
                    </div>
                    <div class="text-right">
                        <span class="text-xs text-gray-400 font-medium block">Aktif İş Makinesi</span>
                        <span id="machines-total-count" class="text-sm font-bold text-gray-200 mt-0.5 block">34 Makine</span>
                    </div>
                </div>

                <!-- Sahada Biriken Toprak Alanı -->
                <div class="bg-[#181A20] border border-[#2A2F3D] rounded-xl p-3 flex items-center justify-between gap-3">
                    <div class="flex-1 min-w-0">
                        <div class="flex items-center justify-between text-xs mb-1.5">
                            <span class="text-gray-400 font-medium">Sahada Biriken Toprak</span>
                            <span id="uncollected-soil-text" class="font-bold text-amber-400 tabular-nums">0 Toprak</span>
                        </div>
                        <div class="w-full h-2 bg-[#252A36] rounded-full overflow-hidden">
                            <div id="uncollected-soil-bar" class="h-full bg-amber-500 rounded-full transition-all duration-300" style="width: 0%;"></div>
                        </div>
                    </div>
                    <button onclick="transferSoilToDepot()" class="bg-blue-600 hover:bg-blue-500 active:scale-95 text-white text-xs font-semibold px-3.5 py-2.5 rounded-xl transition shrink-0">
                        Depoya Aktar
                    </button>
                </div>
            </div>

            <!-- Başlık -->
            <div class="flex items-center justify-between px-0.5">
                <h2 class="text-sm font-semibold text-gray-200">Şantiye Makinelerim</h2>
                <span class="text-xs text-gray-400">5 Makine Sınıfı</span>
            </div>

            <!-- 1 veya 2 Sütunlu Sade İş Makinesi Kartları Izgarası -->
            <div id="machines-grid" class="grid grid-cols-1 min-[370px]:grid-cols-2 gap-3">
                <!-- JS tarafından doldurulacak -->
            </div>
        </section>

        <!-- 2. SEKME: MAĞAZA (İŞ MAKİNESİ SATIN ALMA) -->
        <section id="tab-shop" class="page-section hidden space-y-3">
            
            <!-- Bakiye ve Gümüş Ekleme Kartı -->
            <div class="flat-card p-3.5 flex items-center justify-between gap-2">
                <div>
                    <span class="text-xs text-gray-400 block">Satın Alımlar İçin Bakiyen</span>
                    <div class="flex items-center gap-1.5 mt-0.5">
                        <span class="w-3.5 h-3.5 rounded-full bg-slate-400/20 text-slate-300 inline-flex items-center justify-center text-[9px] font-bold">●</span>
                        <span id="shop-silver-balance" class="text-base font-bold text-white tabular-nums">110</span>
                        <span class="text-xs text-gray-400">Gümüş</span>
                    </div>
                </div>
                <button onclick="openTopupModal()" class="bg-[#2A303E] hover:bg-[#333A4B] active:scale-95 text-blue-400 border border-[#384052] text-xs font-semibold px-3.5 py-2 rounded-xl transition shrink-0">
                    + Daha Fazla Gümüş Al
                </button>
            </div>

            <div class="px-0.5 pt-1">
                <h2 class="text-sm font-semibold text-gray-200">İş Makinesi Galerisi</h2>
            </div>

            <!-- Dikey Makine Listesi -->
            <div id="shop-list" class="space-y-3">
                <!-- JS tarafından doldurulacak -->
            </div>
        </section>

        <!-- 3. SEKME: DEPO (TOPRAK SATIŞI VE KAPASİTE) -->
        <section id="tab-depot" class="page-section hidden space-y-4">
            
            <div class="flat-card p-5 text-center">
                <span class="text-xs font-medium text-gray-400 uppercase tracking-wider">Depodaki Toplam Toprak</span>
                <div class="mt-2 flex items-center justify-center gap-2">
                    <span id="depot-soil-count" class="text-3xl font-extrabold text-white tabular-nums">121</span>
                    <span class="text-sm font-semibold text-amber-400">Toprak</span>
                </div>

                <!-- Kapasite İlerleme Çubuğu -->
                <div class="mt-4">
                    <div class="flex items-center justify-between text-xs text-gray-400 mb-1.5">
                        <span>Depo Doluluk Oranı</span>
                        <span id="depot-cap-text" class="tabular-nums font-medium text-gray-300">121 / 10 000</span>
                    </div>
                    <div class="w-full h-2.5 bg-[#181A20] rounded-full overflow-hidden border border-[#2C313E]">
                        <div id="depot-cap-bar" class="h-full bg-amber-500 rounded-full transition-all duration-300" style="width: 1.2%;"></div>
                    </div>
                </div>
            </div>

            <!-- Dönüşüm Oranı ve Satış Kartı -->
            <div class="flat-card p-4 space-y-3">
                <div class="flex items-center justify-between border-b border-[#2C313E] pb-3">
                    <span class="text-xs text-gray-400">Satış Oranı</span>
                    <span class="text-xs font-semibold text-gray-200">100 Toprak = <span class="text-amber-400">1 Altın</span> + <span class="text-gray-100">1 Gümüş</span></span>
                </div>

                <div class="flex items-center justify-between text-xs">
                    <span class="text-gray-400">Satılabilir Toprak Karşılığı:</span>
                    <div class="font-bold tabular-nums">
                        <span class="text-amber-400">+<span id="sell-preview-gold">1</span> Altın</span>
                        <span class="text-gray-600 mx-1.5">|</span>
                        <span class="text-gray-200">+<span id="sell-preview-silver">1</span> Gümüş</span>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5 pt-1">
                    <button onclick="upgradeDepot()" class="bg-[#282D39] hover:bg-[#313746] active:scale-95 text-gray-200 border border-[#363C4C] py-3 px-3 rounded-xl flex flex-col items-center justify-center transition">
                        <span class="text-xs font-semibold">Kapasite Artır</span>
                        <span id="depot-upgrade-cost" class="text-[11px] text-gray-400 mt-0.5">1 500 Gümüş</span>
                    </button>

                    <button onclick="sellSoil()" class="bg-amber-500 hover:bg-amber-400 active:scale-95 text-gray-950 py-3 px-3 rounded-xl flex flex-col items-center justify-center transition font-bold">
                        <span class="text-xs font-bold">Sat</span>
                        <span id="sell-batch-info" class="text-[11px] opacity-80 mt-0.5">100 Toprak Katları</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- 4. SEKME: GÖREVLER -->
        <section id="tab-tasks" class="page-section hidden space-y-3">
            <div class="px-0.5">
                <h2 class="text-sm font-semibold text-gray-200">Şantiye Görevleri</h2>
                <p class="text-xs text-gray-400 mt-0.5">Görevleri tamamlayarak makinelerin ve depon için ödül kazan.</p>
            </div>

            <div id="tasks-list" class="space-y-2.5">
                <!-- JS tarafından doldurulacak -->
            </div>
        </section>

        <!-- 5. SEKME: MENÜ (İSTATİSTİKLER, ORANLAR & KURALLAR) -->
        <section id="tab-menu" class="page-section hidden space-y-3">
            
            <!-- Kullanıcı Bilgisi -->
            <div class="flat-card p-4 flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-amber-500/15 border border-amber-500/30 text-amber-400 flex items-center justify-center font-bold text-sm">
                        Ş
                    </div>
                    <div>
                        <h3 id="profile-username" class="text-sm font-semibold text-white">Şantiye Şefi</h3>
                        <span id="profile-status" class="text-xs text-gray-400">Standart Saha Modu</span>
                    </div>
                </div>
                <span class="text-xs bg-[#2A303E] text-gray-300 px-2.5 py-1 rounded-full font-medium">Aktif</span>
            </div>

            <!-- Anlık Şantiye İstatistikleri -->
            <div class="flat-card p-4 space-y-2.5">
                <h4 class="text-xs font-semibold text-gray-200">Güncel Şantiye İstatistikleri</h4>
                <div class="grid grid-cols-2 gap-2 text-xs">
                    <div class="flat-card-subtle p-2.5">
                        <span class="text-[11px] text-gray-400 block">Saatlik Kazı</span>
                        <span id="menu-hourly-rate" class="font-bold text-amber-400 tabular-nums mt-0.5 block">3 934 / saat</span>
                    </div>
                    <div class="flat-card-subtle p-2.5">
                        <span class="text-[11px] text-gray-400 block">Depo Kapasitesi</span>
                        <span id="menu-depot-cap" class="font-bold text-gray-100 tabular-nums mt-0.5 block">10 000 Toprak</span>
                    </div>
                    <div class="flat-card-subtle p-2.5">
                        <span class="text-[11px] text-gray-400 block">Toplam Satılan Toprak</span>
                        <span id="menu-total-sold" class="font-bold text-gray-100 tabular-nums mt-0.5 block">0 Toprak</span>
                    </div>
                    <div class="flat-card-subtle p-2.5">
                        <span class="text-[11px] text-gray-400 block">Toplam Makine</span>
                        <span id="menu-total-machines" class="font-bold text-blue-400 tabular-nums mt-0.5 block">34 Adet</span>
                    </div>
                </div>
            </div>

            <!-- Makine ve Kazanç Oranları Tablosu -->
            <div class="flat-card p-4 space-y-2.5">
                <h4 class="text-xs font-semibold text-gray-200">Makine Kazanç & Maliyet Oranları</h4>
                <div id="menu-rates-breakdown" class="space-y-2 text-xs">
                    <!-- JS tarafından doldurulacak -->
                </div>
            </div>

            <!-- Şantiye Kuralları -->
            <div class="flat-card p-4 space-y-2">
                <h4 class="text-xs font-semibold text-gray-200">Çalışma Kuralları</h4>
                <ul class="text-xs text-gray-400 space-y-1.5 list-disc pl-4">
                    <li>İş makineleri saniye bazında kesintisiz olarak toprak çıkarır.</li>
                    <li>Sahada biriken toprağı <strong class="text-gray-200">Depoya Aktar</strong> butonuyla depoya taşıyabilirsin.</li>
                    <li>Depoda biriken her <strong class="text-amber-400">100 Toprak</strong> satışta <strong class="text-amber-400">1 Altın + 1 Gümüş</strong> kazandırır.</li>
                    <li><strong class="text-blue-400">+1 Saat İleri Sar</strong> butonuyla 1 saatlik üretimi anında test edebilirsin.</li>
                </ul>
            </div>

            <!-- Oyunu Sıfırla -->
            <div class="pt-1">
                <button onclick="resetGame()" class="w-full py-2.5 text-xs text-gray-400 hover:text-rose-400 bg-[#222630] border border-[#2D323F] rounded-xl transition">
                    İlerlemeyi Sıfırla
                </button>
            </div>
        </section>

    </main>

    <!-- ==================== ALT NAVİGASYON ÇUBUĞU (5 SEKME) ==================== -->
    <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] bg-[#181A20]/95 backdrop-blur-md border-t border-[#262A35] px-2 py-2 z-40">
        <div class="grid grid-cols-5 gap-1">
            
            <!-- 1. Mağaza -->
            <button onclick="switchTab('shop')" data-tab="shop" class="nav-btn flex flex-col items-center justify-center py-1 text-gray-400 transition">
                <div class="nav-icon-wrap w-9 h-7 rounded-lg flex items-center justify-center mb-0.5 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                    </svg>
                </div>
                <span class="text-[11px] font-medium">Mağaza</span>
            </button>

            <!-- 2. Görevler -->
            <button onclick="switchTab('tasks')" data-tab="tasks" class="nav-btn flex flex-col items-center justify-center py-1 text-gray-400 transition">
                <div class="nav-icon-wrap w-9 h-7 rounded-lg flex items-center justify-center mb-0.5 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/>
                    </svg>
                </div>
                <span class="text-[11px] font-medium">Görevler</span>
            </button>

            <!-- 3. Makineler (Varsayılan Aktif) -->
            <button onclick="switchTab('machines')" data-tab="machines" class="nav-btn active flex flex-col items-center justify-center py-1 text-gray-400 transition">
                <div class="nav-icon-wrap w-9 h-7 rounded-lg flex items-center justify-center mb-0.5 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M14.7 6.3a1 1 0 000 1.4l1.6 1.6a1 1 0 001.4 0l3.77-3.77a6 6 0 01-7.94 7.94l-6.91 6.91a2.12 2.12 0 01-3-3l6.91-6.91a6 6 0 017.94-7.94l-3.76 3.76z"/>
                    </svg>
                </div>
                <span class="text-[11px] font-medium">Makineler</span>
            </button>

            <!-- 4. Depo -->
            <button onclick="switchTab('depot')" data-tab="depot" class="nav-btn flex flex-col items-center justify-center py-1 text-gray-400 transition">
                <div class="nav-icon-wrap w-9 h-7 rounded-lg flex items-center justify-center mb-0.5 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
                    </svg>
                </div>
                <span class="text-[11px] font-medium">Depo</span>
            </button>

            <!-- 5. Menü -->
            <button onclick="switchTab('menu')" data-tab="menu" class="nav-btn flex flex-col items-center justify-center py-1 text-gray-400 transition">
                <div class="nav-icon-wrap w-9 h-7 rounded-lg flex items-center justify-center mb-0.5 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </div>
                <span class="text-[11px] font-medium">Menü</span>
            </button>

        </div>
    </nav>

    <!-- ==================== GÜMÜŞ YÜKLEME MODALI ==================== -->
    <div id="topup-modal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-xs flex items-end sm:items-center justify-center p-4">
        <div class="flat-card w-full max-w-[380px] p-5 space-y-4">
            <div class="flex items-center justify-between border-b border-[#2D323F] pb-3">
                <h3 class="text-sm font-bold text-white">Daha Fazla Gümüş Al</h3>
                <button onclick="closeTopupModal()" class="text-gray-400 hover:text-white text-sm px-2">✕</button>
            </div>
            <p class="text-xs text-gray-400">Test amaçlı ücretsiz Gümüş paketlerinden birini seçerek şantiye bakiyeni artırabilirsin:</p>
            <div class="space-y-2">
                <button onclick="addTestSilver(5000)" class="w-full bg-[#282D39] hover:bg-[#323847] text-white text-xs font-semibold py-3 px-4 rounded-xl flex items-center justify-between transition">
                    <span>Başlangıç Paketi</span>
                    <span class="text-blue-400 font-bold">+5 000 Gümüş</span>
                </button>
                <button onclick="addTestSilver(25000)" class="w-full bg-[#282D39] hover:bg-[#323847] text-white text-xs font-semibold py-3 px-4 rounded-xl flex items-center justify-between transition">
                    <span>Galeri Paketi</span>
                    <span class="text-blue-400 font-bold">+25 000 Gümüş</span>
                </button>
                <button onclick="addTestSilver(120000)" class="w-full bg-[#282D39] hover:bg-[#323847] text-white text-xs font-semibold py-3 px-4 rounded-xl flex items-center justify-between transition">
                    <span>Maden Paketi</span>
                    <span class="text-amber-400 font-bold">+120 000 Gümüş</span>
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== SADE TOAST BİLDİRİMİ ==================== -->
    <div id="toast" class="pointer-events-none fixed top-16 left-1/2 -translate-x-1/2 z-50 opacity-0 transition-opacity duration-200">
        <div id="toast-text" class="bg-[#282D3A] border border-[#3A4152] text-gray-100 text-xs font-medium px-4 py-2 rounded-full shadow-lg whitespace-nowrap">
            Mesaj
        </div>
    </div>

</div>

<script>
    // ==================== TELEGRAM WEBAPP SDK ENTEGRASYONU ====================
    const tg = window.Telegram && window.Telegram.WebApp ? window.Telegram.WebApp : null;
    if (tg) {
        try {
            tg.ready();
            tg.expand();
            if (tg.setHeaderColor) tg.setHeaderColor('#181A20');
            if (tg.setBackgroundColor) tg.setBackgroundColor('#181A20');
            if (tg.initDataUnsafe && tg.initDataUnsafe.user) {
                const u = tg.initDataUnsafe.user;
                const name = u.username ? `@${u.username}` : (u.first_name || 'Şantiye Şefi');
                document.addEventListener('DOMContentLoaded', () => {
                    const el = document.getElementById('profile-username');
                    if (el) el.textContent = name;
                    const st = document.getElementById('profile-status');
                    if (st) st.textContent = 'Telegram Mini App Bağlı';
                });
            }
        } catch (err) {
            // Standart tarayıcı fallback
        }
    }

    // ==================== 5 İŞ MAKİNESİ SINIFI VE EKONOMİ VERİLERİ ====================
    const MACHINE_TIERS = [
        {
            id: 0,
            name: 'Mini Ekskavatör',
            emoji: '🚜',
            hourlyRate: 42,
            cost: 1000,
            accentClass: 'text-sky-400',
            badgeBg: 'bg-sky-500/15 text-sky-400'
        },
        {
            id: 1,
            name: 'Loder (Yükleyici)',
            emoji: '🚧',
            hourlyRate: 221,
            cost: 5000,
            accentClass: 'text-emerald-400',
            badgeBg: 'bg-emerald-500/15 text-emerald-400'
        },
        {
            id: 2,
            name: 'Paletli Kazıcı',
            emoji: '🏗️',
            hourlyRate: 1150,
            cost: 25000,
            accentClass: 'text-violet-400',
            badgeBg: 'bg-violet-500/15 text-violet-400'
        },
        {
            id: 3,
            name: 'Kaya Kamionu',
            emoji: '🚚',
            hourlyRate: 5900,
            cost: 100000,
            accentClass: 'text-amber-400',
            badgeBg: 'bg-amber-500/15 text-amber-400'
        },
        {
            id: 4,
            name: 'Dev Maden Ekskavatörü',
            emoji: '⛏️',
            hourlyRate: 30000,
            cost: 500000,
            accentClass: 'text-rose-400',
            badgeBg: 'bg-rose-500/15 text-rose-400'
        }
    ];

    const TASKS_DATA = [
        { id: 'daily_bonus', title: 'Günlük Şantiye Bonusu', desc: 'Bugünkü saha başlangıç ödülünü topla.', rewardSilver: 500, rewardGold: 0 },
        { id: 'first_sale', title: 'İlk Toprak Satışı', desc: 'Depodan en az 100 Toprak satışı gerçekleştir.', rewardSilver: 600, rewardGold: 2 },
        { id: 'fleet_expansion', title: 'Filoyu Genişlet', desc: 'Şantiyede toplam en az 40 iş makinesine ulaş.', rewardSilver: 1500, rewardGold: 5 },
        { id: 'heavy_machinery', title: 'Ağır Kazı Gücü', desc: 'Saatlik toprak kazı hızını 10 000 üzerine çıkar.', rewardSilver: 3000, rewardGold: 10 }
    ];

    const STORAGE_KEY = 'santiye_mini_app_v1';

    const DEFAULT_STATE = {
        gold: 150,
        silver: 110,
        machines: [20, 14, 0, 0, 0],
        uncollectedSoil: 0,
        storedSoil: 121,
        storageCapacity: 10000,
        depotLevel: 1,
        totalSoldSoil: 0,
        claimedTasks: [],
        lastTick: Date.now()
    };

    let state = loadState();
    let shopQuantities = [1, 1, 1, 1, 1];
    let activeTab = 'machines';

    function loadState() {
        try {
            const saved = localStorage.getItem(STORAGE_KEY);
            if (saved) {
                const parsed = JSON.parse(saved);
                const merged = { ...DEFAULT_STATE, ...parsed };
                if (!Array.isArray(merged.machines) || merged.machines.length !== 5) {
                    merged.machines = [...DEFAULT_STATE.machines];
                }
                if (!Array.isArray(merged.claimedTasks)) {
                    merged.claimedTasks = [];
                }
                if (!merged.storageCapacity || merged.storageCapacity < 10000) {
                    merged.storageCapacity = (merged.depotLevel || 1) * 10000;
                }
                return merged;
            }
        } catch (e) {
            // Depolama erişim hatası fallback
        }
        return {
            ...DEFAULT_STATE,
            machines: [...DEFAULT_STATE.machines],
            claimedTasks: [],
            lastTick: Date.now()
        };
    }

    function saveState() {
        try {
            state.lastTick = Date.now();
            localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
            // Sessiz fallback
        }
    }

    function formatNumber(num) {
        return Math.floor(num).toString().replace(/\B(?=(\d{3})+(?!\d))/g, ' ');
    }

    function getDepotCapacity() {
        return state.storageCapacity;
    }

    function getTotalHourlyRate() {
        return MACHINE_TIERS.reduce((sum, m) => sum + (m.hourlyRate * (state.machines[m.id] || 0)), 0);
    }

    // ==================== ARAYÜZ GÜNCELLEME FONKSİYONLARI ====================
    function updateAllUI() {
        const hourly = getTotalHourlyRate();
        const totalMachines = state.machines.reduce((a, b) => a + b, 0);
        const cap = getDepotCapacity();

        // Üst Çubuk
        document.getElementById('top-gold').textContent = formatNumber(state.gold);
        document.getElementById('top-silver').textContent = formatNumber(state.silver);
        document.getElementById('header-active-machines').textContent = `${formatNumber(totalMachines)} Makine`;

        // Makineler Sekmesi
        document.getElementById('machines-hourly-rate').textContent = `+${formatNumber(hourly)}`;
        document.getElementById('machines-total-count').textContent = `${formatNumber(totalMachines)} Makine`;

        const uncollected = Math.floor(state.uncollectedSoil);
        document.getElementById('uncollected-soil-text').textContent = `${formatNumber(uncollected)} Toprak`;
        const pitPct = Math.min(100, (state.uncollectedSoil / Math.max(100, hourly)) * 100);
        document.getElementById('uncollected-soil-bar').style.width = `${pitPct}%`;

        // Mağaza Sekmesi
        document.getElementById('shop-silver-balance').textContent = formatNumber(state.silver);

        // Depo Sekmesi
        const stored = Math.floor(state.storedSoil);
        document.getElementById('depot-soil-count').textContent = formatNumber(stored);
        document.getElementById('depot-cap-text').textContent = `${formatNumber(stored)} / ${formatNumber(cap)}`;
        const depotPct = Math.min(100, (stored / Math.max(1, cap)) * 100);
        document.getElementById('depot-cap-bar').style.width = `${depotPct}%`;

        const sellBatches = Math.floor(stored / 100);
        document.getElementById('sell-preview-gold').textContent = formatNumber(sellBatches);
        document.getElementById('sell-preview-silver').textContent = formatNumber(sellBatches);
        document.getElementById('depot-upgrade-cost').textContent = `${formatNumber(state.depotLevel * 1500)} Gümüş`;
        document.getElementById('sell-batch-info').textContent = sellBatches > 0
            ? `Maks. ${formatNumber(sellBatches * 100)} Toprak Sat`
            : 'Min. 100 Toprak';

        // Menü İstatistikleri
        const menuHourly = document.getElementById('menu-hourly-rate');
        if (menuHourly) menuHourly.textContent = `${formatNumber(hourly)} / saat`;
        const menuCap = document.getElementById('menu-depot-cap');
        if (menuCap) menuCap.textContent = `${formatNumber(cap)} Toprak`;
        const menuSold = document.getElementById('menu-total-sold');
        if (menuSold) menuSold.textContent = `${formatNumber(state.totalSoldSoil)} Toprak`;
        const menuTotalMac = document.getElementById('menu-total-machines');
        if (menuTotalMac) menuTotalMac.textContent = `${formatNumber(totalMachines)} Adet`;
    }

    // Makineler Sekmesindeki Sade İş Makinesi Kartlarını Oluştur
    function renderMachinesGrid() {
        const grid = document.getElementById('machines-grid');
        grid.innerHTML = '';

        MACHINE_TIERS.forEach(machine => {
            const count = state.machines[machine.id] || 0;
            const isLocked = count === 0;
            const totalMachineOutput = machine.hourlyRate * count;
            const canQuickBuy = state.silver >= machine.cost;

            const card = document.createElement('div');
            card.id = `machine-card-${machine.id}`;
            card.className = `flat-card p-3.5 flex flex-col justify-between transition ${isLocked ? 'opacity-75' : ''}`;

            card.innerHTML = `
                <div>
                    <div class="flex items-center justify-between gap-1.5 mb-2">
                        <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md ${isLocked ? 'bg-[#181A20] text-gray-400' : machine.badgeBg}">
                            ${isLocked ? 'Henüz Yok' : `${count} Adet`}
                        </span>
                        <div id="tick-anchor-${machine.id}" class="relative h-4 w-8 flex items-center justify-end"></div>
                    </div>

                    <div class="w-full h-12 my-1 flex items-center justify-center bg-[#181A20] border border-[#2A2F3D] rounded-xl text-2xl ${isLocked ? 'grayscale opacity-75' : ''}">
                        <span role="img" aria-label="${machine.name}">${machine.emoji}</span>
                    </div>

                    <div class="mt-2">
                        <h3 class="text-xs font-semibold text-gray-100 truncate">${machine.name}</h3>
                        <p class="text-[11px] text-gray-400 mt-0.5 tabular-nums">
                            ${isLocked
                                ? `${formatNumber(machine.hourlyRate)} Toprak / sa`
                                : `+${formatNumber(totalMachineOutput)} Toprak / sa`}
                        </p>
                    </div>
                </div>

                <div class="mt-3 pt-2 border-t border-[#2A2F3D] flex items-center justify-between gap-1.5">
                    <span class="text-[10px] text-gray-400 tabular-nums truncate">${formatNumber(machine.cost)} Gümüş</span>
                    <button onclick="quickBuyMachine(${machine.id})" ${!canQuickBuy ? 'disabled' : ''} class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold transition shrink-0 ${canQuickBuy ? 'bg-blue-600 hover:bg-blue-500 active:scale-95 text-white' : 'bg-[#181A20] text-gray-500 cursor-not-allowed'}">
                        +1 Al
                    </button>
                </div>
            `;
            grid.appendChild(card);
        });
    }

    // Mağaza Sekmesindeki İş Makinesi Listesini Oluştur
    function renderShopList() {
        const list = document.getElementById('shop-list');
        list.innerHTML = '';

        MACHINE_TIERS.forEach(machine => {
            const qty = shopQuantities[machine.id];
            const totalCost = machine.cost * qty;
            const canAfford = state.silver >= totalCost;
            const owned = state.machines[machine.id] || 0;

            const item = document.createElement('div');
            item.className = 'flat-card p-3.5 space-y-3';
            item.innerHTML = `
                <div class="flex items-center gap-3">
                    <div class="w-16 h-16 bg-[#181A20] border border-[#2A2F3D] rounded-xl shrink-0 flex items-center justify-center text-3xl">
                        <span role="img" aria-label="${machine.name}">${machine.emoji}</span>
                    </div>
                    <div class="flex-1 min-w-0">
                        <div class="flex items-center justify-between gap-2">
                            <h3 class="text-sm font-semibold text-white truncate">${machine.name}</h3>
                            <span class="text-[11px] text-gray-400 shrink-0">Sahip: <strong class="text-gray-200">${owned}</strong></span>
                        </div>
                        <div class="mt-1 space-y-0.5 text-xs">
                            <p class="text-gray-400">Saatlik Kazı: <span class="text-amber-400 font-semibold">${formatNumber(machine.hourlyRate)} Toprak</span></p>
                            <p class="text-gray-400">Maliyet: <span class="text-gray-100 font-semibold">${formatNumber(totalCost)} Gümüş</span></p>
                        </div>
                    </div>
                </div>

                <div class="flex items-center gap-2 pt-2 border-t border-[#2A2F3D]">
                    <div class="flex items-center bg-[#181A20] border border-[#2D323F] rounded-xl px-1.5 py-1 gap-1.5">
                        <button onclick="changeQty(${machine.id}, -1)" class="w-7 h-7 rounded-lg bg-[#252A36] hover:bg-[#2F3544] text-gray-200 font-bold text-sm flex items-center justify-center active:scale-95">-</button>
                        <span class="w-5 text-center text-xs font-bold text-white tabular-nums">${qty}</span>
                        <button onclick="changeQty(${machine.id}, 1)" class="w-7 h-7 rounded-lg bg-[#252A36] hover:bg-[#2F3544] text-gray-200 font-bold text-sm flex items-center justify-center active:scale-95">+</button>
                        <button onclick="setPresetQty(${machine.id}, 5)" class="px-2 h-7 rounded-lg bg-[#252A36] hover:bg-[#2F3544] text-gray-300 font-semibold text-[11px] flex items-center justify-center active:scale-95">x5</button>
                    </div>
                    <button onclick="buyMachine(${machine.id})" ${!canAfford ? 'disabled' : ''} class="flex-1 py-2.5 rounded-xl text-xs font-semibold transition ${canAfford ? 'bg-blue-600 hover:bg-blue-500 active:scale-95 text-white' : 'bg-[#282D39] text-gray-500 cursor-not-allowed'}">
                        Satın Al
                    </button>
                </div>
            `;
            list.appendChild(item);
        });
    }

    // Görevler Listesini Oluştur
    function renderTasks() {
        const container = document.getElementById('tasks-list');
        container.innerHTML = '';

        TASKS_DATA.forEach(task => {
            const isDone = state.claimedTasks.includes(task.id);
            const rewardParts = [];
            if (task.rewardSilver > 0) rewardParts.push(`+${formatNumber(task.rewardSilver)} Gümüş`);
            if (task.rewardGold > 0) rewardParts.push(`+${formatNumber(task.rewardGold)} Altın`);

            const row = document.createElement('div');
            row.className = 'flat-card p-3.5 flex items-center justify-between gap-3';
            row.innerHTML = `
                <div class="flex-1 min-w-0">
                    <h4 class="text-xs font-semibold text-white">${task.title}</h4>
                    <p class="text-[11px] text-gray-400 mt-0.5">${task.desc}</p>
                    <span class="inline-block mt-1.5 text-[11px] font-semibold text-amber-400">${rewardParts.join(' + ')}</span>
                </div>
                <button onclick="claimTask('${task.id}')" ${isDone ? 'disabled' : ''} class="px-3.5 py-2 rounded-xl text-xs font-semibold shrink-0 transition ${isDone ? 'bg-[#181A20] text-gray-500 border border-[#2A2F3D]' : 'bg-blue-600 hover:bg-blue-500 active:scale-95 text-white'}">
                    ${isDone ? 'Alındı' : 'Ödülü Al'}
                </button>
            `;
            container.appendChild(row);
        });
    }

    // Menü Sekmesindeki Oran Dökümünü Oluştur
    function renderMenuBreakdown() {
        const box = document.getElementById('menu-rates-breakdown');
        if (!box) return;
        box.innerHTML = '';

        MACHINE_TIERS.forEach(m => {
            const owned = state.machines[m.id] || 0;
            const row = document.createElement('div');
            row.className = 'flat-card-subtle px-3 py-2 flex items-center justify-between gap-2';
            row.innerHTML = `
                <div class="flex items-center gap-2 min-w-0">
                    <span class="text-base">${m.emoji}</span>
                    <span class="font-medium text-gray-200 truncate">${m.name}</span>
                    <span class="text-[11px] text-gray-500">(${owned})</span>
                </div>
                <div class="text-right shrink-0 tabular-nums">
                    <span class="text-amber-400 font-semibold">${formatNumber(m.hourlyRate)}/sa</span>
                    <span class="text-gray-500 mx-1">•</span>
                    <span class="text-gray-300">${formatNumber(m.cost)} Gümüş</span>
                </div>
            `;
            box.appendChild(row);
        });
    }

    // ==================== OYUN AKSİYONLARI ====================
    function changeQty(machineId, delta) {
        shopQuantities[machineId] = Math.max(1, Math.min(99, shopQuantities[machineId] + delta));
        renderShopList();
    }

    function setPresetQty(machineId, preset) {
        shopQuantities[machineId] = preset;
        renderShopList();
    }

    function quickBuyMachine(machineId) {
        const machine = MACHINE_TIERS[machineId];
        if (state.silver < machine.cost) {
            showToast('Yetersiz Gümüş bakiyesi.');
            return;
        }
        state.silver -= machine.cost;
        state.machines[machineId] = (state.machines[machineId] || 0) + 1;

        saveState();
        updateAllUI();
        renderMachinesGrid();
        renderShopList();
        renderMenuBreakdown();
        showToast(`1 adet ${machine.name} şantiyeye eklendi.`);
    }

    function buyMachine(machineId) {
        const machine = MACHINE_TIERS[machineId];
        const qty = shopQuantities[machineId];
        const cost = machine.cost * qty;

        if (state.silver < cost) {
            showToast('Yetersiz Gümüş bakiyesi.');
            return;
        }

        state.silver -= cost;
        state.machines[machineId] = (state.machines[machineId] || 0) + qty;
        shopQuantities[machineId] = 1;

        saveState();
        updateAllUI();
        renderShopList();
        renderMachinesGrid();
        renderMenuBreakdown();
        showToast(`${qty} adet ${machine.name} satın alındı.`);
    }

    // Sahada Biriken Toprağı Depoya Aktar
    function transferSoilToDepot() {
        const available = Math.floor(state.uncollectedSoil);
        if (available <= 0) {
            showToast('Aktarılacak yeni toprak henüz birikmedi.');
            return;
        }

        const cap = getDepotCapacity();
        const spaceLeft = cap - state.storedSoil;

        if (spaceLeft <= 0) {
            showToast('Depo kapasitesi dolu! Önce Depo sekmesinden toprak satın.');
            return;
        }

        const amountToTransfer = Math.min(available, spaceLeft);
        state.uncollectedSoil -= amountToTransfer;
        state.storedSoil += amountToTransfer;

        saveState();
        updateAllUI();
        showToast(`${formatNumber(amountToTransfer)} Toprak depoya aktarıldı.`);
    }

    // Depodaki Toprağı Sat (100 Toprak = 1 Altın + 1 Gümüş, 100'ün katları halinde)
    function sellSoil() {
        const current = Math.floor(state.storedSoil);
        if (current < 100) {
            showToast('Satış yapabilmek için depoda en az 100 Toprak olmalı.');
            return;
        }

        const batches = Math.floor(current / 100);
        const goldEarned = batches;
        const silverEarned = batches;
        const soilSold = batches * 100;

        state.storedSoil -= soilSold;
        state.gold += goldEarned;
        state.silver += silverEarned;
        state.totalSoldSoil += soilSold;

        saveState();
        updateAllUI();
        renderShopList();
        renderMachinesGrid();
        showToast(`${formatNumber(soilSold)} Toprak satıldı: +${formatNumber(goldEarned)} Altın ve +${formatNumber(silverEarned)} Gümüş!`);
    }

    // Depo Kapasitesini Artır
    function upgradeDepot() {
        const cost = state.depotLevel * 1500;
        if (state.silver < cost) {
            showToast(`Kapasite artırmak için ${formatNumber(cost)} Gümüş gerekli.`);
            return;
        }

        state.silver -= cost;
        state.depotLevel += 1;
        state.storageCapacity = state.depotLevel * 10000;

        saveState();
        updateAllUI();
        renderShopList();
        renderMachinesGrid();
        showToast(`Depo kapasitesi ${formatNumber(getDepotCapacity())} Toprak seviyesine yükseltildi.`);
    }

    // Görev Ödülü Topla
    function claimTask(taskId) {
        if (state.claimedTasks.includes(taskId)) return;
        const task = TASKS_DATA.find(t => t.id === taskId);
        if (!task) return;

        if (taskId === 'first_sale' && state.totalSoldSoil < 100) {
            showToast('Bu görev için önce Depo sekmesinden en az 100 Toprak satmalısın.');
            return;
        }
        if (taskId === 'fleet_expansion') {
            const totalMac = state.machines.reduce((a, b) => a + b, 0);
            if (totalMac < 40) {
                showToast('Bu görev için toplam en az 40 iş makinesine sahip olmalısın.');
                return;
            }
        }
        if (taskId === 'heavy_machinery' && getTotalHourlyRate() <= 10000) {
            showToast('Bu görev için saatlik toprak kazı hızı 10 000 üzerinde olmalı.');
            return;
        }

        state.claimedTasks.push(taskId);
        state.silver += task.rewardSilver || 0;
        state.gold += task.rewardGold || 0;

        saveState();
        updateAllUI();
        renderTasks();
        renderShopList();
        renderMachinesGrid();
        showToast(`"${task.title}" ödülü alındı!`);
    }

    // Test Butonu: +1 Saat İleri Sar (totalHourlyRate doğrudan uncollectedSoil'e eklenir)
    function fastForwardOneHour() {
        const hourly = getTotalHourlyRate();
        if (hourly <= 0) {
            showToast('Kazı için önce Mağazadan iş makinesi satın alın.');
            return;
        }

        state.uncollectedSoil += hourly;

        saveState();
        updateAllUI();
        showToast(`+1 Saat İleri Sarıldı: Sahada +${formatNumber(hourly)} Toprak birikti.`);
    }

    // ==================== PASİF KAZI DÖNGÜSÜ & YUMUŞAK +1 GÖSTERGESİ ====================
    setInterval(() => {
        const now = Date.now();
        const elapsedSeconds = Math.max(0, (now - (state.lastTick || now)) / 1000);
        const hourly = getTotalHourlyRate();

        if (hourly > 0 && elapsedSeconds > 0) {
            state.uncollectedSoil += (hourly / 3600) * elapsedSeconds;
        }

        state.lastTick = now;
        try {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {}

        updateAllUI();
    }, 1000);

    // Aktif iş makinesi kartlarında hafif +1 kazı göstergesi
    setInterval(() => {
        if (activeTab !== 'machines') return;
        const ownedIds = MACHINE_TIERS.filter(m => (state.machines[m.id] || 0) > 0).map(m => m.id);
        if (ownedIds.length === 0) return;

        const randomId = ownedIds[Math.floor(Math.random() * ownedIds.length)];
        const anchor = document.getElementById(`tick-anchor-${randomId}`);
        if (!anchor) return;

        const badge = document.createElement('span');
        badge.className = 'float-tick text-[10px] font-semibold text-amber-400 pointer-events-none';
        badge.textContent = '+1';
        anchor.appendChild(badge);

        setTimeout(() => {
            if (badge.parentNode) badge.parentNode.removeChild(badge);
        }, 1600);
    }, 2400);

    // ==================== SEKME GEÇİŞLERİ VE MODALLAR ====================
    function switchTab(tabName) {
        activeTab = tabName;

        document.querySelectorAll('.page-section').forEach(sec => sec.classList.add('hidden'));
        const activeSec = document.getElementById(`tab-${tabName}`);
        if (activeSec) activeSec.classList.remove('hidden');

        document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
        const activeBtn = document.querySelector(`.nav-btn[data-tab="${tabName}"]`);
        if (activeBtn) activeBtn.classList.add('active');

        if (tabName === 'machines') renderMachinesGrid();
        if (tabName === 'shop') renderShopList();
        if (tabName === 'tasks') renderTasks();
        if (tabName === 'menu') renderMenuBreakdown();
        updateAllUI();
    }

    function openTopupModal() {
        document.getElementById('topup-modal').classList.remove('hidden');
    }

    function closeTopupModal() {
        document.getElementById('topup-modal').classList.add('hidden');
    }

    function addTestSilver(amount) {
        state.silver += amount;
        saveState();
        updateAllUI();
        renderShopList();
        renderMachinesGrid();
        closeTopupModal();
        showToast(`+${formatNumber(amount)} Gümüş bakiyenize eklendi.`);
    }

    let toastTimeout = null;
    function showToast(message) {
        const toast = document.getElementById('toast');
        const text = document.getElementById('toast-text');
        text.textContent = message;
        toast.classList.remove('opacity-0');
        toast.classList.add('opacity-100');

        clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => {
            toast.classList.remove('opacity-100');
            toast.classList.add('opacity-0');
        }, 2300);
    }

    function resetGame() {
        try {
            localStorage.removeItem(STORAGE_KEY);
        } catch (e) {}
        state = {
            ...DEFAULT_STATE,
            machines: [...DEFAULT_STATE.machines],
            claimedTasks: [],
            lastTick: Date.now()
        };
        shopQuantities = [1, 1, 1, 1, 1];
        saveState();
        updateAllUI();
        renderMachinesGrid();
        renderShopList();
        renderTasks();
        renderMenuBreakdown();
        showToast('Şantiye verileri başlangıç durumuna sıfırlandı.');
    }

    // ==================== BAŞLANGIÇ YÜKLEMESİ VE ÇEVRİMDIŞI KAZI ====================
    window.addEventListener('DOMContentLoaded', () => {
        const now = Date.now();
        const elapsedSec = Math.min(86400, Math.max(0, (now - (state.lastTick || now)) / 1000));
        if (elapsedSec > 1) {
            const offlineExcavated = (getTotalHourlyRate() / 3600) * elapsedSec;
            state.uncollectedSoil += offlineExcavated;
        }
        state.lastTick = now;

        renderMachinesGrid();
        renderShopList();
        renderTasks();
        renderMenuBreakdown();
        updateAllUI();
    });
</script>
</body>
</html>