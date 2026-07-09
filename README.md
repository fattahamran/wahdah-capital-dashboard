
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>WAHDAH Capital Admin</title>
    <style>
      :root {
        --bg: #eef1f6;
        --panel: #ffffff;
        --panel-2: #f9fafb;
        --ink: #17202a;
        --muted: #64748b;
        --soft: #e5e7eb;
        --brand: #243b93;
        --brand-2: #3159c9;
        --warn: #b45309;
        --danger: #b91c1c;
        --good: #15803d;
        --dark: #101a3a;
        --shadow: 0 16px 40px rgba(15, 23, 42, 0.08);
        --radius: 8px;
      }

      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        min-height: 100vh;
        font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif;
        color: var(--ink);
        background: var(--bg);
      }

      button,
      input,
      select {
        font: inherit;
      }

      button {
        cursor: pointer;
      }

      .app {
        min-height: 100vh;
        display: grid;
        grid-template-columns: 248px minmax(0, 1fr);
      }

      .sidebar {
        position: sticky;
        top: 0;
        height: 100vh;
        background: #101a3a;
        color: #f8fafc;
        display: flex;
        flex-direction: column;
        border-right: 1px solid rgba(255, 255, 255, 0.08);
      }

      .brand {
        height: 76px;
        display: flex;
        align-items: center;
        gap: 12px;
        padding: 0 18px;
        border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      }

      .mark {
        width: 42px;
        height: 42px;
        border-radius: 8px;
        display: grid;
        place-items: center;
        font-weight: 900;
        background: linear-gradient(135deg, #f8fafc, #dbeafe);
        color: #243b93;
      }

      .brand strong {
        display: block;
        line-height: 1.1;
        font-size: 17px;
      }

      .brand span {
        display: block;
        margin-top: 3px;
        color: #94a3b8;
        font-size: 12px;
      }

      .nav {
        padding: 14px 10px;
        display: grid;
        gap: 6px;
      }

      .nav button {
        min-height: 42px;
        width: 100%;
        border: 0;
        border-radius: 7px;
        display: grid;
        grid-template-columns: 28px minmax(0, 1fr) auto;
        align-items: center;
        gap: 8px;
        padding: 0 10px;
        text-align: left;
        background: transparent;
        color: #cbd5e1;
      }

      .nav button:hover,
      .nav button.active {
        background: rgba(255, 255, 255, 0.1);
        color: #ffffff;
      }

      .nav .count {
        min-width: 25px;
        height: 22px;
        display: grid;
        place-items: center;
        border-radius: 999px;
        color: #e0f2fe;
        background: rgba(37, 99, 235, 0.35);
        font-size: 12px;
        font-weight: 800;
      }

      .sidebar-foot {
        margin-top: auto;
        padding: 14px;
        border-top: 1px solid rgba(255, 255, 255, 0.08);
        color: #cbd5e1;
        font-size: 12px;
        line-height: 1.5;
      }

      .main {
        min-width: 0;
      }

      .topbar {
        position: sticky;
        top: 0;
        z-index: 10;
        min-height: 76px;
        display: grid;
        grid-template-columns: minmax(0, 1fr) auto;
        align-items: center;
        gap: 16px;
        padding: 14px clamp(16px, 3vw, 34px);
        background: #243b93;
        backdrop-filter: blur(12px);
        border-bottom: 1px solid rgba(15, 23, 42, 0.16);
        box-shadow: 0 8px 26px rgba(16, 26, 58, 0.16);
      }

      .title h1 {
        margin: 0;
        font-size: clamp(24px, 3vw, 34px);
        line-height: 1.08;
        letter-spacing: 0;
        color: #ffffff;
      }

      .title p {
        margin: 5px 0 0;
        color: #dbeafe;
        font-size: 14px;
      }

      .top-actions {
        display: flex;
        align-items: center;
        gap: 9px;
        flex-wrap: wrap;
        justify-content: flex-end;
      }

      .btn {
        min-height: 38px;
        border: 1px solid var(--soft);
        border-radius: 7px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        padding: 0 12px;
        color: var(--ink);
        background: #ffffff;
        font-weight: 800;
        white-space: nowrap;
      }

      .btn.primary {
        border-color: var(--brand);
        color: #ffffff;
        background: var(--brand);
      }

      .topbar .btn {
        border-color: rgba(255, 255, 255, 0.24);
        color: #ffffff;
        background: rgba(255, 255, 255, 0.12);
      }

      .topbar .btn.primary {
        border-color: #e11d48;
        background: #dc2626;
      }

      .btn.danger {
        border-color: #fecaca;
        color: var(--danger);
        background: #fff7f7;
      }

      .iconbtn {
        width: 38px;
        height: 38px;
        border: 1px solid var(--soft);
        border-radius: 7px;
        display: grid;
        place-items: center;
        background: #fff;
        color: var(--ink);
        font-weight: 900;
      }

      .content {
        padding: 22px clamp(16px, 3vw, 34px) 36px;
      }

      .view {
        display: none;
      }

      .view.active {
        display: block;
      }

      .grid {
        display: grid;
        gap: 14px;
      }

      .kpis {
        grid-template-columns: repeat(4, minmax(0, 1fr));
      }

      .card {
        border: 1px solid var(--soft);
        border-radius: var(--radius);
        background: var(--panel);
        box-shadow: 0 1px 0 rgba(15, 23, 42, 0.02);
        overflow: hidden;
      }

      .kpi {
        min-height: 126px;
        padding: 16px;
        display: grid;
        gap: 12px;
      }

      .kpi-top {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 10px;
      }

      .kpi-label {
        color: var(--muted);
        font-size: 13px;
        font-weight: 800;
      }

      .chip,
      .status {
        min-height: 24px;
        border-radius: 999px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        padding: 0 9px;
        font-size: 12px;
        font-weight: 900;
        white-space: nowrap;
      }

      .chip {
        color: #243b93;
        background: #dbeafe;
      }

      .chip.blue {
        color: #1d4ed8;
        background: #dbeafe;
      }

      .chip.warn {
        color: var(--warn);
        background: #fef3c7;
      }

      .chip.danger {
        color: var(--danger);
        background: #fee2e2;
      }

      .kpi-value {
        font-size: 32px;
        line-height: 1;
        font-weight: 950;
      }

      .kpi-note {
        color: var(--muted);
        font-size: 13px;
      }

      .command-hero {
        border-radius: 8px;
        padding: 18px;
        color: #ffffff;
        background:
          linear-gradient(100deg, rgba(16, 26, 58, 0.95), rgba(36, 59, 147, 0.9)),
          radial-gradient(circle at 88% 18%, rgba(255, 255, 255, 0.28), transparent 20%);
        box-shadow: 0 18px 44px rgba(16, 26, 58, 0.16);
      }

      .command-hero-top {
        display: flex;
        align-items: start;
        justify-content: space-between;
        gap: 18px;
        margin-bottom: 18px;
      }

      .command-hero h2 {
        margin: 0;
        font-size: clamp(22px, 3vw, 34px);
        line-height: 1.05;
      }

      .command-hero p {
        margin: 7px 0 0;
        color: #dbeafe;
        font-size: 14px;
      }

      .command-grid {
        display: grid;
        grid-template-columns: repeat(4, minmax(0, 1fr));
        gap: 12px;
      }

      .command-metric {
        min-height: 118px;
        border: 1px solid rgba(255, 255, 255, 0.16);
        border-radius: 8px;
        padding: 14px;
        background: rgba(255, 255, 255, 0.1);
        backdrop-filter: blur(8px);
      }

      .command-metric span {
        display: block;
        color: #bfdbfe;
        font-size: 12px;
        font-weight: 900;
        text-transform: uppercase;
      }

      .command-metric strong {
        display: block;
        margin-top: 10px;
        font-size: 30px;
        line-height: 1;
      }

      .command-metric small {
        display: block;
        margin-top: 10px;
        color: #e0e7ff;
        font-size: 12px;
        font-weight: 700;
      }

      .dashboard-grid {
        margin-top: 14px;
        display: grid;
        grid-template-columns: minmax(0, 1fr) 360px;
        gap: 14px;
        align-items: start;
      }

      .ops-grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 10px;
      }

      .ops-tile {
        min-height: 92px;
        border: 1px solid var(--soft);
        border-radius: 8px;
        padding: 12px;
        background: #ffffff;
      }

      .ops-tile span {
        color: var(--muted);
        font-size: 12px;
        font-weight: 900;
      }

      .ops-tile strong {
        display: block;
        margin-top: 8px;
        font-size: 25px;
      }

      .ops-tile small {
        color: var(--muted);
        font-weight: 700;
      }

      .action-stack,
      .activity-stack,
      .location-stack {
        display: grid;
        gap: 10px;
      }

      .action-card {
        border: 1px solid var(--soft);
        border-radius: 8px;
        padding: 10px;
        display: grid;
        grid-template-columns: 6px 70px minmax(0, 1fr) auto;
        gap: 10px;
        align-items: center;
        background: #ffffff;
      }

      .action-count {
        min-height: 52px;
        border-radius: 8px;
        display: grid;
        place-items: center;
        color: var(--action-color, #243b93);
        background: var(--action-bg, #dbeafe);
      }

      .action-count strong {
        display: block;
        font-size: 25px;
        line-height: 1;
        font-weight: 950;
      }

      .action-count span {
        display: block;
        margin-top: 2px;
        font-size: 10px;
        font-weight: 950;
        text-transform: uppercase;
      }

      .priority {
        width: 6px;
        height: 100%;
        min-height: 46px;
        border-radius: 999px;
        background: var(--priority, #2563eb);
      }

      .action-title {
        font-weight: 950;
        font-size: 14px;
      }

      .action-copy {
        margin-top: 3px;
        color: var(--muted);
        font-size: 12px;
        font-weight: 700;
        line-height: 1.35;
      }

      .dashboard-band {
        margin-top: 14px;
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 14px;
        align-items: start;
      }

      .location-row,
      .activity-row {
        border: 1px solid var(--soft);
        border-radius: 8px;
        padding: 11px;
        background: #ffffff;
      }

      .location-row {
        display: grid;
        grid-template-columns: 34px minmax(0, 1fr) auto;
        gap: 12px;
        align-items: center;
        text-align: left;
        min-height: 86px;
        transition: border-color 160ms ease, box-shadow 160ms ease, transform 160ms ease;
      }

      .location-row:hover {
        border-color: #bfdbfe;
        box-shadow: 0 10px 24px rgba(36, 59, 147, 0.08);
        transform: translateY(-1px);
      }

      .location-icon {
        width: 34px;
        height: 34px;
        border-radius: 8px;
        display: grid;
        place-items: center;
        color: #243b93;
        background: #dbeafe;
        font-size: 13px;
        font-weight: 950;
      }

      .location-main {
        min-width: 0;
      }

      .location-title {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 10px;
      }

      .location-title strong {
        min-width: 0;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
      }

      .location-percent {
        color: #243b93;
        font-weight: 950;
        white-space: nowrap;
      }

      .location-detail {
        margin-top: 6px;
        color: var(--muted);
        font-size: 12px;
        font-weight: 800;
      }

      .location-row .bar {
        margin-top: 8px;
        height: 7px;
      }

      .location-action {
        min-width: 102px;
        min-height: 32px;
        border-radius: 999px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        padding: 0 12px;
        color: #1e3a8a;
        background: #dbeafe;
        font-size: 12px;
        font-weight: 950;
        white-space: nowrap;
      }

      .location-row strong,
      .activity-row strong {
        display: block;
      }

      .activity-row span {
        display: block;
        margin-top: 4px;
        color: var(--muted);
        font-size: 12px;
        font-weight: 700;
      }

      .profit-line {
        display: grid;
        gap: 12px;
      }

      .profit-line .metric {
        padding-bottom: 10px;
        border-bottom: 1px solid #eef2f7;
      }

      .main-grid {
        margin-top: 14px;
        display: grid;
        grid-template-columns: minmax(0, 1.35fr) minmax(320px, 0.65fr);
        gap: 14px;
      }

      .section-head {
        min-height: 56px;
        padding: 13px 15px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 14px;
        border-bottom: 1px solid var(--soft);
      }

      .section-head h2 {
        margin: 0;
        font-size: 17px;
      }

      .section-head p {
        margin: 3px 0 0;
        color: var(--muted);
        font-size: 13px;
      }

      .section-body {
        padding: 15px;
      }

      .toolbar {
        display: flex;
        align-items: center;
        gap: 9px;
        flex-wrap: wrap;
        margin-bottom: 14px;
      }

      .searchbox,
      select {
        height: 38px;
        border: 1px solid var(--soft);
        border-radius: 7px;
        padding: 0 11px;
        color: var(--ink);
        background: #fff;
      }

      .searchbox {
        min-width: min(310px, 100%);
        flex: 1;
      }

      table {
        width: 100%;
        border-collapse: collapse;
      }

      .table-wrap {
        max-width: 100%;
        overflow-x: auto;
      }

      th,
      td {
        padding: 12px 10px;
        border-bottom: 1px solid #eef2f7;
        text-align: left;
        vertical-align: middle;
        font-size: 13px;
      }

      th {
        color: var(--muted);
        font-size: 12px;
        text-transform: uppercase;
        letter-spacing: 0;
        background: #fafafa;
      }

      .dashboard-table {
        min-width: 720px;
      }

      .dashboard-table th,
      .dashboard-table td {
        padding: 10px 8px;
      }

      .dashboard-table .vehicle-cell {
        min-width: 230px;
      }

      tr.clickable {
        cursor: pointer;
      }

      tr.clickable:hover {
        background: #f8fafc;
      }

      .vehicle-cell {
        display: flex;
        align-items: center;
        gap: 10px;
        min-width: 270px;
      }

      .car-thumb {
        width: 82px;
        height: 54px;
        border-radius: 7px;
        position: relative;
        overflow: hidden;
        flex: 0 0 auto;
        background:
          radial-gradient(circle at 76% 24%, rgba(255,255,255,0.58), transparent 18%),
          linear-gradient(160deg, rgba(255,255,255,0.22), rgba(255,255,255,0) 52%),
          var(--accent, #0f766e);
        box-shadow: inset 0 -14px 26px rgba(15, 23, 42, 0.18);
      }

      .car-thumb.photo {
        display: block;
        object-fit: contain;
        object-position: center;
        padding: 3px;
        background: #ffffff;
        box-shadow: 0 1px 4px rgba(15, 23, 42, 0.14);
      }

      .car-thumb.photo::before,
      .car-thumb.photo::after {
        display: none;
      }

      .car-thumb::before {
        content: "";
        position: absolute;
        left: 12px;
        right: 12px;
        bottom: 15px;
        height: 18px;
        border-radius: 16px 18px 8px 8px;
        background: rgba(255, 255, 255, 0.92);
        box-shadow: 0 7px 0 rgba(15, 23, 42, 0.12);
      }

      .car-thumb::after {
        content: "";
        position: absolute;
        left: 24px;
        bottom: 28px;
        width: 34px;
        height: 14px;
        border-radius: 14px 14px 2px 2px;
        background: rgba(219, 234, 254, 0.95);
        border: 3px solid rgba(255, 255, 255, 0.9);
      }

      .wheel {
        position: absolute;
        bottom: 9px;
        width: 11px;
        height: 11px;
        border-radius: 999px;
        background: #111827;
        border: 2px solid #f8fafc;
        z-index: 1;
      }

      .wheel.front {
        right: 17px;
      }

      .wheel.back {
        left: 17px;
      }

      .car-brand {
        position: absolute;
        left: 7px;
        top: 6px;
        z-index: 2;
        color: #ffffff;
        font-size: 10px;
        font-weight: 950;
        text-shadow: 0 1px 2px rgba(15, 23, 42, 0.4);
      }

      .roi-value {
        font-weight: 900;
      }

      .roi-value.negative {
        color: #c5113d;
      }

      .vehicle-name {
        font-weight: 900;
      }

      .vehicle-meta {
        color: var(--muted);
        margin-top: 2px;
        font-size: 12px;
      }

      .bar {
        height: 8px;
        border-radius: 999px;
        background: #e5e7eb;
        overflow: hidden;
      }

      .bar > span {
        display: block;
        height: 100%;
        width: var(--w);
        border-radius: inherit;
        background: var(--c, var(--brand));
      }

      .status.available {
        color: var(--good);
        background: #dcfce7;
      }

      .status.booked {
        color: #1d4ed8;
        background: #dbeafe;
      }

      .status.service {
        color: var(--warn);
        background: #fef3c7;
      }

      .status.sell {
        color: var(--danger);
        background: #fee2e2;
      }

      .status.monitor {
        color: var(--warn);
        background: #fef3c7;
      }

      .band {
        min-width: 74px;
        min-height: 24px;
        border-radius: 999px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        padding: 0 10px;
        font-size: 11px;
        font-weight: 950;
      }

      .band.medium {
        color: #7c4a03;
        background: #f5bf10;
      }

      .band.low {
        color: #8a241a;
        border: 1px solid #d7b0a6;
        background: #fff8f4;
      }

      .band.super-low {
        min-height: 34px;
        color: #ffffff;
        background: #cf3c45;
        line-height: 1.05;
        text-align: center;
      }

      .split {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 14px;
      }

      .mini-list {
        display: grid;
        gap: 10px;
      }

      .mini-item {
        border: 1px solid var(--soft);
        border-radius: 7px;
        padding: 11px;
        display: grid;
        gap: 8px;
        background: #fff;
      }

      .mini-line {
        display: flex;
        justify-content: space-between;
        gap: 10px;
        color: var(--muted);
        font-size: 13px;
      }

      .mini-line strong {
        color: var(--ink);
      }

      .tabs {
        display: flex;
        gap: 6px;
        padding: 6px;
        border: 1px solid var(--soft);
        border-radius: 8px;
        background: #fff;
        flex-wrap: wrap;
      }

      .tab {
        min-height: 34px;
        border: 0;
        border-radius: 6px;
        padding: 0 12px;
        background: transparent;
        color: var(--muted);
        font-weight: 900;
      }

      .tab.active {
        color: #fff;
        background: var(--dark);
      }

      .revenue-card {
        border-color: #d7dce7;
        overflow: hidden;
      }

      .revenue-card .section-head {
        min-height: 92px;
        padding: 18px 22px;
        background: #ffffff;
      }

      .revenue-card .section-head h2 {
        color: #17202a;
        font-size: 26px;
        line-height: 1.1;
      }

      .revenue-card .section-head p {
        margin-top: 7px;
        color: #64748b;
        font-size: 16px;
        font-weight: 650;
      }

      .revenue-card .tabs {
        gap: 10px;
        padding: 7px;
        border-color: #d7dce7;
      }

      .revenue-card .tab {
        min-height: 48px;
        min-width: 114px;
        border-radius: 7px;
        color: #64748b;
        font-size: 20px;
      }

      .revenue-card .tab.active {
        background: #101a3a;
      }

      .chart {
        width: 100%;
        min-height: 430px;
        display: grid;
        gap: 14px;
      }

      .chart-legend {
        display: flex;
        align-items: center;
        gap: 14px;
        flex-wrap: wrap;
        color: #475569;
        font-size: 13px;
        font-weight: 850;
      }

      .legend-key {
        display: inline-flex;
        align-items: center;
        gap: 7px;
      }

      .legend-swatch {
        width: 14px;
        height: 14px;
        border-radius: 4px;
        background: var(--legend);
      }

      .legend-line {
        width: 24px;
        height: 4px;
        border-radius: 999px;
        background: var(--legend);
      }

      .analytics-svg {
        width: 100%;
        height: auto;
        display: block;
        overflow: visible;
      }

      .chart-summary {
        display: grid;
        grid-template-columns: repeat(4, minmax(0, 1fr));
        gap: 12px;
      }

      .chart-summary-card {
        min-height: 84px;
        padding: 14px;
        border: 1px solid #eef2f7;
        border-radius: 8px;
        background: #f8fafc;
      }

      .chart-summary-card span {
        display: block;
        color: #64748b;
        font-size: 12px;
        font-weight: 900;
        text-transform: uppercase;
        letter-spacing: 0;
      }

      .chart-summary-card strong {
        display: block;
        margin-top: 7px;
        color: #17202a;
        font-size: 20px;
      }

      .chart-note {
        border-radius: 8px;
        padding: 14px 16px;
        color: #334155;
        background: #f8fafc;
        font-size: 14px;
        font-weight: 700;
        line-height: 1.55;
      }

      .calendar {
        display: grid;
        grid-template-columns: repeat(7, minmax(0, 1fr));
        gap: 8px;
      }

      .report-shell {
        overflow: hidden;
        border: 1px solid #d7dce7;
        border-radius: 8px;
        background: #ffffff;
      }

      .report-titlebar {
        min-height: 52px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 14px;
        padding: 0 14px;
        color: #ffffff;
        background: #243b93;
      }

      .report-titlebar strong {
        font-size: 15px;
      }

      .report-titlebar span {
        color: #c7d2fe;
        font-size: 12px;
      }

      .report-filters {
        display: grid;
        grid-template-columns: 0.72fr 1.1fr 1.1fr 1fr 1fr 0.7fr 0.8fr 0.8fr auto;
        gap: 7px;
        padding: 10px;
        background: #f5f6fa;
        border-bottom: 1px solid #dfe4ef;
      }

      .report-filters select,
      .report-filters input {
        width: 100%;
        height: 34px;
        border: 1px solid #cdd5e5;
        border-radius: 3px;
        background: #ffffff;
        font-size: 12px;
      }

      .report-meta {
        padding: 9px 12px;
        color: #6b7280;
        background: #ffffff;
        border-bottom: 1px solid #eef2f7;
        font-size: 12px;
        font-weight: 800;
      }

      .occupancy-report table {
        min-width: 1120px;
      }

      .occupancy-report th {
        color: #5874b8;
        background: #ffffff;
        font-size: 11px;
        line-height: 1.15;
        text-transform: none;
      }

      .occupancy-report td {
        color: #4b5563;
        font-size: 12px;
      }

      .occupancy-report tbody tr:nth-child(even) {
        background: #fbfcff;
      }

      .model-link {
        border: 0;
        padding: 0;
        color: #4f75b8;
        background: transparent;
        text-align: left;
        font-weight: 800;
      }

      .numeric-bad {
        color: #b14444;
        font-weight: 900;
      }

      .recommendation {
        color: #c68a12;
        font-weight: 900;
      }

      .recommendation.push {
        color: #a53e3e;
      }

      .drilldown {
        display: grid;
        gap: 28px;
        border-top: 2px solid #d6d9e2;
        padding-top: 26px;
      }

      .drilldown-meta {
        color: #9aa0aa;
        font-size: 18px;
        font-weight: 900;
      }

      .drilldown-kpis {
        display: grid;
        grid-template-columns: repeat(4, minmax(0, 1fr));
        gap: 28px;
      }

      .drilldown-kpi {
        min-height: 150px;
        border: 1px solid #dfe2e8;
        border-radius: 5px;
        padding: 22px;
        background: #ffffff;
        box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
      }

      .drilldown-kpi .label {
        color: #354da4;
        font-size: 18px;
        font-weight: 900;
        text-transform: uppercase;
      }

      .drilldown-kpi .value {
        margin-top: 14px;
        color: #303640;
        font-size: 42px;
        line-height: 1;
        font-weight: 950;
      }

      .drilldown-kpi .note {
        margin-top: 16px;
        color: #9aa0aa;
        font-size: 15px;
        font-weight: 800;
      }

      .drilldown-filters {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 6px;
        flex-wrap: wrap;
      }

      .drilldown-filters select,
      .drilldown-filters input,
      .selected-token {
        height: 42px;
        border: 1px solid #c9cbd2;
        border-radius: 4px;
        background: #ffffff;
        color: #444b55;
        font-size: 18px;
        font-weight: 700;
      }

      .drilldown-filters select,
      .drilldown-filters input {
        min-width: 170px;
        padding: 0 12px;
      }

      .drilldown-filters .wide {
        min-width: 255px;
      }

      .selected-token {
        min-width: 185px;
        display: inline-flex;
        align-items: center;
        justify-content: space-between;
        gap: 10px;
        padding: 0 10px;
      }

      .selected-token span {
        display: inline-flex;
        align-items: center;
        gap: 2px;
        min-height: 28px;
        padding: 0 8px;
        border: 1px solid #aeb4bf;
        border-radius: 5px;
        background: #eeeeee;
      }

      .drilldown-table {
        border: 1px solid #dfe2e8;
        border-radius: 5px;
        background: #ffffff;
        overflow: hidden;
      }

      .drilldown-table table {
        min-width: 1040px;
      }

      .drilldown-table th {
        color: #1e8cf0;
        background: #ffffff;
        font-size: 17px;
        line-height: 1.35;
        text-transform: none;
      }

      .drilldown-table th:first-child,
      .drilldown-table th:nth-child(2),
      .drilldown-table th:nth-child(3) {
        color: #303640;
      }

      .drilldown-table td {
        color: #303640;
        font-size: 17px;
        font-weight: 700;
      }

      .drilldown-table tr {
        border-bottom: 1px solid #e5e7eb;
      }

      .plate-link {
        border: 0;
        padding: 0;
        color: #1e8cf0;
        background: transparent;
        font-size: 17px;
        font-weight: 900;
      }

      .partner {
        margin-top: 8px;
        color: #6f7b88;
        font-size: 15px;
        font-weight: 800;
      }

      .flag {
        display: inline-grid;
        place-items: center;
        width: 16px;
        height: 16px;
        margin-left: 4px;
        border-radius: 2px;
        color: #ffffff;
        background: #354da4;
        font-size: 10px;
        font-weight: 950;
      }

      .util-good {
        color: #43a047 !important;
      }

      .util-bad {
        color: #c5113d !important;
      }

      .util-total {
        color: #f5b400 !important;
      }

      .total-row td {
        border-top: 2px solid #d9d9d9;
        font-weight: 950;
      }

      .day {
        min-height: 96px;
        border: 1px solid var(--soft);
        border-radius: 7px;
        padding: 8px;
        background: #fff;
        display: grid;
        align-content: start;
        gap: 7px;
      }

      .day strong {
        font-size: 12px;
      }

      .day button {
        min-height: 24px;
        border: 0;
        border-radius: 5px;
        color: #0f172a;
        background: #e0f2fe;
        font-size: 11px;
        font-weight: 900;
        text-align: left;
        padding: 0 7px;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
      }

      .day .busy {
        background: #ccfbf1;
      }

      .day .service {
        background: #fef3c7;
      }

      .day .idle {
        background: #fee2e2;
      }

      .roi-grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 14px;
      }

      .roi-card {
        border: 1px solid var(--soft);
        border-radius: 8px;
        background: #fff;
        overflow: hidden;
      }

      .roi-top {
        padding: 14px;
        color: #fff;
        background: var(--dark);
      }

      .roi-top h3 {
        margin: 0;
        font-size: 16px;
      }

      .roi-top p {
        margin: 4px 0 0;
        color: #cbd5e1;
        font-size: 13px;
      }

      .roi-body {
        padding: 14px;
        display: grid;
        gap: 11px;
      }

      .roi-performance {
        display: grid;
        grid-template-columns: repeat(5, minmax(0, 1fr));
        gap: 6px;
      }

      .roi-year {
        min-height: 64px;
        border: 1px solid #eef2f7;
        border-radius: 7px;
        padding: 8px 6px;
        background: #f8fafc;
        text-align: center;
      }

      .roi-year span {
        display: block;
        color: #64748b;
        font-size: 11px;
        font-weight: 900;
      }

      .roi-year strong {
        display: block;
        margin-top: 5px;
        color: #17202a;
        font-size: 14px;
      }

      .roi-year.sell-year {
        border-color: #fecaca;
        background: #fff7f7;
      }

      .roi-year.sell-year strong {
        color: #b91c1c;
      }

      .sell-note {
        border: 1px solid #fed7aa;
        border-radius: 7px;
        padding: 10px;
        color: #7c2d12;
        background: #fff7ed;
        font-size: 13px;
        line-height: 1.45;
      }

      .sell-note strong {
        display: block;
        margin-bottom: 3px;
        color: #9a3412;
      }

      .metric {
        display: flex;
        justify-content: space-between;
        gap: 12px;
        color: var(--muted);
        font-size: 13px;
      }

      .metric strong {
        color: var(--ink);
      }

      .formula {
        border-radius: 7px;
        padding: 11px;
        color: #334155;
        background: #f8fafc;
        font-size: 13px;
        line-height: 1.45;
      }

      .drawer {
        position: fixed;
        inset: 0;
        z-index: 30;
        display: none;
      }

      .drawer.open {
        display: block;
      }

      .scrim {
        position: absolute;
        inset: 0;
        background: rgba(15, 23, 42, 0.48);
      }

      .drawer-panel {
        position: absolute;
        top: 0;
        right: 0;
        width: min(720px, 100%);
        height: 100%;
        overflow-y: auto;
        background: #fff;
        box-shadow: var(--shadow);
      }

      .drawer-head {
        position: sticky;
        top: 0;
        z-index: 1;
        min-height: 72px;
        padding: 14px 18px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        background: rgba(255, 255, 255, 0.96);
        border-bottom: 1px solid var(--soft);
      }

      .drawer-head h2 {
        margin: 0;
        font-size: 20px;
      }

      .drawer-head p {
        margin: 3px 0 0;
        color: var(--muted);
        font-size: 13px;
      }

      .drawer-body {
        padding: 18px;
        display: grid;
        gap: 14px;
      }

      .detail-hero {
        min-height: 190px;
        border-radius: 8px;
        padding: 18px;
        display: grid;
        align-content: end;
        color: #fff;
        background:
          linear-gradient(90deg, rgba(15, 23, 42, 0.78), rgba(15, 23, 42, 0.28)),
          radial-gradient(circle at 70% 25%, rgba(255,255,255,0.28), transparent 24%),
          linear-gradient(135deg, var(--detail-accent, #0f766e), #1e293b);
      }

      .detail-hero h3 {
        margin: 0;
        font-size: 28px;
      }

      .detail-hero p {
        margin: 5px 0 0;
        color: #dbeafe;
      }

      .modal {
        position: fixed;
        inset: 0;
        z-index: 40;
        display: none;
        place-items: center;
        padding: 18px;
      }

      .modal.open {
        display: grid;
      }

      .modal-card {
        position: relative;
        width: min(560px, 100%);
        border-radius: 8px;
        background: #fff;
        box-shadow: var(--shadow);
        overflow: hidden;
      }

      .modal-head,
      .modal-body,
      .modal-foot {
        padding: 16px;
      }

      .modal-head {
        border-bottom: 1px solid var(--soft);
      }

      .modal-head h2 {
        margin: 0;
        font-size: 18px;
      }

      .modal-body {
        color: #334155;
        line-height: 1.5;
      }

      .modal-foot {
        display: flex;
        justify-content: flex-end;
        gap: 9px;
        border-top: 1px solid var(--soft);
      }

      .mobile-nav {
        display: none;
      }

      @media (max-width: 1280px) {
        .dashboard-grid,
        .dashboard-band {
          grid-template-columns: 1fr;
        }

        .ops-grid {
          grid-template-columns: repeat(2, minmax(0, 1fr));
        }

        .chart-summary {
          grid-template-columns: repeat(2, minmax(0, 1fr));
        }
      }

      @media (max-width: 1080px) {
        .app {
          grid-template-columns: 1fr;
        }

        .sidebar {
          display: none;
        }

        .mobile-nav {
          display: flex;
          gap: 8px;
          overflow-x: auto;
          padding: 10px clamp(16px, 3vw, 34px);
          background: #111827;
        }

        .mobile-nav button {
          min-height: 38px;
          border: 1px solid rgba(255,255,255,0.1);
          border-radius: 7px;
          padding: 0 12px;
          color: #e5e7eb;
          background: rgba(255,255,255,0.06);
          font-weight: 900;
          white-space: nowrap;
        }

        .mobile-nav button.active {
          color: #fff;
          background: var(--brand);
        }

        .kpis,
        .main-grid,
        .roi-grid,
        .drilldown-kpis {
          grid-template-columns: 1fr 1fr;
        }

        .command-grid,
        .ops-grid {
          grid-template-columns: repeat(2, minmax(0, 1fr));
        }

        .drilldown-filters {
          justify-content: flex-start;
        }

        .revenue-card .section-head {
          align-items: flex-start;
          flex-direction: column;
        }
      }

      @media (max-width: 720px) {
        .topbar {
          grid-template-columns: 1fr;
        }

        .top-actions {
          justify-content: flex-start;
        }

        .kpis,
        .main-grid,
        .dashboard-grid,
        .dashboard-band,
        .split,
        .roi-grid,
        .drilldown-kpis {
          grid-template-columns: 1fr;
        }

        .command-hero-top {
          display: grid;
        }

        .command-grid,
        .ops-grid {
          grid-template-columns: 1fr;
        }

        .location-row {
          grid-template-columns: 34px minmax(0, 1fr);
        }

        .location-action {
          grid-column: 2;
          justify-self: start;
          margin-top: -4px;
        }

        .action-card {
          grid-template-columns: 6px 58px minmax(0, 1fr);
        }

        .action-card .chip {
          grid-column: 3;
          justify-self: start;
        }

        .chart-summary,
        .roi-performance {
          grid-template-columns: 1fr;
        }

        .revenue-card .tab {
          min-width: 0;
          font-size: 16px;
        }

        .table-wrap {
          overflow-x: auto;
        }

        .calendar {
          grid-template-columns: 1fr;
        }

        .chart {
          gap: 6px;
        }

        .drilldown-kpi .value {
          font-size: 34px;
        }
      }
    </style>
  </head>
  <body>
    <div class="app">
      <aside class="sidebar">
        <div class="brand">
          <div class="mark">WC</div>
          <div>
            <strong>WAHDAH Capital</strong>
            <span>Fleet asset backend</span>
          </div>
        </div>
        <nav class="nav" aria-label="Main navigation">
          <button class="active" data-view="dashboard"><span>DB</span><strong>Dashboard</strong><span class="count">70+</span></button>
          <button data-view="fleet"><span>FL</span><strong>Fleet Overview</strong><span class="count">74</span></button>
          <button data-view="occupancy"><span>OC</span><strong>Fleet Occupancy</strong><span class="count">72%</span></button>
          <button data-view="maintenance"><span>MT</span><strong>Maintenance</strong><span class="count">9</span></button>
          <button data-view="revenue"><span>RV</span><strong>Revenue</strong><span class="count">RM</span></button>
          <button data-view="roi"><span>ROI</span><strong>ROI Engine</strong><span class="count">5</span></button>
        </nav>
        <div class="sidebar-foot">
          Sources: Wahdah.my, Trevabook, Carlifa<br />
          Last sync: 7 Jul 2026, 4:20 PM
        </div>
      </aside>

      <main class="main">
        <div class="mobile-nav" aria-label="Mobile navigation">
          <button class="active" data-view="dashboard">Dashboard</button>
          <button data-view="fleet">Fleet</button>
          <button data-view="occupancy">Occupancy</button>
          <button data-view="maintenance">Maintenance</button>
          <button data-view="revenue">Revenue</button>
          <button data-view="roi">ROI</button>
        </div>

        <header class="topbar">
          <div class="title">
            <h1 id="pageTitle">Fleet Command Center</h1>
            <p id="pageSubtitle">Asset performance, maintenance, revenue, net profit and ROI decisions.</p>
          </div>
          <div class="top-actions">
            <button class="btn" data-action="sync">Sync bookings</button>
            <button class="btn" data-action="export">Export report</button>
            <button class="btn primary" data-action="add-vehicle">Add vehicle</button>
          </div>
        </header>

        <section class="content">
          <section class="view active" id="dashboard">
            <section class="command-hero">
              <div class="command-hero-top">
                <div>
                  <h2>Today’s Fleet Command</h2>
                  <p>Staff view for movement, risk, profit, occupancy and action priorities.</p>
                </div>
                <button class="btn primary" data-jump="fleet">Open fleet</button>
              </div>
              <div class="command-grid">
                <article class="command-metric"><span>Total Fleet</span><strong>74</strong><small>68 active, 4 service, 2 sale review</small></article>
                <article class="command-metric"><span>Booked Today</span><strong>48</strong><small>12 pickups and 9 returns</small></article>
                <article class="command-metric"><span>Monthly Net Profit</span><strong>RM 316k</strong><small>This month after maintenance and operating cost</small></article>
                <article class="command-metric"><span>Need Action</span><strong>21</strong><small>Renewal, service, idle, ROI alerts</small></article>
              </div>
            </section>

            <div class="dashboard-grid">
              <div class="grid">
                <article class="card">
                  <div class="section-head">
                    <div>
                      <h2>Today’s Operations</h2>
                      <p>Movement and readiness for the ground team.</p>
                    </div>
                    <button class="btn" data-jump="fleet">Fleet</button>
                  </div>
                  <div class="section-body">
                    <div class="ops-grid">
                      <button class="ops-tile" data-action="pickup-today"><span>Pickup Today</span><strong>12</strong><small>5 before 2 PM</small></button>
                      <button class="ops-tile" data-action="return-today"><span>Return Today</span><strong>9</strong><small>3 need inspection</small></button>
                      <button class="ops-tile" data-action="ready-cars"><span>Ready Cars</span><strong>31</strong><small>Available for booking</small></button>
                      <button class="ops-tile" data-jump="maintenance"><span>Not Ready</span><strong>7</strong><small>Service, damage, blocked</small></button>
                    </div>
                  </div>
                </article>

                <article class="card">
                  <div class="section-head">
                    <div>
                      <h2>Lowest Occupancy Vehicles</h2>
                      <p>Click a vehicle to inspect profit, cost and decision status.</p>
                    </div>
                    <button class="btn" data-jump="occupancy">Report</button>
                  </div>
                  <div class="section-body">
                    <div class="table-wrap">
                      <table class="dashboard-table">
                        <thead>
                          <tr>
                            <th>Vehicle</th>
                            <th>Occupancy</th>
                            <th>Net Profit</th>
                            <th>ROI Monthly</th>
                            <th>Action</th>
                          </tr>
                        </thead>
                        <tbody id="dashboardLowRows"></tbody>
                      </table>
                    </div>
                  </div>
                </article>
              </div>

              <aside class="grid">
                <article class="card">
                  <div class="section-head">
                    <div>
                      <h2>Urgent Action Center</h2>
                      <p>High-priority tasks staff should handle first.</p>
                    </div>
                  </div>
                  <div class="section-body action-stack" id="urgentActions"></div>
                </article>

                <article class="card">
                  <div class="section-head">
                    <div>
                      <h2>Profit Pulse</h2>
                      <p>Revenue minus fleet operating costs.</p>
                    </div>
                    <button class="btn" data-jump="revenue">Revenue</button>
                  </div>
                  <div class="section-body profit-line">
                    <div class="metric"><span>Gross revenue</span><strong>RM 412,000</strong></div>
                    <div class="metric"><span>Maintenance and operating cost</span><strong>RM 96,000</strong></div>
                    <div class="metric"><span>Net profit monthly</span><strong>RM 316,000</strong></div>
                    <div class="bar"><span style="--w:77%;--c:#243b93"></span></div>
                  </div>
                </article>
              </aside>
            </div>

            <div class="dashboard-band">
              <article class="card">
                <div class="section-head">
                  <div>
                    <h2>ROI Decisions</h2>
                    <p>Keep, monitor and sell summary.</p>
                  </div>
                  <button class="btn" data-jump="roi">ROI</button>
                </div>
                <div class="section-body mini-list">
                  <div class="mini-item"><div class="mini-line"><strong>Keep</strong><span>51 cars</span></div><div class="bar"><span style="--w:69%;--c:#15803d"></span></div></div>
                  <div class="mini-item"><div class="mini-line"><strong>Monitor</strong><span>18 cars</span></div><div class="bar"><span style="--w:24%;--c:#b45309"></span></div></div>
                  <div class="mini-item"><div class="mini-line"><strong>Sell Review</strong><span>5 cars</span></div><div class="bar"><span style="--w:7%;--c:#b91c1c"></span></div></div>
                </div>
              </article>

              <article class="card">
                <div class="section-head">
                  <div>
                    <h2>Location Performance</h2>
                    <p>Occupancy, idle cars and action by area.</p>
                  </div>
                </div>
                <div class="section-body location-stack" id="locationRows"></div>
              </article>

              <article class="card">
                <div class="section-head">
                  <div>
                    <h2>Recent Activity</h2>
                    <p>Latest fleet events from the operation.</p>
                  </div>
                </div>
                <div class="section-body activity-stack" id="recentActivity"></div>
              </article>
            </div>
          </section>

          <section class="view" id="fleet">
            <article class="card">
              <div class="section-head">
                <div>
                  <h2>Fleet Overview</h2>
                  <p>Cars by brand, model, status, location, occupancy, net profit and ROI.</p>
                </div>
              </div>
              <div class="section-body">
                <div class="toolbar">
                  <input class="searchbox" id="fleetSearch" placeholder="Search plate, model or location" />
                  <select id="fleetPeriodFilter" aria-label="Fleet ROI period">
                    <option value="daily">Daily ROI</option>
                    <option value="weekly">Weekly ROI</option>
                    <option value="monthly" selected>Monthly ROI</option>
                  </select>
                  <select id="brandFilter">
                    <option value="all">All brands</option>
                    <option>Perodua</option>
                    <option>Proton</option>
                    <option>Toyota</option>
                    <option>Honda</option>
                    <option>Mazda</option>
                    <option>Hyundai</option>
                  </select>
                  <select id="statusFilter">
                    <option value="all">All status</option>
                    <option value="Available">Available</option>
                    <option value="Booked">Booked</option>
                    <option value="Service">Service</option>
                    <option value="Sell">Sell</option>
                  </select>
                </div>
                <div class="table-wrap">
                  <table>
                    <thead>
                      <tr>
                        <th>Vehicle</th>
                        <th>Location</th>
                        <th>Status</th>
                        <th>Occupancy</th>
                        <th>Mileage</th>
                        <th>Net Profit</th>
                        <th id="fleetRoiHeading">ROI Monthly</th>
                        <th>Action</th>
                      </tr>
                    </thead>
                    <tbody id="fleetRows"></tbody>
                  </table>
                </div>
              </div>
            </article>
          </section>

          <section class="view" id="occupancy">
            <article class="report-shell occupancy-report">
              <div class="report-titlebar">
                <div>
                  <strong>Fleet Occupancy Report</strong>
                  <span>Booking cover location, vehicle type, model and utilization band</span>
                </div>
                <button class="btn" data-action="filter-report">Filter</button>
              </div>
              <div class="report-filters">
                <select id="reportPeriodFilter" aria-label="Occupancy periodic filter">
                  <option value="daily">Daily</option>
                  <option value="weekly">Weekly</option>
                  <option value="monthly" selected>Monthly</option>
                </select>
                <select id="reportCoverFilter">
                  <option value="all">Booking Cover Location</option>
                  <option>Johor</option>
                  <option>Selangor</option>
                  <option>Kuala Lumpur</option>
                  <option>Penang Airport</option>
                </select>
                <select id="reportLocationFilter">
                  <option value="all">All Cover Locations</option>
                  <option>Johor</option>
                  <option>Selangor</option>
                  <option>Kuala Lumpur</option>
                  <option>KLIA Terminal 1</option>
                </select>
                <select id="reportTypeFilter">
                  <option value="all">All Vehicle Type</option>
                  <option>Sedan</option>
                  <option>MPV</option>
                  <option>SUV</option>
                  <option>Hatchback</option>
                </select>
                <select id="reportModelFilter">
                  <option value="all">All Car Models</option>
                  <option>Proton Saga</option>
                  <option>Perodua Myvi</option>
                  <option>Mazda CX-5</option>
                  <option>Honda City</option>
                </select>
                <select id="reportStatusFilter">
                  <option value="all">All</option>
                  <option>Medium</option>
                  <option>Low</option>
                  <option>Super Low</option>
                </select>
                <input id="reportStartDate" type="text" value="01 Jul 2026" aria-label="Start date" />
                <input id="reportEndDate" type="text" value="31 Jul 2026" aria-label="End date" />
                <button class="btn primary" data-action="run-occupancy-report">Find</button>
              </div>
              <div class="report-meta">Type: All</div>
              <div class="table-wrap">
                <table>
                  <thead>
                    <tr>
                      <th>#</th>
                      <th>Region</th>
                      <th>Cover<br />Location</th>
                      <th>Car Model</th>
                      <th>Total<br />Unit</th>
                      <th>Days<br />Target</th>
                      <th>Days<br />Occupied</th>
                      <th>Platform<br />Days</th>
                      <th>Host<br />Days</th>
                      <th>Overall<br />Util (%)</th>
                      <th>Idle<br />Rate (%)</th>
                      <th>Band</th>
                      <th>Recommendation</th>
                    </tr>
                  </thead>
                  <tbody id="occupancyReportRows"></tbody>
                </table>
              </div>
            </article>
          </section>

          <section class="view" id="occupancyDetail">
            <div class="drilldown">
              <div class="drilldown-meta" id="drilldownType">Type: All</div>
              <div class="drilldown-kpis" id="drilldownKpis"></div>
              <div class="drilldown-filters">
                <select aria-label="Vehicle type"><option>All</option></select>
                <select class="wide" aria-label="Filter field"><option>Booking Cover Location</option></select>
                <div class="selected-token"><span id="drilldownLocationToken">x Johor</span><strong>x</strong></div>
                <input id="drilldownStart" value="01 Jul 2026" aria-label="Start date" />
                <input id="drilldownEnd" value="31 Jul 2026" aria-label="End date" />
                <button class="btn primary" data-action="filter-drilldown">Filter</button>
                <button class="btn" data-jump="occupancy">Back to report</button>
              </div>
              <article class="drilldown-table">
                <div class="table-wrap">
                  <table>
                    <thead>
                      <tr>
                        <th>#</th>
                        <th>Plate Number</th>
                        <th>Cover<br />Location</th>
                        <th>Booking<br />Revenue</th>
                        <th>Days<br />Target</th>
                        <th>Days<br />Occupied</th>
                        <th>Overall Util<br />(%) ▼</th>
                        <th>Platform Util<br />(%)</th>
                        <th>Host Util<br />(%)</th>
                        <th>Idle Rate<br />(%)</th>
                      </tr>
                    </thead>
                    <tbody id="drilldownRows"></tbody>
                  </table>
                </div>
              </article>
            </div>
          </section>

          <section class="view" id="maintenance">
            <div class="main-grid">
              <article class="card">
                <div class="section-head">
                  <div>
                    <h2>Renewal and Service Reminders</h2>
                    <p>Road tax, insurance, mileage service and repairs.</p>
                  </div>
                  <button class="btn primary" data-action="schedule-service">Schedule service</button>
                </div>
                <div class="section-body">
                  <div class="table-wrap">
                    <table>
                      <thead>
                        <tr>
                          <th>Vehicle</th>
                          <th>Due Item</th>
                          <th>Due Date</th>
                          <th>Mileage</th>
                          <th>Cost</th>
                          <th>Status</th>
                        </tr>
                      </thead>
                      <tbody id="maintenanceRows"></tbody>
                    </table>
                  </div>
                </div>
              </article>
              <article class="card">
                <div class="section-head">
                  <div>
                    <h2>Service History</h2>
                    <p>Recent completed maintenance records.</p>
                  </div>
                </div>
                <div class="section-body mini-list" id="serviceHistory"></div>
              </article>
            </div>
          </section>

          <section class="view" id="revenue">
            <article class="card revenue-card">
              <div class="section-head">
                <div>
                  <h2>Revenue Analytics</h2>
                  <p>Revenue, cost/expenses, min target and max target by month.</p>
                </div>
                <div class="tabs">
                  <button class="tab active" data-revenue="daily">Daily</button>
                  <button class="tab" data-revenue="monthly">Monthly</button>
                  <button class="tab" data-revenue="fleet">Per fleet</button>
                </div>
              </div>
              <div class="section-body">
                <div class="chart" id="revenueChart"></div>
                <div class="chart-note">
                  Gross Revenue - Maintenance - Renewal - Insurance - Road Tax - Repairs - Operations = Net Profit.
                  Target lines show minimum and maximum expected performance for the selected view.
                </div>
              </div>
            </article>
          </section>

          <section class="view" id="roi">
            <article class="card">
              <div class="section-head">
                <div>
                  <h2>ROI and Sell/Hold Recommendation</h2>
                  <p>Profit after maintenance and all costs is used for ROI.</p>
                </div>
                <button class="btn" data-action="recalculate-roi">Recalculate ROI</button>
              </div>
              <div class="section-body">
                <div class="roi-grid" id="roiCards"></div>
              </div>
            </article>
          </section>
        </section>
      </main>
    </div>

    <aside class="drawer" id="drawer" aria-hidden="true">
      <div class="scrim" data-close="drawer"></div>
      <div class="drawer-panel">
        <div class="drawer-head">
          <div>
            <h2 id="drawerTitle">Vehicle Detail</h2>
            <p id="drawerSubtitle"></p>
          </div>
          <button class="iconbtn" data-close="drawer" aria-label="Close">X</button>
        </div>
        <div class="drawer-body" id="drawerBody"></div>
      </div>
    </aside>

    <div class="modal" id="modal" aria-hidden="true">
      <div class="scrim" data-close="modal"></div>
      <div class="modal-card">
        <div class="modal-head"><h2 id="modalTitle">Action</h2></div>
        <div class="modal-body" id="modalBody"></div>
        <div class="modal-foot">
          <button class="btn" data-close="modal">Cancel</button>
          <button class="btn primary" data-close="modal">Confirm</button>
        </div>
      </div>
    </div>

    <script>
      const vehicles = [
        { plate: "VCE2219", brand: "Perodua", model: "Myvi 1.5 AV", year: 2023, location: "Penang Airport", status: "Booked", occupancy: 86, mileage: 58320, purchase: 54500, resale: 39200, gross: 6800, costs: 1280, roi1: 39, roi3: 112, roi5: 151, decision: "Keep", accent: "#243b93" },
        { plate: "JQQ8181", brand: "Proton", model: "Saga Premium", year: 2022, location: "Kuala Lumpur", status: "Service", occupancy: 61, mileage: 69850, purchase: 43800, resale: 27800, gross: 4100, costs: 1650, roi1: 28, roi3: 72, roi5: 93, decision: "Monitor", accent: "#b45309" },
        { plate: "JKV8899", brand: "Toyota", model: "Vios G", year: 2021, location: "KLIA Terminal 1", status: "Available", occupancy: 78, mileage: 74410, purchase: 81200, resale: 54200, gross: 7200, costs: 1740, roi1: 33, roi3: 101, roi5: 126, decision: "Keep", accent: "#2563eb" },
        { plate: "WQD4412", brand: "Honda", model: "City V", year: 2020, location: "Johor Bahru", status: "Booked", occupancy: 74, mileage: 64200, purchase: 82500, resale: 49800, gross: 6900, costs: 1510, roi1: 31, roi3: 95, roi5: 118, decision: "Keep", accent: "#243b93" },
        { plate: "JRM5510", brand: "Mazda", model: "CX-5 2.0G", year: 2019, location: "Kota Kinabalu", status: "Sell", occupancy: 43, mileage: 109820, purchase: 138000, resale: 74800, gross: 6200, costs: 3920, roi1: 16, roi3: 48, roi5: 59, decision: "Sell", accent: "#b91c1c" },
        { plate: "VBL7721", brand: "Hyundai", model: "Staria Plus", year: 2023, location: "KLIA Terminal 2", status: "Available", occupancy: 69, mileage: 31740, purchase: 179000, resale: 148000, gross: 11800, costs: 2940, roi1: 28, roi3: 83, roi5: 116, decision: "Keep", accent: "#4f46e5" },
        { plate: "JTT9033", brand: "Perodua", model: "Alza AV", year: 2022, location: "Johor Bahru", status: "Available", occupancy: 38, mileage: 44750, purchase: 75500, resale: 56200, gross: 3100, costs: 1420, roi1: 19, roi3: 52, roi5: 76, decision: "Monitor", accent: "#b45309" },
        { plate: "WXY2026", brand: "Proton", model: "X50 Premium", year: 2024, location: "Kuala Lumpur", status: "Booked", occupancy: 82, mileage: 21890, purchase: 101000, resale: 88600, gross: 8800, costs: 1880, roi1: 36, roi3: 108, roi5: 139, decision: "Keep", accent: "#243b93" },
        { plate: "BMD6060", brand: "Toyota", model: "Innova 2.0X", year: 2018, location: "KLIA Terminal 1", status: "Service", occupancy: 49, mileage: 96010, purchase: 126000, resale: 65200, gross: 5700, costs: 4050, roi1: 12, roi3: 36, roi5: 51, decision: "Sell", accent: "#b91c1c" },
        { plate: "WVK8822", brand: "Mazda", model: "CX-30 High", year: 2023, location: "Kuala Lumpur", status: "Available", occupancy: 71, mileage: 28660, purchase: 142000, resale: 119000, gross: 9200, costs: 2100, roi1: 30, roi3: 88, roi5: 121, decision: "Keep", accent: "#2563eb" }
      ];

      const maintenance = [
        { plate: "JKV8899", item: "Insurance and road tax", due: "20 Jul 2026", mileage: "74,410 KM", cost: "RM 1,720", status: "Pending" },
        { plate: "JQQ8181", item: "Brake pad inspection", due: "At 70,000 KM", mileage: "69,850 KM", cost: "RM 420", status: "Due" },
        { plate: "BMD6060", item: "Aircond repair", due: "8 Jul 2026", mileage: "96,010 KM", cost: "RM 1,350", status: "Workshop" },
        { plate: "JRM5510", item: "Major service", due: "12 Jul 2026", mileage: "109,820 KM", cost: "RM 2,100", status: "Review" },
        { plate: "VBL7721", item: "Internal inspection", due: "9 Jul 2026", mileage: "31,740 KM", cost: "RM 180", status: "Scheduled" }
      ];

      const history = [
        ["WQD4412", "Regular service", "5 Jul 2026", "RM 285"],
        ["VCE2219", "Tyre rotation", "2 Jul 2026", "RM 120"],
        ["JTT9033", "Battery replacement", "29 Jun 2026", "RM 390"],
        ["WVK8822", "Rear bumper repair", "26 Jun 2026", "RM 820"]
      ];

      const occupancyReports = [
        { plate: "JQQ8181", region: "Southern - JB", cover: "Johor", type: "Sedan", model: "Proton Saga (4th Gen) 1.3 (A)", total: 5, target: 155, occupied: 69, platform: 69, host: 0, util: 44.52, idle: 55.48, band: "Medium", rec: "Monitor" },
        { plate: "JKV8899", region: "Central", cover: "Selangor", type: "Sedan", model: "Toyota Vios 1.5 (A)", total: 1, target: 31, occupied: 13, platform: 13, host: 0, util: 41.94, idle: 58.06, band: "Medium", rec: "Monitor" },
        { plate: "VCE2219", region: "Central", cover: "Kuala Lumpur", type: "Hatchback", model: "Perodua Myvi 1.5 (A)", total: 3, target: 93, occupied: 39, platform: 39, host: 0, util: 41.94, idle: 58.06, band: "Medium", rec: "Monitor" },
        { plate: "JRM5510", region: "Southern - JB", cover: "Johor", type: "SUV", model: "Mazda CX-5 2.0 (A)", total: 1, target: 31, occupied: 12, platform: 12, host: 0, util: 38.71, idle: 61.29, band: "Low", rec: "Push Marketing" },
        { plate: "WVK8822", region: "Southern - JB", cover: "Johor", type: "SUV", model: "Mazda CX-30 2.0 (A)", total: 3, target: 93, occupied: 31, platform: 31, host: 0, util: 33.33, idle: 66.67, band: "Low", rec: "Push Marketing" },
        { plate: "WQD4412", region: "Southern - JB", cover: "Johor", type: "Sedan", model: "Honda City V 1.5 (A)", total: 4, target: 124, occupied: 26, platform: 26, host: 0, util: 20.97, idle: 79.03, band: "Super Low", rec: "Push Marketing" },
        { plate: "WXY2026", region: "Southern - JB", cover: "Johor", type: "SUV", model: "Proton X50 1.5 (A)", total: 8, target: 248, occupied: 49, platform: 49, host: 0, util: 19.76, idle: 80.24, band: "Super Low", rec: "Push Marketing" },
        { plate: "VBL7721", region: "Southern - JB", cover: "Johor", type: "MPV", model: "Hyundai Staria Plus (A)", total: 2, target: 62, occupied: 12, platform: 12, host: 0, util: 19.35, idle: 80.65, band: "Super Low", rec: "Push Marketing" },
        { plate: "BMD6060", region: "Central", cover: "KLIA Terminal 1", type: "MPV", model: "Toyota Innova 2.0X (A)", total: 2, target: 62, occupied: 14, platform: 14, host: 0, util: 22.58, idle: 77.42, band: "Super Low", rec: "Push Marketing" },
        { plate: "JTT9033", region: "Southern - JB", cover: "Johor", type: "MPV", model: "Perodua Alza AV (A)", total: 3, target: 93, occupied: 22, platform: 22, host: 0, util: 23.66, idle: 76.34, band: "Super Low", rec: "Push Marketing" }
      ];

      const modelDrilldowns = {
        "Proton Saga (4th Gen) 1.3 (A)": [
          { plate: "JYU5786", partner: "Neeshantiran", cover: "Johor", revenue: 1447.61, target: 31, occupied: 32, overall: 103.23, platform: 103.23, host: 0, idle: 0 },
          { plate: "JYT2733", partner: "Naesavathi", cover: "Johor", revenue: 1306.93, target: 31, occupied: 13, overall: 41.94, platform: 41.94, host: 0, idle: 58.06 },
          { plate: "JYN6079", partner: "NURNAJWA YUSHMADIN", cover: "Johor", revenue: 1141.69, target: 31, occupied: 12, overall: 38.71, platform: 38.71, host: 0, idle: 61.29 },
          { plate: "JYS3360", partner: "Muhamad Ridzuan Bin Mohd Janis", cover: "Johor", revenue: 1196.52, target: 31, occupied: 12, overall: 38.71, platform: 38.71, host: 0, idle: 61.29 }
        ],
        "Toyota Vios 1.5 (A)": [
          { plate: "JKV8899", partner: "WAHDAH Capital", cover: "Selangor", revenue: 1306.93, target: 31, occupied: 13, overall: 41.94, platform: 41.94, host: 0, idle: 58.06 }
        ],
        "Perodua Myvi 1.5 (A)": [
          { plate: "VCE2219", partner: "WAHDAH Capital", cover: "Kuala Lumpur", revenue: 1702.80, target: 31, occupied: 16, overall: 51.61, platform: 51.61, host: 0, idle: 48.39 },
          { plate: "JYX9021", partner: "Farhan Hakim", cover: "Kuala Lumpur", revenue: 1240.00, target: 31, occupied: 12, overall: 38.71, platform: 38.71, host: 0, idle: 61.29 },
          { plate: "JYQ1189", partner: "Siti Aisyah", cover: "Kuala Lumpur", revenue: 1188.40, target: 31, occupied: 11, overall: 35.48, platform: 35.48, host: 0, idle: 64.52 }
        ]
      };

      const pages = {
        dashboard: ["Fleet Command Center", "Asset performance, maintenance, revenue, net profit and ROI decisions."],
        fleet: ["Fleet Overview", "Manage 70+ Wahdah Capital vehicles across brand, location and status."],
        occupancy: ["Fleet Occupancy", "Daily, weekly and monthly booking utilization from Wahdah.my, Trevabook and Carlifa."],
        occupancyDetail: ["Fleet Occupancy Drilldown", "Unit-level occupancy, booking revenue and idle rate by plate number."],
        maintenance: ["Fleet Maintenance", "Renewal reminders, service reminders, repairs and service history."],
        revenue: ["Revenue Analytics", "Revenue daily, monthly and per fleet after maintenance and all operating costs."],
        roi: ["ROI Engine", "1-year, 3-year and 5-year ROI with keep, monitor or sell recommendations."]
      };

      const money = (value) => `RM ${value.toLocaleString("en-MY")}`;
      const net = (v) => v.gross - v.costs;
      const statusClass = (status) => status.toLowerCase();
      const decisionClass = (decision) => decision.toLowerCase();
      const periodLabels = {
        daily: "Daily",
        weekly: "Weekly",
        monthly: "Monthly"
      };
      const periodFactors = {
        daily: 1 / 31,
        weekly: 7 / 31,
        monthly: 1
      };

      function periodNet(vehicle, period) {
        return net(vehicle) * periodFactors[period];
      }

      function periodRoi(vehicle, period) {
        return (periodNet(vehicle, period) / vehicle.purchase) * 100;
      }

      function formatRoi(value) {
        const formatted = Math.abs(value) < 10 ? value.toFixed(2) : value.toFixed(1);
        return `${formatted}%`;
      }

      function scaledReport(item, period) {
        const factor = periodFactors[period];
        const target = Math.max(1, Math.round(item.target * factor));
        const occupied = Math.max(0, Math.round(item.occupied * factor));
        const platform = Math.max(0, Math.round(item.platform * factor));
        const host = Math.max(0, Math.round(item.host * factor));
        const util = target ? Number(((occupied / target) * 100).toFixed(2)) : 0;
        const idle = Number(Math.max(0, 100 - util).toFixed(2));
        return { ...item, target, occupied, platform, host, util, idle };
      }

      function vehicleByPlate(plate) {
        return vehicles.find((vehicle) => vehicle.plate === plate);
      }

      function photoThumb(src, alt) {
        return `<img class="car-thumb photo" src="${src}" alt="${alt}" />`;
      }

      function vehicleImage(vehicle) {
        if (vehicle.brand === "Perodua" && vehicle.model.includes("Myvi")) {
          return photoThumb("assets/perodua-myvi.webp", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Perodua" && vehicle.model.includes("Alza")) {
          return photoThumb("assets/perodua-alza.webp", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Proton" && vehicle.model.includes("Saga")) {
          return photoThumb("assets/proton-saga.png", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Proton" && vehicle.model.includes("X50")) {
          return photoThumb("assets/proton-x50.png", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Toyota" && vehicle.model.includes("Vios")) {
          return photoThumb("assets/toyota-vios.webp", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Toyota" && vehicle.model.includes("Innova")) {
          return photoThumb("assets/toyota-innova.jpeg", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Honda" && vehicle.model.includes("City")) {
          return photoThumb("assets/honda-city.jpg", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Mazda" && vehicle.model.includes("CX-5")) {
          return photoThumb("assets/mazda-cx5.avif", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Mazda" && vehicle.model.includes("CX-30")) {
          return photoThumb("assets/mazda-cx30.webp", `${vehicle.brand} ${vehicle.model}`);
        }
        if (vehicle.brand === "Hyundai" && vehicle.model.includes("Staria")) {
          return photoThumb("assets/hyundai-staria.png", `${vehicle.brand} ${vehicle.model}`);
        }
        return `
          <div class="car-thumb" style="--accent:${vehicle.accent}" aria-label="${vehicle.brand} ${vehicle.model} picture">
            <span class="car-brand">${vehicle.brand.slice(0, 2).toUpperCase()}</span>
            <span class="wheel back"></span>
            <span class="wheel front"></span>
          </div>`;
      }

      function vehicleCell(vehicle) {
        return `
          <div class="vehicle-cell">
            ${vehicleImage(vehicle)}
            <div>
              <div class="vehicle-name">${vehicle.plate}</div>
              <div class="vehicle-meta">${vehicle.brand} ${vehicle.model} | ${vehicle.year}</div>
            </div>
          </div>`;
      }

      function renderDashboard() {
        const lowRows = [...vehicles].sort((a, b) => a.occupancy - b.occupancy).slice(0, 5).map((vehicle) => `
          <tr class="clickable" data-open="${vehicle.plate}">
            <td>${vehicleCell(vehicle)}</td>
            <td><div class="mini-line"><strong>${vehicle.occupancy}%</strong><span></span></div><div class="bar"><span style="--w:${vehicle.occupancy}%;--c:${vehicle.occupancy < 55 ? "#b91c1c" : "#243b93"}"></span></div></td>
            <td><strong>${money(net(vehicle))}</strong></td>
            <td><span class="roi-value ${periodRoi(vehicle, "monthly") < 0 ? "negative" : ""}">${formatRoi(periodRoi(vehicle, "monthly"))}</span></td>
            <td><span class="status ${decisionClass(vehicle.decision)}">${vehicle.decision}</span></td>
          </tr>
        `).join("");
        document.getElementById("dashboardLowRows").innerHTML = lowRows;

        const actions = [
          ["Service Overdue", 3, "Workshop overdue or service not closed", "maintenance", "#b91c1c", "#fee2e2"],
          ["Renewal Due", 4, "Insurance or road tax expiring soon", "maintenance", "#b45309", "#fef3c7"],
          ["Idle Vehicle", 6, "No booking or weak occupancy trend", "occupancy", "#b91c1c", "#fee2e2"],
          ["To Sell Review", 5, "Low ROI, high cost or weak resale timing", "roi", "#b91c1c", "#fee2e2"],
          ["Relocation Candidate", 3, "Move units to stronger demand locations", "fleet", "#2563eb", "#dbeafe"]
        ];
        document.getElementById("urgentActions").innerHTML = actions.map(([title, count, text, view, color, bg]) => `
          <button class="action-card" data-jump="${view}" type="button">
            <span class="priority" style="--priority:${color}"></span>
            <span class="action-count" style="--action-color:${color};--action-bg:${bg}"><strong>${count}</strong><span>items</span></span>
            <span>
              <span class="action-title">${title}</span>
              <span class="action-copy">${text}</span>
            </span>
            <span class="chip ${color === "#b91c1c" ? "danger" : color === "#b45309" ? "warn" : "blue"}">Open</span>
          </button>
        `).join("");

        const locations = [
          ["JB", "Johor Bahru", 42, "8 idle cars | low demand", "Push marketing", "#b91c1c"],
          ["K1", "KLIA Terminal 1", 76, "2 service holds | healthy demand", "Keep supply", "#243b93"],
          ["KL", "Kuala Lumpur", 81, "Strong sedan demand", "Add units", "#15803d"],
          ["PG", "Penang Airport", 69, "1 idle car | monitor pricing", "Monitor", "#b45309"]
        ];
        document.getElementById("locationRows").innerHTML = locations.map(([code, name, occupancy, detail, action, color]) => `
          <button class="location-row" data-jump="occupancy" type="button">
            <span class="location-icon">${code}</span>
            <span class="location-main">
              <span class="location-title"><strong>${name}</strong><span class="location-percent">${occupancy}%</span></span>
              <span class="location-detail">${detail}</span>
              <span class="bar"><span style="--w:${occupancy}%;--c:${color}"></span></span>
            </span>
            <span class="location-action">${action}</span>
          </button>
        `).join("");

        const activity = [
          ["WXY2026 booking assigned", "Wahdah.my | Pickup 10:00 AM | RM 800"],
          ["VCE2219 returned", "Penang Airport | Inspection pending"],
          ["WQD4412 service completed", "Regular service | RM 285"],
          ["JRM5510 flagged", "Low occupancy and high cost trend"],
          ["VBL7721 calendar unblocked", "Ready for KLIA Terminal 2 bookings"]
        ];
        document.getElementById("recentActivity").innerHTML = activity.map(([title, detail]) => `
          <div class="activity-row"><strong>${title}</strong><span>${detail}</span></div>
        `).join("");
      }

      function renderFleet() {
        const search = document.getElementById("fleetSearch").value.toLowerCase();
        const brand = document.getElementById("brandFilter").value;
        const status = document.getElementById("statusFilter").value;
        const period = document.getElementById("fleetPeriodFilter").value;
        document.getElementById("fleetRoiHeading").textContent = `ROI ${periodLabels[period]}`;
        const filtered = vehicles.filter((v) => {
          const text = `${v.plate} ${v.brand} ${v.model} ${v.location}`.toLowerCase();
          return text.includes(search) && (brand === "all" || v.brand === brand) && (status === "all" || v.status === status);
        });

        document.getElementById("fleetRows").innerHTML = filtered.map((vehicle) => `
          <tr class="clickable" data-open="${vehicle.plate}">
            <td>${vehicleCell(vehicle)}</td>
            <td>${vehicle.location}</td>
            <td><span class="status ${statusClass(vehicle.status)}">${vehicle.status}</span></td>
            <td><strong>${vehicle.occupancy}%</strong><div class="bar"><span style="--w:${vehicle.occupancy}%;--c:${vehicle.occupancy < 55 ? "#b91c1c" : "#243b93"}"></span></div></td>
            <td>${vehicle.mileage.toLocaleString("en-MY")} KM</td>
            <td>${money(Math.round(periodNet(vehicle, period)))}</td>
            <td><span class="roi-value ${periodRoi(vehicle, period) < 0 ? "negative" : ""}">${formatRoi(periodRoi(vehicle, period))}</span></td>
            <td><button class="btn" data-open="${vehicle.plate}" type="button">Open</button></td>
          </tr>
        `).join("");
      }

      function bandClass(band) {
        return band.toLowerCase().replace(" ", "-");
      }

      function renderOccupancy() {
        const period = document.getElementById("reportPeriodFilter").value;
        const cover = document.getElementById("reportCoverFilter").value;
        const location = document.getElementById("reportLocationFilter").value;
        const type = document.getElementById("reportTypeFilter").value;
        const model = document.getElementById("reportModelFilter").value;
        const band = document.getElementById("reportStatusFilter").value;

        const filtered = occupancyReports.filter((item) => {
          const modelMatch = model === "all" || item.model.includes(model);
          return (cover === "all" || item.cover === cover)
            && (location === "all" || item.cover === location)
            && (type === "all" || item.type === type)
            && modelMatch
            && (band === "all" || item.band === band);
        });

        document.querySelector(".report-meta").textContent = `Periodic Filter: ${periodLabels[period]} | Type: ${type === "all" ? "All" : type} | Records: ${filtered.length}`;
        document.getElementById("occupancyReportRows").innerHTML = filtered.map((baseItem, index) => {
          const item = scaledReport(baseItem, period);
          return `
          <tr class="clickable" data-open="${item.plate}">
            <td>${index + 1}</td>
            <td>${item.region}</td>
            <td>${item.cover}</td>
            <td><button class="model-link" data-model="${item.model}" type="button">${item.model}</button></td>
            <td>${item.total}</td>
            <td>${item.target}</td>
            <td>${item.occupied}</td>
            <td>${item.platform}</td>
            <td>${item.host}</td>
            <td class="numeric-bad">${item.util.toFixed(2)}</td>
            <td class="numeric-bad">${item.idle.toFixed(2)}</td>
            <td><span class="band ${bandClass(item.band)}">${item.band === "Super Low" ? "Super<br>Low" : item.band}</span></td>
            <td><span class="recommendation ${item.rec === "Push Marketing" ? "push" : ""}">${item.rec}</span></td>
          </tr>
        `}).join("");
      }

      function drilldownRowsFor(item) {
        if (modelDrilldowns[item.model]) return modelDrilldowns[item.model];
        return Array.from({ length: item.total }, (_, index) => {
          const occupied = Math.max(3, Math.round(item.occupied / item.total) + (index === 0 ? 1 : 0));
          const util = Number(((occupied / 31) * 100).toFixed(2));
          return {
            plate: `${item.plate.slice(0, 3)}${String(5700 + index * 211).slice(0, 4)}`,
            partner: index === 0 ? "WAHDAH Capital" : `Partner ${index + 1}`,
            cover: item.cover,
            revenue: Math.max(620, Math.round((item.platform * 92) / item.total + index * 38.4)),
            target: 31,
            occupied,
            overall: util,
            platform: util,
            host: 0,
            idle: Number((100 - util).toFixed(2))
          };
        });
      }

      function utilClass(value, isTotal = false) {
        if (isTotal) return "util-total";
        return value >= 80 ? "util-good" : "util-bad";
      }

      function renderOccupancyDrilldown(model) {
        const report = occupancyReports.find((item) => item.model === model) || occupancyReports[0];
        const period = document.getElementById("reportPeriodFilter").value;
        const rows = drilldownRowsFor(report).map((row) => {
          const target = Math.max(1, Math.round(row.target * periodFactors[period]));
          const occupied = Math.max(0, Math.round(row.occupied * periodFactors[period]));
          const revenue = row.revenue * periodFactors[period];
          const overall = Number(((occupied / target) * 100).toFixed(2));
          return {
            ...row,
            revenue,
            target,
            occupied,
            overall,
            platform: overall,
            idle: Number(Math.max(0, 100 - overall).toFixed(2))
          };
        });
        const totals = rows.reduce((acc, row) => {
          acc.revenue += row.revenue;
          acc.target += row.target;
          acc.occupied += row.occupied;
          acc.host += row.host;
          return acc;
        }, { revenue: 0, target: 0, occupied: 0, host: 0 });
        const overall = Number(((totals.occupied / totals.target) * 100).toFixed(2));
        const idle = Number((100 - overall).toFixed(2));

        document.getElementById("drilldownType").textContent = `Periodic Filter: ${periodLabels[period]} | Type: All | ${model}`;
        document.getElementById("drilldownLocationToken").textContent = `x ${report.cover}`;
        document.getElementById("drilldownKpis").innerHTML = `
          <article class="drilldown-kpi"><div class="label">Fleet Shared</div><div class="value">${rows.length}</div><div class="note">Individual units in this drilldown</div></article>
          <article class="drilldown-kpi"><div class="label">Days Target</div><div class="value">${totals.target}</div><div class="note">Total target days for visible units</div></article>
          <article class="drilldown-kpi"><div class="label">Days Occupied</div><div class="value">${totals.occupied}</div><div class="note">Booked days across all visible units</div></article>
          <article class="drilldown-kpi"><div class="label">Overall Util (%)</div><div class="value">${overall}</div><div class="note">Unit-level weighted utilization</div></article>
        `;

        document.getElementById("drilldownRows").innerHTML = rows.map((row, index) => `
          <tr>
            <td>${index + 1}</td>
            <td>
              <button class="plate-link" data-action="plate-${row.plate}" type="button">${row.plate}<span class="flag">F</span></button>
              <div class="partner">Partner: ${row.partner}</div>
            </td>
            <td>${row.cover}</td>
            <td><span class="plate-link">MYR ${row.revenue.toLocaleString("en-MY", { minimumFractionDigits: 2, maximumFractionDigits: 2 })}</span></td>
            <td>${row.target}</td>
            <td>${row.occupied}</td>
            <td class="${utilClass(row.overall)}">${row.overall}</td>
            <td class="${utilClass(row.platform)}">${row.platform}</td>
            <td class="${row.host === 0 ? "util-bad" : "util-good"}">${row.host}</td>
            <td class="${row.idle === 0 ? "util-good" : "util-bad"}">${row.idle}</td>
          </tr>
        `).join("") + `
          <tr class="total-row">
            <td></td>
            <td></td>
            <td>Total</td>
            <td>MYR ${totals.revenue.toLocaleString("en-MY", { minimumFractionDigits: 2, maximumFractionDigits: 2 })}</td>
            <td>${totals.target}</td>
            <td>${totals.occupied}</td>
            <td class="${utilClass(overall, true)}">${overall}</td>
            <td class="${utilClass(overall, true)}">${overall}</td>
            <td class="util-bad">${totals.host}</td>
            <td class="${utilClass(idle, true)}">${idle}</td>
          </tr>
        `;

        switchView("occupancyDetail");
      }

      function renderMaintenance() {
        document.getElementById("maintenanceRows").innerHTML = maintenance.map((item) => `
          <tr class="clickable" data-open="${item.plate}">
            <td>${vehicleCell(vehicleByPlate(item.plate))}</td>
            <td>${item.item}</td>
            <td>${item.due}</td>
            <td>${item.mileage}</td>
            <td>${item.cost}</td>
            <td><button class="btn" data-action="maintenance-${item.plate}">${item.status}</button></td>
          </tr>
        `).join("");

        document.getElementById("serviceHistory").innerHTML = history.map(([plate, item, date, cost]) => `
          <button class="mini-item" data-open="${plate}" type="button">
            <div class="mini-line"><strong>${plate}</strong><span>${cost}</span></div>
            <div class="vehicle-meta">${item} | ${date}</div>
          </button>
        `).join("");
      }

      function renderRevenue(type = "daily") {
        const months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
        const datasets = {
          daily: {
            label: "Daily average",
            unit: "RM/day",
            revenue: [8400, 9100, 8700, 10200, 9800, 11800, 13300, 10900, 9600, 11600, 12600, 10500],
            cost: [3100, 3400, 3300, 3800, 3600, 4300, 4650, 4100, 3900, 4200, 4450, 4000],
            minTarget: [7800, 8000, 8200, 8500, 8800, 9100, 9400, 9200, 9000, 9300, 9500, 9600],
            maxTarget: [12000, 12200, 12400, 12600, 12800, 13200, 13600, 13400, 13200, 13500, 13800, 14000]
          },
          monthly: {
            label: "Monthly total",
            unit: "RM/month",
            revenue: [258000, 271000, 296000, 312000, 338000, 361000, 412000, 342000, 309000, 382000, 398000, 356000],
            cost: [72000, 76000, 81000, 84000, 88000, 93000, 96000, 91000, 87000, 94000, 99000, 92000],
            minTarget: [240000, 245000, 250000, 260000, 270000, 285000, 300000, 295000, 290000, 300000, 310000, 315000],
            maxTarget: [360000, 365000, 375000, 385000, 395000, 405000, 430000, 420000, 410000, 425000, 440000, 450000]
          },
          fleet: {
            label: "Average per fleet",
            unit: "RM/fleet",
            revenue: [3700, 3900, 4200, 4450, 4800, 5100, 5900, 4880, 4410, 5450, 5680, 5080],
            cost: [1030, 1090, 1160, 1200, 1260, 1330, 1370, 1300, 1240, 1340, 1410, 1310],
            minTarget: [3400, 3500, 3600, 3700, 3850, 4000, 4300, 4200, 4100, 4280, 4420, 4500],
            maxTarget: [5150, 5220, 5350, 5500, 5650, 5800, 6150, 6000, 5850, 6080, 6280, 6420]
          }
        };
        const data = datasets[type] || datasets.daily;
        const allValues = [...data.revenue, ...data.cost, ...data.minTarget, ...data.maxTarget];
        const maxValue = Math.ceil(Math.max(...allValues) * 1.12);
        const width = 1120;
        const height = 430;
        const pad = { top: 30, right: 28, bottom: 56, left: 72 };
        const plotWidth = width - pad.left - pad.right;
        const plotHeight = height - pad.top - pad.bottom;
        const groupWidth = plotWidth / months.length;
        const y = (value) => pad.top + plotHeight - (value / maxValue) * plotHeight;
        const x = (index) => pad.left + groupWidth * index + groupWidth / 2;
        const moneyShort = (value) => value >= 1000 ? `RM ${(value / 1000).toFixed(value >= 100000 ? 0 : 1)}k` : `RM ${value}`;
        const polyline = (values) => values.map((value, index) => `${x(index)},${y(value)}`).join(" ");
        const yTicks = [0, 0.25, 0.5, 0.75, 1].map((ratio) => Math.round(maxValue * ratio));
        const totalRevenue = data.revenue.reduce((sum, value) => sum + value, 0);
        const totalCost = data.cost.reduce((sum, value) => sum + value, 0);
        const net = totalRevenue - totalCost;
        const currentIndex = 6;

        document.getElementById("revenueChart").innerHTML = `
          <div class="chart-legend" aria-label="Revenue analytics legend">
            <span class="legend-key"><span class="legend-swatch" style="--legend:#12b8a6"></span>Revenue</span>
            <span class="legend-key"><span class="legend-swatch" style="--legend:#64748b"></span>Cost / expenses</span>
            <span class="legend-key"><span class="legend-line" style="--legend:#f59e0b"></span>Min target</span>
            <span class="legend-key"><span class="legend-line" style="--legend:#101a3a"></span>Max target</span>
          </div>
          <svg class="analytics-svg" viewBox="0 0 ${width} ${height}" role="img" aria-label="${data.label} revenue, cost, min target and max target from January to December">
            <defs>
              <linearGradient id="revenueGradient" x1="0" x2="0" y1="0" y2="1">
                <stop offset="0%" stop-color="#18c7b4"></stop>
                <stop offset="100%" stop-color="#0f766e"></stop>
              </linearGradient>
            </defs>
            ${yTicks.map((tick) => `
              <line x1="${pad.left}" y1="${y(tick)}" x2="${width - pad.right}" y2="${y(tick)}" stroke="#eef2f7" stroke-width="1"></line>
              <text x="${pad.left - 12}" y="${y(tick) + 4}" text-anchor="end" fill="#64748b" font-size="12" font-weight="700">${moneyShort(tick)}</text>
            `).join("")}
            ${months.map((month, index) => {
              const center = x(index);
              const revenueHeight = pad.top + plotHeight - y(data.revenue[index]);
              const costHeight = pad.top + plotHeight - y(data.cost[index]);
              return `
                <rect x="${center - 23}" y="${y(data.revenue[index])}" width="24" height="${revenueHeight}" rx="7" fill="url(#revenueGradient)">
                  <title>${month} revenue: ${moneyShort(data.revenue[index])}</title>
                </rect>
                <rect x="${center + 5}" y="${y(data.cost[index])}" width="18" height="${costHeight}" rx="6" fill="#64748b" opacity="0.88">
                  <title>${month} cost/expenses: ${moneyShort(data.cost[index])}</title>
                </rect>
                <text x="${center}" y="${height - 18}" text-anchor="middle" fill="#64748b" font-size="14" font-weight="900">${month}</text>
              `;
            }).join("")}
            <polyline points="${polyline(data.minTarget)}" fill="none" stroke="#f59e0b" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"></polyline>
            <polyline points="${polyline(data.maxTarget)}" fill="none" stroke="#101a3a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"></polyline>
            ${data.minTarget.map((value, index) => `<circle cx="${x(index)}" cy="${y(value)}" r="4" fill="#f59e0b"></circle>`).join("")}
            ${data.maxTarget.map((value, index) => `<circle cx="${x(index)}" cy="${y(value)}" r="4" fill="#101a3a"></circle>`).join("")}
          </svg>
          <div class="chart-summary">
            <article class="chart-summary-card"><span>Selected view</span><strong>${data.label}</strong></article>
            <article class="chart-summary-card"><span>${months[currentIndex]} revenue</span><strong>${moneyShort(data.revenue[currentIndex])}</strong></article>
            <article class="chart-summary-card"><span>${months[currentIndex]} cost</span><strong>${moneyShort(data.cost[currentIndex])}</strong></article>
            <article class="chart-summary-card"><span>Net total</span><strong>${moneyShort(net)}</strong></article>
          </div>
        `;
      }

      function roiYears(vehicle) {
        const yearlyNet = net(vehicle) * 12;
        const residualLoss = Math.max(0, vehicle.purchase - vehicle.resale);
        return [1, 2, 3, 4, 5].map((year) => {
          const ageCostFactor = 1 - Math.max(0, year - 2) * 0.06;
          const cumulative = yearlyNet * year * ageCostFactor - residualLoss * (year / 5);
          return Math.round((cumulative / vehicle.purchase) * 100);
        });
      }

      function sellRecommendation(vehicle) {
        const years = roiYears(vehicle);
        const costRatio = vehicle.costs / Math.max(vehicle.gross, 1);
        const age = new Date().getFullYear() - vehicle.year;
        const riskReasons = [];
        if (vehicle.occupancy < 55) riskReasons.push(`occupancy is low at ${vehicle.occupancy}%`);
        if (costRatio > 0.52) riskReasons.push(`monthly cost uses ${Math.round(costRatio * 100)}% of revenue`);
        if (vehicle.mileage > 90000) riskReasons.push(`mileage is high at ${vehicle.mileage.toLocaleString("en-MY")} KM`);
        if (age >= 7) riskReasons.push(`vehicle age is ${age} years`);

        const gains = years.slice(1).map((value, index) => value - years[index]);
        const weakGrowthIndex = gains.findIndex((gain) => gain < 9);
        const sellYear = vehicle.decision === "Sell"
          ? Math.max(2, weakGrowthIndex >= 0 ? weakGrowthIndex + 2 : 3)
          : vehicle.decision === "Monitor"
            ? Math.max(3, weakGrowthIndex >= 0 ? weakGrowthIndex + 2 : 4)
            : 5;
        const reason = riskReasons.length
          ? riskReasons.join(", ")
          : vehicle.decision === "Keep"
            ? "ROI continues improving and operating cost remains controlled"
            : "ROI growth is slowing against operating cost and resale value";
        return { years, sellYear, reason };
      }

      function renderRoi() {
        const focus = vehicles.filter((v) => ["Sell", "Monitor"].includes(v.decision)).slice(0, 3);
        document.getElementById("roiCards").innerHTML = focus.map((vehicle) => {
          const recommendation = sellRecommendation(vehicle);
          const revenueToDate = net(vehicle) * 12 * Math.max(1, new Date().getFullYear() - vehicle.year);
          return `
            <article class="roi-card">
              <div class="roi-top" style="background:${vehicle.accent}">
                <h3>${vehicle.plate} | ${vehicle.brand} ${vehicle.model}</h3>
                <p>${vehicle.location} | Recommendation: ${vehicle.decision}</p>
              </div>
              <div class="roi-body">
                <div class="metric"><span>Revenue performance to date</span><strong>${money(revenueToDate)}</strong></div>
                <div class="metric"><span>Gross revenue/month</span><strong>${money(vehicle.gross)}</strong></div>
                <div class="metric"><span>Total monthly cost</span><strong>${money(vehicle.costs)}</strong></div>
                <div class="metric"><span>Net profit/month</span><strong>${money(net(vehicle))}</strong></div>
                <div class="metric"><span>Purchase / resale</span><strong>${money(vehicle.purchase)} / ${money(vehicle.resale)}</strong></div>
                <div class="roi-performance">
                  ${recommendation.years.map((roi, index) => `
                    <div class="roi-year ${recommendation.sellYear === index + 1 ? "sell-year" : ""}">
                      <span>Year ${index + 1}</span>
                      <strong>${roi}%</strong>
                    </div>
                  `).join("")}
                </div>
                <div class="sell-note">
                  <strong>Sell decision: Year ${recommendation.sellYear}</strong>
                  Sell because ${recommendation.reason}.
                </div>
                <button class="btn primary" data-open="${vehicle.plate}">Open ROI detail</button>
              </div>
            </article>
          `;
        }).join("");
      }

      function openVehicle(plate) {
        const vehicle = vehicleByPlate(plate);
        if (!vehicle) return;
        const recommendation = sellRecommendation(vehicle);
        const revenueToDate = net(vehicle) * 12 * Math.max(1, new Date().getFullYear() - vehicle.year);
        const drawer = document.getElementById("drawer");
        document.getElementById("drawerTitle").textContent = `${vehicle.plate} | ${vehicle.brand} ${vehicle.model}`;
        document.getElementById("drawerSubtitle").textContent = `${vehicle.location} | ${vehicle.year} | ${vehicle.mileage.toLocaleString("en-MY")} KM`;
        document.getElementById("drawerBody").innerHTML = `
          <div class="detail-hero" style="--detail-accent:${vehicle.accent}">
            <h3>${vehicle.plate}</h3>
            <p>${vehicle.brand} ${vehicle.model} | Status: ${vehicle.status} | Recommendation: ${vehicle.decision}</p>
          </div>
          <div class="grid kpis">
            <article class="card kpi"><div class="kpi-label">Occupancy</div><div class="kpi-value">${vehicle.occupancy}%</div><div class="bar"><span style="--w:${vehicle.occupancy}%;--c:${vehicle.occupancy < 55 ? "#b91c1c" : "#243b93"}"></span></div></article>
            <article class="card kpi"><div class="kpi-label">Gross revenue/month</div><div class="kpi-value">${money(vehicle.gross)}</div><div class="kpi-note">From Wahdah.my, Trevabook and Carlifa</div></article>
            <article class="card kpi"><div class="kpi-label">Total cost/month</div><div class="kpi-value">${money(vehicle.costs)}</div><div class="kpi-note">Maintenance, renewal, insurance, road tax, repairs</div></article>
            <article class="card kpi"><div class="kpi-label">Net profit/month</div><div class="kpi-value">${money(net(vehicle))}</div><div class="kpi-note">Used for ROI calculation</div></article>
          </div>
          <article class="card">
            <div class="section-head"><div><h2>ROI Calculation</h2><p>Profit after deducting all maintenance and operating costs.</p></div></div>
            <div class="section-body grid">
              <div class="formula">
                Monthly Net Profit = ${money(vehicle.gross)} - ${money(vehicle.costs)} = ${money(net(vehicle))}
                <br><br>
                Revenue performance to date: ${money(revenueToDate)}
                <br><br>
                ROI = Net Profit / Purchase Cost x 100
              </div>
              <div class="roi-performance">
                ${recommendation.years.map((roi, index) => `
                  <div class="roi-year ${recommendation.sellYear === index + 1 ? "sell-year" : ""}">
                    <span>Year ${index + 1}</span>
                    <strong>${roi}%</strong>
                  </div>
                `).join("")}
              </div>
              <div class="sell-note">
                <strong>Sell decision: Year ${recommendation.sellYear}</strong>
                Sell because ${recommendation.reason}. Estimated resale is ${money(vehicle.resale)}.
              </div>
            </div>
          </article>
          <article class="card">
            <div class="section-head"><div><h2>Admin Actions</h2><p>Clickable actions for the selected vehicle.</p></div></div>
            <div class="section-body toolbar">
              <button class="btn" data-action="booking-${vehicle.plate}">View bookings</button>
              <button class="btn" data-action="service-${vehicle.plate}">Add service</button>
              <button class="btn" data-action="renewal-${vehicle.plate}">Renewal reminder</button>
              <button class="btn" data-action="statement-${vehicle.plate}">Profit statement</button>
              <button class="btn ${vehicle.decision === "Sell" ? "danger" : ""}" data-action="decision-${vehicle.plate}">${vehicle.decision === "Sell" ? "Start sale review" : "Keep / monitor note"}</button>
            </div>
          </article>
        `;
        drawer.classList.add("open");
        drawer.setAttribute("aria-hidden", "false");
      }

      function openModal(title, body) {
        document.getElementById("modalTitle").textContent = title;
        document.getElementById("modalBody").innerHTML = body;
        document.getElementById("modal").classList.add("open");
        document.getElementById("modal").setAttribute("aria-hidden", "false");
      }

      function closeLayer(name) {
        const element = document.getElementById(name);
        element.classList.remove("open");
        element.setAttribute("aria-hidden", "true");
      }

      function switchView(view) {
        document.querySelectorAll(".view").forEach((section) => section.classList.toggle("active", section.id === view));
        document.querySelectorAll("[data-view]").forEach((button) => button.classList.toggle("active", button.dataset.view === view));
        document.getElementById("pageTitle").textContent = pages[view][0];
        document.getElementById("pageSubtitle").textContent = pages[view][1];
      }

      document.addEventListener("click", (event) => {
        const viewButton = event.target.closest("[data-view]");
        const jumpButton = event.target.closest("[data-jump]");
        const modelButton = event.target.closest("[data-model]");
        const openButton = event.target.closest("[data-open]");
        const closeButton = event.target.closest("[data-close]");
        const actionButton = event.target.closest("[data-action]");
        const periodButton = event.target.closest("[data-period]");
        const revenueButton = event.target.closest("[data-revenue]");

        if (viewButton) switchView(viewButton.dataset.view);
        if (jumpButton) switchView(jumpButton.dataset.jump);
        if (modelButton) {
          renderOccupancyDrilldown(modelButton.dataset.model);
          return;
        }
        if (openButton) openVehicle(openButton.dataset.open);
        if (closeButton) closeLayer(closeButton.dataset.close);
        if (periodButton) {
          document.querySelectorAll("[data-period]").forEach((button) => button.classList.toggle("active", button === periodButton));
          renderOccupancy(periodButton.dataset.period);
        }
        if (revenueButton) {
          document.querySelectorAll("[data-revenue]").forEach((button) => button.classList.toggle("active", button === revenueButton));
          renderRevenue(revenueButton.dataset.revenue);
        }
        if (actionButton && !openButton && !jumpButton) {
          const label = actionButton.dataset.action.replaceAll("-", " ");
          openModal("Admin action", `<p><strong>${label}</strong></p><p>This clickable prototype would open the workflow, form, approval queue or report for this action in the production backend.</p>`);
        }
      });

      ["fleetSearch", "fleetPeriodFilter", "brandFilter", "statusFilter"].forEach((id) => {
        document.getElementById(id).addEventListener("input", renderFleet);
        document.getElementById(id).addEventListener("change", renderFleet);
      });

      ["reportPeriodFilter", "reportCoverFilter", "reportLocationFilter", "reportTypeFilter", "reportModelFilter", "reportStatusFilter", "reportStartDate", "reportEndDate"].forEach((id) => {
        document.getElementById(id).addEventListener("input", renderOccupancy);
        document.getElementById(id).addEventListener("change", renderOccupancy);
      });

      renderDashboard();
      renderFleet();
      renderOccupancy();
      renderMaintenance();
      renderRevenue();
      renderRoi();
    </script>
  </body>
</html>
