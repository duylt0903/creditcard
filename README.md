<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Quản lý thẻ tín dụng</title>
<style>
:root{
  --bg:#f1f5f9;
  --surface:#ffffff;
  --ink:#0f172a;
  --muted:#64748b;
  --line:#e2e8f0;
  --line-soft:#f1f5f9;
  --primary:#2563eb;
  --primary-soft:#eff6ff;
  --green:#059669;
  --green-soft:#ecfdf5;
  --red:#dc2626;
  --red-soft:#fef2f2;
  --shadow-sm:0 1px 3px rgba(15,23,42,.04),0 1px 2px rgba(15,23,42,.03);
  --shadow-md:0 10px 25px -5px rgba(15,23,42,.06),0 4px 10px -4px rgba(15,23,42,.03);
  --radius:16px;
}
*{box-sizing:border-box}
body{
  margin:0;
  background:var(--bg);
  font:14px/1.5 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  color:var(--ink);
  -webkit-font-smoothing:antialiased;
}
header{
  background:linear-gradient(135deg,#0f172a 0%,#1e293b 55%,#0f172a 100%);
  color:#fff;
  padding:28px max(20px,calc((100% - 1240px)/2)) 68px;
  position:relative;
  overflow:hidden;
}
header:before{
  content:"";
  position:absolute;
  width:420px;height:420px;
  background:radial-gradient(circle,rgba(56,189,248,.18) 0%,transparent 70%);
  top:-180px;right:5%;
  pointer-events:none;
}
.header-inner{display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap}
header h1{font-size:24px;margin:0;font-weight:800;letter-spacing:-.02em}
header p{margin:4px 0 0;color:#94a3b8;font-size:13px}

main{max-width:1240px;margin:-44px auto 48px;padding:0 20px;position:relative;z-index:2}

/* KPI Stats */
.stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px;margin-bottom:26px}
.stat{
  background:var(--surface);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:18px 20px;
  box-shadow:var(--shadow-md);
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  position:relative;
  overflow:hidden;
}
.stat:before{
  content:"";
  position:absolute;
  left:0;top:0;bottom:0;width:4px;
  background:var(--stat-accent,var(--primary));
}
.stat .label{color:var(--muted);font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:.05em}
.stat .value{font-size:24px;font-weight:800;margin-top:8px;letter-spacing:-.03em;font-variant-numeric:tabular-nums;color:var(--ink)}

/* Section titles */
.section-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin:26px 0 14px;flex-wrap:wrap}
.section-title-group{display:flex;align-items:center;gap:10px}
.section-accent{width:4px;height:20px;border-radius:99px;background:var(--sec-color,var(--primary));flex-shrink:0}
.section-head h2{font-size:16.5px;font-weight:800;margin:0;color:var(--ink);letter-spacing:-.01em}

/* Credit Cards Grid */
.cards{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px}
.bank-card{
  background:var(--card-bg);
  color:var(--card-ink);
  border-radius:18px;
  padding:20px;
  box-shadow:0 12px 24px -8px var(--card-shadow);
  position:relative;
  overflow:hidden;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  transition:transform .2s ease,box-shadow .2s ease;
  border:1px solid rgba(255,255,255,.25);
}
.bank-card:hover{transform:translateY(-3px);box-shadow:0 16px 30px -8px var(--card-shadow)}
.bank-card:before{
  content:"";
  position:absolute;
  width:150px;height:150px;border-radius:50%;
  right:-45px;top:-55px;
  background:rgba(255,255,255,.16);
  pointer-events:none;
}
.bank-card:after{
  content:"";
  position:absolute;
  width:100px;height:100px;border-radius:50%;
  right:20px;bottom:-55px;
  background:rgba(255,255,255,.1);
  pointer-events:none;
}
.bank-top{display:flex;justify-content:space-between;align-items:flex-start;gap:8px;position:relative;z-index:1}
.bank-name{font-weight:800;font-size:16px;letter-spacing:.01em}
.bank-badge{
  font-size:10.5px;font-weight:700;
  padding:3px 9px;border-radius:99px;
  background:var(--badge-bg);
  color:var(--card-ink);
  backdrop-filter:blur(4px);
}
.bank-meta{font-size:12px;opacity:.85;margin-top:3px;position:relative;z-index:1}
.bank-spend-box{margin:16px 0 10px;position:relative;z-index:1}
.bank-spend-lbl{font-size:11px;text-transform:uppercase;letter-spacing:.04em;opacity:.8;font-weight:600}
.bank-amount{font-size:23px;font-weight:800;letter-spacing:-.03em;margin-top:2px;font-variant-numeric:tabular-nums}
.progress{height:6px;background:var(--bar-bg);border-radius:99px;overflow:hidden;margin:8px 0 10px;position:relative;z-index:1}
.progress span{display:block;height:100%;background:var(--bar-fill);border-radius:99px;transition:width .35s ease}
.minirow{display:flex;justify-content:space-between;align-items:center;font-size:12px;gap:8px;position:relative;z-index:1;font-variant-numeric:tabular-nums}
.minirow span{opacity:.88}
.minirow b{font-weight:750}
.rem-highlight{
  background:var(--rem-bg);
  padding:6px 10px;
  border-radius:10px;
  margin-top:4px;
}
.rem-highlight span{font-size:11.5px;font-weight:700;opacity:.92}
.rem-highlight b{font-size:15.5px;font-weight:850;letter-spacing:-.02em}
.card-divider{height:1px;background:var(--divider-bg);margin:10px 0;position:relative;z-index:1}

/* Clear 2-Line Statement Reminders on Card */
.due-list{
  display:flex;
  flex-direction:column;
  gap:6px;
  margin-top:8px;
  position:relative;
  z-index:1;
  font-size:11px;
  font-variant-numeric:tabular-nums;
}
.due-line{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:6px;
  padding:7px 8px;
  border-radius:10px;
  background:var(--rem-bg);
}
.due-line-body{
  display:flex;
  flex-direction:column;
  gap:2px;
  min-width:0;
  flex:1;
}
.due-line-top{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:4px;
  font-weight:800;
  line-height:1.25;
}
.due-cycle-tag{
  white-space:nowrap;
}
.due-date-pill{
  font-size:10px;
  font-weight:800;
  padding:1px 5px;
  border-radius:5px;
  background:rgba(255,255,255,.18);
  white-space:nowrap;
}
.bank-card[style*="#0f172a"] .due-date-pill{
  background:rgba(15,23,42,.12);
}
.due-amt-line{
  font-size:11.5px;
  font-weight:850;
  letter-spacing:-.01em;
  line-height:1.25;
}
.due-check-btn{
  display:inline-flex;
  align-items:center;
  gap:4px;
  border:1px solid currentColor;
  background:rgba(255,255,255,.14);
  color:inherit;
  border-radius:7px;
  padding:4px 6px;
  font-size:10px;
  font-weight:800;
  cursor:pointer;
  flex-shrink:0;
  transition:all .15s ease;
}
.due-check-btn:hover{background:rgba(255,255,255,.28)}
.due-check-btn.paid{
  background:#ffffff;
  color:#059669;
  border-color:#ffffff;
  box-shadow:0 2px 6px rgba(0,0,0,.12);
}
.due-box{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  width:13px;height:13px;
  border-radius:4px;
  border:1.5px solid currentColor;
  font-size:9.5px;
  line-height:1;
}
.due-check-btn.paid .due-box{
  background:#059669;
  color:#ffffff;
  border-color:#059669;
}
.due-placeholder-badge{
  font-size:10px;
  font-weight:700;
  opacity:.72;
  flex-shrink:0;
  padding:4px 6px;
  border-radius:7px;
  border:1px dashed currentColor;
}

