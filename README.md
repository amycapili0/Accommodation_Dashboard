<!DOCTYPE html>
<html lang="en" data-theme="corporate-navy">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Employee Masterlist & Workforce Dashboard</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    :root,
    :root[data-theme="corporate-navy"] {
      --bg-page: #f4f6f9;
      --bg-surface: #ffffff;
      --bg-subtle: #edf1f7;
      --bg-header: rgba(255, 255, 255, 0.96);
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
      --bg-header: rgba(255, 255, 255, 0.96);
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
      --bg-header: rgba(255, 255, 255, 0.96);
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

    body {
      background-color: var(--bg-page);
      color: var(--text-secondary);
    }

    .exec-header {
      background-color: var(--bg-header);
      border-color: var(--border-default);
      backdrop-filter: blur(8px);
    }

    .exec-card {
      background-color: var(--bg-surface);
      border-color: var(--border-default);
    }

    .exec-subtle {
      background-color: var(--bg-subtle);
    }

    .exec-title {
      color: var(--text-primary);
    }

    .exec-muted {
      color: var(--text-muted);
    }

    .exec-border {
      border-color: var(--border-default);
    }

    .exec-input {
      background-color: var(--bg-surface);
      border-color: var(--border-strong);
      color: var(--text-primary);
    }

    .exec-input-soft {
      background-color: var(--bg-page);
      border-color: var(--border-strong);
      color: var(--text-primary);
    }

    .exec-input:focus,
    .exec-input-soft:focus {
      outline: none;
      border-color: var(--accent);
      box-shadow: 0 0 0 2px rgba(27, 54, 93, 0.14);
    }

    .exec-btn-primary {
      background-color: var(--accent);
      color: #ffffff;
    }

    .exec-btn-primary:hover {
      background-color: var(--accent-hover);
    }

    .exec-btn-secondary {
      background-color: var(--bg-surface);
      border-color: var(--border-strong);
      color: var(--text-secondary);
    }

    .exec-btn-secondary:hover {
      background-color: var(--bg-subtle);
    }

    .exec-accent-icon {
      background-color: var(--accent);
      color: #ffffff;
    }

    .exec-accent-pill {
      background-color: var(--accent-soft);
      color: var(--accent-text);
      border-color: var(--accent-soft-border);
    }

    .exec-link {
      color: var(--accent-text);
    }

    .exec-row:hover {
      background-color: var(--accent-soft);
    }

    .exec-bar-selected {
      background-color: var(--accent-soft);
      box-shadow: inset 0 0 0 1px var(--accent-soft-border);
    }
  </style>
</head>
<body class="font-sans antialiased">

  <!-- Toast Notification Banner -->
  <div id="toast" class="fixed bottom-5 right-5 z-[60] hidden transform transition-all duration-300 translate-y-2 opacity-0">
    <div class="flex items-center gap-3 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-xl border border-slate-700 text-sm font-medium">
      <span id="toast-icon" class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
      <span id="toast-message">Action completed</span>
    </div>
  </div>

  <!-- Confirmation Modal -->
  <div id="confirm-modal-backdrop" class="fixed inset-0 bg-slate-950/50 backdrop-blur-xs z-[60] hidden flex items-center justify-center p-4">
    <div class="exec-card rounded-2xl border shadow-2xl max-w-md w-full p-6 space-y-4">
      <div>
        <h3 id="confirm-title" class="text-base font-bold exec-title">Confirm Action</h3>
        <p id="confirm-message" class="text-xs sm:text-sm exec-muted mt-1">Are you sure you want to proceed?</p>
      </div>
      <div class="flex items-center justify-end gap-2.5 pt-2">
        <button id="btn-confirm-cancel" type="button" class="px-4 py-2 rounded-xl border exec-btn-secondary text-xs sm:text-sm font-semibold transition cursor-pointer">
          Cancel
        </button>
        <button id="btn-confirm-ok" type="button" class="px-4 py-2 rounded-xl bg-rose-700 hover:bg-rose-800 text-white text-xs sm:text-sm font-semibold transition cursor-pointer">
          Confirm
        </button>
      </div>
    </div>
  </div>

  <!-- Hidden File Input for Excel / CSV Import -->
  <input type="file" id="file-import-input" accept=".xlsx,.xls,.csv" class="hidden" />

  <!-- Top Navigation / Header -->
  <header class="exec-header border-b sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
      <div class="flex flex-col xl:flex-row xl:items-center xl:justify-between gap-4">
        <div class="flex items-start sm:items-center gap-3.5">
          <div class="w-11 h-11 rounded-xl exec-accent-icon flex items-center justify-center shadow-xs shrink-0">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <h1 class="text-xl sm:text-2xl font-bold exec-title tracking-tight">Employee Masterlist & Workforce Dashboard</h1>
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold border exec-accent-pill">KUI-4</span>
            </div>
            <p class="text-xs sm:text-sm exec-muted mt-0.5">Employee Directory, Department Analytics & Accommodation Logistics (Santa Ana, Cagayan)</p>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <!-- Theme Switcher -->
          <div class="inline-flex items-center gap-2 px-3 py-2 rounded-xl border exec-btn-secondary text-xs font-semibold">
            <label for="theme-switcher" class="exec-muted uppercase tracking-wider text-[10px] font-bold select-none">Theme</label>
            <select id="theme-switcher" aria-label="Select visual theme" class="bg-transparent font-semibold focus:outline-none cursor-pointer" style="color: var(--text-primary);">
              <option value="corporate-navy">Corporate Navy & Slate</option>
              <option value="boardroom-charcoal">Boardroom Charcoal</option>
              <option value="sage-stone">Sage & Stone</option>
            </select>
          </div>

          <button id="btn-import-file" type="button" title="Import updated Excel (.xlsx) or CSV file" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl border exec-btn-secondary text-xs sm:text-sm font-semibold transition cursor-pointer">
            <svg class="w-4 h-4 exec-muted" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m4-8l-4-4m0 0l-4 4m4-4v12" />
            </svg>
            Import Excel/CSV
          </button>
          <button id="btn-reset-demo" type="button" title="Reset local edits back to original Excel dataset" class="px-3.5 py-2.5 rounded-xl border exec-btn-secondary text-xs sm:text-sm font-medium transition cursor-pointer">
            Reset Data
          </button>
          <button id="btn-export-csv" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl border exec-btn-secondary text-xs sm:text-sm font-semibold transition cursor-pointer">
            <svg class="w-4 h-4 exec-muted" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
            Export CSV
          </button>
          <button id="btn-open-add" type="button" class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl exec-btn-primary text-xs sm:text-sm font-semibold shadow-xs transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
            </svg>
            Add Employee
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

    <!-- 1. Summary KPI Cards -->
    <section aria-label="Key Performance Indicators" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
      <!-- Total Employees -->
      <div class="exec-card rounded-2xl border p-5 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-xs font-semibold uppercase tracking-wider exec-muted">Total Employees</p>
          <p id="kpi-total" class="text-3xl font-extrabold exec-title mt-1">67</p>
          <p id="kpi-total-sub" class="text-xs exec-muted mt-1">Active Masterlist Records</p>
        </div>
        <div class="w-12 h-12 rounded-2xl exec-accent-pill border flex items-center justify-center shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
        </div>
      </div>

      <!-- Inside Accommodation -->
      <div class="exec-card rounded-2xl border p-5 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-xs font-semibold uppercase tracking-wider exec-muted">Inside Accommodation</p>
          <p id="kpi-accom" class="text-3xl font-extrabold mt-1" style="color: var(--success-text);">67</p>
          <p id="kpi-accom-sub" class="text-xs exec-muted mt-1">100% Housed in Santa Ana</p>
        </div>
        <div class="w-12 h-12 rounded-2xl flex items-center justify-center shrink-0 border" style="background-color: var(--success-soft); color: var(--success-text); border-color: var(--success-border);">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
          </svg>
        </div>
      </div>

      <!-- Key Distribution Complete (3 or 4 Keys) -->
      <div class="exec-card rounded-2xl border p-5 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-xs font-semibold uppercase tracking-wider exec-muted">All Keys Issued (3 or 4)</p>
          <p id="kpi-keys" class="text-3xl font-extrabold mt-1" style="color: var(--info-text);">39</p>
          <p id="kpi-keys-sub" class="text-xs exec-muted mt-1">Main Gate, Room/Villa & Cabinet</p>
        </div>
        <div class="w-12 h-12 rounded-2xl flex items-center justify-center shrink-0 border" style="background-color: var(--info-soft); color: var(--info-text); border-color: var(--info-border);">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z" />
          </svg>
        </div>
      </div>

      <!-- Pending Acknowledgements -->
      <div class="exec-card rounded-2xl border p-5 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-xs font-semibold uppercase tracking-wider exec-muted">Pending Sign-Offs</p>
          <p id="kpi-pending" class="text-3xl font-extrabold mt-1" style="color: var(--warn-text);">13</p>
          <p id="kpi-pending-sub" class="text-xs exec-muted mt-1">Awaiting Signed Acknowledgement</p>
        </div>
        <div class="w-12 h-12 rounded-2xl flex items-center justify-center shrink-0 border" style="background-color: var(--warn-soft); color: var(--warn-text); border-color: var(--warn-border);">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
          </svg>
        </div>
      </div>
    </section>

    <!-- 2. Visual Analytics Section -->
    <section aria-label="Workforce Analytics" class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- Headcount by Department -->
      <div class="exec-card rounded-2xl border p-6 shadow-xs">
        <div class="flex items-center justify-between mb-4">
          <div>
            <h2 class="text-base font-bold exec-title">Headcount by Department</h2>
            <p class="text-xs exec-muted">Click any bar to filter the directory below</p>
          </div>
          <span class="text-xs font-medium px-2.5 py-1 rounded-lg exec-subtle exec-muted">7 Units</span>
        </div>
        <div id="chart-departments" class="space-y-3"></div>
      </div>

      <!-- Accommodation Breakdown & Gender Split -->
      <div class="exec-card rounded-2xl border p-6 shadow-xs flex flex-col justify-between gap-6">
        <div>
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-base font-bold exec-title">Accommodation by Property</h2>
              <p class="text-xs exec-muted">Click a property to filter residents</p>
            </div>
            <span class="text-xs font-medium px-2.5 py-1 rounded-lg border" style="background-color: var(--success-soft); color: var(--success-text); border-color: var(--success-border);">Santa Ana Sites</span>
          </div>
          <div id="chart-properties" class="space-y-3"></div>
        </div>

        <!-- Gender Split Bar -->
        <div class="pt-4 border-t exec-border">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <h3 class="text-sm font-bold exec-title">Workforce Gender Distribution</h3>
            <div id="gender-legend" class="flex flex-wrap items-center gap-4 text-xs font-semibold"></div>
          </div>
          <div class="w-full h-3.5 rounded-full exec-subtle overflow-hidden flex">
            <div id="gender-bar-female" class="h-full transition-all duration-500" style="width: 65.7%; background-color: var(--gender-female);"></div>
            <div id="gender-bar-male" class="h-full transition-all duration-500" style="width: 34.3%; background-color: var(--gender-male);"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. Interactive Filter & Search Bar -->
    <section aria-label="Directory Filters" class="exec-card rounded-2xl border p-4 sm:p-5 shadow-xs space-y-4">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
        <!-- Search Input -->
        <div class="md:col-span-5 relative">
          <label for="filter-search" class="sr-only">Search employees</label>
          <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
            <svg class="w-4 h-4 exec-muted" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </div>
          <input
            type="text"
            id="filter-search"
            placeholder="Search ID (K-0012), Name, Nickname, Position, Room/Villa..."
            class="w-full pl-10 pr-4 py-2.5 rounded-xl border exec-input text-sm transition"
          />
        </div>

        <!-- Department Dropdown -->
        <div class="md:col-span-2">
          <label for="filter-dept" class="sr-only">Filter by Department</label>
          <select id="filter-dept" class="w-full px-3 py-2.5 rounded-xl border exec-input text-sm cursor-pointer">
            <option value="ALL">All Departments</option>
          </select>
        </div>

        <!-- Property/Location Dropdown -->
        <div class="md:col-span-3">
          <label for="filter-property" class="sr-only">Filter by Property</label>
          <select id="filter-property" class="w-full px-3 py-2.5 rounded-xl border exec-input text-sm cursor-pointer">
            <option value="ALL">All Properties / Locations</option>
            <option value="Villa Zenitram Resort">Villa Zenitram Resort</option>
            <option value="Northeastern Suite">Northeastern Suite</option>
            <option value="3 Storey Bldg SamokSamok">3 Storey Bldg SamokSamok</option>
            <option value="Other">Other / Outside Accom</option>
          </select>
        </div>

        <!-- Acknowledgement Status Filter -->
        <div class="md:col-span-2">
          <label for="filter-ack" class="sr-only">Filter by Acknowledgement Status</label>
          <select id="filter-ack" class="w-full px-3 py-2.5 rounded-xl border exec-input text-sm cursor-pointer">
            <option value="ALL">All Sign-Off Status</option>
            <option value="COMPLETED">Completed / Signed</option>
            <option value="PENDING">Pending Sign-Off</option>
          </select>
        </div>
      </div>

      <!-- Active Filter Bar / Quick Status -->
      <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t exec-border text-xs exec-muted">
        <div class="flex items-center gap-2">
          <span>Showing <strong id="showing-count" class="exec-title">67</strong> of <strong id="total-count-label" class="exec-title">67</strong> employees</span>
          <span id="active-filter-badge" class="hidden px-2 py-0.5 rounded-md border exec-accent-pill font-medium">Filters active</span>
        </div>
        <button id="btn-clear-filters" type="button" class="exec-link hover:underline font-semibold transition cursor-pointer">
          Clear all filters
        </button>
      </div>
    </section>

    <!-- 4. Masterlist Table -->
    <section aria-label="Employee Masterlist Table" class="exec-card rounded-2xl border shadow-xs overflow-hidden">
      <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="exec-subtle border-b exec-border text-xs font-bold uppercase tracking-wider exec-muted">
              <th data-sort="id" class="py-3.5 px-4 cursor-pointer hover:opacity-80 select-none whitespace-nowrap">
                <div class="flex items-center gap-1">Employee ID <span class="sort-indicator opacity-60">↕</span></div>
              </th>
              <th data-sort="name" class="py-3.5 px-4 cursor-pointer hover:opacity-80 select-none">
                <div class="flex items-center gap-1">Full Name & Nickname <span class="sort-indicator opacity-60">↕</span></div>
              </th>
              <th data-sort="dept" class="py-3.5 px-4 cursor-pointer hover:opacity-80 select-none">
                <div class="flex items-center gap-1">Department & Position <span class="sort-indicator opacity-60">↕</span></div>
              </th>
              <th data-sort="property" class="py-3.5 px-4 cursor-pointer hover:opacity-80 select-none">
                <div class="flex items-center gap-1">Accommodation & Room/Villa <span class="sort-indicator opacity-60">↕</span></div>
              </th>
              <th data-sort="movedIn" class="py-3.5 px-4 cursor-pointer hover:opacity-80 select-none whitespace-nowrap">
                <div class="flex items-center gap-1">Moved-In <span class="sort-indicator opacity-60">↕</span></div>
              </th>
              <th data-sort="items" class="py-3.5 px-4 cursor-pointer hover:opacity-80 select-none whitespace-nowrap">
                <div class="flex items-center gap-1">Keys / Items <span class="sort-indicator opacity-60">↕</span></div>
              </th>
              <th data-sort="ack" class="py-3.5 px-4 cursor-pointer hover:opacity-80 select-none whitespace-nowrap">
                <div class="flex items-center gap-1">Acknowledgement <span class="sort-indicator opacity-60">↕</span></div>
              </th>
              <th class="py-3.5 px-4 text-right whitespace-nowrap">Actions</th>
            </tr>
          </thead>
          <tbody id="masterlist-tbody" class="divide-y exec-border text-sm"></tbody>
        </table>
      </div>

      <!-- Empty State -->
      <div id="empty-state" class="hidden py-14 px-6 text-center">
        <div class="w-12 h-12 rounded-2xl exec-subtle exec-muted flex items-center justify-center mx-auto mb-3">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <h3 class="text-base font-bold exec-title">No matching employee records</h3>
        <p class="text-sm exec-muted mt-1 max-w-md mx-auto">Try adjusting your search keywords or clearing the department, property, or status filters.</p>
        <button id="btn-empty-reset" type="button" class="mt-4 px-4 py-2 rounded-xl exec-btn-primary text-xs font-semibold transition cursor-pointer">
          Reset All Filters
        </button>
      </div>
    </section>
  </main>

  <!-- 5. Slide-Over Employee Profile Card & Full Field Editor -->
  <div id="profile-drawer-backdrop" class="fixed inset-0 bg-slate-950/45 backdrop-blur-xs z-40 hidden transition-opacity"></div>
  <aside id="profile-drawer" aria-label="Employee Profile Card and Editor" class="fixed inset-y-0 right-0 max-w-xl w-full exec-card shadow-2xl z-50 transform translate-x-full transition-transform duration-300 flex flex-col border-l exec-border">
    <!-- Drawer Header -->
    <div class="px-6 py-4 flex items-center justify-between shrink-0" style="background-color: var(--drawer-head-bg); color: var(--drawer-head-text);">
      <div class="flex items-center gap-2.5">
        <span id="drawer-emp-id" class="px-2.5 py-1 rounded-lg bg-white/10 border border-white/15 font-mono text-xs font-bold">K-0001</span>
        <span class="text-xs uppercase tracking-wider opacity-75 font-semibold">Edit Employee Profile</span>
      </div>
      <button id="btn-close-drawer" type="button" class="p-2 rounded-xl opacity-75 hover:opacity-100 hover:bg-white/10 transition cursor-pointer" aria-label="Close profile drawer">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Drawer Body -->
    <div id="drawer-content" class="flex-1 overflow-y-auto p-6 space-y-6">
      <!-- Live Identity Preview Banner -->
      <div class="flex items-center gap-4 p-4 rounded-2xl border exec-border exec-subtle">
        <div id="drawer-avatar" class="w-16 h-16 rounded-2xl exec-accent-icon flex items-center justify-center text-xl font-extrabold shrink-0 shadow-xs">
          MD
        </div>
        <div class="min-w-0 flex-1">
          <h2 id="drawer-fullname" class="text-lg font-bold exec-title truncate">Mark Joseph Espina Dain</h2>
          <p id="drawer-nickname" class="text-xs exec-muted mt-0.5">Nickname: <span class="font-semibold" style="color: var(--text-primary);">Mj</span> • <span>Male</span></p>
          <div class="flex flex-wrap items-center gap-2 mt-2">
            <span id="drawer-dept-badge" class="px-2.5 py-0.5 rounded-full text-xs font-semibold border exec-accent-pill">Finance</span>
            <span id="drawer-pos-badge" class="text-xs font-medium exec-muted">Finance Analyst</span>
          </div>
        </div>
      </div>

      <!-- Section 1: Editable Identity & Employment Details -->
      <div class="space-y-3">
        <h3 class="text-xs font-bold uppercase tracking-wider exec-muted">Identity & Employment Details (Editable)</h3>
        <div class="rounded-2xl border exec-border p-4 space-y-3.5 text-sm">
          <div class="flex items-center justify-between text-xs exec-muted pb-2 border-b exec-border">
            <span>Record No.: <strong id="drawer-no" class="exec-title">#1</strong></span>
            <span class="font-semibold flex items-center gap-1.5" style="color: var(--success-text);">
              <span class="w-2 h-2 rounded-full" style="background-color: var(--success-text);"></span> Active Masterlist
            </span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div>
              <label for="edit-id" class="block text-xs font-semibold exec-muted">Employee ID</label>
              <input type="text" id="edit-id" placeholder="e.g. K-0068" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-mono font-semibold" />
            </div>
            <div>
              <label for="edit-nickname" class="block text-xs font-semibold exec-muted">Nick Name</label>
              <input type="text" id="edit-nickname" placeholder="Nickname" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold" />
            </div>
            <div>
              <label for="edit-gender" class="block text-xs font-semibold exec-muted">Gender</label>
              <select id="edit-gender" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold cursor-pointer">
                <option value="Female">Female</option>
                <option value="Male">Male</option>
              </select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div>
              <label for="edit-firstname" class="block text-xs font-semibold exec-muted">First Name</label>
              <input type="text" id="edit-firstname" placeholder="First name" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold" />
            </div>
            <div>
              <label for="edit-middlename" class="block text-xs font-semibold exec-muted">Middle Name</label>
              <input type="text" id="edit-middlename" placeholder="Middle name" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold" />
            </div>
            <div>
              <label for="edit-lastname" class="block text-xs font-semibold exec-muted">Last Name</label>
              <input type="text" id="edit-lastname" placeholder="Last name" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="edit-dept" class="block text-xs font-semibold exec-muted">Department</label>
              <select id="edit-dept" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold cursor-pointer">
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
              <label for="edit-pos" class="block text-xs font-semibold exec-muted">Position / Role</label>
              <input type="text" id="edit-pos" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold" />
            </div>
          </div>
        </div>
      </div>

      <!-- Section 2: Accommodation & Onboarding Logistics -->
      <div class="space-y-3">
        <h3 class="text-xs font-bold uppercase tracking-wider exec-muted">Accommodation & Onboarding Logistics (Editable)</h3>
        <div class="rounded-2xl border exec-border p-4 space-y-4 text-sm">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="edit-accom-status" class="block text-xs font-semibold exec-muted">Accommodation Status</label>
              <select id="edit-accom-status" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold cursor-pointer">
                <option value="Inside Accom">Inside Accom</option>
                <option value="Outside Accom">Outside Accom</option>
              </select>
            </div>
            <div>
              <label for="edit-moved-in" class="block text-xs font-semibold exec-muted">Moved-In Date</label>
              <input type="date" id="edit-moved-in" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold" />
            </div>
          </div>

          <div>
            <label for="edit-address" class="block text-xs font-semibold exec-muted">Full Accommodation Address</label>
            <textarea id="edit-address" rows="2" class="mt-1 w-full px-3 py-2 rounded-xl border exec-input-soft text-xs"></textarea>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="edit-items" class="block text-xs font-semibold exec-muted">Items Received (Onboarding)</label>
              <select id="edit-items" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold cursor-pointer">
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
              <label for="edit-asset" class="block text-xs font-semibold exec-muted">Company Asset Issued</label>
              <select id="edit-asset" class="mt-1 w-full px-2.5 py-1.5 rounded-lg border exec-input-soft text-xs font-semibold cursor-pointer">
                <option value="None/ Not Specified">None/ Not Specified</option>
                <option value="Pocket wifi">Pocket wifi</option>
                <option value="Simcard">Simcard</option>
                <option value="Phone handset">Phone handset</option>
                <option value="Phone with postpaid simcard">Phone with postpaid simcard</option>
              </select>
            </div>
          </div>

          <div>
            <label for="edit-ack" class="block text-xs font-semibold exec-muted">Signed Onboarding Acknowledgement</label>
            <input type="text" id="edit-ack" class="mt-1 w-full px-3 py-2 rounded-xl border exec-input-soft text-xs font-semibold" placeholder="e.g. Room 205-complete or Pending" />
          </div>

          <div>
            <label for="edit-notes" class="block text-xs font-semibold exec-muted">Admin / HR Remarks & Notes</label>
            <textarea id="edit-notes" rows="2" placeholder="Add internal logistics notes, key replacement logs, or onboarding remarks..." class="mt-1 w-full px-3 py-2 rounded-xl border exec-input-soft text-xs"></textarea>
          </div>
        </div>
      </div>
    </div>

    <!-- Drawer Footer -->
    <div class="px-6 py-4 exec-subtle border-t exec-border flex items-center justify-between gap-3 shrink-0">
      <button id="btn-delete-employee" type="button" class="px-3.5 py-2.5 rounded-xl border border-rose-300 bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs sm:text-sm font-semibold transition cursor-pointer">
        Delete
      </button>
      <div class="flex items-center gap-2.5">
        <button id="btn-drawer-cancel" type="button" class="px-4 py-2.5 rounded-xl border exec-btn-secondary text-xs sm:text-sm font-semibold transition cursor-pointer">
          Close
        </button>
        <button id="btn-drawer-save" type="button" class="px-5 py-2.5 rounded-xl exec-btn-primary text-xs sm:text-sm font-semibold shadow-xs transition cursor-pointer">
          Save Changes
        </button>
      </div>
    </div>
  </aside>

  <!-- 6. Add Employee Modal -->
  <div id="add-modal-backdrop" class="fixed inset-0 bg-slate-950/50 backdrop-blur-xs z-50 hidden flex items-center justify-center p-4">
    <div class="exec-card rounded-2xl border shadow-2xl max-w-xl w-full max-h-[90vh] flex flex-col overflow-hidden">
      <div class="px-6 py-4 border-b exec-border flex items-center justify-between exec-subtle">
        <div>
          <h2 class="text-lg font-bold exec-title">Add New Employee Record</h2>
          <p class="text-xs exec-muted">Enter personal, employment, and Santa Ana accommodation details</p>
        </div>
        <button id="btn-close-add" type="button" class="p-2 rounded-xl exec-muted hover:opacity-80 transition cursor-pointer" aria-label="Close modal">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <form id="add-employee-form" class="p-6 overflow-y-auto space-y-4 text-sm">
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label for="new-id" class="block text-xs font-semibold exec-muted mb-1">Employee ID *</label>
            <input type="text" id="new-id" required placeholder="K-0068" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
          <div>
            <label for="new-nickname" class="block text-xs font-semibold exec-muted mb-1">Nick Name</label>
            <input type="text" id="new-nickname" placeholder="e.g. Alex" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
          <div>
            <label for="new-gender" class="block text-xs font-semibold exec-muted mb-1">Gender *</label>
            <select id="new-gender" class="w-full px-3 py-2 rounded-xl border exec-input text-sm cursor-pointer">
              <option value="Female">Female</option>
              <option value="Male">Male</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label for="new-firstname" class="block text-xs font-semibold exec-muted mb-1">First Name *</label>
            <input type="text" id="new-firstname" required placeholder="Juan" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
          <div>
            <label for="new-middlename" class="block text-xs font-semibold exec-muted mb-1">Middle Name</label>
            <input type="text" id="new-middlename" placeholder="Santos" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
          <div>
            <label for="new-lastname" class="block text-xs font-semibold exec-muted mb-1">Last Name *</label>
            <input type="text" id="new-lastname" required placeholder="Dela Cruz" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="new-dept" class="block text-xs font-semibold exec-muted mb-1">Department</label>
            <select id="new-dept" class="w-full px-3 py-2 rounded-xl border exec-input text-sm cursor-pointer">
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
            <label for="new-pos" class="block text-xs font-semibold exec-muted mb-1">Position</label>
            <input type="text" id="new-pos" placeholder="e.g. Junior Surveillance Officer" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="new-accom-status" class="block text-xs font-semibold exec-muted mb-1">Accommodation Status</label>
            <select id="new-accom-status" class="w-full px-3 py-2 rounded-xl border exec-input text-sm cursor-pointer">
              <option value="Inside Accom">Inside Accom</option>
              <option value="Outside Accom">Outside Accom</option>
            </select>
          </div>
          <div>
            <label for="new-moved-in" class="block text-xs font-semibold exec-muted mb-1">Moved-In Date</label>
            <input type="date" id="new-moved-in" value="2026-12-01" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
        </div>

        <div>
          <label for="new-address" class="block text-xs font-semibold exec-muted mb-1">Accommodation Address</label>
          <input type="text" id="new-address" placeholder="e.g. Room 105 Northeastern Suite, Palmera Street, Santa Ana, 3514 Cagayan" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label for="new-items" class="block text-xs font-semibold exec-muted mb-1">Keys / Items</label>
            <select id="new-items" class="w-full px-3 py-2 rounded-xl border exec-input text-sm cursor-pointer">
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
            <label for="new-asset" class="block text-xs font-semibold exec-muted mb-1">Asset Issued</label>
            <select id="new-asset" class="w-full px-3 py-2 rounded-xl border exec-input text-sm cursor-pointer">
              <option value="None/ Not Specified">None/ Not Specified</option>
              <option value="Pocket wifi">Pocket wifi</option>
              <option value="Simcard">Simcard</option>
              <option value="Phone handset">Phone handset</option>
              <option value="Phone with postpaid simcard">Phone with postpaid simcard</option>
            </select>
          </div>
          <div>
            <label for="new-ack" class="block text-xs font-semibold exec-muted mb-1">Acknowledgement</label>
            <input type="text" id="new-ack" value="Pending" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
          </div>
        </div>

        <div>
          <label for="new-notes" class="block text-xs font-semibold exec-muted mb-1">Remarks / Notes</label>
          <input type="text" id="new-notes" placeholder="Optional onboarding or key remarks" class="w-full px-3 py-2 rounded-xl border exec-input text-sm" />
        </div>

        <div class="pt-3 border-t exec-border flex items-center justify-end gap-3">
          <button type="button" id="btn-cancel-add" class="px-4 py-2.5 rounded-xl border exec-btn-secondary text-sm font-semibold transition cursor-pointer">
            Cancel
          </button>
          <button type="submit" class="px-5 py-2.5 rounded-xl exec-btn-primary text-sm font-semibold shadow-xs transition cursor-pointer">
            Add to Masterlist
          </button>
        </div>
      </form>
    </div>
  </div>

  <script>
    const INITIAL_EMPLOYEES = [{"no": 1, "id": "K-0001", "lastName": "Dain", "firstName": "Mark Joseph", "middleName": "Espina", "nickName": "Mj", "gender": "Male", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2006-08-11", "address": "Room 205 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 205-complete", "notes": ""}, {"no": 2, "id": "K-0002", "lastName": "Felicitas", "firstName": "Jeralyn", "middleName": "Pole", "nickName": "Jeralyn", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-08-09", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 3, "id": "K-0003", "lastName": "Flores", "firstName": "Melanie April", "middleName": "Alili", "nickName": "Melanie", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-08-09", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 4, "id": "K-0004", "lastName": "Jazul", "firstName": "Lyza Marie", "middleName": "Maldia", "nickName": "Lyza", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-08-09", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 5, "id": "K-0005", "lastName": "Tapalla", "firstName": "Jenny", "middleName": "Aguila", "nickName": "Jenny", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-16", "address": "Room 102 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 102_complete", "notes": ""}, {"no": 6, "id": "K-0006", "lastName": "Cual", "firstName": "Jessica", "middleName": "Mulinyawe", "nickName": "Jessica", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Room 101 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 101", "notes": ""}, {"no": 7, "id": "K-0007", "lastName": "De Los Reyes", "firstName": "Anafe", "middleName": "Espartero", "nickName": "Anafe", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 8, "id": "K-0008", "lastName": "Dumapal", "firstName": "Krizia Marie", "middleName": "San Gabriel", "nickName": "Krizia", "gender": "Female", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Room 101 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 101", "notes": ""}, {"no": 9, "id": "K-0009", "lastName": "Co", "firstName": "Marvin Anjello", "middleName": "Bondoc", "nickName": "Marco", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-08-31", "address": "Villa 3 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #3 _ Small House_ complete", "notes": ""}, {"no": 10, "id": "K-0010", "lastName": "Lleva", "firstName": "Regie May", "middleName": "Dela Torre", "nickName": "Regie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-08-31", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "Pocket wifi", "ack": "Pending", "notes": ""}, {"no": 11, "id": "K-0012", "lastName": "Ferrer", "firstName": "Rodel", "middleName": "Sambajon", "nickName": "Rodel", "gender": "Male", "dept": "General Affairs", "pos": "Admin Officer", "accomStatus": "Inside Accom", "movedIn": "2026-08-25", "address": "Villa 3 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #3 _ Small House_ complete", "notes": ""}, {"no": 12, "id": "K-0013", "lastName": "Abaygar", "firstName": "Aj Farah Lizley", "middleName": "Albacin", "nickName": "AJ", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-09-01", "address": "Room 103 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippine", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 103", "notes": ""}, {"no": 13, "id": "K-0014", "lastName": "Merza", "firstName": "Danica Joy", "middleName": "Laurente", "nickName": "Danica", "gender": "Female", "dept": "Audit", "pos": "Junior Auditor", "accomStatus": "Inside Accom", "movedIn": "2026-09-01", "address": "Room 103 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippine", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 103", "notes": ""}, {"no": 14, "id": "K-0015", "lastName": "Vegiga", "firstName": "Macky Boy", "middleName": "Raguindin", "nickName": "Macky", "gender": "Male", "dept": "Finance", "pos": "Finance Analyst", "accomStatus": "Inside Accom", "movedIn": "2026-09-02", "address": "Room 205 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 205-complete", "notes": ""}, {"no": 15, "id": "K-0016", "lastName": "Arendela", "firstName": "Rowena", "middleName": "Oranio", "nickName": "Rowena", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 16, "id": "K-0017", "lastName": "Bati", "firstName": "Diane Joyce", "middleName": "Tongohan", "nickName": "Diane Joyce", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 17, "id": "K-0018", "lastName": "Casila", "firstName": "Ge Lea", "middleName": "Ardaniel", "nickName": "Ge Lea", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 18, "id": "K-0019", "lastName": "Ceballos", "firstName": "Stella Marie", "middleName": "Casanova", "nickName": "Stella Marie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 19, "id": "K-0020", "lastName": "Gamboa", "firstName": "Crystal Joy", "middleName": "Lao", "nickName": "Crystal Joy", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 20, "id": "K-0021", "lastName": "Guillermo", "firstName": "Reah Abigail", "middleName": "Uy", "nickName": "Reah Abigail", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 21, "id": "K-0022", "lastName": "Miranda", "firstName": "Ayssel", "middleName": "Rebonquin", "nickName": "Ayssel", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-19", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 22, "id": "K-0023", "lastName": "Ponce", "firstName": "Quennie", "middleName": "Sanchez", "nickName": "Quennie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-20", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 23, "id": "K-0024", "lastName": "Samar", "firstName": "Raymart Jake", "middleName": "Barayoga", "nickName": "Raymart Jake", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Signed & Uploaded (Drive)", "notes": ""}, {"no": 24, "id": "K-0025", "lastName": "Silos", "firstName": "Mark Francis", "middleName": "Requerque", "nickName": "Mark Francis", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Signed & Uploaded (Drive)", "notes": ""}, {"no": 25, "id": "K-0026", "lastName": "Testa", "firstName": "Dwight", "middleName": "Testa", "nickName": "Dwight", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Signed & Uploaded (Drive)", "notes": ""}, {"no": 26, "id": "K-0043", "lastName": "Alvez", "firstName": "Dan Michael", "middleName": "Sayson", "nickName": "Dan Michael", "gender": "Male", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-24", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #1 _ Big House- complete", "notes": ""}, {"no": 27, "id": "K-0044", "lastName": "Cascano", "firstName": "Daisyrie", "middleName": "Cabahug", "nickName": "Daisyrie", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-24", "address": "Villa 5 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 28, "id": "K-0045", "lastName": "Erna", "firstName": "Mary Grace", "middleName": "Saladas", "nickName": "Mary Grace", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-09-24", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 29, "id": "K-0046", "lastName": "Aborque", "firstName": "Aileen Joy", "middleName": "Castro", "nickName": "Aileen Joy", "gender": "Female", "dept": "Surveillance", "pos": "Junior Surveillance Officer", "accomStatus": "Inside Accom", "movedIn": "2026-10-02", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 30, "id": "K-0040", "lastName": "Fomador", "firstName": "Era Mae", "middleName": "S.", "nickName": "Era", "gender": "Female", "dept": "Treasury", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 31, "id": "K-0041", "lastName": "Pinca", "firstName": "Anne Chhristine", "middleName": "", "nickName": "Anne", "gender": "Female", "dept": "Treasury", "pos": "Assistant Supervisor", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 206 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 206_complete", "notes": ""}, {"no": 32, "id": "K-0042", "lastName": "Victoria", "firstName": "Nerissa Grace", "middleName": "", "nickName": "Neri", "gender": "Female", "dept": "Treasury", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 33, "id": "K-0038", "lastName": "Altajeros", "firstName": "Judy Ann", "middleName": "", "nickName": "Judy", "gender": "Female", "dept": "Treasury", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 208 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 208_complete", "notes": ""}, {"no": 34, "id": "K-0039", "lastName": "Andales", "firstName": "Rose Ann", "middleName": "", "nickName": "Rose", "gender": "Female", "dept": "Treasury", "pos": "Assistant Team Leader", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Room 206 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 206_complete", "notes": ""}, {"no": 35, "id": "K-0056", "lastName": "Ugot", "firstName": "Arvin", "middleName": "Loraza", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 36, "id": "K-0057", "lastName": "Sebastian", "firstName": "Kevin", "middleName": "Tollo", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 37, "id": "K-0058", "lastName": "Duque", "firstName": "Robert Lee", "middleName": "Bayaca", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 38, "id": "K-0059", "lastName": "Solis", "firstName": "Mark James", "middleName": "Inovejas", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 39, "id": "K-0060", "lastName": "Pamittan", "firstName": "Earl Irvin", "middleName": "Simbanan", "nickName": "", "gender": "Male", "dept": "Surveillance", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-04", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 40, "id": "K-0055", "lastName": "Abuan", "firstName": "Rose Jane", "middleName": "Calimag", "nickName": "Rosie", "gender": "Female", "dept": "HR", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-02", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}, {"no": 41, "id": "K-0027", "lastName": "Carit", "firstName": "Hiede", "middleName": "Balitos", "nickName": "Hiede", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-22", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 42, "id": "K-0030", "lastName": "Rumbines", "firstName": "Michaela Angela", "middleName": "Orillana", "nickName": "Mics", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-19", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 43, "id": "K-0031", "lastName": "Silvestre", "firstName": "Danica Rose", "middleName": "", "nickName": "Danica", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Villa 1 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Small House", "notes": ""}, {"no": 44, "id": "K-0028", "lastName": "Fabroa", "firstName": "John Canlie", "middleName": "Antiquera", "nickName": "John", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-24", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Big House- complete", "notes": ""}, {"no": 45, "id": "K-0029", "lastName": "Lapuz", "firstName": "Demy Freedom", "middleName": "Mabuti", "nickName": "Demy", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-09-13", "address": "Villa 1 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Big House- complete", "notes": ""}, {"no": 46, "id": "K-0036", "lastName": "Sison", "firstName": "Jinnie", "middleName": "", "nickName": "Jinnie", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "Villa 2 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 47, "id": "K-0035", "lastName": "Pardinas", "firstName": "Dhiane", "middleName": "Balisbis", "nickName": "Dora", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-31", "address": "Villa 1 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #1 _ Small House", "notes": ""}, {"no": 48, "id": "K-0037", "lastName": "Villamor", "firstName": "Nullana", "middleName": "Salino", "nickName": "Nullana", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-31", "address": "Villa 2 (Small House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 49, "id": "K-0034", "lastName": "Gallardo", "firstName": "Billy Joe", "middleName": "Malbas", "nickName": "BJ", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 50, "id": "K-0032", "lastName": "Alonzo", "firstName": "Rafael", "middleName": "Baltar", "nickName": "Rafael", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 51, "id": "K-0033", "lastName": "Frias", "firstName": "Jomar", "middleName": "Valencia", "nickName": "Jomar", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-30", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "3rd floor _ Room 2", "notes": ""}, {"no": 52, "id": "", "lastName": "Busa", "firstName": "Arjie", "middleName": "Nival", "nickName": "Arjie", "gender": "Male", "dept": "Surveillance", "pos": "Supervisor", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 53, "id": "", "lastName": "Baylon", "firstName": "Arnaldo", "middleName": "", "nickName": "Arnaldo", "gender": "Male", "dept": "Surveillance", "pos": "Assistant Team Leader", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 54, "id": "", "lastName": "Realino", "firstName": "Garry", "middleName": "", "nickName": "Garry", "gender": "Male", "dept": "Surveillance", "pos": "Senior Staff", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 55, "id": "", "lastName": "Bautista", "firstName": "Odracir", "middleName": "", "nickName": "Odracir", "gender": "Male", "dept": "Surveillance", "pos": "Assistant Team Leader", "accomStatus": "Inside Accom", "movedIn": "2026-11-03", "address": "(2rd Flr Room 1)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "2nd floor _ Room 1_complete", "notes": ""}, {"no": 56, "id": "K-0062", "lastName": "Castamero", "firstName": "Yvette Joyce", "middleName": "Gonzalez", "nickName": "Yvette", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-10", "address": "Room 207 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 57, "id": "K-0063", "lastName": "Duenas", "firstName": "Vince Ann", "middleName": "Posada", "nickName": "Vince", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-10", "address": "Room 207 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 58, "id": "K-0064", "lastName": "Obligar", "firstName": "Sheryl", "middleName": "Rico", "nickName": "Apple", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-10", "address": "Room 104 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 104_complete", "notes": ""}, {"no": 59, "id": "K-0061", "lastName": "Pangan", "firstName": "Stefanie", "middleName": "", "nickName": "Stef", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-16", "address": "Room 102 Northeastern Suite, Palmera Street, Centro / Brgy. Samuc, Santa Ana, 3514 Cagayan, Philippines", "items": "Received all 3 Keys", "asset": "None/ Not Specified", "ack": "Room 102_complete", "notes": ""}, {"no": 60, "id": "K-0065", "lastName": "Naui", "firstName": "Johny Jr", "middleName": "Canaya", "nickName": "John", "gender": "Male", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-11-17", "address": "(3rd Flr Room 2)3 Storey Bldg SamokSamok, Dugo San Vicente Road, Sta Ana Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Pending", "notes": ""}, {"no": 61, "id": "K-0052", "lastName": "Espiel", "firstName": "Milanelle", "middleName": "Millar", "nickName": "Nelle", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-29", "address": "Villa 4 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #4_ Big House_complete", "notes": ""}, {"no": 62, "id": "K-0053", "lastName": "Reyes", "firstName": "Kayliwind", "middleName": "Juaneza", "nickName": "Kylie", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-28", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}, {"no": 63, "id": "K-0047", "lastName": "Baello", "firstName": "Catherine Grace", "middleName": "", "nickName": "Grace", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-02", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}, {"no": 64, "id": "K-0050", "lastName": "Sy", "firstName": "Regine", "middleName": "Adulta", "nickName": "Regine", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-07", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 65, "id": "K-0048", "lastName": "Dawal", "firstName": "Janiza", "middleName": "Gatchalian", "nickName": "Janiza", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-02", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 66, "id": "K-0049", "lastName": "Dela Cruz", "firstName": "Camille", "middleName": "Fermin", "nickName": "Camille", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-07", "address": "Villa 2 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #2 _ Big House_ complete", "notes": ""}, {"no": 67, "id": "K-0051", "lastName": "Salazar", "firstName": "Lory Joy", "middleName": "Calvo", "nickName": "Lory", "gender": "Female", "dept": "Unassigned", "pos": "Not Specified", "accomStatus": "Inside Accom", "movedIn": "2026-10-22", "address": "Villa 3 (Big House) Villa Zenitram Resort, Garcia Street, Santa Ana, 3514 Cagayan", "items": "None/ Not Specified", "asset": "None/ Not Specified", "ack": "Villa #3_ Big House- compelte", "notes": ""}];

    const STORAGE_KEY = 'kui4_masterlist_employees_v3';
    const THEME_STORAGE_KEY = 'kui4_exec_theme_v2';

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
      const valid = ['corporate-navy', 'boardroom-charcoal', 'sage-stone'];
      const chosen = valid.includes(themeName) ? themeName : 'corporate-navy';
      document.documentElement.setAttribute('data-theme', chosen);
      const switcher = document.getElementById('theme-switcher');
      if (switcher) switcher.value = chosen;
      try {
        localStorage.setItem(THEME_STORAGE_KEY, chosen);
      } catch (e) {
        console.warn('Could not save theme preference:', e);
      }
    }

    function loadTheme() {
      try {
        return localStorage.getItem(THEME_STORAGE_KEY) || 'corporate-navy';
      } catch (e) {
        return 'corporate-navy';
      }
    }

    function openConfirmModal(title, message, onConfirm) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      confirmCallback = onConfirm;
      document.getElementById('confirm-modal-backdrop').classList.remove('hidden');
    }

    function closeConfirmModal() {
      document.getElementById('confirm-modal-backdrop').classList.add('hidden');
      confirmCallback = null;
    }

    function loadEmployees() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (Array.isArray(parsed) && parsed.length > 0) {
            return parsed;
          }
        }
      } catch (e) {
        console.warn('Could not read localStorage:', e);
      }
      return INITIAL_EMPLOYEES.map(emp => ({ ...emp, notes: emp.notes || '' }));
    }

    function saveEmployees() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(employees));
      } catch (e) {
        console.warn('Could not write localStorage:', e);
      }
    }

    function parsePropertyInfo(address) {
      const addr = address || '';
      if (addr.includes('Villa Zenitram Resort')) {
        const unitMatch = addr.match(/^(Villa\s*\d+\s*\([^)]+\))/i);
        return {
          property: 'Villa Zenitram Resort',
          unit: unitMatch ? unitMatch[1] : 'Villa Unit'
        };
      }
      if (addr.includes('Northeastern Suite')) {
        const unitMatch = addr.match(/^(Room\s*\d+)/i);
        return {
          property: 'Northeastern Suite',
          unit: unitMatch ? unitMatch[1] : 'Suite Room'
        };
      }
      if (addr.includes('SamokSamok') || addr.includes('3 Storey Bldg')) {
        const unitMatch = addr.match(/^\(([^)]+)\)/);
        return {
          property: '3 Storey Bldg SamokSamok',
          unit: unitMatch ? unitMatch[1] : 'Floor / Room'
        };
      }
      return {
        property: 'Other',
        unit: addr ? addr.slice(0, 28) + (addr.length > 28 ? '...' : '') : 'Not Specified'
      };
    }

    function isAckPending(ack) {
      const val = (ack || '').trim().toLowerCase();
      return !val || val === 'pending';
    }

    function hasCompleteKeys(items) {
      return items === 'Received all 3 Keys' || items === 'Received all 4 Keys';
    }

    function getFullName(emp) {
      return [emp.firstName, emp.middleName, emp.lastName].filter(Boolean).join(' ');
    }

    function getInitials(emp) {
      const f = (emp.firstName || '').trim()[0] || '';
      const l = (emp.lastName || '').trim()[0] || '';
      return (f + l).toUpperCase() || 'EM';
    }

    function escapeHTML(str) {
      return String(str ?? '').replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    function showToast(message, type = 'success') {
      const toast = document.getElementById('toast');
      const msgEl = document.getElementById('toast-message');
      const iconEl = document.getElementById('toast-icon');
      msgEl.textContent = message;
      iconEl.className = `w-2.5 h-2.5 rounded-full ${type === 'success' ? 'bg-emerald-400' : 'bg-sky-400'}`;
      toast.classList.remove('hidden');
      requestAnimationFrame(() => {
        toast.classList.remove('translate-y-2', 'opacity-0');
      });
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toast.classList.add('translate-y-2', 'opacity-0');
        setTimeout(() => toast.classList.add('hidden'), 300);
      }, 2800);
    }

    function populateDepartmentDropdown() {
      const select = document.getElementById('filter-dept');
      const currentVal = select.value;
      const depts = ['Surveillance', 'Finance', 'Audit', 'Treasury', 'General Affairs', 'HR', 'Unassigned'];
      employees.forEach(e => {
        if (e.dept && !depts.includes(e.dept)) depts.push(e.dept);
      });
      select.innerHTML = '<option value="ALL">All Departments</option>' +
        depts.map(d => `<option value="${escapeHTML(d)}">${escapeHTML(d)}</option>`).join('');
      if ([...select.options].some(o => o.value === currentVal)) {
        select.value = currentVal;
      }
    }

    function renderAnalytics() {
      const total = employees.length;
      const insideAccom = employees.filter(e => e.accomStatus === 'Inside Accom').length;
      const allKeys = employees.filter(e => hasCompleteKeys(e.items)).length;
      const fourKeysCount = employees.filter(e => e.items === 'Received all 4 Keys').length;
      const threeKeysCount = employees.filter(e => e.items === 'Received all 3 Keys').length;
      const pendingAck = employees.filter(e => isAckPending(e.ack)).length;

      document.getElementById('kpi-total').textContent = total;
      document.getElementById('kpi-accom').textContent = insideAccom;
      const accomPct = total > 0 ? Math.round((insideAccom / total) * 100) : 0;
      document.getElementById('kpi-accom-sub').textContent = `${accomPct}% Housed in Santa Ana`;

      document.getElementById('kpi-keys').textContent = allKeys;
      document.getElementById('kpi-keys-sub').textContent = `${threeKeysCount} (3-Key) • ${fourKeysCount} (4-Key)`;

      document.getElementById('kpi-pending').textContent = pendingAck;

      const deptOrder = ['Surveillance', 'Finance', 'Audit', 'Treasury', 'General Affairs', 'HR', 'Unassigned'];
      const deptCounts = {};
      deptOrder.forEach(d => deptCounts[d] = 0);
      employees.forEach(e => {
        const d = e.dept || 'Unassigned';
        deptCounts[d] = (deptCounts[d] || 0) + 1;
      });

      const deptContainer = document.getElementById('chart-departments');
      const activeDeptFilter = document.getElementById('filter-dept').value;

      deptContainer.innerHTML = Object.entries(deptCounts)
        .sort((a, b) => b[1] - a[1])
        .map(([dept, count]) => {
          const pct = total > 0 ? ((count / total) * 100).toFixed(1) : 0;
          const barColor = DEPT_BAR_VARS[dept] || 'var(--bar-dept-1)';
          const isSelected = activeDeptFilter === dept;
          return `
            <button type="button" data-dept-bar="${escapeHTML(dept)}" class="w-full text-left group p-1.5 -mx-1.5 rounded-xl transition cursor-pointer ${isSelected ? 'exec-bar-selected' : 'hover:opacity-90'}">
              <div class="flex items-center justify-between text-xs mb-1">
                <span class="font-semibold exec-title flex items-center gap-1.5">
                  ${escapeHTML(dept)}
                  ${isSelected ? '<span class="text-[10px] font-bold uppercase exec-link">(Filtered)</span>' : ''}
                </span>
                <span class="font-bold exec-title">${count} <span class="exec-muted font-normal">(${pct}%)</span></span>
              </div>
              <div class="w-full h-2.5 rounded-full exec-subtle overflow-hidden">
                <div class="h-full rounded-full transition-all duration-500" style="width: ${pct}%; background-color: ${barColor};"></div>
              </div>
            </button>
          `;
        }).join('');

      deptContainer.querySelectorAll('[data-dept-bar]').forEach(btn => {
        btn.addEventListener('click', () => {
          const dept = btn.getAttribute('data-dept-bar');
          const select = document.getElementById('filter-dept');
          select.value = select.value === dept ? 'ALL' : dept;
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

      const propContainer = document.getElementById('chart-properties');
      const activePropFilter = document.getElementById('filter-property').value;

      propContainer.innerHTML = Object.entries(propCounts)
        .filter(([prop, count]) => prop !== 'Other' || count > 0)
        .sort((a, b) => b[1] - a[1])
        .map(([prop, count]) => {
          const pct = total > 0 ? ((count / total) * 100).toFixed(1) : 0;
          const barColor = PROPERTY_BAR_VARS[prop] || 'var(--bar-prop-4)';
          const isSelected = activePropFilter === prop;
          return `
            <button type="button" data-prop-bar="${escapeHTML(prop)}" class="w-full text-left group p-1.5 -mx-1.5 rounded-xl transition cursor-pointer ${isSelected ? 'exec-bar-selected' : 'hover:opacity-90'}">
              <div class="flex items-center justify-between text-xs mb-1">
                <span class="font-semibold exec-title flex items-center gap-1.5">
                  ${escapeHTML(prop)}
                  ${isSelected ? '<span class="text-[10px] font-bold uppercase exec-link">(Filtered)</span>' : ''}
                </span>
                <span class="font-bold exec-title">${count} <span class="exec-muted font-normal">(${pct}%)</span></span>
              </div>
              <div class="w-full h-2.5 rounded-full exec-subtle overflow-hidden">
                <div class="h-full rounded-full transition-all duration-500" style="width: ${pct}%; background-color: ${barColor};"></div>
              </div>
            </button>
          `;
        }).join('');

      propContainer.querySelectorAll('[data-prop-bar]').forEach(btn => {
        btn.addEventListener('click', () => {
          const prop = btn.getAttribute('data-prop-bar');
          const select = document.getElementById('filter-property');
          select.value = select.value === prop ? 'ALL' : prop;
          applyFiltersAndRender();
        });
      });

      const femaleCount = employees.filter(e => (e.gender || '').toLowerCase() === 'female').length;
      const maleCount = employees.filter(e => (e.gender || '').toLowerCase() === 'male').length;
      const femalePct = total > 0 ? ((femaleCount / total) * 100).toFixed(1) : 0;
      const malePct = total > 0 ? ((maleCount / total) * 100).toFixed(1) : 0;

      document.getElementById('gender-legend').innerHTML = `
        <span class="flex items-center gap-1.5" style="color: var(--gender-female);">
          <span class="w-2.5 h-2.5 rounded-full" style="background-color: var(--gender-female);"></span> Female: ${femaleCount} (${femalePct}%)
        </span>
        <span class="flex items-center gap-1.5" style="color: var(--gender-male);">
          <span class="w-2.5 h-2.5 rounded-full" style="background-color: var(--gender-male);"></span> Male: ${maleCount} (${malePct}%)
        </span>
      `;
      document.getElementById('gender-bar-female').style.width = `${femalePct}%`;
      document.getElementById('gender-bar-male').style.width = `${malePct}%`;
    }

    function applyFiltersAndRender() {
      const search = document.getElementById('filter-search').value.trim().toLowerCase();
      const dept = document.getElementById('filter-dept').value;
      const prop = document.getElementById('filter-property').value;
      const ackFilter = document.getElementById('filter-ack').value;

      const hasActiveFilter = search !== '' || dept !== 'ALL' || prop !== 'ALL' || ackFilter !== 'ALL';
      document.getElementById('active-filter-badge').classList.toggle('hidden', !hasActiveFilter);

      filteredEmployees = employees.filter(emp => {
        if (dept !== 'ALL' && emp.dept !== dept) return false;
        if (prop !== 'ALL') {
          const info = parsePropertyInfo(emp.address);
          if (info.property !== prop) return false;
        }
        if (ackFilter === 'PENDING' && !isAckPending(emp.ack)) return false;
        if (ackFilter === 'COMPLETED' && isAckPending(emp.ack)) return false;

        if (search) {
          const haystack = [
            emp.id,
            emp.firstName,
            emp.middleName,
            emp.lastName,
            emp.nickName,
            emp.dept,
            emp.pos,
            emp.address,
            emp.items,
            emp.ack,
            emp.notes
          ].join(' ').toLowerCase();
          if (!haystack.includes(search)) return false;
        }
        return true;
      });

      filteredEmployees.sort((a, b) => {
        let valA, valB;
        switch (sortField) {
          case 'id':
            valA = a.id || 'ZZZ';
            valB = b.id || 'ZZZ';
            break;
          case 'name':
            valA = `${a.lastName} ${a.firstName}`.toLowerCase();
            valB = `${b.lastName} ${b.firstName}`.toLowerCase();
            break;
          case 'dept':
            valA = `${a.dept} ${a.pos}`.toLowerCase();
            valB = `${b.dept} ${b.pos}`.toLowerCase();
            break;
          case 'property':
            valA = a.address.toLowerCase();
            valB = b.address.toLowerCase();
            break;
          case 'movedIn':
            valA = a.movedIn || '';
            valB = b.movedIn || '';
            break;
          case 'items':
            valA = a.items.toLowerCase();
            valB = b.items.toLowerCase();
            break;
          case 'ack':
            valA = isAckPending(a.ack) ? '1_pending' : '0_' + a.ack.toLowerCase();
            valB = isAckPending(b.ack) ? '1_pending' : '0_' + b.ack.toLowerCase();
            break;
          default:
            valA = a.no;
            valB = b.no;
        }
        if (valA < valB) return sortAsc ? -1 : 1;
        if (valA > valB) return sortAsc ? 1 : -1;
        return 0;
      });

      document.getElementById('showing-count').textContent = filteredEmployees.length;
      document.getElementById('total-count-label').textContent = employees.length;

      renderTable();
      renderAnalytics();
    }

    function renderTable() {
      const tbody = document.getElementById('masterlist-tbody');
      const emptyState = document.getElementById('empty-state');

      if (filteredEmployees.length === 0) {
        tbody.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');

      tbody.innerHTML = filteredEmployees.map(emp => {
        const fullName = getFullName(emp);
        const propInfo = parsePropertyInfo(emp.address);
        const pending = isAckPending(emp.ack);
        const isFourKeys = emp.items === 'Received all 4 Keys';
        const isThreeKeys = emp.items === 'Received all 3 Keys';
        const avatarBg = emp.gender === 'Female' ? 'var(--gender-female)' : 'var(--gender-male)';

        return `
          <tr data-emp-no="${emp.no}" class="exec-row transition cursor-pointer group">
            <td class="py-3.5 px-4 whitespace-nowrap">
              ${emp.id
                ? `<span class="inline-flex items-center px-2.5 py-1 rounded-lg exec-subtle exec-title font-mono text-xs font-bold">${escapeHTML(emp.id)}</span>`
                : `<span class="inline-flex items-center px-2 py-0.5 rounded-md border text-[11px] font-medium" style="background-color: var(--warn-soft); color: var(--warn-text); border-color: var(--warn-border);">ID Pending</span>`
              }
            </td>
            <td class="py-3.5 px-4">
              <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl text-white flex items-center justify-center text-xs font-bold shrink-0" style="background-color: ${avatarBg};">
                  ${escapeHTML(getInitials(emp))}
                </div>
                <div>
                  <div class="font-semibold exec-title">${escapeHTML(fullName)}</div>
                  <div class="text-xs exec-muted">
                    ${emp.nickName ? `Nickname: <span class="font-medium" style="color: var(--text-primary);">${escapeHTML(emp.nickName)}</span> • ` : ''}${escapeHTML(emp.gender)}
                  </div>
                </div>
              </div>
            </td>
            <td class="py-3.5 px-4">
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold border exec-accent-pill">
                ${escapeHTML(emp.dept)}
              </span>
              <div class="text-xs exec-muted mt-1">${escapeHTML(emp.pos)}</div>
            </td>
            <td class="py-3.5 px-4">
              <div class="font-semibold exec-title text-xs sm:text-sm">${escapeHTML(propInfo.property)}</div>
              <div class="text-xs exec-muted mt-0.5">${escapeHTML(propInfo.unit)}</div>
            </td>
            <td class="py-3.5 px-4 whitespace-nowrap text-xs font-medium exec-muted">
              ${escapeHTML(emp.movedIn || '—')}
            </td>
            <td class="py-3.5 px-4 whitespace-nowrap">
              ${isFourKeys
                ? `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg border text-xs font-semibold" style="background-color: var(--success-soft); color: var(--success-text); border-color: var(--success-border);">
                    <span class="w-1.5 h-1.5 rounded-full" style="background-color: var(--success-text);"></span> All 4 Keys
                   </span>`
                : isThreeKeys
                  ? `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg border text-xs font-semibold" style="background-color: var(--info-soft); color: var(--info-text); border-color: var(--info-border);">
                      <span class="w-1.5 h-1.5 rounded-full" style="background-color: var(--info-text);"></span> All 3 Keys
                     </span>`
                  : `<span class="inline-flex items-center px-2.5 py-1 rounded-lg exec-subtle exec-muted text-xs font-medium">${escapeHTML(emp.items)}</span>`
              }
              ${emp.asset && emp.asset !== 'None/ Not Specified'
                ? `<div class="text-[11px] font-semibold exec-link mt-1">+ ${escapeHTML(emp.asset)}</div>`
                : ''
              }
            </td>
            <td class="py-3.5 px-4 whitespace-nowrap">
              ${pending
                ? `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full border text-xs font-semibold" style="background-color: var(--warn-soft); color: var(--warn-text); border-color: var(--warn-border);">
                    <span class="w-1.5 h-1.5 rounded-full" style="background-color: var(--warn-text);"></span> Pending
                   </span>`
                : `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full border text-xs font-semibold max-w-[180px] truncate" style="background-color: var(--success-soft); color: var(--success-text); border-color: var(--success-border);" title="${escapeHTML(emp.ack)}">
                    <span class="w-1.5 h-1.5 rounded-full shrink-0" style="background-color: var(--success-text);"></span>
                    <span class="truncate">${escapeHTML(emp.ack)}</span>
                   </span>`
              }
            </td>
            <td class="py-3.5 px-4 text-right whitespace-nowrap">
              <button type="button" data-edit-no="${emp.no}" class="px-3 py-1.5 rounded-lg border exec-btn-secondary text-xs font-semibold transition cursor-pointer">
                Edit
              </button>
            </td>
          </tr>
        `;
      }).join('');

      tbody.querySelectorAll('tr[data-emp-no]').forEach(row => {
        row.addEventListener('click', (e) => {
          if (e.target.closest('button[data-edit-no]')) return;
          const empNo = Number(row.getAttribute('data-emp-no'));
          openProfileDrawer(empNo);
        });
      });

      tbody.querySelectorAll('button[data-edit-no]').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          openProfileDrawer(Number(btn.getAttribute('data-edit-no')));
        });
      });
    }

    function openProfileDrawer(empNo) {
      const emp = employees.find(e => e.no === empNo);
      if (!emp) return;
      activeEditNo = empNo;

      const avatarBg = emp.gender === 'Female' ? 'var(--gender-female)' : 'var(--gender-male)';
      document.getElementById('drawer-emp-id').textContent = emp.id || 'NO ID ASSIGNED';
      document.getElementById('drawer-avatar').textContent = getInitials(emp);
      document.getElementById('drawer-avatar').style.backgroundColor = avatarBg;
      document.getElementById('drawer-fullname').textContent = getFullName(emp) || 'Unnamed Employee';
      document.getElementById('drawer-nickname').innerHTML = `Nickname: <span class="font-semibold" style="color: var(--text-primary);">${escapeHTML(emp.nickName || 'None')}</span> • <span>${escapeHTML(emp.gender)}</span>`;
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

      const backdrop = document.getElementById('profile-drawer-backdrop');
      const drawer = document.getElementById('profile-drawer');
      backdrop.classList.remove('hidden');
      requestAnimationFrame(() => {
        drawer.classList.remove('translate-x-full');
      });
    }

    function closeProfileDrawer() {
      const backdrop = document.getElementById('profile-drawer-backdrop');
      const drawer = document.getElementById('profile-drawer');
      drawer.classList.add('translate-x-full');
      setTimeout(() => {
        backdrop.classList.add('hidden');
        activeEditNo = null;
      }, 280);
    }

    function saveProfileDrawerChanges() {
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
      closeProfileDrawer();
      showToast(`Saved profile for ${getFullName(employees[idx]) || employees[idx].id || 'Employee'}`);
    }

    function deleteActiveEmployee() {
      if (activeEditNo === null) return;
      const emp = employees.find(e => e.no === activeEditNo);
      if (!emp) return;
      const label = getFullName(emp) || emp.id || `Record #${emp.no}`;
      openConfirmModal(
        'Delete Employee Record',
        `Remove ${label} from the masterlist? You can restore original data anytime using Reset Data.`,
        () => {
          employees = employees.filter(e => e.no !== activeEditNo);
          saveEmployees();
          populateDepartmentDropdown();
          applyFiltersAndRender();
          closeProfileDrawer();
          showToast(`Deleted ${label}`, 'info');
        }
      );
    }

    function openAddModal() {
      const maxNum = employees.reduce((max, e) => {
        const m = (e.id || '').match(/K-(\d+)/i);
        return m ? Math.max(max, parseInt(m[1], 10)) : max;
      }, 65);
      document.getElementById('new-id').value = `K-${String(maxNum + 1).padStart(4, '0')}`;
      document.getElementById('add-modal-backdrop').classList.remove('hidden');
    }

    function closeAddModal() {
      document.getElementById('add-modal-backdrop').classList.add('hidden');
      document.getElementById('add-employee-form').reset();
    }

    function handleAddEmployee(e) {
      e.preventDefault();
      const nextNo = employees.reduce((max, item) => Math.max(max, Number(item.no) || 0), 0) + 1;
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
      showToast(`Added ${getFullName(newEmp)} (${newEmp.id}) to Masterlist`);
    }

    function normalizeImportedRows(rows) {
      const parsed = [];
      rows.forEach((raw, index) => {
        const keys = Object.keys(raw);
        const getCol = (...candidates) => {
          for (const c of candidates) {
            const found = keys.find(k => k.toLowerCase().replace(/[^a-z0-9]/g, '').includes(c.toLowerCase().replace(/[^a-z0-9]/g, '')));
            if (found && raw[found] !== undefined && raw[found] !== null && String(raw[found]).trim() !== '') {
              return String(raw[found]).trim();
            }
          }
          return '';
        };

        const id = getCol('Employee ID', 'id', 'empid');
        const lastName = getCol('Last Name', 'lastname', 'surname');
        const firstName = getCol('First Name', 'firstname', 'givenname');
        const middleName = getCol('Middle Name', 'middlename');
        const nickName = getCol('Nick Name', 'nickname');
        if (!id && !lastName && !firstName) return;
        if (id.toLowerCase() === 'employee id' || lastName.toLowerCase() === 'last name') return;

        const rawNo = parseInt(getCol('No.', 'no'), 10);
        parsed.push({
          no: Number.isFinite(rawNo) ? rawNo : index + 1,
          id,
          lastName,
          firstName,
          middleName,
          nickName,
          gender: getCol('Gender') || 'Female',
          dept: getCol('Department', 'dept') || 'Unassigned',
          pos: getCol('Position', 'pos', 'role') || 'Not Specified',
          accomStatus: getCol('Accommodation Status', 'accomstatus') || 'Inside Accom',
          movedIn: getCol('Moved-In Date', 'movedin', 'date').slice(0, 10),
          address: getCol('Accommodation Address', 'address') || 'Santa Ana, 3514 Cagayan',
          items: getCol('Items Received during Onboarding', 'Items Received', 'items', 'keys') || 'None/ Not Specified',
          asset: getCol('Asset Received', 'asset') || 'None/ Not Specified',
          ack: getCol('Signed Onboarding Acknowledgement', 'Acknowledgement', 'ack') || 'Pending',
          notes: getCol('Notes', 'Remarks', 'notes') || ''
        });
      });
      return parsed;
    }

    function handleImportFile(event) {
      const file = event.target.files && event.target.files[0];
      event.target.value = '';
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          if (typeof XLSX === 'undefined') {
            showToast('Spreadsheet parser library did not load', 'info');
            return;
          }
          const data = new Uint8Array(e.target.result);
          const workbook = XLSX.read(data, { type: 'array' });
          const sheetName = workbook.SheetNames.includes('Masterlist') ? 'Masterlist' : workbook.SheetNames[0];
          const sheet = workbook.Sheets[sheetName];
          const rawRows = XLSX.utils.sheet_to_json(sheet, { defval: '' });
          const imported = normalizeImportedRows(rawRows);
          if (imported.length === 0) {
            showToast('No valid employee rows found in file', 'info');
            return;
          }
          employees = imported;
          saveEmployees();
          populateDepartmentDropdown();
          clearAllFilters();
          showToast(`Imported ${imported.length} employee records from ${file.name}`);
        } catch (err) {
          console.error(err);
          showToast('Could not parse file. Check format and try again.', 'info');
        }
      };
      reader.readAsArrayBuffer(file);
    }

    function exportToCSV() {
      const headers = [
        'No.', 'Employee ID', 'Last Name', 'First Name', 'Middle Name', 'Nick Name',
        'Gender', 'Department', 'Position', 'Accommodation Status', 'Moved-In Date',
        'Accommodation Address', 'Items Received during Onboarding', 'Asset Received',
        'Signed Onboarding Acknowledgement', 'Notes'
      ];

      const escapeCSV = (val) => {
        const str = String(val ?? '');
        if (str.includes(',') || str.includes('"') || str.includes('\n')) {
          return `"${str.replace(/"/g, '""')}"`;
        }
        return str;
      };

      const rows = filteredEmployees.map(e => [
        e.no, e.id, e.lastName, e.firstName, e.middleName, e.nickName,
        e.gender, e.dept, e.pos, e.accomStatus, e.movedIn,
        e.address, e.items, e.asset, e.ack, e.notes || ''
      ].map(escapeCSV).join(','));

      const csvContent = '\uFEFF' + [headers.join(','), ...rows].join('\n');
      const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.setAttribute('download', `KUI_4_Employee_Masterlist_${new Date().toISOString().slice(0, 10)}.csv`);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
      showToast(`Exported ${filteredEmployees.length} records to CSV`);
    }

    function clearAllFilters() {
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

      document.getElementById('theme-switcher').addEventListener('change', (e) => {
        applyTheme(e.target.value);
      });

      document.getElementById('btn-import-file').addEventListener('click', () => {
        document.getElementById('file-import-input').click();
      });
      document.getElementById('file-import-input').addEventListener('change', handleImportFile);

      document.getElementById('filter-search').addEventListener('input', applyFiltersAndRender);
      document.getElementById('filter-dept').addEventListener('change', applyFiltersAndRender);
      document.getElementById('filter-property').addEventListener('change', applyFiltersAndRender);
      document.getElementById('filter-ack').addEventListener('change', applyFiltersAndRender);
      document.getElementById('btn-clear-filters').addEventListener('click', clearAllFilters);
      document.getElementById('btn-empty-reset').addEventListener('click', clearAllFilters);

      document.querySelectorAll('th[data-sort]').forEach(th => {
        th.addEventListener('click', () => {
          const field = th.getAttribute('data-sort');
          if (sortField === field) {
            sortAsc = !sortAsc;
          } else {
            sortField = field;
            sortAsc = true;
          }
          document.querySelectorAll('.sort-indicator').forEach(el => el.textContent = '↕');
          th.querySelector('.sort-indicator').textContent = sortAsc ? '↑' : '↓';
          applyFiltersAndRender();
        });
      });

      document.getElementById('btn-close-drawer').addEventListener('click', closeProfileDrawer);
      document.getElementById('btn-drawer-cancel').addEventListener('click', closeProfileDrawer);
      document.getElementById('profile-drawer-backdrop').addEventListener('click', closeProfileDrawer);
      document.getElementById('btn-drawer-save').addEventListener('click', saveProfileDrawerChanges);
      document.getElementById('btn-delete-employee').addEventListener('click', deleteActiveEmployee);

      document.getElementById('btn-open-add').addEventListener('click', openAddModal);
      document.getElementById('btn-close-add').addEventListener('click', closeAddModal);
      document.getElementById('btn-cancel-add').addEventListener('click', closeAddModal);
      document.getElementById('add-employee-form').addEventListener('submit', handleAddEmployee);

      document.getElementById('btn-confirm-cancel').addEventListener('click', closeConfirmModal);
      document.getElementById('btn-confirm-ok').addEventListener('click', () => {
        if (typeof confirmCallback === 'function') confirmCallback();
        closeConfirmModal();
      });

      document.getElementById('btn-export-csv').addEventListener('click', exportToCSV);
      document.getElementById('btn-reset-demo').addEventListener('click', () => {
        openConfirmModal(
          'Reset Masterlist Data',
          'Restore the masterlist back to the 67 records from KUI_4_Masterlist_Summary_Enhanced (2).xlsx? Unexported local edits will be cleared.',
          () => {
            localStorage.removeItem(STORAGE_KEY);
            employees = INITIAL_EMPLOYEES.map(emp => ({ ...emp, notes: '' }));
            populateDepartmentDropdown();
            clearAllFilters();
            showToast('Restored original 67 masterlist records', 'info');
          }
        );
      });

      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          closeConfirmModal();
          closeProfileDrawer();
          closeAddModal();
        }
      });
    });
  </script>
</body>
</html>

