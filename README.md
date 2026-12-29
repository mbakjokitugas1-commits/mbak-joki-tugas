[aplikasi_manajemen_toko_sembako.html](https://github.com/user-attachments/files/36952889/aplikasi_manajemen_toko_sembako.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KasirSembako - Manajemen Stok, Kas & Hutang</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        primary: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Inter', sans-serif; }
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        .tab-active { background-color: #ecfdf5; color: #059669; font-weight: 600; }
        .bottom-tab-active { color: #059669; font-weight: 600; }
        @media print { .no-print { display: none !important; } }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased">

    <div class="flex h-screen overflow-hidden">
        
        <!-- SIDEBAR DESKTOP -->
        <aside class="hidden md:flex md:flex-col w-64 bg-white border-r border-slate-200 z-20 no-print">
            <div class="p-6 flex items-center gap-3 border-b border-slate-100">
                <div class="w-10 h-10 rounded-xl bg-emerald-600 text-white flex items-center justify-center shadow-sm">
                    <i data-lucide="store" class="w-6 h-6"></i>
                </div>
                <div>
                    <h1 class="font-bold text-lg text-slate-800 leading-tight">TokoSembako</h1>
                    <p class="text-xs text-slate-500">Manajemen Pintar</p>
                </div>
            </div>

            <nav class="flex-1 p-4 space-y-1.5 overflow-y-auto">
                <button onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors tab-active">
                    <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
                    <span>Dashboard</span>
                </button>
                <button onclick="switchTab('stok')" id="nav-stok" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors">
                    <i data-lucide="package" class="w-5 h-5"></i>
                    <span>Stok Barang</span>
                    <span id="badge-stok-tipis" class="ml-auto hidden bg-rose-100 text-rose-600 text-xs font-semibold px-2 py-0.5 rounded-full">0</span>
                </button>
                <button onclick="switchTab('kas')" id="nav-kas" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors">
                    <i data-lucide="wallet" class="w-5 h-5"></i>
                    <span>Kas (Masuk/Keluar)</span>
                </button>
                <button onclick="switchTab('hutang')" id="nav-hutang" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors">
                    <i data-lucide="book-open-check" class="w-5 h-5"></i>
                    <span>Hutang Pelanggan</span>
                    <span id="badge-hutang" class="ml-auto hidden bg-amber-100 text-amber-700 text-xs font-semibold px-2 py-0.5 rounded-full">0</span>
                </button>
            </nav>

            <!-- Footer Data Actions -->
            <div class="p-4 border-t border-slate-100 space-y-2">
                <p class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider px-2">Cadangan Data</p>
                <button onclick="exportDataJSON()" class="w-full flex items-center gap-2 px-3 py-2 text-xs font-medium text-slate-600 bg-slate-50 hover:bg-slate-100 rounded-lg transition-colors">
                    <i data-lucide="download" class="w-4 h-4"></i> Export Backup (JSON)
                </button>
                <button onclick="exportStokCSV()" class="w-full flex items-center gap-2 px-3 py-2 text-xs font-medium text-slate-600 bg-slate-50 hover:bg-slate-100 rounded-lg transition-colors">
                    <i data-lucide="file-spreadsheet" class="w-4 h-4"></i> Export Stok (CSV)
                </button>
                <button onclick="confirmResetData()" class="w-full flex items-center gap-2 px-3 py-2 text-xs font-medium text-rose-600 hover:bg-rose-50 rounded-lg transition-colors">
                    <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Reset Data Contoh
                </button>
            </div>
        </aside>

        <!-- MAIN CONTENT WRAPPER -->
        <div class="flex-1 flex flex-col min-w-0 overflow-hidden">
            
            <!-- MOBILE HEADER -->
            <header class="md:hidden flex items-center justify-between px-4 py-3 bg-white border-b border-slate-200 z-20 no-print">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-lg bg-emerald-600 text-white flex items-center justify-center">
                        <i data-lucide="store" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h1 class="font-bold text-base text-slate-800 leading-none">TokoSembako</h1>
                        <p id="mobile-subtitle" class="text-[11px] text-slate-500 mt-0.5">Dashboard Ringkasan</p>
                    </div>
                </div>
                <button onclick="openModal('modal-settings')" class="p-2 text-slate-500 hover:bg-slate-100 rounded-lg" title="Pengaturan & Backup">
                    <i data-lucide="settings" class="w-5 h-5"></i>
                </button>
            </header>

            <!-- SCROLLABLE MAIN AREA -->
            <main class="flex-1 overflow-y-auto p-4 md:p-8 pb-24 md:pb-8">
                <div class="max-w-6xl mx-auto space-y-6">

                    <!-- ===================== TAB 1: DASHBOARD ===================== -->
                    <section id="tab-dashboard" class="space-y-6">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                            <div>
                                <h2 class="text-xl md:text-2xl font-bold text-slate-800">Ringkasan Toko</h2>
                                <p class="text-sm text-slate-500" id="current-date-display">Memuat tanggal...</p>
                            </div>
                            <div class="flex gap-2">
                                <button onclick="switchTab('kas'); openModal('modal-kas')" class="inline-flex items-center gap-1.5 px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium rounded-xl shadow-sm transition-colors">
                                    <i data-lucide="plus" class="w-4 h-4"></i> Catat Kas
                                </button>
                                <button onclick="switchTab('stok'); openModalStok()" class="inline-flex items-center gap-1.5 px-4 py-2 bg-white hover:bg-slate-50 text-slate-700 border border-slate-200 text-sm font-medium rounded-xl shadow-sm transition-colors">
                                    <i data-lucide="package-plus" class="w-4 h-4"></i> Barang Baru
                                </button>
                            </div>
                        </div>

                        <!-- Metric Cards Grid -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                            <!-- Pemasukan -->
                            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                                <div class="flex items-center justify-between">
                                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Total Pemasukan</span>
                                    <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                                        <i data-lucide="trending-up" class="w-5 h-5"></i>
                                    </div>
                                </div>
                                <p id="dash-pemasukan" class="text-2xl font-bold text-slate-800 mt-3">Rp 0</p>
                                <p class="text-xs text-emerald-600 mt-1 flex items-center gap-1">
                                    <i data-lucide="arrow-up-right" class="w-3.5 h-3.5"></i> Kas masuk tercatat
                                </p>
                            </div>

                            <!-- Pengeluaran -->
                            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                                <div class="flex items-center justify-between">
                                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Total Pengeluaran</span>
                                    <div class="w-9 h-9 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                                        <i data-lucide="trending-down" class="w-5 h-5"></i>
                                    </div>
                                </div>
                                <p id="dash-pengeluaran" class="text-2xl font-bold text-slate-800 mt-3">Rp 0</p>
                                <p class="text-xs text-rose-600 mt-1 flex items-center gap-1">
                                    <i data-lucide="arrow-down-right" class="w-3.5 h-3.5"></i> Belanja & operasional
                                </p>
                            </div>

                            <!-- Laba / Saldo Bersih -->
                            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                                <div class="flex items-center justify-between">
                                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Saldo / Laba Bersih</span>
                                    <div class="w-9 h-9 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center">
                                        <i data-lucide="wallet" class="w-5 h-5"></i>
                                    </div>
                                </div>
                                <p id="dash-saldo" class="text-2xl font-bold text-slate-800 mt-3">Rp 0</p>
                                <p class="text-xs text-slate-500 mt-1">Pemasukan - Pengeluaran</p>
                            </div>

                            <!-- Hutang Belum Lunas -->
                            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm cursor-pointer hover:border-amber-300 transition-colors" onclick="switchTab('hutang')">
                                <div class="flex items-center justify-between">
                                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Piutang / Hutang</span>
                                    <div class="w-9 h-9 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center">
                                        <i data-lucide="users" class="w-5 h-5"></i>
                                    </div>
                                </div>
                                <p id="dash-hutang" class="text-2xl font-bold text-amber-600 mt-3">Rp 0</p>
                                <p id="dash-hutang-count" class="text-xs text-slate-500 mt-1">0 pelanggan belum lunas</p>
                            </div>
                        </div>

                        <!-- Two Columns: Stok Menipis & Transaksi Terakhir -->
                        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                            <!-- Notifikasi Stok Menipis -->
                            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                                <div class="p-5 border-b border-slate-100 flex items-center justify-between">
                                    <div class="flex items-center gap-2">
                                        <div class="w-8 h-8 rounded-lg bg-rose-100 text-rose-600 flex items-center justify-center">
                                            <i data-lucide="alert-triangle" class="w-4 h-4"></i>
                                        </div>
                                        <div>
                                            <h3 class="font-bold text-slate-800 text-sm">Peringatan Stok Menipis / Habis</h3>
                                            <p class="text-xs text-slate-500">Barang di bawah batas minimum</p>
                                        </div>
                                    </div>
                                    <button onclick="switchTab('stok')" class="text-xs font-semibold text-emerald-600 hover:underline">Lihat Semua</button>
                                </div>
                                <div id="dash-low-stock-list" class="divide-y divide-slate-100 flex-1 overflow-y-auto max-h-80">
                                    <!-- Injected by JS -->
                                </div>
                            </div>

                            <!-- Transaksi Kas Terakhir -->
                            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                                <div class="p-5 border-b border-slate-100 flex items-center justify-between">
                                    <div class="flex items-center gap-2">
                                        <div class="w-8 h-8 rounded-lg bg-slate-100 text-slate-600 flex items-center justify-center">
                                            <i data-lucide="history" class="w-4 h-4"></i>
                                        </div>
                                        <div>
                                            <h3 class="font-bold text-slate-800 text-sm">Transaksi Kas Terbaru</h3>
                                            <p class="text-xs text-slate-500">5 aktivitas terakhir</p>
                                        </div>
                                    </div>
                                    <button onclick="switchTab('kas')" class="text-xs font-semibold text-emerald-600 hover:underline">Lihat Semua</button>
                                </div>
                                <div id="dash-recent-kas" class="divide-y divide-slate-100 flex-1 overflow-y-auto max-h-80">
                                    <!-- Injected by JS -->
                                </div>
                            </div>
                        </div>
                    </section>

                    <!-- ===================== TAB 2: STOK BARANG ===================== -->
                    <section id="tab-stok" class="hidden space-y-5">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div>
                                <h2 class="text-xl md:text-2xl font-bold text-slate-800">Manajemen Stok Barang</h2>
                                <p class="text-sm text-slate-500">Gunakan tombol <strong class="text-slate-700">+</strong> dan <strong class="text-slate-700">-</strong> untuk penyesuaian stok cepat.</p>
                            </div>
                            <button onclick="openModalStok()" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium rounded-xl shadow-sm transition-colors">
                                <i data-lucide="plus" class="w-4 h-4"></i> Tambah Barang Baru
                            </button>
                        </div>

                        <!-- Search & Filter Bar -->
                        <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <div class="relative">
                                <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                                <input type="text" id="search-stok" oninput="renderStok()" placeholder="Cari nama barang..." class="w-full pl-10 pr-4 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                            </div>
                            <select id="filter-kategori-stok" onchange="renderStok()" class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                                <option value="Semua">Semua Kategori</option>
                                <option value="Beras & Bijian">Beras & Bijian</option>
                                <option value="Minyak & Lemak">Minyak & Lemak</option>
                                <option value="Gula & Pemanis">Gula & Pemanis</option>
                                <option value="Telur & Protein">Telur & Protein</option>
                                <option value="Mie & Makanan Instan">Mie & Makanan Instan</option>
                                <option value="Tepung & Bahan Kue">Tepung & Bahan Kue</option>
                                <option value="Bumbu Dapur">Bumbu Dapur</option>
                                <option value="Minuman">Minuman</option>
                                <option value="Lain-lain">Lain-lain</option>
                            </select>
                            <select id="filter-status-stok" onchange="renderStok()" class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                                <option value="Semua">Semua Status Stok</option>
                                <option value="Aman">Aman</option>
                                <option value="Menipis">Menipis (Perlu Restok)</option>
                                <option value="Habis">Habis (0)</option>
                            </select>
                        </div>

                        <!-- Table Container -->
                        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                            <div class="overflow-x-auto">
                                <table class="w-full text-left border-collapse">
                                    <thead>
                                        <tr class="bg-slate-50 border-b border-slate-200 text-xs uppercase tracking-wider text-slate-500">
                                            <th class="px-5 py-3.5 font-semibold">Nama Barang & Kategori</th>
                                            <th class="px-4 py-3.5 font-semibold text-right">Harga Beli</th>
                                            <th class="px-4 py-3.5 font-semibold text-right">Harga Jual</th>
                                            <th class="px-4 py-3.5 font-semibold text-center">Stok Saat Ini</th>
                                            <th class="px-4 py-3.5 font-semibold text-center">Status</th>
                                            <th class="px-5 py-3.5 font-semibold text-right">Aksi</th>
                                        </tr>
                                    </thead>
                                    <tbody id="table-stok-body" class="divide-y divide-slate-100 text-sm">
                                        <!-- Injected by JS -->
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </section>

                    <!-- ===================== TAB 3: KAS (PEMASUKAN & PENGELUARAN) ===================== -->
                    <section id="tab-kas" class="hidden space-y-5">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div>
                                <h2 class="text-xl md:text-2xl font-bold text-slate-800">Kas Toko (Pemasukan & Pengeluaran)</h2>
                                <p class="text-sm text-slate-500">Catat penjualan harian, belanja kulakan, listrik, dan operasional.</p>
                            </div>
                            <button onclick="openModalKas()" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium rounded-xl shadow-sm transition-colors">
                                <i data-lucide="plus" class="w-4 h-4"></i> Catat Transaksi Baru
                            </button>
                        </div>

                        <!-- Mini Summary Cards -->
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div class="bg-emerald-50 border border-emerald-100 p-4 rounded-2xl">
                                <p class="text-xs font-semibold text-emerald-700 uppercase">Total Pemasukan</p>
                                <p id="kas-summary-masuk" class="text-xl font-bold text-emerald-800 mt-1">Rp 0</p>
                            </div>
                            <div class="bg-rose-50 border border-rose-100 p-4 rounded-2xl">
                                <p class="text-xs font-semibold text-rose-700 uppercase">Total Pengeluaran</p>
                                <p id="kas-summary-keluar" class="text-xl font-bold text-rose-800 mt-1">Rp 0</p>
                            </div>
                            <div class="bg-white border border-slate-200 p-4 rounded-2xl">
                                <p class="text-xs font-semibold text-slate-500 uppercase">Saldo Bersih</p>
                                <p id="kas-summary-saldo" class="text-xl font-bold text-slate-800 mt-1">Rp 0</p>
                            </div>
                        </div>

                        <!-- Filter Jenis -->
                        <div class="flex flex-wrap items-center gap-2">
                            <button onclick="setFilterKas('Semua')" id="filter-kas-Semua" class="filter-kas-btn px-4 py-1.5 rounded-full text-sm font-medium bg-slate-800 text-white transition-colors">Semua</button>
                            <button onclick="setFilterKas('Pemasukan')" id="filter-kas-Pemasukan" class="filter-kas-btn px-4 py-1.5 rounded-full text-sm font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 transition-colors">Pemasukan</button>
                            <button onclick="setFilterKas('Pengeluaran')" id="filter-kas-Pengeluaran" class="filter-kas-btn px-4 py-1.5 rounded-full text-sm font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 transition-colors">Pengeluaran</button>
                        </div>

                        <!-- Table Kas -->
                        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                            <div class="overflow-x-auto">
                                <table class="w-full text-left border-collapse">
                                    <thead>
                                        <tr class="bg-slate-50 border-b border-slate-200 text-xs uppercase tracking-wider text-slate-500">
                                            <th class="px-5 py-3.5 font-semibold">Tanggal</th>
                                            <th class="px-4 py-3.5 font-semibold">Jenis & Kategori</th>
                                            <th class="px-4 py-3.5 font-semibold">Keterangan</th>
                                            <th class="px-4 py-3.5 font-semibold text-right">Nominal</th>
                                            <th class="px-5 py-3.5 font-semibold text-right">Aksi</th>
                                        </tr>
                                    </thead>
                                    <tbody id="table-kas-body" class="divide-y divide-slate-100 text-sm">
                                        <!-- Injected by JS -->
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </section>

                    <!-- ===================== TAB 4: HUTANG PELANGGAN ===================== -->
                    <section id="tab-hutang" class="hidden space-y-5">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div>
                                <h2 class="text-xl md:text-2xl font-bold text-slate-800">Buku Hutang / Bon Pelanggan</h2>
                                <p class="text-sm text-slate-500">Pembayaran hutang dapat otomatis dicatat sebagai Pemasukan Kas.</p>
                            </div>
                            <button onclick="openModalHutang()" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 bg-amber-500 hover:bg-amber-600 text-white text-sm font-medium rounded-xl shadow-sm transition-colors">
                                <i data-lucide="plus" class="w-4 h-4"></i> Catat Hutang Baru
                            </button>
                        </div>

                        <!-- Banner Total Piutang -->
                        <div class="bg-gradient-to-r from-amber-500 to-orange-500 rounded-2xl p-6 text-white shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div>
                                <p class="text-amber-100 text-xs font-semibold uppercase tracking-wider">Total Piutang Belum Terbayar</p>
                                <p id="hutang-total-sisa" class="text-3xl font-bold mt-1">Rp 0</p>
                            </div>
                            <div class="flex gap-2">
                                <button onclick="setFilterHutang('Belum Lunas')" id="filter-hutang-Belum Lunas" class="filter-hutang-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-amber-700 shadow-sm">Belum Lunas</button>
                                <button onclick="setFilterHutang('Lunas')" id="filter-hutang-Lunas" class="filter-hutang-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-amber-600/50 text-white hover:bg-amber-600">Lunas</button>
                                <button onclick="setFilterHutang('Semua')" id="filter-hutang-Semua" class="filter-hutang-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-amber-600/50 text-white hover:bg-amber-600">Semua</button>
                            </div>
                        </div>

                        <!-- List / Cards Hutang -->
                        <div id="list-hutang-container" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <!-- Injected by JS -->
                        </div>
                    </section>

                </div>
            </main>
        </div>
    </div>

    <!-- MOBILE BOTTOM NAVIGATION -->
    <nav class="md:hidden fixed bottom-0 inset-x-0 bg-white border-t border-slate-200 flex justify-around items-center py-2 px-1 z-30 no-print">
        <button onclick="switchTab('dashboard')" id="mnav-dashboard" class="mnav-btn flex flex-col items-center gap-1 px-3 py-1 text-xs text-slate-500 bottom-tab-active">
            <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
            <span>Beranda</span>
        </button>
        <button onclick="switchTab('stok')" id="mnav-stok" class="mnav-btn flex flex-col items-center gap-1 px-3 py-1 text-xs text-slate-500">
            <i data-lucide="package" class="w-5 h-5"></i>
            <span>Stok</span>
        </button>
        <button onclick="switchTab('kas')" id="mnav-kas" class="mnav-btn flex flex-col items-center gap-1 px-3 py-1 text-xs text-slate-500">
            <i data-lucide="wallet" class="w-5 h-5"></i>
            <span>Kas</span>
        </button>
        <button onclick="switchTab('hutang')" id="mnav-hutang" class="mnav-btn flex flex-col items-center gap-1 px-3 py-1 text-xs text-slate-500">
            <i data-lucide="book-open-check" class="w-5 h-5"></i>
            <span>Hutang</span>
        </button>
    </nav>

    <!-- ===================== MODALS ===================== -->

    <!-- 1. Modal Tambah/Edit Barang -->
    <div id="modal-stok" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-lg overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
                <h3 id="modal-stok-title" class="font-bold text-slate-800">Tambah Barang Baru</h3>
                <button onclick="closeModal('modal-stok')" class="text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <form id="form-stok" onsubmit="saveStok(event)" class="p-6 space-y-4">
                <input type="hidden" id="stok-id">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Barang *</label>
                    <input type="text" id="stok-nama" required placeholder="Contoh: Beras Ramos 5kg" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Kategori</label>
                        <select id="stok-kategori" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                            <option value="Beras & Bijian">Beras & Bijian</option>
                            <option value="Minyak & Lemak">Minyak & Lemak</option>
                            <option value="Gula & Pemanis">Gula & Pemanis</option>
                            <option value="Telur & Protein">Telur & Protein</option>
                            <option value="Mie & Makanan Instan">Mie & Makanan Instan</option>
                            <option value="Tepung & Bahan Kue">Tepung & Bahan Kue</option>
                            <option value="Bumbu Dapur">Bumbu Dapur</option>
                            <option value="Minuman">Minuman</option>
                            <option value="Lain-lain">Lain-lain</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Satuan *</label>
                        <input type="text" id="stok-satuan" required placeholder="kg / liter / pcs / dus" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Harga Beli (Rp) *</label>
                        <input type="number" id="stok-beli" required min="0" placeholder="60000" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Harga Jual (Rp) *</label>
                        <input type="number" id="stok-jual" required min="0" placeholder="68000" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Stok Saat Ini *</label>
                        <input type="number" id="stok-jumlah" required min="0" value="0" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Batas Stok Minimum *</label>
                        <input type="number" id="stok-min" required min="1" value="10" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                    </div>
                </div>
                <div class="pt-3 flex justify-end gap-2">
                    <button type="button" onclick="closeModal('modal-stok')" class="px-4 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 rounded-xl">Batal</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl shadow-sm">Simpan Barang</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 2. Modal Catat Kas -->
    <div id="modal-kas" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-md overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
                <h3 class="font-bold text-slate-800">Catat Transaksi Kas</h3>
                <button onclick="closeModal('modal-kas')" class="text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <form id="form-kas" onsubmit="saveKas(event)" class="p-6 space-y-4">
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Jenis Transaksi *</label>
                        <select id="kas-jenis" onchange="updateKategoriKasOptions()" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                            <option value="Pemasukan">Pemasukan (+)</option>
                            <option value="Pengeluaran">Pengeluaran (-)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Tanggal *</label>
                        <input type="date" id="kas-tanggal" required class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Kategori</label>
                    <select id="kas-kategori" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                        <!-- Dynamic options -->
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nominal (Rp) *</label>
                    <input type="number" id="kas-nominal" required min="1" placeholder="Contoh: 150000" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Keterangan *</label>
                    <textarea id="kas-keterangan" rows="2" required placeholder="Contoh: Penjualan sembako pagi / Bayar listrik toko" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500"></textarea>
                </div>
                <div class="pt-2 flex justify-end gap-2">
                    <button type="button" onclick="closeModal('modal-kas')" class="px-4 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 rounded-xl">Batal</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl shadow-sm">Simpan Transaksi</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 3. Modal Tambah Hutang -->
    <div id="modal-hutang" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-md overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
                <h3 class="font-bold text-slate-800">Catat Hutang Pelanggan</h3>
                <button onclick="closeModal('modal-hutang')" class="text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <form id="form-hutang" onsubmit="saveHutang(event)" class="p-6 space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Pelanggan *</label>
                    <input type="text" id="hutang-nama" required placeholder="Contoh: Ibu Siti / Pak Budi" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">No. HP / WhatsApp (Opsional)</label>
                    <input type="tel" id="hutang-hp" placeholder="Contoh: 08123456789" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Daftar Barang / Keterangan *</label>
                    <textarea id="hutang-ket" rows="2" required placeholder="Contoh: Beras 5kg, Minyak 2L, Gula 1kg" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500"></textarea>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nominal Hutang (Rp) *</label>
                    <input type="number" id="hutang-nominal" required min="1" placeholder="125000" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Tanggal Hutang *</label>
                        <input type="date" id="hutang-tanggal" required class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Jatuh Tempo (Opsional)</label>
                        <input type="date" id="hutang-tempo" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500">
                    </div>
                </div>
                <div class="pt-2 flex justify-end gap-2">
                    <button type="button" onclick="closeModal('modal-hutang')" class="px-4 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 rounded-xl">Batal</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium bg-amber-500 hover:bg-amber-600 text-white rounded-xl shadow-sm">Simpan Hutang</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 4. Modal Bayar / Cicil Hutang -->
    <div id="modal-bayar-hutang" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-md overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
                <h3 class="font-bold text-slate-800">Bayar / Cicil Hutang</h3>
                <button onclick="closeModal('modal-bayar-hutang')" class="text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <form id="form-bayar-hutang" onsubmit="prosesBayarHutang(event)" class="p-6 space-y-4">
                <input type="hidden" id="bayar-hutang-id">
                <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200">
                    <p class="text-xs text-slate-500">Pelanggan</p>
                    <p id="bayar-hutang-nama" class="font-bold text-slate-800">-</p>
                    <div class="flex justify-between items-center mt-2 pt-2 border-t border-slate-200">
                        <span class="text-xs text-slate-500">Sisa Hutang Saat Ini:</span>
                        <span id="bayar-hutang-sisa-label" class="font-bold text-amber-600">Rp 0</span>
                    </div>
                </div>
                <div>
                    <div class="flex justify-between items-center mb-1">
                        <label class="block text-xs font-semibold text-slate-600">Jumlah Bayar (Rp) *</label>
                        <button type="button" onclick="isiLunas()" class="text-xs font-semibold text-emerald-600 hover:underline">Bayar Lunas</button>
                    </div>
                    <input type="number" id="bayar-nominal" required min="1" class="w-full px-3.5 py-2 text-sm border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500">
                </div>
                <label class="flex items-start gap-2.5 p-3 bg-emerald-50 border border-emerald-100 rounded-xl cursor-pointer">
                    <input type="checkbox" id="bayar-masuk-kas" checked class="mt-0.5 w-4 h-4 text-emerald-600 rounded focus:ring-emerald-500">
                    <span class="text-xs text-emerald-800 leading-relaxed">
                        <strong>Otomatis catat ke Kas Toko</strong> sebagai Pemasukan (Kategori: Pembayaran Hutang).
                    </span>
                </label>
                <div class="pt-2 flex justify-end gap-2">
                    <button type="button" onclick="closeModal('modal-bayar-hutang')" class="px-4 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 rounded-xl">Batal</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl shadow-sm">Konfirmasi Bayar</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 5. Modal Pengaturan & Backup (Mobile) -->
    <div id="modal-settings" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-sm overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
                <h3 class="font-bold text-slate-800">Backup & Data</h3>
                <button onclick="closeModal('modal-settings')" class="text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div class="p-6 space-y-3">
                <button onclick="exportDataJSON(); closeModal('modal-settings')" class="w-full flex items-center justify-center gap-2 px-4 py-3 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl">
                    <i data-lucide="download" class="w-4 h-4"></i> Export Backup Data (JSON)
                </button>
                <button onclick="exportStokCSV(); closeModal('modal-settings')" class="w-full flex items-center justify-center gap-2 px-4 py-3 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl">
                    <i data-lucide="file-spreadsheet" class="w-4 h-4"></i> Export Stok Barang (CSV)
                </button>
                <button onclick="confirmResetData(); closeModal('modal-settings')" class="w-full flex items-center justify-center gap-2 px-4 py-3 text-sm font-medium text-rose-600 bg-rose-50 hover:bg-rose-100 rounded-xl">
                    <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Reset ke Data Contoh
                </button>
            </div>
        </div>
    </div>

    <!-- TOAST NOTIFICATION -->
    <div id="toast" class="fixed top-5 right-5 z-[60] transform transition-all duration-300 translate-y-[-100px] opacity-0 pointer-events-none">
        <div class="bg-slate-800 text-white px-4 py-3 rounded-xl shadow-lg flex items-center gap-2.5 text-sm font-medium">
            <i data-lucide="check-circle" class="w-4 h-4 text-emerald-400"></i>
            <span id="toast-message">Berhasil disimpan</span>
        </div>
    </div>

    <script>
        // ==================== DATA AWAL (MOCK DATA) ====================
        const DEFAULT_STOK = [
            { id: 'BRG-1', nama: 'Beras Ramos 5kg', kategori: 'Beras & Bijian', hargaBeli: 62000, hargaJual: 70000, stok: 25, satuan: 'karung', minStok: 10 },
            { id: 'BRG-2', nama: 'Minyak Goreng 2L', kategori: 'Minyak & Lemak', hargaBeli: 31000, hargaJual: 35000, stok: 8, satuan: 'pouch', minStok: 12 },
            { id: 'BRG-3', nama: 'Gula Pasir 1kg', kategori: 'Gula & Pemanis', hargaBeli: 15500, hargaJual: 17500, stok: 18, satuan: 'kg', minStok: 10 },
            { id: 'BRG-4', nama: 'Telur Ayam 1kg', kategori: 'Telur & Protein', hargaBeli: 25000, hargaJual: 28000, stok: 5, satuan: 'kg', minStok: 8 },
            { id: 'BRG-5', nama: 'Mie Instan Goreng (Dus)', kategori: 'Mie & Makanan Instan', hargaBeli: 112000, hargaJual: 122000, stok: 0, satuan: 'dus', minStok: 5 },
            { id: 'BRG-6', nama: 'Tepung Terigu 1kg', kategori: 'Tepung & Bahan Kue', hargaBeli: 11000, hargaJual: 13000, stok: 14, satuan: 'kg', minStok: 10 },
            { id: 'BRG-7', nama: 'Kecap Manis 550ml', kategori: 'Bumbu Dapur', hargaBeli: 18500, hargaJual: 22000, stok: 7, satuan: 'pouch', minStok: 10 },
        ];

        const todayStr = new Date().toISOString().split('T')[0];

        const DEFAULT_KAS = [
            { id: 'KAS-1', tanggal: todayStr, jenis: 'Pemasukan', kategori: 'Penjualan Harian', keterangan: 'Hasil penjualan sembako shift pagi', nominal: 850000 },
            { id: 'KAS-2', tanggal: todayStr, jenis: 'Pengeluaran', kategori: 'Restok Barang', keterangan: 'Kulakan Beras Ramos 10 karung', nominal: 620000 },
            { id: 'KAS-3', tanggal: todayStr, jenis: 'Pemasukan', kategori: 'Penjualan Harian', keterangan: 'Penjualan eceran sore', nominal: 420000 },
            { id: 'KAS-4', tanggal: todayStr, jenis: 'Pengeluaran', kategori: 'Listrik/Air', keterangan: 'Token listrik toko bulanan', nominal: 150000 },
        ];

        const DEFAULT_HUTANG = [
            { id: 'HTG-1', nama: 'Ibu Siti Aminah', hp: '081234567890', keterangan: 'Beras Ramos 5kg (1), Minyak Goreng 2L (1)', total: 105000, sisa: 55000, tanggal: todayStr, tempo: '', status: 'Belum Lunas' },
            { id: 'HTG-2', nama: 'Pak Hendra (Warung Kopi)', hp: '08567891234', keterangan: 'Gula Pasir 3kg, Mie Instan 1 dus', total: 174500, sisa: 174500, tanggal: todayStr, tempo: '', status: 'Belum Lunas' },
            { id: 'HTG-3', nama: 'Bu Rina', hp: '', keterangan: 'Telur 1kg, Kecap Manis 1', total: 50000, sisa: 0, tanggal: todayStr, tempo: '', status: 'Lunas' },
        ];

        // ==================== STATE MANAGEMENT ====================
        let dataStok = [];
        let dataKas = [];
        let dataHutang = [];
        let filterKasJenis = 'Semua';
        let filterHutangStatus = 'Belum Lunas';

        function loadData() {
            const savedStok = localStorage.getItem('toko_sembako_stok');
            const savedKas = localStorage.getItem('toko_sembako_kas');
            const savedHutang = localStorage.getItem('toko_sembako_hutang');

            dataStok = savedStok ? JSON.parse(savedStok) : [...DEFAULT_STOK];
            dataKas = savedKas ? JSON.parse(savedKas) : [...DEFAULT_KAS];
            dataHutang = savedHutang ? JSON.parse(savedHutang) : [...DEFAULT_HUTANG];
        }

        function saveData() {
            localStorage.setItem('toko_sembako_stok', JSON.stringify(dataStok));
            localStorage.setItem('toko_sembako_kas', JSON.stringify(dataKas));
            localStorage.setItem('toko_sembako_hutang', JSON.stringify(dataHutang));
            updateBadges();
        }

        // ==================== UTILITIES ====================
        function formatRupiah(angka) {
            return new Intl.NumberFormat('id-ID', {
                style: 'currency',
                currency: 'IDR',
                minimumFractionDigits: 0,
                maximumFractionDigits: 0
            }).format(angka || 0);
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('translate-y-[-100px]', 'opacity-0');
            setTimeout(() => {
                toast.classList.add('translate-y-[-100px]', 'opacity-0');
            }, 2600);
        }

        function openModal(id) {
            const modal = document.getElementById(id);
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal(id) {
            const modal = document.getElementById(id);
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // ==================== NAVIGATION ====================
        function switchTab(tabName) {
            const tabs = ['dashboard', 'stok', 'kas', 'hutang'];
            const titles = {
                dashboard: 'Dashboard Ringkasan',
                stok: 'Manajemen Stok Barang',
                kas: 'Kas (Masuk & Keluar)',
                hutang: 'Hutang Pelanggan'
            };

            tabs.forEach(t => {
                document.getElementById(`tab-${t}`).classList.add('hidden');
                const deskBtn = document.getElementById(`nav-${t}`);
                const mobBtn = document.getElementById(`mnav-${t}`);
                if (deskBtn) deskBtn.classList.remove('tab-active');
                if (mobBtn) mobBtn.classList.remove('bottom-tab-active');
            });

            document.getElementById(`tab-${tabName}`).classList.remove('hidden');
            const activeDesk = document.getElementById(`nav-${tabName}`);
            const activeMob = document.getElementById(`mnav-${tabName}`);
            if (activeDesk) activeDesk.classList.add('tab-active');
            if (activeMob) activeMob.classList.add('bottom-tab-active');

            document.getElementById('mobile-subtitle').textContent = titles[tabName];

            if (tabName === 'dashboard') renderDashboard();
            if (tabName === 'stok') renderStok();
            if (tabName === 'kas') renderKas();
            if (tabName === 'hutang') renderHutang();

            lucide.createIcons();
        }

        function updateBadges() {
            const lowStockCount = dataStok.filter(b => b.stok <= b.minStok).length;
            const badgeStok = document.getElementById('badge-stok-tipis');
            if (lowStockCount > 0) {
                badgeStok.textContent = lowStockCount;
                badgeStok.classList.remove('hidden');
            } else {
                badgeStok.classList.add('hidden');
            }

            const hutangCount = dataHutang.filter(h => h.sisa > 0).length;
            const badgeHutang = document.getElementById('badge-hutang');
            if (hutangCount > 0) {
                badgeHutang.textContent = hutangCount;
                badgeHutang.classList.remove('hidden');
            } else {
                badgeHutang.classList.add('hidden');
            }
        }

        // ==================== DASHBOARD ====================
        function renderDashboard() {
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            document.getElementById('current-date-display').textContent = new Date().toLocaleDateString('id-ID', options);

            const totalMasuk = dataKas.filter(k => k.jenis === 'Pemasukan').reduce((sum, k) => sum + Number(k.nominal), 0);
            const totalKeluar = dataKas.filter(k => k.jenis === 'Pengeluaran').reduce((sum, k) => sum + Number(k.nominal), 0);
            const saldo = totalMasuk - totalKeluar;
            const totalHutang = dataHutang.reduce((sum, h) => sum + Number(h.sisa), 0);
            const countHutang = dataHutang.filter(h => h.sisa > 0).length;

            document.getElementById('dash-pemasukan').textContent = formatRupiah(totalMasuk);
            document.getElementById('dash-pengeluaran').textContent = formatRupiah(totalKeluar);
            document.getElementById('dash-saldo').textContent = formatRupiah(saldo);
            document.getElementById('dash-hutang').textContent = formatRupiah(totalHutang);
            document.getElementById('dash-hutang-count').textContent = `${countHutang} pelanggan belum lunas`;

            // Low Stock List
            const lowItems = dataStok.filter(b => b.stok <= b.minStok).sort((a, b) => a.stok - b.stok);
            const lowListEl = document.getElementById('dash-low-stock-list');
            if (lowItems.length === 0) {
                lowListEl.innerHTML = `<div class="p-8 text-center text-slate-400 text-sm">Semua stok barang dalam kondisi aman 👍</div>`;
            } else {
                lowListEl.innerHTML = lowItems.map(item => `
                    <div class="px-5 py-3.5 flex items-center justify-between hover:bg-slate-50">
                        <div>
                            <p class="font-semibold text-sm text-slate-800">${item.nama}</p>
                            <p class="text-xs text-slate-500">Min: ${item.minStok} ${item.satuan}</p>
                        </div>
                        <div class="flex items-center gap-3">
                            <span class="px-2.5 py-1 rounded-full text-xs font-bold ${item.stok === 0 ? 'bg-rose-100 text-rose-700' : 'bg-amber-100 text-amber-700'}">
                                ${item.stok === 0 ? 'Habis' : `Sisa ${item.stok}`}
                            </span>
                            <button onclick="ubahStokCepat('${item.id}', 1)" class="w-7 h-7 rounded-lg bg-emerald-50 text-emerald-600 hover:bg-emerald-100 flex items-center justify-center font-bold" title="Tambah 1 stok">+</button>
                        </div>
                    </div>
                `).join('');
            }

            // Recent Kas List
            const recentKas = [...dataKas].reverse().slice(0, 5);
            const kasListEl = document.getElementById('dash-recent-kas');
            if (recentKas.length === 0) {
                kasListEl.innerHTML = `<div class="p-8 text-center text-slate-400 text-sm">Belum ada transaksi kas tercatat.</div>`;
            } else {
                kasListEl.innerHTML = recentKas.map(k => `
                    <div class="px-5 py-3.5 flex items-center justify-between hover:bg-slate-50">
                        <div class="min-w-0 pr-3">
                            <p class="font-semibold text-sm text-slate-800 truncate">${k.keterangan}</p>
                            <p class="text-xs text-slate-500">${k.tanggal} • ${k.kategori}</p>
                        </div>
                        <span class="font-bold text-sm whitespace-nowrap ${k.jenis === 'Pemasukan' ? 'text-emerald-600' : 'text-rose-600'}">
                            ${k.jenis === 'Pemasukan' ? '+' : '-'}${formatRupiah(k.nominal)}
                        </span>
                    </div>
                `).join('');
            }
        }

        // ==================== MANAJEMEN STOK ====================
        function renderStok() {
            const q = document.getElementById('search-stok').value.toLowerCase();
            const kat = document.getElementById('filter-kategori-stok').value;
            const statusFilter = document.getElementById('filter-status-stok').value;

            const filtered = dataStok.filter(item => {
                const matchText = item.nama.toLowerCase().includes(q) || item.kategori.toLowerCase().includes(q);
                const matchKat = kat === 'Semua' || item.kategori === kat;
                let status = 'Aman';
                if (item.stok === 0) status = 'Habis';
                else if (item.stok <= item.minStok) status = 'Menipis';
                const matchStatus = statusFilter === 'Semua' || status === statusFilter;
                return matchText && matchKat && matchStatus;
            });

            const tbody = document.getElementById('table-stok-body');
            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="6" class="px-5 py-10 text-center text-slate-400">Barang tidak ditemukan.</td></tr>`;
                return;
            }

            tbody.innerHTML = filtered.map(item => {
                let badge = `<span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-700">Aman</span>`;
                if (item.stok === 0) badge = `<span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-rose-100 text-rose-700">Habis</span>`;
                else if (item.stok <= item.minStok) badge = `<span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-amber-100 text-amber-700">Menipis</span>`;

                return `
                    <tr class="hover:bg-slate-50/80 transition-colors">
                        <td class="px-5 py-3.5">
                            <p class="font-semibold text-slate-800">${item.nama}</p>
                            <p class="text-xs text-slate-500">${item.kategori} • Min: ${item.minStok} ${item.satuan}</p>
                        </td>
                        <td class="px-4 py-3.5 text-right text-slate-600">${formatRupiah(item.hargaBeli)}</td>
                        <td class="px-4 py-3.5 text-right font-semibold text-slate-800">${formatRupiah(item.hargaJual)}</td>
                        <td class="px-4 py-3.5">
                            <div class="flex items-center justify-center gap-2">
                                <button onclick="ubahStokCepat('${item.id}', -1)" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-rose-100 hover:text-rose-600 text-slate-700 font-bold flex items-center justify-center transition-colors">-</button>
                                <div class="min-w-[60px] text-center">
                                    <span class="font-bold text-slate-800">${item.stok}</span>
                                    <span class="text-xs text-slate-500 block leading-none">${item.satuan}</span>
                                </div>
                                <button onclick="ubahStokCepat('${item.id}', 1)" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-emerald-100 hover:text-emerald-600 text-slate-700 font-bold flex items-center justify-center transition-colors">+</button>
                            </div>
                        </td>
                        <td class="px-4 py-3.5 text-center">${badge}</td>
                        <td class="px-5 py-3.5 text-right whitespace-nowrap">
                            <button onclick="openModalStok('${item.id}')" class="p-2 text-slate-400 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-colors" title="Edit">
                                <i data-lucide="pencil" class="w-4 h-4"></i>
                            </button>
                            <button onclick="hapusStok('${item.id}')" class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-colors" title="Hapus">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');
            lucide.createIcons();
        }

        function ubahStokCepat(id, delta) {
            const idx = dataStok.findIndex(b => b.id === id);
            if (idx === -1) return;
            const newStok = Math.max(0, dataStok[idx].stok + delta);
            dataStok[idx].stok = newStok;
            saveData();
            renderStok();
            renderDashboard();
        }

        function openModalStok(id = null) {
            const form = document.getElementById('form-stok');
            form.reset();
            if (id) {
                const item = dataStok.find(b => b.id === id);
                document.getElementById('modal-stok-title').textContent = 'Edit Barang';
                document.getElementById('stok-id').value = item.id;
                document.getElementById('stok-nama').value = item.nama;
                document.getElementById('stok-kategori').value = item.kategori;
                document.getElementById('stok-satuan').value = item.satuan;
                document.getElementById('stok-beli').value = item.hargaBeli;
                document.getElementById('stok-jual').value = item.hargaJual;
                document.getElementById('stok-jumlah').value = item.stok;
                document.getElementById('stok-min').value = item.minStok;
            } else {
                document.getElementById('modal-stok-title').textContent = 'Tambah Barang Baru';
                document.getElementById('stok-id').value = '';
                document.getElementById('stok-min').value = 10;
            }
            openModal('modal-stok');
        }

        function saveStok(e) {
            e.preventDefault();
            const id = document.getElementById('stok-id').value;
            const payload = {
                id: id || 'BRG-' + Date.now(),
                nama: document.getElementById('stok-nama').value.trim(),
                kategori: document.getElementById('stok-kategori').value,
                satuan: document.getElementById('stok-satuan').value.trim(),
                hargaBeli: Number(document.getElementById('stok-beli').value),
                hargaJual: Number(document.getElementById('stok-jual').value),
                stok: Number(document.getElementById('stok-jumlah').value),
                minStok: Number(document.getElementById('stok-min').value),
            };

            if (id) {
                const idx = dataStok.findIndex(b => b.id === id);
                dataStok[idx] = payload;
                showToast('Data barang berhasil diperbarui');
            } else {
                dataStok.unshift(payload);
                showToast('Barang baru berhasil ditambahkan');
            }

            saveData();
            closeModal('modal-stok');
            renderStok();
            renderDashboard();
        }

        function hapusStok(id) {
            if (!confirm('Yakin ingin menghapus barang ini dari daftar stok?')) return;
            dataStok = dataStok.filter(b => b.id !== id);
            saveData();
            renderStok();
            renderDashboard();
            showToast('Barang telah dihapus');
        }

        // ==================== KAS (PEMASUKAN & PENGELUARAN) ====================
        function updateKategoriKasOptions() {
            const jenis = document.getElementById('kas-jenis').value;
            const select = document.getElementById('kas-kategori');
            const options = jenis === 'Pemasukan'
                ? ['Penjualan Harian', 'Pembayaran Hutang', 'Modal Tambahan', 'Lain-lain']
                : ['Restok Barang', 'Listrik/Air', 'Gaji Karyawan', 'Plastik/Kemasan', 'Transport/Bensin', 'Lain-lain'];
            select.innerHTML = options.map(o => `<option value="${o}">${o}</option>`).join('');
        }

        function openModalKas() {
            document.getElementById('form-kas').reset();
            document.getElementById('kas-tanggal').value = todayStr;
            updateKategoriKasOptions();
            openModal('modal-kas');
        }

        function saveKas(e) {
            e.preventDefault();
            const newKas = {
                id: 'KAS-' + Date.now(),
                tanggal: document.getElementById('kas-tanggal').value,
                jenis: document.getElementById('kas-jenis').value,
                kategori: document.getElementById('kas-kategori').value,
                nominal: Number(document.getElementById('kas-nominal').value),
                keterangan: document.getElementById('kas-keterangan').value.trim()
            };
            dataKas.push(newKas);
            saveData();
            closeModal('modal-kas');
            renderKas();
            renderDashboard();
            showToast('Transaksi kas berhasil dicatat');
        }

        function setFilterKas(jenis) {
            filterKasJenis = jenis;
            document.querySelectorAll('.filter-kas-btn').forEach(btn => {
                btn.classList.remove('bg-slate-800', 'text-white');
                btn.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-600');
            });
            const active = document.getElementById(`filter-kas-${jenis}`);
            active.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-600');
            active.classList.add('bg-slate-800', 'text-white');
            renderKas();
        }

        function renderKas() {
            const totalMasuk = dataKas.filter(k => k.jenis === 'Pemasukan').reduce((sum, k) => sum + Number(k.nominal), 0);
            const totalKeluar = dataKas.filter(k => k.jenis === 'Pengeluaran').reduce((sum, k) => sum + Number(k.nominal), 0);
            document.getElementById('kas-summary-masuk').textContent = formatRupiah(totalMasuk);
            document.getElementById('kas-summary-keluar').textContent = formatRupiah(totalKeluar);
            document.getElementById('kas-summary-saldo').textContent = formatRupiah(totalMasuk - totalKeluar);

            const filtered = [...dataKas].reverse().filter(k => filterKasJenis === 'Semua' || k.jenis === filterKasJenis);
            const tbody = document.getElementById('table-kas-body');

            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" class="px-5 py-10 text-center text-slate-400">Belum ada transaksi pada kategori ini.</td></tr>`;
                return;
            }

            tbody.innerHTML = filtered.map(k => `
                <tr class="hover:bg-slate-50">
                    <td class="px-5 py-3.5 text-slate-600 whitespace-nowrap">${k.tanggal}</td>
                    <td class="px-4 py-3.5 whitespace-nowrap">
                        <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold ${k.jenis === 'Pemasukan' ? 'bg-emerald-100 text-emerald-700' : 'bg-rose-100 text-rose-700'}">
                            ${k.jenis}
                        </span>
                        <span class="text-xs text-slate-500 block mt-1">${k.kategori}</span>
                    </td>
                    <td class="px-4 py-3.5 text-slate-800">${k.keterangan}</td>
                    <td class="px-4 py-3.5 text-right font-bold whitespace-nowrap ${k.jenis === 'Pemasukan' ? 'text-emerald-600' : 'text-rose-600'}">
                        ${k.jenis === 'Pemasukan' ? '+' : '-'}${formatRupiah(k.nominal)}
                    </td>
                    <td class="px-5 py-3.5 text-right">
                        <button onclick="hapusKas('${k.id}')" class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg" title="Hapus">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    </td>
                </tr>
            `).join('');
            lucide.createIcons();
        }

        function hapusKas(id) {
            if (!confirm('Hapus catatan transaksi kas ini?')) return;
            dataKas = dataKas.filter(k => k.id !== id);
            saveData();
            renderKas();
            renderDashboard();
            showToast('Transaksi kas dihapus');
        }

        // ==================== HUTANG PELANGGAN ====================
        function setFilterHutang(status) {
            filterHutangStatus = status;
            document.querySelectorAll('.filter-hutang-btn').forEach(btn => {
                btn.classList.remove('bg-white', 'text-amber-700', 'shadow-sm');
                btn.classList.add('bg-amber-600/50', 'text-white');
            });
            const active = document.getElementById(`filter-hutang-${status}`);
            active.classList.remove('bg-amber-600/50', 'text-white');
            active.classList.add('bg-white', 'text-amber-700', 'shadow-sm');
            renderHutang();
        }

        function openModalHutang() {
            document.getElementById('form-hutang').reset();
            document.getElementById('hutang-tanggal').value = todayStr;
            openModal('modal-hutang');
        }

        function saveHutang(e) {
            e.preventDefault();
            const nominal = Number(document.getElementById('hutang-nominal').value);
            const newHutang = {
                id: 'HTG-' + Date.now(),
                nama: document.getElementById('hutang-nama').value.trim(),
                hp: document.getElementById('hutang-hp').value.trim(),
                keterangan: document.getElementById('hutang-ket').value.trim(),
                total: nominal,
                sisa: nominal,
                tanggal: document.getElementById('hutang-tanggal').value,
                tempo: document.getElementById('hutang-tempo').value,
                status: 'Belum Lunas'
            };
            dataHutang.unshift(newHutang);
            saveData();
            closeModal('modal-hutang');
            renderHutang();
            renderDashboard();
            showToast('Hutang pelanggan berhasil dicatat');
        }

        function renderHutang() {
            const totalSisa = dataHutang.reduce((sum, h) => sum + Number(h.sisa), 0);
            document.getElementById('hutang-total-sisa').textContent = formatRupiah(totalSisa);

            const filtered = dataHutang.filter(h => filterHutangStatus === 'Semua' || h.status === filterHutangStatus);
            const container = document.getElementById('list-hutang-container');

            if (filtered.length === 0) {
                container.innerHTML = `<div class="col-span-full bg-white p-10 rounded-2xl border border-slate-200 text-center text-slate-400 text-sm">Tidak ada catatan hutang dengan status "${filterHutangStatus}".</div>`;
                return;
            }

            container.innerHTML = filtered.map(h => {
                const isLunas = h.sisa <= 0;
                const progress = Math.min(100, Math.round(((h.total - h.sisa) / h.total) * 100));
                return `
                    <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between gap-4">
                        <div>
                            <div class="flex items-start justify-between gap-2">
                                <div>
                                    <h3 class="font-bold text-slate-800">${h.nama}</h3>
                                    <p class="text-xs text-slate-500 flex items-center gap-1 mt-0.5">
                                        ${h.hp ? `<i data-lucide="phone" class="w-3 h-3"></i> ${h.hp}` : 'Tanpa nomor HP'}
                                    </p>
                                </div>
                                <span class="px-2.5 py-1 rounded-full text-xs font-bold ${isLunas ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-700'}">
                                    ${h.status}
                                </span>
                            </div>
                            <p class="text-sm text-slate-600 mt-3 bg-slate-50 p-3 rounded-xl border border-slate-100">${h.keterangan}</p>
                            <div class="flex justify-between text-xs text-slate-500 mt-3">
                                <span>Tgl: ${h.tanggal}</span>
                                ${h.tempo ? `<span class="text-rose-500 font-medium">Jatuh tempo: ${h.tempo}</span>` : ''}
                            </div>
                            <div class="mt-3">
                                <div class="flex justify-between text-xs mb-1">
                                    <span class="text-slate-500">Total: ${formatRupiah(h.total)}</span>
                                    <span class="font-semibold text-slate-700">${progress}% Terbayar</span>
                                </div>
                                <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                                    <div class="h-full ${isLunas ? 'bg-emerald-500' : 'bg-amber-500'}" style="width: ${progress}%"></div>
                                </div>
                            </div>
                        </div>

                        <div class="pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                            <div>
                                <p class="text-[11px] uppercase font-semibold text-slate-400">Sisa Hutang</p>
                                <p class="font-bold text-lg ${isLunas ? 'text-emerald-600' : 'text-amber-600'}">${formatRupiah(h.sisa)}</p>
                            </div>
                            <div class="flex items-center gap-2">
                                ${!isLunas ? `
                                    <button onclick="openModalBayar('${h.id}')" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold rounded-xl shadow-sm transition-colors">
                                        Bayar / Cicil
                                    </button>
                                ` : ''}
                                <button onclick="hapusHutang('${h.id}')" class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-xl" title="Hapus">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
            lucide.createIcons();
        }

        function openModalBayar(id) {
            const h = dataHutang.find(item => item.id === id);
            if (!h) return;
            document.getElementById('bayar-hutang-id').value = h.id;
            document.getElementById('bayar-hutang-nama').textContent = h.nama;
            document.getElementById('bayar-hutang-sisa-label').textContent = formatRupiah(h.sisa);
            document.getElementById('bayar-nominal').value = '';
            document.getElementById('bayar-nominal').max = h.sisa;
            openModal('modal-bayar-hutang');
        }

        function isiLunas() {
            const id = document.getElementById('bayar-hutang-id').value;
            const h = dataHutang.find(item => item.id === id);
            if (h) document.getElementById('bayar-nominal').value = h.sisa;
        }

        function prosesBayarHutang(e) {
            e.preventDefault();
            const id = document.getElementById('bayar-hutang-id').value;
            const nominal = Number(document.getElementById('bayar-nominal').value);
            const masukKas = document.getElementById('bayar-masuk-kas').checked;

            const idx = dataHutang.findIndex(item => item.id === id);
            if (idx === -1) return;

            const h = dataHutang[idx];
            if (nominal > h.sisa) {
                alert('Nominal bayar melebihi sisa hutang!');
                return;
            }

            h.sisa -= nominal;
            if (h.sisa <= 0) {
                h.sisa = 0;
                h.status = 'Lunas';
            }

            if (masukKas) {
                dataKas.push({
                    id: 'KAS-' + Date.now(),
                    tanggal: todayStr,
                    jenis: 'Pemasukan',
                    kategori: 'Pembayaran Hutang',
                    keterangan: `Bayar hutang dari ${h.nama} (${h.status})`,
                    nominal: nominal
                });
            }

            saveData();
            closeModal('modal-bayar-hutang');
            renderHutang();
            renderDashboard();
            showToast(masukKas ? 'Pembayaran berhasil & masuk ke Kas Toko!' : 'Pembayaran hutang berhasil dicatat!');
        }

        function hapusHutang(id) {
            if (!confirm('Yakin ingin menghapus catatan hutang ini?')) return;
            dataHutang = dataHutang.filter(h => h.id !== id);
            saveData();
            renderHutang();
            renderDashboard();
            showToast('Catatan hutang dihapus');
        }

        // ==================== EXPORT & RESET DATA ====================
        function exportDataJSON() {
            const backup = {
                tanggalExport: new Date().toISOString(),
                stok: dataStok,
                kas: dataKas,
                hutang: dataHutang
            };
            const blob = new Blob([JSON.stringify(backup, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `backup-toko-sembako-${todayStr}.json`;
            a.click();
            showToast('File Backup JSON berhasil diunduh');
        }

        function exportStokCSV() {
            const headers = ['Nama Barang', 'Kategori', 'Harga Beli', 'Harga Jual', 'Stok', 'Satuan', 'Batas Minimum'];
            const rows = dataStok.map(b => [
                `"${b.nama}"`, `"${b.kategori}"`, b.hargaBeli, b.hargaJual, b.stok, `"${b.satuan}"`, b.minStok
            ]);
            const csv = [headers.join(','), ...rows.map(r => r.join(','))].join('\n');
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `stok-sembako-${todayStr}.csv`;
            a.click();
            showToast('File Stok CSV berhasil diunduh');
        }

        function confirmResetData() {
            if (!confirm('Semua data saat ini akan diganti dengan data contoh awal. Lanjutkan?')) return;
            dataStok = [...DEFAULT_STOK];
            dataKas = [...DEFAULT_KAS];
            dataHutang = [...DEFAULT_HUTANG];
            saveData();
            switchTab('dashboard');
            showToast('Data berhasil direset ke contoh awal');
        }

        // ==================== INITIALIZATION ====================
        window.addEventListener('DOMContentLoaded', () => {
            loadData();
            updateBadges();
            renderDashboard();
            lucide.createIcons();
        });
    </script>
</body>
</html>
