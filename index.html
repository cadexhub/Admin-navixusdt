<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NavixUSDT — Admin Panel (Invest)</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root {
      --bg: #070d14;
      --card: #0e1726;
      --card-2: #121e31;
      --border: #1e2d45;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --green: #10b981;
      --green-soft: rgba(16, 185, 129, 0.14);
      --red: #ef4444;
      --red-soft: rgba(239, 68, 68, 0.14);
      --amber: #f59e0b;
      --amber-soft: rgba(245, 158, 11, 0.14);
      --blue: #38bdf8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding: 16px; min-height: 100vh; }
    .wrap { max-width: 760px; margin: 0 auto; }

    header {
      display: flex; align-items: center; justify-content: space-between;
      gap: 10px; margin-bottom: 14px;
    }
    .brand { font-size: 21px; font-weight: 800; letter-spacing: -0.3px; }
    .brand span { color: var(--green); }
    .actions { display: flex; gap: 8px; }

    .btn {
      border: 1px solid var(--border); background: var(--card-2); color: var(--text);
      padding: 9px 14px; border-radius: 10px; font-size: 13px; font-weight: 700;
      cursor: pointer; transition: 0.15s;
    }
    .btn:hover { filter: brightness(1.08); }
    .btn-green { background: var(--green); color: #04130d; border-color: var(--green); }
    .btn-red { background: var(--red-soft); color: var(--red); border-color: rgba(239,68,68,0.35); }
    .btn-sm { padding: 6px 10px; font-size: 12px; border-radius: 8px; }

    .sync-bar {
      display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 8px;
      background: var(--card); border: 1px solid var(--border); border-radius: 12px;
      padding: 10px 14px; margin-bottom: 14px; font-size: 12px; color: var(--muted);
    }
    .dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; margin-right: 6px; background: var(--amber); }
    .dot.live { background: var(--green); box-shadow: 0 0 8px var(--green); }
    .dot.err { background: var(--red); }

    .stats { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 14px; }
    .stat { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 14px; }
    .stat-k { font-size: 11px; text-transform: uppercase; letter-spacing: 0.6px; color: var(--muted); margin-bottom: 6px; }
    .stat-v { font-size: 22px; font-weight: 800; color: var(--green); }

    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      padding: 16px; margin-bottom: 14px;
    }
    .card h2 { font-size: 17px; margin-bottom: 4px; }
    .sub { font-size: 13px; color: var(--muted); margin-bottom: 14px; line-height: 1.45; }

    label { display: block; font-size: 12px; color: var(--muted); font-weight: 600; margin-bottom: 6px; }
    input, select {
      width: 100%; background: #09111d; border: 1px solid var(--border); color: var(--text);
      padding: 11px 12px; border-radius: 10px; font-size: 14px; outline: none; margin-bottom: 12px;
    }
    input:focus, select:focus { border-color: var(--green); }
    .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .meta-line { font-size: 12px; color: var(--muted); margin: -6px 0 12px; }
    .meta-line strong { color: var(--green); }

    .tabs { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
    .tab {
      background: #09111d; border: 1px solid var(--border); color: var(--muted);
      padding: 6px 12px; border-radius: 8px; font-size: 12px; font-weight: 700; cursor: pointer;
    }
    .tab.active { background: var(--green-soft); color: var(--green); border-color: var(--green); }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td { text-align: left; padding: 10px 8px; border-bottom: 1px solid var(--border); vertical-align: top; }
    th { color: var(--muted); font-size: 11px; text-transform: uppercase; letter-spacing: 0.5px; }

    .badge { font-size: 11px; font-weight: 700; padding: 3px 8px; border-radius: 999px; text-transform: uppercase; }
    .b-pending { background: var(--amber-soft); color: var(--amber); }
    .b-approved { background: var(--green-soft); color: var(--green); }
    .b-rejected { background: var(--red-soft); color: var(--red); }

    #lockOverlay {
      position: fixed; inset: 0; background: var(--bg); z-index: 999;
      display: flex; align-items: center; justify-content: center; padding: 20px;
    }
    .lock-card {
      width: 100%; max-width: 340px; background: var(--card); border: 1px solid var(--border);
      border-radius: 16px; padding: 24px; text-align: center;
    }
    .toast {
      position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
      background: var(--card-2); border: 1px solid var(--green); color: var(--text);
      padding: 10px 18px; border-radius: 10px; font-size: 13px; font-weight: 700;
      display: none; z-index: 1000;
    }
  </style>
