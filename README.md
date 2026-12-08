<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Login & Rekap Absensi Tenaga Kontrak — MTsN 7 Tasikmalaya</title>
  <script src="https://accounts.google.com/gsi/client" async defer></script>
  <style>
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --primary: #0f766e;
      --primary-dark: #115e59;
      --accent: #0284c7;
      --admin: #334155;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --success-bg: #dcfce7;
      --success-text: #166534;
      --warn-bg: #fef3c7;
      --warn-text: #92400e;
      --danger-bg: #fee2e2;
      --danger-text: #991b1b;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding-bottom: 48px;
    }

    header {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: #fff;
      padding: 18px 20px;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.12);
    }

    .header-inner {
      max-width: 1160px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand h1 { font-size: 1.18rem; font-weight: 700; }
    .brand p { font-size: 0.82rem; opacity: 0.92; }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
    }
    .badge.connected { background: var(--success-bg); color: var(--success-text); }
    .badge.local { background: var(--warn-bg); color: var(--warn-text); }

    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      border-radius: 8px;
      padding: 9px 14px;
      font-size: 0.86rem;
      font-weight: 600;
      transition: 0.15s ease;
    }
    .btn-light { background: #fff; color: var(--primary-dark); }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-dark); }
    .btn-accent { background: var(--accent); color: #fff; }
    .btn-admin { background: var(--admin); color: #fff; }
    .btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: var(--danger-bg); color: var(--danger-text); padding: 6px 10px; font-size: 0.78rem; }

    .container {
      max-width: 1160px;
      margin: 22px auto 0;
      padding: 0 16px;
      display: grid;
      gap: 20px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 1px 4px rgba(15, 23, 42, 0.04);
    }

    .card h2 {
      font-size: 1.05rem;
      margin-bottom: 14px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border);
    }

    .login-box { max-width: 600px; margin: 10px auto; }

    .tab-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 16px;
      background: #f1f5f9;
      padding: 5px;
      border-radius: 10px;
    }
    .tab-btn { background: transparent; color: #475569; padding: 8px 12px; }
    .tab-btn.active { background: #fff; color: var(--primary-dark); box-shadow: 0 1px 3px rgba(0,0,0,0.08); }

    .google-signin-wrap {
      margin: 12px 0 16px;
      padding: 14px;
      background: #f8fafc;
      border: 1px dashed #cbd5e1;
      border-radius: 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .divider-text { text-align: center; font-size: 0.8rem; color: var(--muted); margin: 12px 0; }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(330px, 1fr));
      gap: 20px;
    }

    .clock-box {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 14px;
      margin-bottom: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .clock-time { font-size: 1.28rem; font-weight: 700; color: var(--primary-dark); }
    .clock-date { font-size: 0.8rem; color: var(--muted); }

    .form-group { margin-bottom: 12px; }
    label { display: block; font-size: 0.82rem; font-weight: 600; margin-bottom: 5px; color: #334155; }
    select, input[type="text"], input[type="password"], input[type="date"], input[type="url"], textarea {
      width: 100%;
      padding: 9px 11px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.9rem;
      font-family: inherit;
      background: #fff;
    }
    textarea { min-height: 74px; resize: vertical; }

    .btn-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 14px; }

    .alert {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 8px;
      font-size: 0.84rem;
      display: none;
    }
    .alert.show { display: block; }
    .alert.ok { background: var(--success-bg); color: var(--success-text); }
    .alert.warn { background: var(--warn-bg); color: var(--warn-text); }
    .alert.err { background: var(--danger-bg); color: var(--danger-text); }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 14px;
    }
    .action-group { display: flex; flex-wrap: wrap; gap: 8px; }
    .filters { display: flex; flex-wrap: wrap; gap: 10px; align-items: flex-end; }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
    th, td { padding: 10px 12px; text-align: left; border-bottom: 1px solid var(--border); white-space: nowrap; }
    td.wrap-col { white-space: normal; min-width: 220px; }
    th { background: #f8fafc; font-weight: 700; color: #334155; }

    .status-pill { padding: 3px 9px; border-radius: 999px; font-size: 0.76rem; font-weight: 700; display: inline-block; }
    .pill-hadir { background: var(--success-bg); color: var(--success-text); }
    .pill-terlambat { background: var(--warn-bg); color: var(--warn-text); }
    .pill-izin { background: #e0f2fe; color: #075985; }

    .print-header { display: none; }
    .print-filter-meta { display: none; }
    .print-signature-block { display: none; }

    .hidden { display: none !important; }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.5);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: #fff;
      border-radius: 14px;
      max-width: 540px;
      width: 100%;
      padding: 22px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
    }
    .modal h3 { margin-bottom: 10px; }
    .modal p { font-size: 0.84rem; color: var(--muted); margin-bottom: 14px; }
    .modal-footer { display: flex; justify-content: flex-end; gap: 10px; margin-top: 16px; }

    /* Tata Letak Cetak Arsip MTsN 7 Tasikmalaya */
    @media print {
      @page {
        size: A4 landscape;
        margin: 12mm;
      }

      body {
        background: #fff !important;
        color: #000 !important;
        padding-bottom: 0 !important;
        font-size: 10pt;
      }

      header,
      #loginSection,
      #pegawaiWorkspace,
      .toolbar,
      .modal-backdrop,
      .no-print {
        display: none !important;
      }

      .container {
        max-width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
        display: block !important;
      }

      .card {
        border: none !important;
        box-shadow: none !important;
        padding: 0 !important;
        border-radius: 0 !important;
      }

      .print-section-hidden {
        display: none !important;
      }

      .print-header {
        display: block !important;
        text-align: center;
        border-bottom: 2px solid #000;
        padding-bottom: 8px;
        margin-bottom: 10px;
      }

      .print-header .instansi {
        font-size: 11pt;
        font-weight: 700;
        text-transform: uppercase;
        letter-spacing: 0.4px;
      }

      .print-header .madrasah {
        font-size: 13pt;
        font-weight: 800;
        margin: 2px 0;
      }

      .print-header .alamat {
        font-size: 9pt;
        color: #222;
      }

      .print-filter-meta {
        display: block !important;
        font-size: 9.5pt;
        margin-bottom: 10px;
        padding: 6px 8px;
        border: 1px solid #444;
        background: #f8fafc !important;
      }

      .card h2 {
        border-bottom: 1px solid #000;
        margin-bottom: 8px;
        padding-bottom: 4px;
        font-size: 11.5pt;
      }

      .table-wrap {
        overflow: visible !important;
      }

      table {
        width: 100% !important;
        border-collapse: collapse !important;
        font-size: 9pt !important;
      }

      th, td {
        border: 1px solid #333 !important;
        padding: 6px 8px !important;
        white-space: normal !important;
      }

      th {
        background: #eef2f6 !important;
        color: #000 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .status-pill {
        border: 1px solid #444;
        background: transparent !important;
        color: #000 !important;
        padding: 1px 6px;
        font-size: 8pt;
      }

      .print-signature-block {
        display: flex !important;
        justify-content: space-between;
        align-items: flex-start;
        gap: 24px;
        margin-top: 22px;
        page-break-inside: avoid;
        break-inside: avoid;
      }

      .sig-col {
        width: 46%;
        text-align: center;
        font-size: 9.5pt;
        line-height: 1.45;
      }

      .sig-role-top {
        margin-bottom: 4px;
      }

      .sig-space {
        height: 58px;
      }

      .sig-name {
        font-weight: 700;
        text-decoration: underline;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <div class="brand">
        <h1>Absensi & Agenda Tenaga Kontrak — MTsN 7 Tasikmalaya</h1>
        <p id="sessionSubtitle">5 Hari Kerja (Sen–Jum) • Hadir maks. 07:00 WIB • Pulang 15:30 WIB (Jumat 16:00 WIB)</p>
      </div>
      <div class="header-actions">
        <span id="connBadge" class="badge local">Mode Lokal</span>
        <button id="btnSync" class="btn-light hidden" type="button">Sinkronkan</button>
        <button id="btnOpenSettings" class="btn-light" type="button">Pengaturan</button>
        <button id="btnLogout" class="btn-light hidden" type="button">Keluar</button>
      </div>
    </div>
  </header>

  <main class="container">
    <!-- Halaman Login Tenaga Kontrak & Admin TU -->
    <section id="loginSection" class="card login-box">
      <h2>Masuk Sistem — MTsN 7 Tasikmalaya</h2>

      <div class="tab-row">
        <button id="tabPegawai" class="tab-btn active" type="button">Tenaga Kontrak</button>
        <button id="tabAdminTu" class="tab-btn" type="button">Admin TU</button>
      </div>

      <!-- Panel Login Tenaga Kontrak -->
      <div id="pegawaiLoginPanel">
        <p style="font-size:0.85rem; color:var(--muted); margin-bottom:10px;">
          Masuk dengan akun Google terdaftar atau PIN akun tenaga kontrak (hanya mengakses data sendiri).
        </p>

        <div class="google-signin-wrap">
          <div id="googleBtnContainer"></div>
          <span id="googleHint" style="font-size:0.78rem; color:var(--muted);">
            Atur Google Client ID di menu <strong>Pengaturan</strong> untuk mengaktifkan Google Sign-In.
          </span>
        </div>

        <div class="divider-text">— atau login dengan akun tenaga kontrak —</div>

        <form id="localLoginForm">
          <div class="form-group">
            <label for="loginPegawaiSelect">Nama Tenaga Kontrak</label>
            <select id="loginPegawaiSelect" required></select>
          </div>
          <div class="form-group">
            <label for="loginPinInput">PIN Akun (bawaan: 1234)</label>
            <input id="loginPinInput" type="password" placeholder="Masukkan PIN akun" required />
          </div>
          <button class="btn-primary" type="submit" style="width:100%;">Masuk sebagai Tenaga Kontrak</button>
        </form>
      </div>

      <!-- Panel Login Admin TU -->
      <div id="adminTuLoginPanel" class="hidden">
        <p style="font-size:0.85rem; color:var(--muted); margin-bottom:12px;">
          Khusus pihak Tata Usaha (TU) MTsN 7 Tasikmalaya untuk memantau, mencetak, dan mengekspor rekap absensi serta agenda seluruh tenaga kontrak.
        </p>
        <form id="adminTuLoginForm">
          <div class="form-group">
            <label for="adminTuKeyInput">Kode Akses Admin TU (bawaan: TU-MTN7-2026)</label>
            <input id="adminTuKeyInput" type="password" placeholder="Masukkan kode akses Admin TU" required />
          </div>
          <button class="btn-admin" type="submit" style="width:100%;">Masuk Mode Admin TU</button>
        </form>
      </div>

      <div id="loginAlert" class="alert"></div>
    </section>

    <!-- Workspace Tenaga Kontrak -->
    <div id="pegawaiWorkspace" class="hidden" style="display:grid; gap:20px;">
      <div class="grid-2">
        <section class="card">
          <h2>Absensi — <span id="activeUserNameAbsen">-</span></h2>
          <div class="clock-box">
            <div>
              <div id="liveDate" class="clock-date">-</div>
              <div id="liveClock" class="clock-time">00:00:00</div>
            </div>
            <div id="scheduleInfo" style="text-align:right; font-size:0.78rem; color:#334155;">
              Batas Hadir: <strong>07:00 WIB</strong><br />
              Pulang: <strong>15:30 WIB</strong>
            </div>
          </div>

          <div class="form-group">
            <label for="statusSelect">Status Kehadiran</label>
            <select id="statusSelect">
              <option value="Hadir">Hadir</option>
              <option value="Izin">Izin</option>
              <option value="Sakit">Sakit</option>
              <option value="Dinas">Dinas</option>
            </select>
          </div>

          <div class="form-group">
            <label for="keteranganInput">Keterangan (opsional)</label>
            <input id="keteranganInput" type="text" placeholder="Contoh: Tugas piket / keperluan dinas" />
          </div>

          <div class="btn-row">
            <button id="btnMasuk" class="btn-primary" type="button">Absen Masuk</button>
            <button id="btnPulang" class="btn-accent" type="button">Absen Pulang</button>
          </div>
          <div id="formAlert" class="alert"></div>
        </section>

        <section class="card">
          <h2>Agenda Sehari-hari untuk Laporan (Laop)</h2>
          <form id="agendaForm">
            <div class="form-group">
              <label for="agendaUraian">Uraian Agenda / Kegiatan Harian</label>
              <textarea id="agendaUraian" placeholder="Tuliskan rincian kegiatan harian Anda hari ini..." required></textarea>
            </div>
            <div class="form-group">
              <label for="agendaOutput">Output / Hasil Laporan</label>
              <input id="agendaOutput" type="text" placeholder="Contoh: Rekap / dokumen / tindak lanjut selesai" />
            </div>
            <div class="form-group">
              <label for="agendaStatus">Status Laporan</label>
              <select id="agendaStatus">
                <option value="Selesai">Selesai</option>
                <option value="Proses">Proses</option>
                <option value="Menunggu Tindak Lanjut">Menunggu Tindak Lanjut</option>
              </select>
            </div>
            <button class="btn-primary" type="submit">Simpan Agenda Laporan</button>
          </form>
          <div id="agendaAlert" class="alert"></div>
        </section>
      </div>

      <section class="card">
        <h2>Rekap Absensi Saya</h2>
        <div class="toolbar">
          <div class="filters">
            <div>
              <label for="userFilterAbsenTgl">Filter Tanggal</label>
              <input id="userFilterAbsenTgl" type="date" />
            </div>
            <button id="btnUserResetAbsen" class="btn-outline" type="button">Reset</button>
          </div>
          <button id="btnUserExportAbsen" class="btn-primary" type="button">Export Absensi Saya (CSV)</button>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Tanggal</th>
                <th>Hari</th>
                <th>Nama</th>
                <th>Jam Masuk</th>
                <th>Jam Pulang</th>
                <th>Batas Pulang</th>
                <th>Status</th>
                <th>Keterangan</th>
              </tr>
            </thead>
            <tbody id="userAbsensiBody"></tbody>
          </table>
        </div>
      </section>

      <section class="card">
        <h2>Rekap Agenda Harian Saya</h2>
        <div class="toolbar">
          <div class="filters">
            <div>
              <label for="userFilterAgendaTgl">Filter Tanggal</label>
              <input id="userFilterAgendaTgl" type="date" />
            </div>
            <button id="btnUserResetAgenda" class="btn-outline" type="button">Reset</button>
          </div>
          <button id="btnUserExportAgenda" class="btn-accent" type="button">Export Agenda Saya (CSV)</button>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Tanggal</th>
                <th>Nama</th>
                <th>Uraian Agenda</th>
                <th>Output / Hasil Laporan</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody id="userAgendaBody"></tbody>
          </table>
        </div>
      </section>
    </div>

    <!-- Workspace Admin TU (Seluruh Tenaga Kontrak MTsN 7 Tasikmalaya) -->
    <div id="adminTuWorkspace" class="hidden" style="display:grid; gap:20px;">
      <section id="adminAbsensiCard" class="card">
        <div class="print-header">
          <div class="instansi">Kementerian Agama Republik Indonesia • Kantor Kementerian Agama Kab. Tasikmalaya</div>
          <div class="madrasah">ARSIP REKAP ABSENSI TENAGA KONTRAK — MTsN 7 TASIKMALAYA</div>
          <div class="alamat">Kabupaten Tasikmalaya, Jawa Barat • Ketentuan 5 Hari Kerja (Hadir maks. 07:00 WIB, Pulang 15:30 WIB / Jumat 16:00 WIB)</div>
        </div>

        <h2>Rekap Absensi Seluruh Tenaga Kontrak — MTsN 7 Tasikmalaya</h2>
        <div id="printAbsenMeta" class="print-filter-meta"></div>

        <div class="toolbar">
          <div class="filters">
            <div>
              <label for="adminFilterAbsenTgl">Filter Tanggal</label>
              <input id="adminFilterAbsenTgl" type="date" />
            </div>
            <div>
              <label for="adminFilterAbsenPeg">Filter Tenaga Kontrak</label>
              <select id="adminFilterAbsenPeg">
                <option value="">Semua Tenaga Kontrak</option>
              </select>
            </div>
            <button id="btnAdminResetAbsen" class="btn-outline" type="button">Reset</button>
          </div>
          <div class="action-group">
            <button id="btnAdminPrintAbsen" class="btn-admin" type="button">Cetak Rekap Absensi</button>
            <button id="btnAdminExportAbsen" class="btn-primary" type="button">Export Absensi CSV</button>
          </div>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Tanggal</th>
                <th>Hari</th>
                <th>Nama</th>
                <th>Jam Masuk</th>
                <th>Jam Pulang</th>
                <th>Batas Pulang</th>
                <th>Status</th>
                <th>Keterangan</th>
              </tr>
            </thead>
            <tbody id="adminAbsensiBody"></tbody>
          </table>
        </div>

        <div class="print-signature-block">
          <div class="sig-col">
            <div class="sig-role-top">Mengetahui,<br />Kepala Tata Usaha MTsN 7 Tasikmalaya</div>
            <div class="sig-space"></div>
            <div class="sig-name">U Sofyan, S.Ag</div>
          </div>
          <div class="sig-col">
            <div class="sig-role-top">Mengesahkan,<br />Kepala MTsN 7 Tasikmalaya</div>
            <div class="sig-space"></div>
            <div class="sig-name">Agus Nana Nuryana, M.M.Pd</div>
          </div>
        </div>
      </section>

      <section id="adminAgendaCard" class="card">
        <div class="print-header">
          <div class="instansi">Kementerian Agama Republik Indonesia • Kantor Kementerian Agama Kab. Tasikmalaya</div>
          <div class="madrasah">ARSIP AGENDA SEHARI-HARI TENAGA KONTRAK — MTsN 7 TASIKMALAYA</div>
          <div class="alamat">Kabupaten Tasikmalaya, Jawa Barat • Dokumentasi Laporan Kegiatan Harian Tata Usaha</div>
        </div>

        <h2>Rekap Agenda Sehari-hari Seluruh Tenaga Kontrak (Laporan TU)</h2>
        <div id="printAgendaMeta" class="print-filter-meta"></div>

        <div class="toolbar">
          <div class="filters">
            <div>
              <label for="adminFilterAgendaTgl">Filter Tanggal</label>
              <input id="adminFilterAgendaTgl" type="date" />
            </div>
            <div>
              <label for="adminFilterAgendaPeg">Filter Tenaga Kontrak</label>
              <select id="adminFilterAgendaPeg">
                <option value="">Semua Tenaga Kontrak</option>
              </select>
            </div>
            <button id="btnAdminResetAgenda" class="btn-outline" type="button">Reset</button>
          </div>
          <div class="action-group">
            <button id="btnAdminPrintAgenda" class="btn-admin" type="button">Cetak Rekap Agenda</button>
            <button id="btnAdminExportAgenda" class="btn-accent" type="button">Export Agenda CSV</button>
          </div>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Tanggal</th>
                <th>Nama</th>
                <th>Uraian Agenda</th>
                <th>Output / Hasil Laporan</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody id="adminAgendaBody"></tbody>
          </table>
        </div>

        <div class="print-signature-block">
          <div class="sig-col">
            <div class="sig-role-top">Mengetahui,<br />Kepala Tata Usaha MTsN 7 Tasikmalaya</div>
            <div class="sig-space"></div>
            <div class="sig-name">U Sofyan, S.Ag</div>
          </div>
          <div class="sig-col">
            <div class="sig-role-top">Mengesahkan,<br />Kepala MTsN 7 Tasikmalaya</div>
            <div class="sig-space"></div>
            <div class="sig-name">Agus Nana Nuryana, M.M.Pd</div>
          </div>
        </div>
      </section>
    </div>
  </main>

  <!-- Modal Pengaturan -->
  <div id="settingsModal" class="modal-backdrop">
    <div class="modal">
      <h3>Pengaturan Sheets Pusat, Google Sign-In & Admin TU</h3>
      <p>Atur Web App URL Google Apps Script, Google Client ID, dan kode akses Admin TU MTsN 7 Tasikmalaya.</p>
      <div class="form-group">
        <label for="webAppUrlInput">Web App URL Google Apps Script (/exec)</label>
        <input id="webAppUrlInput" type="url" placeholder="https://script.google.com/macros/s/.../exec" />
      </div>
      <div class="form-group">
        <label for="googleClientIdInput">Google OAuth Client ID (opsional)</label>
        <input id="googleClientIdInput" type="text" placeholder="xxxxx.apps.googleusercontent.com" />
      </div>
      <div class="form-group">
        <label for="adminPasscodeInput">Kode Akses Admin TU</label>
        <input id="adminPasscodeInput" type="text" placeholder="TU-MTN7-2026" />
      </div>
      <div class="modal-footer">
        <button id="btnCloseSettings" class="btn-outline" type="button">Batal</button>
        <button id="btnSaveSettings" class="btn-primary" type="button">Simpan</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_URL_KEY = "mtsn7_webapp_url_v6";
    const STORAGE_CLIENT_ID_KEY = "mtsn7_google_client_id_v6";
    const STORAGE_ADMIN_KEY = "mtsn7_admin_tu_key_v6";
    const STORAGE_PEGAWAI_KEY = "mtsn7_pegawai_v6";
    const STORAGE_ABSENSI_KEY = "mtsn7_absensi_v6";
    const STORAGE_AGENDA_KEY = "mtsn7_agenda_v6";
    const STORAGE_SESSION_KEY = "mtsn7_session_v6";

    const DEFAULT_PEGAWAI = [
      { ID: "TK-001", Nama: "Lutfi Faridz Hermawan, S.Pd.", Jabatan: "Tenaga Kontrak", Email: "", Pin: "1234", Status: "Aktif" },
      { ID: "TK-002", Nama: "Rifki Agustian, S.Pd.", Jabatan: "Tenaga Kontrak", Email: "", Pin: "1234", Status: "Aktif" },
      { ID: "TK-003", Nama: "Arif Ridwan Syaripudin, S.Sn.", Jabatan: "Tenaga Kontrak", Email: "", Pin: "1234", Status: "Aktif" },
      { ID: "TK-004", Nama: "Doni Jaya Suteja, M.Pd.", Jabatan: "Tenaga Kontrak", Email: "", Pin: "1234", Status: "Aktif" },
      { ID: "TK-005", Nama: "Muthmainatul Fuadah, S.Pd.", Jabatan: "Tenaga Kontrak", Email: "", Pin: "1234", Status: "Aktif" },
      { ID: "TK-006", Nama: "Jaenudin", Jabatan: "Tenaga Kontrak", Email: "", Pin: "1234", Status: "Aktif" }
    ];

    let state = {
      webAppUrl: localStorage.getItem(STORAGE_URL_KEY) || "",
      googleClientId: localStorage.getItem(STORAGE_CLIENT_ID_KEY) || "",
      adminKey: localStorage.getItem(STORAGE_ADMIN_KEY) || "TU-MTN7-2026",
      pegawai: JSON.parse(localStorage.getItem(STORAGE_PEGAWAI_KEY) || "null") || DEFAULT_PEGAWAI,
      absensi: JSON.parse(localStorage.getItem(STORAGE_ABSENSI_KEY) || "[]"),
      agenda: JSON.parse(localStorage.getItem(STORAGE_AGENDA_KEY) || "[]"),
      session: JSON.parse(localStorage.getItem(STORAGE_SESSION_KEY) || "null")
    };

    function saveLocal() {
      localStorage.setItem(STORAGE_PEGAWAI_KEY, JSON.stringify(state.pegawai));
      localStorage.setItem(STORAGE_ABSENSI_KEY, JSON.stringify(state.absensi));
      localStorage.setItem(STORAGE_AGENDA_KEY, JSON.stringify(state.agenda));
      localStorage.setItem(STORAGE_SESSION_KEY, JSON.stringify(state.session));
    }

    function todayISO() {
      const now = new Date();
      return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, "0")}-${String(now.getDate()).padStart(2, "0")}`;
    }

    function currentTimeStr() {
      return new Date().toTimeString().slice(0, 8);
    }

    function getDayInfo(dateObj = new Date()) {
      const day = dateObj.getDay();
      const names = ["Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu"];
      return {
        day,
        dayName: names[day],
        isWorkday: day >= 1 && day <= 5,
        pulangStandar: day === 5 ? "16:00" : "15:30"
      };
    }

    function updateClock() {
      const now = new Date();
      const info = getDayInfo(now);
      const clockEl = document.getElementById("liveClock");
      const dateEl = document.getElementById("liveDate");
      const schedEl = document.getElementById("scheduleInfo");
      if (clockEl) clockEl.textContent = now.toLocaleTimeString("id-ID", { hour12: false });
      if (dateEl) dateEl.textContent = now.toLocaleDateString("id-ID", { weekday: "long", day: "numeric", month: "long", year: "numeric" });
      if (schedEl) {
        schedEl.innerHTML = info.isWorkday
          ? `Batas Hadir: <strong>07:00 WIB</strong><br />Pulang: <strong>${info.pulangStandar} WIB</strong>`
          : `<strong>Hari Libur</strong> (Sen–Jum)<br />Batas Hadir: <strong>07:00 WIB</strong>`;
      }
    }

    function showAlert(id, msg, type = "ok") {
      const el = document.getElementById(id);
      if (!el) return;
      el.textContent = msg;
      el.className = `alert show ${type}`;
    }

    function setConnectedBadge(ok) {
      const badge = document.getElementById("connBadge");
      badge.textContent = ok ? "Terhubung Sheets Pusat" : "Mode Lokal";
      badge.className = `badge ${ok ? "connected" : "local"}`;
    }

    function renderPegawaiOptions() {
      const loginSel = document.getElementById("loginPegawaiSelect");
      const adminAbsenSel = document.getElementById("adminFilterAbsenPeg");
      const adminAgendaSel = document.getElementById("adminFilterAgendaPeg");

      const prevA = adminAbsenSel.value;
      const prevG = adminAgendaSel.value;

      loginSel.innerHTML = "";
      adminAbsenSel.innerHTML = `<option value="">Semua Tenaga Kontrak</option>`;
      adminAgendaSel.innerHTML = `<option value="">Semua Tenaga Kontrak</option>`;

      state.pegawai.forEach((p) => {
        const o1 = document.createElement("option");
        o1.value = p.ID;
        o1.textContent = p.Nama;
        loginSel.appendChild(o1);

        const o2 = document.createElement("option");
        o2.value = p.ID;
        o2.textContent = p.Nama;
        adminAbsenSel.appendChild(o2);

        const o3 = document.createElement("option");
        o3.value = p.ID;
        o3.textContent = p.Nama;
        adminAgendaSel.appendChild(o3);
      });

      adminAbsenSel.value = prevA;
      adminAgendaSel.value = prevG;
    }

    function applySessionView() {
      const loginSec = document.getElementById("loginSection");
      const pegWs = document.getElementById("pegawaiWorkspace");
      const adminWs = document.getElementById("adminTuWorkspace");
      const btnLogout = document.getElementById("btnLogout");
      const btnSync = document.getElementById("btnSync");
      const subtitle = document.getElementById("sessionSubtitle");

      loginSec.classList.add("hidden");
      pegWs.classList.add("hidden");
      adminWs.classList.add("hidden");
      btnLogout.classList.add("hidden");
      btnSync.classList.add("hidden");

      if (!state.session) {
        loginSec.classList.remove("hidden");
        subtitle.textContent = "5 Hari Kerja (Sen–Jum) • Hadir maks. 07:00 WIB • Pulang 15:30 WIB (Jumat 16:00 WIB)";
        return;
      }

      btnLogout.classList.remove("hidden");
      btnSync.classList.remove("hidden");

      if (state.session.role === "admin") {
        adminWs.classList.remove("hidden");
        subtitle.textContent = "Mode Admin TU — Rekap & Cetak Absensi serta Agenda Seluruh Tenaga Kontrak MTsN 7 Tasikmalaya";
        renderAdminAbsensi();
        renderAdminAgenda();
      } else if (state.session.role === "pegawai" && state.session.user) {
        pegWs.classList.remove("hidden");
        document.getElementById("activeUserNameAbsen").textContent = state.session.user.Nama;
        subtitle.textContent = `Masuk sebagai: ${state.session.user.Nama} (${state.session.user.ID}) — MTsN 7 Tasikmalaya`;
        renderUserAbsensi();
        renderUserAgenda();
      }
    }

    document.getElementById("tabPegawai").addEventListener("click", () => {
      document.getElementById("tabPegawai").classList.add("active");
      document.getElementById("tabAdminTu").classList.remove("active");
      document.getElementById("pegawaiLoginPanel").classList.remove("hidden");
      document.getElementById("adminTuLoginPanel").classList.add("hidden");
    });

    document.getElementById("tabAdminTu").addEventListener("click", () => {
      document.getElementById("tabAdminTu").classList.add("active");
      document.getElementById("tabPegawai").classList.remove("active");
      document.getElementById("adminTuLoginPanel").classList.remove("hidden");
      document.getElementById("pegawaiLoginPanel").classList.add("hidden");
    });

    function parseJwt(token) {
      const base64Url = token.split(".")[1];
      const base64 = base64Url.replace(/-/g, "+").replace(/_/g, "/");
      const jsonPayload = decodeURIComponent(
        atob(base64)
          .split("")
          .map((c) => "%" + ("00" + c.charCodeAt(0).toString(16)).slice(-2))
          .join("")
      );
      return JSON.parse(jsonPayload);
    }

    window.handleGoogleCredentialResponse = async function (response) {
      try {
        const profile = parseJwt(response.credential);
        const email = String(profile.email || "").toLowerCase();
        const gName = String(profile.name || "").toLowerCase();

        let matched = state.pegawai.find((p) => String(p.Email || "").toLowerCase() === email);
        if (!matched && gName) {
          matched = state.pegawai.find((p) => String(p.Nama || "").toLowerCase().includes(gName.split(" ")[0]));
        }

        if (!matched) {
          showAlert("loginAlert", `Akun Google (${email}) belum terdaftar pada tenaga kontrak MTsN 7 Tasikmalaya.`, "err");
          return;
        }

        matched.Email = email;
        state.session = { role: "pegawai", user: matched };
        saveLocal();
        await sendToSheets({ action: "linkEmailPegawai", pegawaiId: matched.ID, email });
        applySessionView();
        await syncFromSheets();
      } catch (err) {
        showAlert("loginAlert", "Gagal memverifikasi akun Google.", "err");
      }
    };

    function initGoogleSignIn() {
      const hint = document.getElementById("googleHint");
      if (!state.googleClientId || !window.google || !window.google.accounts) {
        hint.innerHTML = state.googleClientId
          ? "Memuat layanan Google Sign-In..."
          : "Atur Google Client ID di menu <strong>Pengaturan</strong> untuk mengaktifkan Google Sign-In.";
        return;
      }
      hint.textContent = "Google Sign-In aktif";
      window.google.accounts.id.initialize({
        client_id: state.googleClientId,
        callback: window.handleGoogleCredentialResponse
      });
      window.google.accounts.id.renderButton(document.getElementById("googleBtnContainer"), {
        theme: "outline",
        size: "large",
        text: "signin_with",
        shape: "pill"
      });
    }

    document.getElementById("localLoginForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const pegId = document.getElementById("loginPegawaiSelect").value;
      const pin = document.getElementById("loginPinInput").value.trim();
      const peg = state.pegawai.find((p) => String(p.ID) === String(pegId));
      if (!peg) return;

      if (pin !== (peg.Pin || "1234")) {
        showAlert("loginAlert", "PIN salah. PIN bawaan adalah 1234.", "err");
        return;
      }

      state.session = { role: "pegawai", user: peg };
      saveLocal();
      document.getElementById("loginPinInput").value = "";
      applySessionView();
      await syncFromSheets();
    });

    document.getElementById("adminTuLoginForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const key = document.getElementById("adminTuKeyInput").value.trim();
      if (key !== state.adminKey) {
        showAlert("loginAlert", "Kode akses Admin TU salah.", "err");
        return;
      }

      state.session = { role: "admin" };
      saveLocal();
      document.getElementById("adminTuKeyInput").value = "";
      applySessionView();
      await syncFromSheets();
    });

    document.getElementById("btnLogout").addEventListener("click", () => {
      state.session = null;
      saveLocal();
      applySessionView();
    });

    function buildAbsensiRowsHtml(rows) {
      if (!rows.length) {
        return `<tr><td colspan="8" style="text-align:center; color:var(--muted);">Belum ada data absensi.</td></tr>`;
      }
      return rows
        .slice()
        .reverse()
        .map((row) => {
          const status = row.Status || "Hadir";
          let pillClass = "pill-hadir";
          if (status.toLowerCase().includes("terlambat") || status.toLowerCase().includes("pulang")) {
            pillClass = "pill-terlambat";
          } else if (status !== "Hadir") {
            pillClass = "pill-izin";
          }
          return `
            <tr>
              <td>${row.Tanggal}</td>
              <td>${row.Hari || "-"}</td>
              <td>${row.Nama}</td>
              <td>${row["Jam Masuk"] || "-"}</td>
              <td>${row["Jam Pulang"] || "-"}</td>
              <td>${row["Jam Pulang Standar"] || "15:30"}</td>
              <td><span class="status-pill ${pillClass}">${status}</span></td>
              <td>${row.Keterangan || "-"}</td>
            </tr>
          `;
        })
        .join("");
    }

    function buildAgendaRowsHtml(rows) {
      if (!rows.length) {
        return `<tr><td colspan="5" style="text-align:center; color:var(--muted);">Belum ada agenda laporan.</td></tr>`;
      }
      return rows
        .slice()
        .reverse()
        .map(
          (row) => `
            <tr>
              <td>${row.Tanggal}</td>
              <td>${row.Nama}</td>
              <td class="wrap-col">${row["Uraian Agenda"] || "-"}</td>
              <td class="wrap-col">${row["Output / Hasil Laporan"] || "-"}</td>
              <td><span class="status-pill pill-hadir">${row["Status Laporan"] || "Selesai"}</span></td>
            </tr>
          `
        )
        .join("");
    }

    function getFilteredUserAbsensi() {
      const u = state.session?.user;
      if (!u) return [];
      const tgl = document.getElementById("userFilterAbsenTgl").value;
      return state.absensi.filter((r) => {
        const isMine =
          String(r["ID Pegawai"]) === String(u.ID) ||
          (u.Email && String(r.Email || "").toLowerCase() === String(u.Email).toLowerCase());
        const matchTgl = !tgl || String(r.Tanggal) === tgl;
        return isMine && matchTgl;
      });
    }

    function getFilteredUserAgenda() {
      const u = state.session?.user;
      if (!u) return [];
      const tgl = document.getElementById("userFilterAgendaTgl").value;
      return state.agenda.filter((r) => {
        const isMine =
          String(r["ID Pegawai"]) === String(u.ID) ||
          (u.Email && String(r.Email || "").toLowerCase() === String(u.Email).toLowerCase());
        const matchTgl = !tgl || String(r.Tanggal) === tgl;
        return isMine && matchTgl;
      });
    }

    function renderUserAbsensi() {
      document.getElementById("userAbsensiBody").innerHTML = buildAbsensiRowsHtml(getFilteredUserAbsensi());
    }

    function renderUserAgenda() {
      document.getElementById("userAgendaBody").innerHTML = buildAgendaRowsHtml(getFilteredUserAgenda());
    }

    function getPegawaiNameById(id) {
      if (!id) return "Semua Tenaga Kontrak";
      const found = state.pegawai.find((p) => String(p.ID) === String(id));
      return found ? found.Nama : id;
    }

    function updatePrintMeta() {
      const nowStr = new Date().toLocaleString("id-ID");
      const absenTgl = document.getElementById("adminFilterAbsenTgl").value || "Semua Tanggal";
      const absenPeg = getPegawaiNameById(document.getElementById("adminFilterAbsenPeg").value);
      const absenCount = getFilteredAdminAbsensi().length;
      document.getElementById("printAbsenMeta").innerHTML =
        `<strong>Filter Tanggal:</strong> ${absenTgl} &nbsp;|&nbsp; <strong>Pegawai:</strong> ${absenPeg} &nbsp;|&nbsp; <strong>Jumlah Baris:</strong> ${absenCount} &nbsp;|&nbsp; <strong>Dicetak:</strong> ${nowStr}`;

      const agendaTgl = document.getElementById("adminFilterAgendaTgl").value || "Semua Tanggal";
      const agendaPeg = getPegawaiNameById(document.getElementById("adminFilterAgendaPeg").value);
      const agendaCount = getFilteredAdminAgenda().length;
      document.getElementById("printAgendaMeta").innerHTML =
        `<strong>Filter Tanggal:</strong> ${agendaTgl} &nbsp;|&nbsp; <strong>Pegawai:</strong> ${agendaPeg} &nbsp;|&nbsp; <strong>Jumlah Baris:</strong> ${agendaCount} &nbsp;|&nbsp; <strong>Dicetak:</strong> ${nowStr}`;
    }

    function getFilteredAdminAbsensi() {
      const tgl = document.getElementById("adminFilterAbsenTgl").value;
      const peg = document.getElementById("adminFilterAbsenPeg").value;
      return state.absensi.filter((r) => {
        const matchTgl = !tgl || String(r.Tanggal) === tgl;
        const matchPeg = !peg || String(r["ID Pegawai"]) === peg;
        return matchTgl && matchPeg;
      });
    }

    function getFilteredAdminAgenda() {
      const tgl = document.getElementById("adminFilterAgendaTgl").value;
      const peg = document.getElementById("adminFilterAgendaPeg").value;
      return state.agenda.filter((r) => {
        const matchTgl = !tgl || String(r.Tanggal) === tgl;
        const matchPeg = !peg || String(r["ID Pegawai"]) === peg;
        return matchTgl && matchPeg;
      });
    }

    function renderAdminAbsensi() {
      document.getElementById("adminAbsensiBody").innerHTML = buildAbsensiRowsHtml(getFilteredAdminAbsensi());
      updatePrintMeta();
    }

    function renderAdminAgenda() {
      document.getElementById("adminAgendaBody").innerHTML = buildAgendaRowsHtml(getFilteredAdminAgenda());
      updatePrintMeta();
    }

    function printSingleSection(sectionId) {
      updatePrintMeta();
      const absenCard = document.getElementById("adminAbsensiCard");
      const agendaCard = document.getElementById("adminAgendaCard");

      if (sectionId === "adminAbsensiCard") {
        absenCard.classList.remove("print-section-hidden");
        agendaCard.classList.add("print-section-hidden");
      } else {
        agendaCard.classList.remove("print-section-hidden");
        absenCard.classList.add("print-section-hidden");
      }

      window.print();

      setTimeout(() => {
        absenCard.classList.remove("print-section-hidden");
        agendaCard.classList.remove("print-section-hidden");
      }, 400);
    }

    document.getElementById("btnAdminPrintAbsen").addEventListener("click", () => printSingleSection("adminAbsensiCard"));
    document.getElementById("btnAdminPrintAgenda").addEventListener("click", () => printSingleSection("adminAgendaCard"));

    async function sendToSheets(payload) {
      if (!state.webAppUrl) {
        setConnectedBadge(false);
        return { ok: false, reason: "Web App URL belum diatur." };
      }
      const cleanUrl = state.webAppUrl.trim();
      try {
        await fetch(cleanUrl, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        });
        await new Promise((r) => setTimeout(r, 900));
        const synced = await syncFromSheets();
        if (synced) return { ok: true };

        const queryUrl = `${cleanUrl}${cleanUrl.includes("?") ? "&" : "?"}action=write&payload=${encodeURIComponent(JSON.stringify(payload))}`;
        const res = await fetch(queryUrl);
        const json = await res.json();
        if (json.status === "success") {
          await syncFromSheets();
          return { ok: true };
        }
        return { ok: false, reason: json.message || "Gagal menulis ke Sheets." };
      } catch (err) {
        setConnectedBadge(false);
        return { ok: false, reason: "Gagal terhubung ke Google Sheets pusat." };
      }
    }

    async function syncFromSheets() {
      if (!state.webAppUrl) {
        setConnectedBadge(false);
        return false;
      }
      try {
        const params = new URLSearchParams({ t: String(Date.now()) });
        if (state.session?.role === "admin") {
          params.set("admin", "1");
        } else if (state.session?.role === "pegawai" && state.session.user) {
          params.set("pegawaiId", state.session.user.ID);
          if (state.session.user.Email) params.set("email", state.session.user.Email);
        }

        const res = await fetch(`${state.webAppUrl.trim()}?${params.toString()}`);
        const data = await res.json();
        if (data && data.status === "success") {
          if (Array.isArray(data.pegawai) && data.pegawai.length > 0) {
            state.pegawai = data.pegawai.map((p) => ({ ...p, Pin: p.Pin || "1234" }));
            renderPegawaiOptions();
          }
          if (Array.isArray(data.absensi)) state.absensi = data.absensi;
          if (Array.isArray(data.agenda)) state.agenda = data.agenda;
          saveLocal();
          if (state.session?.role === "admin") {
            renderAdminAbsensi();
            renderAdminAgenda();
          } else if (state.session?.role === "pegawai") {
            renderUserAbsensi();
            renderUserAgenda();
          }
          setConnectedBadge(true);
          return true;
        }
        setConnectedBadge(false);
        return false;
      } catch (err) {
        setConnectedBadge(false);
        return false;
      }
    }

    document.getElementById("btnMasuk").addEventListener("click", async () => {
      const u = state.session?.user;
      if (!u) return;

      const dayInfo = getDayInfo();
      const tanggal = todayISO();
      const jam = currentTimeStr();
      const chosenStatus = document.getElementById("statusSelect").value;
      const ket = document.getElementById("keteranganInput").value.trim();

      let finalStatus = chosenStatus;
      if (chosenStatus === "Hadir" && jam.slice(0, 5) > "07:00") {
        finalStatus = "Hadir (Terlambat > 07:00)";
      }

      const record = {
        ID: "ABS-" + Date.now(),
        Tanggal: tanggal,
        Hari: dayInfo.dayName,
        "ID Pegawai": u.ID,
        Nama: u.Nama,
        Email: u.Email || "",
        Jabatan: u.Jabatan || "Tenaga Kontrak",
        "Jam Masuk": jam,
        "Jam Pulang": "-",
        "Jam Pulang Standar": dayInfo.pulangStandar,
        Status: finalStatus,
        Keterangan: ket
      };

      state.absensi.push(record);
      saveLocal();
      renderUserAbsensi();

      const res = await sendToSheets({
        action: "absenMasuk",
        id: record.ID,
        tanggal: record.Tanggal,
        hari: record.Hari,
        pegawaiId: record["ID Pegawai"],
        nama: record.Nama,
        email: record.Email,
        jabatan: record.Jabatan,
        jamMasuk: record["Jam Masuk"],
        jamPulang: record["Jam Pulang"],
        jamPulangStandar: record["Jam Pulang Standar"],
        status: record.Status,
        keterangan: record.Keterangan
      });

      document.getElementById("keteranganInput").value = "";
      showAlert("formAlert", res.ok ? `Absen masuk (${jam}) tersimpan ke Sheets pusat.` : `Tersimpan lokal: ${res.reason}`, res.ok ? "ok" : "warn");
    });

    document.getElementById("btnPulang").addEventListener("click", async () => {
      const u = state.session?.user;
      if (!u) return;

      const dayInfo = getDayInfo();
      const tanggal = todayISO();
      const jam = currentTimeStr();

      let target = null;
      for (let i = state.absensi.length - 1; i >= 0; i--) {
        if (String(state.absensi[i].Tanggal) === tanggal && String(state.absensi[i]["ID Pegawai"]) === String(u.ID)) {
          target = state.absensi[i];
          break;
        }
      }

      if (!target) {
        showAlert("formAlert", "Belum ada data absen masuk Anda hari ini.", "err");
        return;
      }

      const batasPulang = target["Jam Pulang Standar"] || dayInfo.pulangStandar;
      target["Jam Pulang"] = jam;
      if (String(target.Status || "").startsWith("Hadir") && jam.slice(0, 5) < batasPulang) {
        target.Status = `${target.Status} / Pulang < ${batasPulang}`;
      }

      saveLocal();
      renderUserAbsensi();

      const res = await sendToSheets({
        action: "absenPulang",
        tanggal,
        pegawaiId: u.ID,
        jamPulang: jam,
        status: target.Status
      });

      showAlert("formAlert", res.ok ? `Absen pulang (${jam}) diperbarui di Sheets pusat.` : `Diperbarui lokal: ${res.reason}`, res.ok ? "ok" : "warn");
    });

    document.getElementById("agendaForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const u = state.session?.user;
      if (!u) return;

      const uraian = document.getElementById("agendaUraian").value.trim();
      const output = document.getElementById("agendaOutput").value.trim();
      const statusLap = document.getElementById("agendaStatus").value;
      if (!uraian) return;

      const item = {
        ID: "AGD-" + Date.now(),
        Tanggal: todayISO(),
        "Waktu Catat": currentTimeStr(),
        "ID Pegawai": u.ID,
        Nama: u.Nama,
        Email: u.Email || "",
        "Uraian Agenda": uraian,
        "Output / Hasil Laporan": output,
        "Status Laporan": statusLap
      };

      state.agenda.push(item);
      saveLocal();
      renderUserAgenda();

      const res = await sendToSheets({
        action: "addAgenda",
        id: item.ID,
        tanggal: item.Tanggal,
        waktuCatat: item["Waktu Catat"],
        pegawaiId: item["ID Pegawai"],
        nama: item.Nama,
        email: item.Email,
        uraianAgenda: item["Uraian Agenda"],
        outputLaporan: item["Output / Hasil Laporan"],
        statusLaporan: item["Status Laporan"]
      });

      document.getElementById("agendaUraian").value = "";
      document.getElementById("agendaOutput").value = "";
      showAlert("agendaAlert", res.ok ? "Agenda laporan tersimpan ke Sheets pusat." : `Tersimpan lokal: ${res.reason}`, res.ok ? "ok" : "warn");
    });

    document.getElementById("userFilterAbsenTgl").addEventListener("change", renderUserAbsensi);
    document.getElementById("btnUserResetAbsen").addEventListener("click", () => {
      document.getElementById("userFilterAbsenTgl").value = "";
      renderUserAbsensi();
    });
    document.getElementById("userFilterAgendaTgl").addEventListener("change", renderUserAgenda);
    document.getElementById("btnUserResetAgenda").addEventListener("click", () => {
      document.getElementById("userFilterAgendaTgl").value = "";
      renderUserAgenda();
    });

    document.getElementById("adminFilterAbsenTgl").addEventListener("change", renderAdminAbsensi);
    document.getElementById("adminFilterAbsenPeg").addEventListener("change", renderAdminAbsensi);
    document.getElementById("btnAdminResetAbsen").addEventListener("click", () => {
      document.getElementById("adminFilterAbsenTgl").value = "";
      document.getElementById("adminFilterAbsenPeg").value = "";
      renderAdminAbsensi();
    });

    document.getElementById("adminFilterAgendaTgl").addEventListener("change", renderAdminAgenda);
    document.getElementById("adminFilterAgendaPeg").addEventListener("change", renderAdminAgenda);
    document.getElementById("btnAdminResetAgenda").addEventListener("click", () => {
      document.getElementById("adminFilterAgendaTgl").value = "";
      document.getElementById("adminFilterAgendaPeg").value = "";
      renderAdminAgenda();
    });

    function downloadCsv(headers, rows, filename) {
      const lines = [headers.join(",")];
      rows.forEach((r) => lines.push(headers.map((h) => `"${String(r[h] ?? "").replace(/"/g, '""')}"`).join(",")));
      const blob = new Blob([lines.join("\n")], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      a.click();
      URL.revokeObjectURL(url);
    }

    document.getElementById("btnUserExportAbsen").addEventListener("click", () => {
      const slug = (state.session?.user?.ID || "akun").toLowerCase();
      downloadCsv(
        ["Tanggal", "Hari", "ID Pegawai", "Nama", "Jam Masuk", "Jam Pulang", "Jam Pulang Standar", "Status", "Keterangan"],
        getFilteredUserAbsensi(),
        `absensi-${slug}-${todayISO()}.csv`
      );
    });

    document.getElementById("btnUserExportAgenda").addEventListener("click", () => {
      const slug = (state.session?.user?.ID || "akun").toLowerCase();
      downloadCsv(
        ["Tanggal", "Waktu Catat", "ID Pegawai", "Nama", "Uraian Agenda", "Output / Hasil Laporan", "Status Laporan"],
        getFilteredUserAgenda(),
        `agenda-${slug}-${todayISO()}.csv`
      );
    });

    document.getElementById("btnAdminExportAbsen").addEventListener("click", () => {
      downloadCsv(
        ["Tanggal", "Hari", "ID Pegawai", "Nama", "Jam Masuk", "Jam Pulang", "Jam Pulang Standar", "Status", "Keterangan"],
        getFilteredAdminAbsensi(),
        `rekap-absensi-semua-mtsn7-${todayISO()}.csv`
      );
    });

    document.getElementById("btnAdminExportAgenda").addEventListener("click", () => {
      downloadCsv(
        ["Tanggal", "Waktu Catat", "ID Pegawai", "Nama", "Uraian Agenda", "Output / Hasil Laporan", "Status Laporan"],
        getFilteredAdminAgenda(),
        `rekap-agenda-semua-mtsn7-${todayISO()}.csv`
      );
    });

    const modal = document.getElementById("settingsModal");
    document.getElementById("btnOpenSettings").addEventListener("click", () => {
      document.getElementById("webAppUrlInput").value = state.webAppUrl;
      document.getElementById("googleClientIdInput").value = state.googleClientId;
      document.getElementById("adminPasscodeInput").value = state.adminKey;
      modal.classList.add("open");
    });
    document.getElementById("btnCloseSettings").addEventListener("click", () => modal.classList.remove("open"));
    document.getElementById("btnSaveSettings").addEventListener("click", async () => {
      state.webAppUrl = document.getElementById("webAppUrlInput").value.trim();
      state.googleClientId = document.getElementById("googleClientIdInput").value.trim();
      state.adminKey = document.getElementById("adminPasscodeInput").value.trim() || "TU-MTN7-2026";
      localStorage.setItem(STORAGE_URL_KEY, state.webAppUrl);
      localStorage.setItem(STORAGE_CLIENT_ID_KEY, state.googleClientId);
      localStorage.setItem(STORAGE_ADMIN_KEY, state.adminKey);
      modal.classList.remove("open");
      initGoogleSignIn();
      await syncFromSheets();
    });

    document.getElementById("btnSync").addEventListener("click", syncFromSheets);

    updateClock();
    setInterval(updateClock, 1000);
    renderPegawaiOptions();
    applySessionView();
    window.addEventListener("load", initGoogleSignIn);
    syncFromSheets();
  </script>
</body>
</html>
