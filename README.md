<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shaxsiy Moliya Nazorati (UZS)</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --green: #10b981;
      --red: #ef4444;
      --blue: #3b82f6;
      --amber: #f59e0b;
      --border: #334155;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0; padding: 16px; background: var(--bg); color: var(--text);
    }
    .container { max-width: 1050px; margin: 0 auto; }
    header {
      display: flex; flex-wrap: wrap; justify-content: space-between;
      align-items: center; gap: 12px; margin-bottom: 20px;
    }
    h1 { font-size: 1.4rem; margin: 0; }
    .export-btns { display: flex; gap: 8px; flex-wrap: wrap; }
    button {
      cursor: pointer; border: none; border-radius: 8px;
      padding: 10px 14px; font-weight: 600; font-size: 0.9rem;
    }
    .btn-excel { background: var(--green); color: #052e16; }
    .btn-pdf { background: var(--blue); color: white; }
    .btn-primary { background: var(--blue); color: white; width: 100%; }
    .btn-sm { padding: 5px 10px; font-size: 0.8rem; }
    .btn-danger { background: var(--red); color: white; }
    .btn-done { background: var(--green); color: #052e16; }

    /* Kartalar */
    .summary-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px; margin-bottom: 20px;
    }
    .card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 12px; padding: 16px;
    }
    .card-label { color: var(--muted); font-size: 0.85rem; margin-bottom: 6px; }
    .card-val { font-size: 1.35rem; font-weight: 700; }
    .pos { color: var(--green); }
    .neg { color: var(--red); }
    .warn { color: var(--amber); }

    /* Tablar */
    .tabs { display: flex; gap: 8px; margin-bottom: 16px; flex-wrap: wrap; }
    .tab-btn {
      background: var(--card); color: var(--muted); border: 1px solid var(--border);
    }
    .tab-btn.active { background: var(--blue); color: white; border-color: var(--blue); }
    .section { display: none; }
    .section.active { display: block; }

    /* Formalar */
    .grid-2 {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 16px; margin-bottom: 20px;
    }
    .form-group { margin-bottom: 12px; }
    label { display: block; font-size: 0.85rem; color: var(--muted); margin-bottom: 4px; }
    input, select {
      width: 100%; padding: 10px; border-radius: 8px;
      border: 1px solid var(--border); background: #0f172a; color: var(--text);
    }

    /* Jadval */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 0.9rem; }
    th, td {
      padding: 10px; text-align: left; border-bottom: 1px solid var(--border);
    }
    th { color: var(--muted); font-weight: 600; }

    /* Jamg'arma progress */
    .progress-bg {
      background: #0f172a; border-radius: 999px; height: 12px;
      overflow: hidden; margin: 8px 0;
    }
    .progress-fill { background: var(--green); height: 100%; transition: width 0.3s; }

    /* PDF / Print uchun stil */
    @media print {
      body { background: white; color: black; padding: 0; }
      .export-btns, .tabs, .no-print { display: none !important; }
      .section { display: block !important; margin-bottom: 24px; }
      .card { background: white; border: 1px solid #ccc; color: black; }
      th, td { border-bottom: 1px solid #ccc; color: black; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Shaxsiy Moliya Nazorati (UZS)</h1>
      <div class="export-btns">
        <button class="btn-excel" onclick="exportExcel()">Excel (.csv) yuklab olish</button>
        <button class="btn-pdf" onclick="window.print()">PDF yuklab olish / Chop etish</button>
      </div>
    </header>

    <!-- Asosiy ko'rsatkichlar -->
    <div class="summary-grid">
      <div class="card">
        <div class="card-label">Joriy Balans</div>
        <div class="card-val" id="totalBalance">0 so'm</div>
      </div>
      <div class="card">
        <div class="card-label">Jami Kirim (Daxod)</div>
        <div class="card-val pos" id="totalIncome">0 so'm</div>
      </div>
      <div class="card">
        <div class="card-label">Jami Chiqim (Rasxod)</div>
        <div class="card-val neg" id="totalExpense">0 so'm</div>
      </div>
      <div class="card">
        <div class="card-label">Berilgan qarzlar (Haqdorlik)</div>
        <div class="card-val warn" id="totalLent">0 so'm</div>
      </div>
      <div class="card">
        <div class="card-label">Olingan qarzlar (Qarzdorlik)</div>
        <div class="card-val neg" id="totalBorrowed">0 so'm</div>
      </div>
      <div class="card">
        <div class="card-label">Jami Jamg'arma</div>
        <div class="card-val pos" id="totalSaved">0 so'm</div>
      </div>
    </div>

    <!-- Bo'limlar menyusi -->
    <div class="tabs no-print">
      <button class="tab-btn active" onclick="switchTab('txTab', this)">1. Pullar nazorati</button>
      <button class="tab-btn" onclick="switchTab('debtTab', this)">2. Qarzlar (Berdim / Oldim)</button>
      <button class="tab-btn" onclick="switchTab('saveTab', this)">3. Jamg'arma maqsadlari</button>
    </div>

    <!-- 1. KIRIM-CHIQIM BO'LIMI -->
    <div id="txTab" class="section active">
      <div class="grid-2">
        <div class="card no-print">
          <h3>Yangi kirim / chiqim qo'shish</h3>
          <form id="txForm">
            <div class="form-group">
              <label>Turi</label>
              <select id="txType">
                <option value="expense">Chiqim (Rasxod)</option>
                <option value="income">Kirim (Daxod)</option>
              </select>
            </div>
            <div class="form-group">
              <label>Summa (so'm)</label>
              <input type="number" id="txAmount" required min="1" placeholder="Masalan: 150000" />
            </div>
            <div class="form-group">
              <label>Kategoriya</label>
              <select id="txCategory">
                <option>Oziq-ovqat</option>
                <option>Transport</option>
                <option>Kommunal / Internet</option>
                <option>Kiyim-kechak</option>
                <option>Sog'liq / Dorixona</option>
                <option>Maosh / Daromad</option>
                <option>Boshqa</option>
              </select>
            </div>
            <div class="form-group">
              <label>Karta (oxirgi 4 raqam) yoki Naqd</label>
              <input type="text" id="txCard" maxlength="10" placeholder="Masalan: 8600 / Naqd" />
            </div>
            <div class="form-group">
              <label>Sana</label>
              <input type="date" id="txDate" required />
            </div>
            <div class="form-group">
              <label>Izoh</label>
              <input type="text" id="txNote" placeholder="Qisqacha izoh..." />
            </div>
            <button type="submit" class="btn-primary">Saqlash</button>
          </form>
        </div>

        <div class="card">
          <h3>Xarajatlar diagrammasi</h3>
          <canvas id="expenseChart"></canvas>
        </div>
      </div>

      <div class="card">
        <h3>Kirim-chiqimlar tarixi</h3>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Sana</th>
                <th>Turi</th>
                <th>Kategoriya</th>
                <th>Karta/Usul</th>
                <th>Izoh</th>
                <th>Summa</th>
                <th class="no-print">Amal</th>
              </tr>
            </thead>
            <tbody id="txList"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- 2. QARZLAR BO'LIMI -->
    <div id="debtTab" class="section">
      <div class="card no-print" style="margin-bottom: 16px;">
        <h3>Qarz qo'shish</h3>
        <form id="debtForm" class="grid-2" style="margin-bottom: 0;">
          <div>
            <div class="form-group">
              <label>Qarz turi</label>
              <select id="debtType">
                <option value="lent">Men qarz berdim (Menga qaytarishadi)</option>
                <option value="borrowed">Men qarz oldim (Men qaytarishim kerak)</option>
              </select>
            </div>
            <div class="form-group">
              <label>Kimga / Kimdan (Ism)</label>
              <input type="text" id="debtPerson" required placeholder="Masalan: Jasur" />
            </div>
          </div>
          <div>
            <div class="form-group">
              <label>Summa (so'm)</label>
              <input type="number" id="debtAmount" required min="1" placeholder="500000" />
            </div>
            <div class="form-group">
              <label>Qaytarish muddati</label>
              <input type="date" id="debtDue" required />
            </div>
            <button type="submit" class="btn-primary">Qarzni yozish</button>
          </div>
        </form>
      </div>

      <div class="card">
        <h3>Qarzlar ro'yxati</h3>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Holati</th>
                <th>Shaxs</th>
                <th>Summa</th>
                <th>Muddat</th>
                <th>Status</th>
                <th class="no-print">Amal</th>
              </tr>
            </thead>
            <tbody id="debtList"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- 3. JAMG'ARMA BO'LIMI -->
    <div id="saveTab" class="section">
      <div class="card no-print" style="margin-bottom: 16px;">
        <h3>Yangi jamg'arma maqsadi</h3>
        <form id="saveForm" class="grid-2" style="margin-bottom: 0;">
          <div class="form-group">
            <label>Maqsad nomi</label>
            <input type="text" id="saveTitle" required placeholder="Masalan: Yangi telefon / Zaxira fond" />
          </div>
          <div class="form-group">
            <label>Maqsad summasi (so'm)</label>
            <input type="number" id="saveTarget" required min="1" placeholder="10000000" />
          </div>
          <div class="form-group">
            <label>Hozir yig'ilgan summa (so'm)</label>
            <input type="number" id="saveCurrent" required min="0" value="0" />
          </div>
          <div style="display:flex; align-items:flex-end; margin-bottom:12px;">
            <button type="submit" class="btn-primary">Maqsad qo'shish</button>
          </div>
        </form>
      </div>

      <div id="saveList" class="grid-2"></div>
    </div>
  </div>

  <script>
    // Ma'lumotlarni LocalStorage'dan olish
    let transactions = JSON.parse(localStorage.getItem('uz_tx') || '[]');
    let debts = JSON.parse(localStorage.getItem('uz_debts') || '[]');
    let savings = JSON.parse(localStorage.getItem('uz_savings') || '[]');
    let chartInstance = null;

    document.getElementById('txDate').valueAsDate = new Date();
    document.getElementById('debtDue').valueAsDate = new Date();

    function fmt(num) {
      return Number(num).toLocaleString('uz-UZ') + " so'm";
    }

    function saveAll() {
      localStorage.setItem('uz_tx', JSON.stringify(transactions));
      localStorage.setItem('uz_debts', JSON.stringify(debts));
      localStorage.setItem('uz_savings', JSON.stringify(savings));
      renderAll();
    }

    function switchTab(id, btn) {
      document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.getElementById(id).classList.add('active');
      btn.classList.add('active');
    }

    // 1. Kirim-chiqim qo'shish
    document.getElementById('txForm').addEventListener('submit', e => {
      e.preventDefault();
      transactions.unshift({
        id: Date.now(),
        type: document.getElementById('txType').value,
        amount: Number(document.getElementById('txAmount').value),
        category: document.getElementById('txCategory').value,
        card: document.getElementById('txCard').value || 'Naqd',
        date: document.getElementById('txDate').value,
        note: document.getElementById('txNote').value || '-'
      });
      e.target.reset();
      document.getElementById('txDate').valueAsDate = new Date();
      saveAll();
    });

    function deleteTx(id) {
      transactions = transactions.filter(t => t.id !== id);
      saveAll();
    }

    // 2. Qarz qo'shish
    document.getElementById('debtForm').addEventListener('submit', e => {
      e.preventDefault();
      debts.unshift({
        id: Date.now(),
        type: document.getElementById('debtType').value,
        person: document.getElementById('debtPerson').value,
        amount: Number(document.getElementById('debtAmount').value),
        due: document.getElementById('debtDue').value,
        paid: false
      });
      e.target.reset();
      document.getElementById('debtDue').valueAsDate = new Date();
      saveAll();
    });

    function toggleDebt(id) {
      debts = debts.map(d => d.id === id ? { ...d, paid: !d.paid } : d);
      saveAll();
    }

    function deleteDebt(id) {
      debts = debts.filter(d => d.id !== id);
      saveAll();
    }

    // 3. Jamg'arma qo'shish
    document.getElementById('saveForm').addEventListener('submit', e => {
      e.preventDefault();
      savings.push({
        id: Date.now(),
        title: document.getElementById('saveTitle').value,
        target: Number(document.getElementById('saveTarget').value),
        current: Number(document.getElementById('saveCurrent').value)
      });
      e.target.reset();
      saveAll();
    });

    function addSavingMoney(id) {
      const add = Number(prompt("Qancha qo'shmoqchisiz (so'm)?"));
      if (add > 0) {
        savings = savings.map(s => s.id === id ? { ...s, current: s.current + add } : s);
        saveAll();
      }
    }

    function deleteSaving(id) {
      savings = savings.filter(s => s.id !== id);
      saveAll();
    }

    // Barcha ekran va grafiklarni yangilash
    function renderAll() {
      let income = 0, expense = 0;
      const catTotals = {};

      const txBody = document.getElementById('txList');
      txBody.innerHTML = '';
      transactions.forEach(t => {
        if (t.type === 'income') income += t.amount;
        else {
          expense += t.amount;
          catTotals[t.category] = (catTotals[t.category] || 0) + t.amount;
        }
        txBody.innerHTML += `
          <tr>
            <td>${t.date}</td>
            <td class="${t.type === 'income' ? 'pos' : 'neg'}">${t.type === 'income' ? 'Kirim' : 'Chiqim'}</td>
            <td>${t.category}</td>
            <td>${t.card}</td>
            <td>${t.note}</td>
            <td><strong>${fmt(t.amount)}</strong></td>
            <td class="no-print"><button class="btn-sm btn-danger" onclick="deleteTx(${t.id})">O'chirish</button></td>
          </tr>
        `;
      });

      let lent = 0, borrowed = 0;
      const debtBody = document.getElementById('debtList');
      debtBody.innerHTML = '';
      debts.forEach(d => {
        if (!d.paid) {
          if (d.type === 'lent') lent += d.amount;
          else borrowed += d.amount;
        }
        debtBody.innerHTML += `
          <tr style="opacity:${d.paid ? 0.5 : 1}">
            <td class="${d.type === 'lent' ? 'warn' : 'neg'}">${d.type === 'lent' ? 'Berilgan qarz' : 'Olingan qarz'}</td>
            <td>${d.person}</td>
            <td><strong>${fmt(d.amount)}</strong></td>
            <td>${d.due}</td>
            <td>${d.paid ? 'Yopilgan' : 'Ochiq'}</td>
            <td class="no-print">
              <button class="btn-sm btn-done" onclick="toggleDebt(${d.id})">${d.paid ? 'Qayta ochish' : 'Yopildi'}</button>
              <button class="btn-sm btn-danger" onclick="deleteDebt(${d.id})">X</button>
            </td>
          </tr>
        `;
      });

      let totalSaved = 0;
      const saveDiv = document.getElementById('saveList');
      saveDiv.innerHTML = '';
      savings.forEach(s => {
        totalSaved += s.current;
        const pct = Math.min(100, Math.round((s.current / s.target) * 100));
        saveDiv.innerHTML += `
          <div class="card">
            <div style="display:flex; justify-content:space-between; align-items:center;">
              <strong>${s.title}</strong>
              <span>${pct}%</span>
            </div>
            <div class="progress-bg"><div class="progress-fill" style="width:${pct}%"></div></div>
            <div class="card-label">${fmt(s.current)} / ${fmt(s.target)}</div>
            <div class="no-print" style="display:flex; gap:8px; margin-top:10px;">
              <button class="btn-sm btn-done" onclick="addSavingMoney(${s.id})">+ Pul qo'shish</button>
              <button class="btn-sm btn-danger" onclick="deleteSaving(${s.id})">O'chirish</button>
            </div>
          </div>
        `;
      });

      document.getElementById('totalBalance').textContent = fmt(income - expense);
      document.getElementById('totalIncome').textContent = fmt(income);
      document.getElementById('totalExpense').textContent = fmt(expense);
      document.getElementById('totalLent').textContent = fmt(lent);
      document.getElementById('totalBorrowed').textContent = fmt(borrowed);
      document.getElementById('totalSaved').textContent = fmt(totalSaved);

      // Diagrammani chizish
      const ctx = document.getElementById('expenseChart').getContext('2d');
      if (chartInstance) chartInstance.destroy();
      chartInstance = new Chart(ctx, {
        type: 'doughnut',
        data: {
          labels: Object.keys(catTotals),
          datasets: [{
            data: Object.values(catTotals),
            backgroundColor: ['#ef4444', '#f59e0b', '#3b82f6', '#10b981', '#8b5cf6', '#ec4899', '#64748b']
          }]
        },
        options: {
          plugins: { legend: { labels: { color: '#f8fafc' } } }
        }
      });
    }

    // Excel (CSV) yuklab olish
    function exportExcel() {
      let csv = "\uFEFFBo'lim;Sana/Muddat;Turi;Kategoriya/Shaxs;Karta/Status;Izoh;Summa (UZS)\n";
      transactions.forEach(t => {
        csv += `Kirim-Chiqim;${t.date};${t.type === 'income' ? 'Kirim' : 'Chiqim'};${t.category};${t.card};${t.note};${t.amount}\n`;
      });
      debts.forEach(d => {
        csv += `Qarz;${d.due};${d.type === 'lent' ? 'Berilgan qarz' : 'Olingan qarz'};${d.person};${d.paid ? 'Yopilgan' : 'Ochiq'};-;${d.amount}\n`;
      });
      savings.forEach(s => {
        csv += `Jamg'arma;-;Maqsad;${s.title};Maqsad: ${s.target};-;${s.current}\n`;
      });

      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = 'shaxsiy_moliya_hisobot.csv';
      link.click();
    }

    renderAll();
  </script>
</body>
</html>

