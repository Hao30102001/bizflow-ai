# bizflow-ai
BIZFLOW AI — Quản lý thu/chi, sổ lịch &amp; xuất hồ sơ thuế TT 152/2025/TT-BTC
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#0f766e" />
  <title>BIZFLOW AI — Sổ & Thuế TT 152/2025/TT-BTC</title>
  <style>
    :root {
      --bg: #f4f7f6;
      --card: #ffffff;
      --ink: #0f172a;
      --muted: #64748b;
      --brand: #0f766e;
      --brand-soft: #ccfbf1;
      --pastel-1: #ecfdf5;
      --pastel-2: #eff6ff;
      --pastel-3: #fefce8;
      --pastel-4: #fdf2f8;
      --line: #e2e8f0;
      --danger: #dc2626;
      --radius: 16px;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--ink);
      padding-bottom: 92px;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: linear-gradient(135deg, #0f766e, #115e59);
      color: #fff;
      padding: 14px 16px 12px;
      box-shadow: 0 4px 16px rgba(15, 118, 110, 0.18);
    }
    .top-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .brand-title { font-size: 17px; font-weight: 700; letter-spacing: 0.2px; }
    .badge {
      font-size: 11px;
      background: rgba(255,255,255,0.18);
      padding: 3px 8px;
      border-radius: 999px;
    }
    .period-bar {
      margin-top: 10px;
      display: grid;
      grid-template-columns: auto 1fr 1fr 1fr auto;
      gap: 6px;
      align-items: center;
    }
    .period-bar button, .period-bar select, .period-bar input {
      height: 36px;
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,0.28);
      background: rgba(255,255,255,0.14);
      color: #fff;
      font-size: 13px;
      padding: 0 8px;
    }
    .period-bar select option { color: var(--ink); background: #fff; }
    .period-bar button { cursor: pointer; font-weight: 600; }

    main { max-width: 760px; margin: 0 auto; padding: 14px; }
    .hero {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 14px;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    .hero small { color: var(--muted); display: block; }
    .hero strong { font-size: 20px; color: var(--brand); }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
      margin-bottom: 12px;
    }
    .kpi {
      border-radius: var(--radius);
      padding: 12px;
      border: 1px solid var(--line);
    }
    .kpi.p1 { background: var(--pastel-1); }
    .kpi.p2 { background: var(--pastel-2); }
    .kpi.p3 { background: var(--pastel-3); }
    .kpi.p4 { background: var(--pastel-4); }
    .kpi .label { font-size: 12px; color: var(--muted); }
    .kpi .val { font-size: 17px; font-weight: 700; margin-top: 4px; }

    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 14px;
      margin-bottom: 12px;
    }
    .card h3 { margin: 0 0 10px; font-size: 15px; }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
    }
    .form-grid .full { grid-column: 1 / -1; }
    label { font-size: 12px; color: var(--muted); display: block; margin-bottom: 4px; }
    input, select, textarea {
      width: 100%;
      padding: 9px 10px;
      border-radius: 10px;
      border: 1px solid var(--line);
      font-size: 14px;
      background: #fff;
      color: var(--ink);
    }
    .btn {
      border: none;
      border-radius: 11px;
      padding: 10px 14px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
    }
    .btn-primary { background: var(--brand); color: #fff; }
    .btn-soft { background: var(--brand-soft); color: var(--brand); }
    .btn-danger { background: #fee2e2; color: var(--danger); }
    .row-actions { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 10px; }

    .tx-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      padding: 10px 0;
      border-bottom: 1px solid var(--line);
      font-size: 13px;
    }
    .tx-item:last-child { border-bottom: none; }
    .amt-in { color: #059669; font-weight: 700; }
    .amt-out { color: var(--danger); font-weight: 700; }

    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    nav.bottom-nav {
      position: fixed;
      left: 0; right: 0; bottom: 0;
      background: #fff;
      border-top: 1px solid var(--line);
      display: grid;
      grid-template-columns: 1fr 1fr 60px 1fr 1fr;
      align-items: center;
      padding: 6px 8px calc(6px + env(safe-area-inset-bottom));
      z-index: 30;
    }
    .nav-btn {
      background: none;
      border: none;
      color: var(--muted);
      font-size: 11px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      cursor: pointer;
      padding: 4px 2px;
    }
    .nav-btn.active { color: var(--brand); font-weight: 700; }
    .fab {
      width: 48px; height: 48px;
      border-radius: 999px;
      border: none;
      background: var(--brand);
      color: #fff;
      font-size: 26px;
      line-height: 1;
      margin: 0 auto;
      box-shadow: 0 6px 16px rgba(15, 118, 110, 0.35);
      cursor: pointer;
    }

    dialog {
      border: none;
      border-radius: 18px;
      padding: 0;
      width: min(94vw, 480px);
      box-shadow: 0 20px 50px rgba(15, 23, 42, 0.25);
    }
    dialog::backdrop { background: rgba(15, 23, 42, 0.45); }
    .modal-body { padding: 16px; }
  </style>
</head>
<body>
  <header>
    <div class="top-row">
      <div class="brand-title">BIZFLOW AI</div>
      <span class="badge" id="syncBadge">TT 152/2025 · LocalStorage</span>
    </div>
    <div class="period-bar" aria-label="Chọn ngày tháng năm">
      <button type="button" id="prevMonthBtn" title="Tháng trước">‹</button>
      <select id="daySelect" aria-label="Ngày"></select>
      <select id="monthSelect" aria-label="Tháng"></select>
      <input id="yearInput" type="number" min="2020" max="2035" aria-label="Năm" />
      <button type="button" id="todayBtn">Nay</button>
    </div>
  </header>

  <main>
    <section class="hero">
      <div>
        <small id="activeDateLabel">Kỳ đang xem</small>
        <strong id="netBalance">0 đ</strong>
      </div>
      <div class="row-actions" style="margin-top:0">
        <button type="button" class="btn btn-soft" id="soundTestBtn">Thử loa SePay</button>
        <button type="button" class="btn btn-primary" id="openManualBtn">+ Nhập thủ công</button>
      </div>
    </section>

    <!-- TAB 1: TỔNG QUAN -->
    <section id="tab-overview" class="tab-panel active">
      <div class="grid-2">
        <div class="kpi p1">
          <div class="label">Thu trong kỳ</div>
          <div class="val" id="kpiIncome">0 đ</div>
        </div>
        <div class="kpi p2">
          <div class="label">Chi trong kỳ</div>
          <div class="val" id="kpiExpense">0 đ</div>
        </div>
        <div class="kpi p3">
          <div class="label">Dự phòng thuế (TT 152)</div>
          <div class="val" id="kpiTax">0 đ</div>
        </div>
        <div class="kpi p4">
          <div class="label">Hạn mức lương gia đình</div>
          <div class="val" id="kpiFamily">0 đ</div>
        </div>
      </div>

      <div class="card">
        <h3>Nhập nhanh / Chỉnh số liệu thủ công theo kỳ</h3>
        <div class="form-grid">
          <div>
            <label for="quickType">Loại giao dịch</label>
            <select id="quickType">
              <option value="income">Thu vào (+)</option>
              <option value="expense">Chi ra (-)</option>
            </select>
          </div>
          <div>
            <label for="quickAmount">Số tiền (VNĐ)</label>
            <input id="quickAmount" type="number" min="0" step="1000" placeholder="VD: 1500000" />
          </div>
          <div>
            <label for="quickLedger">Sổ TT 152/2025</label>
            <select id="quickLedger">
              <option value="S1a">S1a — Doanh thu bán hàng</option>
              <option value="S2a">S2a — Chi phí nguyên vật liệu</option>
              <option value="S2b">S2b — Nhân công / Lương</option>
              <option value="S2e">S2e — Quỹ / Hạn mức gia đình</option>
            </select>
          </div>
          <div>
            <label for="quickDate">Ngày áp dụng (tùy chọn)</label>
            <input id="quickDate" type="date" />
          </div>
          <div class="full">
            <label for="quickNote">Diễn giải / Ghi chú</label>
            <input id="quickNote" type="text" placeholder="VD: Khách chuyển khoản SePay, nhập hàng..." />
          </div>
        </div>
        <div class="row-actions">
          <button type="button" class="btn btn-primary" id="quickAddBtn">Lưu giao dịch</button>
          <button type="button" class="btn btn-soft" id="overridePeriodBtn">Ghi đè số liệu kỳ thủ công</button>
        </div>
      </div>

      <div class="card">
        <h3>Giao dịch trong tháng/năm đang chọn</h3>
        <div id="txList"></div>
      </div>
    </section>

    <!-- TAB 2: SỔ LỊCH -->
    <section id="tab-calendar" class="tab-panel">
      <div class="card">
        <h3>Sổ lịch theo ngày (đồng bộ thanh Ngày/Tháng/Năm)</h3>
        <p style="margin:0 0 10px;color:var(--muted);font-size:13px">
          Đổi ngày ở thanh trên cùng để lọc đúng bút toán của ngày đó, hoặc bấm nhập thủ công cho bất kỳ ngày nào.
        </p>
        <div id="dayTxList"></div>
      </div>
    </section>

    <!-- TAB 3: THUẾ / HỒ SƠ -->
    <section id="tab-tax" class="tab-panel">
      <div class="card">
        <h3>Pre-export Gate — Tổng hợp TT 152/2025/TT-BTC</h3>
        <p id="taxSummary" style="font-size:14px;line-height:1.5"></p>
        <div class="row-actions">
          <button type="button" class="btn btn-primary" id="exportJsonBtn">Xuất bản sao lưu JSON</button>
        </div>
      </div>
    </section>

    <!-- TAB 4: CÀI ĐẶT -->
    <section id="tab-settings" class="tab-panel">
      <div class="card">
        <h3>Cấu hình hạn mức & dữ liệu</h3>
        <div class="form-grid">
          <div>
            <label for="familyLimitInput">Hạn mức lương gia đình (VNĐ/tháng)</label>
            <input id="familyLimitInput" type="number" min="0" step="500000" />
          </div>
          <div>
            <label for="taxRateInput">Tỷ lệ trích thuế ước tính (%)</label>
            <input id="taxRateInput" type="number" min="0" max="50" step="0.5" />
          </div>
        </div>
        <div class="row-actions">
          <button type="button" class="btn btn-primary" id="saveSettingsBtn">Lưu cấu hình</button>
          <button type="button" class="btn btn-danger" id="resetDataBtn">Xóa dữ liệu cục bộ</button>
        </div>
      </div>
    </section>
  </main>

  <dialog id="manualDialog">
    <form method="dialog" class="modal-body" id="manualForm">
      <h3 style="margin:0 0 10px">Nhập thủ công giao dịch / số liệu</h3>
      <div class="form-grid">
        <div>
          <label for="mDate">Ngày / Tháng / Năm</label>
          <input id="mDate" type="date" required />
        </div>
        <div>
          <label for="mType">Loại</label>
          <select id="mType">
            <option value="income">Thu vào (+)</option>
            <option value="expense">Chi ra (-)</option>
          </select>
        </div>
        <div>
          <label for="mAmount">Số tiền (VNĐ)</label>
          <input id="mAmount" type="number" min="0" step="1000" required />
        </div>
        <div>
          <label for="mLedger">Sổ TT 152</label>
          <select id="mLedger">
            <option value="S1a">S1a</option>
            <option value="S2a">S2a</option>
            <option value="S2b">S2b</option>
            <option value="S2e">S2e</option>
          </select>
        </div>
        <div class="full">
          <label for="mNote">Ghi chú</label>
          <input id="mNote" type="text" placeholder="Nhập nội dung..." />
        </div>
      </div>
      <div class="row-actions">
        <button type="submit" class="btn btn-primary">Lưu vào kỳ</button>
        <button type="button" class="btn btn-soft" id="closeModalBtn">Đóng</button>
      </div>
    </form>
  </dialog>

  <nav class="bottom-nav">
    <button type="button" class="nav-btn active" data-tab="overview">Tổng quan</button>
    <button type="button" class="nav-btn" data-tab="calendar">Sổ lịch</button>
    <button type="button" class="fab" id="fabAdd" title="Nhập thủ công">+</button>
    <button type="button" class="nav-btn" data-tab="tax">Thuế</button>
    <button type="button" class="nav-btn" data-tab="settings">Cài đặt</button>
  </nav>

  <script>
    const STORAGE_KEY = "bizflow_ai_state_v1";
    const now = new Date();
    const defaultState = {
      period: {
        year: now.getFullYear(),
        month: now.getMonth() + 1,
        day: now.getDate()
      },
      settings: {
        familyLimit: 15000000,
        taxRate: 4.5
      },
      manualOverrides: {}, // key: "YYYY-MM" -> { income, expense }
      transactions: []
    };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(defaultState);
        return { ...structuredClone(defaultState), ...JSON.parse(raw) };
      } catch {
        return structuredClone(defaultState);
      }
    }

    let state = loadState();
    const saveState = () => localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    const fmt = (n) => new Intl.NumberFormat("vi-VN").format(Math.round(Number(n) || 0)) + " đ";
    const pad2 = (n) => String(n).padStart(2, "0");
    const periodKey = (y, m) => `${y}-${pad2(m)}`;
    const fullDateStr = (y, m, d) => `${y}-${pad2(m)}-${pad2(d)}`;

    function playSePayBeep() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(880, ctx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(1320, ctx.currentTime + 0.14);
        gain.gain.setValueAtTime(0.15, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.35);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.36);
      } catch {}
    }

    function syncDateControls() {
      const { year, month, day } = state.period;
      const daysInMonth = new Date(year, month, 0).getDate();
      const clampedDay = Math.min(day, daysInMonth);
      state.period.day = clampedDay;

      const daySel = document.getElementById("daySelect");
      daySel.innerHTML = Array.from({ length: daysInMonth }, (_, i) => {
        const d = i + 1;
        return `<option value="${d}" ${d === clampedDay ? "selected" : ""}>Ngày ${pad2(d)}</option>`;
      }).join("");

      const monthSel = document.getElementById("monthSelect");
      monthSel.innerHTML = Array.from({ length: 12 }, (_, i) => {
        const m = i + 1;
        return `<option value="${m}" ${m === month ? "selected" : ""}>Tháng ${pad2(m)}</option>`;
      }).join("");

      document.getElementById("yearInput").value = year;
      const iso = fullDateStr(year, month, clampedDay);
      document.getElementById("quickDate").value = iso;
      document.getElementById("mDate").value = iso;
      document.getElementById("activeDateLabel").textContent =
        `Kỳ đang xem: ${pad2(clampedDay)}/${pad2(month)}/${year}`;
    }

    function render() {
      syncDateControls();
      const { year, month, day } = state.period;
      const key = periodKey(year, month);
      const isoDay = fullDateStr(year, month, day);

      const monthTx = state.transactions.filter((t) => t.date.startsWith(key));
      let income = monthTx.filter((t) => t.type === "income").reduce((s, t) => s + t.amount, 0);
      let expense = monthTx.filter((t) => t.type === "expense").reduce((s, t) => s + t.amount, 0);

      if (state.manualOverrides[key]) {
        income = state.manualOverrides[key].income;
        expense = state.manualOverrides[key].expense;
      }

      const taxEst = income * (Number(state.settings.taxRate || 0) / 100);
      const net = income - expense;

      document.getElementById("netBalance").textContent = fmt(net);
      document.getElementById("kpiIncome").textContent = fmt(income);
      document.getElementById("kpiExpense").textContent = fmt(expense);
      document.getElementById("kpiTax").textContent = fmt(taxEst);
      document.getElementById("kpiFamily").textContent = fmt(state.settings.familyLimit);

      const renderList = (elId, list) => {
        const el = document.getElementById(elId);
        if (!list.length) {
          el.innerHTML = `<div style="color:var(--muted);font-size:13px">Chưa có giao dịch nào trong kỳ này.</div>`;
          return;
        }
        el.innerHTML = list.map((t) => `
          <div class="tx-item">
            <div>
              <strong>${t.ledger}</strong> · ${t.note || "Giao dịch thủ công"}
              <div style="color:var(--muted);font-size:11px">${t.date}</div>
            </div>
            <div style="display:flex;align-items:center;gap:8px">
              <span class="${t.type === "income" ? "amt-in" : "amt-out"}">
                ${t.type === "income" ? "+" : "-"}${fmt(t.amount)}
              </span>
              <button type="button" class="btn btn-danger" style="padding:4px 8px;font-size:11px" data-del="${t.id}">Xóa</button>
            </div>
          </div>
        `).join("");
      };

      renderList("txList", monthTx);
      renderList("dayTxList", state.transactions.filter((t) => t.date === isoDay));

      document.getElementById("taxSummary").textContent =
        `Kỳ ${key} (thuế suất ${state.settings.taxRate}%): Doanh thu ${fmt(income)}, Chi phí ${fmt(expense)}, Dự phòng thuế ${fmt(taxEst)}.`;
      document.getElementById("familyLimitInput").value = state.settings.familyLimit;
      document.getElementById("taxRateInput").value = state.settings.taxRate;

      document.querySelectorAll("[data-del]").forEach((btn) => {
        btn.onclick = () => {
          state.transactions = state.transactions.filter((x) => x.id !== btn.dataset.del);
          saveState();
          render();
        };
      });
    }

    function addTx({ date, type, amount, ledger, note }) {
      const val = Number(amount);
      if (!val || val <= 0) return;
      const key = date.slice(0, 7);
      if (state.manualOverrides[key]) delete state.manualOverrides[key];
      state.transactions.unshift({
        id: String(Date.now()) + Math.random().toString(16).slice(2, 6),
        date,
        type,
        amount: val,
        ledger,
        note: note.trim()
      });
      saveState();
      render();
    }

    document.getElementById("daySelect").onchange = (e) => {
      state.period.day = Number(e.target.value);
      saveState(); render();
    };
    document.getElementById("monthSelect").onchange = (e) => {
      state.period.month = Number(e.target.value);
      saveState(); render();
    };
    document.getElementById("yearInput").onchange = (e) => {
      const y = Number(e.target.value);
      if (y >= 2020 && y <= 2035) { state.period.year = y; saveState(); render(); }
    };
    document.getElementById("prevMonthBtn").onclick = () => {
      let { year, month } = state.period;
      month -= 1;
      if (month < 1) { month = 12; year -= 1; }
      state.period = { year, month, day: 1 };
      saveState(); render();
    };
    document.getElementById("todayBtn").onclick = () => {
      const d = new Date();
      state.period = { year: d.getFullYear(), month: d.getMonth() + 1, day: d.getDate() };
      saveState(); render();
    };

    document.getElementById("quickAddBtn").onclick = () => {
      const fallbackDate = fullDateStr(state.period.year, state.period.month, state.period.day);
      addTx({
        date: document.getElementById("quickDate").value || fallbackDate,
        type: document.getElementById("quickType").value,
        amount: document.getElementById("quickAmount").value,
        ledger: document.getElementById("quickLedger").value,
        note: document.getElementById("quickNote").value
      });
      document.getElementById("quickAmount").value = "";
      document.getElementById("quickNote").value = "";
    };

    document.getElementById("overridePeriodBtn").onclick = () => {
      const key = periodKey(state.period.year, state.period.month);
      const inc = prompt(`Nhập tổng THU thủ công cho kỳ ${key} (VNĐ):`, "0");
      if (inc === null) return;
      const exp = prompt(`Nhập tổng CHI thủ công cho kỳ ${key} (VNĐ):`, "0");
      if (exp === null) return;
      state.manualOverrides[key] = { income: Number(inc) || 0, expense: Number(exp) || 0 };
      saveState(); render();
    };

    const dialog = document.getElementById("manualDialog");
    const openModal = () => {
      document.getElementById("mDate").value =
        fullDateStr(state.period.year, state.period.month, state.period.day);
      dialog.showModal();
    };
    document.getElementById("openManualBtn").onclick = openModal;
    document.getElementById("fabAdd").onclick = openModal;
    document.getElementById("closeModalBtn").onclick = () => dialog.close();
    document.getElementById("manualForm").onsubmit = (e) => {
      e.preventDefault();
      addTx({
        date: document.getElementById("mDate").value,
        type: document.getElementById("mType").value,
        amount: document.getElementById("mAmount").value,
        ledger: document.getElementById("mLedger").value,
        note: document.getElementById("mNote").value
      });
      document.getElementById("mAmount").value = "";
      document.getElementById("mNote").value = "";
      dialog.close();
    };

    document.getElementById("soundTestBtn").onclick = playSePayBeep;
    document.getElementById("saveSettingsBtn").onclick = () => {
      state.settings.familyLimit = Number(document.getElementById("familyLimitInput").value) || 0;
      state.settings.taxRate = Number(document.getElementById("taxRateInput").value) || 0;
      saveState(); render();
    };
    document.getElementById("resetDataBtn").onclick = () => {
      if (!confirm("Xóa toàn bộ giao dịch và cấu hình cục bộ?")) return;
      state = structuredClone(defaultState);
      saveState(); render();
    };
    document.getElementById("exportJsonBtn").onclick = () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `bizflow-backup-${periodKey(state.period.year, state.period.month)}.json`;
      a.click();
      URL.revokeObjectURL(url);
    };

    document.querySelectorAll(".nav-btn").forEach((btn) => {
      btn.onclick = () => {
        document.querySelectorAll(".nav-btn").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        document.querySelectorAll(".tab-panel").forEach((p) => p.classList.remove("active"));
        document.getElementById("tab-" + btn.dataset.tab).classList.add("active");
      };
    });

    render();
  </script>
</body>
</html>
