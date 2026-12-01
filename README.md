<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cek Status Usulan PPPK PW ke Penuh Waktu | Dikbud Kab. Muna Barat</title>
    <meta name="description" content="Layanan pengecekan status usulan peralihan PPPK Paruh Waktu ke PPPK Penuh Waktu oleh Subbag. Keuangan, Umum dan Kepegawaian, Dinas Pendidikan dan Kebudayaan Kabupaten Muna Barat.">

    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Lucide Icons CDN -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Konfigurasi Tailwind Custom -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            800: '#162d4c',
                            900: '#0f213a',
                            950: '#091526',
                        },
                        emerald: {
                            600: '#059669',
                            700: '#047857',
                        },
                        gold: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        .hero-pattern {
            background-color: #0f213a;
            background-image: radial-gradient(rgba(255, 255, 255, 0.08) 1px, transparent 1px);
            background-size: 24px 24px;
        }

        /* Styling khusus saat mencetak rincian hasil pencarian individual */
        @media print {
            body {
                background: #ffffff !important;
                color: #0f172a !important;
            }
            .no-print {
                display: none !important;
            }
            #print-rincian-area {
                display: block !important;
                position: static !important;
                width: 100% !important;
                max-width: 100% !important;
                box-shadow: none !important;
                border: 1px solid #cbd5e1 !important;
                padding: 20px !important;
            }
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-emerald-600 selection:text-white">

    <!-- ==================== BAR INFORMASI ATAS ==================== -->
    <div class="bg-navy-950 text-slate-200 text-xs py-2 px-4 border-b border-white/10 no-print">
        <div class="max-w-5xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2 text-center sm:text-left">
            <div class="flex items-center gap-2">
                <span class="inline-block w-2 h-2 rounded-full bg-emerald-400"></span>
                <span>Layanan Informasi Peralihan PPPK Paruh Waktu ke PPPK Penuh Waktu</span>
            </div>
            <div class="text-gold-400 font-medium">
                Kabupaten Muna Barat
            </div>
        </div>
    </div>

    <!-- ==================== HEADER INSTANSI ==================== -->
    <header class="bg-white border-b border-slate-200 shadow-sm no-print">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 py-4 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3.5">
                <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-navy-900 to-navy-800 flex items-center justify-center text-gold-400 shadow-sm shrink-0">
                    <i data-lucide="graduation-cap" class="w-6 h-6"></i>
                </div>
                <div>
                    <div class="font-heading font-extrabold text-navy-900 text-base sm:text-lg leading-tight">
                        Subbag. Keuangan, Umum dan Kepegawaian
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 font-medium">
                        Dinas Pendidikan dan Kebudayaan Kabupaten Muna Barat
                    </p>
                </div>
            </div>
            <span class="hidden sm:inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span>Pengecekan Individual</span>
            </span>
        </div>
    </header>

    <!-- ==================== HERO & FORM PENCARIAN ==================== -->
    <section class="hero-pattern text-white pt-10 pb-14 sm:pt-14 sm:pb-20 no-print">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
            <div class="text-center max-w-2xl mx-auto mb-8">
                <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-white/10 border border-white/15 text-gold-400 text-xs font-semibold mb-4">
                    <i data-lucide="file-search" class="w-4 h-4"></i>
                    <span>Usulan Peralihan PPPK Paruh Waktu ke PPPK Penuh Waktu</span>
                </div>
                <h1 class="font-heading text-2xl sm:text-4xl font-extrabold tracking-tight leading-tight mb-3">
                    Cek Status Usulan Peralihan PPPK PW ke Penuh Waktu
                </h1>
                <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                    Dikelola oleh <strong>Subbag. Keuangan, Umum dan Kepegawaian</strong>, <strong>Dinas Pendidikan dan Kebudayaan Kabupaten Muna Barat</strong>. Masukkan kata kunci pencarian spesifik untuk melihat hasil individual Anda.
                </p>
            </div>

            <!-- Kotak Pencarian Tunggal -->
            <div class="bg-white text-slate-800 rounded-2xl shadow-xl border border-slate-200/80 p-5 sm:p-7">
                <form id="cek-status-form" class="space-y-4">
                    <div>
                        <label for="kata-kunci-input" class="block text-xs sm:text-sm font-bold text-navy-900 mb-2">
                            Kata Kunci Pencarian (NI PPPK / NIK / Nama Lengkap)
                        </label>
                        <div class="flex flex-col sm:flex-row gap-3">
                            <div class="relative flex-1">
                                <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
                                <input
                                    type="text"
                                    id="kata-kunci-input"
                                    autocomplete="off"
                                    placeholder="Ketik NI PPPK, NIK, atau Nama Lengkap..."
                                    class="w-full pl-10 pr-10 py-3 text-sm sm:text-base bg-slate-50 border border-slate-300 rounded-xl text-slate-900 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-emerald-600 focus:bg-white transition-all"
                                >
                                <button
                                    type="button"
                                    id="bersihkan-btn"
                                    aria-label="Bersihkan kata kunci"
                                    class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 p-1 rounded-lg transition-colors"
                                >
                                    <i data-lucide="x" class="w-4 h-4"></i>
                                </button>
                            </div>
                            <button
                                type="submit"
                                id="cek-status-btn"
                                class="inline-flex items-center justify-center gap-2 bg-emerald-600 hover:bg-emerald-700 active:bg-emerald-800 text-white font-semibold text-sm sm:text-base px-6 py-3 rounded-xl shadow-sm transition-colors shrink-0"
                            >
                                <i data-lucide="search-check" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                                <span>Cek Status</span>
                            </button>
                        </div>
                    </div>

                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pt-2 border-t border-slate-100 text-xs text-slate-500">
                        <span class="flex items-center gap-1.5">
                            <i data-lucide="lock" class="w-3.5 h-3.5 text-emerald-700 shrink-0"></i>
                            <span>Hasil hanya ditampilkan secara individual sesuai pencarian yang dimasukkan.</span>
                        </span>
                        <span>Tekan <strong>Enter</strong> atau klik <strong>Cek Status</strong></span>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- ==================== AREA HASIL PENGECEKAN INDIVIDUAL ==================== -->
    <main class="max-w-4xl mx-auto px-4 sm:px-6 py-10 sm:py-14 min-h-[280px]">
        <!-- Pesan Panduan / Kosong / Tidak Ditemukan -->
        <div id="pesan-informasi" class="bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-8 text-center no-print">
            <div id="pesan-ikon" class="w-12 h-12 rounded-2xl bg-slate-100 text-navy-900 flex items-center justify-center mx-auto mb-3.5">
                <i data-lucide="info" class="w-6 h-6"></i>
            </div>
            <h2 id="pesan-judul" class="font-heading text-lg sm:text-xl font-bold text-navy-900 mb-2">
                Silakan Masukkan Kata Kunci Pencarian
            </h2>
            <p id="pesan-deskripsi" class="text-sm text-slate-600 max-w-xl mx-auto leading-relaxed">
                Ketik <strong>NI PPPK</strong>, <strong>NIK</strong>, atau <strong>Nama Lengkap</strong> pada kolom di atas, lalu tekan <strong>Enter</strong> atau klik <strong>Cek Status</strong> untuk melihat status usulan peralihan PPPK Paruh Waktu ke PPPK Penuh Waktu Anda.
            </p>
        </div>

        <!-- Panel Hasil Pencarian Individual (Muncul setelah pencarian cocok) -->
        <div id="hasil-individual-panel" class="hidden bg-white rounded-2xl border border-slate-200 shadow-md overflow-hidden">
            <div class="bg-navy-900 text-white px-6 py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 no-print">
                <div class="flex items-center gap-2.5">
                    <i data-lucide="user-check" class="w-5 h-5 text-gold-400 shrink-0"></i>
                    <div>
                        <h2 class="font-heading font-bold text-base">Hasil Pengecekan Status Individual</h2>
                        <p class="text-xs text-slate-300">Subbag. Keuangan, Umum dan Kepegawaian • Dikbud Kab. Muna Barat</p>
                    </div>
                </div>
                <span id="badge-status-panel" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold self-start sm:self-auto">
                    <!-- Diisi lewat JS -->
                </span>
            </div>

            <div class="p-6 sm:p-7 space-y-5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 text-sm">
                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                        <span class="text-xs font-semibold text-slate-500 block mb-1">Nama Lengkap</span>
                        <span id="hasil-nama" class="font-heading font-bold text-navy-900 text-base">-</span>
                    </div>
                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                        <span class="text-xs font-semibold text-slate-500 block mb-1">Status Usulan</span>
                        <span id="hasil-status-teks" class="font-bold text-base">-</span>
                    </div>
                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                        <span class="text-xs font-semibold text-slate-500 block mb-1">NI PPPK</span>
                        <span id="hasil-ni" class="font-mono font-semibold text-slate-800">-</span>
                    </div>
                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                        <span class="text-xs font-semibold text-slate-500 block mb-1">NIK</span>
                        <span id="hasil-nik" class="font-mono font-semibold text-slate-800">-</span>
                    </div>
                </div>

                <div class="p-4 rounded-xl bg-amber-50/80 border border-amber-200 text-sm">
                    <div class="flex items-start gap-2.5">
                        <i data-lucide="message-square-text" class="w-4 h-4 text-amber-700 shrink-0 mt-0.5"></i>
                        <div>
                            <div class="font-bold text-navy-900 text-xs uppercase tracking-wider mb-1">
                                Catatan Subbag. Keuangan, Umum dan Kepegawaian
                            </div>
                            <p id="hasil-catatan" class="text-slate-700 leading-relaxed">-</p>
                            <p id="hasil-pembaruan" class="text-xs text-slate-500 mt-2">Terakhir diperbarui: -</p>
                        </div>
                    </div>
                </div>

                <!-- Tombol Aksi Salin Info WhatsApp, Cetak Rincian & Buka Modal -->
                <div class="pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-3 no-print">
                    <div class="flex flex-wrap items-center gap-2.5">
                        <button
                            type="button"
                            id="salin-wa-panel-btn"
                            class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-xl transition-colors"
                        >
                            <i data-lucide="copy" class="w-4 h-4"></i>
                            <span>Salin Info WhatsApp</span>
                        </button>
                        <button
                            type="button"
                            id="cetak-rincian-panel-btn"
                            class="inline-flex items-center gap-2 bg-navy-900 hover:bg-navy-800 text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-xl transition-colors"
                        >
                            <i data-lucide="printer" class="w-4 h-4 text-gold-400"></i>
                            <span>Cetak Rincian</span>
                        </button>
                    </div>
                    <button
                        type="button"
                        id="buka-modal-btn"
                        class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-semibold text-navy-900 hover:text-emerald-700 px-3 py-2 rounded-xl hover:bg-slate-100 transition-colors"
                    >
                        <i data-lucide="maximize-2" class="w-4 h-4"></i>
                        <span>Tampilan Modal Rincian</span>
                    </button>
                </div>
            </div>
        </div>
    </main>

    <!-- ==================== MODAL RINCIAN HASIL PENCARIAN INDIVIDUAL ==================== -->
    <div id="rincian-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-navy-950/70 backdrop-blur-sm p-4 no-print">
        <div id="print-rincian-area" class="bg-white rounded-2xl max-w-xl w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="bg-navy-900 text-white px-6 py-4 flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <i data-lucide="file-check-2" class="w-5 h-5 text-gold-400"></i>
                    <div>
                        <h3 class="font-heading font-bold text-base">Rincian Status Usulan PPPK PW ke Penuh Waktu</h3>
                        <p class="text-[11px] text-slate-300">Subbag. Keuangan, Umum dan Kepegawaian • Dinas Pendidikan dan Kebudayaan Kab. Muna Barat</p>
                    </div>
                </div>
                <button type="button" id="tutup-modal-btn" aria-label="Tutup modal" class="text-slate-300 hover:text-white p-1.5 rounded-lg transition-colors no-print">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div id="modal-rincian-body" class="p-6 space-y-4 text-sm">
                <!-- Diisi otomatis via JavaScript -->
            </div>

            <div class="bg-slate-50 px-6 py-4 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2.5 no-print">
                <div class="flex items-center gap-2">
                    <button
                        type="button"
                        id="salin-wa-modal-btn"
                        class="inline-flex items-center gap-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold px-3.5 py-2 rounded-xl transition-colors"
                    >
                        <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                        <span>Salin Info WhatsApp</span>
                    </button>
                    <button
                        type="button"
                        id="cetak-rincian-modal-btn"
                        class="inline-flex items-center gap-1.5 bg-navy-900 hover:bg-navy-800 text-white text-xs font-semibold px-3.5 py-2 rounded-xl transition-colors"
                    >
                        <i data-lucide="printer" class="w-3.5 h-3.5 text-gold-400"></i>
                        <span>Cetak Rincian</span>
                    </button>
                </div>
                <button
                    type="button"
                    id="tutup-modal-bawah-btn"
                    class="text-xs font-semibold text-slate-600 hover:text-navy-900 px-3.5 py-2 rounded-xl border border-slate-300 bg-white transition-colors"
                >
                    Tutup
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== NOTIFIKASI TOAST ==================== -->
    <div id="toast-box" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2.5 bg-navy-900 text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-xl border border-white/15 no-print">
        <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400 shrink-0"></i>
        <span id="toast-teks">Informasi berhasil disalin</span>
    </div>

    <!-- ==================== FOOTER INSTANSI ==================== -->
    <footer class="bg-navy-950 text-slate-300 py-8 px-4 sm:px-6 border-t border-white/10 no-print">
        <div class="max-w-5xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-3 text-center sm:text-left text-xs text-slate-400">
            <div>
                <p class="font-semibold text-slate-200">Subbag. Keuangan, Umum dan Kepegawaian</p>
                <p>Dinas Pendidikan dan Kebudayaan Kabupaten Muna Barat</p>
            </div>
            <p>&copy; 2026 Dinas Pendidikan dan Kebudayaan Kabupaten Muna Barat</p>
        </div>
    </footer>

    <!-- ==================== LOGIKA APLIKASI & DATA INTERNAL ==================== -->
    <script>
        // =========================================================================
        // STRUKTUR DATA INTERNAL USULAN PERALIHAN PPPK PW KE PENUH WAKTU
        // Diperbarui oleh pengelola kode. Data tidak ditampilkan secara massal
        // dan hanya muncul setelah pencarian individual yang sesuai.
        // Status yang digunakan: "Terkirim", "Revisi", atau "Menunggu Giliran".
        // =========================================================================
        const DATA_USULAN_PW = [
            {
                nama: "Wa Ode Nurhayati, S.Pd.",
                niPppk: "199104122024212008",
                nik: "7403185204910002",
                status: "Terkirim",
                catatan: "Usulan peralihan PPPK Paruh Waktu ke PPPK Penuh Waktu telah dicatat oleh Subbag. Keuangan, Umum dan Kepegawaian.",
                diperbarui: "01 Desember 2026"
            },
            {
                nama: "La Ode Muhamad Risman, S.Pd.",
                niPppk: "198908192024211011",
                nik: "7403141908890004",
                status: "Revisi",
                catatan: "Mohon melakukan penyesuaian dokumen pendukung sesuai arahan Subbag. Keuangan, Umum dan Kepegawaian.",
                diperbarui: "01 Desember 2026"
            },
            {
                nama: "Wa Ode Sartina, A.Md.",
                niPppk: "199302252024212014",
                nik: "7403126502930001",
                status: "Menunggu Giliran",
                catatan: "Masuk dalam antrean pemrosesan berkas pada Subbag. Keuangan, Umum dan Kepegawaian.",
                diperbarui: "30 November 2026"
            }
        ];

        // Inisialisasi ikon Lucide
        lucide.createIcons();

        // Referensi elemen DOM
        const formCekStatus = document.getElementById('cek-status-form');
        const kataKunciInput = document.getElementById('kata-kunci-input');
        const bersihkanBtn = document.getElementById('bersihkan-btn');

        const pesanInformasi = document.getElementById('pesan-informasi');
        const pesanIkon = document.getElementById('pesan-ikon');
        const pesanJudul = document.getElementById('pesan-judul');
        const pesanDeskripsi = document.getElementById('pesan-deskripsi');

        const hasilIndividualPanel = document.getElementById('hasil-individual-panel');
        const badgeStatusPanel = document.getElementById('badge-status-panel');
        const hasilNama = document.getElementById('hasil-nama');
        const hasilStatusTeks = document.getElementById('hasil-status-teks');
        const hasilNi = document.getElementById('hasil-ni');
        const hasilNik = document.getElementById('hasil-nik');
        const hasilCatatan = document.getElementById('hasil-catatan');
        const hasilPembaruan = document.getElementById('hasil-pembaruan');

        const rincianModal = document.getElementById('rincian-modal');
        const modalRincianBody = document.getElementById('modal-rincian-body');
        const tutupModalBtn = document.getElementById('tutup-modal-btn');
        const tutupModalBawahBtn = document.getElementById('tutup-modal-bawah-btn');
        const bukaModalBtn = document.getElementById('buka-modal-btn');

        const salinWaPanelBtn = document.getElementById('salin-wa-panel-btn');
        const salinWaModalBtn = document.getElementById('salin-wa-modal-btn');
        const cetakRincianPanelBtn = document.getElementById('cetak-rincian-panel-btn');
        const cetakRincianModalBtn = document.getElementById('cetak-rincian-modal-btn');

        const toastBox = document.getElementById('toast-box');
        const toastTeks = document.getElementById('toast-teks');

        // Menyimpan data hasil pencarian individual aktif
        let dataHasilAktif = null;
        let toastTimer = null;

        /**
         * Mengembalikan konfigurasi gaya badge & warna berdasarkan status resmi.
         */
        function getStatusStyle(status) {
            if (status === "Terkirim") {
                return {
                    badgeClass: "bg-emerald-100 text-emerald-800 border border-emerald-300",
                    textClass: "text-emerald-700",
                    icon: "check-circle-2"
                };
            }
            if (status === "Revisi") {
                return {
                    badgeClass: "bg-amber-100 text-amber-800 border border-amber-300",
                    textClass: "text-amber-700",
                    icon: "alert-circle"
                };
            }
            return {
                badgeClass: "bg-slate-200 text-slate-800 border border-slate-300",
                textClass: "text-navy-900",
                icon: "clock"
            };
        }

        /**
         * Menampilkan pesan panduan atau informasi tanpa daftar pegawai.
         */
        function tampilkanPesanInfo(mode) {
            dataHasilAktif = null;
            hasilIndividualPanel.classList.add('hidden');
            pesanInformasi.classList.remove('hidden');

            if (mode === "kosong") {
                pesanIkon.className = "w-12 h-12 rounded-2xl bg-slate-100 text-navy-900 flex items-center justify-center mx-auto mb-3.5";
                pesanIkon.innerHTML = `<i data-lucide="info" class="w-6 h-6"></i>`;
                pesanJudul.textContent = "Kata Kunci Masih Kosong";
                pesanDeskripsi.innerHTML = "Silakan masukkan <strong>NI PPPK</strong>, <strong>NIK</strong>, atau <strong>Nama Lengkap</strong> pada kolom pencarian terlebih dahulu, lalu tekan <strong>Enter</strong> atau klik <strong>Cek Status</strong>.";
            } else if (mode === "tidak-ditemukan") {
                pesanIkon.className = "w-12 h-12 rounded-2xl bg-amber-50 text-amber-700 flex items-center justify-center mx-auto mb-3.5 border border-amber-200";
                pesanIkon.innerHTML = `<i data-lucide="search-x" class="w-6 h-6"></i>`;
                pesanJudul.textContent = "Data Usulan Tidak Ditemukan";
                pesanDeskripsi.innerHTML = "Kata kunci yang dimasukkan belum cocok dengan data usulan yang tersedia. Periksa kembali penulisan <strong>NI PPPK</strong>, <strong>NIK</strong>, atau <strong>Nama Lengkap</strong>, atau hubungi <strong>Subbag. Keuangan, Umum dan Kepegawaian, Dinas Pendidikan dan Kebudayaan Kabupaten Muna Barat</strong>.";
            } else {
                pesanIkon.className = "w-12 h-12 rounded-2xl bg-slate-100 text-navy-900 flex items-center justify-center mx-auto mb-3.5";
                pesanIkon.innerHTML = `<i data-lucide="info" class="w-6 h-6"></i>`;
                pesanJudul.textContent = "Silakan Masukkan Kata Kunci Pencarian";
                pesanDeskripsi.innerHTML = "Ketik <strong>NI PPPK</strong>, <strong>NIK</strong>, atau <strong>Nama Lengkap</strong> pada kolom di atas, lalu tekan <strong>Enter</strong> atau klik <strong>Cek Status</strong> untuk melihat status usulan peralihan PPPK Paruh Waktu ke PPPK Penuh Waktu Anda.";
            }

            lucide.createIcons();
        }

        /**
         * Melakukan pencarian individual berdasarkan NI PPPK, NIK, atau Nama Lengkap.
         */
        function prosesCekStatus() {
            const query = kataKunciInput.value.trim().toLowerCase();

            if (!query) {
                tampilkanPesanInfo("kosong");
                kataKunciInput.focus();
                return;
            }

            // Mencari satu kecocokan individual yang paling relevan
            const cocok = DATA_USULAN_PW.find((item) => {
                const namaCocok = item.nama.toLowerCase().includes(query);
                const niCocok = item.niPppk.toLowerCase().includes(query);
                const nikCocok = item.nik.toLowerCase().includes(query);
                return namaCocok || niCocok || nikCocok;
            });

            if (!cocok) {
                tampilkanPesanInfo("tidak-ditemukan");
                return;
            }

            tampilkanHasilIndividual(cocok);
        }

        /**
         * Mengisi dan menampilkan panel hasil pencarian individual.
         */
        function tampilkanHasilIndividual(item) {
            dataHasilAktif = item;
            const gaya = getStatusStyle(item.status);

            pesanInformasi.classList.add('hidden');
            hasilIndividualPanel.classList.remove('hidden');

            badgeStatusPanel.className = `inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold self-start sm:self-auto ${gaya.badgeClass}`;
            badgeStatusPanel.innerHTML = `<i data-lucide="${gaya.icon}" class="w-3.5 h-3.5"></i><span>${item.status}</span>`;

            hasilNama.textContent = item.nama;
            hasilStatusTeks.className = `font-bold text-base ${gaya.textClass}`;
            hasilStatusTeks.textContent = item.status;
            hasilNi.textContent = item.niPppk;
            hasilNik.textContent = item.nik;
            hasilCatatan.textContent = item.catatan;
            hasilPembaruan.textContent = `Terakhir diperbarui: ${item.diperbarui}`;

            isiKontenModalRincian(item);
            lucide.createIcons();
        }

        /**
         * Mengisi rincian di dalam modal/panel cetak.
         */
        function isiKontenModalRincian(item) {
            const gaya = getStatusStyle(item.status);
            modalRincianBody.innerHTML = `
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                    <div class="text-xs text-slate-500">Nama Lengkap</div>
                    <div class="font-heading font-bold text-navy-900 text-base mt-0.5">${item.nama}</div>
                    <div class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-bold ${gaya.badgeClass}">
                        <span>Status: ${item.status}</span>
                    </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                    <div class="p-3 rounded-xl border border-slate-200">
                        <span class="text-slate-400 block mb-0.5">NI PPPK</span>
                        <span class="font-mono font-bold text-slate-800">${item.niPppk}</span>
                    </div>
                    <div class="p-3 rounded-xl border border-slate-200">
                        <span class="text-slate-400 block mb-0.5">NIK</span>
                        <span class="font-mono font-bold text-slate-800">${item.nik}</span>
                    </div>
                </div>
                <div class="p-3.5 rounded-xl bg-amber-50 border border-amber-200 text-xs text-slate-700 leading-relaxed">
                    <strong class="text-navy-900 block mb-1">Catatan Subbag. Keuangan, Umum dan Kepegawaian:</strong>
                    <span>${item.catatan}</span>
                    <div class="text-[11px] text-slate-500 mt-2">Diperbarui: ${item.diperbarui}</div>
                </div>
            `;
        }

        /**
         * Menyalin informasi status individual dalam format teks WhatsApp.
         */
        function salinInfoWhatsApp() {
            if (!dataHasilAktif) return;

            const teksWa = [
                "*STATUS USULAN PERALIHAN PPPK PW KE PENUH WAKTU*",
                "Subbag. Keuangan, Umum dan Kepegawaian",
                "Dinas Pendidikan dan Kebudayaan Kab. Muna Barat",
                "",
                `Nama: ${dataHasilAktif.nama}`,
                `NI PPPK: ${dataHasilAktif.niPppk}`,
                `NIK: ${dataHasilAktif.nik}`,
                `Status: *${dataHasilAktif.status}*`,
                `Catatan: ${dataHasilAktif.catatan}`,
                `Pembaruan: ${dataHasilAktif.diperbarui}`
            ].join("\n");

            try {
                const textarea = document.createElement("textarea");
                textarea.value = teksWa;
                textarea.setAttribute("readonly", "");
                textarea.style.position = "fixed";
                textarea.style.opacity = "0";
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand("copy");
                document.body.removeChild(textarea);
                tampilkanToast("Info WhatsApp berhasil disalin.");
            } catch (err) {
                tampilkanToast("Gagal menyalin teks ke clipboard.");
            }
        }

        /**
         * Menampilkan notifikasi toast singkat.
         */
        function tampilkanToast(pesan) {
            toastTeks.textContent = pesan;
            toastBox.classList.remove("hidden");
            toastBox.classList.add("flex");

            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toastBox.classList.add("hidden");
                toastBox.classList.remove("flex");
            }, 2800);
        }

        function bukaModal() {
            if (!dataHasilAktif) return;
            rincianModal.classList.remove("hidden");
            rincianModal.classList.add("flex");
            lucide.createIcons();
        }

        function tutupModal() {
            rincianModal.classList.add("hidden");
            rincianModal.classList.remove("flex");
        }

        // Event Listeners Pencarian & Form
        formCekStatus.addEventListener("submit", (e) => {
            e.preventDefault();
            prosesCekStatus();
        });

        kataKunciInput.addEventListener("input", () => {
            if (kataKunciInput.value.trim().length > 0) {
                bersihkanBtn.classList.remove("hidden");
            } else {
                bersihkanBtn.classList.add("hidden");
                tampilkanPesanInfo("awal");
            }
        });

        bersihkanBtn.addEventListener("click", () => {
            kataKunciInput.value = "";
            bersihkanBtn.classList.add("hidden");
            tampilkanPesanInfo("awal");
            kataKunciInput.focus();
        });

        // Event Listeners Tombol Salin WA & Cetak Rincian
        salinWaPanelBtn.addEventListener("click", salinInfoWhatsApp);
        salinWaModalBtn.addEventListener("click", salinInfoWhatsApp);

        cetakRincianPanelBtn.addEventListener("click", () => {
            if (!dataHasilAktif) return;
            window.print();
        });

        cetakRincianModalBtn.addEventListener("click", () => {
            if (!dataHasilAktif) return;
            window.print();
        });

        // Event Listeners Modal
        bukaModalBtn.addEventListener("click", bukaModal);
        tutupModalBtn.addEventListener("click", tutupModal);
        tutupModalBawahBtn.addEventListener("click", tutupModal);
        rincianModal.addEventListener("click", (e) => {
            if (e.target === rincianModal) tutupModal();
        });

        // Inisialisasi awal tanpa menampilkan data pegawai
        tampilkanPesanInfo("awal");
    </script>
</body>
</html>
