<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Gara Hồng Hải Auto | Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng - honghaiauto.com</title>
  <meta name="description" content="Gara Hồng Hải Auto - 212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện - điện lạnh ô tô và cứu hộ 24/7. Hotline: 0903.024.343." />

  <!-- Thumbnail logo khi chia sẻ liên kết trang web lên Facebook, Zalo -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx=w512" />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://honghaiauto.com/" />
  <meta property="og:title" content="Gara Hồng Hải Auto - Dịch Vụ Sửa Chữa Ô Tô Chuyên Nghiệp Đà Nẵng" />
  <meta property="og:description" content="212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng - Hotline/Zalo: 0903.024.343. Bảo dưỡng định kỳ, sửa chữa máy gầm điện lạnh, cứu hộ 24/7." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx=w1200" />
  <meta property="og:image:alt" content="Logo Gara Hồng Hải Auto" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx=w1200" />

  <!-- Google Font: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    // Cấu hình bảng màu thương hiệu theo logo Gara Hồng Hải Auto (Đỏ Hồng Hải & Xanh Hải Quân)
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              red: '#C8102E',
              redDark: '#9E0B22',
              navy: '#0E2444',
              navyDark: '#09182E',
              light: '#F6F8FB',
              border: '#E5EAF2',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Reset chống tràn viền ngang tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #1E293B;
      background-color: #FFFFFF;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung bao chuẩn Flatsome: Chiều ngang máy tính đúng 98% màn hình, căn giữa không lệch phải */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* Thiết kế kích thước chuẩn Banner trượt:
       - Điện thoại: đúng tỷ lệ 300 x 250 px
       - Máy tính: đúng tỷ lệ 1920 x 1000 px */
    .hero-banner-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #0E2444;
    }

    @media (min-width: 768px) {
      .hero-banner-box {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease, visibility 0.65s ease;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Dropdown menu chuẩn Flatsome */
    .nav-dropdown:hover .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
    @keyframes softPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.45); }
      50% { box-shadow: 0 0 0 10px rgba(200, 16, 46, 0); }
    }

    .pulse-hotline {
      animation: softPulse 2.2s infinite;
    }

    /* Ẩn thanh cuộn cho thanh danh mục phụ trên mobile nếu cần */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-slate-800">

  <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
  <!-- Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm (Không đặt nút gọi ngay trên header tránh tràn viền) -->
  <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
    <div class="flatsome-container py-2 md:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          aria-label="Mở danh mục"
          class="md:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50 shrink-0"
        >
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Logo Gara Hồng Hải Auto chỉnh gọn nhỏ -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx=w400"
            data-drive-id="1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx"
            alt="Logo Gara Hồng Hải Auto"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded"
            onerror="handleDriveImageError(this, 'Logo+Hong+Hai')"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-navy uppercase">Hồng Hải Auto</span>
            <span class="text-[11px] font-medium text-brand-red">honghaiauto.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm hàng trên -->
        <div class="relative flex-1 max-w-xl ml-auto">
          <form id="headerSearchForm" class="flex items-center w-full rounded-lg border border-slate-300 bg-slate-50 focus-within:bg-white focus-within:border-brand-red transition overflow-hidden">
            <input
              id="headerSearchInput"
              type="text"
              autocomplete="off"
              placeholder="Tìm dịch vụ sửa chữa, bảo dưỡng, bảng giá..."
              class="w-full bg-transparent px-3 py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none min-w-0"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="bg-brand-red hover:bg-brand-redDark text-white px-3.5 sm:px-4 py-2 text-xs sm:text-sm font-semibold transition flex items-center justify-center shrink-0"
            >
              <i class="fa-solid fa-magnifying-glass"></i>
            </button>
          </form>

          <!-- Hộp kết quả tìm kiếm nhanh -->
          <div
            id="searchResultsBox"
            class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto divide-y divide-slate-100"
          ></div>
        </div>

      </div>
    </div>

    <!-- Hàng 2: Thanh Danh Mục Máy Tính (Viết liền trên 1 hàng duy nhất, chữ nhỏ gọn không xuống dòng) -->
    <nav class="hidden md:block bg-brand-navy text-white w-full border-t border-white/10">
      <div class="flatsome-container">
        <ul class="flex items-center justify-center lg:justify-start gap-1 lg:gap-2 flex-nowrap py-0">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition">
              Giới thiệu
            </a>
          </li>

          <!-- Danh mục Dịch vụ sửa chữa có Menu con -->
          <li class="relative nav-dropdown shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1.5 px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition">
              <span>Dịch vụ sửa chữa</span>
              <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 shadow-xl rounded-b-xl border border-slate-200 py-1.5 z-50">
              <li>
                <a href="#dich-vu" onclick="openServiceModal(0)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">
                  Bảo dưỡng định kỳ
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="openServiceModal(1)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">
                  Sửa chữa Động cơ – Hộp số
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="openServiceModal(2)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">
                  Sửa chữa Hệ thống Gầm – Lái – Phanh
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="openServiceModal(3)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">
                  Điện – Điện lạnh ô tô
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="openServiceModal(4)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">
                  Cứu hộ ô tô 24/7
                </a>
              </li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition">
              Bảng giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục nhanh nhỏ gọn cho điện thoại (2 hàng gọn hoặc lướt ngang mượt không tràn) -->
    <nav class="md:hidden bg-brand-navy text-white w-full border-t border-white/10">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1">
        <a href="#trang-chu" class="px-2.5 py-1.5 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-red transition">Trang chủ</a>
        <a href="#gioi-thieu" class="px-2.5 py-1.5 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-red transition">Giới thiệu</a>
        <a href="#dich-vu" class="px-2.5 py-1.5 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-red transition">Dịch vụ</a>
        <a href="#bang-gia" class="px-2.5 py-1.5 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-red transition">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1.5 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-red transition">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1.5 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-red transition">Liên hệ</a>
      </div>
    </nav>
  </header>

  <!-- ==================== DRAWER MENU TRÊN ĐIỆN THOẠI ==================== -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-72 max-w-[85vw] bg-white z-50 -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-navy text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx=w300"
          data-drive-id="1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx"
          alt="Logo Gara Hồng Hải Auto"
          class="h-8 w-auto object-contain bg-white rounded p-0.5"
          onerror="handleDriveImageError(this, 'Logo')"
        />
        <span class="text-sm font-bold uppercase">Hồng Hải Auto</span>
      </div>
      <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/10">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2 divide-y divide-slate-100">
      <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 text-sm font-semibold text-brand-navy hover:bg-slate-50">Trang chủ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 text-sm font-semibold text-brand-navy hover:bg-slate-50">Giới thiệu</a>
      <div>
        <button id="mobileSubmenuToggle" type="button" class="w-full flex items-center justify-between px-4 py-3 text-sm font-semibold text-brand-navy hover:bg-slate-50">
          <span>Dịch vụ sửa chữa</span>
          <i id="mobileSubmenuIcon" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
        </button>
        <div id="mobileSubmenu" class="hidden bg-slate-50 border-t border-slate-100">
          <a href="#dich-vu" onclick="openServiceModal(0)" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-xs font-medium text-slate-700 hover:text-brand-red">Bảo dưỡng định kỳ</a>
          <a href="#dich-vu" onclick="openServiceModal(1)" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-xs font-medium text-slate-700 hover:text-brand-red">Sửa chữa Động cơ – Hộp số</a>
          <a href="#dich-vu" onclick="openServiceModal(2)" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-xs font-medium text-slate-700 hover:text-brand-red">Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
          <a href="#dich-vu" onclick="openServiceModal(3)" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-xs font-medium text-slate-700 hover:text-brand-red">Điện – Điện lạnh ô tô</a>
          <a href="#dich-vu" onclick="openServiceModal(4)" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-xs font-medium text-slate-700 hover:text-brand-red">Cứu hộ ô tô 24/7</a>
        </div>
      </div>
      <a href="#bang-gia" class="mobile-nav-link block px-4 py-3 text-sm font-semibold text-brand-navy hover:bg-slate-50">Bảng giá</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 text-sm font-semibold text-brand-navy hover:bg-slate-50">Tin tức</a>
      <a href="#lien-he" class="mobile-nav-link block px-4 py-3 text-sm font-semibold text-brand-navy hover:bg-slate-50">Liên hệ</a>
    </div>

    <div class="p-4 border-t border-slate-200 bg-brand-light text-xs text-slate-600 space-y-1.5">
      <p class="font-bold text-brand-navy">212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</p>
      <p>Hotline / Zalo: <a href="tel:0903024343" class="font-bold text-brand-red">0903.024.343</a></p>
    </div>
  </aside>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- ==================== SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY) ==================== -->
    <!-- Máy tính: tỷ lệ 1920 x 1000 px | Điện thoại: tỷ lệ 300 x 250 px | Chữ cách xa viền không mất chữ -->
    <section class="w-full bg-brand-light py-2 md:py-3">
      <div class="flatsome-container">
        <div class="hero-banner-box rounded-xl shadow-md">

          <!-- Banner Slide 1 -->
          <div class="hero-slide active" data-slide="0">
            <img
              src="https://lh3.googleusercontent.com/d/1r2jIyNqfbD7gaQKX-Ma4DpFP13mmaB93=w1920"
              data-drive-id="1r2jIyNqfbD7gaQKX-Ma4DpFP13mmaB93"
              alt="Gara Hồng Hải Auto Đà Nẵng"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImageError(this, 'Gara+Hong+Hai+Auto')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-brand-navyDark/90 via-brand-navy/70 to-brand-navyDark/35"></div>
            <!-- Khung chữ đặt sâu bên trong cách xa 4 viền ảnh banner -->
            <div class="absolute inset-0 flex items-center">
              <div class="w-full px-8 sm:px-14 md:px-24 lg:px-32 py-6 sm:py-10">
                <div class="max-w-2xl space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-red-400">
                    212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng
                  </p>
                  <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                    GARA HỒNG HẢI AUTO<br />CHUYÊN SỬA CHỮA &amp; BẢO DƯỠNG Ô TÔ
                  </h1>
                  <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-relaxed max-w-xl">
                    Chuẩn đoán chính xác bằng máy đọc lỗi chuyên hãng, phụ tùng chính hãng, báo giá minh bạch trước khi sửa chữa.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 md:pt-2">
                    <a href="#bao-gia-form" class="inline-flex items-center justify-center px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-sm md:text-base font-bold transition shadow">
                      Đặt lịch &amp; Báo giá
                    </a>
                    <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold transition">
                      Xem dịch vụ
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Banner Slide 2 -->
          <div class="hero-slide" data-slide="1">
            <img
              src="https://lh3.googleusercontent.com/d/1lVxztJoAFesyERZ9siNn37c66yo3RXRY=w1920"
              data-drive-id="1lVxztJoAFesyERZ9siNn37c66yo3RXRY"
              alt="Dịch vụ sửa chữa máy gầm điện lạnh và cứu hộ 24/7"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImageError(this, 'Bao+Duong+Sua+Chua+Oto')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-brand-navyDark/90 via-brand-navy/70 to-brand-navyDark/35"></div>
            <!-- Khung chữ đặt sâu bên trong cách xa 4 viền ảnh banner -->
            <div class="absolute inset-0 flex items-center">
              <div class="w-full px-8 sm:px-14 md:px-24 lg:px-32 py-6 sm:py-10">
                <div class="max-w-2xl space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-red-400">
                    Hotline Cứu Hộ 24/7: 0903.024.343
                  </p>
                  <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                    ĐỘNG CƠ – HỘP SỐ – GẦM LÁI<br />ĐIỆN LẠNH &amp; CỨU HỘ 24/7
                  </h2>
                  <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-relaxed max-w-xl">
                    Đội ngũ kỹ thuật viên giàu kinh nghiệm, trang thiết bị hiện đại, luôn sẵn sàng hỗ trợ cứu hộ tận nơi nhanh chóng tại Đà Nẵng.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 md:pt-2">
                    <a href="tel:0903024343" class="inline-flex items-center justify-center px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-sm md:text-base font-bold transition shadow">
                      Gọi cứu hộ: 0903.024.343
                    </a>
                    <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold transition">
                      Xem bảng giá
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển slide trái/phải gọn ở sát mép -->
          <button
            id="prevBannerBtn"
            type="button"
            aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
          </button>
          <button
            id="nextBannerBtn"
            type="button"
            aria-label="Banner sau"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
          </button>

          <!-- Chấm chỉ báo 2 slide -->
          <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
            <button type="button" class="banner-dot w-6 h-1.5 rounded-full bg-brand-red transition-all" data-index="0" aria-label="Slide 1"></button>
            <button type="button" class="banner-dot w-2.5 h-1.5 rounded-full bg-white/60 transition-all" data-index="1" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== THANH LOGO THƯƠNG HIỆU XE TỰ TRƯỢT 3 GIÂY ==================== -->
    <section class="w-full bg-white border-b border-slate-200 py-4">
      <div class="flatsome-container">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
          <p class="text-xs font-bold uppercase tracking-wider text-brand-navy">Chuyên sửa chữa đa dạng dòng xe</p>
          <p class="text-xs text-slate-500">Phụ tùng chính hãng &amp; chẩn đoán chuyên sâu</p>
        </div>
        <div class="overflow-hidden w-full">
          <div id="brandLogoTrack" class="flex items-center transition-transform duration-500 ease-in-out">
            <!-- Các logo thương hiệu xe tự động trượt mỗi 3 giây -->
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> TOYOTA
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> HYUNDAI
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> MAZDA
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> FORD
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> HONDA
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> KIA
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> MITSUBISHI
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> MERCEDES
              </div>
            </div>
            <div class="brand-logo-item shrink-0 w-1/3 sm:w-1/4 md:w-1/6 px-1.5">
              <div class="h-12 rounded-lg border border-slate-200 bg-brand-light flex items-center justify-center gap-1.5 px-2 font-bold text-xs sm:text-sm text-brand-navy">
                <i class="fa-solid fa-car text-brand-red"></i> VINFAST
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 4 GIÁ TRỊ CAM KẾT (UX BUILDER ICON BOX ROW) ==================== -->
    <section class="w-full py-6 md:py-8 bg-brand-light border-b border-slate-200">
      <div class="flatsome-container">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4">
          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3">
            <div class="w-10 h-10 sm:w-12 sm:h-12 rounded-lg bg-red-50 text-brand-red flex items-center justify-center shrink-0">
              <i class="fa-solid fa-truck-medical text-lg sm:text-xl"></i>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy uppercase">Cứu hộ 24/7</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ nhanh toàn Đà Nẵng</p>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3">
            <div class="w-10 h-10 sm:w-12 sm:h-12 rounded-lg bg-red-50 text-brand-red flex items-center justify-center shrink-0">
              <i class="fa-solid fa-screwdriver-wrench text-lg sm:text-xl"></i>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy uppercase">Kỹ thuật viên giỏi</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Chẩn đoán đúng bệnh, dứt điểm</p>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3">
            <div class="w-10 h-10 sm:w-12 sm:h-12 rounded-lg bg-red-50 text-brand-red flex items-center justify-center shrink-0">
              <i class="fa-solid fa-file-invoice-dollar text-lg sm:text-xl"></i>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy uppercase">Báo giá minh bạch</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Thống nhất giá trước khi sửa</p>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3">
            <div class="w-10 h-10 sm:w-12 sm:h-12 rounded-lg bg-red-50 text-brand-red flex items-center justify-center shrink-0">
              <i class="fa-solid fa-shield-halved text-lg sm:text-xl"></i>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy uppercase">Bảo hành uy tín</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Phụ tùng chính hãng rõ nguồn gốc</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 2: GIỚI THIỆU GARA HỒNG HẢI AUTO ==================== -->
    <section id="gioi-thieu" class="w-full py-10 md:py-14 bg-white">
      <div class="flatsome-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-10 items-center">
          <!-- Ảnh không gian Gara thực tế -->
          <div class="lg:col-span-6">
            <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/14Fb2xL0r7BY6sR6nA39f60e5ubPSwuWd=w1200"
                data-drive-id="14Fb2xL0r7BY6sR6nA39f60e5ubPSwuWd"
                alt="Xưởng sửa chữa Gara Hồng Hải Auto 212 Tôn Đức Thắng Đà Nẵng"
                class="w-full aspect-[16/10] object-cover"
                onerror="handleDriveImageError(this, 'Xuong+Gara+Hong+Hai+Auto')"
              />
            </div>
          </div>

          <!-- Nội dung Giới thiệu -->
          <div class="lg:col-span-6 space-y-4">
            <div class="border-l-4 border-brand-red pl-3.5">
              <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Về Gara Hồng Hải Auto</p>
              <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
                Trung Tâm Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Tại Hòa Khánh, Đà Nẵng
              </h2>
            </div>

            <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
              Tọa lạc tại trục đường huyết mạch <strong class="text-brand-navy">212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</strong>, <strong>Gara Hồng Hải Auto</strong> là địa chỉ tin cậy hàng đầu được đông đảo chủ xe tại Đà Nẵng và khu vực miền Trung lựa chọn.
            </p>
            <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
              Chúng tôi đầu tư đồng bộ hệ thống cầu nâng hiện đại, máy chẩn đoán lỗi điện tử chuyên sâu cùng đội ngũ thợ máy, gầm, điện – điện lạnh lành nghề. Mọi hạng mục sửa chữa đều được kiểm tra trực tiếp cùng khách hàng, báo giá công khai rõ ràng và bảo hành chu đáo.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
              <div class="p-3.5 rounded-xl bg-brand-light border border-slate-200">
                <p class="text-sm font-bold text-brand-navy flex items-center gap-2">
                  <i class="fa-solid fa-check-circle text-brand-red"></i>
                  Trang thiết bị hiện đại
                </p>
                <p class="text-xs text-slate-600 mt-1">Máy đọc lỗi OBD chuyên dụng, hệ thống cầu nâng và dụng cụ sửa chữa tiêu chuẩn.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-brand-light border border-slate-200">
                <p class="text-sm font-bold text-brand-navy flex items-center gap-2">
                  <i class="fa-solid fa-check-circle text-brand-red"></i>
                  Phụ tùng chính hãng
                </p>
                <p class="text-xs text-slate-600 mt-1">Dầu nhớt, lọc, phụ tùng thay thế có xuất xứ rõ ràng, độ bền vận hành cao.</p>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-3 pt-2">
              <a href="#bao-gia-form" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition">
                <i class="fa-solid fa-calendar-check"></i> Đặt lịch kiểm tra xe
              </a>
              <a href="tel:0903024343" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-sm font-bold transition">
                <i class="fa-solid fa-phone"></i> 0903.024.343
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 3: DỊCH VỤ SỬA CHỮA (2 CỘT TRÊN ĐIỆN THOẠI, KHÔNG NHÃN DÁN, KHÔNG THIẾU CHỮ) ==================== -->
    <section id="dich-vu" class="w-full py-10 md:py-14 bg-brand-light border-y border-slate-200">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-10">
          <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Danh mục dịch vụ</p>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
            Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng Ô Tô
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-2">
            Giải pháp toàn diện từ bảo dưỡng định kỳ, sửa chữa máy gầm điện lạnh đến cứu hộ 24/7 tại Đà Nẵng.
          </p>
        </div>

        <!-- Lưới sản phẩm/dịch vụ: Chính xác 2 cột trên điện thoại, 3-5 cột trên máy tính -->
        <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4 md:gap-5">
          <!-- Render tự động bằng JS từ mảng dữ liệu chuẩn để đồng bộ với tìm kiếm & modal -->
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 4: BẢNG GIÁ THAM KHẢO MINH BẠCH ==================== -->
    <section id="bang-gia" class="w-full py-10 md:py-14 bg-white">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-9">
          <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Minh bạch chi phí</p>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
            Bảng Giá Dịch Vụ Tham Khảo
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-2">
            Chi phí thực tế tùy thuộc vào dòng xe và tình trạng kỹ thuật. Gara luôn báo giá chi tiết trước khi thực hiện.
          </p>
        </div>

        <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                <th class="py-3.5 px-3 sm:px-5 font-bold">Hạng mục dịch vụ</th>
                <th class="py-3.5 px-3 sm:px-5 font-bold">Nội dung tiêu biểu</th>
                <th class="py-3.5 px-3 sm:px-5 font-bold whitespace-nowrap">Giá tham khảo</th>
                <th class="py-3.5 px-3 sm:px-5 font-bold text-center whitespace-nowrap">Hành động</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm bg-white">
              <tr class="hover:bg-brand-light transition">
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-navy">Bảo dưỡng định kỳ (5.000 – 40.000km)</td>
                <td class="py-3.5 px-3 sm:px-5 text-slate-600">Thay nhớt máy, lọc nhớt, lọc gió, kiểm tra tổng quát gầm phanh</td>
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 650.000đ</td>
                <td class="py-3.5 px-3 sm:px-5 text-center">
                  <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition whitespace-nowrap">Nhận báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-light transition">
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                <td class="py-3.5 px-3 sm:px-5 text-slate-600">Đại tu máy, hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng</td>
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Kiểm tra báo giá</td>
                <td class="py-3.5 px-3 sm:px-5 text-center">
                  <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition whitespace-nowrap">Nhận báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-light transition">
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-navy">Hệ thống Gầm – Lái – Phanh</td>
                <td class="py-3.5 px-3 sm:px-5 text-slate-600">Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng phanh, thay rô-tuyn</td>
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 400.000đ</td>
                <td class="py-3.5 px-3 sm:px-5 text-center">
                  <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition whitespace-nowrap">Nhận báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-light transition">
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                <td class="py-3.5 px-3 sm:px-5 text-slate-600">Bơm gas điều hòa, vệ sinh dàn lạnh, đọc lỗi máy chuyên dụng, sửa máy phát</td>
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 350.000đ</td>
                <td class="py-3.5 px-3 sm:px-5 text-center">
                  <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition whitespace-nowrap">Nhận báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-light transition">
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-navy">Cứu hộ ô tô 24/7</td>
                <td class="py-3.5 px-3 sm:px-5 text-slate-600">Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố tận nơi</td>
                <td class="py-3.5 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 250.000đ</td>
                <td class="py-3.5 px-3 sm:px-5 text-center">
                  <button type="button" onclick="selectQuoteService('Cứu hộ ô tô 24/7')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition whitespace-nowrap">Nhận báo giá</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 5: HÌNH ẢNH THỰC TẾ TẠI GARA (9 ẢNH THỰC TẾ) ==================== -->
    <section id="hinh-anh-thuc-te" class="w-full py-10 md:py-14 bg-brand-light border-y border-slate-200">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-9">
          <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Hoạt động xưởng</p>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
            Hình Ảnh Thực Tế Tại Gara Hồng Hải Auto
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-2">
            Ghi nhận quy trình bảo dưỡng, sửa chữa thực tế cho khách hàng mỗi ngày tại 212 Tôn Đức Thắng, Đà Nẵng.
          </p>
        </div>

        <!-- Lưới 9 ảnh thực tế: 2 cột trên điện thoại, 3 cột trên máy tính -->
        <div id="galleryGrid" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4">
          <!-- Render bằng JS -->
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 6: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="w-full py-10 md:py-14 bg-white">
      <div class="flatsome-container">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3 mb-7 md:mb-9">
          <div class="border-l-4 border-brand-red pl-3.5">
            <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Tin tức &amp; Cẩm nang</p>
            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
              Danh Mục Bài Viết &amp; Kinh Nghiệm Chăm Sóc Xe
            </h2>
          </div>
          <!-- Thanh lọc danh mục bài viết gọn đẹp -->
          <div class="flex flex-wrap gap-1.5" id="articleCategoryFilters">
            <button type="button" data-cat="all" class="article-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition">Tất cả</button>
            <button type="button" data-cat="Bảo dưỡng" class="article-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Bảo dưỡng</button>
            <button type="button" data-cat="Kỹ thuật" class="article-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Kỹ thuật sửa chữa</button>
            <button type="button" data-cat="Cứu hộ" class="article-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">An toàn &amp; Cứu hộ</button>
          </div>
        </div>

        <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
          <!-- Render 3 bài viết với 3 ảnh tin tức thật -->
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia-form" class="w-full py-10 md:py-14 bg-brand-navy text-white">
      <div class="flatsome-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          <!-- Thông tin tư vấn bên trái -->
          <div class="lg:col-span-5 space-y-4">
            <p class="text-xs font-bold uppercase tracking-wider text-red-400">Tư vấn kỹ thuật miễn phí</p>
            <h2 class="text-2xl sm:text-3xl font-extrabold leading-tight">
              Gửi Yêu Cầu Đặt Lịch &amp; Nhận Báo Giá Nhanh
            </h2>
            <p class="text-sm text-slate-300 leading-relaxed">
              Để lại thông tin dòng xe và tình trạng cần kiểm tra. Kỹ thuật viên Gara Hồng Hải Auto sẽ gọi lại tư vấn phương án xử lý tối ưu và báo giá minh bạch trong vòng 15 phút.
            </p>
            <div class="space-y-3 pt-2 text-sm">
              <div class="flex items-start gap-3">
                <i class="fa-solid fa-location-dot text-red-400 mt-1"></i>
                <span>212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</span>
              </div>
              <div class="flex items-center gap-3">
                <i class="fa-solid fa-phone text-red-400"></i>
                <a href="tel:0903024343" class="font-bold text-white hover:text-red-300">Hotline / Zalo: 0903.024.343</a>
              </div>
              <div class="flex items-center gap-3">
                <i class="fa-solid fa-clock text-red-400"></i>
                <span>Làm việc tất cả các ngày | Cứu hộ 24/7</span>
              </div>
            </div>
          </div>

          <!-- Form nhập yêu cầu bên phải -->
          <div class="lg:col-span-7">
            <form id="quoteRequestForm" class="bg-white text-slate-800 rounded-2xl p-5 sm:p-7 shadow-xl space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="customerName" class="block text-xs font-bold text-brand-navy mb-1.5">Họ và tên *</label>
                  <input id="customerName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="customerPhone" class="block text-xs font-bold text-brand-navy mb-1.5">Số điện thoại / Zalo *</label>
                  <input id="customerPhone" type="tel" required placeholder="Ví dụ: 0903.xxx.xxx" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-red" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="carModel" class="block text-xs font-bold text-brand-navy mb-1.5">Dòng xe &amp; Đời xe</label>
                  <input id="carModel" type="text" placeholder="Ví dụ: Toyota Vios 2021, Mazda 3..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="serviceSelect" class="block text-xs font-bold text-brand-navy mb-1.5">Dịch vụ cần báo giá *</label>
                  <select id="serviceSelect" required class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm bg-white focus:outline-none focus:border-brand-red">
                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="requestNote" class="block text-xs font-bold text-brand-navy mb-1.5">Mô tả tình trạng xe / Yêu cầu cụ thể</label>
                <textarea id="requestNote" rows="3" placeholder="Nhập dấu hiệu xe gặp phải hoặc thời gian bạn muốn đưa xe vào xưởng..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-red"></textarea>
              </div>

              <button type="submit" class="w-full py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-bold text-sm sm:text-base transition shadow-md">
                Gửi yêu cầu báo giá ngay
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 8: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK TRANG CHỦ ==================== -->
    <section id="lien-he" class="w-full py-10 md:py-14 bg-brand-light">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-9">
          <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Kết nối trực tiếp</p>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
            Bản Đồ Chỉ Đường &amp; Fanpage Gara Hồng Hải Auto
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Cột trái: Bản đồ Google Maps tại 212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng -->
          <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-5 py-3.5 border-b border-slate-200 flex items-center justify-between gap-2">
              <h3 class="text-sm sm:text-base font-bold text-brand-navy flex items-center gap-2">
                <i class="fa-solid fa-map-location-dot text-brand-red"></i>
                Vị trí Gara: 212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng
              </h3>
              <a
                href="https://www.google.com/maps/search/?api=1&query=Gara+H%E1%BB%93ng+H%E1%BA%A3i+Auto+212+T%C3%B4n+%C4%90%E1%BB%A9c+Th%E1%BA%AFng+H%C3%B2a+Kh%C3%A1nh+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-brand-red hover:underline shrink-0"
              >
                Mở bản đồ <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
              </a>
            </div>
            <div class="w-full flex-1 min-h-[340px] sm:min-h-[420px]">
              <iframe
                title="Bản đồ Gara Hồng Hải Auto 212 Tôn Đức Thắng Đà Nẵng"
                src="https://maps.google.com/maps?q=Gara+H%E1%BB%93ng+H%E1%BA%A3i+Auto,+212+T%C3%B4n+%C4%90%E1%BB%A9c+Th%E1%BA%AFng,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full min-h-[340px] sm:min-h-[420px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Cột phải: Fanpage Facebook đưa ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-5 py-3.5 border-b border-slate-200 flex items-center justify-between gap-2">
              <h3 class="text-sm sm:text-base font-bold text-brand-navy flex items-center gap-2">
                <i class="fa-brands fa-facebook text-[#1877F2]"></i>
                Fanpage Gara Hồng Hải Auto
              </h3>
              <a
                href="https://www.facebook.com/Garahonghaiautodichvusuachuaotodanang"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#1877F2] hover:underline shrink-0"
              >
                Theo dõi trang
              </a>
            </div>

            <div class="p-4 flex-1 flex flex-col justify-between gap-4">
              <!-- Khung nhúng Facebook Page Plugin chuẩn -->
              <div class="w-full overflow-hidden rounded-xl border border-slate-200 bg-slate-50 flex justify-center">
                <iframe
                  title="Fanpage Gara Hồng Hải Auto Đà Nẵng"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FGarahonghaiautodichvusuachuaotodanang&tabs=timeline&width=420&height=340&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="420"
                  height="340"
                  style="border:none;overflow:hidden;max-width:100%;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>

              <!-- Thẻ truy cập nhanh Fanpage luôn hiển thị rõ ràng -->
              <div class="p-3.5 rounded-xl bg-brand-light border border-slate-200 flex items-center justify-between gap-3">
                <div class="flex items-center gap-2.5 min-w-0">
                  <img
                    src="https://lh3.googleusercontent.com/d/1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx=w200"
                    data-drive-id="1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx"
                    alt="Fanpage Gara Hồng Hải Auto"
                    class="w-10 h-10 rounded-full object-contain bg-white border border-slate-200 p-0.5 shrink-0"
                    onerror="handleDriveImageError(this, 'HH')"
                  />
                  <div class="min-w-0">
                    <p class="text-xs sm:text-sm font-bold text-brand-navy truncate">Gara Hồng Hải Auto Đà Nẵng</p>
                    <p class="text-[11px] text-slate-500 truncate">Cập nhật hình ảnh sửa chữa mỗi ngày</p>
                  </div>
                </div>
                <a
                  href="https://www.facebook.com/Garahonghaiautodichvusuachuaotodanang"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold shrink-0 transition"
                >
                  Vào Fanpage
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="w-full bg-brand-navyDark text-slate-300 pt-10 pb-20 md:pb-8 border-t border-white/10">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">

        <!-- Cột 1: Thông tin Gara -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx=w300"
              data-drive-id="1R2AFib8tjWpYSBhe-yRqBzFx9V5nWZEx"
              alt="Logo Gara Hồng Hải Auto"
              class="h-10 w-auto object-contain bg-white rounded p-1"
              onerror="handleDriveImageError(this, 'Hong+Hai')"
            />
            <div>
              <h4 class="text-base font-extrabold text-white uppercase">Gara Hồng Hải Auto</h4>
              <p class="text-xs text-red-400">honghaiauto.com</p>
            </div>
          </div>
          <p class="text-xs sm:text-sm leading-relaxed text-slate-400">
            Trung tâm sửa chữa, bảo dưỡng ô tô toàn diện và cứu hộ 24/7 uy tín tại Hòa Khánh, Đà Nẵng. Tận tâm – Minh bạch – Chất lượng.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ sửa chữa -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-brand-red inline-block">Dịch vụ sửa chữa</h4>
          <ul class="space-y-2 text-xs sm:text-sm">
            <li><a href="#dich-vu" onclick="openServiceModal(0)" class="hover:text-white transition">Bảo dưỡng định kỳ</a></li>
            <li><a href="#dich-vu" onclick="openServiceModal(1)" class="hover:text-white transition">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="openServiceModal(2)" class="hover:text-white transition">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="openServiceModal(3)" class="hover:text-white transition">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="openServiceModal(4)" class="hover:text-white transition">Cứu hộ ô tô 24/7</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục trang -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-brand-red inline-block">Danh mục</h4>
          <ul class="space-y-2 text-xs sm:text-sm">
            <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Cẩm nang</a></li>
            <li><a href="#bao-gia-form" class="hover:text-white transition">Yêu cầu báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-brand-red inline-block">Liên hệ</h4>
          <ul class="space-y-2.5 text-xs sm:text-sm">
            <li class="flex items-start gap-2.5">
              <i class="fa-solid fa-location-dot text-red-400 mt-1"></i>
              <span>212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-phone text-red-400"></i>
              <a href="tel:0903024343" class="font-bold text-white hover:text-red-400">0903.024.343</a>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-globe text-red-400"></i>
              <span>honghaiauto.com</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-brands fa-facebook text-red-400"></i>
              <a href="https://www.facebook.com/Garahonghaiautodichvusuachuaotodanang" target="_blank" rel="noopener noreferrer" class="hover:text-white">Fanpage Gara Hồng Hải Auto</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-5 text-center text-xs text-slate-400">
        &copy; 2026 Gara Hồng Hải Auto (honghaiauto.com) - 212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng.
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Tương thích hoàn hảo trên máy tính và điện thoại, không che nội dung, không tràn viền -->
  <div class="fixed right-3 bottom-4 md:right-5 md:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/Garahonghaiautodichvusuachuaotodanang"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Gara Hồng Hải Auto"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 md:px-4 md:py-2.5 transition"
    >
      <i class="fa-brands fa-facebook-f w-5 h-5 flex items-center justify-center text-base"></i>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0903024343"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Nhắn Zalo 0903.024.343"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full shadow-lg p-2.5 md:px-4 md:py-2.5 transition"
    >
      <span class="w-5 h-5 flex items-center justify-center text-[11px] font-extrabold tracking-tight border border-white/80 rounded-full">Zalo</span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0903024343"
      aria-label="Gọi Hotline 0903.024.343"
      class="pulse-hotline flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-lg px-3.5 py-2.5 md:px-4 md:py-3 transition"
    >
      <i class="fa-solid fa-phone-volume text-sm md:text-base"></i>
      <span class="text-xs md:text-sm font-extrabold whitespace-nowrap">0903.024.343</span>
    </a>
  </div>

  <!-- ==================== MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT ==================== -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-hidden flex flex-col shadow-2xl">
      <div class="flex items-center justify-between px-5 py-3.5 border-b border-slate-200 bg-brand-navy text-white">
        <h3 id="modalTitle" class="text-sm sm:text-base font-bold pr-4">Chi tiết</h3>
        <button id="closeDetailModal" type="button" aria-label="Đóng" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modalBody" class="p-5 overflow-y-auto space-y-4 text-sm text-slate-700 leading-relaxed"></div>
      <div class="px-5 py-3.5 border-t border-slate-200 bg-brand-light flex flex-wrap items-center justify-end gap-2.5">
        <a href="tel:0903024343" class="px-4 py-2 rounded-lg border border-brand-navy text-brand-navy text-xs sm:text-sm font-bold hover:bg-brand-navy hover:text-white transition">
          Gọi 0903.024.343
        </a>
        <button id="modalActionBtn" type="button" class="px-4 py-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition">
          Nhận báo giá dịch vụ này
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== LIGHTBOX XEM ẢNH THỰC TẾ TO RÕ ==================== -->
  <div id="lightboxModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/85 p-4">
    <button id="closeLightboxBtn" type="button" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-brand-red text-white flex items-center justify-center transition">
      <i class="fa-solid fa-xmark text-lg"></i>
    </button>
    <img id="lightboxImg" src="" alt="Hình ảnh thực tế Gara Hồng Hải Auto" class="max-w-full max-h-[85vh] rounded-xl shadow-2xl object-contain" />
  </div>

  <!-- ==================== HỘP THÔNG BÁO THÀNH CÔNG (THAY THẾ ALERT) ==================== -->
  <div id="toastModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 text-center shadow-2xl space-y-4">
      <div class="w-14 h-14 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto">
        <i class="fa-solid fa-check text-2xl"></i>
      </div>
      <h3 class="text-lg font-extrabold text-brand-navy">Gửi Yêu Cầu Thành Công!</h3>
      <p id="toastMessage" class="text-sm text-slate-600 leading-relaxed">
        Cảm ơn bạn đã liên hệ Gara Hồng Hải Auto. Chúng tôi sẽ gọi lại tư vấn và báo giá chi tiết trong thời gian sớm nhất.
      </p>
      <button id="closeToastBtn" type="button" class="px-6 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition">
        Đóng lại
      </button>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
  <script>
    // 1. Hàm xử lý dự phòng tải ảnh Google Drive đảm bảo không bao giờ lỗi ảnh
    function handleDriveImageError(imgEl, fallbackText) {
      const attempt = parseInt(imgEl.dataset.attempt || '0', 10);
      const driveId = imgEl.dataset.driveId;

      if (attempt === 0 && driveId) {
        imgEl.dataset.attempt = '1';
        imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1200';
      } else {
        imgEl.onerror = null;
        imgEl.src = 'https://placehold.co/800x600/0E2444/FFFFFF?text=' + (fallbackText || 'Hong+Hai+Auto');
      }
    }

    function driveUrl(id, width) {
      return 'https://lh3.googleusercontent.com/d/' + id + '=w' + (width || 1000);
    }

    // 2. Dữ liệu 5 dịch vụ sửa chữa chính (đúng ảnh & mô tả người dùng cung cấp)
    const SERVICES = [
      {
        title: 'Bảo dưỡng định kỳ',
        shortDesc: 'Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).',
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
        details: [
          'Thay dầu nhớt động cơ, lọc nhớt, lọc gió động cơ và lọc gió điều hòa chính hãng.',
          'Bảo dưỡng đầy đủ các cấp: 5.000km, 10.000km, 20.000km, 40.000km và 80.000km.',
          'Kiểm tra hệ thống phanh, nước làm mát, dầu phanh, ắc quy, lốp xe và gầm xe tổng thể.',
          'Giúp động cơ vận hành êm ái, tiết kiệm nhiên liệu và kéo dài tuổi thọ xe.'
        ]
      },
      {
        title: 'Sửa chữa Động cơ – Hộp số',
        shortDesc: 'Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.',
        driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
        details: [
          'Đại tu động cơ chuyên sâu, xử lý máy rung giật, tiếng kêu lạ, hao nhớt, quá nhiệt.',
          'Sửa chữa, bảo dưỡng và thay dầu tuần hoàn hộp số tự động (AT/CVT/DCT) và số sàn.',
          'Khắc phục triệt để tình trạng rò rỉ chảy nhớt máy, chảy nhớt hộp số, máy yếu, hao xăng.',
          'Thay thế gioăng phớt, bạc đạn, dây curoa cam và phụ tùng đúng thông số kỹ thuật.'
        ]
      },
      {
        title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
        shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.',
        driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
        details: [
          'Kiểm tra, phục hồi và cân chỉnh thước lái chính xác, xử lý vô lăng lệch hoặc nặng lái.',
          'Thay phuộc giảm xóc, càng A, rô-tuyn lái, rô-tuyn cân bằng, cao su chân máy – chân hộp số.',
          'Bảo dưỡng hệ thống phanh: vệ sinh bố thắng, láng đĩa phanh, thay má phanh và xả gió dầu phanh.',
          'Loại bỏ tiếng kêu lục cục gầm xe, giúp xe đầm chắc và an toàn tuyệt đối.'
        ]
      },
      {
        title: 'Điện – Điện lạnh ô tô',
        shortDesc: 'Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa hệ thống khởi động/máy phát.',
        driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
        details: [
          'Chẩn đoán, đọc và xóa mã lỗi hệ thống điện tử, cảm biến, ECU bằng máy đọc lỗi chuyên dụng.',
          'Sửa chữa điều hòa ô tô: bơm gas lạnh chuẩn áp suất, vệ sinh dàn lạnh nội soi, thay lốc lạnh, van tiết lưu.',
          'Sửa chữa hệ thống khởi động (củ đề), máy phát điện, khắc phục hao bình và lỗi đèn taplo.',
          'Kiểm tra đi dây điện an toàn, chuẩn kỹ thuật cho tất cả các dòng xe.'
        ]
      },
      {
        title: 'Cứu hộ ô tô 24/7',
        shortDesc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố.',
        driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
        details: [
          'Hỗ trợ cứu hộ lưu động 24/7 tại khu vực Hòa Khánh, Liên Chiểu và toàn TP. Đà Nẵng.',
          'Kích bình ắc quy tận nơi, thay bình ắc quy mới chính hãng bảo hành dài hạn.',
          'Hỗ trợ vá lốp, thay lốp dự phòng nhanh chóng khi xe thủng lốp giữa đường.',
          'Cẩu kéo, chở xe gặp sự cố hỏng hóc nặng hoặc tai nạn về Gara an toàn.'
        ]
      }
    ];

    // 3. Dữ liệu 9 ảnh thực tế tại Gara Hồng Hải Auto
    const GALLERY_IDS = [
      { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Kỹ thuật viên kiểm tra và sửa chữa xe tại Gara Hồng Hải Auto' },
      { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Bảo dưỡng khoang động cơ và kiểm tra kỹ thuật định kỳ' },
      { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Kiểm tra hệ thống gầm, lái và phanh trên cầu nâng chuyên dụng' },
      { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Xử lý bảo dưỡng hệ thống máy – điện lạnh ô tô' },
      { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Không gian tiếp nhận và chăm sóc xe rộng rãi tại 212 Tôn Đức Thắng' },
      { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Kiểm tra phụ tùng và chẩn đoán kỹ thuật tỉ mỉ' },
      { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Bảo dưỡng hộp số và hệ thống truyền động ô tô' },
      { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Sửa chữa chuyên sâu hệ thống điện và điều hòa ô tô' },
      { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Hoàn thiện kiểm tra an toàn trước khi bàn giao xe cho khách hàng' }
    ];

    // 4. Dữ liệu 3 bài viết Tin tức (đúng 3 ảnh tin tức người dùng cung cấp)
    const NEWS_ARTICLES = [
      {
        title: 'Lịch bảo dưỡng ô tô định kỳ theo các mốc 5.000km, 10.000km và 40.000km',
        category: 'Bảo dưỡng',
        date: '05/12/2026',
        driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        excerpt: 'Tuân thủ đúng các cấp bảo dưỡng định kỳ giúp động cơ bền bỉ, tránh hư hỏng nặng và tiết kiệm chi phí vận hành lâu dài.',
        content: [
          'Ở mốc 5.000km: Thay nhớt động cơ, vệ sinh lọc gió động cơ, lọc gió điều hòa và kiểm tra mức nước làm mát, nước rửa kính, áp suất lốp.',
          'Ở mốc 10.000km: Thay nhớt máy kèm lọc nhớt mới, đảo lốp định kỳ, kiểm tra hệ thống phanh (má phanh, đĩa phanh) và hệ thống treo.',
          'Ở mốc 40.000km (bảo dưỡng cấp lớn): Thay lọc nhiên liệu, thay bugi, thay dầu phanh, nước làm mát, dầu hộp số (tùy dòng xe), kiểm tra dây curoa và cân chỉnh thước lái.',
          'Tại Gara Hồng Hải Auto (212 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng), xe của bạn được kiểm tra tổng quát cẩn thận và báo giá minh bạch trước khi thay thế.'
        ]
      },
      {
        title: 'Dấu hiệu nhận biết hệ thống gầm, thước lái và phanh ô tô cần kiểm tra ngay',
        category: 'Kỹ thuật',
        date: '28/11/2026',
        driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        excerpt: 'Tiếng kêu lục cục dưới gầm, vô lăng lệch lái hay đạp phanh bị rung là những cảnh báo an toàn quan trọng chủ xe không nên bỏ qua.',
        content: [
          'Xe phát ra tiếng kêu lục cục khi đi qua gờ giảm tốc: Thường do rô-tuyn cân bằng, cao su càng A hoặc phuộc giảm xóc đã bị mòn, chảy dầu.',
          'Vô lăng bị lệch, xe nhao lái sang một bên hoặc lốp mòn không đều: Dấu hiệu rõ ràng cần kiểm tra thước lái và cân chỉnh độ chụm bánh xe.',
          'Đạp phanh có tiếng rít kim loại, chân phanh sâu hoặc rung lắc: Má phanh đã mòn sát giới hạn hoặc đĩa phanh bị cong vênh cần bảo dưỡng ngay.',
          'Đừng chần chừ, hãy ghé Gara Hồng Hải Auto để kỹ thuật viên nâng cầu kiểm tra miễn phí và xử lý dứt điểm đảm bảo an toàn trên mọi hành trình.'
        ]
      },
      {
        title: 'Kinh nghiệm xử lý sự cố điều hòa kém mát và gọi cứu hộ ô tô 24/7 nhanh chóng',
        category: 'Cứu hộ',
        date: '19/11/2026',
        driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        excerpt: 'Hướng dẫn cách kiểm tra nhanh khi máy lạnh ô tô yếu mát, bình ắc quy yếu và số hotline cứu hộ hỗ trợ tận nơi 24/7 tại Đà Nẵng.',
        content: [
          'Khi điều hòa ô tô thổi gió yếu hoặc không mát sâu, nguyên nhân phổ biến là lọc gió điều hòa quá bẩn, dàn lạnh đóng bụi hoặc thiếu gas lạnh do rò rỉ đường ống.',
          'Nếu xe không đề nổ được, đèn taplo nhấp nháy yếu: Rất có thể bình ắc quy đã yếu điện hoặc hệ thống máy phát gặp trục trặc.',
          'Trong mọi tình huống xe gặp sự cố giữa đường như hết bình, thủng lốp hay chết máy đột ngột, hãy bật đèn cảnh báo nguy hiểm, đưa xe sát lề an toàn và gọi ngay Hotline 0903.024.343.',
          'Đội cứu hộ 24/7 Gara Hồng Hải Auto luôn túc trực kích bình, thay lốp dự phòng hoặc điều xe cứu hộ cẩu kéo hỗ trợ nhanh nhất tại Đà Nẵng.'
        ]
      }
    ];

    // 5. Render Danh sách Dịch vụ (2 cột trên điện thoại, tên dịch vụ trọn vẹn không cắt chữ, không nhãn dán)
    function renderServices() {
      const container = document.getElementById('servicesGrid');
      if (!container) return;

      container.innerHTML = SERVICES.map((item, idx) => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <button type="button" onclick="openServiceModal(${idx})" class="block w-full overflow-hidden bg-slate-100 text-left focus:outline-none">
            <img
              src="${driveUrl(item.driveId, 800)}"
              data-drive-id="${item.driveId}"
              alt="${item.title}"
              class="w-full aspect-[4/3] object-cover hover:scale-105 transition duration-300"
              loading="lazy"
              onerror="handleDriveImageError(this, 'Dich+Vu+Oto')"
            />
          </button>
          <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between gap-2">
            <div>
              <h3 class="text-[13px] sm:text-sm md:text-[15px] font-bold text-brand-navy leading-snug break-words">
                <button type="button" onclick="openServiceModal(${idx})" class="text-left hover:text-brand-red transition">
                  ${item.title}
                </button>
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed break-words">
                ${item.shortDesc}
              </p>
            </div>
            <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-1.5">
              <button type="button" onclick="openServiceModal(${idx})" class="text-[11px] sm:text-xs font-bold text-brand-red hover:underline">
                Xem chi tiết
              </button>
              <button type="button" onclick="selectQuoteService('${item.title}')" class="px-2 sm:px-2.5 py-1 rounded-md bg-brand-navy hover:bg-brand-red text-white text-[10px] sm:text-[11px] font-semibold transition whitespace-nowrap">
                Báo giá
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    // 6. Render 9 Ảnh thực tế tại Gara
    function renderGallery() {
      const container = document.getElementById('galleryGrid');
      if (!container) return;

      container.innerHTML = GALLERY_IDS.map((img) => `
        <button
          type="button"
          onclick="openLightbox('${img.id}')"
          class="group block w-full rounded-xl overflow-hidden border border-slate-200 bg-white shadow-sm focus:outline-none"
        >
          <div class="overflow-hidden bg-slate-100">
            <img
              src="${driveUrl(img.id, 900)}"
              data-drive-id="${img.id}"
              alt="${img.caption}"
              class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition duration-300"
              loading="lazy"
              onerror="handleDriveImageError(this, 'Anh+Thuc+Te+Gara')"
            />
          </div>
        </button>
      `).join('');
    }

    // 7. Render Danh mục Bài viết / Tin tức trang chủ
    function renderNews(filterCategory) {
      const container = document.getElementById('newsGrid');
      if (!container) return;

      const list = filterCategory && filterCategory !== 'all'
        ? NEWS_ARTICLES.filter(a => a.category === filterCategory)
        : NEWS_ARTICLES;

      container.innerHTML = list.map((article) => {
        const realIdx = NEWS_ARTICLES.indexOf(article);
        return `
          <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <button type="button" onclick="openArticleModal(${realIdx})" class="block w-full overflow-hidden bg-slate-100 focus:outline-none">
              <img
                src="${driveUrl(article.driveId, 900)}"
                data-drive-id="${article.driveId}"
                alt="${article.title}"
                class="w-full aspect-[16/10] object-cover hover:scale-105 transition duration-300"
                loading="lazy"
                onerror="handleDriveImageError(this, 'Tin+Tuc+Hong+Hai')"
              />
            </button>
            <div class="p-4 flex-1 flex flex-col justify-between gap-3">
              <div>
                <p class="text-[11px] font-semibold text-slate-500 mb-1.5">
                  ${article.category} &bull; ${article.date}
                </p>
                <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug break-words">
                  <button type="button" onclick="openArticleModal(${realIdx})" class="text-left hover:text-brand-red transition">
                    ${article.title}
                  </button>
                </h3>
                <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                  ${article.excerpt}
                </p>
              </div>
              <button type="button" onclick="openArticleModal(${realIdx})" class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-bold text-brand-red hover:underline self-start">
                Đọc bài viết <i class="fa-solid fa-arrow-right text-[11px]"></i>
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    // 8. Slider 2 Banner tự trượt mỗi 3 giây
    let currentBannerIndex = 0;
    let bannerTimer = null;

    function showBannerSlide(index) {
      const slides = document.querySelectorAll('.hero-slide');
      const dots = document.querySelectorAll('.banner-dot');
      if (!slides.length) return;

      currentBannerIndex = (index + slides.length) % slides.length;

      slides.forEach((slide, i) => {
        slide.classList.toggle('active', i === currentBannerIndex);
      });

      dots.forEach((dot, i) => {
        if (i === currentBannerIndex) {
          dot.classList.remove('w-2.5', 'bg-white/60');
          dot.classList.add('w-6', 'bg-brand-red');
        } else {
          dot.classList.remove('w-6', 'bg-brand-red');
          dot.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function startBannerAutoSlide() {
      clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        showBannerSlide(currentBannerIndex + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    // 9. Slider thanh Logo thương hiệu xe tự trượt mỗi 3 giây
    let logoOffset = 0;
    function startLogoAutoSlide() {
      const track = document.getElementById('brandLogoTrack');
      if (!track) return;

      setInterval(() => {
        const items = track.querySelectorAll('.brand-logo-item');
        if (!items.length) return;

        let visibleCount = 3;
        if (window.innerWidth >= 768) visibleCount = 6;
        else if (window.innerWidth >= 640) visibleCount = 4;

        const maxSteps = Math.max(0, items.length - visibleCount);
        logoOffset = logoOffset >= maxSteps ? 0 : logoOffset + 1;
        const stepPercent = 100 / visibleCount;
        track.style.transform = 'translateX(-' + (logoOffset * stepPercent) + '%)';
      }, 3000); // Tự trượt đúng 3 giây
    }

    // 10. Mở Modal chi tiết Dịch vụ & Bài viết
    const detailModal = document.getElementById('detailModal');
    const modalTitle = document.getElementById('modalTitle');
    const modalBody = document.getElementById('modalBody');
    const modalActionBtn = document.getElementById('modalActionBtn');

    function openServiceModal(index) {
      const item = SERVICES[index];
      if (!item) return;

      modalTitle.textContent = item.title;
      modalBody.innerHTML = `
        <img
          src="${driveUrl(item.driveId, 1000)}"
          data-drive-id="${item.driveId}"
          alt="${item.title}"
          class="w-full aspect-[16/9] object-cover rounded-xl border border-slate-200"
          onerror="handleDriveImageError(this, 'Dich+Vu+Oto')"
        />
        <p class="font-semibold text-brand-navy">${item.shortDesc}</p>
        <ul class="space-y-2 list-disc pl-5 text-slate-700">
          ${item.details.map(line => `<li>${line}</li>`).join('')}
        </ul>
      `;

      modalActionBtn.textContent = 'Nhận báo giá dịch vụ này';
      modalActionBtn.onclick = function () {
        closeDetailModal();
        selectQuoteService(item.title);
      };

      detailModal.classList.remove('hidden');
      detailModal.classList.add('flex');
    }

    function openArticleModal(index) {
      const article = NEWS_ARTICLES[index];
      if (!article) return;

      modalTitle.textContent = article.title;
      modalBody.innerHTML = `
        <p class="text-xs font-semibold text-brand-red">${article.category} &bull; ${article.date}</p>
        <img
          src="${driveUrl(article.driveId, 1000)}"
          data-drive-id="${article.driveId}"
          alt="${article.title}"
          class="w-full aspect-[16/9] object-cover rounded-xl border border-slate-200"
          onerror="handleDriveImageError(this, 'Tin+Tuc+Hong+Hai')"
        />
        <div class="space-y-3">
          ${article.content.map(p => `<p>${p}</p>`).join('')}
        </div>
      `;

      modalActionBtn.textContent = 'Đặt lịch kiểm tra xe';
      modalActionBtn.onclick = function () {
        closeDetailModal();
        document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
      };

      detailModal.classList.remove('hidden');
      detailModal.classList.add('flex');
    }

    function closeDetailModal() {
      detailModal.classList.add('hidden');
      detailModal.classList.remove('flex');
    }

    // 11. Lightbox xem ảnh thực tế
    const lightboxModal = document.getElementById('lightboxModal');
    const lightboxImg = document.getElementById('lightboxImg');

    function openLightbox(driveId) {
      lightboxImg.dataset.driveId = driveId;
      lightboxImg.dataset.attempt = '0';
      lightboxImg.src = driveUrl(driveId, 1600);
      lightboxImg.onerror = function () {
        handleDriveImageError(lightboxImg, 'Gara+Hong+Hai+Auto');
      };
      lightboxModal.classList.remove('hidden');
      lightboxModal.classList.add('flex');
    }

    function closeLightbox() {
      lightboxModal.classList.add('hidden');
      lightboxModal.classList.remove('flex');
    }

    // 12. Chọn sẵn dịch vụ và cuộn tới Form báo giá
    function selectQuoteService(serviceName) {
      const selectEl = document.getElementById('serviceSelect');
      if (selectEl) {
        selectEl.value = serviceName;
      }
      const formSection = document.getElementById('bao-gia-form');
      if (formSection) {
        formSection.scrollIntoView({ behavior: 'smooth' });
        setTimeout(() => {
          const nameInput = document.getElementById('customerName');
          if (nameInput) nameInput.focus();
        }, 500);
      }
    }

    // 13. Tìm kiếm trực tiếp trên Header
    function setupSearch() {
      const input = document.getElementById('headerSearchInput');
      const form = document.getElementById('headerSearchForm');
      const box = document.getElementById('searchResultsBox');

      function performSearch(query) {
        const keyword = query.trim().toLowerCase();
        if (!keyword) {
          box.classList.add('hidden');
          box.innerHTML = '';
          return;
        }

        const matchedServices = SERVICES
          .map((s, idx) => ({ type: 'Dịch vụ', title: s.title, desc: s.shortDesc, idx }))
          .filter(item => item.title.toLowerCase().includes(keyword) || item.desc.toLowerCase().includes(keyword));

        const matchedNews = NEWS_ARTICLES
          .map((n, idx) => ({ type: 'Bài viết', title: n.title, desc: n.excerpt, idx }))
          .filter(item => item.title.toLowerCase().includes(keyword) || item.desc.toLowerCase().includes(keyword));

        const results = [...matchedServices, ...matchedNews];

        if (!results.length) {
          box.innerHTML = '<div class="p-3.5 text-xs text-slate-500">Không tìm thấy kết quả phù hợp. Hãy gọi <strong>0903.024.343</strong> để được tư vấn trực tiếp.</div>';
        } else {
          box.innerHTML = results.map(r => `
            <button
              type="button"
              onclick="${r.type === 'Dịch vụ' ? 'openServiceModal(' + r.idx + ')' : 'openArticleModal(' + r.idx + ')'}; document.getElementById('searchResultsBox').classList.add('hidden');"
              class="w-full text-left px-4 py-2.5 hover:bg-brand-light transition block"
            >
              <p class="text-[11px] font-bold text-brand-red uppercase">${r.type}</p>
              <p class="text-xs sm:text-sm font-bold text-brand-navy">${r.title}</p>
            </button>
          `).join('');
        }
        box.classList.remove('hidden');
      }

      input.addEventListener('input', (e) => performSearch(e.target.value));
      form.addEventListener('submit', (e) => {
        e.preventDefault();
        performSearch(input.value);
      });

      document.addEventListener('click', (e) => {
        if (!form.contains(e.target) && !box.contains(e.target)) {
          box.classList.add('hidden');
        }
      });
    }

    // 14. Khởi tạo toàn bộ sự kiện khi tải trang
    document.addEventListener('DOMContentLoaded', () => {
      renderServices();
      renderGallery();
      renderNews('all');
      setupSearch();
      startBannerAutoSlide();
      startLogoAutoSlide();

      // Điều khiển nút Banner
      document.getElementById('prevBannerBtn').addEventListener('click', () => {
        showBannerSlide(currentBannerIndex - 1);
        startBannerAutoSlide();
      });
      document.getElementById('nextBannerBtn').addEventListener('click', () => {
        showBannerSlide(currentBannerIndex + 1);
        startBannerAutoSlide();
      });
      document.querySelectorAll('.banner-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          showBannerSlide(parseInt(dot.dataset.index, 10));
          startBannerAutoSlide();
        });
      });

      // Lọc danh mục bài viết trang chủ
      document.querySelectorAll('.article-cat-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('.article-cat-btn').forEach(b => {
            b.classList.remove('bg-brand-navy', 'text-white');
            b.classList.add('bg-slate-100', 'text-slate-700');
          });
          btn.classList.remove('bg-slate-100', 'text-slate-700');
          btn.classList.add('bg-brand-navy', 'text-white');
          renderNews(btn.dataset.cat);
        });
      });

      // Menu Drawer điện thoại
      const mobileDrawer = document.getElementById('mobileDrawer');
      const mobileDrawerOverlay = document.getElementById('mobileDrawerOverlay');

      function openMobileMenu() {
        mobileDrawer.classList.remove('-translate-x-full');
        mobileDrawerOverlay.classList.remove('hidden');
      }
      function closeMobileMenu() {
        mobileDrawer.classList.add('-translate-x-full');
        mobileDrawerOverlay.classList.add('hidden');
      }

      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
      mobileDrawerOverlay.addEventListener('click', closeMobileMenu);
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', closeMobileMenu);
      });

      document.getElementById('mobileSubmenuToggle').addEventListener('click', () => {
        const sub = document.getElementById('mobileSubmenu');
        const icon = document.getElementById('mobileSubmenuIcon');
        sub.classList.toggle('hidden');
        icon.classList.toggle('rotate-180');
      });

      // Đóng Modal chi tiết & Lightbox
      document.getElementById('closeDetailModal').addEventListener('click', closeDetailModal);
      detailModal.addEventListener('click', (e) => {
        if (e.target === detailModal) closeDetailModal();
      });

      document.getElementById('closeLightboxBtn').addEventListener('click', closeLightbox);
      lightboxModal.addEventListener('click', (e) => {
        if (e.target === lightboxModal) closeLightbox();
      });

      // Xử lý Form yêu cầu báo giá trang chủ (không dùng alert)
      const toastModal = document.getElementById('toastModal');
      const toastMessage = document.getElementById('toastMessage');

      document.getElementById('quoteRequestForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('customerName').value.trim();
        const phone = document.getElementById('customerPhone').value.trim();
        const service = document.getElementById('serviceSelect').value;

        toastMessage.innerHTML = 'Cảm ơn <strong>' + name + '</strong> đã gửi yêu cầu báo giá dịch vụ <strong>' + service + '</strong>. Kỹ thuật viên Gara Hồng Hải Auto sẽ liên hệ qua số <strong>' + phone + '</strong> trong vòng 15 phút.';
        toastModal.classList.remove('hidden');
        toastModal.classList.add('flex');
        e.target.reset();
      });

      document.getElementById('closeToastBtn').addEventListener('click', () => {
        toastModal.classList.add('hidden');
        toastModal.classList.remove('flex');
      });
    });
  </script>
</body>
</html>
