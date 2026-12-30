
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0f172a" />
  <title>Insurance Premium Calculator | የኢንሹራንስ ፕሪሚየም ማስያ</title>
  <style>
    /* Zero-CDN offline system font stack with Ethiopic fallbacks */
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --surface-subtle: #f8fafc;
      --ink: #0f172a;
      --muted: #475569;
      --border: #cbd5e1;
      --border-soft: #e2e8f0;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --emerald: #047857;
      --emerald-soft: #ecfdf5;
      --amber: #b45309;
      --amber-soft: #fffbeb;
      --danger: #be123c;
      --danger-soft: #fff1f2;
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-sm: 9px;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06);
      --shadow-md: 0 10px 28px rgba(15, 23, 42, 0.08);
    }

    *, *::before, *::after { box-sizing: border-box; }

    html, body {
      margin: 0;
      padding: 0;
      min-height: 100vh;
      background: var(--bg);
      color: var(--ink);
      font-family: "Noto Sans Ethiopic", "Abyssinica SIL", "Nyala", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.45;
      -webkit-font-smoothing: antialiased;
    }

    .tabular-nums { font-variant-numeric: tabular-nums; }
    .hidden { display: none !important; }

    /* Top Header */
    .topbar {
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
      color: #ffffff;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      position: sticky;
      top: 0;
      z-index: 30;
    }

    .container {
      max-width: 1440px;
      margin: 0 auto;
      padding: 0 18px;
    }

    .topbar-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      padding: 14px 0;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-mark {
      width: 40px;
      height: 40px;
      border-radius: 11px;
      background: rgba(59, 130, 246, 0.2);
      border: 1px solid rgba(147, 197, 253, 0.35);
      display: grid;
      place-items: center;
      color: #93c5fd;
      flex-shrink: 0;
    }

    .brand-title {
      margin: 0;
      font-size: 1.08rem;
      font-weight: 800;
      letter-spacing: -0.01em;
    }

    .brand-sub {
      margin: 1px 0 0;
      font-size: 0.78rem;
      color: #cbd5e1;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .status-chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 2px 9px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      background: rgba(16, 185, 129, 0.18);
      color: #6ee7b7;
      border: 1px solid rgba(52, 211, 153, 0.35);
    }

    .status-chip.offline {
      background: rgba(245, 158, 11, 0.22);
      color: #fde68a;
      border-color: rgba(251, 191, 36, 0.45);
    }

    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 999px;
      background: currentColor;
    }

    .nav-cluster {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .tablist {
      display: inline-flex;
      background: rgba(255, 255, 255, 0.08);
      padding: 4px;
      border-radius: 12px;
      gap: 4px;
    }

    .tab-btn {
      border: 0;
      background: transparent;
      color: #cbd5e1;
      padding: 8px 14px;
      border-radius: 9px;
      font-family: inherit;
      font-size: 0.84rem;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .tab-btn:hover {
      color: #ffffff;
      background: rgba(255, 255, 255, 0.08);
    }

    .tab-btn[aria-selected="true"] {
      background: #ffffff;
      color: #0f172a;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.22);
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .btn {
      border: 1px solid rgba(255, 255, 255, 0.2);
      background: rgba(255, 255, 255, 0.1);
      color: #ffffff;
      padding: 7px 11px;
      border-radius: var(--radius-sm);
      font-family: inherit;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
      transition: background-color 0.15s ease;
    }

    .btn:hover { background: rgba(255, 255, 255, 0.18); }

    .btn-print {
      background: #10b981;
      border-color: #10b981;
      color: #052e16;
    }

    .btn-print:hover { background: #34d399; }

    /* Workspace */
    .workspace {
      padding: 20px 0 40px;
    }

    .meta-strip {
      background: var(--surface);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-lg);
      padding: 14px 18px;
      margin-bottom: 18px;
      box-shadow: var(--shadow-sm);
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
    }

    /* Main Two-Column Layout: Left = Inputs & Live Breakdown, Right = KPIs & Schedule */
    .panel {
      display: grid;
      grid-template-columns: minmax(340px, 470px) minmax(0, 1fr);
      gap: 20px;
      align-items: start;
    }

    .panel[hidden] { display: none !important; }

    @media (max-width: 1060px) {
      .panel {
        grid-template-columns: 1fr;
      }
    }

    .left-stack, .right-stack {
      display: flex;
      flex-direction: column;
      gap: 18px;
      min-width: 0;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-sm);
      overflow: hidden;
    }

    .card-header {
      padding: 15px 20px;
      border-bottom: 1px solid var(--border-soft);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--surface-subtle);
    }

    .card-title {
      margin: 0;
      font-size: 0.98rem;
      font-weight: 800;
    }

    .card-sub {
      margin: 2px 0 0;
      font-size: 0.76rem;
      color: var(--muted);
    }

    .card-body {
      padding: 18px 20px;
    }

    .badge {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.74rem;
      font-weight: 800;
      white-space: nowrap;
    }

    .badge-blue { background: var(--primary-soft); color: var(--primary); border: 1px solid #bfdbfe; }
    .badge-amber { background: var(--amber-soft); color: var(--amber); border: 1px solid #fde68a; }

    /* Form Controls */
    .field-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }

    .field-grid-3 {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
    }

    @media (max-width: 560px) {
      .field-grid, .field-grid-3 { grid-template-columns: 1fr; }
    }

    .span-2 { grid-column: 1 / -1; }

    .field label {
      display: block;
      font-size: 0.76rem;
      font-weight: 700;
      color: #1e293b;
      margin-bottom: 5px;
    }

    .field label .am {
      color: var(--muted);
      font-weight: 500;
    }

    .field input,
    .field select {
      width: 100%;
      padding: 9px 11px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--ink);
      background: #ffffff;
    }

    .field input:focus,
    .field select:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.14);
    }

    .section-divider {
      margin: 14px 0 10px;
      font-size: 0.72rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--muted);
      border-top: 1px solid var(--border-soft);
      padding-top: 12px;
    }

    .seg-row {
      display: flex;
      gap: 8px;
      align-items: center;
      flex-wrap: wrap;
    }

    .seg-btns {
      display: flex;
      flex: 1;
      gap: 6px;
      flex-wrap: wrap;
    }

    .seg-btn {
      flex: 1 1 auto;
      min-width: 78px;
      padding: 8px 10px;
      border-radius: var(--radius-sm);
      border: 1.5px solid var(--border-soft);
      background: var(--surface-subtle);
      color: #334155;
      font-family: inherit;
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
    }

    .seg-btn.active {
      border-color: var(--primary);
      background: var(--primary-soft);
      color: var(--primary);
    }

    .compact-select {
      max-width: 175px;
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-family: inherit;
      font-size: 0.82rem;
      font-weight: 700;
      background: #ffffff;
    }

    /* Live Breakdown */
    .breakdown-head {
      background: #0f172a;
      color: #ffffff;
      padding: 13px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .breakdown-head h3 {
      margin: 0;
      font-size: 0.92rem;
      font-weight: 800;
    }

    .breakdown-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 12px;
      padding: 6px 0;
      font-size: 0.86rem;
    }

    .breakdown-row .lbl { color: #334155; }
    .breakdown-row .val { font-weight: 700; white-space: nowrap; }
    .breakdown-row .neg { color: var(--danger); }

    .breakdown-sub {
      margin-top: 8px;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
      display: flex;
      justify-content: space-between;
      font-weight: 800;
      color: var(--primary);
    }

    .payable-box {
      margin-top: 12px;
      padding: 13px 16px;
      border-radius: var(--radius-md);
      background: var(--emerald-soft);
      border: 1px solid #a7f3d0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .payable-label { font-size: 0.76rem; font-weight: 800; color: var(--emerald); text-transform: uppercase; }
    .payable-am { font-size: 0.75rem; color: #065f46; }
    .payable-val { font-size: 1.22rem; font-weight: 900; color: #064e3b; white-space: nowrap; }

    .primary-cta {
      width: 100%;
      margin-top: 14px;
      padding: 11px 16px;
      border: 0;
      border-radius: var(--radius-md);
      background: var(--primary);
      color: #ffffff;
      font-family: inherit;
      font-size: 0.9rem;
      font-weight: 800;
      cursor: pointer;
    }

    .primary-cta:hover { background: var(--primary-hover); }

    .secondary-cta {
      width: 100%;
      margin-top: 8px;
      padding: 9px 14px;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      background: var(--surface-subtle);
      color: var(--ink);
      font-family: inherit;
      font-size: 0.82rem;
      font-weight: 700;
      cursor: pointer;
    }

    /* Right Column Totals KPIs */
    .kpi-row {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;
    }

    @media (max-width: 720px) {
      .kpi-row { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    .kpi {
      background: var(--surface);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-md);
      padding: 13px 15px;
      box-shadow: var(--shadow-sm);
    }

    .kpi-k { font-size: 0.7rem; font-weight: 800; text-transform: uppercase; color: var(--muted); }
    .kpi-v { margin-top: 4px; font-size: 1.04rem; font-weight: 900; }
    .kpi-v.emerald { color: var(--emerald); }

    /* Schedule Table */
    .toolbar-row {
      padding: 14px 18px;
      border-bottom: 1px solid var(--border-soft);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .toolbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .search-input {
      padding: 7px 11px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-family: inherit;
      font-size: 0.82rem;
      width: 190px;
    }

    .btn-sm {
      padding: 6px 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--surface-subtle);
      color: var(--ink);
      font-family: inherit;
      font-size: 0.76rem;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-sm:hover { background: #e2e8f0; }

    .btn-danger {
      background: var(--danger-soft);
      color: var(--danger);
      border-color: #fecdd3;
    }

    .btn-danger:hover { background: #ffe4e6; }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
    }

    table {
      width: 100%;
      min-width: 780px;
      border-collapse: collapse;
      font-size: 0.82rem;
    }

    thead th {
      background: var(--surface-subtle);
      color: #334155;
      font-size: 0.7rem;
      font-weight: 800;
      text-transform: uppercase;
      padding: 10px 11px;
      border-bottom: 1px solid var(--border-soft);
      text-align: left;
      white-space: nowrap;
    }

    tbody td {
      padding: 10px 11px;
      border-bottom: 1px solid #f1f5f9;
      vertical-align: middle;
    }

    tfoot td {
      background: #f1f5f9;
      padding: 12px 11px;
      font-weight: 900;
      border-top: 2px solid var(--border);
    }

    .text-right { text-align: right; }
    .text-center { text-align: center; }

    /* Toast & Modal */
    .toast {
      position: fixed;
      right: 18px;
      bottom: 18px;
      z-index: 60;
      background: #0f172a;
      color: #ffffff;
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 0.82rem;
      font-weight: 700;
      box-shadow: var(--shadow-md);
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 50;
      background: rgba(15, 23, 42, 0.55);
      display: grid;
      place-items: center;
      padding: 16px;
    }

    .modal-card {
      background: #ffffff;
      border-radius: var(--radius-lg);
      max-width: 420px;
      width: 100%;
      padding: 22px;
      box-shadow: var(--shadow-md);
    }

    .modal-card h3 { margin: 0 0 8px; font-size: 1rem; font-weight: 800; }
    .modal-card p { margin: 0 0 18px; font-size: 0.86rem; color: var(--muted); }
    .modal-actions { display: flex; justify-content: flex-end; gap: 8px; }

    @media print {
      .no-print { display: none !important; }
      @page { size: A4 landscape; margin: 10mm; }
      body { background: #ffffff; }
      .panel { display: block !important; }
      .panel[hidden] { display: none !important; }
      .left-stack { margin-bottom: 14px; }
      .card, .meta-strip, .kpi { box-shadow: none; border-color: #94a3b8; }
      table { min-width: 0; font-size: 8pt; }
    }
  </style>
</head>
<body>
  <div id="toast" class="toast hidden no-print" role="status" aria-live="polite"></div>

  <div id="confirm-modal" class="modal-backdrop hidden no-print" role="dialog" aria-modal="true" aria-labelledby="confirm-title">
    <div class="modal-card">
      <h3 id="confirm-title">Confirm Action</h3>
      <p id="confirm-msg">Are you sure?</p>
      <div class="modal-actions">
        <button id="confirm-cancel" type="button" class="btn-sm">Cancel / ሰርዝ</button>
        <button id="confirm-ok" type="button" class="btn-sm btn-danger">Confirm / አረጋግጥ</button>
      </div>
    </div>
  </div>

  <input id="import-json-file" type="file" accept=".json,application/json" class="hidden" />

  <header class="topbar no-print">
    <div class="container topbar-inner">
      <div class="brand">
        <div class="brand-mark" aria-hidden="true">
          <svg width="22" height="22" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
          </svg>
        </div>
        <div>
          <h1 class="brand-title">Insurance Premium Calculator</h1>
          <div class="brand-sub">
            <span>ETB Schedules • የተሽከርካሪ / እሳት / ባህር</span>
            <span id="offline-chip" class="status-chip"><span class="status-dot"></span><span id="offline-label">Offline Ready</span></span>
          </div>
        </div>
      </div>

      <div class="nav-cluster">
        <div class="tablist" role="tablist" aria-label="Insurance Lines">
          <button id="tab-motor" type="button" role="tab" data-tab="motor" aria-selected="true" class="tab-btn">Motor • የተሽከርካሪ</button>
          <button id="tab-fire" type="button" role="tab" data-tab="fire" aria-selected="false" class="tab-btn">Fire • የእሳት አደጋ</button>
          <button id="tab-marine" type="button" role="tab" data-tab="marine" aria-selected="false" class="tab-btn">Marine • የባህር/ጭነት</button>
        </div>

        <div class="actions">
          <button id="btn-export-json" type="button" class="btn">JSON Export</button>
          <button id="btn-import-json" type="button" class="btn">JSON Import</button>
          <button id="btn-reset-tab" type="button" class="btn">Reset</button>
          <button id="btn-print" type="button" class="btn btn-print">Print</button>
        </div>
      </div>
    </div>
  </header>

  <main class="workspace">
    <div class="container">
      <!-- Policy Metadata -->
      <section class="meta-strip" aria-label="Policy Reference">
        <div class="field">
          <label for="meta-insured">Insured Name <span class="am">(የደንበኛ ስም)</span></label>
          <input id="meta-insured" type="text" placeholder="e.g. Dese Trading PLC" />
        </div>
        <div class="field">
          <label for="meta-ref">Policy / Reference No. <span class="am">(ቁጥር)</span></label>
          <input id="meta-ref" type="text" placeholder="e.g. POL-2026-001" />
        </div>
        <div class="field">
          <label for="meta-date">Date <span class="am">(ቀን)</span></label>
          <input id="meta-date" type="date" />
        </div>
      </section>

      <!-- ==================== MOTOR PANEL ==================== -->
      <section id="panel-motor" class="panel" aria-label="Motor Insurance">
        <div class="left-stack">
          <div class="card">
            <div class="card-header">
              <div>
                <h2 class="card-title">Motor Inputs</h2>
                <p class="card-sub">Truck &amp; Trailer each count as 1 Vehicle</p>
              </div>
              <span id="m-badge" class="badge badge-blue">Truck</span>
            </div>
            <div class="card-body">
              <div class="field" style="margin-bottom:12px;">
                <label>Vehicle Type <span class="am">(የተሽከርካሪ አይነት)</span></label>
                <div class="seg-row">
                  <div class="seg-btns">
                    <button id="m-btn-truck" type="button" class="seg-btn active" data-vtype="Truck">Truck (1)</button>
                    <button id="m-btn-trailer" type="button" class="seg-btn" data-vtype="Trailer">Trailer (1)</button>
                  </div>
                  <select id="m-type-select" class="compact-select" aria-label="Vehicle Type Dropdown">
                    <option value="Truck">Truck</option>
                    <option value="Trailer">Trailer</option>
                  </select>
                </div>
              </div>

              <div class="field-grid">
                <div class="field">
                  <label for="m-plate">Plate / ID <span class="am">(ታርጋ)</span></label>
                  <input id="m-plate" type="text" placeholder="ET-3-45210" />
                </div>
                <div class="field">
                  <label for="m-sum">Sum Insured (ETB)</label>
                  <input id="m-sum" type="number" min="0" step="any" value="2500000" />
                </div>
                <div class="field">
                  <label for="m-rate">Rate (%)</label>
                  <input id="m-rate" type="number" min="0" max="100" step="0.01" value="2.00" />
                </div>
                <div class="field">
                  <label for="m-bsg-sum">BSG Sum Insured (ETB)</label>
                  <input id="m-bsg-sum" type="number" min="0" step="any" value="50000" />
                </div>
                <div class="field span-2">
                  <label for="m-bsg-rate">BSG Rate (%)</label>
                  <input id="m-bsg-rate" type="number" min="0" max="100" step="0.01" value="5.00" />
                </div>
              </div>

              <div class="section-divider">Territory Covers</div>
              <div class="field-grid-3">
                <div class="field">
                  <label for="m-terr-od">Territory OD (%)</label>
                  <input id="m-terr-od" type="number" min="0" max="100" step="0.1" value="15" />
                </div>
                <div class="field">
                  <label for="m-tp-truck">Truck TP (ETB)</label>
                  <input id="m-tp-truck" type="number" min="0" step="0.01" value="6737.50" />
                </div>
                <div class="field">
                  <label for="m-tp-trailer">Trailer TP (ETB)</label>
                  <input id="m-tp-trailer" type="number" min="0" step="0.01" value="3850.00" />
                </div>
              </div>

              <div class="section-divider">Taxes &amp; Stamp</div>
              <div class="field-grid-3">
                <div class="field">
                  <label for="m-vat">VAT (%)</label>
                  <input id="m-vat" type="number" min="0" max="100" step="0.1" value="15" />
                </div>
                <div class="field">
                  <label for="m-dis">Disaster (%)</label>
                  <input id="m-dis" type="number" min="0" max="100" step="0.1" value="1" />
                </div>
                <div class="field">
                  <label for="m-stamp">Stamp (ETB)</label>
                  <input id="m-stamp" type="number" min="0" step="0.01" value="15.00" />
                </div>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="breakdown-head">
              <h3>Live Motor Breakdown</h3>
              <span id="m-out-unit" class="badge badge-blue">1 Vehicle</span>
            </div>
            <div class="card-body">
              <div class="breakdown-row"><span class="lbl">Basic Own Damage</span><span id="m-out-basic" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">BSG Premium</span><span id="m-out-bsg" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Territory Own Damage (15%)</span><span id="m-out-od" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Territory Third Party</span><span id="m-out-tp" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-sub"><span>Net Premium</span><span id="m-out-net" class="tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">VAT (<span id="m-out-vat-p">15</span>%)</span><span id="m-out-vat" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Disaster Fund (<span id="m-out-dis-p">1</span>%)</span><span id="m-out-dis" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Stamp Duty</span><span id="m-out-stamp" class="val tabular-nums">0.00 ETB</span></div>
              <div class="payable-box">
                <div>
                  <div class="payable-label">Total Payable</div>
                  <div class="payable-am">ጠቅላላ የሚከፈል</div>
                </div>
                <div id="m-out-total" class="payable-val tabular-nums">0.00 ETB</div>
              </div>
              <button id="m-save-btn" type="button" class="primary-cta no-print">+ Add to Motor Schedule</button>
              <button id="m-cancel-btn" type="button" class="secondary-cta no-print hidden">Cancel Edit</button>
            </div>
          </div>
        </div>

        <div class="right-stack">
          <div class="kpi-row">
            <div class="kpi"><div class="kpi-k">Vehicles</div><div id="m-kpi-count" class="kpi-v tabular-nums">0</div></div>
            <div class="kpi"><div class="kpi-k">Sum Insured</div><div id="m-kpi-sum" class="kpi-v tabular-nums">0.00</div></div>
            <div class="kpi"><div class="kpi-k">Net Premium</div><div id="m-kpi-net" class="kpi-v tabular-nums">0.00</div></div>
            <div class="kpi"><div class="kpi-k">Grand Total</div><div id="m-kpi-total" class="kpi-v emerald tabular-nums">0.00 ETB</div></div>
          </div>

          <div class="card">
            <div class="toolbar-row">
              <div>
                <h2 class="card-title">Motor Schedule &amp; Totals</h2>
                <p class="card-sub">Each Truck &amp; Trailer counts as 1 vehicle</p>
              </div>
              <div class="toolbar-actions no-print">
                <input id="m-search" type="search" class="search-input" placeholder="Search plate / type..." />
                <button id="m-undo-btn" type="button" class="btn-sm hidden">Undo</button>
                <button id="m-csv-btn" type="button" class="btn-sm">CSV</button>
                <button id="m-clear-btn" type="button" class="btn-sm btn-danger">Clear</button>
              </div>
            </div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>#</th>
                    <th>Plate / ID</th>
                    <th>Type</th>
                    <th class="text-center">Veh</th>
                    <th class="text-right">Sum Insured</th>
                    <th class="text-right">Net</th>
                    <th class="text-right">VAT</th>
                    <th class="text-right">Disaster</th>
                    <th class="text-right">Stamp</th>
                    <th class="text-right">Total</th>
                    <th class="text-center no-print">Actions</th>
                  </tr>
                </thead>
                <tbody id="m-tbody"></tbody>
                <tfoot id="m-tfoot" class="hidden">
                  <tr>
                    <td colspan="3">GRAND TOTAL</td>
                    <td id="m-gt-veh" class="text-center tabular-nums">0</td>
                    <td id="m-gt-sum" class="text-right tabular-nums">0.00</td>
                    <td id="m-gt-net" class="text-right tabular-nums">0.00</td>
                    <td id="m-gt-vat" class="text-right tabular-nums">0.00</td>
                    <td id="m-gt-dis" class="text-right tabular-nums">0.00</td>
                    <td id="m-gt-stamp" class="text-right tabular-nums">0.00</td>
                    <td id="m-gt-total" class="text-right tabular-nums" style="color:var(--emerald);">0.00 ETB</td>
                    <td class="no-print"></td>
                  </tr>
                </tfoot>
              </table>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== FIRE PANEL ==================== -->
      <section id="panel-fire" class="panel hidden" hidden aria-label="Fire Insurance">
        <div class="left-stack">
          <div class="card">
            <div class="card-header">
              <div>
                <h2 class="card-title">Fire Inputs</h2>
                <p class="card-sub">Per-mille (‰) covers &amp; discounts</p>
              </div>
              <span id="f-badge" class="badge badge-amber">Commercial</span>
            </div>
            <div class="card-body">
              <div class="field" style="margin-bottom:12px;">
                <label>Occupancy Category <span class="am">(የህንፃ አይነት)</span></label>
                <div class="seg-row">
                  <div class="seg-btns">
                    <button type="button" class="seg-btn active" data-fcat="Commercial">Commercial</button>
                    <button type="button" class="seg-btn" data-fcat="Warehouse">Warehouse</button>
                    <button type="button" class="seg-btn" data-fcat="Residence">Residence</button>
                    <button type="button" class="seg-btn" data-fcat="Machinery">Machinery</button>
                  </div>
                  <select id="f-cat-select" class="compact-select" aria-label="Fire Category Dropdown">
                    <option value="Commercial">Commercial</option>
                    <option value="Warehouse">Warehouse</option>
                    <option value="Residence">Residence</option>
                    <option value="Machinery">Machinery</option>
                  </select>
                </div>
              </div>

              <div class="field-grid">
                <div class="field">
                  <label for="f-desc">Building / Item</label>
                  <input id="f-desc" type="text" placeholder="Warehouse Block A" />
                </div>
                <div class="field">
                  <label for="f-sum">Sum Insured (ETB)</label>
                  <input id="f-sum" type="number" min="0" step="any" value="1000000" />
                </div>
                <div class="field">
                  <label for="f-rate">Rate (‰)</label>
                  <input id="f-rate" type="number" min="0" step="0.01" value="2.50" />
                </div>
                <div class="field">
                  <label for="f-main">Main Cover (‰)</label>
                  <input id="f-main" type="number" min="0" step="0.01" value="1.50" />
                </div>
                <div class="field span-2">
                  <label for="f-special">Special Cover (‰)</label>
                  <input id="f-special" type="number" min="0" step="0.01" value="0.50" />
                </div>
              </div>

              <div class="section-divider">Discounts &amp; Mode</div>
              <div class="seg-btns" style="margin-bottom:10px;">
                <button id="f-mode-seq" type="button" class="seg-btn active" data-fmode="sequential">Sequential</button>
                <button id="f-mode-add" type="button" class="seg-btn" data-fmode="additive">Additive</button>
              </div>
              <div class="field-grid">
                <div class="field">
                  <label for="f-area-disc">Area Discount (%)</label>
                  <input id="f-area-disc" type="number" min="0" max="100" step="0.1" value="5" />
                </div>
                <div class="field">
                  <label for="f-large-disc">Large Sum Disc. (%)</label>
                  <input id="f-large-disc" type="number" min="0" max="100" step="0.1" value="10" />
                </div>
              </div>

              <div class="section-divider">Taxes &amp; Stamp</div>
              <div class="field-grid-3">
                <div class="field">
                  <label for="f-vat">VAT (%)</label>
                  <input id="f-vat" type="number" min="0" max="100" step="0.1" value="15" />
                </div>
                <div class="field">
                  <label for="f-dis">Disaster (%)</label>
                  <input id="f-dis" type="number" min="0" max="100" step="0.1" value="1" />
                </div>
                <div class="field">
                  <label for="f-stamp">Stamp (ETB)</label>
                  <input id="f-stamp" type="number" min="0" step="0.01" value="5.00" />
                </div>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="breakdown-head">
              <h3>Live Fire Breakdown</h3>
              <span id="f-out-mode" class="badge badge-amber">Sequential</span>
            </div>
            <div class="card-body">
              <div class="breakdown-row"><span class="lbl">Basic (Rate ‰)</span><span id="f-out-basic" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Main Cover</span><span id="f-out-main" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Special Cover</span><span id="f-out-special" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Area Discount</span><span id="f-out-area" class="val neg tabular-nums">-0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Large Sum Discount</span><span id="f-out-large" class="val neg tabular-nums">-0.00 ETB</span></div>
              <div class="breakdown-sub"><span>Net Premium</span><span id="f-out-net" class="tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">VAT (<span id="f-out-vat-p">15</span>%)</span><span id="f-out-vat" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Disaster Fund (<span id="f-out-dis-p">1</span>%)</span><span id="f-out-dis" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Stamp Duty</span><span id="f-out-stamp" class="val tabular-nums">0.00 ETB</span></div>
              <div class="payable-box">
                <div>
                  <div class="payable-label">Total Payable</div>
                  <div class="payable-am">ጠቅላላ የሚከፈል</div>
                </div>
                <div id="f-out-total" class="payable-val tabular-nums">0.00 ETB</div>
              </div>
              <button id="f-save-btn" type="button" class="primary-cta no-print">+ Add to Fire Schedule</button>
              <button id="f-cancel-btn" type="button" class="secondary-cta no-print hidden">Cancel Edit</button>
            </div>
          </div>
        </div>

        <div class="right-stack">
          <div class="kpi-row">
            <div class="kpi"><div class="kpi-k">Items</div><div id="f-kpi-count" class="kpi-v tabular-nums">0</div></div>
            <div class="kpi"><div class="kpi-k">Sum Insured</div><div id="f-kpi-sum" class="kpi-v tabular-nums">0.00</div></div>
            <div class="kpi"><div class="kpi-k">Net Premium</div><div id="f-kpi-net" class="kpi-v tabular-nums">0.00</div></div>
            <div class="kpi"><div class="kpi-k">Grand Total</div><div id="f-kpi-total" class="kpi-v emerald tabular-nums">0.00 ETB</div></div>
          </div>

          <div class="card">
            <div class="toolbar-row">
              <div>
                <h2 class="card-title">Fire Schedule &amp; Totals</h2>
                <p class="card-sub">Buildings, warehouses &amp; machinery</p>
              </div>
              <div class="toolbar-actions no-print">
                <input id="f-search" type="search" class="search-input" placeholder="Search item / category..." />
                <button id="f-undo-btn" type="button" class="btn-sm hidden">Undo</button>
                <button id="f-csv-btn" type="button" class="btn-sm">CSV</button>
                <button id="f-clear-btn" type="button" class="btn-sm btn-danger">Clear</button>
              </div>
            </div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>#</th>
                    <th>Description</th>
                    <th>Category</th>
                    <th class="text-right">Sum Insured</th>
                    <th class="text-right">Rate (‰)</th>
                    <th class="text-right">Net</th>
                    <th class="text-right">VAT</th>
                    <th class="text-right">Disaster</th>
                    <th class="text-right">Stamp</th>
                    <th class="text-right">Total</th>
                    <th class="text-center no-print">Actions</th>
                  </tr>
                </thead>
                <tbody id="f-tbody"></tbody>
                <tfoot id="f-tfoot" class="hidden">
                  <tr>
                    <td colspan="3">GRAND TOTAL</td>
                    <td id="f-gt-sum" class="text-right tabular-nums">0.00</td>
                    <td></td>
                    <td id="f-gt-net" class="text-right tabular-nums">0.00</td>
                    <td id="f-gt-vat" class="text-right tabular-nums">0.00</td>
                    <td id="f-gt-dis" class="text-right tabular-nums">0.00</td>
                    <td id="f-gt-stamp" class="text-right tabular-nums">0.00</td>
                    <td id="f-gt-total" class="text-right tabular-nums" style="color:var(--emerald);">0.00 ETB</td>
                    <td class="no-print"></td>
                  </tr>
                </tfoot>
              </table>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== MARINE PANEL ==================== -->
      <section id="panel-marine" class="panel hidden" hidden aria-label="Marine Insurance">
        <div class="left-stack">
          <div class="card">
            <div class="card-header">
              <div>
                <h2 class="card-title">Marine Inputs</h2>
                <p class="card-sub">Cargo clauses &amp; per-mille (‰) rates</p>
              </div>
              <span id="mr-badge" class="badge badge-blue">ICC (A)</span>
            </div>
            <div class="card-body">
              <div class="field" style="margin-bottom:12px;">
                <label>Clause / Transit <span class="am">(የሽፋን አይነት)</span></label>
                <div class="seg-row">
                  <div class="seg-btns">
                    <button type="button" class="seg-btn active" data-clause="ICC (A)">ICC (A)</button>
                    <button type="button" class="seg-btn" data-clause="ICC (B)">ICC (B)</button>
                    <button type="button" class="seg-btn" data-clause="ICC (C)">ICC (C)</button>
                    <button type="button" class="seg-btn" data-clause="Air/Land">Air/Land</button>
                  </div>
                  <select id="mr-clause-select" class="compact-select" aria-label="Marine Clause Dropdown">
                    <option value="ICC (A)">ICC (A)</option>
                    <option value="ICC (B)">ICC (B)</option>
                    <option value="ICC (C)">ICC (C)</option>
                    <option value="Air/Land">Air/Land</option>
                  </select>
                </div>
              </div>

              <div class="field-grid">
                <div class="field">
                  <label for="mr-desc">Cargo / Voyage</label>
                  <input id="mr-desc" type="text" placeholder="Djibouti -> Addis Cargo" />
                </div>
                <div class="field">
                  <label for="mr-sum">Sum Insured (ETB)</label>
                  <input id="mr-sum" type="number" min="0" step="any" value="3000000" />
                </div>
                <div class="field">
                  <label for="mr-rate">Rate (‰)</label>
                  <input id="mr-rate" type="number" min="0" step="0.01" value="3.50" />
                </div>
                <div class="field">
                  <label for="mr-main">Main Cover (‰)</label>
                  <input id="mr-main" type="number" min="0" step="0.01" value="1.20" />
                </div>
                <div class="field span-2">
                  <label for="mr-special">Special Cover (‰)</label>
                  <input id="mr-special" type="number" min="0" step="0.01" value="0.75" />
                </div>
              </div>

              <div class="section-divider">Taxes &amp; Stamp</div>
              <div class="field-grid-3">
                <div class="field">
                  <label for="mr-vat">VAT (%)</label>
                  <input id="mr-vat" type="number" min="0" max="100" step="0.1" value="15" />
                </div>
                <div class="field">
                  <label for="mr-dis">Disaster (%)</label>
                  <input id="mr-dis" type="number" min="0" max="100" step="0.1" value="1" />
                </div>
                <div class="field">
                  <label for="mr-stamp">Stamp (ETB)</label>
                  <input id="mr-stamp" type="number" min="0" step="0.01" value="5.00" />
                </div>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="breakdown-head">
              <h3>Live Marine Breakdown</h3>
              <span id="mr-out-clause" class="badge badge-blue">ICC (A)</span>
            </div>
            <div class="card-body">
              <div class="breakdown-row"><span class="lbl">Basic (Rate ‰)</span><span id="mr-out-basic" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Main Cover</span><span id="mr-out-main" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Special Cover</span><span id="mr-out-special" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-sub"><span>Net Premium</span><span id="mr-out-net" class="tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">VAT (<span id="mr-out-vat-p">15</span>%)</span><span id="mr-out-vat" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Disaster Fund (<span id="mr-out-dis-p">1</span>%)</span><span id="mr-out-dis" class="val tabular-nums">0.00 ETB</span></div>
              <div class="breakdown-row"><span class="lbl">Stamp Duty</span><span id="mr-out-stamp" class="val tabular-nums">0.00 ETB</span></div>
              <div class="payable-box">
                <div>
                  <div class="payable-label">Total Payable</div>
                  <div class="payable-am">ጠቅላላ የሚከፈል</div>
                </div>
                <div id="mr-out-total" class="payable-val tabular-nums">0.00 ETB</div>
              </div>
              <button id="mr-save-btn" type="button" class="primary-cta no-print">+ Add to Marine Schedule</button>
              <button id="mr-cancel-btn" type="button" class="secondary-cta no-print hidden">Cancel Edit</button>
            </div>
          </div>
        </div>

        <div class="right-stack">
          <div class="kpi-row">
            <div class="kpi"><div class="kpi-k">Shipments</div><div id="mr-kpi-count" class="kpi-v tabular-nums">0</div></div>
            <div class="kpi"><div class="kpi-k">Sum Insured</div><div id="mr-kpi-sum" class="kpi-v tabular-nums">0.00</div></div>
            <div class="kpi"><div class="kpi-k">Net Premium</div><div id="mr-kpi-net" class="kpi-v tabular-nums">0.00</div></div>
            <div class="kpi"><div class="kpi-k">Grand Total</div><div id="mr-kpi-total" class="kpi-v emerald tabular-nums">0.00 ETB</div></div>
          </div>

          <div class="card">
            <div class="toolbar-row">
              <div>
                <h2 class="card-title">Marine Schedule &amp; Totals</h2>
                <p class="card-sub">Cargo consignments &amp; transit covers</p>
              </div>
              <div class="toolbar-actions no-print">
                <input id="mr-search" type="search" class="search-input" placeholder="Search cargo / clause..." />
                <button id="mr-undo-btn" type="button" class="btn-sm hidden">Undo</button>
                <button id="mr-csv-btn" type="button" class="btn-sm">CSV</button>
                <button id="mr-clear-btn" type="button" class="btn-sm btn-danger">Clear</button>
              </div>
            </div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>#</th>
                    <th>Cargo / Voyage</th>
                    <th>Clause</th>
                    <th class="text-right">Sum Insured</th>
                    <th class="text-right">Rate (‰)</th>
                    <th class="text-right">Net</th>
                    <th class="text-right">VAT</th>
                    <th class="text-right">Disaster</th>
                    <th class="text-right">Stamp</th>
                    <th class="text-right">Total</th>
                    <th class="text-center no-print">Actions</th>
                  </tr>
                </thead>
                <tbody id="mr-tbody"></tbody>
                <tfoot id="mr-tfoot" class="hidden">
                  <tr>
                    <td colspan="3">GRAND TOTAL</td>
                    <td id="mr-gt-sum" class="text-right tabular-nums">0.00</td>
                    <td></td>
                    <td id="mr-gt-net" class="text-right tabular-nums">0.00</td>
                    <td id="mr-gt-vat" class="text-right tabular-nums">0.00</td>
                    <td id="mr-gt-dis" class="text-right tabular-nums">0.00</td>
                    <td id="mr-gt-stamp" class="text-right tabular-nums">0.00</td>
                    <td id="mr-gt-total" class="text-right tabular-nums" style="color:var(--emerald);">0.00 ETB</td>
                    <td class="no-print"></td>
                  </tr>
                </tfoot>
              </table>
            </div>
          </div>
        </div>
      </section>
    </div>
  </main>

  <script>
    (function () {
      const STORAGE_KEY = 'et_insurance_calc_v6';

      let activeTab = 'motor';
      let vehicleType = 'Truck';
      let fireCategory = 'Commercial';
      let fireDiscountMode = 'sequential';

      let motorSchedule = [];
      let fireSchedule = [];
      let marineSchedule = [];

      let editingMotorIdx = null;
      let editingFireIdx = null;
      let editingMarineIdx = null;

      let deletedMotor = null;
      let deletedFire = null;
      let deletedMarine = null;

      let memoryStore = null;
      let confirmCallback = null;
      let toastTimeout = null;

      const byId = (id) => document.getElementById(id);
      const setText = (id, v) => { const el = byId(id); if (el) el.textContent = v; };
      const setVal = (id, v) => { const el = byId(id); if (el) el.value = v; };

      function round2(n) {
        if (!Number.isFinite(n)) return 0;
        return Math.round((n + Number.EPSILON) * 100) / 100;
      }

      function numVal(id, max = Infinity) {
        const el = byId(id);
        if (!el) return 0;
        const v = parseFloat(el.value);
        if (!Number.isFinite(v) || v < 0) return 0;
        return Math.min(v, max);
      }

      function fmt(amount, withCurrency = true) {
        const s = round2(amount).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        return withCurrency ? `${s} ETB` : s;
      }

      function esc(s) {
        return String(s ?? '').replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
      }

      function toast(msg) {
        const el = byId('toast');
        if (!el) return;
        el.textContent = msg;
        el.classList.remove('hidden');
        clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => el.classList.add('hidden'), 2400);
      }

      function updateOfflineChip() {
        const online = typeof navigator !== 'undefined' ? navigator.onLine !== false : true;
        const chip = byId('offline-chip');
        const label = byId('offline-label');
        if (chip) chip.classList.toggle('offline', !online);
        if (label) label.textContent = online ? 'Offline Ready' : 'Offline';
      }

      // Safe inline manifest & service worker registration (guarded for sandboxed/blob/file contexts)
      function registerOfflineAssets() {
        try {
          if (typeof document !== 'undefined' && typeof Blob !== 'undefined' && typeof URL !== 'undefined') {
            const manifest = {
              name: 'Insurance Premium Calculator',
              short_name: 'ET Insurance',
              display: 'standalone',
              background_color: '#f1f5f9',
              theme_color: '#0f172a',
            };
            const mBlob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
            const link = document.createElement('link');
            link.rel = 'manifest';
            link.href = URL.createObjectURL(mBlob);
            document.head.appendChild(link);
          }
          const isSecure = window.isSecureContext && window.location && window.location.protocol !== 'file:' && window.location.protocol !== 'blob:';
          if (isSecure && 'serviceWorker' in navigator && typeof Blob !== 'undefined') {
            const swCode = "self.addEventListener('install',()=>self.skipWaiting());self.addEventListener('activate',e=>e.waitUntil(self.clients.claim()));";
            const swBlob = new Blob([swCode], { type: 'application/javascript' });
            const swUrl = URL.createObjectURL(swBlob);
            navigator.serviceWorker.register(swUrl).catch(() => {});
          }
        } catch (_) {}
      }

      // ==================== CONFIRM MODAL ====================
      function openConfirm(title, msg) {
        return new Promise((resolve) => {
          confirmCallback = resolve;
          setText('confirm-title', title);
          setText('confirm-msg', msg);
          byId('confirm-modal').classList.remove('hidden');
          byId('confirm-cancel').focus();
        });
      }

      function closeConfirm(ok) {
        byId('confirm-modal').classList.add('hidden');
        const cb = confirmCallback;
        confirmCallback = null;
        if (cb) cb(Boolean(ok));
      }

      // ==================== STORAGE (v6 + in-memory fallback) ====================
      function readStore() {
        try {
          if (window.localStorage) {
            return window.localStorage.getItem(STORAGE_KEY)
              || window.localStorage.getItem('et_insurance_calc_v5')
              || window.localStorage.getItem('et_insurance_calc_v4');
          }
        } catch (_) {}
        return memoryStore;
      }

      function writeStore(raw) {
        memoryStore = raw;
        try {
          if (window.localStorage) window.localStorage.setItem(STORAGE_KEY, raw);
        } catch (_) {}
      }

      function collectState() {
        return {
          version: 6,
          activeTab,
          vehicleType,
          fireCategory,
          fireDiscountMode,
          meta: {
            insured: (byId('meta-insured') && byId('meta-insured').value) || '',
            ref: (byId('meta-ref') && byId('meta-ref').value) || '',
            date: (byId('meta-date') && byId('meta-date').value) || '',
          },
          motorInputs: {
            plate: (byId('m-plate') && byId('m-plate').value) || '',
            sum: numVal('m-sum'),
            rate: numVal('m-rate', 100),
            bsgSum: numVal('m-bsg-sum'),
            bsgRate: numVal('m-bsg-rate', 100),
            terrOd: numVal('m-terr-od', 100),
            tpTruck: numVal('m-tp-truck'),
            tpTrailer: numVal('m-tp-trailer'),
            vat: numVal('m-vat', 100),
            dis: numVal('m-dis', 100),
            stamp: numVal('m-stamp'),
          },
          fireInputs: {
            desc: (byId('f-desc') && byId('f-desc').value) || '',
            sum: numVal('f-sum'),
            rate: numVal('f-rate'),
            main: numVal('f-main'),
            special: numVal('f-special'),
            areaDisc: numVal('f-area-disc', 100),
            largeDisc: numVal('f-large-disc', 100),
            vat: numVal('f-vat', 100),
            dis: numVal('f-dis', 100),
            stamp: numVal('f-stamp'),
          },
          marineInputs: {
            desc: (byId('mr-desc') && byId('mr-desc').value) || '',
            clause: (byId('mr-clause-select') && byId('mr-clause-select').value) || 'ICC (A)',
            sum: numVal('mr-sum'),
            rate: numVal('mr-rate'),
            main: numVal('mr-main'),
            special: numVal('mr-special'),
            vat: numVal('mr-vat', 100),
            dis: numVal('mr-dis', 100),
            stamp: numVal('mr-stamp'),
          },
          motorSchedule,
          fireSchedule,
          marineSchedule,
        };
      }

      function applyState(s) {
        if (!s || typeof s !== 'object') return;
        activeTab = ['motor', 'fire', 'marine'].includes(s.activeTab) ? s.activeTab : 'motor';
        vehicleType = s.vehicleType === 'Trailer' ? 'Trailer' : 'Truck';
        fireCategory = ['Commercial', 'Warehouse', 'Residence', 'Machinery'].includes(s.fireCategory) ? s.fireCategory : 'Commercial';
        fireDiscountMode = s.fireDiscountMode === 'additive' ? 'additive' : 'sequential';

        if (s.meta) {
          setVal('meta-insured', s.meta.insured || '');
          setVal('meta-ref', s.meta.ref || '');
          setVal('meta-date', s.meta.date || '');
        }
        if (s.motorInputs) {
          const m = s.motorInputs;
          setVal('m-plate', m.plate ?? '');
          setVal('m-sum', m.sum ?? 2500000);
          setVal('m-rate', m.rate ?? 2);
          setVal('m-bsg-sum', m.bsgSum ?? 50000);
          setVal('m-bsg-rate', m.bsgRate ?? 5);
          setVal('m-terr-od', m.terrOd ?? 15);
          setVal('m-tp-truck', m.tpTruck ?? 6737.5);
          setVal('m-tp-trailer', m.tpTrailer ?? 3850);
          setVal('m-vat', m.vat ?? 15);
          setVal('m-dis', m.dis ?? 1);
          setVal('m-stamp', m.stamp ?? 15);
        }
        if (s.fireInputs) {
          const f = s.fireInputs;
          setVal('f-desc', f.desc ?? '');
          setVal('f-sum', f.sum ?? 1000000);
          setVal('f-rate', f.rate ?? 2.5);
          setVal('f-main', f.main ?? 1.5);
          setVal('f-special', f.special ?? 0.5);
          setVal('f-area-disc', f.areaDisc ?? 5);
          setVal('f-large-disc', f.largeDisc ?? 10);
          setVal('f-vat', f.vat ?? 15);
          setVal('f-dis', f.dis ?? 1);
          setVal('f-stamp', f.stamp ?? 5);
        }
        if (s.marineInputs) {
          const mr = s.marineInputs;
          setVal('mr-desc', mr.desc ?? '');
          setVal('mr-clause-select', mr.clause || 'ICC (A)');
          setVal('mr-sum', mr.sum ?? 3000000);
          setVal('mr-rate', mr.rate ?? 3.5);
          setVal('mr-main', mr.main ?? 1.2);
          setVal('mr-special', mr.special ?? 0.75);
          setVal('mr-vat', mr.vat ?? 15);
          setVal('mr-dis', mr.dis ?? 1);
          setVal('mr-stamp', mr.stamp ?? 5);
        }

        motorSchedule = Array.isArray(s.motorSchedule) ? s.motorSchedule : [];
        fireSchedule = Array.isArray(s.fireSchedule) ? s.fireSchedule : [];
        marineSchedule = Array.isArray(s.marineSchedule) ? s.marineSchedule : [];
      }

      function saveState() {
        try { writeStore(JSON.stringify(collectState())); } catch (_) {}
      }

      function loadState() {
        try {
          const raw = readStore();
          if (raw) applyState(JSON.parse(raw));
        } catch (_) {}
        if (!byId('meta-date').value) setVal('meta-date', new Date().toISOString().slice(0, 10));
        if (!byId('meta-ref').value) setVal('meta-ref', 'POL-' + new Date().toISOString().slice(0, 10).replace(/-/g, '') + '-01');
      }

      // ==================== TABS ====================
      function switchTab(tab, persist = true) {
        activeTab = ['motor', 'fire', 'marine'].includes(tab) ? tab : 'motor';
        ['motor', 'fire', 'marine'].forEach((k) => {
          const panel = byId(`panel-${k}`);
          const btn = byId(`tab-${k}`);
          const active = k === activeTab;
          if (panel) {
            panel.hidden = !active;
            panel.classList.toggle('hidden', !active);
            panel.style.display = active ? 'grid' : 'none';
          }
          if (btn) btn.setAttribute('aria-selected', String(active));
        });
        if (persist) saveState();
      }

      // ==================== MOTOR ====================
      function setVehicleType(type, persist = true) {
        vehicleType = type === 'Trailer' ? 'Trailer' : 'Truck';
        byId('m-btn-truck').classList.toggle('active', vehicleType === 'Truck');
        byId('m-btn-trailer').classList.toggle('active', vehicleType === 'Trailer');
        setVal('m-type-select', vehicleType);
        setText('m-badge', vehicleType);
        setText('m-out-unit', '1 Vehicle');
        calcMotor();
        if (persist) saveState();
      }

      function calcMotor() {
        const sum = numVal('m-sum');
        const rate = numVal('m-rate', 100);
        const bsgSum = numVal('m-bsg-sum');
        const bsgRate = numVal('m-bsg-rate', 100);
        const odPct = numVal('m-terr-od', 100);
        const tp = vehicleType === 'Trailer' ? numVal('m-tp-trailer') : numVal('m-tp-truck');
        const vatPct = numVal('m-vat', 100);
        const disPct = numVal('m-dis', 100);
        const stamp = numVal('m-stamp');

        // Territory Own Damage is 15% of Basic Own Damage
        const basic = round2(sum * (rate / 100));
        const bsg = round2(bsgSum * (bsgRate / 100));
        const od = round2(basic * (odPct / 100));
        const net = round2(basic + bsg + od + tp);
        const vat = round2(net * (vatPct / 100));
        const dis = round2(net * (disPct / 100));
        const total = round2(net + vat + dis + stamp);

        setText('m-out-basic', fmt(basic));
        setText('m-out-bsg', fmt(bsg));
        setText('m-out-od', fmt(od));
        setText('m-out-tp', fmt(tp));
        setText('m-out-net', fmt(net));
        setText('m-out-vat-p', vatPct);
        setText('m-out-dis-p', disPct);
        setText('m-out-vat', fmt(vat));
        setText('m-out-dis', fmt(dis));
        setText('m-out-stamp', fmt(stamp));
        setText('m-out-total', fmt(total));

        saveState();
        return {
          plate: (byId('m-plate').value || '').trim() || `Vehicle ${motorSchedule.length + 1}`,
          type: vehicleType,
          vehicles: 1,
          sum,
          net,
          vat,
          dis,
          stamp,
          total,
        };
      }

      function saveMotorItem() {
        const item = calcMotor();
        if (editingMotorIdx !== null && motorSchedule[editingMotorIdx]) {
          motorSchedule[editingMotorIdx] = item;
          editingMotorIdx = null;
          setText('m-save-btn', '+ Add to Motor Schedule');
          byId('m-cancel-btn').classList.add('hidden');
          toast('Motor item updated.');
        } else {
          motorSchedule.push(item);
          toast('Added to Motor Schedule.');
        }
        renderMotorTable();
        saveState();
      }

      function editMotorItem(idx) {
        const item = motorSchedule[idx];
        if (!item) return;
        editingMotorIdx = idx;
        setVal('m-plate', item.plate);
        setVal('m-sum', item.sum);
        setVehicleType(item.type, false);
        setText('m-save-btn', 'Update Motor Item');
        byId('m-cancel-btn').classList.remove('hidden');
        switchTab('motor');
      }

      function cancelMotorEdit() {
        editingMotorIdx = null;
        setText('m-save-btn', '+ Add to Motor Schedule');
        byId('m-cancel-btn').classList.add('hidden');
      }

      function deleteMotorItem(idx) {
        deletedMotor = { item: motorSchedule[idx], idx };
        motorSchedule.splice(idx, 1);
        if (editingMotorIdx === idx) cancelMotorEdit();
        byId('m-undo-btn').classList.remove('hidden');
        renderMotorTable();
        saveState();
        toast('Motor item removed (Undo available).');
      }

      function undoMotorDelete() {
        if (!deletedMotor) return;
        motorSchedule.splice(Math.min(deletedMotor.idx, motorSchedule.length), 0, deletedMotor.item);
        deletedMotor = null;
        byId('m-undo-btn').classList.add('hidden');
        renderMotorTable();
        saveState();
        toast('Restored motor item.');
      }

      async function clearMotorTable() {
        if (!motorSchedule.length) return;
        if (!await openConfirm('Clear Motor Schedule', 'Remove all vehicles from the Motor schedule?')) return;
        motorSchedule = [];
        cancelMotorEdit();
        renderMotorTable();
        saveState();
      }

      function renderMotorTable() {
        const q = ((byId('m-search') && byId('m-search').value) || '').trim().toLowerCase();
        const rows = motorSchedule
          .map((it, idx) => ({ it, idx }))
          .filter(({ it }) => !q || `${it.plate} ${it.type}`.toLowerCase().includes(q));

        const tbody = byId('m-tbody');
        const tfoot = byId('m-tfoot');
        let veh = 0, sum = 0, net = 0, vat = 0, dis = 0, stamp = 0, total = 0;

        if (!rows.length) {
          tbody.innerHTML = '<tr><td colspan="11" class="text-center" style="padding:24px; color:#64748b;">No vehicles in schedule.</td></tr>';
          tfoot.classList.add('hidden');
        } else {
          tbody.innerHTML = rows.map(({ it, idx }, i) => {
            veh += 1;
            sum = round2(sum + it.sum);
            net = round2(net + it.net);
            vat = round2(vat + it.vat);
            dis = round2(dis + it.dis);
            stamp = round2(stamp + it.stamp);
            total = round2(total + it.total);
            return `
              <tr>
                <td>${i + 1}</td>
                <td><strong>${esc(it.plate)}</strong></td>
                <td>${esc(it.type)}</td>
                <td class="text-center tabular-nums">1</td>
                <td class="text-right tabular-nums">${fmt(it.sum, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.net, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.vat, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.dis, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.stamp, false)}</td>
                <td class="text-right tabular-nums" style="font-weight:800;">${fmt(it.total, false)}</td>
                <td class="text-center no-print">
                  <button type="button" class="btn-sm" data-m-edit="${idx}">Edit</button>
                  <button type="button" class="btn-sm btn-danger" data-m-del="${idx}">Del</button>
                </td>
              </tr>
            `;
          }).join('');
          tfoot.classList.remove('hidden');
        }

        setText('m-gt-veh', veh);
        setText('m-gt-sum', fmt(sum, false));
        setText('m-gt-net', fmt(net, false));
        setText('m-gt-vat', fmt(vat, false));
        setText('m-gt-dis', fmt(dis, false));
        setText('m-gt-stamp', fmt(stamp, false));
        setText('m-gt-total', fmt(total));

        setText('m-kpi-count', veh);
        setText('m-kpi-sum', fmt(sum, false));
        setText('m-kpi-net', fmt(net, false));
        setText('m-kpi-total', fmt(total));
      }

      // ==================== FIRE ====================
      function setFireCategory(cat, persist = true) {
        const valid = ['Commercial', 'Warehouse', 'Residence', 'Machinery'];
        fireCategory = valid.includes(cat) ? cat : 'Commercial';
        document.querySelectorAll('[data-fcat]').forEach((b) => b.classList.toggle('active', b.dataset.fcat === fireCategory));
        setVal('f-cat-select', fireCategory);
        setText('f-badge', fireCategory);
        if (persist) saveState();
      }

      function setFireDiscountMode(mode, persist = true) {
        fireDiscountMode = mode === 'additive' ? 'additive' : 'sequential';
        byId('f-mode-seq').classList.toggle('active', fireDiscountMode === 'sequential');
        byId('f-mode-add').classList.toggle('active', fireDiscountMode === 'additive');
        setText('f-out-mode', fireDiscountMode === 'additive' ? 'Additive' : 'Sequential');
        calcFire();
        if (persist) saveState();
      }

      function calcFire() {
        const sum = numVal('f-sum');
        const rate = numVal('f-rate');
        const mainR = numVal('f-main');
        const specR = numVal('f-special');
        const areaP = numVal('f-area-disc', 100);
        const largeP = numVal('f-large-disc', 100);
        const vatP = numVal('f-vat', 100);
        const disP = numVal('f-dis', 100);
        const stamp = numVal('f-stamp');

        const basic = round2((sum * rate) / 1000);
        const main = round2((sum * mainR) / 1000);
        const special = round2((sum * specR) / 1000);
        const gross = round2(basic + main + special);

        let areaDisc = 0, largeDisc = 0, net = gross;
        if (fireDiscountMode === 'additive') {
          const comb = Math.min(100, areaP + largeP);
          areaDisc = round2(gross * (areaP / 100));
          largeDisc = round2(gross * (largeP / 100));
          net = round2(gross * (1 - comb / 100));
        } else {
          areaDisc = round2(gross * (areaP / 100));
          const afterArea = round2(gross - areaDisc);
          largeDisc = round2(afterArea * (largeP / 100));
          net = round2(afterArea - largeDisc);
        }

        const vat = round2(net * (vatP / 100));
        const dis = round2(net * (disP / 100));
        const total = round2(net + vat + dis + stamp);

        setText('f-out-basic', fmt(basic));
        setText('f-out-main', fmt(main));
        setText('f-out-special', fmt(special));
        setText('f-out-area', `-${fmt(areaDisc)}`);
        setText('f-out-large', `-${fmt(largeDisc)}`);
        setText('f-out-net', fmt(net));
        setText('f-out-vat-p', vatP);
        setText('f-out-dis-p', disP);
        setText('f-out-vat', fmt(vat));
        setText('f-out-dis', fmt(dis));
        setText('f-out-stamp', fmt(stamp));
        setText('f-out-total', fmt(total));

        saveState();
        return {
          desc: (byId('f-desc').value || '').trim() || `Property ${fireSchedule.length + 1}`,
          category: fireCategory,
          sum,
          rate,
          net,
          vat,
          dis,
          stamp,
          total,
        };
      }

      function saveFireItem() {
        const item = calcFire();
        if (editingFireIdx !== null && fireSchedule[editingFireIdx]) {
          fireSchedule[editingFireIdx] = item;
          editingFireIdx = null;
          setText('f-save-btn', '+ Add to Fire Schedule');
          byId('f-cancel-btn').classList.add('hidden');
          toast('Fire item updated.');
        } else {
          fireSchedule.push(item);
          toast('Added to Fire Schedule.');
        }
        renderFireTable();
        saveState();
      }

      function editFireItem(idx) {
        const item = fireSchedule[idx];
        if (!item) return;
        editingFireIdx = idx;
        setVal('f-desc', item.desc);
        setVal('f-sum', item.sum);
        setVal('f-rate', item.rate);
        setFireCategory(item.category, false);
        setText('f-save-btn', 'Update Fire Item');
        byId('f-cancel-btn').classList.remove('hidden');
        switchTab('fire');
      }

      function cancelFireEdit() {
        editingFireIdx = null;
        setText('f-save-btn', '+ Add to Fire Schedule');
        byId('f-cancel-btn').classList.add('hidden');
      }

      function deleteFireItem(idx) {
        deletedFire = { item: fireSchedule[idx], idx };
        fireSchedule.splice(idx, 1);
        if (editingFireIdx === idx) cancelFireEdit();
        byId('f-undo-btn').classList.remove('hidden');
        renderFireTable();
        saveState();
        toast('Fire item removed (Undo available).');
      }

      function undoFireDelete() {
        if (!deletedFire) return;
        fireSchedule.splice(Math.min(deletedFire.idx, fireSchedule.length), 0, deletedFire.item);
        deletedFire = null;
        byId('f-undo-btn').classList.add('hidden');
        renderFireTable();
        saveState();
        toast('Restored fire item.');
      }

      async function clearFireTable() {
        if (!fireSchedule.length) return;
        if (!await openConfirm('Clear Fire Schedule', 'Remove all items from the Fire schedule?')) return;
        fireSchedule = [];
        cancelFireEdit();
        renderFireTable();
        saveState();
      }

      function renderFireTable() {
        const q = ((byId('f-search') && byId('f-search').value) || '').trim().toLowerCase();
        const rows = fireSchedule
          .map((it, idx) => ({ it, idx }))
          .filter(({ it }) => !q || `${it.desc} ${it.category}`.toLowerCase().includes(q));

        const tbody = byId('f-tbody');
        const tfoot = byId('f-tfoot');
        let sum = 0, net = 0, vat = 0, dis = 0, stamp = 0, total = 0;

        if (!rows.length) {
          tbody.innerHTML = '<tr><td colspan="11" class="text-center" style="padding:24px; color:#64748b;">No items in schedule.</td></tr>';
          tfoot.classList.add('hidden');
        } else {
          tbody.innerHTML = rows.map(({ it, idx }, i) => {
            sum = round2(sum + it.sum);
            net = round2(net + it.net);
            vat = round2(vat + it.vat);
            dis = round2(dis + it.dis);
            stamp = round2(stamp + it.stamp);
            total = round2(total + it.total);
            return `
              <tr>
                <td>${i + 1}</td>
                <td><strong>${esc(it.desc)}</strong></td>
                <td>${esc(it.category)}</td>
                <td class="text-right tabular-nums">${fmt(it.sum, false)}</td>
                <td class="text-right tabular-nums">${Number(it.rate).toFixed(2)}</td>
                <td class="text-right tabular-nums">${fmt(it.net, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.vat, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.dis, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.stamp, false)}</td>
                <td class="text-right tabular-nums" style="font-weight:800;">${fmt(it.total, false)}</td>
                <td class="text-center no-print">
                  <button type="button" class="btn-sm" data-f-edit="${idx}">Edit</button>
                  <button type="button" class="btn-sm btn-danger" data-f-del="${idx}">Del</button>
                </td>
              </tr>
            `;
          }).join('');
          tfoot.classList.remove('hidden');
        }

        setText('f-gt-sum', fmt(sum, false));
        setText('f-gt-net', fmt(net, false));
        setText('f-gt-vat', fmt(vat, false));
        setText('f-gt-dis', fmt(dis, false));
        setText('f-gt-stamp', fmt(stamp, false));
        setText('f-gt-total', fmt(total));

        setText('f-kpi-count', rows.length);
        setText('f-kpi-sum', fmt(sum, false));
        setText('f-kpi-net', fmt(net, false));
        setText('f-kpi-total', fmt(total));
      }

      // ==================== MARINE ====================
      function setMarineClause(clause, persist = true) {
        const valid = ['ICC (A)', 'ICC (B)', 'ICC (C)', 'Air/Land'];
        const chosen = valid.includes(clause) ? clause : 'ICC (A)';
        document.querySelectorAll('[data-clause]').forEach((b) => b.classList.toggle('active', b.dataset.clause === chosen));
        setVal('mr-clause-select', chosen);
        setText('mr-badge', chosen);
        setText('mr-out-clause', chosen);
        calcMarine();
        if (persist) saveState();
      }

      function calcMarine() {
        const clause = (byId('mr-clause-select') && byId('mr-clause-select').value) || 'ICC (A)';
        const sum = numVal('mr-sum');
        const rate = numVal('mr-rate');
        const mainR = numVal('mr-main');
        const specR = numVal('mr-special');
        const vatP = numVal('mr-vat', 100);
        const disP = numVal('mr-dis', 100);
        const stamp = numVal('mr-stamp');

        const basic = round2((sum * rate) / 1000);
        const main = round2((sum * mainR) / 1000);
        const special = round2((sum * specR) / 1000);
        const net = round2(basic + main + special);
        const vat = round2(net * (vatP / 100));
        const dis = round2(net * (disP / 100));
        const total = round2(net + vat + dis + stamp);

        setText('mr-out-basic', fmt(basic));
        setText('mr-out-main', fmt(main));
        setText('mr-out-special', fmt(special));
        setText('mr-out-net', fmt(net));
        setText('mr-out-vat-p', vatP);
        setText('mr-out-dis-p', disP);
        setText('mr-out-vat', fmt(vat));
        setText('mr-out-dis', fmt(dis));
        setText('mr-out-stamp', fmt(stamp));
        setText('mr-out-total', fmt(total));

        saveState();
        return {
          desc: (byId('mr-desc').value || '').trim() || `Cargo ${marineSchedule.length + 1}`,
          clause,
          sum,
          rate,
          net,
          vat,
          dis,
          stamp,
          total,
        };
      }

      function saveMarineItem() {
        const item = calcMarine();
        if (editingMarineIdx !== null && marineSchedule[editingMarineIdx]) {
          marineSchedule[editingMarineIdx] = item;
          editingMarineIdx = null;
          setText('mr-save-btn', '+ Add to Marine Schedule');
          byId('mr-cancel-btn').classList.add('hidden');
          toast('Marine item updated.');
        } else {
          marineSchedule.push(item);
          toast('Added to Marine Schedule.');
        }
        renderMarineTable();
        saveState();
      }

      function editMarineItem(idx) {
        const item = marineSchedule[idx];
        if (!item) return;
        editingMarineIdx = idx;
        setVal('mr-desc', item.desc);
        setVal('mr-sum', item.sum);
        setVal('mr-rate', item.rate);
        setMarineClause(item.clause, false);
        setText('mr-save-btn', 'Update Marine Item');
        byId('mr-cancel-btn').classList.remove('hidden');
        switchTab('marine');
      }

      function cancelMarineEdit() {
        editingMarineIdx = null;
        setText('mr-save-btn', '+ Add to Marine Schedule');
        byId('mr-cancel-btn').classList.add('hidden');
      }

      function deleteMarineItem(idx) {
        deletedMarine = { item: marineSchedule[idx], idx };
        marineSchedule.splice(idx, 1);
        if (editingMarineIdx === idx) cancelMarineEdit();
        byId('mr-undo-btn').classList.remove('hidden');
        renderMarineTable();
        saveState();
        toast('Marine item removed (Undo available).');
      }

      function undoMarineDelete() {
        if (!deletedMarine) return;
        marineSchedule.splice(Math.min(deletedMarine.idx, marineSchedule.length), 0, deletedMarine.item);
        deletedMarine = null;
        byId('mr-undo-btn').classList.add('hidden');
        renderMarineTable();
        saveState();
        toast('Restored marine item.');
      }

      async function clearMarineTable() {
        if (!marineSchedule.length) return;
        if (!await openConfirm('Clear Marine Schedule', 'Remove all shipments from the Marine schedule?')) return;
        marineSchedule = [];
        cancelMarineEdit();
        renderMarineTable();
        saveState();
      }

      function renderMarineTable() {
        const q = ((byId('mr-search') && byId('mr-search').value) || '').trim().toLowerCase();
        const rows = marineSchedule
          .map((it, idx) => ({ it, idx }))
          .filter(({ it }) => !q || `${it.desc} ${it.clause}`.toLowerCase().includes(q));

        const tbody = byId('mr-tbody');
        const tfoot = byId('mr-tfoot');
        let sum = 0, net = 0, vat = 0, dis = 0, stamp = 0, total = 0;

        if (!rows.length) {
          tbody.innerHTML = '<tr><td colspan="11" class="text-center" style="padding:24px; color:#64748b;">No shipments in schedule.</td></tr>';
          tfoot.classList.add('hidden');
        } else {
          tbody.innerHTML = rows.map(({ it, idx }, i) => {
            sum = round2(sum + it.sum);
            net = round2(net + it.net);
            vat = round2(vat + it.vat);
            dis = round2(dis + it.dis);
            stamp = round2(stamp + it.stamp);
            total = round2(total + it.total);
            return `
              <tr>
                <td>${i + 1}</td>
                <td><strong>${esc(it.desc)}</strong></td>
                <td>${esc(it.clause)}</td>
                <td class="text-right tabular-nums">${fmt(it.sum, false)}</td>
                <td class="text-right tabular-nums">${Number(it.rate).toFixed(2)}</td>
                <td class="text-right tabular-nums">${fmt(it.net, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.vat, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.dis, false)}</td>
                <td class="text-right tabular-nums">${fmt(it.stamp, false)}</td>
                <td class="text-right tabular-nums" style="font-weight:800;">${fmt(it.total, false)}</td>
                <td class="text-center no-print">
                  <button type="button" class="btn-sm" data-mr-edit="${idx}">Edit</button>
                  <button type="button" class="btn-sm btn-danger" data-mr-del="${idx}">Del</button>
                </td>
              </tr>
            `;
          }).join('');
          tfoot.classList.remove('hidden');
        }

        setText('mr-gt-sum', fmt(sum, false));
        setText('mr-gt-net', fmt(net, false));
        setText('mr-gt-vat', fmt(vat, false));
        setText('mr-gt-dis', fmt(dis, false));
        setText('mr-gt-stamp', fmt(stamp, false));
        setText('mr-gt-total', fmt(total));

        setText('mr-kpi-count', rows.length);
        setText('mr-kpi-sum', fmt(sum, false));
        setText('mr-kpi-net', fmt(net, false));
        setText('mr-kpi-total', fmt(total));
      }

      // ==================== CSV & JSON BACKUP / RESET ====================
      function downloadText(filename, content, mime) {
        const blob = new Blob([content], { type: mime });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
      }

      const csvCell = (v) => /[",\n\r]/.test(String(v ?? '')) ? `"${String(v).replace(/"/g, '""')}"` : String(v ?? '');

      function exportMotorCsv() {
        const rows = [
          ['#', 'Plate', 'Type', 'Vehicle', 'Sum Insured', 'Net', 'VAT', 'Disaster', 'Stamp', 'Total'],
          ...motorSchedule.map((it, i) => [i + 1, it.plate, it.type, 1, it.sum, it.net, it.vat, it.dis, it.stamp, it.total]),
        ];
        downloadText('motor_schedule.csv', rows.map((r) => r.map(csvCell).join(',')).join('\n'), 'text/csv;charset=utf-8');
        toast('Exported Motor CSV.');
      }

      function exportFireCsv() {
        const rows = [
          ['#', 'Description', 'Category', 'Sum Insured', 'Rate Permille', 'Net', 'VAT', 'Disaster', 'Stamp', 'Total'],
          ...fireSchedule.map((it, i) => [i + 1, it.desc, it.category, it.sum, it.rate, it.net, it.vat, it.dis, it.stamp, it.total]),
        ];
        downloadText('fire_schedule.csv', rows.map((r) => r.map(csvCell).join(',')).join('\n'), 'text/csv;charset=utf-8');
        toast('Exported Fire CSV.');
      }

      function exportMarineCsv() {
        const rows = [
          ['#', 'Cargo', 'Clause', 'Sum Insured', 'Rate Permille', 'Net', 'VAT', 'Disaster', 'Stamp', 'Total'],
          ...marineSchedule.map((it, i) => [i + 1, it.desc, it.clause, it.sum, it.rate, it.net, it.vat, it.dis, it.stamp, it.total]),
        ];
        downloadText('marine_schedule.csv', rows.map((r) => r.map(csvCell).join(',')).join('\n'), 'text/csv;charset=utf-8');
        toast('Exported Marine CSV.');
      }

      function exportJsonBackup() {
        downloadText('insurance_backup_v6.json', JSON.stringify(collectState(), null, 2), 'application/json');
        toast('JSON backup exported.');
      }

      function triggerJsonImport() {
        const inp = byId('import-json-file');
        if (inp) { inp.value = ''; inp.click(); }
      }

      function importJsonBackup(event) {
        const file = event && event.target && event.target.files && event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const parsed = JSON.parse(String(reader.result || '{}'));
            applyState(parsed);
            saveState();
            initViews();
            toast('JSON backup restored.');
          } catch (_) {
            toast('Invalid JSON backup file.');
          }
        };
        reader.readAsText(file);
      }

      async function resetActiveTab() {
        const ok = await openConfirm('Reset Tab Inputs', `Reset ${activeTab.toUpperCase()} inputs to defaults?`);
        if (!ok) return;
        if (activeTab === 'motor') {
          cancelMotorEdit();
          setVal('m-plate', '');
          setVal('m-sum', 2500000);
          setVal('m-rate', 2);
          setVal('m-bsg-sum', 50000);
          setVal('m-bsg-rate', 5);
          setVal('m-terr-od', 15);
          setVal('m-tp-truck', 6737.5);
          setVal('m-tp-trailer', 3850);
          setVal('m-vat', 15);
          setVal('m-dis', 1);
          setVal('m-stamp', 15);
          setVehicleType('Truck');
        } else if (activeTab === 'fire') {
          cancelFireEdit();
          setVal('f-desc', '');
          setVal('f-sum', 1000000);
          setVal('f-rate', 2.5);
          setVal('f-main', 1.5);
          setVal('f-special', 0.5);
          setVal('f-area-disc', 5);
          setVal('f-large-disc', 10);
          setVal('f-vat', 15);
          setVal('f-dis', 1);
          setVal('f-stamp', 5);
          setFireCategory('Commercial', false);
          setFireDiscountMode('sequential');
        } else {
          cancelMarineEdit();
          setVal('mr-desc', '');
          setVal('mr-sum', 3000000);
          setVal('mr-rate', 3.5);
          setVal('mr-main', 1.2);
          setVal('mr-special', 0.75);
          setVal('mr-vat', 15);
          setVal('mr-dis', 1);
          setVal('mr-stamp', 5);
          setMarineClause('ICC (A)');
        }
        toast('Reset completed.');
      }

      // ==================== EVENT WIRING ====================
      function wireEvents() {
        // Delegated clicks for tabs and table action buttons
        document.addEventListener('click', (e) => {
          const target = e.target && e.target.closest ? e.target.closest('button') : null;
          if (!target) return;
          if (target.dataset.tab) { switchTab(target.dataset.tab, true); return; }
          if (target.dataset.mEdit !== undefined) { editMotorItem(Number(target.dataset.mEdit)); return; }
          if (target.dataset.mDel !== undefined) { deleteMotorItem(Number(target.dataset.mDel)); return; }
          if (target.dataset.fEdit !== undefined) { editFireItem(Number(target.dataset.fEdit)); return; }
          if (target.dataset.fDel !== undefined) { deleteFireItem(Number(target.dataset.fDel)); return; }
          if (target.dataset.mrEdit !== undefined) { editMarineItem(Number(target.dataset.mrEdit)); return; }
          if (target.dataset.mrDel !== undefined) { deleteMarineItem(Number(target.dataset.mrDel)); return; }
        });

        // Header & modal buttons
        byId('btn-export-json').addEventListener('click', exportJsonBackup);
        byId('btn-import-json').addEventListener('click', triggerJsonImport);
        byId('import-json-file').addEventListener('change', importJsonBackup);
        byId('btn-reset-tab').addEventListener('click', resetActiveTab);
        byId('btn-print').addEventListener('click', () => window.print());
        byId('confirm-cancel').addEventListener('click', () => closeConfirm(false));
        byId('confirm-ok').addEventListener('click', () => closeConfirm(true));

        // Meta inputs
        ['meta-insured', 'meta-ref', 'meta-date'].forEach((id) => {
          byId(id).addEventListener('input', saveState);
        });

        // Motor controls
        byId('m-btn-truck').addEventListener('click', () => setVehicleType('Truck'));
        byId('m-btn-trailer').addEventListener('click', () => setVehicleType('Trailer'));
        byId('m-type-select').addEventListener('change', (e) => setVehicleType(e.target.value));
        ['m-plate', 'm-sum', 'm-rate', 'm-bsg-sum', 'm-bsg-rate', 'm-terr-od', 'm-tp-truck', 'm-tp-trailer', 'm-vat', 'm-dis', 'm-stamp'].forEach((id) => {
          byId(id).addEventListener('input', calcMotor);
        });
        byId('m-save-btn').addEventListener('click', saveMotorItem);
        byId('m-cancel-btn').addEventListener('click', cancelMotorEdit);
        byId('m-search').addEventListener('input', renderMotorTable);
        byId('m-undo-btn').addEventListener('click', undoMotorDelete);
        byId('m-csv-btn').addEventListener('click', exportMotorCsv);
        byId('m-clear-btn').addEventListener('click', clearMotorTable);

        // Fire controls
        document.querySelectorAll('[data-fcat]').forEach((b) => {
          b.addEventListener('click', () => setFireCategory(b.dataset.fcat));
        });
        byId('f-cat-select').addEventListener('change', (e) => setFireCategory(e.target.value));
        byId('f-mode-seq').addEventListener('click', () => setFireDiscountMode('sequential'));
        byId('f-mode-add').addEventListener('click', () => setFireDiscountMode('additive'));
        ['f-desc', 'f-sum', 'f-rate', 'f-main', 'f-special', 'f-area-disc', 'f-large-disc', 'f-vat', 'f-dis', 'f-stamp'].forEach((id) => {
          byId(id).addEventListener('input', calcFire);
        });
        byId('f-save-btn').addEventListener('click', saveFireItem);
        byId('f-cancel-btn').addEventListener('click', cancelFireEdit);
        byId('f-search').addEventListener('input', renderFireTable);
        byId('f-undo-btn').addEventListener('click', undoFireDelete);
        byId('f-csv-btn').addEventListener('click', exportFireCsv);
        byId('f-clear-btn').addEventListener('click', clearFireTable);

        // Marine controls
        document.querySelectorAll('[data-clause]').forEach((b) => {
          b.addEventListener('click', () => setMarineClause(b.dataset.clause));
        });
        byId('mr-clause-select').addEventListener('change', (e) => setMarineClause(e.target.value));
        ['mr-desc', 'mr-sum', 'mr-rate', 'mr-main', 'mr-special', 'mr-vat', 'mr-dis', 'mr-stamp'].forEach((id) => {
          byId(id).addEventListener('input', calcMarine);
        });
        byId('mr-save-btn').addEventListener('click', saveMarineItem);
        byId('mr-cancel-btn').addEventListener('click', cancelMarineEdit);
        byId('mr-search').addEventListener('input', renderMarineTable);
        byId('mr-undo-btn').addEventListener('click', undoMarineDelete);
        byId('mr-csv-btn').addEventListener('click', exportMarineCsv);
        byId('mr-clear-btn').addEventListener('click', clearMarineTable);

        document.addEventListener('keydown', (e) => {
          if (e.key === 'Escape' && !byId('confirm-modal').classList.contains('hidden')) closeConfirm(false);
        });

        window.addEventListener('online', updateOfflineChip);
        window.addEventListener('offline', updateOfflineChip);
      }

      function initViews() {
        setVehicleType(vehicleType, false);
        setFireCategory(fireCategory, false);
        setFireDiscountMode(fireDiscountMode, false);
        setMarineClause((byId('mr-clause-select') && byId('mr-clause-select').value) || 'ICC (A)', false);
        calcMotor();
        calcFire();
        calcMarine();
        renderMotorTable();
        renderFireTable();
        renderMarineTable();
        switchTab(activeTab, false);
      }

      function initApp() {
        try {
          updateOfflineChip();
          registerOfflineAssets();
          loadState();
          wireEvents();
          initViews();
        } catch (err) {
          toast('Initialization fallback active.');
        }
      }

      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', initApp);
      } else {
        initApp();
      }
    })();
  </script>
</body>
</html>
```