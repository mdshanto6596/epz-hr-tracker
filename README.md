<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f2942" />
  <title>EPZ HR Mastermind — সম্পূর্ণ হাজিরা ও বেতন সিস্টেম</title>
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

    /* Top Header */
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
      letter-spacing: 0.2px;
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

    /* Main Layout */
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

    /* User & Clock Strip */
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

    /* Big Circular Animated Punch Button */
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
      0% {
        transform: scale(0.92);
        opacity: 0.9;
      }
      100% {
        transform: scale(1.48);
        opacity: 0;
      }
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
      transition