/* Tabs */
.tabs-bar{
  display:inline-flex;
  background:#e2e8f0;
  padding:4px;
  border-radius:12px;
  gap:4px;
  margin:28px 0 18px;
}
.tab{
  border:0;
  background:transparent;
  border-radius:9px;
  padding:9px 18px;
  font-weight:700;
  font-size:13.5px;
  color:#475569;
  cursor:pointer;
  transition:all .15s ease;
}
.tab.active{background:#fff;color:var(--ink);box-shadow:var(--shadow-sm)}
.panel{display:none}.panel.active{display:block}

/* Cards & Forms */
.card{
  background:var(--surface);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:20px;
  box-shadow:var(--shadow-sm);
  min-width:0;
}
.formgrid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px}
.field{display:flex;flex-direction:column;gap:6px}
.field label{font-size:12px;font-weight:700;color:#475569}
.field input,.field select,.field textarea{
  width:100%;
  border:1px solid #cbd5e1;
  border-radius:10px;
  padding:10px 12px;
  background:#fff;
  color:var(--ink);
  font:inherit;
  min-width:0;
  transition:border-color .15s,box-shadow .15s;
}
.field input:focus,.field select:focus,.field textarea:focus{
  outline:none;
  border-color:var(--primary);
  box-shadow:0 0 0 3px rgba(37,99,235,.12);
}
.span2{grid-column:span 2}
.switchrow{
  display:flex;align-items:center;gap:11px;
  background:#f8fafc;
  border:1px solid var(--line);
  border-radius:10px;
  padding:10px 12px;
  margin-top:auto;
}
.switch{position:relative;width:40px;height:22px;display:inline-block;flex-shrink:0}
.switch input{opacity:0;width:0;height:0}
.slider{position:absolute;inset:0;border-radius:99px;background:#cbd5e1;cursor:pointer;transition:.2s}
.slider:before{content:"";position:absolute;width:16px;height:16px;left:3px;top:3px;background:#fff;border-radius:50%;transition:.2s;box-shadow:0 1px 2px rgba(0,0,0,.2)}
.switch input:checked+.slider{background:var(--green)}
.switch input:checked+.slider:before{transform:translateX(18px)}
.switch-label{font-size:13px;font-weight:700;color:var(--ink)}

.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:18px;padding-top:16px;border-top:1px solid var(--line-soft)}
.btn{
  border:0;border-radius:10px;padding:10px 18px;font-weight:700;font-size:13.5px;
  cursor:pointer;background:var(--primary);color:#fff;transition:filter .15s,transform .1s;
}
.btn:hover{filter:brightness(1.06)}
.btn:active{transform:scale(.99)}
.btn.secondary{background:#f1f5f9;color:#334155}
.btn.edit{background:var(--primary-soft);color:var(--primary);padding:6px 11px;font-size:12px;border-radius:8px}
.btn.danger{background:var(--red-soft);color:var(--red);padding:6px 11px;font-size:12px;border-radius:8px}
.action-group{display:inline-flex;gap:6px;align-items:center}
button:disabled{opacity:.45;cursor:not-allowed}

/* Filters */
.filterrow{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.filterrow select,.filterrow input{
  border:1px solid #cbd5e1;border-radius:9px;padding:8px 12px;
  background:#fff;color:var(--ink);font:inherit;font-size:13px;
}
.filterrow label{font-size:12.5px;font-weight:600;color:var(--muted)}

/* Tables - Enhanced Header Distinction & Readability */
.table-card{
  background:var(--surface);
  border:1px solid #cbd5e1;
  border-radius:var(--radius);
  box-shadow:var(--shadow-sm);
  overflow:hidden;
  margin-bottom:8px;
}
.tablewrap{overflow:auto;background:#fff}
table{border-collapse:collapse;width:100%;min-width:760px}
thead th{
  font-size:11.5px;
  font-weight:800;
  text-transform:uppercase;
  letter-spacing:.05em;
  color:#f8fafc;
  background:#1e293b;
  padding:13px 14px;
  border-bottom:2px solid #0f172a;
  border-right:1px solid rgba(255,255,255,.08);
  text-align:left;
  white-space:nowrap;
}
thead th:last-child{border-right:0}
thead th.right{text-align:right}
.table-cashback thead th{background:#064e3b;border-bottom-color:#022c22}
.table-settings thead th{background:#312e81;border-bottom-color:#1e1b4b}

td{
  padding:12px 14px;
  border-bottom:1px solid #e2e8f0;
  border-right:1px solid #f1f5f9;
  text-align:left;
  white-space:nowrap;
  font-size:13.5px;
  font-variant-numeric:tabular-nums;
}
td:last-child{border-right:0}
tbody tr:nth-child(even){background:#f8fafc}
tbody tr:hover{background:#eff6ff}
tr:last-child td{border-bottom:0}
.right{text-align:right}
.num-bold{font-weight:750;color:var(--ink)}

/* Pills & Tags */
.pill{display:inline-flex;align-items:center;border-radius:99px;padding:3px 9px;font-size:11px;font-weight:750;letter-spacing:.01em}
.yes{background:var(--green-soft);color:var(--green)}
.no{background:#f1f5f9;color:#64748b}
.warn{background:#fff7ed;color:#ea580c}
.tag{background:var(--primary-soft);color:var(--primary)}
.card-dot{display:inline-block;width:8px;height:8px;border-radius:50%;margin-right:7px;vertical-align:middle}
.muted{color:var(--muted);font-size:12.5px}
.sub-cell{color:var(--muted);font-size:12px;margin-top:2px}
.empty{text-align:center;padding:36px 20px;color:var(--muted);font-size:13.5px}

/* Modal Edit */
.modal-backdrop{
  position:fixed;inset:0;background:rgba(15,23,42,.5);
  backdrop-filter:blur(2px);
  display:none;align-items:center;justify-content:center;
  padding:16px;z-index:50;
}
.modal-backdrop.open{display:flex}
.modal-box{
  background:#fff;border-radius:16px;border:1px solid var(--line);
  width:100%;max-width:440px;padding:22px;
  box-shadow:0 20px 35px -10px rgba(15,23,42,.25);
}
.modal-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.modal-head h3{margin:0;font-size:16px;font-weight:800;color:var(--ink)}
.modal-close{border:0;background:#f1f5f9;color:#475569;width:30px;height:30px;border-radius:8px;cursor:pointer;font-weight:700}
.modal-fields{display:flex;flex-direction:column;gap:13px}
.modal-actions{display:flex;justify-content:flex-end;gap:10px;margin-top:20px;padding-top:14px;border-top:1px solid var(--line-soft)}

@media(max-width:1024px){
  .stats,.cards{grid-template-columns:repeat(2,minmax(0,1fr))}
  .formgrid{grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media(max-width:600px){
  header{padding:24px 16px 60px}
  main{padding:0 14px}
  .stats,.cards,.formgrid{grid-template-columns:1fr}
  .span2{grid-column:auto}
  .stat .value{font-size:22px}
}
</style>
</head>
<body>
<header>
  <div class="header-inner">
    <div>
      <h1>Quản lý thẻ tín dụng</h1>
      <p>Chi tiêu · Hoàn tiền · Hạn mức · Phí thẻ</p>
    </div>
    <button type="button" id="openSyncBtn" style="border:1px solid rgba(255,255,255,.22);background:rgba(255,255,255,.1);color:#fff;border-radius:10px;padding:9px 14px;font-weight:700;font-size:12.5px;cursor:pointer">☁ Đồng bộ / Xuất JSON</button>
  </div>
</header>

<main>
  <div class="stats">
    <div class="stat" style="--stat-accent:#2563eb">
      <div class="label">Tổng hạn mức</div>
      <div class="value" id="totalLimit">221,000,000 ₫</div>
    </div>
    <div class="stat" style="--stat-accent:#f97316">
      <div class="label">Tổng nợ hiện tại</div>
      <div class="value" id="totalDebt">0 ₫</div>
    </div>
    <div class="stat" style="--stat-accent:#059669">
      <div class="label">Tổng hạn mức còn lại</div>
      <div class="value" id="totalRemainingLimit">221,000,000 ₫</div>
    </div>
    <div class="stat" style="--stat-accent:#64748b">
      <div class="label">Tổng chi tiêu của kỳ này</div>
      <div class="value" id="totalCurrentCycleSpend">0 ₫</div>
    </div>
  </div>

  <div class="section-head">
    <div class="section-title-group">
      <span class="section-accent" style="--sec-color:#2563eb"></span>
      <h2>Danh sách thẻ</h2>
    </div>
  </div>
  <div class="cards" id="cardGrid"></div>

  <div class="tabs-bar">
    <button class="tab active" data-tab="transactions">Giao dịch & Hoàn tiền</button>
    <button class="tab" data-tab="settings">Cấu hình thẻ</button>
  </div>

  <section class="panel active" id="transactions">
    <div class="section-head" style="margin-top:6px">
      <div class="section-title-group">
        <span class="section-accent" style="--sec-color:#2563eb"></span>
        <h2>Thêm giao dịch mới</h2>
      </div>
    </div>
    <div class="card">
      <form id="transactionForm">
        <div class="formgrid">
          <div class="field"><label>Ngày giao dịch</label><input type="date" id="date" required></div>
          <div class="field"><label>Thẻ sử dụng</label><select id="card" required></select></div>
          <div class="field"><label>Số tiền (VNĐ)</label><input type="number" id="amount" min="1" step="1" placeholder="250000" required></div>
          <div class="field"><label>Mã MCC</label><input id="mcc" inputmode="numeric" placeholder="5411"></div>
          <div class="field"><label>Hình thức</label><select id="channel"><option value="Online">Online</option><option value="Offline">Offline</option></select></div>
          <div class="field"><label>Loại giao dịch</label><select id="type"><option value="purchase">Chi tiêu</option><option value="refund">Hoàn/huỷ giao dịch</option><option value="payment">Thanh toán</option><option value="cashback_payment">Thanh toán bằng tiền hoàn</option><option value="fee">Phí thẻ</option></select></div>
          <div class="field span2"><label>Nội dung giao dịch</label><input id="description" placeholder="Mua hàng siêu thị / Thanh toán dư nợ"></div>
          <div class="field span2"><label>Liên kết giao dịch gốc (nếu là refund)</label><select id="linked"><option value="">Không chọn</option></select></div>
          <div class="switchrow"><label class="switch"><input type="checkbox" id="eligible" checked><span class="slider"></span></label><span class="switch-label">Đủ điều kiện hoàn tiền</span></div>
          <div class="switchrow"><label class="switch"><input type="checkbox" id="isInstallment"><span class="slider"></span></label><span class="switch-label">Giao dịch trả góp</span></div>
          <div class="field" id="installmentTermWrap" style="display:none"><label>Kỳ hạn trả góp</label><select id="installmentTerm"><option value="3">3 tháng</option><option value="6">6 tháng</option><option value="9">9 tháng</option><option value="12">12 tháng</option></select></div>
        </div>
        <div class="actions">
          <button class="btn" type="submit">＋ Lưu giao dịch</button>
          <button class="btn secondary" type="reset">Làm mới</button>
        </div>
      </form>
    </div>

    <div class="section-head">
      <div class="section-title-group">
        <span class="section-accent" style="--sec-color:#059669"></span>
        <h2>Hoàn tiền dự kiến theo kỳ</h2>
      </div>
      <div class="filterrow">
        <label for="cashbackMonth">Kỳ sao kê:</label>
        <input type="month" id="cashbackMonth">
      </div>
    </div>
    <div class="table-card table-cashback">
      <div class="tablewrap">
        <table style="min-width:720px">
          <thead>
            <tr>
              <th>Thẻ</th>
              <th class="right">Chi tiêu hợp lệ (ĐK)</th>
              <th class="right">Điều kiện tối thiểu</th>
              <th>Tiến độ điều kiện</th>
              <th class="right">Hoàn tiền dự kiến</th>
              <th>Chi tiết ưu đãi</th>
            </tr>
          </thead>
          <tbody id="cashbackRows"></tbody>
        </table>
      </div>
    </div>

    <div class="section-head">
      <div class="section-title-group">
        <span class="section-accent" style="--sec-color:#0f172a"></span>
        <h2>Lịch sử giao dịch <span class="muted" id="transactionCount" style="font-weight:500;margin-left:6px"></span></h2>
      </div>
      <div class="filterrow">
        <select id="filterCard"><option value="">Tất cả thẻ</option></select>
        <select id="filterType"><option value="">Tất cả loại</option><option value="purchase">Chi tiêu</option><option value="refund">Refund</option><option value="payment">Thanh toán</option><option value="cashback_payment">Thanh toán bằng tiền hoàn</option><option value="fee">Phí thẻ</option></select>
        <input type="month" id="filterMonth" title="Lọc theo kỳ sao kê">
      </div>
    </div>
    <div class="table-card">
      <div class="tablewrap">
        <table>
          <thead>
            <tr>
              <th>Ngày</th>
              <th>Kỳ sao kê</th>
              <th>Thẻ</th>
              <th>Nội dung</th>
              <th>MCC</th>
              <th>Hình thức</th>
              <th>Hoàn tiền</th>
              <th class="right">Số tiền</th>
              <th class="right">Hoàn dự kiến</th>
              <th>Thao tác</th>
            </tr>
          </thead>
          <tbody id="transactionRows"></tbody>
        </table>
      </div>
    </div>
  </section>

  <section class="panel" id="settings">
    <div class="section-head" style="margin-top:6px">
      <div class="section-title-group">
        <span class="section-accent" style="--sec-color:#4f46e5"></span>
        <h2>Cấu hình thẻ hiện tại</h2>
      </div>
    </div>
    <div class="table-card table-settings">
      <div class="tablewrap">
        <table>
          <thead>
            <tr>
              <th>Thẻ</th>
              <th class="right">Hạn mức</th>
              <th>Ngày sao kê</th>
              <th>Hạn thanh toán</th>
              <th>Tỷ lệ & Trần hoàn</th>
              <th>Điều kiện áp dụng</th>
              <th>Phí thường niên</th>
            </tr>
          </thead>
          <tbody id="settingsRows"></tbody>
        </table>
      </div>
    </div>
  </section>
</main>

<!-- Modal Đồng bộ JSONBin & Sao lưu JSON -->
<div class="modal-backdrop" id="syncModal">
  <div class="modal-box" style="max-width:540px">
    <div class="modal-head">
      <h3>Đồng bộ dữ liệu (JSONBin & Sao lưu)</h3>
      <button type="button" class="modal-close" id="closeSyncModal">✕</button>
    </div>
    <div class="modal-fields">
      <div class="field">
        <label>JSONBin Bin ID</label>
        <input id="jbBinId" placeholder="VD: 675a1b2c3d4e5f67890abcde">
      </div>
      <div class="field">
        <label>JSONBin X-Master-Key (hoặc X-Access-Key)</label>
        <input id="jbApiKey" type="password" placeholder="Dán API Key của JSONBin">
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <button type="button" class="btn" id="jbPushBtn">↑ Đẩy lên JSONBin</button>
        <button type="button" class="btn secondary" id="jbPullBtn">↓ Tải từ JSONBin</button>
      </div>
      <div id="jbStatus" class="muted" style="min-height:18px"></div>
      <hr style="border:0;border-top:1px solid var(--line);margin:4px 0">
      <div class="field">
        <label>Dữ liệu hiện tại (JSON — copy dán vào JSONBin hoặc lưu sang máy khác)</label>
        <textarea id="jsonBackupBox" rows="6" style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12px"></textarea>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <button type="button" class="btn secondary" id="copyJsonBtn">Copy dữ liệu</button>
        <button type="button" class="btn secondary" id="applyJsonBtn">Nạp JSON từ ô trên</button>
      </div>
    </div>
  </div>
</div>

<!-- Modal chỉnh sửa giao dịch -->
<div class="modal-backdrop" id="editModal">
  <div class="modal-box">
    <div class="modal-head">
      <h3>Chỉnh sửa giao dịch</h3>
      <button type="button" class="modal-close" id="closeEditModal">✕</button>
    </div>
    <form id="editForm">
      <input type="hidden" id="editId">
      <div class="modal-fields">
        <div class="field">
          <label>Ngày giao dịch</label>
          <input type="date" id="editDate" required>
        </div>
        <div class="field">
          <label>Số tiền (VNĐ)</label>
          <input type="number" id="editAmount" min="1" step="1" required>
        </div>
        <div class="field">
          <label>Nội dung giao dịch</label>
          <input id="editDescription" placeholder="Nhập nội dung giao dịch">
        </div>
      </div>
      <div class="modal-actions">
        <button type="button" class="btn secondary" id="cancelEditBtn">Huỷ</button>
        <button type="submit" class="btn">Lưu thay đổi</button>
      </div>
    </form>
  </div>
</div>

<script>
// =========================================================================
// [BƯỚC 1] DÁN BIN ID VÀ API KEY CỦA BẠN VÀO 2 DÒNG BÊN DƯỚI (TRONG DẤU '')
// =========================================================================
const JSONBIN_CONFIG = {
  BIN_ID: '6b12319d9ae09061bb965ecc',
  API_KEY: '$2a$10$IxCWhgMbqo9kEkkwoFa83.dg0TPCFSuhUZw.BkMBRgp2wA3CtqAHi'
};
// =========================================================================

const defaults=[
{id:'cake',name:'CAKE',limit:30000000,group:'CAKE',statement:20,dueDay:2,rate:20,cap:1000000,channel:'MCC',minSpend:5000000,minBase:'all',annual:'599.000đ + VAT, tháng 8',groups:['5411','5611','4121','5262','4722'],excludedMinMccs:['4900','4111','5541'],groupCap:200000},
{id:'vibmax',name:'VIB MAX',limit:111000000,group:'VIB',statement:'Cuối tháng',dueDay:18,rate:8,cap:1000000,channel:'Online',minSpend:0,annual:'5.000đ/tháng + 500.000đ/3 tháng'},
{id:'vib2',name:'VIB 2in1',limit:111000000,group:'VIB',statement:27,dueDay:16,rate:3,cap:600000,channel:'Online',minSpend:0,annual:'599.000đ/năm, tháng 8 (có điều kiện miễn)'},
{id:'msb',name:'MSB VISA ONLINE',limit:80000000,group:'MSB',statement:25,dueDay:5,rate:10,cap:300000,channel:'Online',minSpend:3000000,annual:'399.000đ/năm, tháng 2'}
];

// Bảng màu riêng cho từng thẻ: MSB (cam), MAX (xanh lá dạ quang), VIB 2in1 (xanh lơ), CAKE (hồng)
const cardThemes={
  msb:{
    bg:'linear-gradient(135deg,#f97316 0%,#ea580c 100%)',
    ink:'#ffffff',
    dot:'#f97316',
    shadow:'rgba(234,88,12,.38)',
    badgeBg:'rgba(255,255,255,.22)',
    barBg:'rgba(255,255,255,.26)',
    barFill:'#ffffff',
    divider:'rgba(255,255,255,.2)',
    remBg:'rgba(255,255,255,.16)'
  },
  vibmax:{
    bg:'linear-gradient(135deg,#a3e635 0%,#65a30d 100%)',
    ink:'#0f172a',
    dot:'#84cc16',
    shadow:'rgba(132,204,22,.38)',
    badgeBg:'rgba(15,23,42,.12)',
    barBg:'rgba(15,23,42,.15)',
    barFill:'#0f172a',
    divider:'rgba(15,23,42,.14)',
    remBg:'rgba(15,23,42,.1)'
  },
  vib2:{
    bg:'linear-gradient(135deg,#06b6d4 0%,#0284c7 100%)',
    ink:'#ffffff',
    dot:'#06b6d4',
    shadow:'rgba(6,182,212,.38)',
    badgeBg:'rgba(255,255,255,.22)',
    barBg:'rgba(255,255,255,.26)',
    barFill:'#ffffff',
    divider:'rgba(255,255,255,.2)',
    remBg:'rgba(255,255,255,.16)'
  },
  cake:{
    bg:'linear-gradient(135deg,#ec4899 0%,#db2777 100%)',
    ink:'#ffffff',
    dot:'#ec4899',
    shadow:'rgba(236,72,153,.38)',
    badgeBg:'rgba(255,255,255,.22)',
    barBg:'rgba(255,255,255,.26)',
    barFill:'#ffffff',
    divider:'rgba(255,255,255,.2)',
    remBg:'rgba(255,255,255,.16)'
  },
  fallback:{
    bg:'linear-gradient(135deg,#3b82f6 0%,#1d4ed8 100%)',
    ink:'#ffffff',
    dot:'#3b82f6',
    shadow:'rgba(37,99,235,.32)',
    badgeBg:'rgba(255,255,255,.22)',
    barBg:'rgba(255,255,255,.26)',
    barFill:'#ffffff',
    divider:'rgba(255,255,255,.2)',
    remBg:'rgba(255,255,255,.16)'
  }
};
function getTheme(c){
  if(cardThemes[c.id]) return cardThemes[c.id];
  const n=(c.name||'').toLowerCase();
  if(n.includes('msb')) return cardThemes.msb;
  if(n.includes('max')) return cardThemes.vibmax;
  if(n.includes('2in1')) return cardThemes.vib2;
  if(n.includes('cake')) return cardThemes.cake;
  return cardThemes.fallback;
}

function isPaymentType(type){
  return type==='payment' || type==='cashback_payment';
}

let cards=defaults; let tx=[]; let paidCycles={};
try {
  const savedCards=JSON.parse(localStorage.getItem('cc_cards')||'null');
  if(Array.isArray(savedCards)&&savedCards.length){
    cards=savedCards.map(sc=>{
      const def=defaults.find(d=>d.id===sc.id);
      return def?{...def,...sc}:sc;
    });
  }
} catch(err) { console.warn('Không đọc được cấu hình thẻ đã lưu:',err); }
try { const savedTx=JSON.parse(localStorage.getItem('cc_tx')||'[]'); if(Array.isArray(savedTx)) tx=savedTx; } catch(err) { console.warn('Không đọc được lịch sử giao dịch đã lưu:',err); }
try { const savedPaid=JSON.parse(localStorage.getItem('cc_paid_cycles')||'{}'); if(savedPaid && typeof savedPaid==='object') paidCycles=savedPaid; } catch(err) { console.warn('Không đọc được trạng thái thanh toán:',err); }

const $=id=>document.getElementById(id), money=n=>(Number(n)||0).toLocaleString('en-US',{maximumFractionDigits:0})+' ₫', esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

function fmtDate(iso){
 if(!iso) return '—';
 const p=String(iso).split('-');
 return p.length===3?`${p[2]}/${p[1]}/${p[0]}`:iso;
}
function fmtMonth(ym){
 if(!ym) return '—';
 const p=String(ym).split('-');
 return p.length===2?`${p[1]}/${p[0]}`:ym;
}
function fmtMonthNum(ym){
 if(!ym) return '—';
 const p=String(ym).split('-');
 return p.length===2?`T${Number(p[1])}`:ym;
}

const localNow=new Date(),today=`${localNow.getFullYear()}-${String(localNow.getMonth()+1).padStart(2,'0')}-${String(localNow.getDate()).padStart(2,'0')}`;
$('date').value=today;$('filterMonth').value='';$('cashbackMonth').value='';

function save(){
 localStorage.setItem('cc_cards',JSON.stringify(cards));
 localStorage.setItem('cc_tx',JSON.stringify(tx));
 localStorage.setItem('cc_paid_cycles',JSON.stringify(paidCycles));
 render();
}
function fillSelect(id,all=false){$(id).innerHTML=(all?'<option value="">Tất cả thẻ</option>':'')+cards.map(c=>`<option value="${esc(c.id)}">${esc(c.name)}</option>`).join('')}

function cycleKey(date,statement){
 const d=new Date(date+'T12:00:00');
 let y=d.getFullYear(),m=d.getMonth(),roll=false;
 if(typeof statement==='number'){
  roll=d.getDate()>=statement;
 }else{
  const lastDay=new Date(y,m+1,0).getDate();
  roll=d.getDate()>=lastDay;
 }
 if(roll){m++;if(m>11){m=0;y++}}
 return `${y}-${String(m+1).padStart(2,'0')}`;
}
function currentPeriod(c){return cycleKey(today,c.statement)}

function shiftPeriod(ym, offsetMonths){
 const [y,m]=ym.split('-').map(Number);
 const d=new Date(y,m-1+offsetMonths,1);
 return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}`;
}

function getDueDateInfo(c, period){
 const [y, m] = period.split('-').map(Number);
 const dueDay = Number(c.dueDay || 1);
 const nextDate = new Date(y, m, 1);
 const maxDay = new Date(nextDate.getFullYear(), nextDate.getMonth() + 1, 0).getDate();
 const day = Math.min(dueDay, maxDay);
 const iso = `${nextDate.getFullYear()}-${String(nextDate.getMonth() + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
 return {
  iso,
  shortLabel: `${day}/${nextDate.getMonth()+1}`
 };
}

function getStatementDueAmount(c, period){
 const list = periodTransactions(c, period);
 const purchases = list.filter(t=>t.type==='purchase').reduce((s,t)=>s+Number(t.amount),0);
 const fees = list.filter(t=>t.type==='fee').reduce((s,t)=>s+Number(t.amount),0);
 const refunds = list.filter(t=>t.type==='refund').reduce((s,t)=>s+Number(t.amount),0);
 return Math.max(0, purchases + fees - refunds);
}

window.togglePaidCycle = (cardId, period) => {
 const key = `${cardId}_${period}`;
 paidCycles[key] = !paidCycles[key];
 save();
};

function cardPeriod(c,month){
 const mLabel=fmtMonth(month);
 return typeof c.statement==='number'?`Chốt ngày ${c.statement} · ${mLabel}`:`Chốt cuối tháng · ${mLabel}`;
}
function addMonthsClamped(date, months){
 const [y,m,d]=date.split('-').map(Number); const first=new Date(y,m-1+months,1);
 const last=new Date(first.getFullYear(),first.getMonth()+1,0).getDate();
 return `${first.getFullYear()}-${String(first.getMonth()+1).padStart(2,'0')}-${String(Math.min(d,last)).padStart(2,'0')}`;
}
function installmentEntries(t, includeFuture=false){
 if(!t.installment||!t.installment.months)return [];
 const months=Number(t.installment.months), total=Number(t.amount), base=Math.floor(total/months);
 return Array.from({length:months},(_,i)=>{
  const amount=i===months-1?total-base*(months-1):base;
  const date=addMonthsClamped(t.date,i);
  return { ...t, id:`${t.id}_inst_${i+1}`, sourceId:t.id, date, amount, type:'purchase',
   eligible: i===0 ? !!t.eligible : false,
   cashbackBaseAmount: i===0 ? total : 0,
   isInstallmentEntry:true, installmentIndex:i+1, installmentMonths:months };
 }).filter(x=>includeFuture||x.date<=today);
}
function periodTransactions(c,month){
 const out=[];
 tx.filter(t=>t.card===c.id).forEach(t=>{
  if(t.type==='purchase'&&t.installment){
   installmentEntries(t).filter(x=>cycleKey(x.date,c.statement)===month).forEach(x=>out.push(x));
  }else if(cycleKey(t.date,c.statement)===month)out.push(t);
 });
 return out;
}
function cardIndividualLimitUsed(c){
 const regular=tx.filter(t=>t.card===c.id&&!t.installment);
 const normalSpend=regular.filter(t=>t.type==='purchase'||t.type==='fee').reduce((s,t)=>s+Number(t.amount),0)
  -regular.filter(t=>t.type==='refund'||isPaymentType(t.type)).reduce((s,t)=>s+Number(t.amount),0);
 const installmentHold=tx.filter(t=>t.card===c.id&&t.type==='purchase'&&t.installment).reduce((s,t)=>s+Number(t.amount),0);
 return normalSpend+installmentHold;
}
function limitUsed(c){
 const groupKey=c.group||c.id;
 const groupCards=cards.filter(x=>(x.group||x.id)===groupKey);
 const totalUsed=groupCards.reduce((sum,cardItem)=>sum+cardIndividualLimitUsed(cardItem),0);
 return Math.max(0,totalUsed);
}
function eligibleAmount(c,periodTx){
 return periodTx.filter(t=>t.type==='purchase'&&t.eligible&&
  (c.id==='cake'?c.groups.includes(String(t.mcc)):
   (c.channel==='Online'?t.channel==='Online':true)))
  .reduce((s,t)=>s+Number(t.cashbackBaseAmount??t.amount),0);
}
function purchaseCashbackMap(c,month){
 const list=periodTransactions(c,month).filter(t=>t.type==='purchase')
  .slice().sort((a,b)=>a.date.localeCompare(b.date)||String(a.id).localeCompare(String(b.id)));
 const result={}; list.forEach(t=>result[t.id]=0);
 if(c.id==='cake'){
  const used={};
  list.forEach(t=>{
   const mcc=String(t.mcc||'');
   if(!t.eligible||!c.groups.includes(mcc))return;
   const baseAmount=Number(t.cashbackBaseAmount??t.amount);
   const raw=Math.min(baseAmount*.2,baseAmount<200000?10000:50000);
   const room=Math.max(0,Number(c.groupCap||200000)-(used[mcc]||0));
   const earned=Math.min(raw,room);
   result[t.id]=earned;used[mcc]=(used[mcc]||0)+earned;
  });
  return result;
 }
 let remaining=Number(c.cap||Number.MAX_SAFE_INTEGER);
 list.forEach(t=>{
  if(!t.eligible)return;
  if(c.channel==='Online'&&t.channel!=='Online')return;
  const baseAmount=Number(t.cashbackBaseAmount??t.amount);
  const earned=Math.min(baseAmount*Number(c.rate||0)/100,remaining);
  result[t.id]=earned;remaining-=earned;
 });
 return result;
}
function cashbackByTransaction(c,month){
 const result=purchaseCashbackMap(c,month);
 const refunds=periodTransactions(c,month).filter(t=>t.type==='refund')
  .slice().sort((a,b)=>a.date.localeCompare(b.date)||String(a.id).localeCompare(String(b.id)));
 const reversed={};
 refunds.forEach(r=>{
  const original=tx.find(t=>t.id===r.linked&&t.type==='purchase'&&t.card===c.id);
  if(!original)return;
  const originalPeriod=cycleKey(original.date,c.statement);
  const originalCashback=purchaseCashbackMap(c,originalPeriod)[original.id]||0;
  const already=reversed[original.id]||0;
  const refundable=Math.max(0,Number(original.amount)-already);
  const refundAmount=Math.min(Number(r.amount),refundable);
  const reverse=Math.min(originalCashback*(refundAmount/Math.max(1,Number(original.amount))),Math.max(0,originalCashback-(reversed[original.id+'_cb']||0)));
  result[r.id]=-reverse;
  reversed[original.id]=already+refundAmount;
  reversed[original.id+'_cb']=(reversed[original.id+'_cb']||0)+reverse;
 });
 return result;
}

function qualifyingSpendForMin(c, list){
 const excludedMccs = c.id==='cake' ? (c.excludedMinMccs || ['4900','4111','5541']) : [];
 const hasMin = Number(c.minSpend || 0) > 0;

 const isExcludedPurchase = (t) => {
  if(hasMin && (t.isInstallmentEntry || t.installment)) return true;
  if(excludedMccs.length && excludedMccs.includes(String(t.mcc||'').trim())) return true;
  return false;
 };

 const purchaseSum = list
  .filter(t => t.type==='purchase' && !isExcludedPurchase(t))
  .reduce((s,t) => s + Number(t.amount), 0);

 const refundSum = list
  .filter(t => {
   if(t.type!=='refund') return false;
   if(excludedMccs.length && excludedMccs.includes(String(t.mcc||'').trim())) return false;
   if(t.linked){
    const orig = tx.find(x => x.id===t.linked && x.type==='purchase');
    if(orig && isExcludedPurchase(orig)) return false;
   }
   return true;
  })
  .reduce((s,t) => s + Number(t.amount), 0);

 return Math.max(0, purchaseSum - refundSum);
}

function calcCard(c,month){
 const list=periodTransactions(c,month);
 const spend=list.filter(t=>t.type==='purchase').reduce((s,t)=>s+Number(t.amount),0)-list.filter(t=>t.type==='refund').reduce((s,t)=>s+Number(t.amount),0);
 const qualSpend=qualifyingSpendForMin(c,list);
 const eligible=eligibleAmount(c,list);
 const map=cashbackByTransaction(c,month);
 const cashback=Object.values(map).reduce((s,v)=>s+v,0);
 let detail='';
 if(c.id==='cake'){
  const groups={};
  list.filter(t=>t.type==='purchase'&&t.eligible&&c.groups.includes(String(t.mcc)))
   .forEach(t=>groups[t.mcc]=(groups[t.mcc]||0)+Number(map[t.id]||0));
  detail=Object.entries(groups).map(([m,v])=>`MCC ${m}: ${money(v)} / ${money(c.groupCap)}`).join(' · ')||'Chưa có giao dịch MCC hợp lệ';
 }else detail=`Hoàn ${c.rate}% · Trần ${money(c.cap)}${c.minSpend?` · Tối thiểu ${money(c.minSpend)}`:''}`;
 return {spend,qualSpend,eligible,cashback,qualified:qualSpend>=Number(c.minSpend||0),detail,list,map};
}
function transactionCashback(t){
 if(t.type==='fee'||isPaymentType(t.type)||(t.type==='purchase'&&t.installment&&!t.isInstallmentEntry))return 0;
 const c=cards.find(x=>x.id===t.card);if(!c)return 0;
 const key=cycleKey(t.date,c.statement);
 return cashbackByTransaction(c,key)[t.id]||0;
}

function render(){
 const prevCard=$('card').value, prevFilter=$('filterCard').value;
 fillSelect('card');fillSelect('filterCard',true);
 if(prevCard) $('card').value=prevCard;
 if(prevFilter) $('filterCard').value=prevFilter;

 let groups={};cards.forEach(c=>{groups[c.group||c.id]=c.limit});
 let totalLimit=Object.values(groups).reduce((a,b)=>a+Number(b),0);
 $('totalLimit').textContent=money(totalLimit);

 let totalRemaining=Object.entries(groups).reduce((sum,[gKey,gLimit])=>{
  const sampleCard=cards.find(x=>(x.group||x.id)===gKey);
  const used=sampleCard?limitUsed(sampleCard):0;
  return sum+Math.max(0,Number(gLimit)-used);
 },0);
 const totalDebt=Math.max(0,totalLimit-totalRemaining);
 $('totalDebt').textContent=money(totalDebt);
 $('totalRemainingLimit').textContent=money(totalRemaining);

 const currentCycleSpend=cards.reduce((sum,c)=>sum+getStatementDueAmount(c,currentPeriod(c)),0);
 $('totalCurrentCycleSpend').textContent=money(currentCycleSpend);

 $('cardGrid').innerHTML=cards.map(c=>{
  const th=getTheme(c);
  const curPeriod=currentPeriod(c);
  const prevPeriod=shiftPeriod(curPeriod,-1);

  const current=periodTransactions(c,curPeriod).filter(t=>t.type==='purchase').reduce((s,t)=>s+Number(t.amount),0)
   -periodTransactions(c,curPeriod).filter(t=>t.type==='refund').reduce((s,t)=>s+Number(t.amount),0);
  const used=limitUsed(c);
  const pct=Math.min(100,used/c.limit*100||0);
  const isShared=cards.filter(x=>(x.group||x.id)===(c.group||c.id)).length>1;

  const prevAmt=getStatementDueAmount(c,prevPeriod);
  const prevDue=getDueDateInfo(c,prevPeriod).shortLabel;
  const prevPaid=!!paidCycles[`${c.id}_${prevPeriod}`];

  const curAmt=getStatementDueAmount(c,curPeriod);
  const curDue=getDueDateInfo(c,curPeriod).shortLabel;

  const styleVars=`--card-bg:${th.bg};--card-ink:${th.ink};--card-shadow:${th.shadow};--badge-bg:${th.badgeBg};--bar-bg:${th.barBg};--bar-fill:${th.barFill};--divider-bg:${th.divider};--rem-bg:${th.remBg}`;
  return `<div class="bank-card" style="${styleVars}">
    <div>
      <div class="bank-top">
        <div>
          <div class="bank-name">${esc(c.name)}</div>
          <div class="bank-meta">Sao kê: ${esc(c.statement)} · HM ${money(c.limit)}</div>
        </div>
        <span class="bank-badge">${isShared?'HM Chung':'HM Riêng'}</span>
      </div>
      <div class="bank-spend-box">
        <div class="bank-spend-lbl">Chi tiêu kỳ ${fmtMonth(curPeriod)}</div>
        <div class="bank-amount">${money(current)}</div>
      </div>
    </div>
    <div>
      <div class="progress"><span style="width:${pct}%"></span></div>
      <div class="minirow">
        <span>Đã dùng</span>
        <b>${pct.toFixed(1)}%</b>
      </div>
      <div class="minirow rem-highlight">
        <span>Còn lại</span>
        <b>${money(Math.max(0,c.limit-used))}</b>
      </div>
      <div class="card-divider"></div>
      <div class="minirow">
        <span>Hoàn tiền dự kiến</span>
        <b>${money(calcCard(c,curPeriod).cashback)}</b>
      </div>
      <div class="due-list">
        <div class="due-line">
          <div class="due-line-body">
            <div class="due-line-top">
              <span class="due-cycle-tag">Kỳ ${esc(fmtMonthNum(prevPeriod))} · Chốt</span>
              <span class="due-date-pill">Hạn ${esc(prevDue)}</span>
            </div>
            <div class="due-amt-line">${esc(money(prevAmt))}</div>
          </div>
          <button type="button" class="due-check-btn ${prevPaid?'paid':''}" onclick="togglePaidCycle('${esc(c.id)}','${esc(prevPeriod)}')" title="Đã thanh toán kỳ ${esc(fmtMonthNum(prevPeriod))}">
            <span class="due-box">${prevPaid?'✓':''}</span>
            <span>Đã TT</span>
          </button>
        </div>
        <div class="due-line">
          <div class="due-line-body">
            <div class="due-line-top">
              <span class="due-cycle-tag">Kỳ ${esc(fmtMonthNum(curPeriod))} · Hiện tại</span>
              <span class="due-date-pill">Hạn ${esc(curDue)}</span>
            </div>
            <div class="due-amt-line">${esc(money(curAmt))}</div>
          </div>
          <span class="due-placeholder-badge">Đang mở</span>
        </div>
      </div>
    </div>
  </div>`;
 }).join('');

 renderTransactions();renderCashback();renderSettings();
}

function renderTransactions(){
 let fcard=$('filterCard').value,ftype=$('filterType').value,fmonth=$('filterMonth').value;
 let list=[];
 tx.forEach(t=>{
  const c=cards.find(x=>x.id===t.card); if(!c)return;
  const originalMatch=(!fcard||t.card===fcard)&&(!ftype||t.type===ftype)&&(!fmonth||cycleKey(t.date,c.statement)===fmonth);
  if(originalMatch)list.push({...t, _original:true});
  if(t.type==='purchase'&&t.installment){
   installmentEntries(t).forEach(x=>{if((!fcard||x.card===fcard)&&(!ftype||ftype==='purchase')&&(!fmonth||cycleKey(x.date,c.statement)===fmonth))list.push(x)});
  }
 });
 list.sort((a,b)=>b.date.localeCompare(a.date)||String(a.id).localeCompare(String(b.id)));
 $('transactionCount').textContent=`(${list.length} dòng)`;
 $('transactionRows').innerHTML=list.length?list.map(t=>{
  let c=cards.find(c=>c.id===t.card),cb=transactionCashback(t);
  const th=c?getTheme(c):cardThemes.fallback;
  const installmentOriginal=!!(t._original&&t.installment), installmentLine=!!t.isInstallmentEntry;
  const label=installmentLine?`<span class="pill tag">KỲ ${t.installmentIndex}/${t.installmentMonths}</span>`:(installmentOriginal?`<span class="pill tag">TRẢ GÓP ${t.installment.months}T</span>`:(t.type==='refund'?'<span class="pill warn">REFUND</span>':(t.type==='cashback_payment'?'<span class="pill yes">THANH TOÁN BẰNG TIỀN HOÀN</span>':(t.type==='payment'?'<span class="pill yes">THANH TOÁN</span>':(t.type==='fee'?'<span class="pill no">PHÍ THẺ</span>':'')))));
  const amountPrefix=isPaymentType(t.type)?'+':(t.type==='refund'?'-':'');
  const amountColor=isPaymentType(t.type)?' style="color:var(--green);font-weight:750"':(t.type==='refund'?' style="color:#ea580c;font-weight:750"':' class="right num-bold"');
  const eligibleCell=t.eligible?'<span class="pill yes">HT</span>':'';
  return `<tr>
   <td>${esc(fmtDate(t.date))}</td>
   <td><span class="pill tag">${esc(c?fmtMonth(cycleKey(t.date,c.statement)):'—')}</span></td>
   <td><span class="card-dot" style="background:${th.dot}"></span><b>${esc(c?.name||'Đã xoá thẻ')}</b></td>
   <td>${esc(t.description||'—')} ${label}</td>
   <td class="muted">${esc(t.mcc||'—')}</td>
   <td>${esc(t.channel)}</td>
   <td>${eligibleCell}</td>
   <td class="right"${amountColor}>${amountPrefix}${money(t.amount)}</td>
   <td class="right num-bold">${installmentOriginal?'—':money(cb)}</td>
   <td>${t._original?`<div class="action-group"><button class="btn edit" onclick="openEditTx('${t.id}')">Sửa</button><button class="btn danger" onclick="delTx('${t.id}')">Xoá</button></div>`:'<span class="muted">Tự động</span>'}</td>
  </tr>`;
 }).join(''):'<tr><td colspan="10" class="empty">Chưa có giao dịch nào phù hợp với bộ lọc.</td></tr>';

 $('linked').innerHTML='<option value="">Không chọn</option>'+tx.filter(t=>t.type==='purchase')
  .map(t=>`<option value="${t.id}">${esc(fmtDate(t.date))} · ${esc(t.description||t.mcc||'Giao dịch')} · ${money(t.amount)}</option>`).join('');
}

function renderCashback(){
 let selectedPeriod=$('cashbackMonth').value;
 $('cashbackRows').innerHTML=cards.map(c=>{
  const th=getTheme(c);
  let month=selectedPeriod||currentPeriod(c);
  let x=calcCard(c,month),minimum=Number(c.minSpend||0),gap=Math.max(0,minimum-x.qualSpend);
  let condition=minimum?money(minimum):'Không yêu cầu';
  let reminder=minimum?(gap>0?`<span class="pill warn">Thiếu ${money(gap)}</span>`:'<span class="pill yes">Đạt điều kiện</span>'):'<span class="muted">—</span>';
  const showQualNote = minimum > 0 && x.qualSpend !== x.spend;
  return `<tr>
   <td><span class="card-dot" style="background:${th.dot}"></span><b>${esc(c.name)}</b><div class="sub-cell">${esc(cardPeriod(c,month))}</div></td>
   <td class="right">
     <div class="num-bold">${money(x.qualSpend)}</div>
     ${showQualNote?`<div class="sub-cell">Tổng kỳ: ${money(x.spend)}</div>`:''}
   </td>
   <td class="right">${condition}</td>
   <td>${reminder}</td>
   <td class="right" style="color:var(--green);font-weight:800">${money(x.cashback)}</td>
   <td style="white-space:normal;min-width:200px" class="muted">${esc(x.detail)}</td>
  </tr>`;
 }).join('');
}

function renderSettings(){
 $('settingsRows').innerHTML=cards.map(c=>{
  const th=getTheme(c);
  return `<tr>
   <td><span class="card-dot" style="background:${th.dot}"></span><b>${esc(c.name)}</b></td>
   <td class="right num-bold">${money(c.limit)}${c.group==='VIB'?' <span class="pill tag">Chung</span>':''}</td>
   <td>${esc(c.statement)}</td>
   <td><b>Ngày ${esc(c.dueDay)}</b> tháng sau</td>
   <td><b>${c.rate}%</b> · Trần ${money(c.cap)}</td>
   <td style="white-space:normal">${c.id==='cake'?`MCC hoàn: ${c.groups.join(', ')} · Tối thiểu ${money(c.minSpend)} (loại trừ MCC 4900, 4111, 5541 & trả góp) · Trần ${money(c.groupCap)}/nhóm`:`${esc(c.channel||'Online')} · Tối thiểu ${money(c.minSpend||0)}${c.minSpend?' (không tính trả góp)':''}`}</td>
   <td class="muted">${esc(c.annual||'Chưa cấu hình')}</td>
  </tr>`;
 }).join('');
}

$('transactionForm').addEventListener('submit',e=>{
 e.preventDefault();
 let t={
  id:(crypto.randomUUID?crypto.randomUUID():'tx_'+Date.now()+'_'+Math.random().toString(36).slice(2)),
  date:$('date').value,card:$('card').value,amount:Number($('amount').value),
  mcc:$('mcc').value.trim(),channel:$('channel').value,type:$('type').value,
  description:$('description').value.trim(),linked:$('linked').value,
  eligible:$('eligible').checked
 };
 if(t.type!=='purchase')t.eligible=false;
 if(t.type==='purchase'&&$('isInstallment').checked)t.installment={months:Number($('installmentTerm').value)};
 tx.push(t);
 e.target.reset();
 $('date').value=today;$('eligible').checked=true;$('installmentTermWrap').style.display='none';
 save();
});

window.openEditTx=id=>{
 const t=tx.find(item=>item.id===id);
 if(!t) return;
 $('editId').value=t.id;
 $('editDate').value=t.date;
 $('editAmount').value=t.amount;
 $('editDescription').value=t.description||'';
 $('editModal').classList.add('open');
};
function closeEdit(){
 $('editModal').classList.remove('open');
}
$('closeEditModal').addEventListener('click',closeEdit);
$('cancelEditBtn').addEventListener('click',closeEdit);
$('editModal').addEventListener('click',e=>{if(e.target===$('editModal'))closeEdit()});

$('editForm').addEventListener('submit',e=>{
 e.preventDefault();
 const id=$('editId').value;
 const idx=tx.findIndex(item=>item.id===id);
 if(idx===-1) return;
 tx[idx]={
  ...tx[idx],
  date:$('editDate').value,
  amount:Number($('editAmount').value),
  description:$('editDescription').value.trim()
 };
 closeEdit();
 save();
});

$('isInstallment').addEventListener('change',()=>{$('installmentTermWrap').style.display=$('isInstallment').checked?'block':'none'});
$('type').addEventListener('change',()=>{
 const purchase=$('type').value==='purchase';
 $('isInstallment').disabled=!purchase;
 if(!purchase){$('isInstallment').checked=false;$('installmentTermWrap').style.display='none';}
});
window.delTx=id=>{if(confirm('Xoá giao dịch này?')){tx=tx.filter(t=>t.id!==id);save()}};
document.querySelectorAll('.tab').forEach(b=>b.addEventListener('click',()=>{
 document.querySelectorAll('.tab').forEach(x=>x.classList.toggle('active',x===b));
 document.querySelectorAll('.panel').forEach(x=>x.classList.toggle('active',x.id===b.dataset.tab));
}));
['filterCard','filterType','filterMonth'].forEach(id=>$(id).addEventListener('change',renderTransactions));
$('cashbackMonth').addEventListener('change',renderCashback);

// =========================================================================
// [BƯỚC 2] LOGIC ĐỒNG BỘ TỰ ĐỘNG QUA JSONBIN_CONFIG
// =========================================================================
const hasHardcodedJb =
  JSONBIN_CONFIG.BIN_ID &&
  JSONBIN_CONFIG.BIN_ID !== 'DAN_BIN_ID_CUA_BAN_VAO_DAY' &&
  JSONBIN_CONFIG.API_KEY &&
  JSONBIN_CONFIG.API_KEY !== 'DAN_API_KEY_CUA_BAN_VAO_DAY';

let jbConfig = {
  binId: hasHardcodedJb ? JSONBIN_CONFIG.BIN_ID.trim() : '',
  apiKey: hasHardcodedJb ? JSONBIN_CONFIG.API_KEY.trim() : '',
  autoSync: hasHardcodedJb
};

try {
  const savedJb = JSON.parse(localStorage.getItem('cc_jsonbin_cfg') || 'null');
  if (!hasHardcodedJb && savedJb && typeof savedJb === 'object') {
    jbConfig = { ...jbConfig, ...savedJb };
  }
} catch (e) {}

function buildSnapshot() {
  return {
    cards,
    tx,
    paidCycles,
    updatedAt: new Date().toISOString()
  };
}

function applySnapshot(data) {
  if (!data || typeof data !== 'object') return false;
  if (Array.isArray(data.cards) && data.cards.length) {
    cards = data.cards.map(sc => {
      const def = defaults.find(d => d.id === sc.id);
      return def ? { ...def, ...sc } : sc;
    });
  }
  if (Array.isArray(data.tx)) tx = data.tx;
  if (data.paidCycles && typeof data.paidCycles === 'object') paidCycles = data.paidCycles;
  localStorage.setItem('cc_cards', JSON.stringify(cards));
  localStorage.setItem('cc_tx', JSON.stringify(tx));
  localStorage.setItem('cc_paid_cycles', JSON.stringify(paidCycles));
  render();
  return true;
}

const origSave = save;
save = function() {
  origSave();
  if ($('jsonBackupBox')) $('jsonBackupBox').value = JSON.stringify(buildSnapshot(), null, 2);
  if (jbConfig.binId && jbConfig.apiKey && jbConfig.autoSync) {
    pushToJsonBin(true);
  }
};

function setJbStatus(msg, isErr = false) {
  if (!$('jbStatus')) return;
  $('jbStatus').textContent = msg;
  $('jbStatus').style.color = isErr ? '#dc2626' : '#059669';
}

async function pushToJsonBin(silent = false) {
  const binId = ($('jbBinId') && $('jbBinId').value.trim()) || jbConfig.binId;
  const apiKey = ($('jbApiKey') && $('jbApiKey').value.trim()) || jbConfig.apiKey;
  if (!binId || !apiKey) {
    if (!silent) setJbStatus('Vui lòng nhập đầy đủ Bin ID và API Key.', true);
    return;
  }
  jbConfig = { binId, apiKey, autoSync: true };
  localStorage.setItem('cc_jsonbin_cfg', JSON.stringify(jbConfig));
  try {
    if (!silent) setJbStatus('Đang đẩy dữ liệu lên JSONBin...');
    const res = await fetch(`https://api.jsonbin.io/v3/b/${encodeURIComponent(binId)}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
        'X-Master-Key': apiKey
      },
      body: JSON.stringify(buildSnapshot())
    });
    if (!res.ok) throw new Error('HTTP ' + res.status);
    if (!silent) setJbStatus('Đã đẩy dữ liệu lên JSONBin thành công.');
  } catch (err) {
    if (!silent) setJbStatus('Lỗi đẩy JSONBin: ' + err.message, true);
  }
}

async function pullFromJsonBin(silent = false) {
  const binId = ($('jbBinId') && $('jbBinId').value.trim()) || jbConfig.binId;
  const apiKey = ($('jbApiKey') && $('jbApiKey').value.trim()) || jbConfig.apiKey;
  if (!binId || !apiKey) {
    if (!silent) setJbStatus('Vui lòng nhập đầy đủ Bin ID và API Key.', true);
    return;
  }
  jbConfig = { binId, apiKey, autoSync: true };
  localStorage.setItem('cc_jsonbin_cfg', JSON.stringify(jbConfig));
  try {
    if (!silent) setJbStatus('Đang tải dữ liệu từ JSONBin...');
    const res = await fetch(`https://api.jsonbin.io/v3/b/${encodeURIComponent(binId)}/latest`, {
      headers: { 'X-Master-Key': apiKey }
    });
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const json = await res.json();
    const payload = json && json.record ? json.record : json;
    if (applySnapshot(payload)) {
      if ($('jsonBackupBox')) $('jsonBackupBox').value = JSON.stringify(buildSnapshot(), null, 2);
      if (!silent) setJbStatus('Đã tải và áp dụng dữ liệu từ JSONBin.');
    } else if (!silent) {
      setJbStatus('Dữ liệu từ JSONBin không hợp lệ.', true);
    }
  } catch (err) {
    if (!silent) setJbStatus('Lỗi tải JSONBin: ' + err.message, true);
  }
}

$('openSyncBtn').addEventListener('click', () => {
  $('jbBinId').value = jbConfig.binId || '';
  $('jbApiKey').value = jbConfig.apiKey || '';
  $('jsonBackupBox').value = JSON.stringify(buildSnapshot(), null, 2);
  setJbStatus('');
  $('syncModal').classList.add('open');
});
$('closeSyncModal').addEventListener('click', () => $('syncModal').classList.remove('open'));
$('syncModal').addEventListener('click', e => { if (e.target === $('syncModal')) $('syncModal').classList.remove('open'); });
$('jbPushBtn').addEventListener('click', () => pushToJsonBin(false));
$('jbPullBtn').addEventListener('click', () => pullFromJsonBin(false));
$('copyJsonBtn').addEventListener('click', async () => {
  const txt = $('jsonBackupBox').value;
  try {
    await navigator.clipboard.writeText(txt);
    setJbStatus('Đã copy toàn bộ JSON vào clipboard.');
  } catch (e) {
    $('jsonBackupBox').select();
    document.execCommand('copy');
    setJbStatus('Đã bôi đen/copy JSON.');
  }
});
$('applyJsonBtn').addEventListener('click', () => {
  try {
    const parsed = JSON.parse($('jsonBackupBox').value);
    if (applySnapshot(parsed)) setJbStatus('Đã nạp dữ liệu JSON thành công.');
  } catch (e) {
    setJbStatus('JSON không đúng định dạng: ' + e.message, true);
  }
});

if (jbConfig.binId && jbConfig.apiKey && jbConfig.autoSync) {
  pullFromJsonBin(true);
}

render();
</script>
</body></html># creditcard
Quản lý thẻ tín dụng của tôi
