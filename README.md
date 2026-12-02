<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f2942" />
  <title>EPZ HR Mastermind — হাজিরা ও বেতন সিস্টেম</title>
  <style>
    :root {
      --navy: #0f2942;
      --navy-2: #1a3d5e;
      --green: #16a34a;
      --green-2: #15803d;
      --blue: #2563eb;
      --red: #dc2626;
      --amber: #d97706;
      --bg: #eef2f6;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--bg);
      color: var(--text);
      padding-bottom: 84px;
    }

    .app-header {
      background: linear-gradient(135deg, var(--navy), var(--navy-2));
      color: #fff;
      padding: 14px 16px;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 3px 12px rgba(15, 41, 66, 0.2);
    }
    .header-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 520px;
      margin: 0 auto;
    }
    .brand-box {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .brand-logo {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.16);
      border: 1.5px solid rgba(255, 255, 255, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 13px;
    }
    .brand-title {
      font-size: 15px;
      font-weight: 800;
    }
    .brand-sub {
      font-size: 11px;
      opacity: 0.85;
    }
    .shift-btn {
      background: rgba(255, 255, 255, 0.18);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      padding: 6px 11px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }

    .wrap {
      max-width: 520px;
      margin: 0 auto;
      padding: 12px;
    }
    .card {
      background: var(--card);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
      border: 1px solid var(--border);
      box-shadow: 0 2px 8px rgba(15, 41, 66, 0.04);
    }

    .user-strip {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .user-name {
      font-size: 15px;
      font-weight: 800;
      color: var(--navy);
    }
    .user-meta {
      font-size: 12px;
      color: var(--muted);
      margin-top: 2px;
    }
    .clock-box {
      text-align: right;
    }
    .clock-time {
      font-size: 14px;
      font-weight: 800;
      color: var(--navy);
    }
    .clock-date {
      font-size: 11px;
      color: var(--muted);
    }

    .punch-card {
      text-align: center;
      padding: 18px 12px;
    }
    .punch-heading {
      font-size: 13px;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 14px;
    }
    .punch-stage {
      position: relative;
      width: 164px;
      height: 164px;
      margin: 0 auto 12px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .ripple-wave {
      position: absolute;
      width: 142px;
      height: 142px;
      border-radius: 50%;
      border: 4px solid var(--green);
      opacity: 0;
      pointer-events: none;
    }
    .punch-stage.rippling .ripple-wave {
      animation: punchRipple 0.9s ease-out forwards;
    }
    @keyframes punchRipple {
      0% { transform: scale(0.92); opacity: 0.9; }
      100% { transform: scale(1.48); opacity: 0; }
    }

    .round-punch-btn {
      width: 142px;
      height: 142px;
      border-radius: 50%;
      border: 4px solid rgba(255, 255, 255, 0.75);
      background: radial-gradient(circle at 30% 25%, #22c55e, var(--green-2));
      color: #fff;
      box-shadow: 0 12px 26px rgba(22, 163, 74, 0.38);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      position: relative;
      z-index: 2;
      transition: transform 0.12s ease, background 0.25s ease;
    }
    .round-punch-btn:active {
      transform: scale(0.9);
    }
    .round-punch-btn.active-present {
      background: radial-gradient(circle at 30% 25%, #3b82f6, #1d4ed8);
      box-shadow: 0 12px 26px rgba(37, 99, 235, 0.35);
    }
    .punch-emoji {
      font-size: 30px;
      line-height: 1.1;
      margin-bottom: 4px;
    }
    .punch-label {
      font-size: 16px;
      font-weight: 900;
    }
    .punch-sub {
      font-size: 11px;
      opacity: 0.95;
      margin-top: 2px;
    }

    .punch-info-pill {
      display: inline-block;
      background: #f8fafc;
      border: 1px solid var(--border);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 999px;
      margin-top: 2px;
    }

    .ot-quick-bar {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 7px;
      margin-top: 12px;
    }
    .ot-pill-btn {
      background: #f1f5f9;
      border: 1px solid #cbd5e1;
      color: var(--navy);
      padding: 6px 11px;
      border-radius: 999px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }
    .stat-card {
      background: #fff;
      border-radius: 12px;
      padding: 10px 9px;
      border: 1px solid var(--border);
    }
    .stat-title {
      font-size: 11px;
      color: var(--muted);
      font-weight: 700;
    }
    .stat-num {
      font-size: 16px;
      font-weight: 900;
      color: var(--navy);
      margin: 4px 0 3px;
    }
    .stat-desc {
      font-size: 10px;
      line-height: 1.35;
    }
    .c-green { color: var(--green); font-weight: 700; }
    .c-blue { color: var(--blue); font-weight: 700; }
    .c-red { color: var(--red); font-weight: 700; }

    .salary-banner {
      background: linear-gradient(135deg, var(--navy), #1e3a5f);
      color: #fff;
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
    }
    .salary-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .salary-total {
      font-size: 24px;
      font-weight: 900;
      color: #4ade80;
      margin-top: 2px;
    }
    .auto-tag {
      background: rgba(74, 222, 128, 0.18);
      color: #4ade80;
      border: 1px solid rgba(74, 222, 128, 0.4);
      padding: 4px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
    }
    .salary-sub {
      font-size: 11px;
      color: #cbd5e1;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px solid rgba(255, 255, 255, 0.14);
      line-height: 1.5;
    }

    .cal-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }
    .cal-btn {
      background: #f1f5f9;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 5px 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .cal-month {
      font-size: 14px;
      font-weight: 800;
      color: var(--navy);
    }
    .cal-days-hdr {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 6px;
    }
    .cal-cells {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 4px;
    }
    .cal-cell {
      min-height: 46px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      padding: 2px;
    }
    .cal-cell.blank {
      background: transparent;
      border: none;
      cursor: default;
    }
    .cal-cell.is-today {
      border: 2px solid var(--navy);
    }
    .cal-cell .num {
      font-size: 12px;
      font-weight: 800;
    }
    .cal-cell .tag {
      font-size: 9px;
      font-weight: 700;
      margin-top: 1px;
    }
    .st-P { background: #dcfce7; border-color: #86efac; color: #166534; }
    .st-OFF { background: #dbeafe; border-color: #93c5fd; color: #1e40af; }
    .st-A { background: #fee2e2; border-color: #fca5a5; color: #991b1b; }
    .st-L { background: #fef3c7; border-color: #fcd34d; color: #92400e; }

    .legend-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 10px;
      font-size: 11px;
      color: var(--muted);
    }
    .dot {
      display: inline-block;
      width: 9px;
      height: 9px;
      border-radius: 50%;
      margin-right: 4px;
    }

    .page-tab { display: none; }
    .page-tab.active { display: block; }

    .sec-title {
      font-size: 15px;
      font-weight: 800;
      color: var(--navy);
      margin-bottom: 10px;
    }
    .field {
      margin-bottom: 10px;
    }
    .field label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 4px;
    }
    .row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }
    input, select, textarea {
      width: 100%;
      padding: 9px 10px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 13px;
      background: #fff;
    }
    .btn-main {
      width: 100%;
      padding: 11px;
      background: var(--navy);
      color: #fff;
      border: none;
      border-radius: 10px;
      font-size: 13.5px;
      font-weight: 700;
      cursor: pointer;
      margin-top: 4px;
    }
    .btn-sec {
      padding: 8px 12px;
      background: #e2e8f0;
      color: var(--navy);
      border: none;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .btn-del {
      background: var(--red);
      color: #fff;
      border: none;
      border-radius: 6px;
      padding: 4px 8px;
      font-size: 11px;
      cursor: pointer;
    }

    .slip-line {
      display: flex;
      justify-content: space-between;
      padding: 7px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 13px;
    }
    .slip-line.grand {
      border-top: 2px solid var(--navy);
      border-bottom: none;
      font-size: 15px;
      font-weight: 900;
      color: var(--navy);
      padding-top: 10px;
      margin-top: 4px;
    }
    .ledger-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 9px 0;
      border-bottom: 1px solid var(--border);
      font-size: 13px;
    }

    .modal-bg {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 250;
      padding: 16px;
    }
    .modal-bg.show { display: flex; }
    .modal-box {
      background: #fff;
      width: 100%;
      max-width: 390px;
      border-radius: 16px;
      padding: 16px;
    }

    .nav-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: #fff;
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      padding: 6px 0 8px;
      z-index: 200;
    }
    .nav-btn {
      background: none;
      border: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      font-size: 10px;
      font-weight: 700;
      color: var(--muted);
      cursor: pointer;
    }
    .nav-btn.active {
      color: var(--navy);
    }
    .nav-ico {
      font-size: 17px;
    }
  </style>
</head>
<body>

  <header class="app-header">
    <div class="header-row">
      <div class="brand-box">
        <div class="brand-logo">EPZ</div>
        <div>
          <div class="brand-title">EPZ HR MASTERMIND</div>
          <div class="brand-sub">হাজিরা, ওটি ও বেতন অটো-ট্র্যাকার</div>
        </div>
      </div>
      <button class="shift-btn" id="shiftModeBtn" onclick="toggleShift()">☀️ ডে শিফট</button>
    </div>
  </header>

  <main class="wrap">

    <section id="tab-home" class="page-tab active">
      <div class="card user-strip">
        <div>
          <div class="user-name" id="uiName">মোঃ শান্ত</div>
          <div class="user-meta" id="uiMeta">ID: EPZ-01 | Sewing / Overlock</div>
        </div>
        <div class="clock-box">
          <div class="clock-time" id="uiTime">--:--</div>
          <div class="clock-date" id="uiDate">--</div>
        </div>
      </div>

      <div class="card punch-card">
        <div class="punch-heading">⚡ এক ট্যাপে পাঞ্চ (বেসিক ৮ ঘণ্টা ডিউটি + টুট সাউন্ড)</div>
        <div class="punch-stage" id="punchStage">
          <div class="ripple-wave"></div>
          <button class="round-punch-btn" id="punchBtn" onclick="doPunch()">
            <span class="punch-emoji">👆</span>
            <span class="punch-label" id="punchLabel">PUNCH</span>
            <span class="punch-sub" id="punchSub">হাজিরা দিন</span>
          </button>
        </div>
        <div class="punch-info-pill" id="punchStatusPill">আজকের পাঞ্চ এখনো হয়নি</div>

        <div class="ot-quick-bar">
          <button class="ot-pill-btn" onclick="quickOT(0)">0h OT</button>
          <button class="ot-pill-btn" onclick="quickOT(2)">+2h OT</button>
          <button class="ot-pill-btn" onclick="quickOT(4)">+4h OT</button>
          <button class="ot-pill-btn" onclick="openModal(todayISO())">তারিখ এডিট</button>
        </div>
      </div>

      <div class="grid-3">
        <div class="stat-card">
          <div class="stat-title">হাজিরা (P)</div>
          <div class="stat-num" id="stPresent">0 দিন</div>
          <div class="stat-desc c-green" id="stBonus">বোনাস: নিরাপদ ✓</div>
        </div>
        <div class="stat-card">
          <div class="stat-title">ওভারটাইম</div>
          <div class="stat-num" id="stOT">0 ঘণ্টা</div>
          <div class="stat-desc c-blue" id="stOTTk">৳0 (৳0/ঘণ্টা)</div>
        </div>
        <div class="stat-card">
          <div class="stat-title">ছুটি / অ্যাবসেন্ট</div>
          <div class="stat-num" id="stOffAbs">0 / 0</div>
          <div class="stat-desc">
            <span class="c-blue" id="stOff">কোম্পানি: 0</span><br/>
            <span class="c-red" id="stAbs">নিজের: 0</span>
          </div>
        </div>
      </div>

      <div class="salary-banner">
        <div class="salary-top">
          <div>
            <div style="font-size:12px; opacity:0.9;">চলতি মাসের সম্ভাব্য নিট টাকা</div>
            <div class="salary-total" id="uiNetSalary">৳0</div>
          </div>
          <div class="auto-tag">লাইভ অটো কাউন্ট ✓</div>
        </div>
        <div class="salary-sub" id="uiSalaryBreak"></div>
      </div>

      <div class="card">
        <div class="cal-top">
          <button class="cal-btn" onclick="shiftMonth(-1)">◀</button>
          <div class="cal-month" id="calTitle1">মাস</div>
          <button class="cal-btn" onclick="shiftMonth(1)">▶</button>
        </div>
        <div class="cal-days-hdr">
          <div>শনি</div><div>রবি</div><div>সোম</div><div>মঙ্গল</div><div>বুধ</div><div>বৃহঃ</div><div>শুক্র</div>
        </div>
        <div class="cal-cells" id="calGrid1"></div>
        <div class="legend-row">
          <span><i class="dot" style="background:#16a34a;"></i>প্রেজেন্ট (P+OT)</span>
          <span><i class="dot" style="background:#2563eb;"></i>কোম্পানি ছুটি</span>
          <span><i class="dot" style="background:#dc2626;"></i>নিজের অ্যাবসেন্ট</span>
          <span><i class="dot" style="background:#d97706;"></i>অনুমোদিত ছুটি</span>
        </div>
      </div>
    </section>

    <section id="tab-calendar" class="page-tab">
      <div class="card">
        <div class="cal-top">
          <button class="cal-btn" onclick="shiftMonth(-1)">◀ আগের মাস</button>
          <div class="cal-month" id="calTitle2">মাস</div>
          <button class="cal-btn" onclick="shiftMonth(1)">পরের মাস ▶</button>
        </div>
        <p style="font-size:12px; color:var(--muted); margin-bottom:10px;">
          যেকোনো তারিখে চাপ দিয়ে প্রেজেন্ট, ওটি ঘণ্টা, কোম্পানি ছুটি বা নিজের অ্যাবসেন্ট সেট করুন।
        </p>
        <div class="cal-days-hdr">
          <div>শনি</div><div>রবি</div><div>সোম</div><div>মঙ্গল</div><div>বুধ</div><div>বৃহঃ</div><div>শুক্র</div>
        </div>
        <div class="cal-cells" id="calGrid2"></div>
        <div class="legend-row">
          <span><i class="dot" style="background:#16a34a;"></i>প্রেজেন্ট</span>
          <span><i class="dot" style="background:#2563eb;"></i>কোম্পানি ছুটি</span>
          <span><i class="dot" style="background:#dc2626;"></i>নিজের অ্যাবসেন্ট</span>
          <span><i class="dot" style="background:#d97706;"></i>ছুটি (CL/SL)</span>
        </div>
      </div>
    </section>

    <section id="tab-hisab" class="page-tab">
      <div class="card">
        <div class="sec-title">💰 হিসাব ও লেনদেন (অ্যাডভান্স / খরচ)</div>
        <div class="row-2">
          <div class="field">
            <label>ধরন</label>
            <select id="txKind">
              <option value="advance">অ্যাডভান্স / ধার (-)</option>
              <option value="extra">অতিরিক্ত আয় (+)</option>
            </select>
          </div>
          <div class="field">
            <label>টাকা (৳)</label>
            <input type="number" id="txTk" placeholder="যেমন: 500" />
          </div>
        </div>
        <div class="field">
          <label>নোট / বিবরণ</label>
          <input type="text" id="txDesc" placeholder="যেমন: ফ্যাক্টরি অ্যাডভান্স বা যাতায়াত" />
        </div>
        <button class="btn-main" onclick="saveTx()">হিসাবে যোগ করুন</button>
      </div>

      <div class="card">
        <div class="sec-title">মাসের লেনদেন তালিকা</div>
        <div id="txContainer"></div>
      </div>
    </section>

    <section id="tab-payslip" class="page-tab">
      <div class="card">
        <div class="sec-title">📄 ডিজিটাল পে-স্লিপ</div>
        <p style="font-size:12px; color:var(--muted); margin-bottom:10px;" id="slipSub"></p>
        <div id="slipBox"></div>
      </div>
    </section>

    <section id="tab-settings" class="page-tab">
      <div class="card">
        <div class="sec-title">⚙️ ইপিজেড বেতন, ভাতা ও ওটি রেট সেটিংস</div>
        <div class="row-2">
          <div class="field">
            <label>নাম</label>
            <input type="text" id="inName" />
          </div>
          <div class="field">
            <label>আইডি ও সেকশন</label>
            <input type="text" id="inMeta" />
          </div>
        </div>
        <div class="row-2">
          <div class="field">
            <label>মূল বেতন (Basic ৳)</label>
            <input type="number" id="inBasic" />
          </div>
          <div class="field">
            <label>বাড়ি ভাড়া (House Rent ৳)</label>
            <input type="number" id="inHouse" />
          </div>
        </div>
        <div class="row-2">
          <div class="field">
            <label>চিকিৎসা ভাতা (Medical ৳)</label>
            <input type="number" id="inMedical" />
          </div>
          <div class="field">
            <label>যাতায়াত ভাতা (Transport ৳)</label>
            <input type="number" id="inTransport" />
          </div>
        </div>
        <div class="row-2">
          <div class="field">
            <label>খাদ্য ভাতা (Food ৳)</label>
            <input type="number" id="inFood" />
          </div>
          <div class="field">
            <label>হাজিরা বোনাস (৳)</label>
            <input type="number" id="inBonus" />
          </div>
        </div>
        <div class="row-2">
          <div class="field">
            <label>নাইট ভাতা / রাত (৳)</label>
            <input type="number" id="inNight" />
          </div>
          <div class="field">
            <label>টিফিন ভাতা / দিন (৳)</label>
            <input type="number" id="inTiffin" />
          </div>
        </div>
        <div class="field">
          <label>কাস্টম ওটি রেট / ঘণ্টা (০ দিলে অটো: Basic ÷ 208 × 2)</label>
          <input type="number" id="inCustomOT" />
        </div>
        <button class="btn-main" onclick="saveConfig()">সেটিংস সেভ করুন</button>
      </div>

      <div class="card">
        <div class="sec-title">💾 অফলাইন ব্যাকআপ ও রিস্টোর</div>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn-sec" onclick="exportBackup()">ডাটা ব্যাকআপ কপি</button>
          <button class="btn-sec" onclick="importBackup()">ব্যাকআপ রিস্টোর</button>
          <button class="btn-del" onclick="resetAllData()">সব ডাটা রিসেট</button>
        </div>
        <textarea id="backupArea" rows="3" style="margin-top:8px; font-size:11px;" placeholder="ব্যাকআপ JSON এখানে আসবে বা রিস্টোরের জন্য পেস্ট করুন..."></textarea>
      </div>
    </section>

  </main>

  <div class="modal-bg" id="editModal">
    <div class="modal-box">
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
        <strong id="modalTitle" style="color:var(--navy);">তারিখ এডিট</strong>
        <button onclick="closeModal()" style="border:none; background:none; font-size:18px; cursor:pointer;">✕</button>
      </div>
      <div class="field">
        <label>স্ট্যাটাস</label>
        <select id="mStatus">
          <option value="P">✅ প্রেজেন্ট (বেসিক ৮ ঘণ্টা ডিউটি)</option>
          <option value="OFF">🔵 কোম্পানি ছুটি (সাপ্তাহিক / সরকারি / বেসিক অফ)</option>
          <option value="A">🔴 নিজের অ্যাবসেন্ট (বোনাস কাটা যাবে)</option>
          <option value="L">🟡 অনুমোদিত ছুটি (CL / SL / EL)</option>
          <option value="">❌ খালি / মুছে ফেলুন</option>
        </select>
      </div>
      <div class="row-2">
        <div class="field">
          <label>ওভারটাইম (ঘণ্টা)</label>
          <input type="number" step="0.5" id="mOT" value="0" />
        </div>
        <div class="field">
          <label>শিফট</label>
          <select id="mShift">
            <option value="Day">Day</option>
            <option value="Night">Night</option>
          </select>
        </div>
      </div>
      <div class="field">
        <label>টিফিন ভাতা যোগ হবে?</label>
        <select id="mTiffin">
          <option value="no">না</option>
          <option value="yes">হ্যাঁ</option>
        </select>
      </div>
      <button class="btn-main" onclick="saveModalDay()">সেভ করুন</button>
    </div>
  </div>

  <nav class="nav-bar">
    <button class="nav-btn active" onclick="openTab('home', this)">
      <span class="nav-ico">🏠</span><span>Home</span>
    </button>
    <button class="nav-btn" onclick="openTab('calendar', this)">
      <span class="nav-ico">📅</span><span>Calendar</span>
    </button>
    <button class="nav-btn" onclick="openTab('hisab', this)">
      <span class="nav-ico">💰</span><span>হিসাব</span>
    </button>
    <button class="nav-btn" onclick="openTab('payslip', this)">
      <span class="nav-ico">📄</span><span>Pay-Slip</span>
    </button>
    <button class="nav-btn" onclick="openTab('settings', this)">
      <span class="nav-ico">⚙️</span><span>Settings</span>
    </button>
  </nav>

  <script>
    const MONTHS_BN = [
      "জানুয়ারি", "ফেব্রুয়ারি", "মার্চ", "এপ্রিল", "মে", "জুন",
      "জুলাই", "আগস্ট", "সেপ্টেম্বর", "অক্টোবর", "নভেম্বর", "ডিসেম্বর"
    ];

    const DEFAULT_CFG = {
      name: "মোঃ শান্ত",
      meta: "ID: EPZ-01 | Sewing / Overlock",
      basic: 8500,
      house: 4250,
      medical: 750,
      transport: 450,
      food: 1250,
      bonus: 1000,
      night: 100,
      tiffin: 40,
      customOT: 0,
      shift: "Day"
    };

    function safeParse(key, fallback) {
      try {
        const val = JSON.parse(localStorage.getItem(key) || "null");
        return val === null ? fallback : val;
      } catch (e) {
        return fallback;
      }
    }

    let cfg = Object.assign({}, DEFAULT_CFG, safeParse("epz_cfg_v2", {}));
    let logs = safeParse("epz_logs_v2", {});
    let txList = safeParse("epz_tx_v2", []);
    let curMonthDate = new Date();
    let editingKey = null;
    let sharedAudioCtx = null;

    function saveStorage() {
      try {
        localStorage.setItem("epz_cfg_v2", JSON.stringify(cfg));
        localStorage.setItem("epz_logs_v2", JSON.stringify(logs));
        localStorage.setItem("epz_tx_v2", JSON.stringify(txList));
      } catch (e) {}
    }

    function todayISO() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
    }

    function beepAndVibrate() {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (AudioCtx) {
          if (!sharedAudioCtx) sharedAudioCtx = new AudioCtx();
          if (sharedAudioCtx.state === "suspended") sharedAudioCtx.resume();
          const osc = sharedAudioCtx.createOscillator();
          const gain = sharedAudioCtx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(1100, sharedAudioCtx.currentTime);
          gain.gain.setValueAtTime(0.35, sharedAudioCtx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, sharedAudioCtx.currentTime + 0.18);
          osc.connect(gain);
          gain.connect(sharedAudioCtx.destination);
          osc.start();
          osc.stop(sharedAudioCtx.currentTime + 0.18);
        }
      } catch (e) {}
      if (navigator.vibrate) navigator.vibrate(75);
    }

    function tickClock() {
      const now = new Date();
      document.getElementById("uiTime").textContent = now.toLocaleTimeString("bn-BD", {
        hour: "2-digit", minute: "2-digit", second: "2-digit"
      });
      document.getElementById("uiDate").textContent = `${now.getDate()} ${MONTHS_BN[now.getMonth()]}, ${now.getFullYear()}`;
    }
    setInterval(tickClock, 1000);
    tickClock();

    function toggleShift() {
      cfg.shift = cfg.shift === "Day" ? "Night" : "Day";
      saveStorage();
      renderAll();
    }

    function doPunch() {
      beepAndVibrate();
      const stage = document.getElementById("punchStage");
      stage.classList.remove("rippling");
      void stage.offsetWidth;
      stage.classList.add("rippling");

      const key = todayISO();
      const timeStr = new Date().toLocaleTimeString("en-US", { hour: "2-digit", minute: "2-digit" });
      if (!logs[key] || logs[key].status !== "P") {
        logs[key] = {
          status: "P",
          ot: logs[key]?.ot || 0,
          shift: cfg.shift,
          tiffin: logs[key]?.tiffin || "no",
          inTime: timeStr
        };
      } else {
        logs[key].outTime = timeStr;
      }
      saveStorage();
      renderAll();
    }

    function quickOT(hrs) {
      beepAndVibrate();
      const key = todayISO();
      logs[key] = {
        status: "P",
        ot: hrs,
        shift: logs[key]?.shift || cfg.shift,
        tiffin: hrs >= 4 ? "yes" : "no",
        inTime: logs[key]?.inTime || "08:00 AM"
      };
      saveStorage();
      renderAll();
    }

    function seedFridays(y, m) {
      const dim = new Date(y, m + 1, 0).getDate();
      let touched = false;
      for (let d = 1; d <= dim; d++) {
        const dt = new Date(y, m, d);
        if (dt.getDay() === 5) {
          const k = `${y}-${String(m + 1).padStart(2, "0")}-${String(d).padStart(2, "0")}`;
          if (!logs[k]) {
            logs[k] = { status: "OFF", ot: 0, shift: "Day", tiffin: "no" };
            touched = true;
          }
        }
      }
      if (touched) saveStorage();
    }

    function calcMonth(y, m) {
      seedFridays(y, m);
      const dim = new Date(y, m + 1, 0).getDate();
      let pDays = 0, offDays = 0, absDays = 0, leaveDays = 0;
      let otHrs = 0, nightCnt = 0, tiffinCnt = 0;

      for (let d = 1; d <= dim; d++) {
        const k = `${y}-${String(m + 1).padStart(2, "0")}-${String(d).padStart(2, "0")}`;
        const item = logs[k];
        if (!item || !item.status) continue;
        if (item.status === "P") {
          pDays++;
          otHrs += Number(item.ot || 0);
          if (item.shift === "Night") nightCnt++;
          if (item.tiffin === "yes") tiffinCnt++;
        } else if (item.status === "OFF") {
          offDays++;
        } else if (item.status === "A") {
          absDays++;
        } else if (item.status === "L") {
          leaveDays++;
        }
      }

      const fixedGross = Number(cfg.basic) + Number(cfg.house) + Number(cfg.medical) + Number(cfg.transport) + Number(cfg.food);
      const otRate = Number(cfg.customOT) > 0 ? Number(cfg.customOT) : (Number(cfg.basic) / 208) * 2;
      const otTk = Math.round(otHrs * otRate);
      const bonusTk = absDays === 0 ? Number(cfg.bonus) : 0;
      const nightTk = nightCnt * Number(cfg.night);
      const tiffinTk = tiffinCnt * Number(cfg.tiffin);
      const absCutTk = Math.round((Number(cfg.basic) / 30) * absDays);

      const ym = `${y}-${String(m + 1).padStart(2, "0")}`;
      let advTk = 0, extraTk = 0;
      txList.forEach(t => {
        if (t.ym === ym) {
          if (t.kind === "advance") advTk += Number(t.amount);
          else extraTk += Number(t.amount);
        }
      });

      const netTk = Math.max(0, fixedGross - absCutTk + otTk + bonusTk + nightTk + tiffinTk + extraTk - advTk);
      return {
        pDays, offDays, absDays, leaveDays,
        otHrs, otRate: otRate.toFixed(2), otTk,
        fixedGross, bonusTk, nightCnt, nightTk, tiffinCnt, tiffinTk,
        absCutTk, advTk, extraTk, netTk
      };
    }

    function drawCal(gridId, titleId) {
      const y = curMonthDate.getFullYear();
      const m = curMonthDate.getMonth();
      document.getElementById(titleId).textContent = `${MONTHS_BN[m]} ${y}`;
      const grid = document.getElementById(gridId);
      grid.innerHTML = "";

      const firstDow = new Date(y, m, 1).getDay();
      const padStart = (firstDow + 1) % 7;
      const dim = new Date(y, m + 1, 0).getDate();
      const tKey = todayISO();

      for (let i = 0; i < padStart; i++) {
        const b = document.createElement("div");
        b.className = "cal-cell blank";
        grid.appendChild(b);
      }

      for (let d = 1; d <= dim; d++) {
        const k = `${y}-${String(m + 1).padStart(2, "0")}-${String(d).padStart(2, "0")}`;
        const item = logs[k];
        const cell = document.createElement("div");
        cell.className = "cal-cell" + (k === tKey ? " is-today" : "") + (item?.status ? ` st-${item.status}` : "");
        cell.onclick = () => openModal(k);

        let tag = "";
        if (item?.status === "P") tag = item.ot > 0 ? `P+${item.ot}h` : "P (8h)";
        else if (item?.status === "OFF") tag = "ছুটি";
        else if (item?.status === "A") tag = "অ্যাবসেন্ট";
        else if (item?.status === "L") tag = "CL/SL";

        cell.innerHTML = `<div class="num">${d}</div><div class="tag">${tag}</div>`;
        grid.appendChild(cell);
      }
    }

    function shiftMonth(delta) {
      curMonthDate.setMonth(curMonthDate.getMonth() + delta);
      renderAll();
    }

    function openModal(k) {
      editingKey = k;
      const item = logs[k] || { status: "P", ot: 0, shift: cfg.shift, tiffin: "no" };
      document.getElementById("modalTitle").textContent = `তারিখ: ${k}`;
      document.getElementById("mStatus").value = item.status || "";
      document.getElementById("mOT").value = item.ot || 0;
      document.getElementById("mShift").value = item.shift || "Day";
      document.getElementById("mTiffin").value = item.tiffin || "no";
      document.getElementById("editModal").classList.add("show");
    }

    function closeModal() {
      document.getElementById("editModal").classList.remove("show");
    }

    function saveModalDay() {
      const st = document.getElementById("mStatus").value;
      const ot = parseFloat(document.getElementById("mOT").value) || 0;
      const sh = document.getElementById("mShift").value;
      const tf = document.getElementById("mTiffin").value;
      if (!st) delete logs[editingKey];
      else logs[editingKey] = { status: st, ot, shift: sh, tiffin: tf };
      saveStorage();
      closeModal();
      beepAndVibrate();
      renderAll();
    }

    function saveTx() {
      const kind = document.getElementById("txKind").value;
      const amount = parseFloat(document.getElementById("txTk").value);
      const desc = document.getElementById("txDesc").value.trim() || (kind === "advance" ? "অ্যাডভান্স" : "অতিরিক্ত আয়");
      if (!amount || amount <= 0) return;
      const ym = `${curMonthDate.getFullYear()}-${String(curMonthDate.getMonth() + 1).padStart(2, "0")}`;
      txList.unshift({ id: Date.now(), ym, kind, amount, desc, date: todayISO() });
      document.getElementById("txTk").value = "";
      document.getElementById("txDesc").value = "";
      saveStorage();
      renderAll();
    }

    function delTx(id) {
      txList = txList.filter(x => x.id !== id);
      saveStorage();
      renderAll();
    }

    function fillSettingsInputs() {
      document.getElementById("inName").value = cfg.name;
      document.getElementById("inMeta").value = cfg.meta;
      document.getElementById("inBasic").value = cfg.basic;
      document.getElementById("inHouse").value = cfg.house;
      document.getElementById("inMedical").value = cfg.medical;
      document.getElementById("inTransport").value = cfg.transport;
      document.getElementById("inFood").value = cfg.food;
      document.getElementById("inBonus").value = cfg.bonus;
      document.getElementById("inNight").value = cfg.night;
      document.getElementById("inTiffin").value = cfg.tiffin;
      document.getElementById("inCustomOT").value = cfg.customOT;
    }

    function saveConfig() {
      cfg.name = document.getElementById("inName").value.trim() || DEFAULT_CFG.name;
      cfg.meta = document.getElementById("inMeta").value.trim() || DEFAULT_CFG.meta;
      cfg.basic = Number(document.getElementById("inBasic").value) || 0;
      cfg.house = Number(document.getElementById("inHouse").value) || 0;
      cfg.medical = Number(document.getElementById("inMedical").value) || 0;
      cfg.transport = Number(document.getElementById("inTransport").value) || 0;
      cfg.food = Number(document.getElementById("inFood").value) || 0;
      cfg.bonus = Number(document.getElementById("inBonus").value) || 0;
      cfg.night = Number(document.getElementById("inNight").value) || 0;
      cfg.tiffin = Number(document.getElementById("inTiffin").value) || 0;
      cfg.customOT = Number(document.getElementById("inCustomOT").value) || 0;
      saveStorage();
      beepAndVibrate();
      renderAll();
      alert("বেতন ও ওটি রেট সেভ হয়েছে!");
    }

    function exportBackup() {
      document.getElementById("backupArea").value = JSON.stringify({ cfg, logs, txList });
    }

    function importBackup() {
      try {
        const raw = JSON.parse(document.getElementById("backupArea").value);
        if (raw.cfg) cfg = Object.assign({}, DEFAULT_CFG, raw.cfg);
        if (raw.logs) logs = raw.logs;
        if (raw.txList) txList = raw.txList;
        saveStorage();
        renderAll();
        alert("ব্যাকআপ সফলভাবে রিস্টোর হয়েছে!");
      } catch (e) {
        alert("সঠিক ব্যাকআপ ডাটা দিন।");
      }
    }

    function resetAllData() {
      if (!confirm("সব হাজিরা, হিসাব ও সেটিংস মুছে ফেলতে চান?")) return;
      localStorage.removeItem("epz_cfg_v2");
      localStorage.removeItem("epz_logs_v2");
      localStorage.removeItem("epz_tx_v2");
      cfg = Object.assign({}, DEFAULT_CFG);
      logs = {};
      txList = [];
      fillSettingsInputs();
      renderAll();
    }

    function openTab(tabId, btnEl) {
      document.querySelectorAll(".page-tab").forEach(p => p.classList.remove("active"));
      document.getElementById(`tab-${tabId}`).classList.add("active");
      document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
    }

    function renderAll() {
      document.getElementById("uiName").textContent = cfg.name;
      document.getElementById("uiMeta").textContent = cfg.meta;
      document.getElementById("shiftModeBtn").textContent = cfg.shift === "Day" ? "☀️ ডে শিফট" : "🌙 নাইট শিফট";

      const tKey = todayISO();
      const tLog = logs[tKey];
      const pBtn = document.getElementById("punchBtn");
      const pLbl = document.getElementById("punchLabel");
      const pSub = document.getElementById("punchSub");
      const pPill = document.getElementById("punchStatusPill");

      if (tLog && tLog.status === "P") {
        pBtn.classList.add("active-present");
        pLbl.textContent = "PRESENT ✓";
        pSub.textContent = `8h + ${tLog.ot || 0}h OT`;
        pPill.textContent = `আজ উপস্থিত (In: ${tLog.inTime || "08:00 AM"}${tLog.outTime ? " | Out: " + tLog.outTime : ""})`;
      } else {
        pBtn.classList.remove("active-present");
        pLbl.textContent = "PUNCH";
        pSub.textContent = "হাজিরা দিন";
        pPill.textContent = "আজকের পাঞ্চ এখনো হয়নি";
      }

      const y = curMonthDate.getFullYear();
      const m = curMonthDate.getMonth();
      const s = calcMonth(y, m);

      document.getElementById("stPresent").textContent = `${s.pDays} দিন`;
      const stBonus = document.getElementById("stBonus");
      if (s.absDays === 0) {
        stBonus.className = "stat-desc c-green";
        stBonus.textContent = `বোনাস: ৳${s.bonusTk} নিরাপদ ✓`;
      } else {
        stBonus.className = "stat-desc c-red";
        stBonus.textContent = `বোনাস কাটা (${s.absDays} অ্যাবসেন্ট)`;
      }

      document.getElementById("stOT").textContent = `${s.otHrs} ঘণ্টা`;
      document.getElementById("stOTTk").textContent = `৳${s.otTk} (৳${s.otRate}/ঘণ্টা)`;

      document.getElementById("stOffAbs").textContent = `${s.offDays} / ${s.absDays}`;
      document.getElementById("stOff").textContent = `কোম্পানি: ${s.offDays} দিন`;
      document.getElementById("stAbs").textContent = `নিজের: ${s.absDays} দিন`;

      document.getElementById("uiNetSalary").textContent = `৳${s.netTk.toLocaleString()}`;
      document.getElementById("uiSalaryBreak").textContent =
        `ফিক্সড: ৳${s.fixedGross} + ওটি: ৳${s.otTk} + বোনাস/ভাতা: ৳${s.bonusTk + s.nightTk + s.tiffinTk} - অ্যাবসেন্ট/অ্যাডভান্স: ৳${s.absCutTk + s.advTk}`;

      drawCal("calGrid1", "calTitle1");
      drawCal("calGrid2", "calTitle2");

      document.getElementById("slipSub").textContent = `${MONTHS_BN[m]} ${y} — অটো জেনারেটেড বিবরণী`;
      document.getElementById("slipBox").innerHTML = `
        <div class="slip-line"><span>মূল বেতন (Basic)</span><span>৳${cfg.basic}</span></div>
        <div class="slip-line"><span>বাড়ি ভাড়া (House Rent)</span><span>৳${cfg.house}</span></div>
        <div class="slip-line"><span>চিকিৎসা ভাতা (Medical)</span><span>৳${cfg.medical}</span></div>
        <div class="slip-line"><span>যাতায়াত ভাতা (Transport)</span><span>৳${cfg.transport}</span></div>
        <div class="slip-line"><span>খাদ্য ভাতা (Food)</span><span>৳${cfg.food}</span></div>
        <div class="slip-line"><span>হাজিরা বোনাস</span><span>৳${s.bonusTk}</span></div>
        <div class="slip-line"><span>ওভারটাইম (${s.otHrs}h × ৳${s.otRate})</span><span>৳${s.otTk}</span></div>
        <div class="slip-line"><span>নাইট ভাতা (${s.nightCnt} রাত)</span><span>৳${s.nightTk}</span></div>
        <div class="slip-line"><span>টিফিন ভাতা (${s.tiffinCnt} দিন)</span><span>৳${s.tiffinTk}</span></div>
        <div class="slip-line"><span>অতিরিক্ত আয়</span><span>+ ৳${s.extraTk}</span></div>
        <div class="slip-line c-red"><span>নিজের অ্যাবসেন্ট কর্তন (${s.absDays} দিন)</span><span>- ৳${s.absCutTk}</span></div>
        <div class="slip-line c-red"><span>অ্যাডভান্স কর্তন</span><span>- ৳${s.advTk}</span></div>
        <div class="slip-line grand"><span>নিট প্রাপ্য বেতন</span><span>৳${s.netTk.toLocaleString()}</span></div>
      `;

      const ym = `${y}-${String(m + 1).padStart(2, "0")}`;
      const rows = txList.filter(t => t.ym === ym);
      const box = document.getElementById("txContainer");
      if (!rows.length) {
        box.innerHTML = `<p style="font-size:12px; color:var(--muted);">এই মাসে কোনো লেনদেন এন্ট্রি নেই।</p>`;
      } else {
        box.innerHTML = rows.map(r => `
          <div class="ledger-row">
            <div>
              <strong>${r.desc}</strong>
              <div style="font-size:11px; color:var(--muted);">${r.date}</div>
            </div>
            <div style="display:flex; align-items:center; gap:8px;">
              <span style="font-weight:800; color:${r.kind === "advance" ? "var(--red)" : "var(--green)"};">
                ${r.kind === "advance" ? "-" : "+"}৳${r.amount}
              </span>
              <button class="btn-del" onclick="delTx(${r.id})">✕</button>
            </div>
          </div>
        `).join("");
      }
    }

    fillSettingsInputs();
    renderAll();
  </script>
</body>
</html>
