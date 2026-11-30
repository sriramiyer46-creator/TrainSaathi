<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TrainSaathi — Your Smart Rail Companion</title>
  <style>
    :root {
      --primary: #1e3a8a;
      --primary-light: #2563eb;
      --accent: #f97316;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --success: #16a34a;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .app-container {
      width: 100%;
      max-width: 480px;
      background: var(--bg);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      box-shadow: 0 0 25px rgba(0, 0, 0, 0.08);
    }

    header {
      background: linear-gradient(135deg, var(--primary), var(--primary-light));
      color: white;
      padding: 20px 18px 24px;
      border-bottom-left-radius: 22px;
      border-bottom-right-radius: 22px;
    }

    header h1 {
      font-size: 1.5rem;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    header p {
      font-size: 0.88rem;
      opacity: 0.9;
      margin-top: 4px;
    }

    .tabs {
      display: flex;
      background: var(--card);
      margin: -16px 16px 14px;
      border-radius: 12px;
      padding: 5px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
    }

    .tab-btn {
      flex: 1;
      border: none;
      background: transparent;
      padding: 10px 6px;
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--muted);
      border-radius: 8px;
      cursor: pointer;
      transition: 0.2s;
    }

    .tab-btn.active {
      background: var(--primary);
      color: white;
    }

    .content {
      padding: 0 16px 24px;
      flex: 1;
    }

    .section {
      display: none;
    }

    .section.active {
      display: block;
    }

    .card {
      background: var(--card);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 14px;
      border: 1px solid var(--border);
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.03);
    }

    .input-group {
      margin-bottom: 12px;
    }

    label {
      display: block;
      font-size: 0.8rem;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 5px;
    }

    input, select {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.95rem;
      outline: none;
    }

    input:focus, select:focus {
      border-color: var(--primary-light);
    }

    .btn {
      width: 100%;
      padding: 12px;
      background: var(--accent);
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: opacity 0.2s;
    }

    .btn:hover {
      opacity: 0.92;
    }

    .train-item {
      border-left: 4px solid var(--primary-light);
      padding-left: 12px;
      margin-bottom: 12px;
    }

    .train-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 4px;
    }

    .train-name {
      font-weight: 700;
      font-size: 1rem;
    }

    .badge {
      font-size: 0.75rem;
      padding: 3px 8px;
      border-radius: 99px;
      background: #dcfce7;
      color: var(--success);
      font-weight: 600;
    }

    .train-meta {
      font-size: 0.85rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      margin-top: 6px;
    }

    .coach-strip {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding: 8px 0;
    }

    .coach {
      min-width: 44px;
      padding: 8px 4px;
      text-align: center;
      background: #e0e7ff;
      color: var(--primary);
      border-radius: 6px;
      font-size: 0.78rem;
      font-weight: 700;
    }

    .coach.engine {
      background: var(--primary);
      color: white;
    }

    .coach.highlight {
      background: var(--accent);
      color: white;
    }

    /* Chat Assistant */
    .chat-box {
      height: 260px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
      padding: 8px;
      background: #f8fafc;
      border-radius: 10px;
      margin-bottom: 10px;
      border: 1px solid var(--border);
    }

    .msg {
      max-width: 82%;
      padding: 9px 12px;
      border-radius: 12px;
      font-size: 0.88rem;
      line-height: 1.4;
    }

    .msg.bot {
      background: #e2e8f0;
      color: var(--text);
      align-self: flex-start;
      border-bottom-left-radius: 2px;
    }

    .msg.user {
      background: var(--primary);
      color: white;
      align-self: flex-end;
      border-bottom-right-radius: 2px;
    }

    .chat-input-row {
      display: flex;
      gap: 8px;
    }

    .chat-input-row input {
      flex: 1;
    }

    .chat-input-row button {
      width: auto;
      padding: 0 16px;
    }
  </style>
</head>
<body>

