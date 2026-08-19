<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f172a" />
  <title>Life & Wealth Tracker</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { background-color: #0f172a; color: #f8fafc; font-family: system-ui, -apple-system, sans-serif; }
    .card { background-color: #1e293b; border: 1px solid #334155; }
    .tab-active { border-bottom: 2px solid #38bdf8; color: #38bdf8; }
    input, select { background-color: #0f172a; border: 1px solid #334155; color: #f8fafc; }
    input:focus, select:focus { outline: none; border-color: #38bdf8; }
  </style>
</head>
<body class="pb-24">

  <!-- Header & Motivational Alert -->
  <header class="p-4 bg-slate-900 border-b border-slate-800 sticky top-0 z-30 flex justify-between items-center">
    <div>
      <h1 class="text-lg font-bold text-sky-400">Tracker</h1>
      <p id="currentDate" class="text-xs text-slate-400"></p>
    </div>
    <button onclick="exportCSV()" class="text-xs bg-slate-800 hover:bg-slate-700 text-sky-300 px-3 py-1.5 rounded-lg border border-slate-700">Export CSV</button>
  </header>

  <!-- Motivational Banner -->
  <div id="motivationBanner" class="hidden mx-4 mt-3 p-3 bg-emerald-950 border border-emerald-500/40 rounded-xl text-emerald-300 text-xs flex items-center justify-between">
    <span>🔥 All daily routine goals completed! You're crushing it!</span>
    <button onclick="this.parentElement.style.display='none'" class="text-emerald-400 font-bold ml-2">✕</button>
  </div>

  <!-- Navigation Tabs -->
  <nav class="flex border-b border-slate-800 bg-slate-900/80 sticky top-14 z-20 text-sm">
    <button onclick="switchTab('dashboard')" id="tab-dashboard" class="flex-1 py-3 text-center tab-active font-medium">Dashboard</button>
    <button onclick="switchTab('routine')" id="tab-routine" class="flex-1 py-3 text-center text-slate-400 font-medium">Routine</button>
    <button onclick="switchTab('finance')" id="tab-finance" class="flex-1 py-3 text-center text-slate-400 font-medium">Finance</button>
    <button onclick="switchTab('debt')" id="tab-debt" class="flex-1 py-3 text-center text-slate-400 font-medium">Loans</button>
  </nav>

  <!-- MAIN CONTENT CONTAINER -->
  <main class="p-4 space-y-4 max-w-md mx-auto">

    <!-- 1. DASHBOARD VIEW -->
    <section id="view-dashboard" class="space-y-4">
      <div class="grid grid-cols-2 gap-3">
        <div class="card p-3 rounded-xl">
          <p class="text-xs text-slate-400">Routine Progress</p>
          <p id="dashRoutinePct" class="text-xl font-bold text-emerald-400 mt-1">0%</p>
          <div class="w-full bg-slate-800 h-1.5 rounded-full mt-2 overflow-hidden">
            <div id="dashRoutineBar" class="bg-emerald-400 h-full w-0"></div>
          </div>
        </div>

        <div class="card p-3 rounded-xl">
          <p class="text-xs text-slate-400">Streak</p>
          <p id="dashStreak" class="text-xl font-bold text-amber-400 mt-1">0 Days</p>
          <p class="text-[10px] text-slate-500 mt-2">Target: Wake up 6:00 AM</p>
        </div>

        <div class="card p-3 rounded-xl">
          <p class="text-xs text-slate-400">Today's Expenses</p>
          <p id="dashTodaySpent" class="text-xl font-bold text-rose-400 mt-1">₹0</p>
          <p class="text-[10px] text-slate-500 mt-2" id="dashTotalMonthExp">Month: ₹0</p>
        </div>

        <div class="card p-3 rounded-xl">
          <p class="text-xs text-slate-400">Monthly Savings</p>
          <p id="dashMonthSaved" class="text-xl font-bold text-sky-400 mt-1">₹0</p>
          <p class="text-[10px] text-slate-500 mt-2" id="dashSavingsRate">Rate: 0%</p>
        </div>
      </div>

      <!-- Quick Financial Ratio -->
      <div class="card p-4 rounded-xl space-y-2">
        <div class="flex justify-between text-xs">
          <span class="text-slate-400">Remaining Salary Balance</span>
          <span id="dashRemainingBal" class="font-bold text-emerald-400">₹0</span>
        </div>
        <div class="flex justify-between text-xs">
          <span class="text-slate-400">Debt Freedom Goal</span>
          <span id="dashDebtPct" class="font-bold text-sky-400">0%</span>
        </div>
      </div>

      <!-- Weekly Expenses Chart -->
      <div class="card p-4 rounded-xl">
        <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider mb-2">Weekly Expense Trend</h3>
        <canvas id="weeklyExpenseChart" height="180"></canvas>
      </div>
    </section>

    <!-- 2. ROUTINE VIEW -->
    <section id="view-routine" class="hidden space-y-4">
      <div class="card p-4 rounded-xl">
        <div class="flex justify-between items-center mb-3">
          <h2 class="text-sm font-semibold text-slate-200">Today's Habit Checklist</h2>
          <span id="routineCount" class="text-xs text-sky-400 font-bold">0/9 Done</span>
        </div>
        <div id="habitList" class="space-y-2.5">
          <!-- Dynamically populated -->
        </div>
      </div>
    </section>

    <!-- 3. FINANCE VIEW -->
    <section id="view-finance" class="hidden space-y-4">
      <!-- Income & Target Settings -->
      <div class="card p-4 rounded-xl space-y-3">
        <h2 class="text-sm font-semibold text-slate-200">Monthly Budget Configuration</h2>
        <div class="grid grid-cols-2 gap-2">
          <div>
            <label class="text-[10px] text-slate-400 block mb-1">Monthly Salary (₹)</label>
            <input type="number" id="cfgIncome" class="w-full p-2 text-xs rounded-lg" placeholder="e.g. 50000" onchange="saveFinanceConfig()" />
          </div>
          <div>
            <label class="text-[10px] text-slate-400 block mb-1">Monthly Savings Goal (₹)</label>
            <input type="number" id="cfgSavingsGoal" class="w-full p-2 text-xs rounded-lg" placeholder="e.g. 15000" onchange="saveFinanceConfig()" />
          </div>
        </div>
      </div>

      <!-- Add Expense Form -->
      <div class="card p-4 rounded-xl space-y-3">
        <h2 class="text-sm font-semibold text-slate-200">Log Daily Expense</h2>
        <div class="space-y-2">
          <input type="text" id="expDesc" placeholder="Description (e.g., Grocery, Bus fare)" class="w-full p-2 text-xs rounded-lg" />
          <div class="grid grid-cols-2 gap-2">
            <input type="number" id="expAmount" placeholder="Amount (₹)" class="w-full p-2 text-xs rounded-lg" />
            <select id="expCategory" class="w-full p-2 text-xs rounded-lg">
              <option value="Food">Food</option>
              <option value="Travel">Travel</option>
              <option value="Shopping">Shopping</option>
              <option value="Bills">Bills</option>
              <option value="Entertainment">Entertainment</option>
              <option value="Other">Other</option>
            </select>
          </div>
          <button onclick="addExpense()" class="w-full py-2 bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold text-xs rounded-lg mt-2">Add Expense</button>
        </div>
      </div>

      <!-- Expense Category Breakdown Chart -->
      <div class="card p-4 rounded-xl">
        <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider mb-2">Category Breakdown</h3>
        <canvas id="categoryExpenseChart" height="180"></canvas>
      </div>

      <!-- Expense History -->
      <div class="card p-4 rounded-xl">
        <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider mb-3">Recent Transactions</h3>
        <div id="expenseList" class="space-y-2 max-h-60 overflow-y-auto pr-1">
          <!-- Dynamically populated -->
        </div>
      </div>
    </section>

    <!-- 4. LOANS & PROJECTIONS VIEW -->
    <section id="view-debt" class="hidden space-y-4">
      <div class="card p-4 rounded-xl space-y-3">
        <h2 class="text-sm font-semibold text-slate-200">Loan & Debt Tracker</h2>
        <div class="grid grid-cols-2 gap-2">
          <div>
            <label class="text-[10px] text-slate-400 block mb-1">Total Loan Principal (₹)</label>
            <input type="number" id="loanTotal" class="w-full p-2 text-xs rounded-lg" placeholder="e.g. 200000" onchange="saveDebtData()" />
          </div>
          <div>
            <label class="text-[10px] text-slate-400 block mb-1">Amount Repaid So Far (₹)</label>
            <input type="number" id="loanRepaid" class="w-full p-2 text-xs rounded-lg" placeholder="e.g. 50000" onchange="saveDebtData()" />
          </div>
        </div>
        <div class="w-full bg-slate-800 h-2 rounded-full mt-2 overflow-hidden">
          <div id="debtProgressBar" class="bg-sky-400 h-full w-0"></div>
        </div>
        <p id="debtRemainingText" class="text-xs text-slate-400 text-right mt-1">Remaining: ₹0</p>
      </div>

      <!-- Savings Forecast -->
      <div class="card p-4 rounded-xl space-y-3">
        <h2 class="text-sm font-semibold text-slate-200">12-Month Savings Projection</h2>
        <p class="text-[11px] text-slate-400">Based on your current monthly savings capacity:</p>
        <div class="grid grid-cols-3 gap-2 text-center pt-2">
          <div class="bg-slate-900/60 p-2 rounded-lg border border-slate-800">
            <p class="text-[10px] text-slate-500">3 Months</p>
            <p id="proj3m" class="text-xs font-bold text-sky-400 mt-1">₹0</p>
          </div>
          <div class="bg-slate-900/60 p-2 rounded-lg border border-slate-800">
            <p class="text-[10px] text-slate-500">6 Months</p>
            <p id="proj6m" class="text-xs font-bold text-sky-400 mt-1">₹0</p>
          </div>
          <div class="bg-slate-900/60 p-2 rounded-lg border border-slate-800">
            <p class="text-[10px] text-slate-500">1 Year</p>
            <p id="proj12m" class="text-xs font-bold text-emerald-400 mt-1">₹0</p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <script>
    // --- STATE MANAGEMENT ---
    const DEFAULT_HABITS = [
      { id: 'wake', name: 'Wake-up at 6:00 AM', done: false },
      { id: 'gym', name: 'Workout / Gym (1 hr)', done: false },
      { id: 'water', name: 'Water Intake (3-4L target)', done: false },
      { id: 'meals', name: 'Track Healthy Meals', done: false },
      { id: 'work', name: 'Work / Study Tasks', done: false },
      { id: 'reading', name: 'Reading / Learning Session', done: false },
      { id: 'screen', name: 'Screen / Social Media Limit (<1.5h)', done: false },
      { id: 'walk', name: 'Evening Walk / Activity', done: false },
      { id: 'sleep', name: 'Sleep Target (7-8 hours)', done: false }
    ];

    let state = {
      lastDate: new Date().toISOString().split('T')[0],
      streak: 0,
      habits: JSON.parse(JSON.stringify(DEFAULT_HABITS)),
      income: 0,
      savingsGoal: 0,
      expenses: [],
      loanTotal: 0,
      loanRepaid: 0
    };

    let weeklyChartInstance = null;
    let categoryChartInstance = null;

    // --- INITIALIZATION & AUTO-RESET ---
    function init() {
      const saved = localStorage.getItem('life_wealth_state');
      if (saved) {
        state = JSON.parse(saved);
      }

      const today = new Date().toISOString().split('T')[0];
      if (state.lastDate !== today) {
        // Evaluate yesterday's streak
        const allCompleted = state.habits.every(h => h.done);
        if (allCompleted) {
          state.streak = (state.streak || 0) + 1;
        } else {
          state.streak = 0;
        }
        // Daily reset at midnight
        state.habits = JSON.parse(JSON.stringify(DEFAULT_HABITS));
        state.lastDate = today;
        saveState();
      }

      document.getElementById('currentDate').innerText = new Date().toLocaleDateString('en-US', {
        weekday: 'short', month: 'short', day: 'numeric', year: 'numeric'
      });

      // Populate Inputs
      document.getElementById('cfgIncome').value = state.income || '';
      document.getElementById('cfgSavingsGoal').value = state.savingsGoal || '';
      document.getElementById('loanTotal').value = state.loanTotal || '';
      document.getElementById('loanRepaid').value = state.loanRepaid || '';

      renderHabits();
      renderExpenses();
      updateCalculations();
      initCharts();
    }

    function saveState() {
      localStorage.setItem('life_wealth_state', JSON.stringify(state));
    }

    // --- TAB SWITCHING ---
    function switchTab(tabId) {
      ['dashboard', 'routine', 'finance', 'debt'].forEach(t => {
        document.getElementById(`view-${t}`).classList.add('hidden');
        document.getElementById(`tab-${t}`).classList.remove('tab-active');
        document.getElementById(`tab-${t}`).classList.add('text-slate-400');
      });
      document.getElementById(`view-${tabId}`).classList.remove('hidden');
      document.getElementById(`tab-${tabId}`).classList.add('tab-active');
      document.getElementById(`tab-${tabId}`).classList.remove('text-slate-400');
      
      if (tabId === 'dashboard' || tabId === 'finance') {
        updateCharts();
      }
    }

    // --- ROUTINE LOGIC ---
    function renderHabits() {
      const container = document.getElementById('habitList');
      container.innerHTML = '';
      let doneCount = 0;

      state.habits.forEach((habit, idx) => {
        if (habit.done) doneCount++;
        const div = document.createElement('div');
        div.className = `flex items-center justify-between p-3 rounded-lg border transition ${
          habit.done ? 'bg-emerald-950/30 border-emerald-800/40 text-emerald-300' : 'bg-slate-900/50 border-slate-800 text-slate-300'
        }`;
        div.innerHTML = `
          <span class="text-xs font-medium">${habit.name}</span>
          <button onclick="toggleHabit(${idx})" class="w-6 h-6 rounded flex items-center justify-center border ${
            habit.done ? 'bg-emerald-500 border-emerald-400 text-slate-950 font-bold' : 'border-slate-600 bg-slate-800'
          }">
            ${habit.done ? '✓' : ''}
          </button>
        `;
        container.appendChild(div);
      });

      document.getElementById('routineCount').innerText = `${doneCount}/${state.habits.length} Done`;
      const pct = Math.round((doneCount / state.habits.length) * 100);
      document.getElementById('dashRoutinePct').innerText = `${pct}%`;
      document.getElementById('dashRoutineBar').style.width = `${pct}%`;

      const banner = document.getElementById('motivationBanner');
      if (doneCount === state.habits.length && state.habits.length > 0) {
        banner.classList.remove('hidden');
      } else {
        banner.classList.add('hidden');
      }
    }

    function toggleHabit(idx) {
      state.habits[idx].done = !state.habits[idx].done;
      saveState();
      renderHabits();
    }

    // --- FINANCE LOGIC ---
    function saveFinanceConfig() {
      state.income = parseFloat(document.getElementById('cfgIncome').value) || 0;
      state.savingsGoal = parseFloat(document.getElementById('cfgSavingsGoal').value) || 0;
      saveState();
      updateCalculations();
      updateCharts();
    }

    function saveDebtData() {
      state.loanTotal = parseFloat(document.getElementById('loanTotal').value) || 0;
      state.loanRepaid = parseFloat(document.getElementById('loanRepaid').value) || 0;
      saveState();
      updateCalculations();
    }

    function addExpense() {
      const desc = document.getElementById('expDesc').value.trim();
      const amount = parseFloat(document.getElementById('expAmount').value);
      const category = document.getElementById('expCategory').value;

      if (!desc || isNaN(amount) || amount <= 0) {
        alert('Please enter valid description and amount');
        return;
      }

      state.expenses.unshift({
        id: Date.now(),
        date: new Date().toISOString().split('T')[0],
        desc,
        amount,
        category
      });

      document.getElementById('expDesc').value = '';
      document.getElementById('expAmount').value = '';

      saveState();
      renderExpenses();
      updateCalculations();
      updateCharts();
    }

    function deleteExpense(id) {
      state.expenses = state.expenses.filter(e => e.id !== id);
      saveState();
      renderExpenses();
      updateCalculations();
      updateCharts();
    }

    function renderExpenses() {
      const container = document.getElementById('expenseList');
      container.innerHTML = '';
      if (state.expenses.length === 0) {
        container.innerHTML = '<p class="text-xs text-slate-500 text-center py-2">No expenses logged yet</p>';
        return;
      }

      state.expenses.slice(0, 15).forEach(e => {
        const item = document.createElement('div');
        item.className = 'flex justify-between items-center p-2 rounded-lg bg-slate-900/50 border border-slate-800/80 text-xs';
        item.innerHTML = `
          <div>
            <p class="font-medium text-slate-200">${e.desc}</p>
            <p class="text-[10px] text-slate-500">${e.category} • ${e.date}</p>
          </div>
          <div class="flex items-center gap-2">
            <span class="font-bold text-rose-400">₹${e.amount.toLocaleString()}</span>
            <button onclick="deleteExpense(${e.id})" class="text-slate-500 hover:text-rose-400">✕</button>
          </div>
        `;
        container.appendChild(item);
      });
    }

    function updateCalculations() {
      const today = new Date().toISOString().split('T')[0];
      
      const todaySpent = state.expenses
        .filter(e => e.date === today)
        .reduce((sum, e) => sum + e.amount, 0);

      const totalExpenses = state.expenses.reduce((sum, e) => sum + e.amount, 0);
      const remainingBalance = Math.max(0, state.income - totalExpenses);
      const savingsRate = state.income > 0 ? Math.round((remainingBalance / state.income) * 100) : 0;

      document.getElementById('dashStreak').innerText = `${state.streak || 0} Days`;
      document.getElementById('dashTodaySpent').innerText = `₹${todaySpent.toLocaleString()}`;
      document.getElementById('dashTotalMonthExp').innerText = `Month: ₹${totalExpenses.toLocaleString()}`;
      document.getElementById('dashMonthSaved').innerText = `₹${remainingBalance.toLocaleString()}`;
      document.getElementById('dashSavingsRate').innerText = `Rate: ${savingsRate}%`;
      document.getElementById('dashRemainingBal').innerText = `₹${remainingBalance.toLocaleString()}`;

      // Debt progress
      const loanRemaining = Math.max(0, state.loanTotal - state.loanRepaid);
      const debtPct = state.loanTotal > 0 ? Math.min(100, Math.round((state.loanRepaid / state.loanTotal) * 100)) : 0;
      document.getElementById('dashDebtPct').innerText = `${debtPct}%`;
      document.getElementById('debtProgressBar').style.width = `${debtPct}%`;
      document.getElementById('debtRemainingText').innerText = `Remaining: ₹${loanRemaining.toLocaleString()}`;

      // 12-Month Forecast
      document.getElementById('proj3m').innerText = `₹${(remainingBalance * 3).toLocaleString()}`;
      document.getElementById('proj6m').innerText = `₹${(remainingBalance * 6).toLocaleString()}`;
      document.getElementById('proj12m').innerText = `₹${(remainingBalance * 12).toLocaleString()}`;
    }

    // --- CHARTS ---
    function initCharts() {
      const ctxWeek = document.getElementById('weeklyExpenseChart').getContext('2d');
      weeklyChartInstance = new Chart(ctxWeek, {
        type: 'bar',
        data: {
          labels: ['6d ago', '5d ago', '4d ago', '3d ago', '2d ago', 'Yesterday', 'Today'],
          datasets: [{
            label: 'Expenses (₹)',
            data: [0,0,0,0,0,0,0],
            backgroundColor: '#38bdf8',
            borderRadius: 4
          }]
        },
        options: {
          responsive: true,
          plugins: { legend: { display: false } },
          scales: {
            x: { grid: { display: false }, ticks: { color: '#64748b', font: { size: 10 } } },
            y: { grid: { color: '#1e293b' }, ticks: { color: '#64748b', font: { size: 10 } } }
          }
        }
      });

      const ctxCat = document.getElementById('categoryExpenseChart').getContext('2d');
      categoryChartInstance = new Chart(ctxCat, {
        type: 'doughnut',
        data: {
          labels: ['Food', 'Travel', 'Shopping', 'Bills', 'Entertainment', 'Other'],
          datasets: [{
            data: [0,0,0,0,0,0],
            backgroundColor: ['#f43f5e', '#38bdf8', '#fbbf24', '#a855f7', '#34d399', '#94a3b8'],
            borderWidth: 0
          }]
        },
        options: {
          responsive: true,
          plugins: { legend: { position: 'bottom', labels: { color: '#94a3b8', font: { size: 10 } } } }
        }
      });

      updateCharts();
    }

    function updateCharts() {
      if (!weeklyChartInstance || !categoryChartInstance) return;

      // Calculate last 7 days expenses
      const days = [];
      const data = [];
      for (let i = 6; i >= 0; i--) {
        const d = new Date();
        d.setDate(d.getDate() - i);
        const dStr = d.toISOString().split('T')[0];
        days.push(i === 0 ? 'Today' : i === 1 ? 'Yesterday' : `${d.getDate()}/${d.getMonth()+1}`);
        const sum = state.expenses.filter(e => e.date === dStr).reduce((acc, curr) => acc + curr.amount, 0);
        data.push(sum);
      }
      weeklyChartInstance.data.labels = days;
      weeklyChartInstance.data.datasets[0].data = data;
      weeklyChartInstance.update();

      // Category breakdown
      const cats = ['Food', 'Travel', 'Shopping', 'Bills', 'Entertainment', 'Other'];
      const catTotals = cats.map(c => state.expenses.filter(e => e.category === c).reduce((sum, e) => sum + e.amount, 0));
      categoryChartInstance.data.datasets[0].data = catTotals;
      categoryChartInstance.update();
    }

    // --- CSV EXPORT ---
    function exportCSV() {
      let csv = 'Type,Date,Description/Habit,Amount/Status,Category\n';
      state.habits.forEach(h => {
        csv += `Routine,${state.lastDate},"${h.name}",${h.done ? 'Completed' : 'Pending'},Habit\n`;
      });
      state.expenses.forEach(e => {
        csv += `Expense,${e.date},"${e.desc}",${e.amount},${e.category}\n`;
      });

      const blob = new Blob([csv], { type: 'text/csv' });
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.setAttribute('href', url);
      a.setAttribute('download', `life_tracker_${state.lastDate}.csv`);
      a.click();
    }

    window.onload = init;
  </script>
</body>
</html>