</head>
<body>

  <div id="lockOverlay">
    <div class="lock-card">
      <h2 style="margin-bottom:6px;">Admin Locked</h2>
      <p class="sub" style="margin-bottom:14px;">Enter 4-digit Admin PIN</p>
      <input type="password" id="pinInput" maxlength="4" inputmode="numeric" placeholder="••••" />
      <button class="btn btn-green" style="width:100%;" onclick="unlockAdmin()">Unlock Admin</button>
      <p id="pinMsg" style="color:var(--red); font-size:12px; margin-top:10px;"></p>
    </div>
  </div>

  <div class="wrap">
    <header>
      <div class="brand">Navix<span>USDT</span> Admin</div>
      <div class="actions">
        <button class="btn btn-sm" onclick="loadInvestData()">Refresh</button>
        <button class="btn btn-red btn-sm" onclick="lockAdmin()">Lock</button>
      </div>
    </header>

    <div class="sync-bar">
      <div><span id="syncDot" class="dot"></span><span id="syncText">Connecting to invest_accounts & invest_deposits...</span></div>
      <div id="syncTime">—</div>
    </div>

    <div class="stats">
      <div class="stat">
        <div class="stat-k">Pending Deposits</div>
        <div class="stat-v" id="statPending" style="color:var(--amber);">0</div>
      </div>
      <div class="stat">
        <div class="stat-k">Approved Volume</div>
        <div class="stat-v" id="statApprovedVol">0.00 USDT</div>
      </div>
      <div class="stat">
        <div class="stat-k">Active Balance (Selected)</div>
        <div class="stat-v" id="statBalance">0.00 USDT</div>
      </div>
      <div class="stat">
        <div class="stat-k">Min. Withdrawal (10%)</div>
        <div class="stat-v" id="statMinWithdraw">0.00 USDT</div>
      </div>
    </div>

    <!-- Adjust Customer Balance -->
    <div class="card">
      <h2>Adjust Customer Balance</h2>
      <p class="sub">Add, subtract, or set exact <code>siteBalance</code> for any customer account in <code>invest_accounts</code>.</p>

      <label for="balAccountSelect">Customer Account</label>
      <select id="balAccountSelect" onchange="syncSelectedPhone('bal')"></select>

      <label for="balManualPhone">Or Type Phone Number Manually</label>
      <input type="text" id="balManualPhone" placeholder="e.g. 9799110681" oninput="updateSelectedStatsFromInput()" />

      <div class="meta-line" id="balMeta">
        Active Plan: <strong>None</strong> • Current Balance: <strong>0.00 USDT</strong>
      </div>

      <div class="row-2">
        <div>
          <label for="balAction">Action</label>
          <select id="balAction">
            <option value="add">Add (+ USDT)</option>
            <option value="sub">Subtract (- USDT)</option>
            <option value="set">Set Exact (= USDT)</option>
          </select>
        </div>
        <div>
          <label for="balAmount">Amount (USDT)</label>
          <input type="number" id="balAmount" step="0.01" min="0" placeholder="e.g. 99" />
        </div>
      </div>

      <label for="balNote">Note / Reason (Optional)</label>
      <input type="text" id="balNote" placeholder="Manual approval / adjustment" />

      <button class="btn btn-green" style="width:100%;" onclick="updateCustomerBalance()">Update Customer Balance</button>
    </div>

    <!-- Upgrade Customer Plan -->
    <div class="card">
      <h2>Upgrade Customer Plan</h2>
      <p class="sub">Manually activate or upgrade a customer's <code>activePlanAmount</code> (1% daily / 30% monthly).</p>

      <label for="planAccountSelect">Customer Account</label>
      <select id="planAccountSelect" onchange="syncSelectedPhone('plan')"></select>

      <div class="row-2">
        <div>
          <label for="planTier">Select Plan Tier</label>
          <select id="planTier" onchange="toggleCustomPlan()">
            <option value="99">Starter — 99 USDT (0.99/day • 29.70/mo)</option>
            <option value="199">Standard — 199 USDT (1.99/day • 59.70/mo)</option>
            <option value="299">Growth — 299 USDT (2.99/day • 89.70/mo)</option>
            <option value="499">Popular — 499 USDT (4.99/day • 149.70/mo)</option>
            <option value="999">Premier — 999 USDT (9.99/day • 299.70/mo)</option>
            <option value="custom">Custom Amount…</option>
          </select>
        </div>
        <div id="customPlanWrap" style="display:none;">
          <label for="customPlanAmount">Custom Plan Amount (USDT)</label>
          <input type="number" id="customPlanAmount" step="0.01" min="1" placeholder="e.g. 1500" />
        </div>
      </div>

      <button class="btn btn-green" style="width:100%;" onclick="upgradeCustomerPlan()">Upgrade Customer Plan</button>
    </div>

    <!-- Customer Deposits & Activity -->
    <div class="card">
      <h2>Customer Deposits & Activity</h2>
      <p class="sub">Approving a <strong>Plan Deposit</strong> auto-credits <code>siteBalance</code>, increments <code>addedFund</code>, upgrades <code>activePlanAmount</code> (if higher), activates 1% daily returns, and syncs to <code>index.html</code>.</p>

      <div class="tabs">
        <button class="tab active" data-filter="all" onclick="setFilter('all', this)">All</button>
        <button class="tab" data-filter="pending" onclick="setFilter('pending', this)">Pending</button>
        <button class="tab" data-filter="approved" onclick="setFilter('approved', this)">Approved</button>
        <button class="tab" data-filter="rejected" onclick="setFilter('rejected', this)">Rejected</button>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Type / Plan</th>
              <th>Amount</th>
              <th>TXID / Note</th>
              <th>Status</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody id="depositsBody">
            <tr><td colspan="5" style="color:var(--muted);">Loading...</td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    const SUPABASE_URL = "YOUR_SUPABASE_URL";
    const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
    const ADMIN_PIN = "9799"; // Change to your 4-digit PIN

    const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    const normalizePhone = (p) => String(p || "").replace(/\D/g, "").replace(/^91(\d{10})$/, "$1");

    let accounts = {};
    let deposits = [];
    let currentFilter = "all";

    function toast(msg, err = false) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.style.borderColor = err ? "var(--red)" : "var(--green)";
      el.style.display = "block";
      clearTimeout(window._t);
      window._t = setTimeout(() => { el.style.display = "none"; }, 3000);
    }

    function setSync(state, msg) {
      document.getElementById("syncDot").className = "dot " + (state === "live" ? "live" : state === "err" ? "err" : "");
      document.getElementById("syncText").textContent = msg;
      if (state === "live") document.getElementById("syncTime").textContent = "Synced " + new Date().toLocaleTimeString();
    }

    function unlockAdmin() {
      if (document.getElementById("pinInput").value.trim() === ADMIN_PIN) {
        sessionStorage.setItem("navix_invest_admin_ok", "1");
        document.getElementById("lockOverlay").style.display = "none";
        loadInvestData();
        subscribeRealtime();
      } else {
        document.getElementById("pinMsg").textContent = "Invalid PIN.";
      }
    }

    function lockAdmin() {
      sessionStorage.removeItem("navix_invest_admin_ok");
      document.getElementById("lockOverlay").style.display = "flex";
      document.getElementById("pinInput").value = "";
    }

    function toggleCustomPlan() {
      document.getElementById("customPlanWrap").style.display =
        document.getElementById("planTier").value === "custom" ? "block" : "none";
    }

    function setFilter(filter, btn) {
      currentFilter = filter;
      document.querySelectorAll(".tab").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      renderDeposits();
    }

    async function loadInvestData() {
      if (SUPABASE_URL.includes("YOUR_SUPABASE")) {
        setSync("err", "Set SUPABASE_URL and SUPABASE_ANON_KEY in code");
        return;
      }
      setSync("loading", "Syncing invest_accounts & invest_deposits...");
      try {
        const [accRes, depRes] = await Promise.all([
          sb.from("invest_accounts").select("*").order("updated_at", { ascending: false }),
          sb.from("invest_deposits").select("*").order("created_at", { ascending: false })
        ]);
        if (accRes.error) throw accRes.error;
        if (depRes.error) throw depRes.error;

        accounts = {};
        (accRes.data || []).forEach(r => {
          const phone = normalizePhone(r.phone);
          accounts[phone] = {
            phone,
            site_balance: Number(r.site_balance || 0),
            added_fund: Number(r.added_fund || 0),
            active_plan_amount: Number(r.active_plan_amount || 0),
            earned_returns: Number(r.earned_returns || 0)
          };
        });

        deposits = depRes.data || [];
        deposits.forEach(d => {
          const phone = normalizePhone(d.phone);
          if (phone && !accounts[phone]) {
            accounts[phone] = { phone, site_balance: 0, added_fund: 0, active_plan_amount: 0, earned_returns: 0 };
          }
        });

        renderAccountSelects();
        renderStats();
        renderDeposits();
        setSync("live", "Cross-Device Invest Sync Active");
      } catch (e) {
        console.error(e);
        setSync("err", "Sync failed: " + (e.message || "Check Supabase RLS"));
      }
    }

    function renderAccountSelects() {
      const phones = Object.keys(accounts);
      const prevBal = document.getElementById("balAccountSelect").value;
      const prevPlan = document.getElementById("planAccountSelect").value;

      const opts = phones.length
        ? phones.map(p => `<option value="${p}">${p} (${accounts[p].site_balance.toFixed(2)} USDT)</option>`).join("")
        : `<option value="">No accounts yet</option>`;

      document.getElementById("balAccountSelect").innerHTML = opts;
      document.getElementById("planAccountSelect").innerHTML = opts;

      if (prevBal && accounts[prevBal]) document.getElementById("balAccountSelect").value = prevBal;
      if (prevPlan && accounts[prevPlan]) document.getElementById("planAccountSelect").value = prevPlan;

      updateSelectedStatsFromInput();
    }

    function syncSelectedPhone(source) {
      if (source === "bal") {
        document.getElementById("balManualPhone").value = "";
        const p = document.getElementById("balAccountSelect").value;
        if (p) document.getElementById("planAccountSelect").value = p;
      } else {
        const p = document.getElementById("planAccountSelect").value;
        if (p) document.getElementById("balAccountSelect").value = p;
      }
      updateSelectedStatsFromInput();
    }

    function updateSelectedStatsFromInput() {
      const manual = normalizePhone(document.getElementById("balManualPhone").value);
      const phone = manual || document.getElementById("balAccountSelect").value;
      const acc = accounts[phone] || { site_balance: 0, active_plan_amount: 0 };

      document.getElementById("statBalance").textContent = acc.site_balance.toFixed(2) + " USDT";
      document.getElementById("statMinWithdraw").textContent = (acc.site_balance * 0.1).toFixed(2) + " USDT";
      document.getElementById("balMeta").innerHTML =
        `Active Plan: <strong>${acc.active_plan_amount ? acc.active_plan_amount + " USDT" : "None"}</strong> • Current Balance: <strong>${acc.site_balance.toFixed(2)} USDT</strong>`;
    }

    function renderStats() {
      const pending = deposits.filter(d => (d.status || "").toLowerCase() === "pending").length;
      const approvedVol = deposits
        .filter(d => (d.status || "").toLowerCase() === "approved")
        .reduce((s, d) => s + Number(d.amount || 0), 0);

      document.getElementById("statPending").textContent = pending;
      document.getElementById("statApprovedVol").textContent = approvedVol.toFixed(2) + " USDT";
    }

    async function updateCustomerBalance() {
      const phone = normalizePhone(document.getElementById("balManualPhone").value) || document.getElementById("balAccountSelect").value;
      const action = document.getElementById("balAction").value;
      const amount = parseFloat(document.getElementById("balAmount").value);
      const note = document.getElementById("balNote").value.trim();

      if (!phone) return toast("Select or enter a phone number.", true);
      if (isNaN(amount) || amount < 0) return toast("Enter a valid amount.", true);

      const cur = accounts[phone] || { site_balance: 0, added_fund: 0, active_plan_amount: 0, earned_returns: 0 };
      let nextBal = cur.site_balance;
      if (action === "add") nextBal = cur.site_balance + amount;
      else if (action === "sub") nextBal = Math.max(0, cur.site_balance - amount);
      else nextBal = amount;

      const { error } = await sb.from("invest_accounts").upsert({
        phone,
        site_balance: Number(nextBal.toFixed(2)),
        added_fund: action === "add" ? Number((cur.added_fund + amount).toFixed(2)) : cur.added_fund,
        active_plan_amount: cur.active_plan_amount,
        earned_returns: cur.earned_returns,
        note: note || `Admin ${action} ${amount} USDT`,
        updated_at: new Date().toISOString()
      }, { onConflict: "phone" });

      if (error) return toast("Save failed: " + error.message, true);
      document.getElementById("balAmount").value = "";
      document.getElementById("balNote").value = "";
      document.getElementById("balManualPhone").value = "";
      toast(`Synced ${phone} → ${nextBal.toFixed(2)} USDT`);
      await loadInvestData();
      document.getElementById("balAccountSelect").value = phone;
      updateSelectedStatsFromInput();
    }

    async function upgradeCustomerPlan() {
      const phone = document.getElementById("planAccountSelect").value;
      if (!phone) return toast("Select a customer account.", true);

      const tierVal = document.getElementById("planTier").value;
      const planAmt = tierVal === "custom"
        ? parseFloat(document.getElementById("customPlanAmount").value)
        : parseFloat(tierVal);

      if (isNaN(planAmt) || planAmt <= 0) return toast("Enter a valid plan amount.", true);

      const cur = accounts[phone] || { site_balance: 0, added_fund: 0, active_plan_amount: 0, earned_returns: 0 };
      const { error } = await sb.from("invest_accounts").upsert({
        phone,
        site_balance: cur.site_balance,
        added_fund: cur.added_fund,
        active_plan_amount: Math.max(cur.active_plan_amount, planAmt),
        earned_returns: cur.earned_returns,
        note: `Plan upgraded to ${planAmt} USDT (1%/day)`,
        updated_at: new Date().toISOString()
      }, { onConflict: "phone" });

      if (error) return toast("Upgrade failed: " + error.message, true);
      toast(`Plan upgraded for ${phone}: ${planAmt} USDT`);
      await loadInvestData();
    }

    function renderDeposits() {
      const body = document.getElementById("depositsBody");
      const rows = deposits.filter(d => currentFilter === "all" || (d.status || "pending").toLowerCase() === currentFilter);

      if (!rows.length) {
        body.innerHTML = `<tr><td colspan="5" style="color:var(--muted);">No deposits in this filter.</td></tr>`;
        return;
      }

      body.innerHTML = rows.map(d => {
        const st = (d.status || "Pending").toLowerCase();
        const badge = st === "approved" ? "b-approved" : st === "rejected" ? "b-rejected" : "b-pending";
        const phone = normalizePhone(d.phone);
        const amt = Number(d.amount || 0);
        return `
          <tr>
            <td><strong>${phone}</strong><br/><span style="color:var(--muted);font-size:12px;">${d.plan || "Plan Deposit"}</span></td>
            <td style="color:var(--green);font-weight:700;">${amt.toFixed(2)} USDT</td>
            <td style="font-size:12px;color:var(--muted);max-width:170px;word-break:break-all;">${d.txid || d.note || "—"}</td>
            <td><span class="badge ${badge}">${d.status || "Pending"}</span></td>
            <td>
              ${st === "pending" ? `
                <button class="btn btn-green btn-sm" onclick="decideDeposit('${d.id}','${phone}',${amt},'Approved')">Approve</button>
                <button class="btn btn-red btn-sm" onclick="decideDeposit('${d.id}','${phone}',0,'Rejected')">Reject</button>
              ` : "—"}
            </td>
          </tr>
        `;
      }).join("");
    }

    async function decideDeposit(id, phone, amount, status) {
      const { error: depErr } = await sb.from("invest_deposits").update({ status }).eq("id", id);
      if (depErr) return toast("Update failed: " + depErr.message, true);

      if (status === "Approved" && phone) {
        const cur = accounts[phone] || { site_balance: 0, added_fund: 0, active_plan_amount: 0, earned_returns: 0 };
        const { error: accErr } = await sb.from("invest_accounts").upsert({
          phone,
          site_balance: Number((cur.site_balance + amount).toFixed(2)),
          added_fund: Number((cur.added_fund + amount).toFixed(2)),
          active_plan_amount: Math.max(cur.active_plan_amount, amount),
          earned_returns: cur.earned_returns,
          note: `Deposit approved (+${amount} USDT)`,
          updated_at: new Date().toISOString()
        }, { onConflict: "phone" });
        if (accErr) return toast("Credit failed: " + accErr.message, true);
      }

      toast(`Deposit ${status} & synced.`);
      await loadInvestData();
    }

    function subscribeRealtime() {
      if (SUPABASE_URL.includes("YOUR_SUPABASE")) return;
      sb.channel("navix-invest-admin-rt")
        .on("postgres_changes", { event: "*", schema: "public", table: "invest_deposits" }, () => loadInvestData())
        .on("postgres_changes", { event: "*", schema: "public", table: "invest_accounts" }, () => loadInvestData())
        .subscribe();
    }

    if (sessionStorage.getItem("navix_invest_admin_ok") === "1") {
      document.getElementById("lockOverlay").style.display = "none";
      loadInvestData();
      subscribeRealtime();
    }
  </script>
</body>
</html>
