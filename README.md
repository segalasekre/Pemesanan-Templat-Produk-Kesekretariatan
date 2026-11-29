# Pemesanan-Templat-Produk-Kesekretariatan
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Checkout Produk &amp; Konfirmasi Pesanan - Segala Sekre</title>
  <style>
    :root {
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --success: #16a34a;
      --success-hover: #15803d;
      --danger: #dc2626;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 20px;
    }

    .container {
      max-width: 1150px;
      margin: 0 auto;
    }

    header {
      background: var(--card);
      padding: 20px 24px;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin-bottom: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    header h1 {
      font-size: 1.4rem;
      color: var(--primary);
    }

    header p {
      font-size: 0.9rem;
      color: var(--muted);
    }

    .header-meta {
      text-align: right;
      font-size: 0.85rem;
      color: var(--muted);
    }

    @media (max-width: 650px) {
      .header-meta {
        text-align: left;
      }
    }

    .layout {
      display: grid;
      grid-template-columns: 1.3fr 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 850px) {
      .layout {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
    }

    .panel-title {
      font-size: 1.1rem;
      font-weight: 700;
      margin-bottom: 16px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border);
    }

    .catalog-note {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 10px 12px;
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 14px;
    }

    /* Daftar Produk */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 14px;
    }

    .product-card {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .product-card.featured {
      border: 2px solid var(--primary);
      background: #f8faff;
    }

    .product-card:hover {
      border-color: var(--primary);
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.08);
    }

    .product-badge {
      display: inline-block;
      font-size: 0.72rem;
      background: #eff6ff;
      color: var(--primary);
      padding: 2px 8px;
      border-radius: 99px;
      margin-bottom: 8px;
      font-weight: 600;
    }

    .product-card.featured .product-badge {
      background: var(--primary);
      color: #fff;
    }

    .product-name {
      font-weight: 700;
      font-size: 1rem;
      margin-bottom: 6px;
    }

    .product-desc {
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .product-price {
      font-weight: 700;
      color: var(--primary);
      font-size: 1.08rem;
      margin-bottom: 10px;
    }

    .price-strike {
      display: block;
      font-size: 0.82rem;
      font-weight: 400;
      color: var(--muted);
      margin-bottom: 2px;
    }

    .card-actions {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    /* Tombol */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 10px 14px;
      border: none;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: background 0.2s, opacity 0.2s;
      width: 100%;
      text-decoration: none;
      text-align: center;
    }

    .btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover:not(:disabled) {
      background: var(--primary-hover);
    }

    .btn-preview {
      background: #eff6ff;
      color: var(--primary);
      border: 1px solid #bfdbfe;
      font-size: 0.82rem;
      padding: 7px 12px;
    }

    .btn-preview:hover {
      background: #dbeafe;
    }

    .btn-success {
      background: var(--success);
      color: #fff;
    }

    .btn-success:hover:not(:disabled) {
      background: var(--success-hover);
    }

    .btn-outline {
      background: #fff;
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-outline:hover:not(:disabled) {
      background: #f8fafc;
    }

    /* Keranjang */
    .cart-empty {
      text-align: center;
      color: var(--muted);
      padding: 24px 10px;
      font-size: 0.9rem;
      background: #f8fafc;
      border-radius: 8px;
      margin-bottom: 16px;
    }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px dashed var(--border);
      gap: 10px;
    }

    .cart-item-info {
      flex: 1;
    }

    .cart-item-name {
      font-weight: 600;
      font-size: 0.92rem;
    }

    .cart-item-price {
      font-size: 0.82rem;
      color: var(--muted);
    }

    .qty-control {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .qty-btn {
      width: 28px;
      height: 28px;
      border: 1px solid var(--border);
      background: #fff;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 700;
    }

    .qty-btn:hover {
      background: #f1f5f9;
    }

    .summary-box {
      background: #f8fafc;
      padding: 12px 14px;
      border-radius: 8px;
      margin: 14px 0 18px;
    }

    .summary-row {
      display: flex;
      justify-content: space-between;
      font-size: 0.92rem;
      margin-bottom: 6px;
    }

    .summary-total {
      display: flex;
      justify-content: space-between;
      font-weight: 700;
      font-size: 1.1rem;
      border-top: 1px solid var(--border);
      padding-top: 8px;
      margin-top: 6px;
      color: var(--primary);
    }

    /* Form */
    .form-group {
      margin-bottom: 12px;
    }

    label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 5px;
    }

    input, select, textarea {
      width: 100%;
      padding: 9px 11px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.9rem;
      outline: none;
      background: #fff;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--primary);
    }

    .bank-info-box {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 8px;
      padding: 12px;
      font-size: 0.86rem;
      margin-bottom: 12px;
    }

    .bank-info-box strong {
      color: var(--primary);
    }

    .hidden {
      display: none !important;
    }

    /* Modal Bukti Pemesanan */
    .struk-modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.6);
      z-index: 999;
      overflow-y: auto;
      padding: 20px;
      align-items: center;
      justify-content: center;
    }

    .struk-modal.active {
      display: flex;
    }

    .struk-wrapper {
      background: #fff;
      width: 100%;
      max-width: 420px;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
    }

    /* Tampilan Kertas Bukti Pemesanan */
    .struk-paper {
      font-family: 'Courier New', Courier, monospace;
      color: #000;
      font-size: 13px;
      line-height: 1.45;
      border: 1px dashed #cbd5e1;
      padding: 16px;
      background: #fff;
    }

    .struk-header {
      text-align: center;
      margin-bottom: 12px;
      padding-bottom: 10px;
      border-bottom: 1px dashed #000;
    }

    .struk-doc-type {
      display: inline-block;
      font-weight: bold;
      padding: 2px 6px;
      border: 1px solid #000;
      margin-bottom: 6px;
      font-size: 12px;
    }

    .struk-header h2 {
      font-size: 16px;
      margin-bottom: 2px;
    }

    .struk-meta {
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px dashed #000;
      font-size: 12px;
    }

    .struk-row {
      display: flex;
      justify-content: space-between;
      gap: 8px;
    }

    .struk-items {
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px dashed #000;
    }

    .struk-item {
      margin-bottom: 6px;
    }

    .struk-total {
      font-weight: bold;
      font-size: 14px;
      margin-top: 6px;
      padding-top: 6px;
      border-top: 1px dashed #000;
    }

    .struk-payment {
      margin-top: 10px;
      padding-top: 8px;
      border-top: 1px dashed #000;
      font-size: 12px;
    }

    .struk-footer {
      text-align: center;
      margin-top: 14px;
      padding-top: 10px;
      border-top: 1px dashed #000;
      font-size: 12px;
    }

    .mandatory-notice {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 8px;
      font-size: 0.82rem;
      background: #fef2f2;
      border: 1px solid #fecaca;
      color: #991b1b;
    }

    .mandatory-notice.done {
      background: #f0fdf4;
      border-color: #bbf7d0;
      color: #166534;
    }

    .fallback-email-link {
      display: block;
      text-align: center;
      margin-top: 2px;
      font-size: 0.8rem;
      color: var(--primary);
      text-decoration: underline;
      cursor: pointer;
    }

    .struk-actions {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-top: 14px;
    }

    @media print {
      body {
        background: #fff;
        padding: 0;
        margin: 0;
      }

      .no-print {
        display: none !important;
      }

      .struk-modal.active {
        position: static;
        display: block;
        background: transparent;
        padding: 0;
      }

      .struk-wrapper {
        box-shadow: none;
        padding: 0;
        max-width: 80mm;
        margin: 0 auto;
      }

      .struk-paper {
        border: none;
        padding: 4px;
      }
    }
  </style>
