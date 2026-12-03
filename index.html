<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="مصروفاتك">
<title>مصروفاتك</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    background: #f2f2f7;
    color: #1c1c1e;
    padding-bottom: 80px;
  }
  header {
    background: linear-gradient(135deg, #1a73e8, #0d47a1);
    color: white;
    padding: 20px 16px 16px;
    text-align: center;
    font-size: 22px;
    font-weight: bold;
    position: sticky;
    top: 0;
    z-index: 100;
  }
  .tabs {
    display: flex;
    background: white;
    border-top: 1px solid #e0e0e0;
    position: fixed;
    bottom: 0;
    width: 100%;
    z-index: 100;
  }
  .tab {
    flex: 1;
    padding: 10px 0;
    text-align: center;
    font-size: 11px;
    color: #8e8e93;
    cursor: pointer;
    border: none;
    background: none;
  }
  .tab.active { color: #1a73e8; }
  .tab span { display: block; font-size: 22px; }
  .page { display: none; padding: 16px; }
  .page.active { display: block; }
  .card {
    background: white;
    border-radius: 16px;
    padding: 16px;
    margin-bottom: 12px;
    box-shadow: 0 1px 4px rgba(0,0,0,0.08);
  }
  .card-title {
    font-size: 13px;
    color: #8e8e93;
    margin-bottom: 6px;
  }
  .card-value {
    font-size: 32px;
    font-weight: bold;
  }
  .green { color: #34c759; }
  .red { color: #ff3b30; }
  .blue { color: #1a73e8; }
  .orange { color: #ff9500; }
  .purple { color: #af52de; }
  .row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    border-bottom: 1px solid #f2f2f7;
  }
  .row:last-child { border-bottom: none; }
  input[type=number], input[type=text] {
    width: 100%;
    padding: 12px;
    border: 1px solid #e0e0e0;
    border-radius: 10px;
    font-size: 16px;
    margin-bottom: 10px;
    text-align: right;
    font-family: inherit;
  }
  button.btn {
    width: 100%;
    padding: 14px;
    border: none;
    border-radius: 12px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    margin-bottom: 8px;
    font-family: inherit;
  }
  .btn-blue { background: #1a73e8; color: white; }
  .btn-green { background: #34c759; color: white; }
  .btn-red { background: #ff3b30; color: white; }
  .btn-orange { background: #ff9500; color: white; }
  .mini-cards {
    display: flex;
    gap: 10px;
    margin-bottom: 12px;
  }
  .mini-card {
    flex: 1;
    background: white;
    border-radius: 14px;
    padding: 14px;
    text-align: center;
    box-shadow: 0 1px 4px rgba(0,0,0,0.08);
  }
  .mini-card .icon { font-size: 24px; margin-bottom: 4px; }
  .mini-card .label { font-size: 11px; color: #8e8e93; margin-bottom: 4px; }
  .mini-card .val { font-size: 18px; font-weight: bold; }
  progress {
    width: 100%;
    height: 10px;
    border-radius: 5px;
    margin: 8px 0;
  }
  progress::-webkit-progress-bar { background: #e0e0e0; border-radius: 5px; }
  progress::-webkit-progress-value { background: #34c759; border-radius: 5px; }
  .section-title {
    font-size: 13px;
    font-weight: bold;
    color: #8e8e93;
    text-transform: uppercase;
    margin: 16px 0 8px;
    padding-right: 4px;
  }
  .obligation-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    border-bottom: 1px solid #f2f2f7;
  }
  .delete-btn {
    background: #ff3b30;
    color: white;
    border: none;
    border-radius: 8px;
    padding: 4px 10px;
    font-size: 12px;
    cursor: pointer;
  }
  .alert {
    background: #fff3cd;
    border: 1px solid #ffc107;
    border-radius: 10px;
    padding: 10px;
    margin-bottom: 10px;
    font-size: 13px;
    color: #856404;
  }
  .success {
    background: #d4edda;
    border: 1px solid #34c759;
    border-radius: 10px;
    padding: 10px;
    margin-bottom: 10px;
    font-size: 13px;
    color: #155724;
  }
  select {
    width: 100%;
    padding: 12px;
    border: 1px solid #e0e0e0;
    border-radius: 10px;
    font-size: 16px;
    margin-bottom: 10px;
    font-family: inherit;
    background: white;
  }
</style>
</head>
<body>

<header>💰 مصروفاتك</header>

<!-- HOME -->
<div class="page active" id="page-home">
  <div class="card">
    <div class="card-title">💼 صافي الراتب</div>
    <div class="card-value blue" id="net-salary">0 ج</div>
  </div>

  <div class="mini-cards">
    <div class="mini-card">
      <div class="icon">☀️</div>
      <div class="label">يوم عادي</div>
      <div class="val blue" id="weekday-budget">0 ج</div>
    </div>
    <div class="mini-card">
      <div class="icon">🌟</div>
      <div class="label">خميس / جمعة</div>
      <div class="val orange" id="weekend-budget">0 ج</div>
    </div>
  </div>

  <div class="card">
    <div class="card-title" id="today-label">📅 ميزانية النهارده</div>
    <div class="card-value green" id="today-budget">0 ج</div>
  </div>

  <div class="card">
    <div class="card-title">💸 صرفت النهارده</div>
    <div class="card-value orange" id="today-spent">0 ج</div>
    <div class="card-title" style="margin-top:8px">التقدم</div>
    <progress id="today-progress" value="0" max="100"></progress>
  </div>

  <div class="card">
    <div class="card-title">🏦 المتبقي لآخر الشهر</div>
    <div class="card-value green" id="remaining">0 ج</div>
    <div class="card-title" id="remaining-days-label" style="margin-top:4px"></div>
  </div>

  <div class="card">
    <div class="card-title">📊 تقدر تصرف يومياً من دلوقتي</div>
    <div class="card-value purple" id="daily-from-now">0 ج</div>
  </div>
</div>

<!-- SETUP -->
<div class="page" id="page-setup">
  <div class="section-title">الراتب الشهري</div>
  <div class="card">
    <input type="number" id="salary-input" placeholder="أدخل راتبك بالجنيه">
    <button class="btn btn-blue" onclick="saveSalary()">💾 حفظ الراتب</button>
  </div>

  <div class="section-title">إضافة التزام</div>
  <div class="card">
    <select id="obligation-type">
      <option value="installment">قسط</option>
      <option value="society">جمعية</option>
    </select>
    <input type="text" id="obligation-name" placeholder="الاسم (مثال: قسط سيارة)">
    <input type="number" id="obligation-amount" placeholder="المبلغ بالجنيه">
    <button class="btn btn-green" onclick="addObligation()">➕ إضافة</button>
  </div>

  <div class="section-title">الأقساط</div>
  <div class="card" id="installments-list">
    <div style="color:#8e8e93;font-size:14px">مفيش أقساط مضافة</div>
  </div>

  <div class="section-title">الجمعيات</div>
  <div class="card" id="societies-list">
    <div style="color:#8e8e93;font-size:14px">مفيش جمعيات مضافة</div>
  </div>

  <div class="section-title">ملخص الالتزامات</div>
  <div class="card">
    <div class="row"><span>إجمالي الأقساط</span><span class="red" id="total-installments">0 ج</span></div>
    <div class="row"><span>إجمالي الجمعيات</span><span class="orange" id="total-societies">0 ج</span></div>
    <div class="row"><span style="font-weight:bold">الصافي</span><span class="green" style="font-weight:bold" id="summary-net">0 ج</span></div>
  </div>
</div>

<!-- DAILY -->
<div class="page" id="page-daily">
  <div class="card">
    <div style="display:flex;justify-content:space-between;margin-bottom:12px">
      <div style="text-align:center">
        <div class="card-title">ميزانيتك</div>
        <div class="card-value green" id="daily-budget-display">0 ج</div>
      </div>
      <div style="text-align:center">
        <div class="card-title">صرفت</div>
        <div class="card-value orange" id="daily-spent-display">0 ج</div>
      </div>
    </div>
    <progress id="daily-progress" value="0" max="100"></progress>
    <div id="daily-status" style="text-align:center;font-size:13px;color:#8e8e93"></div>
  </div>

  <div class="card">
    <div class="card-title">أضف مصروف</div>
    <input type="number" id="spend-amount" placeholder="كم صرفت؟ (بالجنيه)">
    <button class="btn btn-orange" onclick="addSpending()">💸 تسجيل المصروف</button>
    <div id="spend-msg"></div>
  </div>

  <div class="card">
    <div class="card-title">المتبقي لآخر الشهر</div>
    <div class="card-value" id="daily-remaining" style="font-size:28px">0 ج</div>
    <div class="card-title" id="daily-remaining-label" style="margin-top:4px"></div>
  </div>
</div>

<!-- REPORT -->
<div class="page" id="page-report">
  <div class="section-title">ملخص الشهر</div>
  <div class="card">
    <div class="row"><span>الراتب</span><span class="blue" id="r-salary">0 ج</span></div>
    <div class="row"><span>إجمالي الالتزامات</span><span class="red" id="r-obligations">0 ج</span></div>
    <div class="row"><span>الصافي</span><span class="green" id="r-net">0 ج</span></div>
    <div class="row"><span>إجمالي المصروف</span><span class="orange" id="r-spent">0 ج</span></div>
    <div class="row"><span style="font-weight:bold">المتبقي</span><span style="font-weight:bold" id="r-remaining">0 ج</span></div>
  </div>

  <div class="section-title">المصروف اليومي</div>
  <div class="card" id="daily-report-list">
    <div style="color:#8e8e93;font-size:14px">مفيش مصروف مسجّل لسه</div>
  </div>

  <div style="margin-top:8px">
    <button class="btn btn-red" onclick="resetMonth()">🔄 إعادة ضبط الشهر</button>
  </div>
</div>

<!-- TABS -->
<div class="tabs">
  <button class="tab active" onclick="showPage('home',this)"><span>🏠</span>الرئيسية</button>
  <button class="tab" onclick="showPage('setup',this)"><span>⚙️</span>الإعداد</button>
  <button class="tab" onclick="showPage('daily',this)"><span>➕</span>يومي</button>
  <button class="tab" onclick="showPage('report',this)"><span>📊</span>التقرير</button>
</div>

<script>
// ===== DATA =====
let data = {
  salary: 0,
  installments: [],
  societies: [],
  dailySpending: {}
};

function loadData() {
  const saved = localStorage.getItem('masroufatak');
  if (saved) data = JSON.parse(saved);
}

function saveData() {
  localStorage.setItem('masroufatak', JSON.stringify(data));
}

// ===== NAVIGATION =====
function showPage(name, tab) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('page-' + name).classList.add('active');
  tab.classList.add('active');
  updateAll();
}

// ===== CALCULATIONS =====
function getTodayKey() {
  const d = new Date();
  return d.getFullYear() + '-' + (d.getMonth()+1) + '-' + d.getDate();
}

function isWeekend(date) {
  const day = date.getDay(); // 4=Thursday, 5=Friday
  return day === 4 || day === 5;
}

function calculate() {
  const totalObl = data.installments.reduce((s,i) => s+i.amount, 0)
                 + data.societies.reduce((s,i) => s+i.amount, 0);
  const net = data.salary - totalObl;

  const now = new Date();
  const year = now.getFullYear();
  const month = now.getMonth();

  let weekdayCount = 0, weekendCount = 0;
  for (let d = 1; d <= 30; d++) {
    const date = new Date(year, month, d);
    if (isWeekend(date)) weekendCount++;
    else weekdayCount++;
  }

  const divisor = weekdayCount + 2 * weekendCount;
  const weekdayBudget = divisor > 0 ? net / divisor : 0;
  const weekendBudget = weekdayBudget * 2;
  const todayBudget = isWeekend(now) ? weekendBudget : weekdayBudget;

  const totalSpent = Object.values(data.dailySpending).reduce((s,v) => s+v, 0);
  const remaining = net - totalSpent;

  const todayNum = now.getDate();
  const remainingDays = Math.max(0, 30 - todayNum);
  const dailyFromNow = remainingDays > 0 ? remaining / remainingDays : 0;

  const todaySpent = data.dailySpending[getTodayKey()] || 0;

  return {
    net, weekdayBudget, weekendBudget, todayBudget,
    totalSpent, remaining, remainingDays, dailyFromNow,
    todaySpent, totalObl
  };
}

function fmt(n) {
  return Math.round(n).toLocaleString('ar') + ' ج';
}

function updateAll() {
  const c = calculate();

  // HOME
  document.getElementById('net-salary').textContent = fmt(c.net);
  document.getElementById('weekday-budget').textContent = fmt(c.weekdayBudget);
  document.getElementById('weekend-budget').textContent = fmt(c.weekendBudget);
  document.getElementById('today-budget').textContent = fmt(c.todayBudget);
  document.getElementById('today-label').textContent = isWeekend(new Date()) 
    ? '📅 ميزانية النهارده (ويك اند 🎉)' 
    : '📅 ميزانية النهارده';
  document.getElementById('today-spent').textContent = fmt(c.todaySpent);
  
  const prog = c.todayBudget > 0 ? Math.min((c.todaySpent / c.todayBudget) * 100, 100) : 0;
  document.getElementById('today-progress').value = prog;

  document.getElementById('remaining').textContent = fmt(c.remaining);
  document.getElementById('remaining').className = 'card-value ' + (c.remaining >= 0 ? 'green' : 'red');
  document.getElementById('remaining-days-label').textContent = 'متبقي ' + c.remainingDays + ' يوم';
  document.getElementById('daily-from-now').textContent = fmt(c.dailyFromNow);

  // SETUP
  document.getElementById('salary-input').placeholder = data.salary > 0 ? fmt(data.salary) : 'أدخل راتبك بالجنيه';
  updateLists();
  document.getElementById('total-installments').textContent = fmt(data.installments.reduce((s,i)=>s+i.amount,0));
  document.getElementById('total-societies').textContent = fmt(data.societies.reduce((s,i)=>s+i.amount,0));
  document.getElementById('summary-net').textContent = fmt(c.net);

  // DAILY
  document.getElementById('daily-budget-display').textContent = fmt(c.todayBudget);
  document.getElementById('daily-spent-display').textContent = fmt(c.todaySpent);
  document.getElementById('daily-progress').value = prog;
  const leftToday = c.todayBudget - c.todaySpent;
  document.getElementById('daily-status').textContent = leftToday >= 0 
    ? 'متبقي ' + fmt(leftToday) + ' من ميزانية اليوم' 
    : '⚠️ تجاوزت ميزانية اليوم بـ ' + fmt(Math.abs(leftToday));
  document.getElementById('daily-remaining').textContent = fmt(c.remaining);
  document.getElementById('daily-remaining').className = 'card-value ' + (c.remaining >= 0 ? 'green' : 'red');
  document.getElementById('daily-remaining-label').textContent = 
    'متبقي ' + c.remainingDays + ' يوم | تقدر تصرف ' + fmt(c.dailyFromNow) + '/يوم';

  // REPORT
  document.getElementById('r-salary').textContent = fmt(data.salary);
  document.getElementById('r-obligations').textContent = fmt(c.totalObl);
  document.getElementById('r-net').textContent = fmt(c.net);
  document.getElementById('r-spent').textContent = fmt(c.totalSpent);
  document.getElementById('r-remaining').textContent = fmt(c.remaining);
  document.getElementById('r-remaining').className = c.remaining >= 0 ? 'green' : 'red';
  updateDailyReport();
}

function updateLists() {
  const iList = document.getElementById('installments-list');
  const sList = document.getElementById('societies-list');

  if (data.installments.length === 0) {
    iList.innerHTML = '<div style="color:#8e8e93;font-size:14px">مفيش أقساط مضافة</div>';
  } else {
    iList.innerHTML = data.installments.map((item, i) => `
      <div class="obligation-item">
        <span>${item.name}</span>
        <div>
          <span class="red" style="margin-left:10px">${fmt(item.amount)}</span>
          <button class="delete-btn" onclick="deleteObligation('installment',${i})">حذف</button>
        </div>
      </div>
    `).join('');
  }

  if (data.societies.length === 0) {
    sList.innerHTML = '<div style="color:#8e8e93;font-size:14px">مفيش جمعيات مضافة</div>';
  } else {
    sList.innerHTML = data.societies.map((item, i) => `
      <div class="obligation-item">
        <span>${item.name}</span>
        <div>
          <span class="orange" style="margin-left:10px">${fmt(item.amount)}</span>
          <button class="delete-btn" onclick="deleteObligation('society',${i})">حذف</button>
        </div>
      </div>
    `).join('');
  }
}

function updateDailyReport() {
  const list = document.getElementById('daily-report-list');
  const entries = Object.entries(data.dailySpending).sort((a,b) => b[0].localeCompare(a[0]));
  if (entries.length === 0) {
    list.innerHTML = '<div style="color:#8e8e93;font-size:14px">مفيش مصروف مسجّل لسه</div>';
  } else {
    list.innerHTML = entries.map(([key, val]) => {
      const parts = key.split('-');
      const dateStr = parts[2] + '/' + parts[1] + '/' + parts[0];
      return `<div class="row"><span>${dateStr}</span><span class="orange">${fmt(val)}</span></div>`;
    }).join('');
  }
}

// ===== ACTIONS =====
function saveSalary() {
  const val = parseFloat(document.getElementById('salary-input').value);
  if (!val || val <= 0) return alert('أدخل راتب صحيح!');
  data.salary = val;
  saveData();
  updateAll();
  document.getElementById('salary-input').value = '';
  alert('✅ تم حفظ الراتب!');
}

function addObligation() {
  const type = document.getElementById('obligation-type').value;
  const name = document.getElementById('obligation-name').value.trim();
  const amount = parseFloat(document.getElementById('obligation-amount').value);
  if (!name || !amount || amount <= 0) return alert('أدخل الاسم والمبلغ صح!');
  
  const item = { name, amount };
  if (type === 'installment') data.installments.push(item);
  else data.societies.push(item);
  
  saveData();
  updateAll();
  document.getElementById('obligation-name').value = '';
  document.getElementById('obligation-amount').value = '';
}

function deleteObligation(type, index) {
  if (!confirm('تأكيد الحذف؟')) return;
  if (type === 'installment') data.installments.splice(index, 1);
  else data.societies.splice(index, 1);
  saveData();
  updateAll();
}

function addSpending() {
  const amount = parseFloat(document.getElementById('spend-amount').value);
  if (!amount || amount <= 0) return alert('أدخل مبلغ صحيح!');
  
  const key = getTodayKey();
  data.dailySpending[key] = (data.dailySpending[key] || 0) + amount;
  saveData();
  updateAll();
  document.getElementById('spend-amount').value = '';
  
  const msg = document.getElementById('spend-msg');
  msg.className = 'success';
  msg.textContent = '✅ تم إضافة ' + fmt(amount) + ' لمصروف النهارده';
  setTimeout(() => msg.textContent = '', 3000);
}

function resetMonth() {
  if (!confirm('هتمسح كل مصروفات الشهر، متأكد؟')) return;
  data.dailySpending = {};
  saveData();
  updateAll();
}

// ===== NOTIFICATIONS =====
function setupNotifications() {
  if (!('Notification' in window)) return;
  Notification.requestPermission().then(perm => {
    if (perm === 'granted') scheduleNotifications();
  });
}

function scheduleNotifications() {
  // بيتذكر الوقت ويبعت عند الفتح لو الوقت مناسب
  const now = new Date();
  const hour = now.getHours();
  const c = calculate();

  if (hour === 9) {
    new Notification('🌅 صباح الخير! - مصروفاتك', {
      body: `ميزانيتك النهارده: ${fmt(c.todayBudget)} كحد أقصى 💰`,
      icon: 'icon.png'
    });
  }
  if (hour === 0 || hour === 23) {
    new Notification('🌙 مراجعة اليوم - مصروفاتك', {
      body: `صرفت النهارده: ${fmt(c.todaySpent)} - لا تنسى تسجّل مصروفك! 📝`,
      icon: 'icon.png'
    });
  }
}

// ===== INIT =====
loadData();
updateAll();
setupNotifications();
</script>
</body>
</html>