<div class="app-container">
  <header>
    <h1>🚆 TrainSaathi</h1>
    <p>Smart Rail Transit & Passenger Companion</p>
  </header>

  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('search', this)">Find Trains</button>
    <button class="tab-btn" onclick="switchTab('pnr', this)">PNR & Coach</button>
    <button class="tab-btn" onclick="switchTab('saathi', this)">AI Saathi</button>
  </div>

  <div class="content">
    <!-- TAB 1: SEARCH TRAINS -->
    <div id="search" class="section active">
      <div class="card">
        <div class="input-group">
          <label>From Station</label>
          <select id="fromStation">
            <option value="MAS">MGR Chennai Central (MAS)</option>
            <option value="ERS">Ernakulam Junction (ERS)</option>
            <option value="SBC">KSR Bengaluru (SBC)</option>
          </select>
        </div>
        <div class="input-group">
          <label>To Station</label>
          <select id="toStation">
            <option value="ERS">Ernakulam Junction (ERS)</option>
            <option value="MAS">MGR Chennai Central (MAS)</option>
            <option value="CBE">Coimbatore Junction (CBE)</option>
          </select>
        </div>
        <button class="btn" onclick="searchTrains()">Search Live Trains</button>
      </div>

      <div id="trainResults"></div>
    </div>

    <!-- TAB 2: PNR & COACH POSITION -->
    <div id="pnr" class="section">
      <div class="card">
        <div class="input-group">
          <label>Enter 10-Digit PNR Number</label>
          <input type="text" id="pnrInput" maxlength="10" placeholder="e.g. 4521890341" />
        </div>
        <button class="btn" onclick="checkPNR()">Check Status & Coach</button>
      </div>

      <div id="pnrResult"></div>
    </div>

    <!-- TAB 3: AI SAATHI ASSISTANT -->
    <div id="saathi" class="section">
      <div class="card">
        <div class="chat-box" id="chatBox">
          <div class="msg bot">Namaste! I'm <b>TrainSaathi AI</b>. Ask me about platform numbers, coach positions, luggage rules, or station facilities!</div>
        </div>
        <div class="chat-input-row">
          <input type="text" id="chatInput" placeholder="Ask a travel question..." onkeypress="if(event.key==='Enter') sendMessage()" />
          <button class="btn" onclick="sendMessage()">Send</button>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
  const trainsData = [
    {
      no: "12695",
      name: "Trivandrum SF Express",
      from: "MAS",
      to: "ERS",
      dep: "15:20",
      arr: "03:15",
      status: "On Time • PF 4",
      seats: "3A: AVL 14 | SL: RAC 8"
    },
    {
      no: "22639",
      name: "Alleppey SF Express",
      from: "MAS",
      to: "ERS",
      dep: "20:55",
      arr: "08:40",
      status: "Delayed 10m • PF 7",
      seats: "3A: AVL 6 | SL: AVL 22"
    },
    {
      no: "12678",
      name: "Ernakulam Intercity",
      from: "SBC",
      to: "ERS",
      dep: "06:10",
      arr: "16:55",
      status: "On Time • PF 2",
      seats: "CC: AVL 31 | 2S: AVL 54"
    }
  ];

  function switchTab(tabId, btn) {
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    btn.classList.add('active');
  }

  function searchTrains() {
    const from = document.getElementById('fromStation').value;
    const to = document.getElementById('toStation').value;
    const container = document.getElementById('trainResults');

    if (from === to) {
      container.innerHTML = `<div class="card"><p style="color:#dc2626;font-size:0.9rem;">Source and destination stations cannot be the same.</p></div>`;
      return;
    }

    const matches = trainsData.filter(t => t.from === from && t.to === to);
    const list = matches.length ? matches : [
      {
        no: "12623",
        name: "Chennai - Trivandrum Mail",
        from,
        to,
        dep: "19:45",
        arr: "07:30",
        status: "On Time • PF 5",
        seats: "2A: AVL 4 | 3A: AVL 19"
      }
    ];

    container.innerHTML = list.map(t => `
      <div class="card">
        <div class="train-item">
          <div class="train-header">
            <span class="train-name">${t.no} • ${t.name}</span>
            <span class="badge">${t.status}</span>
          </div>
          <div class="train-meta">
            <span><b>${t.dep}</b> (${t.from}) → <b>${t.arr}</b> (${t.to})</span>
          </div>
          <div class="train-meta" style="color:#1e3a8a;font-weight:600;">
            <span>${t.seats}</span>
          </div>
        </div>
      </div>
    `).join('');
  }

  function checkPNR() {
    const pnr = document.getElementById('pnrInput').value.trim();
    const out = document.getElementById('pnrResult');

    if (pnr.length < 10 || isNaN(pnr)) {
      out.innerHTML = `<div class="card"><p style="color:#dc2626;font-size:0.9rem;">Please enter a valid 10-digit numeric PNR.</p></div>`;
      return;
    }

    out.innerHTML = `
      <div class="card">
        <div class="train-header">
          <span class="train-name">PNR: ${pnr}</span>
          <span class="badge">CNF • B2 / 42</span>
        </div>
        <p style="font-size:0.85rem;color:#64748b;margin:8px 0;">
          Train: <b>12695 Trivandrum SF Exp</b> • Expected PF: <b>4</b>
        </p>
        <label style="margin-top:10px;">Coach Position (Engine → Rear)</label>
        <div class="coach-strip">
          <div class="coach engine">ENG</div>
          <div class="coach">GEN</div>
          <div class="coach">A1</div>
          <div class="coach">B1</div>
          <div class="coach highlight">B2 ★</div>
          <div class="coach">B3</div>
          <div class="coach">S1</div>
          <div class="coach">S2</div>
        </div>
        <p style="font-size:0.78rem;color:#f97316;font-weight:600;margin-top:4px;">
          ★ Your coach (B2) is 5th from the engine.
        </p>
      </div>
    `;
  }

  function sendMessage() {
    const input = document.getElementById('chatInput');
    const text = input.value.trim();
    if (!text) return;

    const chatBox = document.getElementById('chatBox');
    chatBox.innerHTML += `<div class="msg user">${text}</div>`;
    input.value = '';

    const lower = text.toLowerCase();
    let reply = "I can help with live train status, coach positions, or station info. Try asking about 'platform', 'coach', or 'food'!";

    if (lower.includes('coach') || lower.includes('b2') || lower.includes('seat')) {
      reply = "Check the 'PNR & Coach' tab to see the exact coach sequence from the engine so you can stand at the right spot on the platform!";
    } else if (lower.includes('platform') || lower.includes('pf')) {
      reply = "Platform numbers are updated 30 minutes prior to departure. Most South-bound expresses at MAS depart from Platforms 4 to 7.";
    } else if (lower.includes('food') || lower.includes('water')) {
      reply = "IRCTC e-Catering is available at major junctions (MAS, CBE, ERS). You can order meals at least 2 hours before arrival.";
    }

    setTimeout(() => {
      chatBox.innerHTML += `<div class="msg bot">${reply}</div>`;
      chatBox.scrollTop = chatBox.scrollHeight;
    }, 300);
  }
</script>

</body>
</html>