</head>
<body>

  <div class="container no-print">
    <header>
      <div>
        <h1 id="store-title">Segala Sekre: Google Docs</h1>
        <p id="store-subtitle">Checkout Produk &amp; Pembayaran Transfer Antarbank</p>
      </div>
      <div class="header-meta">
        <div>Mendukung Transfer Semua Bank (BI-FAST/Online)</div>
        <div>Email Konfirmasi: <strong>segalasekre@gmail.com</strong></div>
      </div>
    </header>

    <div class="layout">
      <!-- KIRI: KATALOG PRODUK -->
      <section class="panel">
        <div class="panel-title">Daftar Paket Templat</div>
        <div class="catalog-note">
          Seluruh templat disusun rapi dalam format <strong>Google Docs</strong>. Tautan akses salinan file dikirim ke alamat email Anda setelah dana masuk ke rekening penjual.
        </div>
        <div class="product-grid" id="product-list">
          <div style="color: var(--muted); font-size: 0.9rem;">Memuat daftar paket...</div>
        </div>
      </section>

      <!-- KANAN: KERANJANG & CHECKOUT -->
      <section class="panel">
        <div class="panel-title">Keranjang &amp; Checkout</div>

        <div id="cart-items"></div>

        <div class="summary-box">
          <div class="summary-row">
            <span>Jumlah Produk</span>
            <span id="total-qty">0 paket</span>
          </div>
          <div class="summary-row">
            <span>Subtotal</span>
            <span id="subtotal-price">Rp0</span>
          </div>
          <div class="summary-total">
            <span>Total</span>
            <span id="grand-total">Rp0</span>
          </div>
        </div>

        <form id="checkout-form">
          <div class="form-group">
            <label for="buyer-name">Nama Pembeli *</label>
            <input type="text" id="buyer-name" placeholder="Contoh: Budi Santoso" required />
          </div>

          <div class="form-group">
            <label for="buyer-phone">No. WhatsApp *</label>
            <input type="text" id="buyer-phone" placeholder="Contoh: 081234567890" required />
          </div>

          <div class="form-group">
            <label for="buyer-note">Alamat Email *</label>
            <input type="email" id="buyer-note" placeholder="Contoh: budi@email.com" required />
          </div>

          <hr style="border: none; border-top: 1px solid var(--border); margin: 16px 0;" />

          <div class="form-group">
            <label for="dest-bank">1. Transfer ke Rekening Tujuan (Penjual) *</label>
            <select id="dest-bank" required></select>
          </div>

          <div id="dest-bank-info" class="bank-info-box"></div>

          <div class="form-group">
            <label for="sender-bank">2. Pembayaran dari Bank Pembeli *</label>
            <select id="sender-bank" required>
              <option value="">-- Pilih Bank Pengirim --</option>
              <option value="BCA">BCA</option>
              <option value="BRI">BRI</option>
              <option value="Mandiri">Mandiri</option>
              <option value="BNI">BNI</option>
              <option value="BSI (Bank Syariah Indonesia)">Bank Syariah Indonesia (BSI)</option>
              <option value="CIMB Niaga">CIMB Niaga</option>
              <option value="Permata Bank">Permata Bank</option>
              <option value="Danamon">Danamon</option>
              <option value="BTN">BTN</option>
              <option value="SeaBank">SeaBank</option>
              <option value="Bank Jago">Bank Jago</option>
              <option value="Blu by BCA Digital">Blu by BCA Digital</option>
              <option value="BPD/Bank Daerah">BPD/Bank Daerah</option>
              <option value="LAINNYA">Bank Lainnya (Ketik Sendiri)</option>
            </select>
          </div>

          <div class="form-group hidden" id="custom-sender-bank-group">
            <label for="custom-sender-bank">Nama Bank Pengirim *</label>
            <input type="text" id="custom-sender-bank" placeholder="Ketik nama bank apa saja, misal: Bank Mega / OCBC" />
          </div>

          <div class="form-group">
            <label for="sender-account-name">Atas Nama Rekening Pengirim *</label>
            <input type="text" id="sender-account-name" placeholder="Nama pemilik rekening yang mentransfer" required />
          </div>

          <button type="submit" class="btn btn-primary" style="margin-top: 6px;">
            Buat Tagihan &amp; Konfirmasi Transfer
          </button>
        </form>
      </section>
    </div>
  </div>

  <!-- MODAL / HALAMAN BUKTI PEMESANAN -->
  <div id="struk-modal" class="struk-modal">
    <div class="struk-wrapper">
      <div id="struk-paper" class="struk-paper"></div>

      <div id="email-mandatory-note" class="mandatory-notice no-print">
        <strong>Wajib:</strong> Klik tombol <strong>Buka Gmail &amp; Kirim ke segalasekre@gmail.com</strong> di bawah ini untuk meneruskan data pesanan Anda sebelum menutup halaman ini.
      </div>

      <div class="struk-actions no-print">
        <a id="btn-email" class="btn btn-success" target="_blank" rel="noopener noreferrer">
          Buka Gmail &amp; Kirim ke segalasekre@gmail.com (Wajib)
        </a>
        <a id="btn-mailto-fallback" class="fallback-email-link">
          Gunakan aplikasi email bawaan HP/Laptop? Klik di sini
        </a>
        <button type="button" class="btn btn-outline" id="btn-close-modal" onclick="tutupStruk()" disabled>
          Tutup &amp; Buat Transaksi Baru
        </button>
      </div>
    </div>
  </div>

  <script>
    const CONFIG = {
      namaToko: "Segala Sekre: Google Docs",
      alamatToko: "sites.google.com/view/segalasekre | @segalasekre",
      emailPenjual: "segalasekre@gmail.com",

      rekeningTujuan: [
        {
          id: "jago",
          bank: "Bank Jago",
          noRek: "509472605192",
          atasNama: "MUHAMMAD SYAFIEQ ELFATIH"
        }
      ],

      produk: [
        {
          id: 1,
          kategori: "Reguler",
          nama: "Paket 1: Pemula",
          deskripsi: "7 Templat Administrasi Harian: Surat Undangan, Surat Permohonan, Surat Balasan, Pengumuman, Surat Keterangan, Notula, dan Berita Acara",
          hargaCoret: 79000,
          harga: 49000,
          linkPreview: "https://drive.google.com/drive/folders/1_ApXDTh-l1olGFHeR_YE3otMbFyO2AGg?usp=drive_link",
          unggulan: false
        },
        {
          id: 2,
          kategori: "Plus",
          nama: "Paket 2: Kelas Menengah",
          deskripsi: "15 Templat Operasional & Manajerial: Semua Paket 1 + Prosedur Operasional Standar, Surat Keputusan, Surat Tugas, Surat Edaran, Surat Peringatan, Surat Rekomendasi, Proposal, dan Kerangka Acuan/TOR",
          hargaCoret: 159000,
          harga: 119000,
          linkPreview: "https://drive.google.com/drive/folders/1llx8vbdjvtrbDf3bowrlMjRfOqDPFNfd?usp=drive_link",
          unggulan: false
        },
        {
          id: 3,
          kategori: "Pro (Paling Hemat)",
          nama: "Paket 3: Kelas Atas",
          deskripsi: "20 Templat Lengkap: Semua Paket 2 + Nota Kesepahaman/MoU, Perjanjian Kerja Sama (PKS), Surat Pernyataan, Surat Pengantar, dan Surat Kuasa",
          hargaCoret: 249000,
          harga: 139000,
          linkPreview: "https://drive.google.com/drive/folders/1kFMbEIOylzC3rndMH6BlPZ-aNDTK_3z5?usp=drive_link",
          unggulan: true
        }
      ]
    };

    let cart = [];
    let currentTrx = null;
    let lastEmailSubject = "";
    let lastEmailBody = "";
    let hasForwardedEmail = false;

    function formatRupiah(angka) {
      return "Rp" + Number(angka).toLocaleString("id-ID");
    }

    function escapeHtml(text) {
      const div = document.createElement("div");
      div.textContent = text || "";
      return div.innerHTML;
    }

    function renderProducts() {
      const container = document.getElementById("product-list");
      if (!container) return;

      container.innerHTML = CONFIG.produk.map(function (p) {
        const strikeHtml = p.hargaCoret
          ? '<span class="price-strike"><s>' + formatRupiah(p.hargaCoret) + '</s></span>'
          : '';
        const previewHtml = p.linkPreview
          ? '<a href="' + escapeHtml(p.linkPreview) + '" target="_blank" rel="noopener noreferrer" class="btn btn-preview">Preview</a>'
          : '';
        const cardClass = p.unggulan ? 'product-card featured' : 'product-card';

        return (
          '<div class="' + cardClass + '">' +
            '<div>' +
              '<span class="product-badge">' + escapeHtml(p.kategori) + '</span>' +
              '<div class="product-name">' + escapeHtml(p.nama) + '</div>' +
              '<div class="product-desc">' + escapeHtml(p.deskripsi) + '</div>' +
            '</div>' +
            '<div>' +
              '<div class="product-price">' +
                strikeHtml +
                '<strong>' + formatRupiah(p.harga) + '</strong>' +
              '</div>' +
              '<div class="card-actions">' +
                previewHtml +
                '<button type="button" class="btn btn-primary" onclick="addToCart(' + p.id + ')">+ Tambah</button>' +
              '</div>' +
            '</div>' +
          '</div>'
        );
      }).join("");
    }

    function addToCart(productId) {
      const product = CONFIG.produk.find(function (p) { return p.id === productId; });
      if (!product) return;

      const existing = cart.find(function (item) { return item.id === productId; });
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({
          id: product.id,
          nama: product.nama,
          harga: product.harga,
          qty: 1
        });
      }
      renderCart();
    }

    function updateQty(productId, delta) {
      const item = cart.find(function (i) { return i.id === productId; });
      if (!item) return;

      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(function (i) { return i.id !== productId; });
      }
      renderCart();
    }

    function renderCart() {
      const container = document.getElementById("cart-items");
      if (!container) return;

      if (cart.length === 0) {
        container.innerHTML = '<div class="cart-empty">Keranjang masih kosong. Silakan pilih paket di sebelah kiri.</div>';
      } else {
        container.innerHTML = cart.map(function (item) {
          return (
            '<div class="cart-item">' +
              '<div class="cart-item-info">' +
                '<div class="cart-item-name">' + escapeHtml(item.nama) + '</div>' +
                '<div class="cart-item-price">' + formatRupiah(item.harga) + ' x ' + item.qty + ' = <strong>' + formatRupiah(item.harga * item.qty) + '</strong></div>' +
              '</div>' +
              '<div class="qty-control">' +
                '<button type="button" class="qty-btn" onclick="updateQty(' + item.id + ', -1)">-</button>' +
                '<span>' + item.qty + '</span>' +
                '<button type="button" class="qty-btn" onclick="updateQty(' + item.id + ', 1)">+</button>' +
              '</div>' +
            '</div>'
          );
        }).join("");
      }

      const totalQty = cart.reduce(function (sum, i) { return sum + i.qty; }, 0);
      const totalHarga = cart.reduce(function (sum, i) { return sum + (i.harga * i.qty); }, 0);

      document.getElementById("total-qty").textContent = totalQty + " paket";
      document.getElementById("subtotal-price").textContent = formatRupiah(totalHarga);
      document.getElementById("grand-total").textContent = formatRupiah(totalHarga);
    }

    function renderDestinationBanks() {
      const select = document.getElementById("dest-bank");
      if (!select) return;

      select.innerHTML = CONFIG.rekeningTujuan.map(function (r) {
        return '<option value="' + escapeHtml(r.id) + '">' + escapeHtml(r.bank) + ': ' + escapeHtml(r.noRek) + ' a.n. ' + escapeHtml(r.atasNama) + '</option>';
      }).join("");
      updateDestBankInfo();
    }

    function updateDestBankInfo() {
      const selectedId = document.getElementById("dest-bank").value;
      const bankObj = CONFIG.rekeningTujuan.find(function (r) { return r.id === selectedId; });
      const infoBox = document.getElementById("dest-bank-info");

      if (bankObj && infoBox) {
        infoBox.innerHTML =
          'Silakan transfer sesuai total belanja ke rekening berikut:<br>' +
          '<strong>' + escapeHtml(bankObj.bank) + '</strong><br>' +
          'No. Rekening: <strong>' + escapeHtml(bankObj.noRek) + '</strong><br>' +
          'Atas Nama: <strong>' + escapeHtml(bankObj.atasNama) + '</strong><br>' +
          '<span style="color:#475569; font-size:0.8rem;">Keterangan: Bisa ditransfer dari bank mana saja (BI-FAST/Transfer Antarbank).</span>';
      }
    }

    function renderReceiptPaper(trx) {
      const itemsHtml = trx.items.map(function (item) {
        return (
          '<div class="struk-item">' +
            '<div>' + escapeHtml(item.nama) + '</div>' +
            '<div class="struk-row">' +
              '<span>' + item.qty + ' x ' + formatRupiah(item.harga) + '</span>' +
              '<span>' + formatRupiah(item.harga * item.qty) + '</span>' +
            '</div>' +
          '</div>'
        );
      }).join("");

      document.getElementById("struk-paper").innerHTML =
        '<div class="struk-header">' +
          '<div class="struk-doc-type">BUKTI PEMESANAN</div>' +
          '<h2>' + escapeHtml(CONFIG.namaToko) + '</h2>' +
          '<div>' + escapeHtml(CONFIG.alamatToko) + '</div>' +
          '<div>Email: ' + escapeHtml(CONFIG.emailPenjual) + '</div>' +
        '</div>' +
        '<div class="struk-meta">' +
          '<div class="struk-row"><span>No. Trx</span><span>' + trx.trxId + '</span></div>' +
          '<div class="struk-row"><span>Tanggal</span><span>' + trx.tanggalStr + '</span></div>' +
          '<div class="struk-row"><span>Pembeli</span><span>' + escapeHtml(trx.buyerName) + '</span></div>' +
          '<div class="struk-row"><span>No. HP</span><span>' + escapeHtml(trx.buyerPhone) + '</span></div>' +
          '<div>Email Pembeli: ' + escapeHtml(trx.buyerNote) + '</div>' +
        '</div>' +
        '<div class="struk-items">' +
          itemsHtml +
          '<div class="struk-row struk-total">' +
            '<span>TOTAL BAYAR</span>' +
            '<span>' + formatRupiah(trx.totalHarga) + '</span>' +
          '</div>' +
        '</div>' +
        '<div class="struk-payment">' +
          '<div><strong>INFO PEMBAYARAN (TRANSFER BANK)</strong></div>' +
          '<div class="struk-row"><span>Dari Bank</span><span>' + escapeHtml(trx.senderBank) + '</span></div>' +
          '<div class="struk-row"><span>a.n. Pengirim</span><span>' + escapeHtml(trx.senderAccountName) + '</span></div>' +
          '<div class="struk-row"><span>Tujuan</span><span>' + escapeHtml(trx.destBank.bank) + ': ' + escapeHtml(trx.destBank.noRek) + '</span></div>' +
          '<div class="struk-row"><span>Status</span><span><strong>MENUNGGU CEK MUTASI</strong></span></div>' +
        '</div>' +
        '<div class="struk-footer">Bukan bukti lunas.<br>Wajib teruskan konfirmasi ini ke <strong>' + escapeHtml(CONFIG.emailPenjual) + '</strong> untuk verifikasi.</div>';

      const emailItems = trx.items.map(function (i) {
        return "- " + i.nama + " (" + i.qty + "x) = " + formatRupiah(i.harga * i.qty);
      }).join("\n");

      lastEmailSubject = "Konfirmasi Pesanan - " + CONFIG.namaToko + " (" + trx.trxId + ")";
      lastEmailBody =
        "KONFIRMASI TRANSFER - " + CONFIG.namaToko + "\n" +
        "No. Trx: " + trx.trxId + "\n" +
        "Tanggal: " + trx.tanggalStr + "\n\n" +
        "Data Pembeli:\n" +
        "- Nama: " + trx.buyerName + "\n" +
        "- No. WhatsApp: " + trx.buyerPhone + "\n" +
        "- Email Pengiriman Templat: " + trx.buyerNote + "\n\n" +
        "Pesanan:\n" + emailItems + "\n" +
        "Total Bayar: " + formatRupiah(trx.totalHarga) + "\n\n" +
        "Info Transfer:\n" +
        "- Dari Bank: " + trx.senderBank + " (a.n. " + trx.senderAccountName + ")\n" +
        "- Tujuan: " + trx.destBank.bank + " " + trx.destBank.noRek + " a.n. " + trx.destBank.atasNama + "\n" +
        "- Status: MENUNGGU CEK MUTASI\n\n" +
        "(Mohon lampirkan foto/tangkapan layar bukti transfer Anda pada email ini sebelum menekan Kirim.)";

      const gmailBtn = document.getElementById("btn-email");
      gmailBtn.href =
        "https://mail.google.com/mail/?view=cm&fs=1" +
        "&to=" + encodeURIComponent(CONFIG.emailPenjual) +
        "&su=" + encodeURIComponent(lastEmailSubject) +
        "&body=" + encodeURIComponent(lastEmailBody);

      const mailtoFallbackBtn = document.getElementById("btn-mailto-fallback");
      mailtoFallbackBtn.href =
        "mailto:" + CONFIG.emailPenjual +
        "?subject=" + encodeURIComponent(lastEmailSubject) +
        "&body=" + encodeURIComponent(lastEmailBody);
    }

    function markEmailForwarded() {
      hasForwardedEmail = true;
      const closeBtn = document.getElementById("btn-close-modal");
      const notice = document.getElementById("email-mandatory-note");

      closeBtn.disabled = false;
      notice.classList.add("done");
      notice.innerHTML =
        "<strong>Gmail telah dibuka.</strong> Pastikan Anda melampirkan bukti transfer dan menekan tombol <strong>Kirim (Send)</strong> ke <strong>" + escapeHtml(CONFIG.emailPenjual) + "</strong>.";
    }

    function tutupStruk() {
      if (!hasForwardedEmail) {
        alert("Anda wajib meneruskan konfirmasi pesanan ke " + CONFIG.emailPenjual + " terlebih dahulu!");
        return;
      }
      document.getElementById("struk-modal").classList.remove("active");
      cart = [];
      currentTrx = null;
      hasForwardedEmail = false;
      renderCart();
      document.getElementById("checkout-form").reset();
      document.getElementById("custom-sender-bank-group").classList.add("hidden");
      updateDestBankInfo();
    }

    function init() {
      document.getElementById("store-title").textContent = CONFIG.namaToko;
      renderProducts();
      renderCart();
      renderDestinationBanks();

      document.getElementById("dest-bank").addEventListener("change", updateDestBankInfo);

      document.getElementById("sender-bank").addEventListener("change", function () {
        const customGroup = document.getElementById("custom-sender-bank-group");
        const customInput = document.getElementById("custom-sender-bank");
        if (this.value === "LAINNYA") {
          customGroup.classList.remove("hidden");
          customInput.required = true;
        } else {
          customGroup.classList.add("hidden");
          customInput.required = false;
          customInput.value = "";
        }
      });

      document.getElementById("checkout-form").addEventListener("submit", function (e) {
        e.preventDefault();

        if (cart.length === 0) {
          alert("Keranjang masih kosong! Pilih minimal 1 paket terlebih dahulu.");
          return;
        }

        const buyerName = document.getElementById("buyer-name").value.trim();
        const buyerPhone = document.getElementById("buyer-phone").value.trim();
        const buyerNote = document.getElementById("buyer-note").value.trim();
        const destBankId = document.getElementById("dest-bank").value;
        const destBank = CONFIG.rekeningTujuan.find(function (r) { return r.id === destBankId; });

        let senderBank = document.getElementById("sender-bank").value;
        if (senderBank === "LAINNYA") {
          senderBank = document.getElementById("custom-sender-bank").value.trim();
        }

        const senderAccountName = document.getElementById("sender-account-name").value.trim();
        const totalHarga = cart.reduce(function (sum, i) { return sum + (i.harga * i.qty); }, 0);
        const now = new Date();
        const tanggalStr =
          now.toLocaleDateString("id-ID", { day: "2-digit", month: "2-digit", year: "numeric" }) +
          " " +
          now.toLocaleTimeString("id-ID", { hour: "2-digit", minute: "2-digit" });

        const trxId =
          "TRX-" +
          now.getFullYear().toString().slice(-2) +
          String(now.getMonth() + 1).padStart(2, "0") +
          String(now.getDate()).padStart(2, "0") +
          "-" +
          Math.floor(1000 + Math.random() * 9000);

        currentTrx = {
          trxId: trxId,
          tanggalStr: tanggalStr,
          buyerName: buyerName,
          buyerPhone: buyerPhone,
          buyerNote: buyerNote,
          destBank: destBank,
          senderBank: senderBank,
          senderAccountName: senderAccountName,
          totalHarga: totalHarga,
          items: cart.map(function (i) { return Object.assign({}, i); })
        };

        hasForwardedEmail = false;
        const closeBtn = document.getElementById("btn-close-modal");
        const notice = document.getElementById("email-mandatory-note");

        closeBtn.disabled = true;
        notice.classList.remove("done");
        notice.innerHTML =
          "<strong>Wajib:</strong> Klik tombol <strong>Buka Gmail &amp; Kirim ke " + escapeHtml(CONFIG.emailPenjual) + "</strong> di bawah ini untuk meneruskan data pesanan Anda sebelum menutup halaman ini.";

        renderReceiptPaper(currentTrx);
        document.getElementById("struk-modal").classList.add("active");
      });

      document.getElementById("btn-email").addEventListener("click", function () {
        markEmailForwarded();
      });

      document.getElementById("btn-mailto-fallback").addEventListener("click", function () {
        markEmailForwarded();
      });
    }

    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", init);
    } else {
      init();
    }
  </script>
</body>
</html>
