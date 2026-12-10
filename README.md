<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>Timo Auto | Nội Thất Ô Tô, Màn Hình Android, Độ Đèn & Chăm Sóc Xe Đà Nẵng</title>
  <meta name="description" content="Timo Auto (timoauto.com) - Trung tâm nâng cấp phụ kiện, màn hình Android, âm thanh, camera 360, độ đèn bi laser, bọc ghế da & chăm sóc xe chuyên nghiệp tại Lô 01 Block B2.21 Nguyễn Phước Lan, Cẩm Lệ, Đà Nẵng. Hotline: 0768.548.789." />

  <!-- Open Graph / Thumbnail khi chia sẻ link trang web -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Timo Auto - timoauto.com" />
  <meta property="og:title" content="Timo Auto - Trung Tâm Nâng Cấp & Chăm Sóc Ô Tô Chuyên Nghiệp Đà Nẵng" />
  <meta property="og:description" content="Chuyên màn hình Android, Android Box, độ loa, camera hành trình, camera 360, bọc ghế da Nappa, độ đèn Bi Laser & chăm sóc xe Detailing tại Cẩm Lệ, Đà Nẵng. Hotline: 0768.548.789." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" />
  <meta property="og:image:alt" content="Logo Timo Auto Đà Nẵng" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              dark: '#111827',
              charcoal: '#1E293B',
              red: '#DC2626',
              redDark: '#B91C1C',
              gold: '#F59E0B',
              light: '#F8FAFC',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chống tràn viền ngang tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      font-family: 'Inter', sans-serif;
      background-color: #F8FAFC;
      color: #1E293B;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      padding-left: 12px;
      padding-right: 12px;
      margin-left: auto;
      margin-right: auto;
    }
    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* Tỷ lệ Banner chuẩn: 300x250 trên điện thoại, 1920x1000 trên máy tính */
    .hero-banner-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #0F172A;
    }
    @media (min-width: 768px) {
      .hero-banner-box {
        aspect-ratio: 1920 / 1000;
        max-height: 760px;
      }
    }

    /* Menu danh mục trên máy tính: chữ gọn, không bao giờ xuống dòng bên trong tên danh mục */
    .nav-item-nowrap {
      white-space: nowrap;
      word-break: keep-all;
    }

    /* Dropdown menu chuẩn Flatsome */
    .flatsome-dropdown {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
    }
    .group:hover .flatsome-dropdown,
    .group:focus-within .flatsome-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Card sản phẩm chuẩn Flatsome */
    .product-card {
      transition: transform 0.22s ease, box-shadow 0.22s ease;
    }
    .product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.1), 0 8px 10px -6px rgba(15, 23, 42, 0.06);
    }
    .product-card img {
      transition: transform 0.35s ease;
    }
    .product-card:hover img {
      transform: scale(1.04);
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { transform: scale(0.95); opacity: 0.75; }
      70% { transform: scale(1.35); opacity: 0; }
      100% { transform: scale(1.35); opacity: 0; }
    }
    .pulse-ring::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: #DC2626;
      z-index: -1;
      animation: pulseRing 1.8s cubic-bezier(0.24, 0, 0.38, 1) infinite;
    }

    /* Ẩn thanh cuộn ngang nhưng vẫn vuốt mượt cho thanh lọc nhanh trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="antialiased selection:bg-red-600 selection:text-white">

  <!-- ==================== SECTION 1: HEADER (CHUẨN FLATSOME 2 HÀNG) ==================== -->
  <header id="main-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
    <div class="bg-[#111827] text-white">
      <div class="flatsome-container py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên Mobile -->
        <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục" class="lg:hidden p-2 rounded-lg text-gray-200 hover:text-white hover:bg-gray-800 focus:outline-none shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo Timo Auto chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" onclick="resetFilter()" class="flex items-center gap-2 shrink-0 group">
          <div class="bg-white/95 px-2 py-1 rounded-md shadow-sm flex items-center justify-center">
            <img
              src="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3"
              data-drive-id="1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3"
              onerror="handleDriveError(this)"
              alt="Timo Auto Logo"
              class="h-7 sm:h-9 w-auto max-w-[125px] sm:max-w-[155px] object-contain"
            />
          </div>
          <div class="hidden xl:block leading-tight">
            <span class="block text-sm font-extrabold tracking-wide text-white uppercase">TIMO AUTO</span>
            <span class="block text-[11px] text-amber-400 font-medium">timoauto.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-4">
          <form onsubmit="handleSearchSubmit(event)" class="relative flex items-center w-full">
            <input
              id="search-input"
              type="text"
              oninput="handleLiveSearch(this.value)"
              placeholder="Tìm màn hình Zestech, Vietmap, Bi Laser, thảm sàn..."
              class="w-full bg-gray-800/90 text-white placeholder-gray-400 text-xs sm:text-sm pl-3.5 pr-10 py-2 rounded-full border border-gray-700 focus:border-red-500 focus:bg-gray-900 focus:outline-none transition"
            />
            <button type="submit" aria-label="Tìm kiếm" class="absolute right-1.5 bg-red-600 hover:bg-red-700 text-white p-1.5 rounded-full transition">
              <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 103.5 10.5a7.5 7.5 0 0013.15 6.15z" />
              </svg>
            </button>
          </form>
        </div>

        <!-- Nút Giỏ hàng -->
        <button
          type="button"
          onclick="toggleCartDrawer(true)"
          class="relative flex items-center gap-2 bg-gray-800 hover:bg-red-600 text-white px-3 py-2 rounded-full border border-gray-700 hover:border-red-600 transition shrink-0"
          aria-label="Giỏ hàng"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
          <span id="cart-badge" class="bg-red-600 text-white text-[11px] font-bold min-w-[20px] h-5 px-1.5 rounded-full flex items-center justify-center border border-gray-900">0</span>
        </button>
      </div>
    </div>

    <!-- Hàng dưới: Thanh Danh Mục Trang Web (Desktop: chữ gọn 1 hàng, không bao giờ xuống dòng trong tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-white border-b border-gray-200">
      <div class="flatsome-container">
        <ul class="flex flex-wrap items-center justify-center xl:justify-between gap-x-3 xl:gap-x-4 gap-y-1 py-2 text-[12px] xl:text-[12.5px] font-bold text-gray-800 uppercase tracking-tight">
          <li>
            <a href="#trang-chu" onclick="resetFilter()" class="nav-item-nowrap inline-block py-1 px-1.5 text-red-600 hover:text-red-700 transition">TRANG CHỦ</a>
          </li>
          <li>
            <a href="#gioi-thieu" class="nav-item-nowrap inline-block py-1 px-1.5 hover:text-red-600 transition">GIỚI THIỆU</a>
          </li>

          <!-- Dropdown SẢN PHẨM tổng hợp -->
          <li class="relative group">
            <a href="#san-pham" onclick="filterByCategory('all')" class="nav-item-nowrap inline-flex items-center gap-1 py-1 px-1.5 hover:text-red-600 transition">
              <span>SẢN PHẨM</span>
              <svg class="w-3.5 h-3.5 text-gray-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
            </a>
            <div class="flatsome-dropdown absolute left-0 top-full pt-1 w-[740px] z-50">
              <div class="bg-white rounded-lg shadow-xl border border-gray-200 p-4 grid grid-cols-2 gap-4 normal-case font-normal text-xs">
                <div>
                  <button type="button" onclick="filterByCategory('man-hinh-am-thanh')" class="font-bold text-red-600 uppercase text-[12px] mb-1.5 hover:underline text-left block">Màn hình &amp; Âm thanh</button>
                  <ul class="space-y-1 text-gray-600">
                    <li><button type="button" onclick="filterBySubcategory('Màn hình Android ô tô')" class="hover:text-red-600 text-left">• Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Android Box ô tô')" class="hover:text-red-600 text-left">• Android Box ô tô (Texpad TP650 Plus)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Độ loa & Âm thanh')" class="hover:text-red-600 text-left">• Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply, cách âm)</button></li>
                  </ul>
                </div>
                <div>
                  <button type="button" onclick="filterByCategory('camera-an-toan')" class="font-bold text-red-600 uppercase text-[12px] mb-1.5 hover:underline text-left block">Camera &amp; Thiết bị an toàn</button>
                  <ul class="space-y-1 text-gray-600">
                    <li><button type="button" onclick="filterBySubcategory('Camera hành trình')" class="hover:text-red-600 text-left">• Camera hành trình (Vietmap, 70mai...)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Camera 360 độ ô tô')" class="hover:text-red-600 text-left">• Camera 360 độ ô tô (TexPad Zone 4 Plus)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Cảm biến áp suất lốp')" class="hover:text-red-600 text-left">• Cảm biến áp suất lốp (TPMS TexPad TX900)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Cảm biến va chạm')" class="hover:text-red-600 text-left">• Cảm biến va chạm / Cảnh báo điểm mù</button></li>
                  </ul>
                </div>
                <div>
                  <button type="button" onclick="filterByCategory('noi-that-tien-nghi')" class="font-bold text-red-600 uppercase text-[12px] mb-1.5 hover:underline text-left block">Nội thất &amp; Tiện nghi trong xe</button>
                  <ul class="space-y-1 text-gray-600">
                    <li><button type="button" onclick="filterBySubcategory('Bọc ghế da ô tô')" class="hover:text-red-600 text-left">• Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Thảm lót sàn')" class="hover:text-red-600 text-left">• Thảm lót sàn (Thảm Kata, Kardo, đúc TPE, 5D/6D)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Độ trần sao')" class="hover:text-red-600 text-left">• Độ trần sao / Bọc trần da lộn (360 bóng)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Cửa hít tự động')" class="hover:text-red-600 text-left">• Cửa hít tự động / Cốp điện tự động Master Door</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Đề nổ từ xa Smartkey')" class="hover:text-red-600 text-left">• Đề nổ từ xa Smartkey DSmart</button></li>
                  </ul>
                </div>
                <div>
                  <button type="button" onclick="filterByCategory('do-den-ngoai-that')" class="font-bold text-red-600 uppercase text-[12px] mb-1.5 hover:underline text-left block">Độ đèn &amp; Ngoại thất</button>
                  <ul class="space-y-1 text-gray-600">
                    <li><button type="button" onclick="filterBySubcategory('Độ đèn tăng sáng')" class="hover:text-red-600 text-left">• Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Đèn LED nội thất')" class="hover:text-red-600 text-left">• Đèn LED nội thất (Ambient Light V3)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Dán phim cách nhiệt')" class="hover:text-red-600 text-left">• Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</button></li>
                    <li><button type="button" onclick="filterBySubcategory('Phụ kiện trang trí')" class="hover:text-red-600 text-left">• Phụ kiện trang trí (Vè che mưa, bệ bước chân...)</button></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Danh mục 1: Màn hình & Âm thanh -->
          <li class="relative group">
            <button type="button" onclick="filterByCategory('man-hinh-am-thanh')" class="nav-item-nowrap inline-flex items-center gap-0.5 py-1 px-1.5 hover:text-red-600 transition uppercase">
              <span>Màn hình &amp; Âm thanh</span>
              <svg class="w-3 h-3 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
            </button>
            <div class="flatsome-dropdown absolute left-0 top-full pt-1 w-64 z-50">
              <ul class="bg-white rounded-lg shadow-lg border border-gray-200 py-2 text-xs font-medium text-gray-700 normal-case">
                <li><button type="button" onclick="filterBySubcategory('Màn hình Android ô tô')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Màn hình Android ô tô</button></li>
                <li><button type="button" onclick="filterBySubcategory('Android Box ô tô')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Android Box ô tô</button></li>
                <li><button type="button" onclick="filterBySubcategory('Độ loa & Âm thanh')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Độ loa &amp; Âm thanh</button></li>
              </ul>
            </div>
          </li>

          <!-- Danh mục 2: Camera & Thiết bị an toàn -->
          <li class="relative group">
            <button type="button" onclick="filterByCategory('camera-an-toan')" class="nav-item-nowrap inline-flex items-center gap-0.5 py-1 px-1.5 hover:text-red-600 transition uppercase">
              <span>Camera &amp; Thiết bị an toàn</span>
              <svg class="w-3 h-3 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
            </button>
            <div class="flatsome-dropdown absolute left-0 top-full pt-1 w-64 z-50">
              <ul class="bg-white rounded-lg shadow-lg border border-gray-200 py-2 text-xs font-medium text-gray-700 normal-case">
                <li><button type="button" onclick="filterBySubcategory('Camera hành trình')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Camera hành trình (Vietmap, 70mai...)</button></li>
                <li><button type="button" onclick="filterBySubcategory('Camera 360 độ ô tô')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Camera 360 độ ô tô</button></li>
                <li><button type="button" onclick="filterBySubcategory('Cảm biến áp suất lốp')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Cảm biến áp suất lốp (TPMS)</button></li>
                <li><button type="button" onclick="filterBySubcategory('Cảm biến va chạm')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Cảm biến va chạm / Điểm mù</button></li>
              </ul>
            </div>
          </li>

          <!-- Danh mục 3: Nội thất & Tiện nghi trong xe -->
          <li class="relative group">
            <button type="button" onclick="filterByCategory('noi-that-tien-nghi')" class="nav-item-nowrap inline-flex items-center gap-0.5 py-1 px-1.5 hover:text-red-600 transition uppercase">
              <span>Nội thất &amp; Tiện nghi trong xe</span>
              <svg class="w-3 h-3 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
            </button>
            <div class="flatsome-dropdown absolute left-0 top-full pt-1 w-64 z-50">
              <ul class="bg-white rounded-lg shadow-lg border border-gray-200 py-2 text-xs font-medium text-gray-700 normal-case">
                <li><button type="button" onclick="filterBySubcategory('Bọc ghế da ô tô')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Bọc ghế da ô tô (Da Nappa, công nghiệp)</button></li>
                <li><button type="button" onclick="filterBySubcategory('Thảm lót sàn')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Thảm lót sàn (Kata, Kardo, TPE)</button></li>
                <li><button type="button" onclick="filterBySubcategory('Độ trần sao')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Độ trần sao / Bọc trần da lộn</button></li>
                <li><button type="button" onclick="filterBySubcategory('Cửa hít tự động')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Cửa hít tự động / Cốp điện tự động</button></li>
                <li><button type="button" onclick="filterBySubcategory('Đề nổ từ xa Smartkey')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Đề nổ từ xa Smartkey</button></li>
              </ul>
            </div>
          </li>

          <!-- Danh mục 4: Độ đèn & Ngoại thất -->
          <li class="relative group">
            <button type="button" onclick="filterByCategory('do-den-ngoai-that')" class="nav-item-nowrap inline-flex items-center gap-0.5 py-1 px-1.5 hover:text-red-600 transition uppercase">
              <span>Độ đèn &amp; Ngoại thất</span>
              <svg class="w-3 h-3 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
            </button>
            <div class="flatsome-dropdown absolute right-0 top-full pt-1 w-64 z-50">
              <ul class="bg-white rounded-lg shadow-lg border border-gray-200 py-2 text-xs font-medium text-gray-700 normal-case">
                <li><button type="button" onclick="filterBySubcategory('Độ đèn tăng sáng')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Độ đèn tăng sáng (Bi Laser, Bi LED)</button></li>
                <li><button type="button" onclick="filterBySubcategory('Đèn LED nội thất')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Đèn LED nội thất (Ambient Light)</button></li>
                <li><button type="button" onclick="filterBySubcategory('Dán phim cách nhiệt')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Dán phim cách nhiệt (3M, Llumar...)</button></li>
                <li><button type="button" onclick="filterBySubcategory('Phụ kiện trang trí')" class="w-full text-left px-3.5 py-2 hover:bg-red-50 hover:text-red-600">Phụ kiện trang trí (Vè che mưa...)</button></li>
              </ul>
            </div>
          </li>

          <li>
            <a href="#dich-vu" class="nav-item-nowrap inline-block py-1 px-1.5 hover:text-red-600 transition">Dịch vụ lắp đặt &amp; Độ xe</a>
          </li>
          <li>
            <a href="#tin-tuc" class="nav-item-nowrap inline-block py-1 px-1.5 hover:text-red-600 transition">Tin tức</a>
          </li>
          <li>
            <a href="#lien-he" class="nav-item-nowrap inline-block py-1 px-1.5 hover:text-red-600 transition">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục vuốt gọn trên Mobile -->
    <div class="lg:hidden bg-white border-b border-gray-200 overflow-x-auto no-scrollbar">
      <div class="flex items-center gap-1.5 px-3 py-2 text-[11px] font-bold uppercase text-gray-700">
        <button type="button" onclick="resetFilter()" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-red-600 text-white">Trang chủ</button>
        <button type="button" onclick="filterByCategory('man-hinh-am-thanh')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-gray-100 hover:bg-red-50 hover:text-red-600">Màn hình &amp; Âm thanh</button>
        <button type="button" onclick="filterByCategory('camera-an-toan')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-gray-100 hover:bg-red-50 hover:text-red-600">Camera &amp; An toàn</button>
        <button type="button" onclick="filterByCategory('noi-that-tien-nghi')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-gray-100 hover:bg-red-50 hover:text-red-600">Nội thất &amp; Tiện nghi</button>
        <button type="button" onclick="filterByCategory('do-den-ngoai-that')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-gray-100 hover:bg-red-50 hover:text-red-600">Độ đèn &amp; Ngoại thất</button>
        <a href="#dich-vu" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-gray-100 hover:bg-red-50 hover:text-red-600">Dịch vụ độ xe</a>
        <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-gray-100 hover:bg-red-50 hover:text-red-600">Tin tức</a>
        <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-gray-100 hover:bg-red-50 hover:text-red-600">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== DRAWER MENU TRÊN MOBILE ==================== -->
  <div id="mobile-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleMobileDrawer(false)" class="fixed inset-0 bg-black/60 backdrop-blur-xs"></div>
    <div class="relative w-[82%] max-w-xs bg-white h-full shadow-2xl flex flex-col overflow-y-auto">
      <div class="bg-[#111827] text-white p-4 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="bg-white px-2 py-1 rounded">
            <img src="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" data-drive-id="1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" onerror="handleDriveError(this)" alt="Timo Auto" class="h-7 w-auto object-contain" />
          </div>
          <span class="font-bold text-sm">TIMO AUTO</span>
        </div>
        <button type="button" onclick="toggleMobileDrawer(false)" class="p-1.5 text-gray-300 hover:text-white">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
        </button>
      </div>

      <div class="p-3 divide-y divide-gray-100 text-sm font-semibold text-gray-800">
        <a href="#trang-chu" onclick="resetFilter(); toggleMobileDrawer(false)" class="block py-2.5 px-2 text-red-600">TRANG CHỦ</a>
        <a href="#gioi-thieu" onclick="toggleMobileDrawer(false)" class="block py-2.5 px-2">GIỚI THIỆU</a>

        <!-- Accordion Danh mục sản phẩm -->
        <div class="py-2 px-2">
          <button type="button" onclick="filterByCategory('man-hinh-am-thanh'); toggleMobileDrawer(false)" class="w-full text-left font-bold text-gray-900 py-1">Màn hình &amp; Âm thanh</button>
          <div class="pl-3 mt-1 space-y-1.5 text-xs font-normal text-gray-600">
            <button type="button" onclick="filterBySubcategory('Màn hình Android ô tô'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Màn hình Android ô tô</button>
            <button type="button" onclick="filterBySubcategory('Android Box ô tô'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Android Box ô tô</button>
            <button type="button" onclick="filterBySubcategory('Độ loa & Âm thanh'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Độ loa &amp; Âm thanh</button>
          </div>
        </div>

        <div class="py-2 px-2">
          <button type="button" onclick="filterByCategory('camera-an-toan'); toggleMobileDrawer(false)" class="w-full text-left font-bold text-gray-900 py-1">Camera &amp; Thiết bị an toàn</button>
          <div class="pl-3 mt-1 space-y-1.5 text-xs font-normal text-gray-600">
            <button type="button" onclick="filterBySubcategory('Camera hành trình'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Camera hành trình (Vietmap, 70mai)</button>
            <button type="button" onclick="filterBySubcategory('Camera 360 độ ô tô'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Camera 360 độ ô tô</button>
            <button type="button" onclick="filterBySubcategory('Cảm biến áp suất lốp'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Cảm biến áp suất lốp (TPMS)</button>
            <button type="button" onclick="filterBySubcategory('Cảm biến va chạm'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Cảm biến va chạm / Điểm mù</button>
          </div>
        </div>

        <div class="py-2 px-2">
          <button type="button" onclick="filterByCategory('noi-that-tien-nghi'); toggleMobileDrawer(false)" class="w-full text-left font-bold text-gray-900 py-1">Nội thất &amp; Tiện nghi trong xe</button>
          <div class="pl-3 mt-1 space-y-1.5 text-xs font-normal text-gray-600">
            <button type="button" onclick="filterBySubcategory('Bọc ghế da ô tô'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Bọc ghế da ô tô (Da Nappa, công nghiệp)</button>
            <button type="button" onclick="filterBySubcategory('Thảm lót sàn'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Thảm lót sàn (Kata, Kardo)</button>
            <button type="button" onclick="filterBySubcategory('Độ trần sao'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Độ trần sao / Bọc trần da lộn</button>
            <button type="button" onclick="filterBySubcategory('Cửa hít tự động'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Cửa hít tự động / Cốp điện</button>
            <button type="button" onclick="filterBySubcategory('Đề nổ từ xa Smartkey'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Đề nổ từ xa Smartkey</button>
          </div>
        </div>

        <div class="py-2 px-2">
          <button type="button" onclick="filterByCategory('do-den-ngoai-that'); toggleMobileDrawer(false)" class="w-full text-left font-bold text-gray-900 py-1">Độ đèn &amp; Ngoại thất</button>
          <div class="pl-3 mt-1 space-y-1.5 text-xs font-normal text-gray-600">
            <button type="button" onclick="filterBySubcategory('Độ đèn tăng sáng'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Độ đèn tăng sáng (Bi Laser, Bi LED)</button>
            <button type="button" onclick="filterBySubcategory('Đèn LED nội thất'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Đèn LED nội thất (Ambient Light)</button>
            <button type="button" onclick="filterBySubcategory('Dán phim cách nhiệt'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Dán phim cách nhiệt (3M, Llumar...)</button>
            <button type="button" onclick="filterBySubcategory('Phụ kiện trang trí'); toggleMobileDrawer(false)" class="block text-left py-0.5">+ Phụ kiện trang trí</button>
          </div>
        </div>

        <a href="#dich-vu" onclick="toggleMobileDrawer(false)" class="block py-2.5 px-2">Dịch vụ lắp đặt &amp; Độ xe</a>
        <a href="#tin-tuc" onclick="toggleMobileDrawer(false)" class="block py-2.5 px-2">Tin tức</a>
        <a href="#lien-he" onclick="toggleMobileDrawer(false)" class="block py-2.5 px-2">Liên hệ</a>
      </div>

      <div class="mt-auto p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1.5">
        <p class="font-bold text-gray-900">TIMO AUTO ĐÀ NẴNG</p>
        <p>📍 Lô 01 Block B2.21 đường Nguyễn Phước Lan, Cẩm Lệ, TP Đà Nẵng</p>
        <p>📞 Hotline: <a href="tel:0768548789" class="text-red-600 font-bold">0768.548.789</a></p>
      </div>
    </div>
  </div>

  <!-- ==================== SECTION 2: 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE) ==================== -->
  <section id="trang-chu" aria-label="Banner khuyến mãi Timo Auto" class="w-full bg-[#0F172A]">
    <div class="flatsome-container py-2 sm:py-3">
      <div class="hero-banner-box rounded-xl shadow-lg border border-gray-800 select-none">

        <!-- Slide 1 -->
        <div id="hero-slide-0" class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-100 z-10">
          <img
            src="https://lh3.googleusercontent.com/d/1GdCCXN8hg6jArd4wOYsBoyRDc8RKX1m-"
            data-drive-id="1GdCCXN8hg6jArd4wOYsBoyRDc8RKX1m-"
            onerror="handleDriveError(this)"
            alt="Timo Auto Đà Nẵng - Trung tâm nâng cấp màn hình Android và âm thanh ô tô"
            class="w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0B1120]/92 via-[#0B1120]/75 to-[#0B1120]/35"></div>
          <!-- Vùng an toàn chữ cách xa viền ảnh banner trên cả Mobile (300x250) và PC (1920x1000) -->
          <div class="absolute inset-0 flex items-center px-8 py-6 sm:px-14 md:px-24 lg:px-32">
            <div class="max-w-[88%] sm:max-w-xl md:max-w-2xl text-white">
              <span class="inline-block bg-red-600 text-white text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-wider px-2.5 py-0.5 sm:px-3 sm:py-1 rounded mb-1.5 sm:mb-3">
                TIMO AUTO ĐÀ NẴNG • CHÍNH HÃNG 100%
              </span>
              <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight mb-1.5 sm:mb-3">
                NÂNG CẤP MÀN HÌNH ANDROID &amp; CAMERA 360 Ô TÔ
              </h1>
              <p class="text-[11px] sm:text-sm md:text-lg text-gray-200 leading-snug sm:leading-relaxed mb-2.5 sm:mb-5">
                Phân phối &amp; lắp đặt chuẩn giắc zin Zestech, Teyes, OledPro, Gotech, Vietmap. Bảo hành điện tử toàn quốc tại Cẩm Lệ, Đà Nẵng.
              </p>
              <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#san-pham" onclick="filterByCategory('man-hinh-am-thanh')" class="bg-red-600 hover:bg-red-700 text-white text-[11px] sm:text-sm md:text-base font-bold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg shadow transition">
                  Xem Bảng Giá Ưu Đãi
                </a>
                <a href="#bao-gia-nhanh" class="bg-white/15 hover:bg-white/25 backdrop-blur-xs border border-white/30 text-white text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg transition">
                  Nhận Tư Vấn Miễn Phí
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Slide 2 -->
        <div id="hero-slide-1" class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-0 pointer-events-none z-0">
          <img
            src="https://lh3.googleusercontent.com/d/1bUcMDV2PQDC2frBM_UHKnT9sEJUnKIkc"
            data-drive-id="1bUcMDV2PQDC2frBM_UHKnT9sEJUnKIkc"
            onerror="handleDriveError(this)"
            alt="Timo Auto Đà Nẵng - Độ đèn Bi Laser, Bọc ghế da Nappa và Dán phim cách nhiệt 3M"
            class="w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0B1120]/92 via-[#0B1120]/75 to-[#0B1120]/35"></div>
          <!-- Vùng an toàn chữ cách xa viền ảnh banner trên cả Mobile (300x250) và PC (1920x1000) -->
          <div class="absolute inset-0 flex items-center px-8 py-6 sm:px-14 md:px-24 lg:px-32">
            <div class="max-w-[88%] sm:max-w-xl md:max-w-2xl text-white">
              <span class="inline-block bg-amber-500 text-gray-950 text-[10px] sm:text-xs md:text-sm font-extrabold uppercase tracking-wider px-2.5 py-0.5 sm:px-3 sm:py-1 rounded mb-1.5 sm:mb-3">
                CHĂM SÓC &amp; ĐỘ XE CHUYÊN NGHIỆP
              </span>
              <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight mb-1.5 sm:mb-3">
                ĐỘ ĐÈN BI LASER, BỌC GHẾ DA NAPPA &amp; PHIM 3M
              </h2>
              <p class="text-[11px] sm:text-sm md:text-lg text-gray-200 leading-snug sm:leading-relaxed mb-2.5 sm:mb-5">
                Không gian thi công tiêu chuẩn Detailing, đội ngũ kỹ thuật viên tay nghề cao tại Nguyễn Phước Lan, Hòa Xuân, Đà Nẵng.
              </p>
              <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#san-pham" onclick="filterByCategory('do-den-ngoai-that')" class="bg-red-600 hover:bg-red-700 text-white text-[11px] sm:text-sm md:text-base font-bold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg shadow transition">
                  Khám Phá Phụ Kiện
                </a>
                <a href="#dich-vu" class="bg-white/15 hover:bg-white/25 backdrop-blur-xs border border-white/30 text-white text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg transition">
                  Dịch Vụ Lắp Đặt
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng trái / phải -->
        <button type="button" onclick="prevSlide()" aria-label="Banner trước" class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 bg-black/45 hover:bg-red-600 text-white w-7 h-7 sm:w-10 sm:h-10 rounded-full flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" /></svg>
        </button>
        <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 bg-black/45 hover:bg-red-600 text-white w-7 h-7 sm:w-10 sm:h-10 rounded-full flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" /></svg>
        </button>

        <!-- Chấm tròn chỉ báo Slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1" class="w-6 sm:w-8 h-1.5 sm:h-2 rounded-full bg-red-600 transition-all"></button>
          <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2" class="w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SECTION 3: DANH MỤC NỔI BẬT TRANG CHỦ (CHỮ NHỎ GỌN CHUẨN FLATSOME) ==================== -->
  <section class="py-4 sm:py-6">
    <div class="flatsome-container">
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 sm:gap-4">
        <button type="button" onclick="filterByCategory('man-hinh-am-thanh')" class="bg-white hover:border-red-600 border border-gray-200 rounded-xl p-3 sm:p-4 flex items-center gap-3 shadow-xs transition text-left group">
          <img src="https://lh3.googleusercontent.com/d/1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg" data-drive-id="1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg" onerror="handleDriveError(this)" alt="Màn hình & Âm thanh" class="w-12 h-12 sm:w-14 sm:h-14 rounded-lg object-cover shrink-0 bg-gray-100" />
          <div class="min-w-0">
            <h3 class="text-xs sm:text-[13px] font-bold text-gray-900 group-hover:text-red-600 leading-snug">Màn hình &amp; Âm thanh</h3>
            <p class="text-[11px] text-gray-500 mt-0.5">Zestech, Teyes, Audison...</p>
          </div>
        </button>

        <button type="button" onclick="filterByCategory('camera-an-toan')" class="bg-white hover:border-red-600 border border-gray-200 rounded-xl p-3 sm:p-4 flex items-center gap-3 shadow-xs transition text-left group">
          <img src="https://lh3.googleusercontent.com/d/1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR" data-drive-id="1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR" onerror="handleDriveError(this)" alt="Camera & Thiết bị an toàn" class="w-12 h-12 sm:w-14 sm:h-14 rounded-lg object-cover shrink-0 bg-gray-100" />
          <div class="min-w-0">
            <h3 class="text-xs sm:text-[13px] font-bold text-gray-900 group-hover:text-red-600 leading-snug">Camera &amp; An toàn</h3>
            <p class="text-[11px] text-gray-500 mt-0.5">Vietmap, 70mai, TexPad...</p>
          </div>
        </button>

        <button type="button" onclick="filterByCategory('noi-that-tien-nghi')" class="bg-white hover:border-red-600 border border-gray-200 rounded-xl p-3 sm:p-4 flex items-center gap-3 shadow-xs transition text-left group">
          <img src="https://lh3.googleusercontent.com/d/1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc" data-drive-id="1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc" onerror="handleDriveError(this)" alt="Nội thất & Tiện nghi trong xe" class="w-12 h-12 sm:w-14 sm:h-14 rounded-lg object-cover shrink-0 bg-gray-100" />
          <div class="min-w-0">
            <h3 class="text-xs sm:text-[13px] font-bold text-gray-900 group-hover:text-red-600 leading-snug">Nội thất &amp; Tiện nghi</h3>
            <p class="text-[11px] text-gray-500 mt-0.5">Ghế da Nappa, Thảm Kata...</p>
          </div>
        </button>

        <button type="button" onclick="filterByCategory('do-den-ngoai-that')" class="bg-white hover:border-red-600 border border-gray-200 rounded-xl p-3 sm:p-4 flex items-center gap-3 shadow-xs transition text-left group">
          <img src="https://lh3.googleusercontent.com/d/1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm" data-drive-id="1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm" onerror="handleDriveError(this)" alt="Độ đèn & Ngoại thất" class="w-12 h-12 sm:w-14 sm:h-14 rounded-lg object-cover shrink-0 bg-gray-100" />
          <div class="min-w-0">
            <h3 class="text-xs sm:text-[13px] font-bold text-gray-900 group-hover:text-red-600 leading-snug">Độ đèn &amp; Ngoại thất</h3>
            <p class="text-[11px] text-gray-500 mt-0.5">Bi Laser, Phim 3M, LED...</p>
          </div>
        </button>
      </div>
    </div>
  </section>

  <!-- ==================== SECTION 4: KHU VỰC SẢN PHẨM CHÍNH HÃNG (CHUẨN FLATSOME) ==================== -->
  <section id="san-pham" class="py-4 sm:py-8">
    <div class="flatsome-container">
      <!-- Thanh tiêu đề & bộ lọc chuẩn UX Builder -->
      <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-5 mb-5 shadow-xs">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 border-b border-gray-200 pb-3.5">
          <div>
            <h2 id="catalog-heading" class="text-base sm:text-xl font-extrabold text-gray-900 uppercase tracking-tight flex items-center gap-2">
              <span class="w-1.5 h-6 bg-red-600 rounded-full inline-block"></span>
              <span>SẢN PHẨM &amp; PHỤ KIỆN Ô TÔ CHÍNH HÃNG</span>
            </h2>
            <p id="catalog-subheading" class="text-xs text-gray-500 mt-1">Giá niêm yết minh bạch • Lắp đặt chuẩn giắc zin • Bảo hành điện tử chính hãng</p>
          </div>

          <!-- Bộ lọc sắp xếp giá -->
          <div class="flex items-center gap-2 self-start md:self-auto">
            <label for="sort-select" class="text-xs text-gray-600 whitespace-nowrap">Sắp xếp:</label>
            <select id="sort-select" onchange="applyFilters()" class="text-xs border border-gray-300 rounded-lg px-2.5 py-1.5 bg-gray-50 text-gray-800 focus:outline-none focus:border-red-600">
              <option value="default">Mặc định theo danh mục</option>
              <option value="price-asc">Giá: Thấp đến Cao</option>
              <option value="price-desc">Giá: Cao đến Thấp</option>
              <option value="discount">Giảm giá nhiều nhất</option>
            </select>
          </div>
        </div>

        <!-- Tabs lọc nhanh danh mục (chữ nhỏ gọn, không nhãn dán rườm rà) -->
        <div class="flex flex-wrap items-center gap-1.5 sm:gap-2 pt-3">
          <button type="button" data-cat-btn="all" onclick="filterByCategory('all')" class="cat-tab-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-red-600 text-white transition">
            Tất cả sản phẩm (23)
          </button>
          <button type="button" data-cat-btn="man-hinh-am-thanh" onclick="filterByCategory('man-hinh-am-thanh')" class="cat-tab-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-gray-100 text-gray-700 hover:bg-red-50 hover:text-red-600 transition">
            Màn hình &amp; Âm thanh (7)
          </button>
          <button type="button" data-cat-btn="camera-an-toan" onclick="filterByCategory('camera-an-toan')" class="cat-tab-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-gray-100 text-gray-700 hover:bg-red-50 hover:text-red-600 transition">
            Camera &amp; Thiết bị an toàn (5)
          </button>
          <button type="button" data-cat-btn="noi-that-tien-nghi" onclick="filterByCategory('noi-that-tien-nghi')" class="cat-tab-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-gray-100 text-gray-700 hover:bg-red-50 hover:text-red-600 transition">
            Nội thất &amp; Tiện nghi trong xe (7)
          </button>
          <button type="button" data-cat-btn="do-den-ngoai-that" onclick="filterByCategory('do-den-ngoai-that')" class="cat-tab-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-gray-100 text-gray-700 hover:bg-red-50 hover:text-red-600 transition">
            Độ đèn &amp; Ngoại thất (4)
          </button>
        </div>

        <!-- Thanh hiển thị bộ lọc con đang chọn (nếu có) -->
        <div id="active-filter-bar" class="hidden mt-3 pt-2.5 border-t border-dashed border-gray-200 flex items-center justify-between text-xs">
          <span class="text-gray-600">Đang lọc theo: <strong id="active-filter-label" class="text-red-600"></strong></span>
          <button type="button" onclick="resetFilter()" class="text-gray-500 hover:text-red-600 underline font-medium">Xóa bộ lọc</button>
        </div>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại (grid-cols-2), 3 cột tablet, 4-5 cột desktop -->
      <div id="product-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4">
        <!-- Render tự động bằng JavaScript chuẩn Flatsome -->
      </div>

      <!-- Thông báo khi không tìm thấy sản phẩm -->
      <div id="empty-search-state" class="hidden bg-white rounded-xl border border-gray-200 p-8 text-center">
        <p class="text-sm font-semibold text-gray-700 mb-2">Không tìm thấy sản phẩm phù hợp với từ khóa của bạn.</p>
        <button type="button" onclick="resetFilter()" class="bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-4 py-2 rounded-lg transition">Xem tất cả sản phẩm</button>
      </div>
    </div>
  </section>

  <!-- ==================== SECTION 5: DỊCH VỤ LẮP ĐẶT & ĐỘ XE + HÌNH ẢNH TRUNG TÂM ==================== -->
  <section id="dich-vu" class="py-6 sm:py-10 bg-white border-y border-gray-200">
    <div class="flatsome-container">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-5">
        <div>
          <h2 class="text-base sm:text-xl font-extrabold text-gray-900 uppercase tracking-tight flex items-center gap-2">
            <span class="w-1.5 h-6 bg-red-600 rounded-full inline-block"></span>
            <span>DỊCH VỤ LẮP ĐẶT &amp; ĐỘ XE CHUYÊN NGHIỆP</span>
          </h2>
          <p class="text-xs text-gray-500 mt-1">Thi công tỉ mỉ, an toàn hệ thống điện nguyên bản tại Timo Auto Đà Nẵng</p>
        </div>
        <a href="#bao-gia-nhanh" class="text-xs font-bold text-red-600 hover:text-red-700 uppercase">Đặt lịch thi công ngay →</a>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 sm:gap-6 items-stretch">
        <!-- Cột trái: Ảnh dịch vụ lắp đặt chính -->
        <div class="lg:col-span-5 relative rounded-xl overflow-hidden shadow-md border border-gray-200 min-h-[240px]">
          <img
            src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
            data-drive-id="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
            onerror="handleDriveError(this)"
            alt="Dịch vụ lắp đặt & Độ xe Timo Auto"
            class="w-full h-full object-cover"
          />
          <div class="absolute inset-0 bg-gradient-to-t from-black/85 via-black/30 to-transparent flex flex-col justify-end p-4 sm:p-6 text-white">
            <span class="text-[11px] font-bold uppercase tracking-wider text-amber-400 mb-1">XƯỞNG DỊCH VỤ TIMO AUTO</span>
            <h3 class="text-base sm:text-xl font-extrabold leading-snug mb-1.5">Lắp Đặt Phụ Kiện Chuẩn Giắc Zin &amp; Detailing</h3>
            <p class="text-xs text-gray-200 leading-relaxed">Cam kết không cắt trích dây điện zin, căn chỉnh thước lái &amp; ánh sáng đèn bằng máy laser chuyên dụng.</p>
          </div>
        </div>

        <!-- Cột phải: 4 gói dịch vụ tiêu biểu -->
        <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
          <div class="bg-gray-50 rounded-xl p-4 border border-gray-200 flex flex-col justify-between">
            <div>
              <div class="w-9 h-9 rounded-lg bg-red-600/10 text-red-600 flex items-center justify-center font-extrabold text-sm mb-2.5">01</div>
              <h4 class="text-sm font-bold text-gray-900 mb-1">Nâng Cấp Màn Hình, Camera 360 &amp; Âm Thanh</h4>
              <p class="text-xs text-gray-600 leading-relaxed">Lắp đặt màn hình Android Zestech, Teyes, OledPro, Gotech, căn bạt camera 360 độ chuẩn xác từng milimet và căn chỉnh DSP âm thanh.</p>
            </div>
            <button type="button" onclick="prefillQuote('Nâng cấp Màn hình / Camera 360 / Âm thanh')" class="mt-3 text-xs font-bold text-red-600 hover:underline text-left">Nhận báo giá gói lắp đặt →</button>
          </div>

          <div class="bg-gray-50 rounded-xl p-4 border border-gray-200 flex flex-col justify-between">
            <div>
              <div class="w-9 h-9 rounded-lg bg-red-600/10 text-red-600 flex items-center justify-center font-extrabold text-sm mb-2.5">02</div>
              <h4 class="text-sm font-bold text-gray-900 mb-1">Độ Đèn Bi Laser, Bi LED &amp; Phim Cách Nhiệt 3M</h4>
              <p class="text-xs text-gray-600 leading-relaxed">Tăng sáng an toàn đường trường với Bi Laser X-Light, căn chỉnh tâm đèn chuẩn đăng kiểm. Phòng dán phim cách nhiệt 3M kín bụi tiêu chuẩn.</p>
            </div>
            <button type="button" onclick="prefillQuote('Độ đèn Bi Laser / Dán phim cách nhiệt 3M')" class="mt-3 text-xs font-bold text-red-600 hover:underline text-left">Nhận báo giá gói lắp đặt →</button>
          </div>

          <div class="bg-gray-50 rounded-xl p-4 border border-gray-200 flex flex-col justify-between">
            <div>
              <div class="w-9 h-9 rounded-lg bg-red-600/10 text-red-600 flex items-center justify-center font-extrabold text-sm mb-2.5">03</div>
              <h4 class="text-sm font-bold text-gray-900 mb-1">May Bọc Ghế Da Nappa, Trần Sao &amp; Cửa Hít</h4>
              <p class="text-xs text-gray-600 leading-relaxed">Đổi màu nội thất, bọc ghế da Nappa cao cấp, thi công trần sao rơi 360 bóng, lắp cửa hít tự động Master Door và Smartkey DSmart.</p>
            </div>
            <button type="button" onclick="prefillQuote('Bọc ghế da Nappa / Độ nội thất ô tô')" class="mt-3 text-xs font-bold text-red-600 hover:underline text-left">Nhận báo giá gói lắp đặt →</button>
          </div>

          <div class="bg-gray-50 rounded-xl p-4 border border-gray-200 flex flex-col justify-between">
            <div>
              <div class="w-9 h-9 rounded-lg bg-red-600/10 text-red-600 flex items-center justify-center font-extrabold text-sm mb-2.5">04</div>
              <h4 class="text-sm font-bold text-gray-900 mb-1">Chăm Sóc Xe Detailing, Tẩy Bụi Sơn &amp; Phủ Ceramic</h4>
              <p class="text-xs text-gray-600 leading-relaxed">Rửa xe chi tiết, vệ sinh nội thất – khoang máy, đánh bóng hiệu chỉnh bề mặt sơn và phủ Ceramic bảo vệ sơn xe bền đẹp dài lâu.</p>
            </div>
            <button type="button" onclick="prefillQuote('Chăm sóc xe Detailing / Phủ Ceramic')" class="mt-3 text-xs font-bold text-red-600 hover:underline text-left">Nhận báo giá gói dịch vụ →</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SECTION 6: GIỚI THIỆU TIMO AUTO & HÌNH ẢNH THI CÔNG THỰC TẾ ==================== -->
  <section id="gioi-thieu" class="py-6 sm:py-10">
    <div class="flatsome-container">
      <!-- Giới thiệu trung tâm Timo Auto -->
      <div class="bg-white rounded-xl border border-gray-200 p-4 sm:p-6 mb-6 shadow-xs">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
          <div class="lg:col-span-6 space-y-3">
            <span class="inline-block text-xs font-bold text-red-600 uppercase tracking-wider">VỀ CHÚNG TÔI • TIMO AUTO ĐÀ NẴNG</span>
            <h2 class="text-lg sm:text-2xl font-extrabold text-gray-900 leading-snug">
              Trung Tâm Chăm Sóc &amp; Nâng Cấp Xe Hơi Chuyên Nghiệp Tại Cẩm Lệ, Đà Nẵng
            </h2>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
              Tọa lạc tại <strong>Lô 01 Block B2.21 đường Nguyễn Phước Lan, Cẩm Lệ, TP Đà Nẵng</strong>, <strong>Timo Auto (timoauto.com)</strong> là địa chỉ tin cậy của cộng đồng chủ xe tại Đà Nẵng và miền Trung trong lĩnh vực nâng cấp phụ kiện công nghệ, độ đèn, âm thanh, nội thất da và chăm sóc xe Detailing.
            </p>
            <div class="grid grid-cols-3 gap-2.5 pt-1">
              <div class="bg-gray-50 border border-gray-200 rounded-lg p-2.5 text-center">
                <span class="block text-base sm:text-xl font-extrabold text-red-600">100%</span>
                <span class="block text-[11px] text-gray-600 font-medium">Hàng chính hãng</span>
              </div>
              <div class="bg-gray-50 border border-gray-200 rounded-lg p-2.5 text-center">
                <span class="block text-base sm:text-xl font-extrabold text-gray-900">100%</span>
                <span class="block text-[11px] text-gray-600 font-medium">Lắp đặt giắc zin</span>
              </div>
              <div class="bg-gray-50 border border-gray-200 rounded-lg p-2.5 text-center">
                <span class="block text-base sm:text-xl font-extrabold text-red-600">24/7</span>
                <span class="block text-[11px] text-gray-600 font-medium">Hỗ trợ kỹ thuật</span>
              </div>
            </div>
          </div>

          <!-- 4 ảnh trung tâm Timo Auto -->
          <div class="lg:col-span-6 grid grid-cols-2 gap-2.5">
            <div class="rounded-lg overflow-hidden aspect-video border border-gray-200 cursor-pointer" onclick="openLightbox('1GdCCXN8hg6jArd4wOYsBoyRDc8RKX1m-', 'Không gian trung tâm Timo Auto Đà Nẵng')">
              <img src="https://lh3.googleusercontent.com/d/1GdCCXN8hg6jArd4wOYsBoyRDc8RKX1m-" data-drive-id="1GdCCXN8hg6jArd4wOYsBoyRDc8RKX1m-" onerror="handleDriveError(this)" alt="Trung tâm Timo Auto 1" class="w-full h-full object-cover hover:scale-105 transition duration-300" />
            </div>
            <div class="rounded-lg overflow-hidden aspect-video border border-gray-200 cursor-pointer" onclick="openLightbox('1bUcMDV2PQDC2frBM_UHKnT9sEJUnKIkc', 'Khu vực thi công & chăm sóc xe Timo Auto')">
              <img src="https://lh3.googleusercontent.com/d/1bUcMDV2PQDC2frBM_UHKnT9sEJUnKIkc" data-drive-id="1bUcMDV2PQDC2frBM_UHKnT9sEJUnKIkc" onerror="handleDriveError(this)" alt="Trung tâm Timo Auto 2" class="w-full h-full object-cover hover:scale-105 transition duration-300" />
            </div>
            <div class="rounded-lg overflow-hidden aspect-video border border-gray-200 cursor-pointer" onclick="openLightbox('1mWuBihp47zkCK-fizL98s5byHcRI_Yt9', 'Xưởng nâng cấp nội thất & phụ kiện ô tô Timo Auto')">
              <img src="https://lh3.googleusercontent.com/d/1mWuBihp47zkCK-fizL98s5byHcRI_Yt9" data-drive-id="1mWuBihp47zkCK-fizL98s5byHcRI_Yt9" onerror="handleDriveError(this)" alt="Trung tâm Timo Auto 3" class="w-full h-full object-cover hover:scale-105 transition duration-300" />
            </div>
            <div class="rounded-lg overflow-hidden aspect-video border border-gray-200 cursor-pointer" onclick="openLightbox('1lJjGrtwISEZN0G8WLoVWHQv3mBmHnliF', 'Đội ngũ kỹ thuật viên Timo Auto Nguyễn Phước Lan')">
              <img src="https://lh3.googleusercontent.com/d/1lJjGrtwISEZN0G8WLoVWHQv3mBmHnliF" data-drive-id="1lJjGrtwISEZN0G8WLoVWHQv3mBmHnliF" onerror="handleDriveError(this)" alt="Trung tâm Timo Auto 4" class="w-full h-full object-cover hover:scale-105 transition duration-300" />
            </div>
          </div>
        </div>
      </div>

      <!-- Thư viện 10 ảnh thi công thực tế tại Timo Auto -->
      <div class="bg-white rounded-xl border border-gray-200 p-4 sm:p-6 shadow-xs">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-gray-900 uppercase tracking-tight flex items-center gap-2">
              <span class="w-1.5 h-5 bg-red-600 rounded-full inline-block"></span>
              <span>HÌNH ẢNH LẮP ĐẶT &amp; THI CÔNG THỰC TẾ</span>
            </h3>
            <p class="text-xs text-gray-500 mt-0.5">Bấm vào từng ảnh để xem chi tiết quá trình hoàn thiện xe của khách hàng tại Timo Auto</p>
          </div>
        </div>
        <div id="real-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 sm:gap-3">
          <!-- Render tự động 10 ảnh thực tế bằng JS -->
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SECTION 7: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM) ==================== -->
  <section id="tin-tuc" class="py-6 sm:py-10 bg-white border-t border-gray-200">
    <div class="flatsome-container">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-5">
        <div>
          <h2 class="text-base sm:text-xl font-extrabold text-gray-900 uppercase tracking-tight flex items-center gap-2">
            <span class="w-1.5 h-6 bg-red-600 rounded-full inline-block"></span>
            <span>TIN TỨC &amp; KINH NGHIỆM NÂNG CẤP XE</span>
          </h2>
          <p class="text-xs text-gray-500 mt-1">Cập nhật kiến thức độ xe, bảng giá phụ kiện mới nhất tại Timo Auto</p>
        </div>
      </div>

      <div id="blog-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <!-- Render tự động danh mục bài viết chuẩn Flatsome -->
      </div>
    </div>
  </section>

  <!-- ==================== SECTION 8: FORM YÊU CẦU BÁO GIÁ, FANPAGE & GOOGLE MAP TRANG CHỦ ==================== -->
  <section id="lien-he" class="py-6 sm:py-10 bg-gray-100 border-t border-gray-200">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

        <!-- Cột 1 (5/12): Form Yêu Cầu & Báo Giá Trang Chủ -->
        <div id="bao-gia-nhanh" class="lg:col-span-5 bg-white rounded-xl border border-gray-200 p-4 sm:p-6 shadow-xs flex flex-col justify-between">
          <div>
            <span class="inline-block text-[11px] font-bold uppercase text-red-600 tracking-wider mb-1">TƯ VẤN &amp; ĐẶT LỊCH NHANH</span>
            <h2 class="text-base sm:text-xl font-extrabold text-gray-900 uppercase mb-1">GỬI YÊU CẦU BÁO GIÁ</h2>
            <p class="text-xs text-gray-500 mb-4">Để lại thông tin dòng xe, kỹ thuật viên Timo Auto sẽ gửi bảng giá chi tiết &amp; ưu đãi lắp đặt sau 5 phút.</p>

            <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-3">
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên khách hàng *</label>
                <input type="text" id="quote-name" required placeholder="Nhập họ tên của bạn..." class="w-full text-xs sm:text-sm border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:border-red-600" />
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                  <input type="tel" id="quote-phone" required placeholder="VD: 0905xxxxxx" class="w-full text-xs sm:text-sm border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:border-red-600" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe *</label>
                  <input type="text" id="quote-car" required placeholder="VD: Mazda CX-5 2023" class="w-full text-xs sm:text-sm border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:border-red-600" />
                </div>
              </div>

              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1">Danh mục quan tâm</label>
                <select id="quote-category" class="w-full text-xs sm:text-sm border border-gray-300 rounded-lg px-3 py-2 bg-white focus:outline-none focus:border-red-600">
                  <option value="Màn hình & Âm thanh">Màn hình Android &amp; Độ âm thanh</option>
                  <option value="Camera & Thiết bị an toàn">Camera hành trình, Camera 360 &amp; Cảm biến</option>
                  <option value="Nội thất & Tiện nghi trong xe">Bọc ghế da Nappa, Thảm sàn, Trần sao, Cửa hít</option>
                  <option value="Độ đèn & Ngoại thất">Độ đèn Bi Laser, LED nội thất &amp; Phim cách nhiệt 3M</option>
                  <option value="Dịch vụ lắp đặt & Độ xe">Dịch vụ chăm sóc Detailing &amp; Độ xe trọn gói</option>
                </select>
              </div>

              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                <textarea id="quote-note" rows="2" placeholder="Nhập sản phẩm hoặc gói độ xe bạn cần tư vấn..." class="w-full text-xs sm:text-sm border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:border-red-600"></textarea>
              </div>

              <button type="submit" class="w-full bg-red-600 hover:bg-red-700 text-white text-xs sm:text-sm font-bold uppercase py-2.5 px-4 rounded-lg shadow transition">
                Gửi Yêu Cầu Báo Giá Ngay
              </button>
            </form>

            <!-- Hộp thông báo phản hồi form (thay thế alert) -->
            <div id="quote-feedback" class="hidden mt-3 p-3 rounded-lg bg-green-50 border border-green-200 text-xs text-green-800 leading-relaxed"></div>
          </div>

          <div class="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between text-xs text-gray-600">
            <span>Hotline hỗ trợ trực tiếp:</span>
            <a href="tel:0768548789" class="font-extrabold text-red-600 text-sm">0768.548.789</a>
          </div>
        </div>

        <!-- Cột 2 (3/12): Fanpage Timo Auto ngoài trang chủ -->
        <div class="lg:col-span-3 bg-white rounded-xl border border-gray-200 p-4 shadow-xs flex flex-col justify-between">
          <div>
            <h3 class="text-sm font-extrabold text-gray-900 uppercase mb-2 flex items-center gap-1.5">
              <span class="w-1.5 h-4 bg-blue-600 rounded-full inline-block"></span>
              <span>FANPAGE TIMO AUTO</span>
            </h3>
            <p class="text-[11px] text-gray-500 mb-3">Theo dõi hình ảnh xe thi công mới nhất mỗi ngày trên Facebook</p>

            <!-- Card hiển thị Fanpage trực quan + iframe nhúng -->
            <div class="rounded-lg overflow-hidden border border-gray-200 bg-gray-50">
              <div class="relative h-32 w-full">
                <img src="https://lh3.googleusercontent.com/d/1GdCCXN8hg6jArd4wOYsBoyRDc8RKX1m-" data-drive-id="1GdCCXN8hg6jArd4wOYsBoyRDc8RKX1m-" onerror="handleDriveError(this)" alt="Timo Auto Fanpage Cover" class="w-full h-full object-cover" />
                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent p-3 flex items-end gap-2.5">
                  <div class="w-11 h-11 rounded-lg bg-white p-1 shrink-0 shadow">
                    <img src="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" data-drive-id="1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" onerror="handleDriveError(this)" alt="Timo Auto Avatar" class="w-full h-full object-contain" />
                  </div>
                  <div class="text-white min-w-0">
                    <p class="text-xs font-bold truncate">TIMO Auto Detailing Da Nang</p>
                    <p class="text-[10px] text-gray-200">Chăm sóc &amp; Độ xe Đà Nẵng</p>
                  </div>
                </div>
              </div>
              <div class="p-3 space-y-2.5">
                <p class="text-[11px] text-gray-600 leading-relaxed">
                  Chuyên nâng cấp màn hình Android, âm thanh, camera 360, độ đèn, bọc ghế da &amp; chăm sóc xe Detailing tại Nguyễn Phước Lan, Cẩm Lệ, Đà Nẵng.
                </p>
                <a
                  href="https://www.facebook.com/profile.php?id=100070545172623"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 bg-[#1877F2] hover:bg-[#166FE5] text-white text-xs font-bold py-2 px-3 rounded-lg transition"
                >
                  <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
                  <span>Thích &amp; Theo Dõi Fanpage</span>
                </a>
              </div>
            </div>
          </div>

          <div class="mt-3 pt-2.5 border-t border-gray-100 text-[11px] text-gray-500 flex items-center justify-between">
            <span>Nhắn tin tư vấn trực tiếp:</span>
            <a href="https://www.facebook.com/profile.php?id=100070545172623" target="_blank" rel="noopener noreferrer" class="text-blue-600 font-bold hover:underline">Mở Facebook →</a>
          </div>
        </div>

        <!-- Cột 3 (4/12): Google Map ngoài trang chủ -->
        <div class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-4 shadow-xs flex flex-col justify-between">
          <div>
            <h3 class="text-sm font-extrabold text-gray-900 uppercase mb-1 flex items-center gap-1.5">
              <span class="w-1.5 h-4 bg-red-600 rounded-full inline-block"></span>
              <span>BẢN ĐỒ ĐƯỜNG ĐI TIMO AUTO</span>
            </h3>
            <p class="text-[11px] text-gray-600 mb-2.5">📍 Lô 01 Block B2.21 đường Nguyễn Phước Lan, Cẩm Lệ, TP Đà Nẵng</p>
          </div>

          <div class="w-full h-64 lg:h-full min-h-[240px] rounded-lg overflow-hidden border border-gray-200">
            <iframe
              title="Bản đồ Timo Auto - Lô 01 Block B2.21 đường Nguyễn Phước Lan, Cẩm Lệ, TP Đà Nẵng"
              src="https://maps.google.com/maps?q=L%C3%B4%2001%20Block%20B2.21%20%C4%91%C6%B0%E1%BB%9Dng%20Nguy%E1%BB%85n%20Ph%C6%B0%E1%BB%9Bc%20Lan,%20C%E1%BA%A9m%20L%E1%BB%87,%20TP%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== SECTION 9: FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-[#111827] text-gray-300 pt-8 pb-20 sm:pb-10 border-t border-gray-800">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-gray-800 text-xs">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-2.5">
          <div class="inline-block bg-white px-2.5 py-1 rounded">
            <img src="https://lh3.googleusercontent.com/d/1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" data-drive-id="1dtMqq0QpX_OOTSohDjVzZtLX6EuZFPx3" onerror="handleDriveError(this)" alt="Timo Auto" class="h-8 w-auto object-contain" />
          </div>
          <p class="font-bold text-white text-sm">TIMO AUTO - TIMOAUTO.COM</p>
          <p class="text-gray-400 leading-relaxed">
            Trung tâm nâng cấp phụ kiện công nghệ, màn hình Android, âm thanh, ánh sáng, nội thất &amp; chăm sóc xe chuyên nghiệp tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Danh mục sản phẩm -->
        <div>
          <h4 class="font-bold text-white uppercase text-xs mb-3 tracking-wider">DANH MỤC SẢN PHẨM</h4>
          <ul class="space-y-2 text-gray-400">
            <li><a href="#san-pham" onclick="filterByCategory('man-hinh-am-thanh')" class="hover:text-white transition">Màn hình &amp; Âm thanh ô tô</a></li>
            <li><a href="#san-pham" onclick="filterByCategory('camera-an-toan')" class="hover:text-white transition">Camera &amp; Thiết bị an toàn</a></li>
            <li><a href="#san-pham" onclick="filterByCategory('noi-that-tien-nghi')" class="hover:text-white transition">Nội thất &amp; Tiện nghi trong xe</a></li>
            <li><a href="#san-pham" onclick="filterByCategory('do-den-ngoai-that')" class="hover:text-white transition">Độ đèn &amp; Ngoại thất</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition">Dịch vụ lắp đặt &amp; Độ xe</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="font-bold text-white uppercase text-xs mb-3 tracking-wider">CHÍNH SÁCH &amp; HỖ TRỢ</h4>
          <ul class="space-y-2 text-gray-400">
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu Timo Auto Đà Nẵng</a></li>
            <li><a href="#bao-gia-nhanh" class="hover:text-white transition">Tư vấn &amp; Báo giá lắp đặt</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Kinh nghiệm độ xe</a></li>
            <li><a href="https://www.facebook.com/profile.php?id=100070545172623" target="_blank" rel="noopener noreferrer" class="hover:text-white transition">Fanpage chính thức Timo Auto</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div class="space-y-2">
          <h4 class="font-bold text-white uppercase text-xs mb-3 tracking-wider">THÔNG TIN LIÊN HỆ</h4>
          <p class="leading-relaxed"><strong class="text-white">Địa chỉ:</strong> Lô 01 Block B2.21 đường Nguyễn Phước Lan, Cẩm Lệ, TP Đà Nẵng</p>
          <p><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0768548789" class="text-amber-400 font-bold hover:underline">0768.548.789</a></p>
          <p><strong class="text-white">Website:</strong> <span class="text-gray-200">timoauto.com</span></p>
          <p><strong class="text-white">Giờ làm việc:</strong> 07:30 – 18:00 (Tất cả các ngày trong tuần)</p>
        </div>
      </div>

      <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-500">
        <p>© 2026 Timo Auto (timoauto.com) - Lô 01 Block B2.21 Nguyễn Phước Lan, Cẩm Lệ, Đà Nẵng.</p>
        <p>Thiết kế chuẩn giao diện Flatsome UX Builder.</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
  <div aria-label="Liên hệ nhanh" class="fixed right-3 sm:right-5 bottom-4 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0768548789"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo Timo Auto"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white pl-3 pr-2.5 py-2 rounded-full shadow-lg border border-white/20 transition transform hover:scale-105"
    >
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
      <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-black text-[11px] flex items-center justify-center shrink-0">Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/profile.php?id=100070545172623"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Timo Auto"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white pl-3 pr-2.5 py-2 rounded-full shadow-lg border border-white/20 transition transform hover:scale-105"
    >
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
      <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
      </span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0768548789"
      aria-label="Gọi Hotline 0768.548.789"
      class="relative pulse-ring flex items-center gap-2 bg-red-600 hover:bg-red-700 text-white pl-3.5 pr-2.5 py-2 rounded-full shadow-xl border border-white/25 transition transform hover:scale-105"
    >
      <span class="text-xs font-extrabold whitespace-nowrap">0768.548.789</span>
      <span class="w-7 h-7 rounded-full bg-white text-red-600 flex items-center justify-center shrink-0">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" /></svg>
      </span>
    </a>
  </div>

  <!-- ==================== DRAWER GIỎ HÀNG (FLATSOME CART) ==================== -->
  <div id="cart-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleCartDrawer(false)" class="fixed inset-0 bg-black/60 backdrop-blur-xs"></div>
    <div class="fixed right-0 top-0 bottom-0 w-full max-w-md bg-white shadow-2xl flex flex-col">
      <div class="bg-[#111827] text-white p-4 flex items-center justify-between">
        <h3 class="text-sm font-extrabold uppercase tracking-wide">GIỎ HÀNG CỦA BẠN</h3>
        <button type="button" onclick="toggleCartDrawer(false)" class="text-gray-300 hover:text-white p-1">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
        </button>
      </div>

      <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
        <!-- Items render via JS -->
      </div>

      <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
        <div class="flex items-center justify-between text-sm">
          <span class="font-semibold text-gray-700">Tạm tính:</span>
          <span id="cart-total-price" class="font-extrabold text-red-600 text-base">0₫</span>
        </div>
        <button type="button" onclick="checkoutFromCart()" class="w-full bg-red-600 hover:bg-red-700 text-white text-xs sm:text-sm font-bold uppercase py-2.5 px-4 rounded-lg shadow transition">
          Đặt Lịch Lắp Đặt / Nhận Báo Giá
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL CHI TIẾT SẢN PHẨM (QUICK VIEW FLATSOME) ==================== -->
  <div id="product-modal" class="fixed inset-0 z-50 hidden flex items-center justify-center p-3 sm:p-4">
    <div onclick="closeProductModal()" class="fixed inset-0 bg-black/65 backdrop-blur-xs"></div>
    <div class="relative bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-gray-200 p-4 sm:p-6 z-10">
      <button type="button" onclick="closeProductModal()" class="absolute top-3 right-3 bg-gray-100 hover:bg-red-600 hover:text-white text-gray-700 w-8 h-8 rounded-full flex items-center justify-center transition">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
      </button>
      <div id="product-modal-body"></div>
    </div>
  </div>

  <!-- ==================== MODAL LIGHTBOX XEM ẢNH THỰC TẾ / BÀI VIẾT ==================== -->
  <div id="lightbox-modal" class="fixed inset-0 z-50 hidden flex items-center justify-center p-3 sm:p-6">
    <div onclick="closeLightbox()" class="fixed inset-0 bg-black/80 backdrop-blur-xs"></div>
    <div class="relative max-w-3xl w-full bg-white rounded-xl overflow-hidden shadow-2xl z-10">
      <button type="button" onclick="closeLightbox()" class="absolute top-3 right-3 bg-black/60 hover:bg-red-600 text-white w-8 h-8 rounded-full flex items-center justify-center transition z-20">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
      </button>
      <div id="lightbox-body"></div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    // 1. Hàm chuyển đổi Google Drive ID sang URL ảnh trực tiếp + fallback nhiều lớp
    function driveUrl(id) {
      return `https://lh3.googleusercontent.com/d/${id}`;
    }

    function handleDriveError(img) {
      const id = img.getAttribute('data-drive-id');
      const step = parseInt(img.getAttribute('data-fallback-step') || '0', 10);
      if (id && step === 0) {
        img.setAttribute('data-fallback-step', '1');
        img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
      } else {
        img.onerror = null;
        img.src = 'https://placehold.co/600x600/1E293B/FFFFFF?text=TIMO+AUTO';
      }
    }

    // 2. Dữ liệu 23 sản phẩm chính hãng theo đúng danh mục & ảnh Google Drive của Timo Auto
    const PRODUCTS = [
      // --- Màn hình & Âm thanh ---
      {
        id: 1,
        name: 'Màn Hình Z100 Zestech',
        category: 'man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subcategory: 'Màn hình Android ô tô',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        realPhotoId: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F',
        oldPrice: 8400000,
        price: 7400000,
        warranty: '24 tháng điện tử',
        specs: 'Màn hình QLED 9/10 inch, điều khiển giọng nói Kiki, tặng Vietmap Live & Camera hành trình.'
      },
      {
        id: 2,
        name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
        category: 'man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subcategory: 'Màn hình Android ô tô',
        driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
        realPhotoId: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG',
        oldPrice: 3600000,
        price: 2990000,
        warranty: '18 tháng chính hãng',
        specs: 'Tấm nền QLED sắc nét, kết nối Apple CarPlay/Android Auto không dây, chạy đa nhiệm mượt mà.'
      },
      {
        id: 3,
        name: 'Màn hình ô tô thông minh Gotech G3',
        category: 'man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subcategory: 'Màn hình Android ô tô',
        driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
        realPhotoId: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8',
        oldPrice: 6500000,
        price: 5500000,
        warranty: '24 tháng 1 đổi 1',
        specs: 'Trợ lý ảo Gotech Assistant nghe hiểu giọng nói 3 miền, định vị GPS theo dõi xe từ xa.'
      },
      {
        id: 4,
        name: 'Màn Hình Teyes CC4 Pro',
        category: 'man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subcategory: 'Màn hình Android ô tô',
        driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
        realPhotoId: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3',
        oldPrice: 25990000,
        price: 23990000,
        warranty: '24 tháng chính hãng',
        specs: 'Siêu phẩm màn hình 2K QLED, âm thanh DSP kép chuẩn Hi-Res, hiệu năng đỉnh cao.'
      },
      {
        id: 5,
        name: 'Android Box Texpad TP650 Plus',
        category: 'man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subcategory: 'Android Box ô tô',
        driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
        realPhotoId: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F',
        oldPrice: 6200000,
        price: 5200000,
        warranty: '24 tháng chính hãng',
        specs: 'Biến màn hình zin thành màn hình Android chỉ qua 1 cổng cắm USB/Type-C, giữ nguyên bản 100%.'
      },
      {
        id: 6,
        name: 'Loa Sub ô tô Audison APBX 10DS',
        category: 'man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subcategory: 'Độ loa & Âm thanh',
        driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
        realPhotoId: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ',
        oldPrice: 10000000,
        price: 8500000,
        warranty: '24 tháng chính hãng',
        specs: 'Loa Sub hơi thương hiệu Audison (Ý) 10 inch, dải trầm sâu uy lực, thiết kế thùng siêu gọn.'
      },
      {
        id: 7,
        name: 'Loa cánh Rainbow SL C6.2',
        category: 'man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subcategory: 'Độ loa & Âm thanh',
        driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
        realPhotoId: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv',
        oldPrice: 8200000,
        price: 6990000,
        warranty: '24 tháng chính hãng',
        specs: 'Loa phân tần 2 đường tiếng cao cấp từ Đức, tái tạo giọng hát trung thực, chi tiết.'
      },

      // --- Camera & Thiết bị an toàn ---
      {
        id: 8,
        name: 'Camera hành trình Vietmap S720',
        category: 'camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subcategory: 'Camera hành trình',
        driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
        realPhotoId: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx',
        oldPrice: 3890000,
        price: 3490000,
        warranty: '12 tháng chính hãng',
        specs: 'Ghi hình 4K siêu nét ngày đêm, cảnh báo biển báo giao thông & tốc độ bằng giọng nói.'
      },
      {
        id: 9,
        name: 'Camera hành trình 70mai A800SE SpeedEye',
        category: 'camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subcategory: 'Camera hành trình',
        driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
        realPhotoId: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-',
        oldPrice: 3500000,
        price: 2690000,
        warranty: '12 tháng chính hãng',
        specs: 'Cảm biến Sony Starvis ghi hình 4K Ultra HD, tích hợp GPS & hỗ trợ lái xe an toàn ADAS.'
      },
      {
        id: 10,
        name: 'Camera 360 ô tô TexPad Zone 4 Plus',
        category: 'camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subcategory: 'Camera 360 độ ô tô',
        driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        realPhotoId: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm',
        oldPrice: 11500000,
        price: 9800000,
        warranty: '24 tháng chính hãng',
        specs: '4 mắt camera Sony AHD góc rộng xóa tan điểm mù, tự động bật góc đánh lái khi xi-nhan.'
      },
      {
        id: 11,
        name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
        category: 'camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subcategory: 'Cảm biến áp suất lốp',
        driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
        realPhotoId: '152EvEMm724f4NKb5hm0b65odkey_FCYX',
        oldPrice: 3000000,
        price: 2700000,
        warranty: '36 tháng chính hãng',
        specs: 'Chip cảm biến Infineon của Đức, 4 van gắn trong bền bỉ, cảnh báo rò rỉ hơi tức thì.'
      },
      {
        id: 12,
        name: 'Cảm biến lùi TexPad Zone 3 Sensor',
        category: 'camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subcategory: 'Cảm biến va chạm',
        driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
        realPhotoId: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx',
        oldPrice: 1800000,
        price: 1450000,
        warranty: '24 tháng chính hãng',
        specs: 'Mắt cảm biến zin thẩm mỹ theo màu sơn xe, đo khoảng cách vật cản chuẩn xác.'
      },

      // --- Nội thất & Tiện nghi trong xe ---
      {
        id: 13,
        name: 'Bọc Ghế Da Ô Tô Nappa',
        category: 'noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subcategory: 'Bọc ghế da ô tô',
        driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        realPhotoId: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8',
        oldPrice: 11500000,
        price: 9500000,
        warranty: '5 năm không bong tróc',
        specs: 'Chất liệu da Nappa siêu mềm mịn, thoáng khí, may đo chuẩn phom từng dòng xe.'
      },
      {
        id: 14,
        name: 'Bọc ghế da công nghiệp cho ô tô',
        category: 'noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subcategory: 'Bọc ghế da ô tô',
        driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
        realPhotoId: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3',
        oldPrice: 6500000,
        price: 5400000,
        warranty: '3 năm chính hãng',
        specs: 'Da công nghiệp cao cấp chống thấm nước, dễ vệ sinh, đa dạng phối màu thể thao.'
      },
      {
        id: 15,
        name: 'Thảm Lót Sàn ô tô Kata',
        category: 'noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subcategory: 'Thảm lót sàn',
        driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
        realPhotoId: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ',
        oldPrice: 2390000,
        price: 1990000,
        warranty: '18 tháng chính hãng',
        specs: 'Nhựa PVC nguyên sinh không mùi, chống trơn trượt tuyệt đối, độ bền trên 10 năm.'
      },
      {
        id: 16,
        name: 'Thảm lót sàn ô tô Kardo',
        category: 'noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subcategory: 'Thảm lót sàn',
        driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
        realPhotoId: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv',
        oldPrice: 2450000,
        price: 2090000,
        warranty: '24 tháng chính hãng',
        specs: 'Thảm đúc khuôn 3D vật liệu TPV cao cấp, viền cao chống tràn nước và bụi bẩn.'
      },
      {
        id: 17,
        name: 'Led trần sao rơi (360 bóng)',
        category: 'noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subcategory: 'Độ trần sao',
        driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
        realPhotoId: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm',
        oldPrice: 6500000,
        price: 5500000,
        warranty: '24 tháng chính hãng',
        specs: '360 sợi quang học tạo hiệu ứng bầu trời sao băng lung linh, điều khiển đổi màu qua App.'
      },
      {
        id: 18,
        name: 'Cửa hít ô tô tự động Master Door',
        category: 'noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subcategory: 'Cửa hít tự động',
        driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
        realPhotoId: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-',
        oldPrice: 12500000,
        price: 10800000,
        warranty: '36 tháng chính hãng',
        specs: 'Đóng cửa êm ái nhẹ nhàng chuẩn xe sang, cảm biến chống kẹt tay an toàn tuyệt đối.'
      },
      {
        id: 19,
        name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
        category: 'noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subcategory: 'Đề nổ từ xa Smartkey',
        driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
        realPhotoId: '152EvEMm724f4NKb5hm0b65odkey_FCYX',
        oldPrice: 4800000,
        price: 3950000,
        warranty: '24 tháng chính hãng',
        specs: 'Đề nổ từ xa làm mát khoang xe trước khi lên, tự động lock/unlock khi lại gần.'
      },

      // --- Độ đèn & Ngoại thất ---
      {
        id: 20,
        name: 'Đèn bi Laser Mini Xlight F+ Ultra',
        category: 'do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subcategory: 'Độ đèn tăng sáng',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        realPhotoId: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG',
        oldPrice: 10500000,
        price: 9450000,
        warranty: '24 tháng chính hãng',
        specs: 'Thiết kế nhỏ gọn 1.8 inch lắp chuẩn chóa hẹp, nhân Laser chiếu xa vượt trội 800m.'
      },
      {
        id: 21,
        name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
        category: 'do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subcategory: 'Đèn LED nội thất',
        driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
        realPhotoId: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F',
        oldPrice: 3800000,
        price: 3200000,
        warranty: '18 tháng chính hãng',
        specs: 'Thanh LED siêu mỏng giấu khe tinh tế, 64 màu chạy đuổi theo nhịp điệu âm nhạc.'
      },
      {
        id: 22,
        name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
        category: 'do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subcategory: 'Dán phim cách nhiệt',
        driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        realPhotoId: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8',
        oldPrice: 2800000,
        price: 2350000,
        warranty: '10 năm điện tử 3M',
        specs: 'Dòng phim quang học 200 lớp Crystalline chính hãng 3M Mỹ, cản 97% tia hồng ngoại.'
      },
      {
        id: 23,
        name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
        category: 'do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subcategory: 'Phụ kiện trang trí',
        driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
        realPhotoId: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3',
        oldPrice: 550000,
        price: 420000,
        warranty: '12 tháng keo 3M',
        specs: 'Nhựa ABS đúc chuẩn phom cửa xe, viền chỉ Inox sang trọng, keo 3M siêu bám.'
      }
    ];

    // 3. Dữ liệu 10 ảnh thi công thực tế tại Timo Auto
    const REAL_GALLERY = [
      { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', caption: 'Lắp đặt màn hình Android & LED nội thất thực tế tại Timo Auto' },
      { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', caption: 'Nâng cấp hệ thống giải trí & ánh sáng chuẩn giắc zin' },
      { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', caption: 'Hoàn thiện nội thất & phim cách nhiệt 3M tại xưởng Đà Nẵng' },
      { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', caption: 'Thi công phụ kiện chính hãng cho khách hàng tại Nguyễn Phước Lan' },
      { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', caption: 'Nâng cấp âm thanh Sub & lót sàn chuẩn phom từng dòng xe' },
      { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', caption: 'Kiểm tra kỹ thuật hệ thống âm thanh & phụ kiện trước bàn giao' },
      { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', caption: 'Lắp đặt Camera hành trình & cảm biến an toàn gọn đẹp' },
      { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', caption: 'Thi công cửa hít & camera hỗ trợ lái xe an toàn' },
      { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', caption: 'Căn chỉnh Camera 360 độ & trần sao rơi sắc nét' },
      { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', caption: 'Bàn giao xe hoàn thiện cho khách hàng tại Timo Auto Đà Nẵng' }
    ];

    // 4. Dữ liệu danh mục bài viết trang chủ (Tin tức)
    const BLOG_POSTS = [
      {
        title: 'Kinh nghiệm chọn màn hình Android ô tô Zestech, Teyes, OledPro phù hợp từng dòng xe',
        date: '10/12/2026',
        category: 'Tư vấn màn hình',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        excerpt: 'So sánh chi tiết cấu hình RAM/ROM, độ phân giải QLED/2K và tính năng cảnh báo tốc độ Vietmap Live giúp chủ xe dễ dàng lựa chọn.',
        content: 'Khi nâng cấp màn hình Android cho ô tô, chủ xe nên ưu tiên các thương hiệu có bảo hành điện tử rõ ràng như Zestech, Teyes, OledPro hoặc Gotech. Tại Timo Auto Đà Nẵng, toàn bộ màn hình đều sử dụng mặt dưỡng và dây giắc cắm zin 100% theo từng đời xe, không ảnh hưởng hệ thống điện hay bảo hành hãng.'
      },
      {
        title: 'Có nên độ đèn Bi Laser Mini Xlight F+ Ultra cho xe chóa đèn hẹp?',
        date: '05/12/2026',
        category: 'Độ đèn tăng sáng',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        excerpt: 'Giải pháp tăng sáng gấp 4 lần đèn nguyên bản mà không cần cắt chóa đèn, đường cắt ánh sáng sắc nét không gây chói xe đối diện.',
        content: 'Bi Laser Mini X-Light F+ Ultra với kích thước 1.8 inch là lựa chọn lý tưởng cho các dòng xe có chóa đèn hẹp như Kia Seltos, Honda CR-V, Hyundai Tucson... Kỹ thuật viên tại Timo Auto sử dụng máy căn chỉnh laser chuyên dụng đảm bảo gom sáng chuẩn và an toàn khi lưu thông ban đêm.'
      },
      {
        title: 'Bảng giá dán phim cách nhiệt 3M Crystalline chính hãng mới nhất tại Đà Nẵng',
        date: '28/11/2026',
        category: 'Phim cách nhiệt',
        driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        excerpt: 'Phân biệt phim 3M Crystalline quang học 200 lớp thật - giả và thông số cách nhiệt lý tưởng cho kính lái, kính sườn.',
        content: 'Thời tiết nắng nóng miền Trung khiến việc dán phim cách nhiệt chất lượng trở nên bắt buộc. Phim 3M Crystalline CR20 & CR60 loại bỏ tới 97% tia hồng ngoại và 99.9% tia UV, đồng thời kích hoạt bảo hành điện tử chính hãng 10 năm ngay tại Timo Auto.'
      },
      {
        title: 'Nâng cấp bọc ghế da Nappa & thảm lót sàn Kata: Giữ khoang xe luôn sang trọng, sạch mùi',
        date: '20/11/2026',
        category: 'Nội thất ô tô',
        driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        excerpt: 'Lý do da Nappa và thảm sàn Kata nguyên sinh được nhiều chủ xe tại Đà Nẵng lựa chọn để nâng tầm trải nghiệm lái mỗi ngày.',
        content: 'Ghế da Nappa mang lại cảm giác ngồi êm ái, thoáng lưng trên những hành trình dài, kết hợp cùng thảm lót sàn Kata không mùi, chống thấm nước giúp việc vệ sinh xe trở nên nhanh chóng và giữ nội thất luôn như mới.'
      }
    ];

    // 5. State quản lý lọc, tìm kiếm, giỏ hàng & slider
    let currentCategory = 'all';
    let currentSubcategory = '';
    let currentSearch = '';
    let currentSlide = 0;
    let slideInterval = null;
    let cart = [];

    function formatVND(num) {
      return num.toLocaleString('vi-VN') + '₫';
    }

    // 6. Render danh sách sản phẩm chuẩn Flatsome (% giảm giá góc trái bên trên, chữ nhỏ gọn)
    function renderProducts(list) {
      const grid = document.getElementById('product-grid');
      const emptyState = document.getElementById('empty-search-state');

      if (!list.length) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }
      emptyState.classList.add('hidden');

      grid.innerHTML = list.map((p) => {
        const discountPct = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
        return `
          <article class="product-card bg-white rounded-xl border border-gray-200 overflow-hidden flex flex-col justify-between">
            <div>
              <!-- Khung ảnh vuông 1:1 chuẩn Flatsome + % giảm giá ở góc trái bên trên -->
              <div onclick="openProductModal(${p.id})" class="relative aspect-square bg-gray-50 overflow-hidden cursor-pointer border-b border-gray-100">
                ${discountPct > 0 ? `
                  <span class="absolute top-2 left-2 z-10 bg-red-600 text-white text-[11px] font-bold px-2 py-0.5 rounded-sm shadow-xs">
                    -${discountPct}%
                  </span>
                ` : ''}
                <img
                  src="${driveUrl(p.driveId)}"
                  data-drive-id="${p.driveId}"
                  onerror="handleDriveError(this)"
                  alt="${p.name}"
                  loading="lazy"
                  class="w-full h-full object-contain p-2 sm:p-3"
                />
              </div>

              <!-- Nội dung chữ nhỏ chuẩn theme Flatsome, không tràn hay thiếu chữ -->
              <div class="p-2.5 sm:p-3.5">
                <p class="text-[10px] sm:text-[11px] text-gray-400 uppercase tracking-wide truncate mb-0.5">${p.subcategory}</p>
                <h3 onclick="openProductModal(${p.id})" class="text-[12.5px] sm:text-[13.5px] font-medium text-gray-800 hover:text-red-600 leading-snug cursor-pointer min-h-[2.4rem] sm:min-h-[2.5rem] break-words">
                  ${p.name}
                </h3>

                <!-- Giá gốc gạch ngang & giá khuyến mãi chuẩn Flatsome -->
                <div class="mt-2 flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                  <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                  <span class="text-[13px] sm:text-[15px] font-bold text-red-600">${formatVND(p.price)}</span>
                </div>
              </div>
            </div>

            <!-- Nút hành động gọn đẹp -->
            <div class="px-2.5 pb-2.5 sm:px-3.5 sm:pb-3.5 pt-0 flex items-center gap-1.5">
              <button
                type="button"
                onclick="addToCart(${p.id})"
                class="flex-1 bg-red-600 hover:bg-red-700 text-white text-[11px] sm:text-xs font-bold py-1.5 sm:py-2 px-2 rounded-lg transition text-center whitespace-nowrap"
              >
                Thêm vào giỏ
              </button>
              <button
                type="button"
                onclick="openProductModal(${p.id})"
                aria-label="Xem nhanh ${p.name}"
                class="bg-gray-100 hover:bg-gray-200 text-gray-700 p-1.5 sm:p-2 rounded-lg transition shrink-0"
                title="Xem chi tiết"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" /><path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" /></svg>
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    // 7. Lọc & Sắp xếp sản phẩm
    function applyFilters() {
      const sortVal = document.getElementById('sort-select').value;
      let filtered = [...PRODUCTS];

      if (currentCategory !== 'all') {
        filtered = filtered.filter((p) => p.category === currentCategory);
      }
      if (currentSubcategory) {
        filtered = filtered.filter((p) => p.subcategory === currentSubcategory);
      }
      if (currentSearch.trim() !== '') {
        const kw = currentSearch.trim().toLowerCase();
        filtered = filtered.filter(
          (p) =>
            p.name.toLowerCase().includes(kw) ||
            p.subcategory.toLowerCase().includes(kw) ||
            p.categoryName.toLowerCase().includes(kw)
        );
      }

      if (sortVal === 'price-asc') {
        filtered.sort((a, b) => a.price - b.price);
      } else if (sortVal === 'price-desc') {
        filtered.sort((a, b) => b.price - a.price);
      } else if (sortVal === 'discount') {
        filtered.sort(
          (a, b) =>
            (b.oldPrice - b.price) / b.oldPrice - (a.oldPrice - a.price) / a.oldPrice
        );
      }

      renderProducts(filtered);
      updateFilterUI();
    }

    function updateFilterUI() {
      document.querySelectorAll('.cat-tab-btn').forEach((btn) => {
        const cat = btn.getAttribute('data-cat-btn');
        if (cat === currentCategory && !currentSubcategory) {
          btn.className = 'cat-tab-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-red-600 text-white transition';
        } else {
          btn.className = 'cat-tab-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-gray-100 text-gray-700 hover:bg-red-50 hover:text-red-600 transition';
        }
      });

      const bar = document.getElementById('active-filter-bar');
      const label = document.getElementById('active-filter-label');
      if (currentSubcategory || currentSearch.trim() !== '') {
        bar.classList.remove('hidden');
        const parts = [];
        if (currentSubcategory) parts.push(currentSubcategory);
        if (currentSearch.trim()) parts.push(`Từ khóa "${currentSearch.trim()}"`);
        label.textContent = parts.join(' • ');
      } else {
        bar.classList.add('hidden');
      }
    }

    function filterByCategory(cat) {
      currentCategory = cat;
      currentSubcategory = '';
      applyFilters();
      const sec = document.getElementById('san-pham');
      if (sec) sec.scrollIntoView({ behavior: 'smooth' });
    }

    function filterBySubcategory(sub) {
      currentCategory = 'all';
      currentSubcategory = sub;
      applyFilters();
      const sec = document.getElementById('san-pham');
      if (sec) sec.scrollIntoView({ behavior: 'smooth' });
    }

    function handleLiveSearch(val) {
      currentSearch = val;
      applyFilters();
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      applyFilters();
      document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
    }

    function resetFilter() {
      currentCategory = 'all';
      currentSubcategory = '';
      currentSearch = '';
      document.getElementById('search-input').value = '';
      document.getElementById('sort-select').value = 'default';
      applyFilters();
    }

    // 8. Hero Banner Slider tự trượt mỗi 3 giây
    function showSlide(index) {
      const slides = document.querySelectorAll('.hero-slide');
      const total = slides.length;
      currentSlide = (index + total) % total;

      slides.forEach((slide, idx) => {
        const dot = document.getElementById(`dot-${idx}`);
        if (idx === currentSlide) {
          slide.classList.remove('opacity-0', 'pointer-events-none', 'z-0');
          slide.classList.add('opacity-100', 'z-10');
          if (dot) dot.className = 'w-6 sm:w-8 h-1.5 sm:h-2 rounded-full bg-red-600 transition-all';
        } else {
          slide.classList.remove('opacity-100', 'z-10');
          slide.classList.add('opacity-0', 'pointer-events-none', 'z-0');
          if (dot) dot.className = 'w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/60 hover:bg-white transition-all';
        }
      });
    }

    function nextSlide() {
      showSlide(currentSlide + 1);
      restartSlideTimer();
    }

    function prevSlide() {
      showSlide(currentSlide - 1);
      restartSlideTimer();
    }

    function goToSlide(idx) {
      showSlide(idx);
      restartSlideTimer();
    }

    function restartSlideTimer() {
      if (slideInterval) clearInterval(slideInterval);
      slideInterval = setInterval(() => {
        showSlide(currentSlide + 1);
      }, 3000);
    }

    // 9. Render 10 ảnh thi công thực tế & 4 bài viết trang chủ
    function renderGalleryAndBlogs() {
      const galleryGrid = document.getElementById('real-gallery-grid');
      galleryGrid.innerHTML = REAL_GALLERY.map(
        (item) => `
          <div onclick="openLightbox('${item.id}', '${item.caption}')" class="group relative aspect-square rounded-lg overflow-hidden border border-gray-200 bg-gray-100 cursor-pointer">
            <img
              src="${driveUrl(item.id)}"
              data-drive-id="${item.id}"
              onerror="handleDriveError(this)"
              alt="${item.caption}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
            />
            <div class="absolute inset-0 bg-black/0 group-hover:bg-black/35 transition flex items-end p-2">
              <span class="opacity-0 group-hover:opacity-100 text-[10px] text-white font-medium leading-tight transition">
                ${item.caption}
              </span>
            </div>
          </div>
        `
      ).join('');

      const blogGrid = document.getElementById('blog-grid');
      blogGrid.innerHTML = BLOG_POSTS.map(
        (post, idx) => `
          <article onclick="openBlogModal(${idx})" class="bg-gray-50 hover:bg-white rounded-xl border border-gray-200 overflow-hidden shadow-xs hover:shadow-md transition cursor-pointer flex flex-col justify-between">
            <div>
              <div class="relative aspect-video bg-gray-200 overflow-hidden">
                <img
                  src="${driveUrl(post.driveId)}"
                  data-drive-id="${post.driveId}"
                  onerror="handleDriveError(this)"
                  alt="${post.title}"
                  loading="lazy"
                  class="w-full h-full object-cover hover:scale-105 transition duration-300"
                />
                <span class="absolute top-2 left-2 bg-[#111827]/85 text-white text-[10px] font-bold px-2 py-0.5 rounded">
                  ${post.date}
                </span>
              </div>
              <div class="p-3.5">
                <span class="text-[10px] font-bold uppercase text-red-600">${post.category}</span>
                <h3 class="text-xs sm:text-sm font-bold text-gray-900 leading-snug mt-1 mb-1.5 line-clamp-2 hover:text-red-600">
                  ${post.title}
                </h3>
                <p class="text-xs text-gray-600 leading-relaxed line-clamp-3">${post.excerpt}</p>
              </div>
            </div>
            <div class="px-3.5 pb-3.5 pt-0">
              <span class="text-[11px] font-bold text-red-600 hover:underline">Đọc chi tiết →</span>
            </div>
          </article>
        `
      ).join('');
    }

    // 10. Quick View Modal sản phẩm (kèm ảnh thực tế thi công)
    function openProductModal(productId) {
      const p = PRODUCTS.find((item) => item.id === productId);
      if (!p) return;
      const discountPct = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);

      const modalBody = document.getElementById('product-modal-body');
      modalBody.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-6 items-start">
          <div class="space-y-2.5">
            <div class="relative aspect-square bg-gray-50 rounded-xl border border-gray-200 overflow-hidden">
              <span class="absolute top-2.5 left-2.5 bg-red-600 text-white text-xs font-bold px-2.5 py-0.5 rounded-sm">-${discountPct}%</span>
              <img id="modal-main-img" src="${driveUrl(p.driveId)}" data-drive-id="${p.driveId}" onerror="handleDriveError(this)" alt="${p.name}" class="w-full h-full object-contain p-3" />
            </div>
            <!-- Chuyển đổi giữa ảnh sản phẩm & ảnh lắp đặt thực tế -->
            <div class="flex items-center gap-2">
              <button type="button" onclick="swapModalImg('${p.driveId}')" class="w-14 h-14 rounded-lg border-2 border-red-600 overflow-hidden bg-gray-50 p-1">
                <img src="${driveUrl(p.driveId)}" data-drive-id="${p.driveId}" onerror="handleDriveError(this)" alt="Ảnh sản phẩm" class="w-full h-full object-contain" />
              </button>
              <button type="button" onclick="swapModalImg('${p.realPhotoId}')" class="w-14 h-14 rounded-lg border border-gray-300 hover:border-red-600 overflow-hidden bg-gray-50 relative" title="Ảnh thực tế lắp đặt">
                <img src="${driveUrl(p.realPhotoId)}" data-drive-id="${p.realPhotoId}" onerror="handleDriveError(this)" alt="Ảnh thực tế" class="w-full h-full object-cover" />
                <span class="absolute bottom-0 inset-x-0 bg-black/70 text-white text-[9px] text-center py-0.5">Thực tế</span>
              </button>
            </div>
          </div>

          <div class="space-y-3">
            <div>
              <span class="text-[11px] font-bold uppercase text-red-600">${p.categoryName} • ${p.subcategory}</span>
              <h3 class="text-base sm:text-lg font-extrabold text-gray-900 leading-snug mt-1">${p.name}</h3>
            </div>

            <div class="flex items-baseline gap-2.5 py-2 border-y border-gray-100">
              <span class="text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
              <span class="text-lg sm:text-xl font-extrabold text-red-600">${formatVND(p.price)}</span>
            </div>

            <p class="text-xs text-gray-600 leading-relaxed">${p.specs}</p>

            <div class="bg-gray-50 rounded-lg p-3 border border-gray-200 text-xs space-y-1 text-gray-700">
              <p>✓ <strong>Bảo hành:</strong> ${p.warranty}</p>
              <p>✓ <strong>Lắp đặt:</strong> Miễn phí công lắp đặt chuẩn giắc zin tại Timo Auto Đà Nẵng</p>
              <p>✓ <strong>Địa chỉ:</strong> Lô 01 Block B2.21 Nguyễn Phước Lan, Cẩm Lệ</p>
            </div>

            <div class="flex flex-col sm:flex-row gap-2 pt-1">
              <button type="button" onclick="addToCart(${p.id}); closeProductModal();" class="flex-1 bg-red-600 hover:bg-red-700 text-white text-xs font-bold uppercase py-2.5 px-4 rounded-lg transition">
                Thêm Vào Giỏ Hàng
              </button>
              <a href="https://zalo.me/0768548789" target="_blank" rel="noopener noreferrer" class="flex-1 bg-[#0068FF] hover:bg-[#0055D4] text-white text-xs font-bold uppercase py-2.5 px-4 rounded-lg text-center transition">
                Tư Vấn Zalo Ngay
              </a>
            </div>
          </div>
        </div>
      `;

      document.getElementById('product-modal').classList.remove('hidden');
    }

    function swapModalImg(driveId) {
      const img = document.getElementById('modal-main-img');
      if (img) {
        img.setAttribute('data-drive-id', driveId);
        img.setAttribute('data-fallback-step', '0');
        img.src = driveUrl(driveId);
      }
    }

    function closeProductModal() {
      document.getElementById('product-modal').classList.add('hidden');
    }

    // 11. Lightbox xem ảnh thực tế & bài viết
    function openLightbox(driveId, caption) {
      const body = document.getElementById('lightbox-body');
      body.innerHTML = `
        <div class="bg-black flex items-center justify-center max-h-[75vh] overflow-hidden">
          <img src="${driveUrl(driveId)}" data-drive-id="${driveId}" onerror="handleDriveError(this)" alt="${caption}" class="max-h-[75vh] w-auto object-contain" />
        </div>
        <div class="p-3.5 bg-white flex items-center justify-between gap-2 text-xs">
          <p class="font-semibold text-gray-800">${caption}</p>
          <span class="text-gray-400 shrink-0">Timo Auto Đà Nẵng</span>
        </div>
      `;
      document.getElementById('lightbox-modal').classList.remove('hidden');
    }

    function openBlogModal(idx) {
      const post = BLOG_POSTS[idx];
      if (!post) return;
      const body = document.getElementById('lightbox-body');
      body.innerHTML = `
        <div class="max-h-[82vh] overflow-y-auto">
          <img src="${driveUrl(post.driveId)}" data-drive-id="${post.driveId}" onerror="handleDriveError(this)" alt="${post.title}" class="w-full h-56 sm:h-64 object-cover" />
          <div class="p-4 sm:p-6 space-y-3">
            <div class="flex items-center gap-2 text-xs text-red-600 font-bold uppercase">
              <span>${post.category}</span>
              <span>•</span>
              <span class="text-gray-400 font-normal">${post.date}</span>
            </div>
            <h3 class="text-base sm:text-xl font-extrabold text-gray-900 leading-snug">${post.title}</h3>
            <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${post.content}</p>
            <div class="pt-3 border-t border-gray-100 flex items-center justify-between">
              <span class="text-xs text-gray-500">Timo Auto • 0768.548.789</span>
              <button type="button" onclick="closeLightbox(); prefillQuote('${post.title}')" class="bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-4 py-2 rounded-lg">Nhận Tư Vấn Ngay</button>
            </div>
          </div>
        </div>
      `;
      document.getElementById('lightbox-modal').classList.remove('hidden');
    }

    function closeLightbox() {
      document.getElementById('lightbox-modal').classList.add('hidden');
    }

    // 12. Giỏ hàng tương tác (Flatsome Cart Drawer)
    function addToCart(productId) {
      const prod = PRODUCTS.find((p) => p.id === productId);
      if (!prod) return;
      const existing = cart.find((item) => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      renderCart();
      toggleCartDrawer(true);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find((i) => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter((i) => i.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cart-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalMoney);

      if (!cart.length) {
        container.innerHTML = `
          <div class="text-center py-12 text-xs text-gray-500">
            <p class="font-semibold text-gray-700 mb-1">Chưa có sản phẩm nào trong giỏ hàng</p>
            <p>Chọn phụ kiện hoặc màn hình ô tô để thêm vào giỏ nhận báo giá lắp đặt.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(
        (item) => `
          <div class="flex items-center gap-3 bg-gray-50 p-2.5 rounded-lg border border-gray-200">
            <img src="${driveUrl(item.driveId)}" data-drive-id="${item.driveId}" onerror="handleDriveError(this)" alt="${item.name}" class="w-14 h-14 object-contain bg-white rounded border border-gray-100 p-1 shrink-0" />
            <div class="flex-1 min-w-0">
              <p class="text-xs font-semibold text-gray-800 line-clamp-2">${item.name}</p>
              <p class="text-xs font-bold text-red-600 mt-0.5">${formatVND(item.price)}</p>
              <div class="flex items-center gap-2 mt-1.5">
                <button type="button" onclick="updateCartQty(${item.id}, -1)" class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold">-</button>
                <span class="text-xs font-bold">${item.qty}</span>
                <button type="button" onclick="updateCartQty(${item.id}, 1)" class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold">+</button>
              </div>
            </div>
          </div>
        `
      ).join('');
    }

    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cart-drawer');
      if (open) drawer.classList.remove('hidden');
      else drawer.classList.add('hidden');
    }

    function checkoutFromCart() {
      toggleCartDrawer(false);
      const summary = cart.length
        ? 'Quan tâm đặt lắp đặt: ' + cart.map((i) => `${i.name} (x${i.qty})`).join(', ')
        : 'Cần tư vấn báo giá lắp đặt phụ kiện ô tô';
      prefillQuote(summary);
    }

    // 13. Form yêu cầu báo giá trang chủ
    function prefillQuote(noteText) {
      const noteInput = document.getElementById('quote-note');
      if (noteInput) noteInput.value = noteText;
      const section = document.getElementById('bao-gia-nhanh');
      if (section) section.scrollIntoView({ behavior: 'smooth' });
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('quote-name').value.trim();
      const phone = document.getElementById('quote-phone').value.trim();
      const car = document.getElementById('quote-car').value.trim();
      const category = document.getElementById('quote-category').value;

      const feedback = document.getElementById('quote-feedback');
      feedback.classList.remove('hidden');
      feedback.innerHTML = `
        <strong>Cảm ơn anh/chị ${name}!</strong> Timo Auto đã tiếp nhận yêu cầu báo giá <strong>${category}</strong> cho xe <strong>${car}</strong>. Kỹ thuật viên sẽ liên hệ qua số <strong>${phone}</strong> trong ít phút tới. Hoặc gọi nhanh Hotline: <a href="tel:0768548789" class="underline font-bold">0768.548.789</a>.
      `;
      document.getElementById('quote-form').reset();
    }

    // 14. Menu Mobile
    function toggleMobileDrawer(open) {
      const drawer = document.getElementById('mobile-drawer');
      if (open) drawer.classList.remove('hidden');
      else drawer.classList.add('hidden');
    }

    document.getElementById('mobile-menu-btn').addEventListener('click', () => {
      toggleMobileDrawer(true);
    });

    // 15. Khởi chạy khi tải trang
    window.addEventListener('DOMContentLoaded', () => {
      renderProducts(PRODUCTS);
      renderGalleryAndBlogs();
      renderCart();
      restartSlideTimer();
    });
  </script>
</body>
</html>
