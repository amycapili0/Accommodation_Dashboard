<!DOCTYPE html>
<html lang="en" data-theme="corporate-navy">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Employee Masterlist &amp; Workforce Dashboard (Offline Standalone)</title>
  <style>
    :root,
    :root[data-theme="corporate-navy"] {
      --bg-page: #f4f6f9;
      --bg-surface: #ffffff;
      --bg-subtle: #edf1f7;
      --bg-header: #ffffff;
      --text-primary: #0f172a;
      --text-secondary: #334155;
      --text-muted: #5b687c;
      --border-default: #dde3ec;
      --border-strong: #c4cedd;
      --accent: #1b365d;
      --accent-hover: #12243f;
      --accent-soft: #eef3f9;
      --accent-soft-border: #c9d8ec;
      --accent-text: #1b365d;
      --success-text: #146c43;
      --success-soft: #eaf6f0;
      --success-border: #bfe3d1;
      --info-text: #1d5d82;
      --info-soft: #ebf5fa;
      --info-border: #c2e0f0;
      --warn-text: #9a5b13;
      --warn-soft: #fbf4ea;
      --warn-border: #eddcb9;
      --danger-text: #b91c1c;
      --danger-soft: #fef2f2;
      --danger-border: #fecaca;
      --bar-dept-1: #1b365d;
      --bar-dept-2: #245b6f;
      --bar-dept-3: #3b5978;
      --bar-dept-4: #4c5c68;
      --bar-dept-5: #8c6239;
      --bar-dept-6: #4a4e69;
      --bar-dept-7: #94a3b8;
      --bar-prop-1: #245b6f;
      --bar-prop-2: #1b365d;
      --bar-prop-3: #8c6239;
      --bar-prop-4: #94a3b8;
      --gender-female: #7a3e58;
      --gender-male: #1b365d;
      --drawer-head-bg: #12243f;
      --drawer-head-text: #f8fafc;
    }

    :root[data-theme="boardroom-charcoal"] {
      --bg-page: #f2f3f4;
      --bg-surface: #ffffff;
      --bg-subtle: #e9ebee;
      --bg-header: #ffffff;
      --text-primary: #181a1d;
      --text-secondary: #2d3136;
      --text-muted: #5c626a;
      --border-default: #d9dde2;
      --border-strong: #bfc6cf;
      --accent: #22262b;
      --accent-hover: #111315;
      --accent-soft: #eef0f2;
      --accent-soft-border: #d0d5dc;
      --accent-text: #181a1d;
      --success-text: #1b6543;
      --success-soft: #ecf5f0;
      --success-border: #c3e2d2;
      --info-text: #275875;
      --info-soft: #edf4f8;
      --info-border: #c5dce9;
      --warn-text: #945a16;
      --warn-soft: #faf3ea;
      --warn-border: #ebd9bd;
      --danger-text: #b91c1c;
      --danger-soft: #fef2f2;
      --danger-border: #fecaca;
      --bar-dept-1: #22262b;
      --bar-dept-2: #275875;
      --bar-dept-3: #1b6543;
      --bar-dept-4: #495057;
      --bar-dept-5: #8b5e2b;
      --bar-dept-6: #5c4d6b;
      --bar-dept-7: #9aa0a8;
      --bar-prop-1: #22262b;
      --bar-prop-2: #275875;
      --bar-prop-3: #8b5e2b;
      --bar-prop-4: #9aa0a8;
      --gender-female: #6e3b4c;
      --gender-male: #22262b;
      --drawer-head-bg: #181a1d;
      --drawer-head-text: #f8f9fa;
    }

    :root[data-theme="sage-stone"] {
      --bg-page: #f3f5f3;
      --bg-surface: #ffffff;
      --bg-subtle: #e7ece8;
      --bg-header: #ffffff;
      --text-primary: #16221e;
      --text-secondary: #293833;
      --text-muted: #54645e;
      --border-default: #d6dfd9;
      --border-strong: #b9c7be;
      --accent: #24473b;
      --accent-hover: #162e26;
      --accent-soft: #ebf2ee;
      --accent-soft-border: #c6d8ce;
      --accent-text: #24473b;
      --success-text: #1b6543;
      --success-soft: #ecf5f0;
      --success-border: #c3e2d2;
      --info-text: #245a6e;
      --info-soft: #ecf4f7;
      --info-border: #c3dce5;
      --warn-text: #945a16;
      --warn-soft: #faf3ea;
      --warn-border: #ebd9bd;
      --danger-text: #b91c1c;
      --danger-soft: #fef2f2;
      --danger-border: #fecaca;
      --bar-dept-1: #24473b;
      --bar-dept-2: #245a6e;
      --bar-dept-3: #3d6b59;
      --bar-dept-4: #46534e;
      --bar-dept-5: #8c6239;
      --bar-dept-6: #58546d;
      --bar-dept-7: #96a39d;
      --bar-prop-1: #24473b;
      --bar-prop-2: #245a6e;
      --bar-prop-3: #8c6239;
      --bar-prop-4: #96a39d;
      --gender-female: #744253;
      --gender-male: #24473b;
      --drawer-head-bg: #162e26;
      --drawer-head-text: #f3f5f3;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-secondary);
      line-height: 1.45;
    }

    .hidden {
      display: none !important;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Header */
    .top-header {
      background-color: var(--bg-header);
      border-bottom: 1px solid var(--border-default);
      position: sticky;
      top: 0;
      z-index: 30;
      padding: 16px 0;
    }

    .header-flex {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand-block {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .brand-icon {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background-color: var(--accent);
      color: #ffffff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 15px;
      flex-shrink: 0;
    }

    .title-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .page-title {
      margin: 0;
      font-size: 20px;
      font-weight: 700;
      color: var(--text-primary);
      letter-spacing: -0.01em;
    }

    .pill-badge {
      display: inline-flex;
      align-items: center;
      padding: 2px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      background-color: var(--accent-soft);
      color: var(--accent-text);
      border: 1px solid var(--accent-soft-border);
    }

    .offline-badge {
      display: inline-flex;
      align-items: center;
      padding: 2px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
      background-color: var(--success-soft);
      color: var(--success-text);
      border: 1px solid var(--success-border);
    }

    .subtitle {
      margin: 3px 0 0;
      font-size: 13px;
      color: var(--text-muted);
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .theme-box {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 7px 12px;
      border-radius: 10px;
      border: 1px solid var(--border-strong);
      background-color: var(--bg-surface);
      font-size: 12px;
    }

    .theme-box label {
      font-size: 10px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
    }

    .theme-box select {
      border: none;
      background: transparent;
      color: var(--text-primary);
      font-weight: 600;
      font-size: 12px;
      cursor: pointer;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 9px 14px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      border: 1px solid transparent;
      transition: background-color 0.15s ease, border-color 0.15s ease;
    }

    .btn-primary {
      background-color: var(--accent);
      color: #ffffff;
    }

    .btn-primary:hover {
      background-color: var(--accent-hover);
    }

    .btn-secondary {
      background-color: var(--bg-surface);
      border-color: var(--border-strong);
      color: var(--text-secondary);
    }

    .btn-secondary:hover {
      background-color: var(--bg-subtle);
    }

    .btn-danger {
      background-color: var(--danger-soft);
      border-color: var(--danger-border);
      color: var(--danger-text);
    }

    .btn-danger:hover {
      background-color: #fee2e2;
    }

    .btn-sm {
      padding: 6px 11px;
      font-size: 12px;
      border-radius: 8px;
    }

    .main-content {
      padding: 24px 0 48px;
      display: flex;
      flex-direction: column;
      gap: 22px;
    }

    .card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-default);
      border-radius: 16px;
      padding: 20px;
    }

    /* KPI Grid */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 16px;
    }

    .kpi-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .kpi-label {
      margin: 0;
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
    }

    .kpi-value {
      margin: 4px 0 0;
      font-size: 28px;
      font-weight: 800;
      color: var(--text-primary);
    }

    .kpi-sub {
      margin: 4px 0 0;
      font-size: 12px;
      color: var(--text-muted);
    }

    .kpi-icon {
      width: 46px;
      height: 46px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 13px;
      border: 1px solid transparent;
      flex-shrink: 0;
    }

    /* Charts Grid */
    .charts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
      gap: 20px;
    }

    .section-head {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 16px;
    }

    .section-title {
      margin: 0;
      font-size: 15px;
      font-weight: 700;
      color: var(--text-primary);
    }

    .section-sub {
      margin: 2px 0 0;
      font-size: 12px;
      color: var(--text-muted);
    }

    .bar-btn {
      display: block;
      width: 100%;
      text-align: left;
      background: transparent;
      border: none;
      padding: 6px 8px;
      margin: 0 -8px;
      border-radius: 10px;
      cursor: pointer;
    }

    .bar-btn:hover {
      background-color: var(--bg-subtle);
    }

    .bar-btn.selected {
      background-color: var(--accent-soft);
      box-shadow: inset 0 0 0 1px var(--accent-soft-border);
    }

    .bar-meta {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      margin-bottom: 5px;
      color: var(--text-primary);
    }

    .bar-track {
      width: 100%;
      height: 10px;
      border-radius: 999px;
      background-color: var(--bg-subtle);
      overflow: hidden;
    }

    .bar-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.35s ease;
    }

    .gender-section {
      margin-top: 20px;
      padding-top: 16px;
      border-top: 1px solid var(--border-default);
    }

    .gender-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
      font-size: 13px;
      font-weight: 700;
      color: var(--text-primary);
    }

    .gender-legend {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      font-size: 12px;
      font-weight: 600;
    }

    .gender-track {
      width: 100%;
      height: 12px;
      border-radius: 999px;
      background-color: var(--bg-subtle);
      overflow: hidden;
      display: flex;
    }

    /* Filters */
    .filter-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
    }

    .filter-search {
      grid-column: span 2;
    }

    @media (max-width: 768px) {
      .filter-search {
        grid-column: span 1;
      }
    }

    .input-control,
    .select-control,
    .textarea-control {
      width: 100%;
      padding: 9px 12px;
      border-radius: 10px;
      border: 1px solid var(--border-strong);
      background-color: var(--bg-surface);
      color: var(--text-primary);
      font-size: 13px;
      font-family: inherit;
    }

    .input-control:focus,
    .select-control:focus,
    .textarea-control:focus {
      outline: none;
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(27, 54, 93, 0.12);
    }

    .filter-footer {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-top: 14px;
      padding-top: 12px;
      border-top: 1px solid var(--border-default);
      font-size: 12px;
      color: var(--text-muted);
    }

    .link-btn {
      background: none;
      border: none;
      padding: 0;
      font-size: 12px;
      font-weight: 600;
      color: var(--accent-text);
      cursor: pointer;
      text-decoration: underline;
    }

    /* Table */
    .table-card {
      padding: 0;
      overflow: hidden;
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 13px;
    }

    thead tr {
      background-color: var(--bg-subtle);
      border-bottom: 1px solid var(--border-default);
    }

    th {
      padding: 12px 14px;
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
      cursor: pointer;
      user-select: none;
      white-space: nowrap;
    }

    th.no-sort {
      cursor: default;
      text-align: right;
    }

    tbody tr {
      border-bottom: 1px solid var(--border-default);
      cursor: pointer;
    }

    tbody tr:hover {
      background-color: var(--accent-soft);
    }

    td {
      padding: 12px 14px;
      vertical-align: middle;
    }

    .emp-id-code {
      display: inline-block;
      padding: 4px 8px;
      border-radius: 7px;
      background-color: var(--bg-subtle);
      color: var(--text-primary);
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 12px;
      font-weight: 700;
    }

    .emp-cell {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .avatar-circle {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      color: #ffffff;
      font-size: 12px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .emp-name {
      font-weight: 600;
      color: var(--text-primary);
    }

    .emp-sub {
      font-size: 12px;
      color: var(--text-muted);
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
      border: 1px solid transparent;
      max-width: 190px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .status-ok {
      background-color: var(--success-soft);
      color: var(--success-text);
      border-color: var(--success-border);
    }

    .status-info {
      background-color: var(--info-soft);
      color: var(--info-text);
      border-color: var(--info-border);
    }

    .status-warn {
      background-color: var(--warn-soft);
      color: var(--warn-text);
      border-color: var(--warn-border);
    }

    .empty-box {
      padding: 48px 20px;
      text-align: center;
    }

    .empty-box h3 {
      margin: 0 0 6px;
      font-size: 15px;
      color: var(--text-primary);
    }

    .empty-box p {
      margin: 0 0 14px;
      font-size: 13px;
      color: var(--text-muted);
    }

    /* Drawer */
    .backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(15, 23, 42, 0.45);
      z-index: 40;
    }

    .drawer {
      position: fixed;
      top: 0;
      right: 0;
      bottom: 0;
      width: 100%;
      max-width: 560px;
      background-color: var(--bg-surface);
      border-left: 1px solid var(--border-default);
      z-index: 50;
      display: flex;
      flex-direction: column;
      box-shadow: -10px 0 30px rgba(15, 23, 42, 0.18);
    }

    .drawer-header {
      background-color: var(--drawer-head-bg);
      color: var(--drawer-head-text);
      padding: 16px 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .drawer-body {
      flex: 1;
      overflow-y: auto;
      padding: 22px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .drawer-footer {
      padding: 14px 22px;
      background-color: var(--bg-subtle);
      border-top: 1px solid var(--border-default);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .preview-banner {
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 14px;
      border-radius: 14px;
      background-color: var(--bg-subtle);
      border: 1px solid var(--border-default);
    }

    .field-group {
      border: 1px solid var(--border-default);
      border-radius: 14px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .group-label {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-bottom: 6px;
      display: block;
    }

    .row-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 12px;
    }

    .row-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
      gap: 12px;
    }

    .field-label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    /* Modals */
    .modal-wrap {
      position: fixed;
      inset: 0;
      background-color: rgba(15, 23, 42, 0.5);
      z-index: 60;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-box {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-default);
      border-radius: 16px;
      width: 100%;
      max-width: 580px;
      max-height: 90vh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      box-shadow: 0 20px 45px rgba(15, 23, 42, 0.25);
    }

    .modal-sm {
      max-width: 420px;
      padding: 22px;
    }

    .modal-header {
      padding: 16px 22px;
      background-color: var(--bg-subtle);
      border-bottom: 1px solid var(--border-default);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .modal-body {
      padding: 20px 22px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
      margin-top: 14px;
      padding-top: 12px;
      border-top: 1px solid var(--border-default);
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 70;
      background-color: #0f172a;
      color: #ffffff;
      padding: 11px 16px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 8px;
      box-shadow: 0 10px 25px rgba(15, 23, 42, 0.25);
    }

    .toast-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background-color: #34d399;
    }
  </style>
</head>
<body>

  <div id="toast" class="toast hidden" role="status" aria-live="polite">
    <span class="toast-dot"></span>
    <span id="toast-message">Action completed</span>
  </div>

  <!-- Confirmation Modal -->
  <div id="confirm-modal" class="modal-wrap hidden">
    <div class="modal-box modal-sm">
      <h3 id="confirm-title" style="margin:0 0 6px;font-size:16px;color:var(--text-primary);">Confirm Action</h3>
      <p id="confirm-message" style="margin:0;font-size:13px;color:var(--text-muted);">Are you sure?</p>
      <div class="modal-actions" style="border-top:none;padding-top:0;">
        <button type="button" id="btn-confirm-cancel" class="btn btn-secondary btn-sm">Cancel</button>
        <button type="button" id="btn-confirm-ok" class="btn btn-danger btn-sm">Confirm</button>
      </div>
    </div>
  </div>

  <input type="file" id="file-import-input" accept=".csv,.json" class="hidden" />

  <header class="top-header">
    <div class="container header-flex">
      <div class="brand-block">
        <div class="brand-icon">KUI-4</div>
        <div>
          <div class="title-row">
            <h1 class="page-title">Employee Masterlist &amp; Workforce Dashboard</h1>
            <span class="pill-badge">67 Records</span>
            <span class="offline-badge">100% Self-Contained (No Internet Needed)</span>
            <span id="save-status-badge" class="pill-badge" title="Browser localStorage persistence status">Saved to Browser (Initialized)</span>
          </div>
          <p class="subtitle">Santa Ana, Cagayan Directory, Department Analytics &amp; Accommodation Logistics</p>
        </div>
      </div>

      <div class="toolbar">
        <div class="theme-box">
          <label for="theme-switcher">Theme</label>
          <select id="theme-switcher" aria-label="Choose visual theme">
            <option value="corporate-navy">Corporate Navy &amp; Slate</option>
            <option value="boardroom-charcoal">Boardroom Charcoal</option>
            <option value="sage-stone">Sage &amp; Stone</option>
          </select>
        </div>
        <button type="button" id="btn-import-file" class="btn btn-secondary" title="Import a saved CSV or JSON backup">Import CSV/JSON</button>
        <button type="button" id="btn-reset-demo" class="btn btn-secondary" title="Restore original embedded dataset">Reset Data</button>
        <button type="button" id="btn-link-file" class="btn btn-secondary" title="Link a CSV or JSON file on disk so saving updates the file directly">Link File</button>
        <button type="button" id="btn-save-backup" class="btn btn-secondary" title="Download a JSON backup snapshot of current records">Save Backup</button>
        <button type="button" id="btn-export-csv" class="btn btn-secondary">Export CSV</button>
        <button type="button" id="btn-open-add" class="btn btn-primary">+ Add Employee</button>
      </div>
    </div>
  </header>

  <main class="container main-content">
    <!-- KPI Cards -->
    <section aria-label="Summary Metrics" class="kpi-grid">
      <div class="card kpi-card">
        <div>
          <p class="kpi-label">Total Employees</p>
          <p id="kpi-total" class="kpi-value">67</p>
          <p class="kpi-sub">Masterlist Records</p>
        </div>
        <div class="kpi-icon" style="background-color:var(--accent-soft);color:var(--accent-text);border-color:var(--accent-soft-border);">EMP</div>
      </div>

      <div class="card kpi-card">
        <div>
          <p class="kpi-label">Inside Accommodation</p>
          <p id="kpi-accom" class="kpi-value" style="color:var(--success-text);">67</p>
          <p id="kpi-accom-sub" class="kpi-sub">100% Housed in Santa Ana</p>
        </div>
        <div class="kpi-icon" style="background-color:var(--success-soft);color:var(--success-text);border-color:var(--success-border);">ACC</div>
      </div>

      <div class="card kpi-card">
        <div>
          <p class="kpi-label">All Keys Issued (3 or 4)</p>
          <p id="kpi-keys" class="kpi-value" style="color:var(--info-text);">39</p>
          <p id="kpi-keys-sub" class="kpi-sub">39 (3-Key) • 0 (4-Key)</p>
        </div>
        <div class="kpi-icon" style="background-color:var(--info-soft);color:var(--info-text);border-color:var(--info-border);">KEY</div>
      </div>

      <div class="card kpi-card">
        <div>
          <p class="kpi-label">Pending Sign-Offs</p>
          <p id="kpi-pending" class="kpi-value" style="color:var(--warn-text);">13</p>
          <p class="kpi-sub">Awaiting Signed Acknowledgement</p>
        </div>
        <div class="kpi-icon" style="background-color:var(--warn-soft);color:var(--warn-text);border-color:var(--warn-border);">ACK</div>
      </div>
    </section>

    <!-- Charts -->
    <section aria-label="Workforce Analytics" class="charts-grid">
      <div class="card">
        <div class="section-head">
          <div>
            <h2 class="section-title">Headcount by Department</h2>
            <p class="section-sub">Click any department bar to filter the table</p>
          </div>
          <span class="pill-badge">7 Units</span>
        </div>
        <div id="chart-departments"></div>
      </div>

      <div class="card">
        <div class="section-head">
          <div>
            <h2 class="section-title">Accommodation by Property</h2>
            <p class="section-sub">Click any property bar to filter residents</p>
          </div>
          <span class="status-pill status-ok">Santa Ana Sites</span>
        </div>
        <div id="chart-properties"></div>

        <div class="gender-section">
          <div class="gender-top">
            <span>Workforce Gender Distribution</span>
            <div id="gender-legend" class="gender-legend"></div>
          </div>
          <div class="gender-track">
            <div id="gender-bar-female" style="width:65.7%;background-color:var(--gender-female);"></div>
            <div id="gender-bar-male" style="width:34.3%;background-color:var(--gender-male);"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- Filters -->
    <section aria-label="Search and Filters" class="card">
      <div class="filter-grid">
        <div class="filter-search">
          <label for="filter-search" class="field-label">Search</label>
          <input type="text" id="filter-search" class="input-control" placeholder="Search ID (K-0012), Name, Nickname, Position, Villa, Room..." />
        </div>
        <div>
          <label for="filter-dept" class="field-label">Department</label>
          <select id="filter-dept" class="select-control">
            <option value="ALL">All Departments</option>
          </select>
        </div>
        <div>
          <label for="filter-property" class="field-label">Property</label>
          <select id="filter-property" class="select-control">
            <option value="ALL">All Properties</option>
            <option value="Villa Zenitram Resort">Villa Zenitram Resort</option>
            <option value="Northeastern Suite">Northeastern Suite</option>
            <option value="3 Storey Bldg SamokSamok">3 Storey Bldg SamokSamok</option>
            <option value="Other">Other / Outside Accom</option>
          </select>
        </div>
        <div>
          <label for="filter-ack" class="field-label">Acknowledgement</label>
          <select id="filter-ack" class="select-control">
            <option value="ALL">All Sign-Off Status</option>
            <option value="COMPLETED">Completed / Signed</option>
            <option value="PENDING">Pending Sign-Off</option>
          </select>
        </div>
      </div>

      <div class="filter-footer">
        <div>
          Showing <strong id="showing-count" style="color:var(--text-primary);">67</strong> of <strong id="total-count-label" style="color:var(--text-primary);">67</strong> employees
          <span id="active-filter-badge" class="pill-badge hidden" style="margin-left:8px;">Filters active</span>
        </div>
        <button type="button" id="btn-clear-filters" class="link-btn">Clear all filters</button>
      </div>
    </section>

    <!-- Table -->
    <section aria-label="Employee Masterlist Table" class="card table-card">
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th data-sort="id">Employee ID <span class="sort-indicator">↕</span></th>
              <th data-sort="name">Full Name &amp; Nickname <span class="sort-indicator">↕</span></th>
              <th data-sort="dept">Department &amp; Position <span class="sort-indicator">↕</span></th>
              <th data-sort="property">Accommodation &amp; Unit <span class="sort-indicator">↕</span></th>
              <th data-sort="movedIn">Moved-In <span class="sort-indicator">↕</span></th>
              <th data-sort="items">Keys / Items <span class="sort-indicator">↕</span></th>
              <th data-sort="ack">Acknowledgement <span class="sort-indicator">↕</span></th>
              <th class="no-sort">Actions</th>
            </tr>
          </thead>
          <tbody id="masterlist-tbody"></tbody>
        </table>
      </div>

      <div id="empty-state" class="empty-box hidden">
        <h3>No matching employee records</h3>
        <p>Try adjusting your search keywords or clearing active filters.</p>
        <button type="button" id="btn-empty-reset" class="btn btn-primary btn-sm">Reset All Filters</button>
      </div>
    </section>
  </main>

  <!-- Slide-over Profile Editor -->
  <div id="profile-drawer-backdrop" class="backdrop hidden"></div>
  <aside id="profile-drawer" aria-label="Edit Employee Profile" class="drawer hidden">
    <div class="drawer-header">
      <div style="display:flex;align-items:center;gap:10px;">
        <span id="drawer-emp-id" class="emp-id-code">K-0001</span>
        <span style="font-size:12px;font-weight:600;opacity:0.85;">EDIT EMPLOYEE PROFILE</span>
      </div>
      <button type="button" id="btn-close-drawer" class="btn btn-secondary btn-sm" aria-label="Close drawer">✕</button>
    </div>

    <div class="drawer-body">
      <div class="preview-banner">
        <div id="drawer-avatar" class="avatar-circle" style="width:52px;height:52px;font-size:16px;background-color:var(--accent);">MD</div>
        <div style="min-width:0;flex:1;">
          <h2 id="drawer-fullname" style="margin:0;font-size:17px;color:var(--text-primary);">Mark Joseph Espina Dain</h2>
          <p id="drawer-nickname" style="margin:3px 0 6px;font-size:12px;color:var(--text-muted);">Nickname: Mj • Male</p>
          <div style="display:flex;flex-wrap:wrap;gap:6px;align-items:center;">
            <span id="drawer-dept-badge" class="pill-badge">Finance</span>
            <span id="drawer-pos-badge" style="font-size:12px;color:var(--text-muted);">Finance Analyst</span>
          </div>
        </div>
      </div>

      <div>
        <span class="group-label">Identity &amp; Employment (Record <span id="drawer-no">#1</span>)</span>
        <div class="field-group">
          <div class="row-3">
            <div>
              <label for="edit-id" class="field-label">Employee ID</label>
              <input type="text" id="edit-id" class="input-control" />
            </div>
            <div>
              <label for="edit-nickname" class="field-label">Nick Name</label>
              <input type="text" id="edit-nickname" class="input-control" />
            </div>
            <div>
              <label for="edit-gender" class="field-label">Gender</label>
              <select id="edit-gender" class="select-control">
                <option value="Female">Female</option>
                <option value="Male">Male</option>
              </select>
            </div>
          </div>

          <div class="row-3">
            <div>
              <label for="edit-firstname" class="field-label">First Name</label>
              <input type="text" id="edit-firstname" class="input-control" />
            </div>
            <div>
              <label for="edit-middlename" class="field-label">Middle Name</label>
              <input type="text" id="edit-middlename" class="input-control" />
            </div>
            <div>
              <label for="edit-lastname" class="field-label">Last Name</label>
              <input type="text" id="edit-lastname" class="input-control" />
            </div>
          </div>

          <div class="row-2">
            <div>
              <label for="edit-dept" class="field-label">Department</label>
              <select id="edit-dept" class="select-control">
                <option value="Surveillance">Surveillance</option>
                <option value="Finance">Finance</option>
                <option value="Audit">Audit</option>
                <option value="Treasury">Treasury</option>
                <option value="General Affairs">General Affairs</option>
                <option value="HR">HR</option>
                <option value="Unassigned">Unassigned</option>
              </select>
            </div>
            <div>
              <label for="edit-pos" class="field-label">Position</label>
              <input type="text" id="edit-pos" class="input-control" />
            </div>
          </div>
        </div>
      </div>

      <div>
        <span class="group-label">Accommodation &amp; Onboarding</span>
        <div class="field-group">
          <div class="row-2">
            <div>
              <label for="edit-accom-status" class="field-label">Accommodation Status</label>
              <select id="edit-accom-status" class="select-control">
                <option value="Inside Accom">Inside Accom</option>
                <option value="Outside Accom">Outside Accom</option>
              </select>
            </div>
            <div>
              <label for="edit-moved-in" class="field-label">Moved-In Date</label>
              <input type="date" id="edit-moved-in" class="input-control" />
            </div>
          </div>

          <div>
            <label for="edit-address" class="field-label">Accommodation Address</label>
            <textarea id="edit-address" rows="2" class="textarea-control"></textarea>
          </div>

          <div class="row-2">
            <div>
              <label for="edit-items" class="field-label">Items Received</label>
              <select id="edit-items" class="select-control">
                <option value="Received all 4 Keys">Received all 4 Keys</option>
                <option value="Received all 3 Keys">Received all 3 Keys</option>
                <option value="Main Gate Key">Main Gate Key</option>
                <option value="Room/ Villa Key">Room/ Villa Key</option>
                <option value="Cabinet Key">Cabinet Key</option>
                <option value="Others ( please specify to the remarks">Others ( please specify to the remarks</option>
                <option value="None/ Not Specified">None/ Not Specified</option>
              </select>
            </div>
            <div>
              <label for="edit-asset" class="field-label">Asset Received</label>
              <select id="edit-asset" class="select-control">
                <option value="None/ Not Specified">None/ Not Specified</option>
                <option value="Pocket wifi">Pocket wifi</option>
                <option value="Simcard">Simcard</option>
                <option value="Phone handset">Phone handset</option>
                <option value="Phone with postpaid simcard">Phone with postpaid simcard</option>
              </select>
            </div>
          </div>

          <div>
            <label for="edit-ack" class="field-label">Signed Onboarding Acknowledgement</label>
            <input type="text" id="edit-ack" class="input-control" />
          </div>

          <div>
            <label for="edit-notes" class="field-label">Remarks / Notes</label>
            <textarea id="edit-notes" rows="2" class="textarea-control" placeholder="Add remarks or key notes..."></textarea>
          </div>
        </div>
      </div>
    </div>

    <div class="drawer-footer">
      <button type="button" id="btn-delete-employee" class="btn btn-danger btn-sm">Delete</button>
      <div style="display:flex;gap:8px;">
        <button type="button" id="btn-drawer-cancel" class="btn btn-secondary btn-sm">Close</button>
        <button type="button" id="btn-drawer-save" class="btn btn-primary btn-sm">Save Changes</button>
      </div>
    </div>
  </aside>

  <!-- Add Employee Modal -->
  <div id="add-modal" class="modal-wrap hidden">
    <div class="modal-box">
      <div class="modal-header">
        <div>
          <h2 style="margin:0;font-size:17px;color:var(--text-primary);">Add New Employee Record</h2>
          <p style="margin:2px 0 0;font-size:12px;color:var(--text-muted);">Saved locally in your browser storage</p>
        </div>
        <button type="button" id="btn-close-add" class="btn btn-secondary btn-sm" aria-label="Close modal">✕</button>
      </div>

      <form id="add-employee-form" class="modal-body">
        <div class="row-3">
          <div>
            <label for="new-id" class="field-label">Employee ID *</label>
            <input type="text" id="new-id" required class="input-control" placeholder="K-0068" />
          </div>
          <div>
            <label for="new-nickname" class="field-label">Nick Name</label>
            <input type="text" id="new-nickname" class="input-control" placeholder="Nickname" />
          </div>
          <div>
            <label for="new-gender" class="field-label">Gender *</label>
            <select id="new-gender" class="select-control">
              <option value="Female">Female</option>
              <option value="Male">Male</option>
            </select>
          </div>
        </div>

        <div class="row-3">
          <div>
            <label for="new-firstname" class="field-label">First Name *</label>
            <input type="text" id="new-firstname" required class="input-control" placeholder="First name" />
          </div>
          <div>
            <label for="new-middlename" class="field-label">Middle Name</label>
            <input type="text" id="new-middlename" class="input-control" placeholder="Middle name" />
          </div>
          <div>
            <label for="new-lastname" class="field-label">Last Name *</label>
            <input type="text" id="new-lastname" required class="input-control" placeholder="Last name" />
          </div>
        </div>

        <div class="row-2">
          <div>
            <label for="new-dept" class="field-label">Department</label>
            <select id="new-dept" class="select-control">
              <option value="Surveillance">Surveillance</option>
              <option value="Finance">Finance</option>
              <option value="Audit">Audit</option>
              <option value="Treasury">Treasury</option>
              <option value="General Affairs">General Affairs</option>
              <option value="HR">HR</option>
              <option value="Unassigned">Unassigned</option>
            </select>
          </div>
          <div>
            <label for="new-pos" class="field-label">Position</label>
            <input type="text" id="new-pos" class="input-control" placeholder="Role / Position" />
          </div>
        </div>

        <div class="row-2">
          <div>
            <label for="new-accom-status" class="field-label">Accommodation Status</label>
            <select id="new-accom-status" class="select-control">
              <option value="Inside Accom">Inside Accom</option>
              <option value="Outside Accom">Outside Accom</option>
            </select>
          </div>
          <div>
            <label for="new-moved-in" class="field-label">Moved-In Date</label>
            <input type="date" id="new-moved-in" value="2026-12-01" class="input-control" />
          </div>
        </div>

        <div>
          <label for="new-address" class="field-label">Accommodation Address</label>
          <input type="text" id="new-address" class="input-control" placeholder="Room / Villa, Property, Santa Ana, Cagayan" />
        </div>

        <div class="row-3">
          <div>
            <label for="new-items" class="field-label">Keys / Items</label>
            <select id="new-items" class="select-control">
              <option value="Received all 4 Keys">Received all 4 Keys</option>
              <option value="Received all 3 Keys">Received all 3 Keys</option>
              <option value="Main Gate Key">Main Gate Key</option>
              <option value="Room/ Villa Key">Room/ Villa Key</option>
              <option value="Cabinet Key">Cabinet Key</option>
              <option value="Others ( please specify to the remarks">Others ( please specify to the remarks</option>
              <option value="None/ Not Specified">None/ Not Specified</option>
            </select>
          </div>
          <div>
            <label for="new-asset" class="field-label">Asset Issued</label>
            <select id="new-asset" class="select-control">
              <option value="None/ Not Specified">None/ Not Specified</option>
              <option value="Pocket wifi">Pocket wifi</option>
              <option value="Simcard">Simcard</option>
              <option value="Phone handset">Phone handset</option>
              <option value="Phone with postpaid simcard">Phone with postpaid simcard</option>
            </select>
          </div>
          <div>
            <label for="new-ack" class="field-label">Acknowledgement</label>
            <input type="text" id="new-ack" value="Pending" class="input-control" />
          </div>
        </div>

        <div>
          <label for="new-notes" class="field-label">Remarks / Notes</label>
          <input type="text" id="new-notes" class="input-control" placeholder="Optional remarks" />
        </div>

        <div class="modal-actions">
          <button type="button" id="btn-cancel-add" class="btn btn-secondary">Cancel</button>
          <button type="submit" class="btn btn-primary">Add to Masterlist</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    const INITIAL_EMPLOYEES = [{"no": 1, "id": "K-0001", "lastName": "Dain", "firstName": "Mark Joseph", "middleName": "Espina", "nickName": "Mj", "gender": "Male", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2006-08-11", "address": "Room 205 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 205-complete", "notes": ""}, {"no": 2, "id": "K-0002", "lastName": "Felicitas", "firstName": "Jeralyn", "middleName": "Pole", "nickName": "Jeralyn", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-08-09", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 3, "id": "K-0003", "lastName": "Flores", "firstName": "Melanie April", "middleName": "Alili", "nickName": "Melanie", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-08-09", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 4, "id": "K-0004", "lastName": "Jazul", "firstName": "Lyza Marie", "middleName": "Maldia", "nickName": "Lyza", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-08-09", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 5, "id": "K-0005", "lastName": "Tapalla", "firstName": "Jenny", "middleName": "Aguila", "nickName": "Jenny", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-16", "address": "Room 102 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 102_complete", "notes": ""}, {"no": 6, "id": "K-0006", "lastName": "Cual", "firstName": "Jessica", "middleName": "Mulinyawe", "nickName": "Jessica", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Room 101 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 101", "notes": ""}, {"no": 7, "id": "K-0007", "lastName": "De Los Reyes", "firstName": "Anafe", "middleName": "Espartero", "nickName": "Anafe", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 8, "id": "K-0008", "lastName": "Dumapal", "firstName": "Krizia Marie", "middleName": "San Gabriel", "nickName": "Krizia", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Room 101 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 101", "notes": ""}, {"no": 9, "id": "K-0009", "lastName": "Co", "firstName": "Marvin Anjello", "middleName": "Bondoc", "nickName": "Marco", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-08-31", "address": "Villa 3 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #3 _ Small House_ complete", "notes": ""}, {"no": 10, "id": "K-0010", "lastName": "Lleva", "firstName": "Regie May", "middleName": "Dela Torre", "nickName": "Regie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-08-31", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "Pocket wifi", "ack": "Pending", "notes": ""}, {"no": 11, "id": "K-0012", "lastName": "Ferrer", "firstName": "Rodel", "middleName": "Sambajon", "nickName": "Rodel", "gender": "Male", "dept": "General Affairs", "pos": "Admin Officer", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Villa 3 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #3 _ Small House_ complete", "notes": ""}, {"no": 12, "id": "K-0013", "lastName": "Abaygar", "firstName": "Aj Farah Lizley", "middleName": "Albacin", "nickName": "AJ", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-09-01", "address": "Room 103 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippine", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 103", "notes": ""}, {"no": 13, "id": "K-0014", "lastName": "Merza", "firstName": "Danica Joy", "middleName": "Laurente", "nickName": "Danica", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-09-01", "address": "Room 103 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippine", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 103", "notes": ""}, {"no": 14, "id": "K-0015", "lastName": "Vegiga", "firstName": "Macky Boy", "middleName": "Raguindin", "nickName": "Macky", "gender": "Male", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-09-02", "address": "Room 205 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 205-complete", "notes": ""}, {"no": 15, "id": "K-0016", "lastName": "Arendela", "firstName": "Rowena", "middleName": "Oranio", "nickName": "Rowena", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 16, "id": "K-0017", "lastName": "Bati", "firstName": "Diane Joyce", "middleName": "Tongohan", "nickName": "Diane Joyce", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 17, "id": "K-0018", "lastName": "Casila", "firstName": "Ge Lea", "middleName": "Ardaniel", "nickName": "Ge Lea", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 18, "id": "K-0019", "lastName": "Ceballos", "firstName": "Stella Marie", "middleName": "Casanova", "nickName": "Stella Marie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 19, "id": "K-0020", "lastName": "Gamboa", "firstName": "Crystal Joy", "middleName": "Lao", "nickName": "Crystal Joy", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 20, "id": "K-0021", "lastName": "Guillermo", "firstName": "Reah Abigail", "middleName": "Uy", "nickName": "Reah Abigail", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 21, "id": "K-0022", "lastName": "Miranda", "firstName": "Ayssel", "middleName": "Rebonquin", "nickName": "Ayssel", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 22, "id": "K-0023", "lastName": "Ponce", "firstName": "Quennie", "middleName": "Sanchez", "nickName": "Quennie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 23, "id": "K-0024", "lastName": "Samar", "firstName": "Raymart Jake", "middleName": "Barayoga", "nickName": "Raymart Jake", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Signed & Uploaded (Drive)", "notes": ""}, {"no": 24, "id": "K-0025", "lastName": "Silos", "firstName": "Mark Francis", "middleName": "Requerque", "nickName": "Mark Francis", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Signed & Uploaded (Drive)", "notes": ""}, {"no": 25, "id": "K-0026", "lastName": "Testa", "firstName": "Dwight", "middleName": "Testa", "nickName": "Dwight", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Signed & Uploaded (Drive)", "notes": ""}, {"no": 26, "id": "K-0043", "lastName": "Alvez", "firstName": "Dan Michael", "middleName": "Sayson", "nickName": "Dan Michael", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-24", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #1 _ Big House- complete", "notes": ""}, {"no": 27, "id": "K-0044", "lastName": "Cascano", "firstName": "Daisyrie", "middleName": "Cabahug", "nickName": "Daisyrie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-24", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 28, "id": "K-0045", "lastName": "Erna", "firstName": "Mary Grace", "middleName": "Saladas", "nickName": "Mary Grace", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-24", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 29, "id": "K-0046", "lastName": "Aborque", "firstName": "Aileen Joy", "middleName": "Castro", "nickName": "Aileen Joy", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-10-02", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 30, "id": "K-0040", "lastName": "Fomador", "firstName": "Era Mae", "middleName": "S.", "nickName": "Era", "gender": "Female", "dept": "Treasury", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 31, "id": "K-0041", "lastName": "Pinca", "firstName": "Anne Chhristine", "middleName": "", "nickName": "Anne", "gender": "Female", "dept": "Treasury", "pos": "Assistant Supervisor", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 206 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 206_complete", "notes": ""}, {"no": 32, "id": "K-0042", "lastName": "Victoria", "firstName": "Nerissa Grace", "middleName": "", "nickName": "Neri", "gender": "Female", "dept": "Treasury", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 33, "id": "K-0038", "lastName": "Altajeros", "firstName": "Judy Ann", "middleName": "", "nickName": "Judy", "gender": "Female", "dept": "Treasury", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 34, "id": "K-0039", "lastName": "Andales", "firstName": "Rose Ann", "middleName": "", "nickName": "Rose", "gender": "Female", "dept": "Treasury", "pos": "Assistant Team Leader", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 206 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 206_complete", "notes": ""}, {"no": 35, "id": "K-0056", "lastName": "Ugot", "firstName": "Arvin", "middleName": "Loraza", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 36, "id": "K-0057", "lastName": "Sebastian", "firstName": "Kevin", "middleName": "Tollo", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 37, "id": "K-0058", "lastName": "Duque", "firstName": "Robert Lee", "middleName": "Bayaca", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 38, "id": "K-0059", "lastName": "Solis", "firstName": "Mark James", "middleName": "Inovejas", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 39, "id": "K-0060", "lastName": "Pamittan", "firstName": "Earl Irvin", "middleName": "Simbanan", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 40, "id": "K-0055", "lastName": "Abuan", "firstName": "Rose Jane", "middleName": "Calimag", "nickName": "Rosie", "gender": "Female", "dept": "HR", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-02", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}, {"no": 41, "id": "K-0027", "lastName": "Carit", "firstName": "Hiede", "middleName": "Balitos", "nickName": "Hiede", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-22", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 42, "id": "K-0030", "lastName": "Rumbines", "firstName": "Michaela Angela", "middleName": "Orillana", "nickName": "Mics", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-19", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 43, "id": "K-0031", "lastName": "Silvestre", "firstName": "Danica Rose", "middleName": "", "nickName": "Danica", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Villa 1 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Small House", "notes": ""}, {"no": 44, "id": "K-0028", "lastName": "Fabroa", "firstName": "John Canlie", "middleName": "Antiquera", "nickName": "John", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Big House- complete", "notes": ""}, {"no": 45, "id": "K-0029", "lastName": "Lapuz", "firstName": "Demy Freedom", "middleName": "Mabuti", "nickName": "Demy", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Big House- complete", "notes": ""}, {"no": 46, "id": "K-0036", "lastName": "Sison", "firstName": "Jinnie", "middleName": "", "nickName": "Jinnie", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "Villa 2 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 47, "id": "K-0035", "lastName": "Pardinas", "firstName": "Dhiane", "middleName": "Balisbis", "nickName": "Dora", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-31", "address": "Villa 1 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Small House", "notes": ""}, {"no": 48, "id": "K-0037", "lastName": "Villamor", "firstName": "Nullana", "middleName": "Salino", "nickName": "Nullana", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-31", "address": "Villa 2 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 49, "id": "K-0034", "lastName": "Gallardo", "firstName": "Billy Joe", "middleName": "Malbas", "nickName": "BJ", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 50, "id": "K-0032", "lastName": "Alonzo", "firstName": "Rafael", "middleName": "Baltar", "nickName": "Rafael", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 51, "id": "K-0033", "lastName": "Frias", "firstName": "Jomar", "middleName": "Valencia", "nickName": "Jomar", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 52, "id": "", "lastName": "Busa", "firstName": "Arjie", "middleName": "Nival", "nickName": "Arjie", "gender": "Male", "dept": "Surveillance", "pos": "Supervisor", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 53, "id": "", "lastName": "Baylon", "firstName": "Arnaldo", "middleName": "", "nickName": "Arnaldo", "gender": "Male", "dept": "Surveillance", "pos": "Assistant Team Leader", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 54, "id": "", "lastName": "Realino", "firstName": "Garry", "middleName": "", "nickName": "Garry", "gender": "Male", "dept": "Surveillance", "pos": "Senior Staff", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 55, "id": "", "lastName": "Bautista", "firstName": "Odracir", "middleName": "", "nickName": "Odracir", "gender": "Male", "dept": "Surveillance", "pos": "Assistant Team Leader", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 56, "id": "K-0062", "lastName": "Castamero", "firstName": "Yvette Joyce", "middleName": "Gonzalez", "nickName": "Yvette", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-10", "address": "Room 207 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 57, "id": "K-0063", "lastName": "Duenas", "firstName": "Vince Ann", "middleName": "Posada", "nickName": "Vince", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-10", "address": "Room 207 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 58, "id": "K-0064", "lastName": "Obligar", "firstName": "Sheryl", "middleName": "Rico", "nickName": "Apple", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-10", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 59, "id": "K-0061", "lastName": "Pangan", "firstName": "Stefanie", "middleName": "", "nickName": "Stef", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-16", "address": "Room 102 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 102_complete", "notes": ""}, {"no": 60, "id": "K-0065", "lastName": "Naui", "firstName": "Johny Jr", "middleName": "Canaya", "nickName": "John", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-17", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 61, "id": "K-0052", "lastName": "Espiel", "firstName": "Milanelle", "middleName": "Millar", "nickName": "Nelle", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-29", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 62, "id": "K-0053", "lastName": "Reyes", "firstName": "Kayliwind", "middleName": "Juaneza", "nickName": "Kylie", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-28", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}, {"no": 63, "id": "K-0047", "lastName": "Baello", "firstName": "Catherine Grace", "middleName": "", "nickName": "Grace", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-02", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}, {"no": 64, "id": "K-0050", "lastName": "Sy", "firstName": "Regine", "middleName": "Adulta", "nickName": "Regine", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-07", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 65, "id": "K-0048", "lastName": "Dawal", "firstName": "Janiza", "middleName": "Gatchalian", "nickName": "Janiza", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-02", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 66, "id": "K-0049", "lastName": "Dela Cruz", "firstName": "Camille", "middleName": "Fermin", "nickName": "Camille", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-07", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 67, "id": "K-0051", "lastName": "Salazar", "firstName": "Lory Joy", "middleName": "Calvo", "nickName": "Lory", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-22", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}];

    const STORAGE_KEY = 'kui4_offline_employees_v1';
    const THEME_KEY = 'kui4_offline_theme_v1';

    let employees = [];
    let filteredEmployees = [];
    let sortField = 'no';
    let sortAsc = true;
    let activeEditNo = null;
    let confirmCallback = null;

    const DEPT_BAR_VARS = {
      'Surveillance': 'var(--bar-dept-1)',
      'Finance': 'var(--bar-dept-2)',
      'Audit': 'var(--bar-dept-3)',
      'Treasury': 'var(--bar-dept-4)',
      'General Affairs': 'var(--bar-dept-5)',
      'HR': 'var(--bar-dept-6)',
      'Unassigned': 'var(--bar-dept-7)'
    };

    const PROPERTY_BAR_VARS = {
      'Villa Zenitram Resort': 'var(--bar-prop-1)',
      'Northeastern Suite': 'var(--bar-prop-2)',
      '3 Storey Bldg SamokSamok': 'var(--bar-prop-3)',
      'Other': 'var(--bar-prop-4)'
    };

    function applyTheme(themeName) {
      const allowed = ['corporate-navy', 'boardroom-charcoal', 'sage-stone'];
      const chosen = allowed.includes(themeName) ? themeName : 'corporate-navy';
      document.documentElement.setAttribute('data-theme', chosen);
      document.getElementById('theme-switcher').value = chosen;
      try { localStorage.setItem(THEME_KEY, chosen); } catch (e) {}
    }

    function loadTheme() {
      try { return localStorage.getItem(THEME_KEY) || 'corporate-navy'; } catch (e) { return 'corporate-navy'; }
    }

    function loadEmployees() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length > 0) {
            setSaveStatus('Saved to Browser (Restored)', 'saved');
            return parsed;
          }
        }
      } catch (e) {}
      setSaveStatus('Saved to Browser (Initialized)', 'saved');
      return INITIAL_EMPLOYEES.map(item => ({ ...item, notes: item.notes || '' }));
    }

    function setSaveStatus(label, mode = 'saved') {
      const badge = document.getElementById('save-status-badge');
      if (!badge) return;
      badge.textContent = label;
      if (mode === 'warn') {
        badge.style.backgroundColor = 'var(--warn-soft)';
        badge.style.color = 'var(--warn-text)';
        badge.style.borderColor = 'var(--warn-border)';
      } else {
        badge.style.backgroundColor = 'var(--accent-soft)';
        badge.style.color = 'var(--accent-text)';
        badge.style.borderColor = 'var(--accent-soft-border)';
      }
    }

    let linkedFileHandle = null;
    let linkedFileName = '';

    function buildCSVString(rows) {
      const headers = [
        'No.', 'Employee ID', 'Last Name', 'First Name', 'Middle Name', 'Nick Name',
        'Gender', 'Department', 'Position', 'Accommodation Status', 'Moved-In Date',
        'Accommodation Address', 'Items Received during Onboarding', 'Asset Received',
        'Signed Onboarding Acknowledgement', 'Notes'
      ];
      const esc = (v) => {
        const s = String(v ?? '');
        return (s.includes(',') || s.includes('"') || s.includes('\n')) ? `"${s.replace(/"/g, '""')}"` : s;
      };
      const lines = rows.map(e => [
        e.no, e.id, e.lastName, e.firstName, e.middleName, e.nickName,
        e.gender, e.dept, e.pos, e.accomStatus, e.movedIn,
        e.address, e.items, e.asset, e.ack, e.notes || ''
      ].map(esc).join(','));
      return '\uFEFF' + [headers.join(','), ...lines].join('\n');
    }

    async function linkLocalFile() {
      if (!window.showSaveFilePicker) {
        showToast('Direct file overwrite needs Chrome/Edge; use Export CSV / Save Backup.');
        return;
      }
      try {
        const handle = await window.showSaveFilePicker({
          suggestedName: `KUI_4_Employee_Masterlist_${new Date().toISOString().slice(0, 10)}.csv`,
          types: [
            { description: 'CSV Spreadsheet', accept: { 'text/csv': ['.csv'] } },
            { description: 'JSON Backup', accept: { 'application/json': ['.json'] } }
          ]
        });
        linkedFileHandle = handle;
        linkedFileName = handle.name;
        const wroteOk = await syncLinkedFile();
        if (wroteOk) {
          showToast(`Linked & synced to ${linkedFileName}`);
        }
      } catch (err) {
        if (err && err.name !== 'AbortError') {
          showToast('Could not link file');
        }
      }
    }

    async function syncLinkedFile() {
      if (!linkedFileHandle) return false;
      try {
        const isJson = linkedFileName.toLowerCase().endsWith('.json');
        const content = isJson
          ? JSON.stringify({ exportedAt: new Date().toISOString(), recordCount: employees.length, employees }, null, 2)
          : buildCSVString(employees);
        const writable = await linkedFileHandle.createWritable();
        await writable.write(content);
        await writable.close();
        const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
        setSaveStatus(`Saved to File (${linkedFileName}) • ${nowTime}`, 'saved');
        return true;
      } catch (err) {
        setSaveStatus('File Sync Needs Permission — Saved to Browser', 'warn');
        return false;
      }
    }

    function saveEmployees(statusLabel) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(employees));
        const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
        setSaveStatus(statusLabel || `Saved to Browser (${nowTime})`, 'saved');
        if (linkedFileHandle) {
          syncLinkedFile();
        }
      } catch (e) {
        setSaveStatus('Browser Storage Full / Blocked', 'warn');
      }
    }

    function exportBackupJSON() {
      const payload = {
        exportedAt: new Date().toISOString(),
        recordCount: employees.length,
        employees
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `KUI_4_Employee_Masterlist_Backup_${new Date().toISOString().slice(0, 10)}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast(`Saved JSON backup (${employees.length} records)`);
    }

    function escapeHTML(str) {
      return String(str ?? '').replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    function getFullName(emp) {
      return [emp.firstName, emp.middleName, emp.lastName].filter(Boolean).join(' ');
    }

    function getInitials(emp) {
      const f = (emp.firstName || '').trim()[0] || '';
      const l = (emp.lastName || '').trim()[0] || '';
      return (f + l).toUpperCase() || 'EM';
    }

    function isAckPending(ack) {
      const v = (ack || '').trim().toLowerCase();
      return !v || v === 'pending';
    }

    function hasCompleteKeys(items) {
      return items === 'Received all 3 Keys' || items === 'Received all 4 Keys';
    }

    function parsePropertyInfo(address) {
      const addr = address || '';
      if (addr.includes('Villa Zenitram Resort')) {
        const m = addr.match(/^(Villa\s*\d+\s*\([^)]+\))/i);
        return { property: 'Villa Zenitram Resort', unit: m ? m[1] : 'Villa Unit' };
      }
      if (addr.includes('Northeastern Suite')) {
        const m = addr.match(/^(Room\s*\d+)/i);
        return { property: 'Northeastern Suite', unit: m ? m[1] : 'Suite Room' };
      }
      if (addr.includes('SamokSamok') || addr.includes('3 Storey Bldg')) {
        const m = addr.match(/^\(([^)]+)\)/);
        return { property: '3 Storey Bldg SamokSamok', unit: m ? m[1] : 'Floor / Room' };
      }
      return { property: 'Other', unit: addr ? addr.slice(0, 28) + (addr.length > 28 ? '...' : '') : 'Not Specified' };
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      document.getElementById('toast-message').textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => el.classList.add('hidden'), 2600);
    }

    function openConfirm(title, message, cb) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      confirmCallback = cb;
      document.getElementById('confirm-modal').classList.remove('hidden');
    }

    function closeConfirm() {
      document.getElementById('confirm-modal').classList.add('hidden');
      confirmCallback = null;
    }

    function populateDepartmentDropdown() {
      const select = document.getElementById('filter-dept');
      const current = select.value;
      const baseDepts = ['Surveillance', 'Finance', 'Audit', 'Treasury', 'General Affairs', 'HR', 'Unassigned'];
      employees.forEach(e => {
        if (e.dept && !baseDepts.includes(e.dept)) baseDepts.push(e.dept);
      });
      select.innerHTML = '<option value="ALL">All Departments</option>' +
        baseDepts.map(d => `<option value="${escapeHTML(d)}">${escapeHTML(d)}</option>`).join('');
      if ([...select.options].some(o => o.value === current)) select.value = current;
    }

    function renderAnalytics() {
      const total = employees.length;
      const insideAccom = employees.filter(e => e.accomStatus === 'Inside Accom').length;
      const allKeys = employees.filter(e => hasCompleteKeys(e.items)).length;
      const fourKeys = employees.filter(e => e.items === 'Received all 4 Keys').length;
      const threeKeys = employees.filter(e => e.items === 'Received all 3 Keys').length;
      const pendingAck = employees.filter(e => isAckPending(e.ack)).length;

      document.getElementById('kpi-total').textContent = total;
      document.getElementById('kpi-accom').textContent = insideAccom;
      const pctAccom = total > 0 ? Math.round((insideAccom / total) * 100) : 0;
      document.getElementById('kpi-accom-sub').textContent = `${pctAccom}% Housed in Santa Ana`;
      document.getElementById('kpi-keys').textContent = allKeys;
      document.getElementById('kpi-keys-sub').textContent = `${threeKeys} (3-Key) • ${fourKeys} (4-Key)`;
      document.getElementById('kpi-pending').textContent = pendingAck;

      const deptCounts = { Surveillance: 0, Finance: 0, Audit: 0, Treasury: 0, 'General Affairs': 0, HR: 0, Unassigned: 0 };
      employees.forEach(e => {
        const d = e.dept || 'Unassigned';
        deptCounts[d] = (deptCounts[d] || 0) + 1;
      });

      const activeDept = document.getElementById('filter-dept').value;
      const deptContainer = document.getElementById('chart-departments');
      deptContainer.innerHTML = Object.entries(deptCounts)
        .sort((a, b) => b[1] - a[1])
        .map(([dept, count]) => {
          const pct = total > 0 ? ((count / total) * 100).toFixed(1) : 0;
          const isSel = activeDept === dept;
          return `
            <button type="button" data-dept-bar="${escapeHTML(dept)}" class="bar-btn ${isSel ? 'selected' : ''}">
              <div class="bar-meta">
                <strong>${escapeHTML(dept)} ${isSel ? '(Filtered)' : ''}</strong>
                <span><strong>${count}</strong> (${pct}%)</span>
              </div>
              <div class="bar-track">
                <div class="bar-fill" style="width:${pct}%;background-color:${DEPT_BAR_VARS[dept] || 'var(--accent)'};"></div>
              </div>
            </button>
          `;
        }).join('');

      deptContainer.querySelectorAll('[data-dept-bar]').forEach(btn => {
        btn.addEventListener('click', () => {
          const d = btn.getAttribute('data-dept-bar');
          const sel = document.getElementById('filter-dept');
          sel.value = sel.value === d ? 'ALL' : d;
          applyFiltersAndRender();
        });
      });

      const propCounts = {
        'Villa Zenitram Resort': 0,
        'Northeastern Suite': 0,
        '3 Storey Bldg SamokSamok': 0,
        'Other': 0
      };
      employees.forEach(e => {
        const info = parsePropertyInfo(e.address);
        propCounts[info.property] = (propCounts[info.property] || 0) + 1;
      });

      const activeProp = document.getElementById('filter-property').value;
      const propContainer = document.getElementById('chart-properties');
      propContainer.innerHTML = Object.entries(propCounts)
        .filter(([prop, count]) => prop !== 'Other' || count > 0)
        .sort((a, b) => b[1] - a[1])
        .map(([prop, count]) => {
          const pct = total > 0 ? ((count / total) * 100).toFixed(1) : 0;
          const isSel = activeProp === prop;
          return `
            <button type="button" data-prop-bar="${escapeHTML(prop)}" class="bar-btn ${isSel ? 'selected' : ''}">
              <div class="bar-meta">
                <strong>${escapeHTML(prop)} ${isSel ? '(Filtered)' : ''}</strong>
                <span><strong>${count}</strong> (${pct}%)</span>
              </div>
              <div class="bar-track">
                <div class="bar-fill" style="width:${pct}%;background-color:${PROPERTY_BAR_VARS[prop] || 'var(--accent)'};"></div>
              </div>
            </button>
          `;
        }).join('');

      propContainer.querySelectorAll('[data-prop-bar]').forEach(btn => {
        btn.addEventListener('click', () => {
          const p = btn.getAttribute('data-prop-bar');
          const sel = document.getElementById('filter-property');
          sel.value = sel.value === p ? 'ALL' : p;
          applyFiltersAndRender();
        });
      });

      const fCount = employees.filter(e => (e.gender || '').toLowerCase() === 'female').length;
      const mCount = employees.filter(e => (e.gender || '').toLowerCase() === 'male').length;
      const fPct = total > 0 ? ((fCount / total) * 100).toFixed(1) : 0;
      const mPct = total > 0 ? ((mCount / total) * 100).toFixed(1) : 0;

      document.getElementById('gender-legend').innerHTML = `
        <span style="color:var(--gender-female);">Female: ${fCount} (${fPct}%)</span>
        <span style="color:var(--gender-male);">Male: ${mCount} (${mPct}%)</span>
      `;
      document.getElementById('gender-bar-female').style.width = `${fPct}%`;
      document.getElementById('gender-bar-male').style.width = `${mPct}%`;
    }

    function applyFiltersAndRender() {
      const q = document.getElementById('filter-search').value.trim().toLowerCase();
      const dept = document.getElementById('filter-dept').value;
      const prop = document.getElementById('filter-property').value;
      const ack = document.getElementById('filter-ack').value;

      const anyFilter = q !== '' || dept !== 'ALL' || prop !== 'ALL' || ack !== 'ALL';
      document.getElementById('active-filter-badge').classList.toggle('hidden', !anyFilter);

      filteredEmployees = employees.filter(emp => {
        if (dept !== 'ALL' && emp.dept !== dept) return false;
        if (prop !== 'ALL' && parsePropertyInfo(emp.address).property !== prop) return false;
        if (ack === 'PENDING' && !isAckPending(emp.ack)) return false;
        if (ack === 'COMPLETED' && isAckPending(emp.ack)) return false;
        if (q) {
          const text = [
            emp.id, emp.firstName, emp.middleName, emp.lastName,
            emp.nickName, emp.dept, emp.pos, emp.address, emp.items, emp.ack, emp.notes
          ].join(' ').toLowerCase();
          if (!text.includes(q)) return false;
        }
        return true;
      });

      filteredEmployees.sort((a, b) => {
        let va, vb;
        switch (sortField) {
          case 'id': va = a.id || 'ZZZ'; vb = b.id || 'ZZZ'; break;
          case 'name': va = `${a.lastName} ${a.firstName}`.toLowerCase(); vb = `${b.lastName} ${b.firstName}`.toLowerCase(); break;
          case 'dept': va = `${a.dept} ${a.pos}`.toLowerCase(); vb = `${b.dept} ${b.pos}`.toLowerCase(); break;
          case 'property': va = (a.address || '').toLowerCase(); vb = (b.address || '').toLowerCase(); break;
          case 'movedIn': va = a.movedIn || ''; vb = b.movedIn || ''; break;
          case 'items': va = (a.items || '').toLowerCase(); vb = (b.items || '').toLowerCase(); break;
          case 'ack': va = isAckPending(a.ack) ? '1' : '0' + (a.ack || '').toLowerCase(); vb = isAckPending(b.ack) ? '1' : '0' + (b.ack || '').toLowerCase(); break;
          default: va = a.no; vb = b.no;
        }
        if (va < vb) return sortAsc ? -1 : 1;
        if (va > vb) return sortAsc ? 1 : -1;
        return 0;
      });

      document.getElementById('showing-count').textContent = filteredEmployees.length;
      document.getElementById('total-count-label').textContent = employees.length;

      renderTable();
      renderAnalytics();
    }

    function renderTable() {
      const tbody = document.getElementById('masterlist-tbody');
      const empty = document.getElementById('empty-state');

      if (filteredEmployees.length === 0) {
        tbody.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }
      empty.classList.add('hidden');

      tbody.innerHTML = filteredEmployees.map(emp => {
        const fullName = getFullName(emp);
        const propInfo = parsePropertyInfo(emp.address);
        const pending = isAckPending(emp.ack);
        const is4 = emp.items === 'Received all 4 Keys';
        const is3 = emp.items === 'Received all 3 Keys';
        const avatarBg = emp.gender === 'Female' ? 'var(--gender-female)' : 'var(--gender-male)';

        return `
          <tr data-emp-no="${emp.no}">
            <td>
              ${emp.id
                ? `<span class="emp-id-code">${escapeHTML(emp.id)}</span>`
                : `<span class="status-pill status-warn">ID Pending</span>`}
            </td>
            <td>
              <div class="emp-cell">
                <div class="avatar-circle" style="background-color:${avatarBg};">${escapeHTML(getInitials(emp))}</div>
                <div>
                  <div class="emp-name">${escapeHTML(fullName)}</div>
                  <div class="emp-sub">${emp.nickName ? `Nickname: <strong>${escapeHTML(emp.nickName)}</strong> • ` : ''}${escapeHTML(emp.gender)}</div>
                </div>
              </div>
            </td>
            <td>
              <span class="pill-badge">${escapeHTML(emp.dept)}</span>
              <div class="emp-sub" style="margin-top:4px;">${escapeHTML(emp.pos)}</div>
            </td>
            <td>
              <div class="emp-name">${escapeHTML(propInfo.property)}</div>
              <div class="emp-sub">${escapeHTML(propInfo.unit)}</div>
            </td>
            <td style="white-space:nowrap;font-size:12px;color:var(--text-muted);">${escapeHTML(emp.movedIn || '—')}</td>
            <td style="white-space:nowrap;">
              ${is4
                ? `<span class="status-pill status-ok">All 4 Keys</span>`
                : is3
                  ? `<span class="status-pill status-info">All 3 Keys</span>`
                  : `<span style="font-size:12px;color:var(--text-muted);">${escapeHTML(emp.items)}</span>`}
            </td>
            <td style="white-space:nowrap;">
              ${pending
                ? `<span class="status-pill status-warn">Pending</span>`
                : `<span class="status-pill status-ok" title="${escapeHTML(emp.ack)}">${escapeHTML(emp.ack)}</span>`}
            </td>
            <td style="text-align:right;white-space:nowrap;">
              <button type="button" data-edit-no="${emp.no}" class="btn btn-secondary btn-sm">Edit</button>
            </td>
          </tr>
        `;
      }).join('');

      tbody.querySelectorAll('tr[data-emp-no]').forEach(tr => {
        tr.addEventListener('click', (e) => {
          if (e.target.closest('button[data-edit-no]')) return;
          openDrawer(Number(tr.getAttribute('data-emp-no')));
        });
      });

      tbody.querySelectorAll('button[data-edit-no]').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          openDrawer(Number(btn.getAttribute('data-edit-no')));
        });
      });
    }

    function openDrawer(empNo) {
      const emp = employees.find(e => e.no === empNo);
      if (!emp) return;
      activeEditNo = empNo;

      document.getElementById('drawer-emp-id').textContent = emp.id || 'NO ID';
      document.getElementById('drawer-avatar').textContent = getInitials(emp);
      document.getElementById('drawer-avatar').style.backgroundColor = emp.gender === 'Female' ? 'var(--gender-female)' : 'var(--gender-male)';
      document.getElementById('drawer-fullname').textContent = getFullName(emp) || 'Unnamed';
      document.getElementById('drawer-nickname').textContent = `Nickname: ${emp.nickName || 'None'} • ${emp.gender}`;
      document.getElementById('drawer-dept-badge').textContent = emp.dept;
      document.getElementById('drawer-pos-badge').textContent = emp.pos;
      document.getElementById('drawer-no').textContent = `#${emp.no}`;

      document.getElementById('edit-id').value = emp.id || '';
      document.getElementById('edit-nickname').value = emp.nickName || '';
      document.getElementById('edit-gender').value = emp.gender || 'Female';
      document.getElementById('edit-firstname').value = emp.firstName || '';
      document.getElementById('edit-middlename').value = emp.middleName || '';
      document.getElementById('edit-lastname').value = emp.lastName || '';
      document.getElementById('edit-dept').value = emp.dept || 'Unassigned';
      document.getElementById('edit-pos').value = emp.pos || '';
      document.getElementById('edit-accom-status').value = emp.accomStatus || 'Inside Accom';
      document.getElementById('edit-moved-in').value = emp.movedIn || '';
      document.getElementById('edit-address').value = emp.address || '';
      document.getElementById('edit-items').value = emp.items || 'None/ Not Specified';
      document.getElementById('edit-asset').value = emp.asset || 'None/ Not Specified';
      document.getElementById('edit-ack').value = emp.ack || 'Pending';
      document.getElementById('edit-notes').value = emp.notes || '';

      document.getElementById('profile-drawer-backdrop').classList.remove('hidden');
      document.getElementById('profile-drawer').classList.remove('hidden');
    }

    function closeDrawer() {
      document.getElementById('profile-drawer-backdrop').classList.add('hidden');
      document.getElementById('profile-drawer').classList.add('hidden');
      activeEditNo = null;
    }

    function saveDrawer() {
      if (activeEditNo === null) return;
      const idx = employees.findIndex(e => e.no === activeEditNo);
      if (idx === -1) return;

      employees[idx] = {
        ...employees[idx],
        id: document.getElementById('edit-id').value.trim(),
        nickName: document.getElementById('edit-nickname').value.trim(),
        gender: document.getElementById('edit-gender').value,
        firstName: document.getElementById('edit-firstname').value.trim(),
        middleName: document.getElementById('edit-middlename').value.trim(),
        lastName: document.getElementById('edit-lastname').value.trim(),
        dept: document.getElementById('edit-dept').value,
        pos: document.getElementById('edit-pos').value.trim() || 'Not Specified',
        accomStatus: document.getElementById('edit-accom-status').value,
        movedIn: document.getElementById('edit-moved-in').value,
        address: document.getElementById('edit-address').value.trim(),
        items: document.getElementById('edit-items').value,
        asset: document.getElementById('edit-asset').value,
        ack: document.getElementById('edit-ack').value.trim() || 'Pending',
        notes: document.getElementById('edit-notes').value.trim()
      };

      saveEmployees();
      populateDepartmentDropdown();
      applyFiltersAndRender();
      closeDrawer();
      showToast('Saved changes locally');
    }

    function deleteEmployee() {
      if (activeEditNo === null) return;
      const emp = employees.find(e => e.no === activeEditNo);
      if (!emp) return;
      openConfirm('Delete Record', `Remove ${getFullName(emp) || emp.id}?`, () => {
        employees = employees.filter(e => e.no !== activeEditNo);
        saveEmployees();
        populateDepartmentDropdown();
        applyFiltersAndRender();
        closeDrawer();
        showToast('Record deleted');
      });
    }

    function openAddModal() {
      const maxNum = employees.reduce((m, e) => {
        const match = (e.id || '').match(/K-(\d+)/i);
        return match ? Math.max(m, parseInt(match[1], 10)) : m;
      }, 65);
      document.getElementById('new-id').value = `K-${String(maxNum + 1).padStart(4, '0')}`;
      document.getElementById('add-modal').classList.remove('hidden');
    }

    function closeAddModal() {
      document.getElementById('add-modal').classList.add('hidden');
      document.getElementById('add-employee-form').reset();
    }

    function handleAdd(e) {
      e.preventDefault();
      const nextNo = employees.reduce((m, item) => Math.max(m, Number(item.no) || 0), 0) + 1;
      const newEmp = {
        no: nextNo,
        id: document.getElementById('new-id').value.trim(),
        firstName: document.getElementById('new-firstname').value.trim(),
        middleName: document.getElementById('new-middlename').value.trim(),
        lastName: document.getElementById('new-lastname').value.trim(),
        nickName: document.getElementById('new-nickname').value.trim(),
        gender: document.getElementById('new-gender').value,
        dept: document.getElementById('new-dept').value,
        pos: document.getElementById('new-pos').value.trim() || 'Not Specified',
        accomStatus: document.getElementById('new-accom-status').value,
        movedIn: document.getElementById('new-moved-in').value,
        address: document.getElementById('new-address').value.trim() || 'Santa Ana, 3514 Cagayan',
        items: document.getElementById('new-items').value,
        asset: document.getElementById('new-asset').value,
        ack: document.getElementById('new-ack').value.trim() || 'Pending',
        notes: document.getElementById('new-notes').value.trim()
      };
      employees.unshift(newEmp);
      saveEmployees();
      populateDepartmentDropdown();
      applyFiltersAndRender();
      closeAddModal();
      showToast(`Added ${getFullName(newEmp)}`);
    }

    function parseCSVLine(line) {
      const result = [];
      let cur = '';
      let inQuotes = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (inQuotes) {
          if (ch === '"' && line[i + 1] === '"') {
            cur += '"';
            i++;
          } else if (ch === '"') {
            inQuotes = false;
          } else {
            cur += ch;
          }
        } else {
          if (ch === '"') inQuotes = true;
          else if (ch === ',') { result.push(cur); cur = ''; }
          else cur += ch;
        }
      }
      result.push(cur);
      return result;
    }

    function handleImport(e) {
      const file = e.target.files && e.target.files[0];
      e.target.value = '';
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        const text = String(ev.target.result || '');
        try {
          if (file.name.toLowerCase().endsWith('.json')) {
            const arr = JSON.parse(text);
            if (Array.isArray(arr) && arr.length > 0) {
              employees = arr.map((r, i) => ({ ...r, no: Number(r.no) || i + 1, notes: r.notes || '' }));
              saveEmployees();
              populateDepartmentDropdown();
              clearFilters();
              showToast(`Imported ${employees.length} records from JSON`);
            }
            return;
          }
          const lines = text.split(/\r?\n/).filter(l => l.trim() !== '');
          if (lines.length < 2) return;
          const headers = parseCSVLine(lines[0]).map(h => h.trim().toLowerCase());
          const colIdx = (...names) => {
            for (const n of names) {
              const idx = headers.findIndex(h => h.includes(n));
              if (idx !== -1) return idx;
            }
            return -1;
          };
          const idxNo = colIdx('no.');
          const idxId = colIdx('employee id', 'id');
          const idxLast = colIdx('last name', 'lastname');
          const idxFirst = colIdx('first name', 'firstname');
          const idxMid = colIdx('middle name', 'middlename');
          const idxNick = colIdx('nick name', 'nickname');
          const idxGender = colIdx('gender');
          const idxDept = colIdx('department', 'dept');
          const idxPos = colIdx('position', 'pos');
          const idxAccom = colIdx('accommodation status');
          const idxMoved = colIdx('moved-in', 'movedin');
          const idxAddr = colIdx('accommodation address', 'address');
          const idxItems = colIdx('items received', 'items');
          const idxAsset = colIdx('asset received', 'asset');
          const idxAck = colIdx('acknowledgement', 'ack');
          const idxNotes = colIdx('notes', 'remarks');

          const rows = [];
          for (let i = 1; i < lines.length; i++) {
            const cols = parseCSVLine(lines[i]);
            const idVal = idxId >= 0 ? (cols[idxId] || '').trim() : '';
            const lastVal = idxLast >= 0 ? (cols[idxLast] || '').trim() : '';
            const firstVal = idxFirst >= 0 ? (cols[idxFirst] || '').trim() : '';
            if (!idVal && !lastVal && !firstVal) continue;
            rows.push({
              no: idxNo >= 0 && parseInt(cols[idxNo], 10) ? parseInt(cols[idxNo], 10) : i,
              id: idVal,
              lastName: lastVal,
              firstName: firstVal,
              middleName: idxMid >= 0 ? (cols[idxMid] || '').trim() : '',
              nickName: idxNick >= 0 ? (cols[idxNick] || '').trim() : '',
              gender: idxGender >= 0 ? (cols[idxGender] || 'Female').trim() : 'Female',
              dept: idxDept >= 0 ? (cols[idxDept] || 'Unassigned').trim() : 'Unassigned',
              pos: idxPos >= 0 ? (cols[idxPos] || 'Not Specified').trim() : 'Not Specified',
              accomStatus: idxAccom >= 0 ? (cols[idxAccom] || 'Inside Accom').trim() : 'Inside Accom',
              movedIn: idxMoved >= 0 ? (cols[idxMoved] || '').trim().slice(0, 10) : '',
              address: idxAddr >= 0 ? (cols[idxAddr] || '').trim() : '',
              items: idxItems >= 0 ? (cols[idxItems] || 'None/ Not Specified').trim() : 'None/ Not Specified',
              asset: idxAsset >= 0 ? (cols[idxAsset] || 'None/ Not Specified').trim() : 'None/ Not Specified',
              ack: idxAck >= 0 ? (cols[idxAck] || 'Pending').trim() : 'Pending',
              notes: idxNotes >= 0 ? (cols[idxNotes] || '').trim() : ''
            });
          }
          if (rows.length > 0) {
            employees = rows;
            saveEmployees();
            populateDepartmentDropdown();
            clearFilters();
            showToast(`Imported ${rows.length} records from CSV`);
          }
        } catch (err) {
          showToast('Could not read file');
        }
      };
      reader.readAsText(file);
    }

    function exportCSV() {
      const blob = new Blob([buildCSVString(filteredEmployees)], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `KUI_4_Employee_Masterlist_${new Date().toISOString().slice(0, 10)}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast(`Exported ${filteredEmployees.length} records`);
    }

    function clearFilters() {
      document.getElementById('filter-search').value = '';
      document.getElementById('filter-dept').value = 'ALL';
      document.getElementById('filter-property').value = 'ALL';
      document.getElementById('filter-ack').value = 'ALL';
      applyFiltersAndRender();
    }

    document.addEventListener('DOMContentLoaded', () => {
      applyTheme(loadTheme());
      employees = loadEmployees();
      populateDepartmentDropdown();
      applyFiltersAndRender();

      document.getElementById('theme-switcher').addEventListener('change', e => applyTheme(e.target.value));
      document.getElementById('btn-link-file').addEventListener('click', linkLocalFile);
      document.getElementById('btn-import-file').addEventListener('click', () => document.getElementById('file-import-input').click());
      document.getElementById('file-import-input').addEventListener('change', handleImport);
      document.getElementById('btn-save-backup').addEventListener('click', exportBackupJSON);
      document.getElementById('btn-export-csv').addEventListener('click', exportCSV);

      document.getElementById('filter-search').addEventListener('input', applyFiltersAndRender);
      document.getElementById('filter-dept').addEventListener('change', applyFiltersAndRender);
      document.getElementById('filter-property').addEventListener('change', applyFiltersAndRender);
      document.getElementById('filter-ack').addEventListener('change', applyFiltersAndRender);
      document.getElementById('btn-clear-filters').addEventListener('click', clearFilters);
      document.getElementById('btn-empty-reset').addEventListener('click', clearFilters);

      document.querySelectorAll('th[data-sort]').forEach(th => {
        th.addEventListener('click', () => {
          const f = th.getAttribute('data-sort');
          if (sortField === f) sortAsc = !sortAsc;
          else { sortField = f; sortAsc = true; }
          document.querySelectorAll('.sort-indicator').forEach(el => el.textContent = '↕');
          th.querySelector('.sort-indicator').textContent = sortAsc ? '↑' : '↓';
          applyFiltersAndRender();
        });
      });

      document.getElementById('btn-close-drawer').addEventListener('click', closeDrawer);
      document.getElementById('btn-drawer-cancel').addEventListener('click', closeDrawer);
      document.getElementById('profile-drawer-backdrop').addEventListener('click', closeDrawer);
      document.getElementById('btn-drawer-save').addEventListener('click', saveDrawer);
      document.getElementById('btn-delete-employee').addEventListener('click', deleteEmployee);

      document.getElementById('btn-open-add').addEventListener('click', openAddModal);
      document.getElementById('btn-close-add').addEventListener('click', closeAddModal);
      document.getElementById('btn-cancel-add').addEventListener('click', closeAddModal);
      document.getElementById('add-employee-form').addEventListener('submit', handleAdd);

      document.getElementById('btn-confirm-cancel').addEventListener('click', closeConfirm);
      document.getElementById('btn-confirm-ok').addEventListener('click', () => {
        if (typeof confirmCallback === 'function') confirmCallback();
        closeConfirm();
      });

      document.getElementById('btn-reset-demo').addEventListener('click', () => {
        openConfirm('Reset Masterlist Data', 'Restore all 67 original records and clear local edits?', () => {
          localStorage.removeItem(STORAGE_KEY);
          employees = INITIAL_EMPLOYEES.map(item => ({ ...item, notes: '' }));
          setSaveStatus('Saved to Browser (Initialized)', 'saved');
          populateDepartmentDropdown();
          clearFilters();
          showToast('Restored original 67 records');
        });
      });

      document.addEventListener('keydown', e => {
        if (e.key === 'Escape') {
          closeConfirm();
          closeDrawer();
          closeAddModal();
        }
      });
    });
  </script>
</body>
</html>
