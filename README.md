# ubiquitous-octo-waffl
[index.html](https://github.com/user-attachments/files/36016254/index.html)
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ESP32 Smart Heart Relay</title>
  <style>
    :root {
      --bg-base: #0b0f19;
      --panel-bg: #111625;
      --panel-inner: #0d121e;
      --border-line: rgba(148, 163, 184, 0.14);
      --pink-glow: #f43f5e;
      --cyan-accent: #22d3ee;
      --amber-accent: #fbbf24;
      --text-primary: #f8fafc;
      --text-secondary: #94a3b8;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at 25% 20%, #131b2e 0%, #090d16 100%);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 24px;
      transition: background 0.5s ease;
    }

    body.is-on {
      background: radial-gradient(circle at 22% 35%, rgba(244, 63, 94, 0.16) 0%, #090d16 65%);
    }

    .main-grid {
      width: 100%;
      max-width: 1180px;
      display: grid;
      grid-template-columns: 350px 1fr;
      gap: 24px;
      align-items: stretch;
    }

    /* ================= LEFT: PHONE MOCKUP ================= */
    .phone-frame {
      background: #101522;
      border: 2px solid rgba(148, 163, 184, 0.18);
      border-radius: 38px;
      padding: 18px 16px 24px;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.75), inset 0 1px 1px rgba(255, 255, 255, 0.08);
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .url-bar {
      background: #0a0e17;
      border: 1px solid var(--border-line);
      border-radius: 14px;
      padding: 10px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .url-left {
      display: flex;
      align-items: center;
      gap: 8px;
      overflow: hidden;
    }

    .live-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #10b981;
      box-shadow: 0 0 8px #10b981;
      flex-shrink: 0;
    }

    .url-text {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
      color: #cbd5e1;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .esp-tag {
      background: rgba(34, 211, 238, 0.12);
      border: 1px solid rgba(34, 211, 238, 0.35);
      color: var(--cyan-accent);
      font-size: 10px;
      font-weight: 800;
      padding: 3px 8px;
      border-radius: 6px;
      cursor: pointer;
      flex-shrink: 0;
    }

    .phone-screen {
      flex: 1;
      background: linear-gradient(180deg, #131929 0%, #0d121d 100%);
      border: 1px solid var(--border-line);
      border-radius: 26px;
      padding: 28px 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      text-align: center;
      transition: border-color 0.4s ease, box-shadow 0.4s ease;
    }

    body.is-on .phone-screen {
      border-color: rgba(244, 63, 94, 0.35);
      box-shadow: inset 0 0 40px rgba(244, 63, 94, 0.08);
    }

    .sys-label {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 1.8px;
      color: #64748b;
    }

    .sys-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #475569;
      transition: all 0.3s ease;
    }

    body.is-on .sys-dot {
      background: var(--pink-glow);
      box-shadow: 0 0 8px var(--pink-glow);
    }

    .heart-orb {
      width: 136px;
      height: 136px;
      border-radius: 50%;
      background: #171e31;
      border: 1px solid rgba(148, 163, 184, 0.12);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      margin: 18px 0;
      transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
      box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.5);
    }

    .heart-orb:hover {
      transform: scale(1.03);
    }

    .heart-orb:active {
      transform: scale(0.96);
    }

    body.is-on .heart-orb {
      background: radial-gradient(circle, rgba(244, 63, 94, 0.25) 0%, rgba(244, 63, 94, 0.06) 70%);
      border-color: rgba(244, 63, 94, 0.55);
      box-shadow: 0 0 35px rgba(244, 63, 94, 0.35), inset 0 0 18px rgba(244, 63, 94, 0.25);
    }

    .heart-orb svg {
      width: 56px;
      height: 56px;
      stroke: #475569;
      fill: none;
      stroke-width: 1.8;
      transition: all 0.35s ease;
    }

    body.is-on .heart-orb svg {
      stroke: #fb7185;
      fill: rgba(244, 63, 94, 0.28);
      filter: drop-shadow(0 0 8px rgba(244, 63, 94, 0.7));
    }

    .state-title {
      font-size: 26px;
      font-weight: 800;
      letter-spacing: 3px;
      color: #cbd5e1;
      margin-bottom: 6px;
      transition: color 0.3s ease;
    }

    body.is-on .state-title {
      color: #fda4af;
      text-shadow: 0 0 20px rgba(244, 63, 94, 0.45);
    }

    .state-sub {
      font-size: 12px;
      color: #64748b;
      margin-bottom: 22px;
    }

    .action-btn {
      width: 100%;
      padding: 15px 20px;
      border-radius: 16px;
      border: 1px solid rgba(148, 163, 184, 0.16);
      background: #1b2336;
      color: #f1f5f9;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.25s ease;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
    }

    .action-btn:hover {
      background: #232d45;
    }

    body.is-on .action-btn {
      background: linear-gradient(135deg, #f43f5e, #e11d48);
      border-color: rgba(255, 255, 255, 0.2);
      color: #fff;
      box-shadow: 0 10px 25px -4px rgba(244, 63, 94, 0.55);
    }

    /* ================= RIGHT: HARDWARE SIMULATION ================= */
    .sim-panel {
      background: var(--panel-bg);
      border: 1px solid var(--border-line);
      border-radius: 26px;
      padding: 22px 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 18px;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.65);
    }

    .sim-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border-line);
    }

    .sim-title-wrap {
      display: flex;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .sim-badge {
      background: rgba(16, 185, 129, 0.12);
      border: 1px solid rgba(16, 185, 129, 0.38);
      color: #34d399;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.8px;
      padding: 6px 12px;
      border-radius: 8px;
    }

    .sim-heading {
      font-size: 15px;
      font-weight: 700;
      color: #e2e8f0;
    }

    .logic-pill {
      background: #0b0f19;
      border: 1px solid var(--border-line);
      border-radius: 10px;
      padding: 5px 8px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      color: #94a3b8;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    }

    .logic-pill button {
      border: none;
      background: transparent;
      color: #94a3b8;
      font-size: 11px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .logic-pill button.active {
      background: #f43f5e;
      color: #fff;
      box-shadow: 0 0 12px rgba(244, 63, 94, 0.45);
    }

    /* Circuit Grid Canvas */
    .canvas-box {
      position: relative;
      background-color: #090d16;
      background-image:
        linear-gradient(rgba(148, 163, 184, 0.05) 1px, transparent 1px),
        linear-gradient(90deg, rgba(148, 163, 184, 0.05) 1px, transparent 1px);
      background-size: 22px 22px;
      border: 1px solid var(--border-line);
      border-radius: 18px;
      padding: 14px;
      overflow: hidden;
    }

    .canvas-box svg {
      width: 100%;
      height: auto;
      display: block;
    }

    .clickable { cursor: pointer; }

    @keyframes flowDash {
      to { stroke-dashoffset: -20; }
    }
    .wire-active {
      stroke-dasharray: 5 5;
      animation: flowDash 0.55s linear infinite;
    }

    /* Bottom 4 Status Cards */
    .status-cards {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    .s-card {
      background: #0d121e;
      border: 1px solid var(--border-line);
      border-radius: 14px;
      padding: 14px 16px;
    }

    .s-card .k {
      font-size: 11px;
      color: var(--text-secondary);
      margin-bottom: 6px;
    }

    .s-card .v {
      font-size: 13.5px;
      font-weight: 800;
    }

    @media (max-width: 960px) {
      .main-grid {
        grid-template-columns: 1fr;
        max-width: 680px;
      }
      .status-cards {
        grid-template-columns: repeat(2, 1fr);
      }
    }
  </style>
</head>
<body>

  <div class="main-grid">
    <!-- ==================== LEFT: MOBILE UI ==================== -->
    <div class="phone-frame">
      <div class="url-bar">
        <div class="url-left">
          <span class="live-dot" id="connDot"></span>
          <span class="url-text" id="ipDisplay">http://192.168.1.105</span>
        </div>
        <button type="button" class="esp-tag" id="modeBtn" onclick="toggleMode()">ESP32</button>
      </div>

      <div class="phone-screen">
        <div class="sys-label">
          <span class="sys-dot"></span>
          <span>ESP32 SYSTEM</span>
        </div>

        <div class="heart-orb" onclick="togglePower()" title="คลิกเพื่อเปิด/ปิดไฟ">
          <svg viewBox="0 0 24 24" stroke-linecap="round" stroke-linejoin="round">
            <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
          </svg>
        </div>

        <div style="width:100%;">
          <div class="state-title" id="stateTitle">STANDBY</div>
          <div class="state-sub" id="stateSub">ระบบปิดการทำงานอยู่ • คลิกเพื่อเปิดไฟ</div>
          <button type="button" class="action-btn" id="mainBtn" onclick="togglePower()">เปิดสวิตช์</button>
        </div>
      </div>
    </div>

    <!-- ==================== RIGHT: HARDWARE SIMULATION ==================== -->
    <div class="sim-panel">
      <div class="sim-header">
        <div class="sim-title-wrap">
          <span class="sim-badge">HARDWARE SIMULATION</span>
          <span class="sim-heading">แผนผังการต่อสายและสถานะลอจิก</span>
        </div>

        <div class="logic-pill">
          <span>RELAY_ACTIVE_LOW:</span>
          <button type="button" id="bTrue" class="active" onclick="setActiveLow(true)">true</button>
          <button type="button" id="bFalse" onclick="setActiveLow(false)">false</button>
        </div>
      </div>

      <!-- Schematic SVG -->
      <div class="canvas-box">
        <svg viewBox="0 0 760 330" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <radialGradient id="heartGlowGrad" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#f43f5e" stop-opacity="0.65" />
              <stop offset="55%" stop-color="#fb7185" stop-opacity="0.22" />
              <stop offset="100%" stop-color="#f43f5e" stop-opacity="0" />
            </radialGradient>
            <filter id="glowBlur" x="-30%" y="-30%" width="160%" height="160%">
              <feGaussianBlur stdDeviation="3.5" result="blur" />
              <feMerge>
                <feMergeNode in="blur" />
                <feMergeNode in="SourceGraphic" />
              </feMerge>
            </filter>
          </defs>

          <!-- ===== WIRES: ESP32 to RELAY ===== -->
          <line x1="214" y1="95" x2="326" y2="95" stroke="#f43f5e" stroke-width="2.2" stroke-dasharray="4 3" />
          <line x1="214" y1="135" x2="326" y2="135" stroke="#64748b" stroke-width="2.2" />
          <polyline points="214,185 270,185 270,172 326,172" fill="none" stroke="#fbbf24" stroke-width="2.5" stroke-linejoin="round" />

          <!-- ===== WIRES: LOAD & BULB ===== -->
          <polyline id="wNoBase" points="516,120 645,120 645,142" fill="none" stroke="#334155" stroke-width="2.5" stroke-linejoin="round" />
          <polyline id="wNoFlow" points="516,120 645,120 645,142" fill="none" stroke="#fbbf24" stroke-width="2.5" stroke-linejoin="round" />

          <polyline points="516,162 560,162 560,275 595,275" fill="none" stroke="#ef4444" stroke-width="2.5" stroke-linejoin="round" />
          <polyline id="wSupplyFlow" points="595,275 560,275 560,162 516,162" fill="none" stroke="#fde047" stroke-width="2.5" stroke-linejoin="round" />

          <line x1="652" y1="208" x2="652" y2="260" stroke="#3b82f6" stroke-width="2.2" />

          <!-- ===== 1. ESP32 DEVKIT V1 ===== -->
          <g>
            <rect x="112" y="34" width="66" height="14" rx="2" fill="#1e293b" stroke="#475569" stroke-width="1.2" />
            <line x1="118" y1="39" x2="172" y2="39" stroke="#64748b" stroke-width="1.5" stroke-dasharray="6 3" />
            <line x1="118" y1="43" x2="172" y2="43" stroke="#64748b" stroke-width="1.5" stroke-dasharray="6 3" />

            <rect x="80" y="48" width="130" height="232" rx="14" fill="#131928" stroke="#334155" stroke-width="1.8" />

            <rect x="92" y="64" width="66" height="82" rx="6" fill="#1a2234" stroke="#475569" stroke-width="1.2" />
            <text x="125" y="100" text-anchor="middle" fill="#e2e8f0" font-size="9.5" font-weight="800">ESP-WROOM</text>
            <text x="125" y="114" text-anchor="middle" fill="#94a3b8" font-size="8.5">DevKit V1</text>

            <text x="200" y="98" text-anchor="end" fill="#fda4af" font-size="9.5" font-weight="700">VIN (5V)</text>
            <rect x="206" y="91" width="8" height="8" rx="1.5" fill="#f43f5e" />

            <text x="200" y="138" text-anchor="end" fill="#94a3b8" font-size="9.5" font-weight="700">GND</text>
            <rect x="206" y="131" width="8" height="8" rx="1.5" fill="#64748b" />

            <text x="200" y="188" text-anchor="end" fill="#fbbf24" font-size="9.5" font-weight="700">D23 (GPIO23)</text>
            <rect x="206" y="181" width="8" height="8" rx="1.5" fill="#fbbf24" />

            <circle cx="122" cy="222" r="4.5" fill="#ef4444" filter="url(#glowBlur)" />
            <text x="122" y="236" text-anchor="middle" fill="#94a3b8" font-size="8" font-weight="700">PWR</text>

            <circle id="cLed2" cx="168" cy="222" r="4.5" fill="#1e293b" stroke="#475569" stroke-width="1.2" />
            <text x="168" y="236" text-anchor="middle" fill="#94a3b8" font-size="8" font-weight="700">GPIO 2</text>

            <text x="145" y="258" text-anchor="middle" fill="#64748b" font-size="8.5">ESP32 Controller</text>
            <text x="145" y="270" text-anchor="middle" fill="#64748b" font-size="8.5">USB 5V</text>
            <rect x="133" y="276" width="24" height="8" rx="2" fill="#64748b" />
          </g>

          <!-- ===== 2. RELAY MODULE (1-CH) ===== -->
          <g class="clickable" onclick="togglePower()">
            <rect x="330" y="64" width="186" height="175" rx="14" fill="#0d1e42" stroke="#2563eb" stroke-width="1.8" />
            <text x="423" y="85" text-anchor="middle" fill="#93c5fd" font-size="10.5" font-weight="800" letter-spacing="0.5">RELAY MODULE (1-CH)</text>

            <rect x="326" y="91" width="8" height="8" rx="1.5" fill="#f43f5e" />
            <text x="342" y="98" fill="#fda4af" font-size="9.5" font-weight="700">VCC</text>

            <rect x="326" y="131" width="8" height="8" rx="1.5" fill="#64748b" />
            <text x="342" y="138" fill="#cbd5e1" font-size="9.5" font-weight="700">GND</text>

            <rect x="326" y="168" width="8" height="8" rx="1.5" fill="#fbbf24" />
            <text x="342" y="175" fill="#fbbf24" font-size="9.5" font-weight="700">IN</text>

            <circle id="cInLed" cx="362" cy="204" r="4.5" fill="#1e293b" stroke="#475569" stroke-width="1.2" />
            <text x="362" y="219" text-anchor="middle" fill="#94a3b8" font-size="8" font-weight="700">IN LED</text>

            <rect x="394" y="96" width="110" height="126" rx="8" fill="#0f2554" stroke="#3b82f6" stroke-width="1.3" />
            <text x="449" y="110" text-anchor="middle" fill="#cbd5e1" font-size="8.5" font-weight="700">SRD-05VDC-SL-C</text>

            <rect id="coilBox" x="406" y="130" width="16" height="44" rx="2" fill="none" stroke="#60a5fa" stroke-width="1.3" />
            <line x1="406" y1="130" x2="422" y2="174" stroke="#60a5fa" stroke-width="1.3" />
            <text x="414" y="187" text-anchor="middle" fill="#93c5fd" font-size="8" font-weight="700">COIL</text>

            <text x="476" y="128" text-anchor="end" fill="#fbbf24" font-size="9" font-weight="800">NO</text>
            <circle cx="486" cy="125" r="4" fill="#fbbf24" />

            <text x="458" y="158" text-anchor="end" fill="#fda4af" font-size="9" font-weight="800">COM</text>
            <circle cx="468" cy="155" r="4" fill="#f43f5e" />

            <text x="476" y="190" text-anchor="end" fill="#94a3b8" font-size="9" font-weight="800">NC</text>
            <circle cx="486" cy="187" r="4" fill="#64748b" />

            <line id="armLine" x1="468" y1="155" x2="486" y2="187" stroke="#ffffff" stroke-width="3" stroke-linecap="round" />
          </g>

          <!-- ===== 3. HEART LIGHT BULB ===== -->
          <g class="clickable" onclick="togglePower()">
            <circle id="bulbGlow" cx="645" cy="175" r="54" fill="url(#heartGlowGrad)" opacity="0" />

            <path id="bulbBody"
                  d="M 645 142 C 625 142, 613 156, 613 172 C 613 184, 622 193, 629 201 L 661 201 C 668 193, 677 184, 677 172 C 677 156, 665 142, 645 142 Z"
                  fill="rgba(30, 41, 59, 0.45)" stroke="#64748b" stroke-width="2" />

            <path id="heartFilament"
                  d="M 645 186 C 645 186, 631 177, 631 168 C 631 163, 635 160, 639 160 C 642 160, 644 162, 645 164 C 646 162, 648 160, 651 160 C 655 160, 659 163, 659 168 C 659 177, 645 186, 645 186 Z"
                  fill="none" stroke="#64748b" stroke-width="2" stroke-linejoin="round" />

            <rect x="631" y="201" width="28" height="13" rx="3" fill="#334155" />
            <line x1="631" y1="205" x2="659" y2="205" stroke="#1e293b" stroke-width="1.5" />
            <line x1="631" y1="209" x2="659" y2="209" stroke="#1e293b" stroke-width="1.5" />

            <text x="645" y="232" text-anchor="middle" fill="#e2e8f0" font-size="11" font-weight="700">หลอดไฟหัวใจ</text>
            <text x="645" y="245" text-anchor="middle" fill="#64748b" font-size="9">(คลิกเพื่อทดสอบ)</text>
          </g>

          <!-- ===== 4. POWER SOURCE (LOAD) ===== -->
          <g>
            <rect x="595" y="260" width="116" height="46" rx="10" fill="#101522" stroke="#334155" stroke-width="1.5" />
            <text x="653" y="277" text-anchor="middle" fill="#f8fafc" font-size="10" font-weight="700">แหล่งจ่ายไฟ (Load)</text>
            <text x="653" y="290" text-anchor="middle" fill="#64748b" font-size="8.5">AC 220V / DC 12V</text>
            <text x="628" y="301" text-anchor="middle" fill="#f43f5e" font-size="8.5" font-weight="700">L (+)</text>
            <text x="678" y="301" text-anchor="middle" fill="#38bdf8" font-size="8.5" font-weight="700">N (-)</text>
          </g>
        </svg>
      </div>

      <!-- 4 Telemetry Cards -->
      <div class="status-cards">
        <div class="s-card">
          <div class="k">สถานะหลอดไฟ</div>
          <div class="v" id="vBulb" style="color:#f8fafc;">OFF (ดับ)</div>
        </div>
        <div class="s-card">
          <div class="k">ขา D23 (GPIO 23)</div>
          <div class="v" id="vPin23" style="color:#fbbf24;">HIGH (3.3V)</div>
        </div>
        <div class="s-card">
          <div class="k">ไฟบอร์ด (GPIO 2)</div>
          <div class="v" id="vLed2" style="color:#94a3b8;">LOW (ดับ)</div>
        </div>
        <div class="s-card">
          <div class="k">หน้าสัมผัสรีเลย์</div>
          <div class="v" id="vContact" style="color:#22d3ee;">COM → NC (ตัดวงจร)</div>
        </div>
      </div>
    </div>
  </div>

  <script>
    var activeLow = true;
    var isOn = false;
    var isHttp = (window.location.protocol === 'http:' || window.location.protocol === 'https:');
    var simMode = !isHttp;

    if (isHttp && window.location.hostname) {
      document.getElementById('ipDisplay').textContent = 'http://' + window.location.hostname;
    }

    function updateModeBadge() {
      var btn = document.getElementById('modeBtn');
      var dot = document.getElementById('connDot');
      if (simMode) {
        btn.textContent = 'SIM';
        btn.style.color = '#fbbf24';
        btn.style.borderColor = 'rgba(251, 191, 36, 0.4)';
        dot.style.background = '#fbbf24';
        dot.style.boxShadow = '0 0 8px #fbbf24';
      } else {
        btn.textContent = 'ESP32';
        btn.style.color = '#22d3ee';
        btn.style.borderColor = 'rgba(34, 211, 238, 0.35)';
        dot.style.background = '#10b981';
        dot.style.boxShadow = '0 0 8px #10b981';
      }
    }

    function setActiveLow(val) {
      activeLow = !!val;
      document.getElementById('bTrue').className = activeLow ? 'active' : '';
      document.getElementById('bFalse').className = !activeLow ? 'active' : '';
      drawState();
      if (!simMode) {
        fetch('/set-active-low?value=' + (activeLow ? '1' : '0')).catch(function () {});
      }
    }

    function toggleMode() {
      simMode = !simMode;
      updateModeBadge();
      if (!simMode) loadStatus();
    }

    function drawState() {
      var pin23High = activeLow ? !isOn : isOn;
      var vPin23 = document.getElementById('vPin23');
      vPin23.textContent = pin23High ? 'HIGH (3.3V)' : 'LOW (0V)';
      vPin23.style.color = pin23High ? '#fbbf24' : '#22d3ee';

      var vBulb = document.getElementById('vBulb');
      var vLed2 = document.getElementById('vLed2');
      var vContact = document.getElementById('vContact');
      var stateTitle = document.getElementById('stateTitle');
      var stateSub = document.getElementById('stateSub');
      var mainBtn = document.getElementById('mainBtn');

      var armLine = document.getElementById('armLine');
      var cInLed = document.getElementById('cInLed');
      var cLed2 = document.getElementById('cLed2');
      var coilBox = document.getElementById('coilBox');
      var bulbBody = document.getElementById('bulbBody');
      var heartFilament = document.getElementById('heartFilament');
      var bulbGlow = document.getElementById('bulbGlow');
      var wNoBase = document.getElementById('wNoBase');
      var wNoFlow = document.getElementById('wNoFlow');
      var wSupplyFlow = document.getElementById('wSupplyFlow');

      if (isOn) {
        document.body.classList.add('is-on');

        stateTitle.textContent = 'ACTIVE';
        stateSub.textContent = 'เปิดค้างตลอด • คลิกเพื่อปิดไฟ';
        mainBtn.textContent = 'ปิดสวิตช์';

        vBulb.textContent = 'ON (เปิดค้าง)';
        vBulb.style.color = '#fb7185';

        vLed2.textContent = 'HIGH (ติด)';
        vLed2.style.color = '#22d3ee';

        vContact.textContent = 'COM → NO (ต่อวงจร)';
        vContact.style.color = '#fbbf24';

        armLine.setAttribute('x2', '486');
        armLine.setAttribute('y2', '125');
        armLine.setAttribute('stroke', '#fbbf24');

        cInLed.setAttribute('fill', '#f43f5e');
        cInLed.setAttribute('filter', 'url(#glowBlur)');
        cLed2.setAttribute('fill', '#22d3ee');
        cLed2.setAttribute('filter', 'url(#glowBlur)');
        coilBox.setAttribute('stroke', '#fbbf24');

        bulbBody.setAttribute('fill', 'rgba(244, 63, 94, 0.22)');
        bulbBody.setAttribute('stroke', '#fb7185');
        heartFilament.setAttribute('stroke', '#fda4af');
        heartFilament.setAttribute('fill', 'rgba(244, 63, 94, 0.45)');
        heartFilament.setAttribute('filter', 'url(#glowBlur)');
        bulbGlow.setAttribute('opacity', '1');

        wNoBase.setAttribute('stroke', '#f59e0b');
        wNoFlow.setAttribute('class', 'wire-active');
        wSupplyFlow.setAttribute('class', 'wire-active');
      } else {
        document.body.classList.remove('is-on');

        stateTitle.textContent = 'STANDBY';
        stateSub.textContent = 'ระบบปิดการทำงานอยู่ • คลิกเพื่อเปิดไฟ';
        mainBtn.textContent = 'เปิดสวิตช์';

        vBulb.textContent = 'OFF (ดับ)';
        vBulb.style.color = '#f8fafc';

        vLed2.textContent = 'LOW (ดับ)';
        vLed2.style.color = '#94a3b8';

        vContact.textContent = 'COM → NC (ตัดวงจร)';
        vContact.style.color = '#22d3ee';

        armLine.setAttribute('x2', '486');
        armLine.setAttribute('y2', '187');
        armLine.setAttribute('stroke', '#ffffff');

        cInLed.setAttribute('fill', '#1e293b');
        cInLed.removeAttribute('filter');
        cLed2.setAttribute('fill', '#1e293b');
        cLed2.removeAttribute('filter');
        coilBox.setAttribute('stroke', '#60a5fa');

        bulbBody.setAttribute('fill', 'rgba(30, 41, 59, 0.45)');
        bulbBody.setAttribute('stroke', '#64748b');
        heartFilament.setAttribute('stroke', '#64748b');
        heartFilament.setAttribute('fill', 'none');
        heartFilament.removeAttribute('filter');
        bulbGlow.setAttribute('opacity', '0');

        wNoBase.setAttribute('stroke', '#334155');
        wNoFlow.setAttribute('class', '');
        wSupplyFlow.setAttribute('class', '');
      }
    }

    function togglePower() {
      isOn = !isOn;
      drawState();

      if (simMode) return;

      fetch('/toggle', { cache: 'no-store' })
        .then(function (r) { return r.json(); })
        .then(function (d) {
          if (typeof d.state === 'boolean') {
            isOn = d.state;
            drawState();
          }
        })
        .catch(function () {
          simMode = true;
          updateModeBadge();
        });
    }

    function loadStatus() {
      if (simMode) return;
      fetch('/status', { cache: 'no-store' })
        .then(function (r) { return r.json(); })
        .then(function (d) {
          if (typeof d.activeLow === 'boolean') {
            activeLow = d.activeLow;
            document.getElementById('bTrue').className = activeLow ? 'active' : '';
            document.getElementById('bFalse').className = !activeLow ? 'active' : '';
          }
          if (typeof d.state === 'boolean') {
            isOn = d.state;
          }
          drawState();
        })
        .catch(function () {
          simMode = true;
          updateModeBadge();
        });
    }

    updateModeBadge();
    drawState();
    if (!simMode) {
      loadStatus();
      setInterval(loadStatus, 2500);
    }
  </script>
</body>
</html>
