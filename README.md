
  <!-- Status Table Section -->
  <div class="form-section" id="statusSection" style="margin-bottom:20px;">
    <h3 style="text-align:center; margin-bottom:10px; color:#1a3c34;">Status Overview</h3>

    <table class="summary-table" id="statusTable">
      <thead>
        <tr>
          <th>Product</th>
          <th>INDORAMA MOP 50kg</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <!-- Input Row (on top) -->
        <tr>
          <td><b>Set RR Count</b></td>
          <td><input type="number" step="0.01" id="rr_dap" style="width:80px;text-align:center;"></td>
          <td><input type="number" step="0.01" id="rr_mop" style="width:80px;text-align:center;"></td>
          <td><input type="number" step="0.01" id="rr_npk" style="width:80px;text-align:center;"></td>
          <td><input type="number" step="0.01" id="rr_ssp" style="width:80px;text-align:center;"></td>
          <td><input type="number" step="0.01" id="rr_urea" style="width:80px;text-align:center;"></td>
          <td>
            <button onclick="lockRRValues()">Save</button>
            <button onclick="unlockRRValues()">Edit</button>

            <button class="delete-btn" onclick="deleteRRValues()">Delete</button>
          </td>

        </tr>


        <!-- Fixed Display Row -->

        <tr>

          <td><b>RR Count (MT)</b></td>
<tr>
<td><b>Total Party Order Dispatched (MT)</b></td>
<td id="party_order_total">0</td>
</tr>
<tr>
<td><b>Total Dump Dispatched (MT)</b></td>
<td id="dump_total">0</td>
</tr>
<tr>
<td><b>Total Dispatched (Party + Dump)</b></td>
<td id="total_dispatch">0</td>
</tr>
<tr>
<td><b>Balance Status (RR - Dispatch)</b></td>
<td id="balance_status">0</td>
</tr>


          <td id="rr_display_dap">0</td>

          <td id="rr_display_mop">0</td>

          <td id="rr_display_npk">0</td>

          <td id="rr_display_ssp">0</td>

          <td id="rr_display_urea">0</td>

          <td>-</td>

        </tr>


        <!-- Dispatch Row -->

        <tr>

          <td><b>DISPATCH STATUS (MT)</b></td>

          <td id="dispatch_dap">0</td>

          <td id="dispatch_mop">0</td>

          <td id="dispatch_npk">0</td>

          <td id="dispatch_ssp">0</td>

          <td id="dispatch_urea">0</td>

          <td>-</td>

        </tr>


        <!-- Balance Row -->

        <tr>

          <td><b>BALANCE STATUS (MT)</b></td>

          <td id="balance_dap">0</td>

          <td id="balance_mop">0</td>

          <td id="balance_npk">0</td>

          <td id="balance_ssp">0</td>

          <td id="balance_urea">0</td>

          <td>-</td>

        </tr>

      </tbody>

    </table>

</div>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ERP Style Billing Challan Generator</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js">
function updateStatusTable() {
  let dispatch = { dap:0, mop:0, npk:0, ssp:0, urea:0 };

  challans.forEach(ch=>{
    if (!Array.isArray(ch.products)) return;
    ch.products.forEach(p=>{
      let mt = (p.bags||0)/20; // 20 bags = 1 MT
      if (p.name.toLowerCase().includes("dap")) dispatch.dap += mt;
      if (p.name.toLowerCase().includes("mop")) dispatch.mop += mt;
      if (p.name.toLowerCase().includes("npk")) dispatch.npk += mt;
      if (p.name.toLowerCase().includes("ssp")) dispatch.ssp += mt;
      if (p.name.toLowerCase().includes("urea")) dispatch.urea += mt;
    });
  });

  document.getElementById("dispatch_dap").innerText = dispatch.dap.toFixed(2);
  document.getElementById("dispatch_mop").innerText = dispatch.mop.toFixed(2);
  document.getElementById("dispatch_npk").innerText = dispatch.npk.toFixed(2);
  document.getElementById("dispatch_ssp").innerText = dispatch.ssp.toFixed(2);
  document.getElementById("dispatch_urea").innerText = dispatch.urea.toFixed(2);

  document.getElementById("balance_dap").innerText = (parseFloat(document.getElementById("rr_display_dap").innerText||0) - dispatch.dap).toFixed(2);
  document.getElementById("balance_mop").innerText = (parseFloat(document.getElementById("rr_display_mop").innerText||0) - dispatch.mop).toFixed(2);
  document.getElementById("balance_npk").innerText = (parseFloat(document.getElementById("rr_display_npk").innerText||0) - dispatch.npk).toFixed(2);
  document.getElementById("balance_ssp").innerText = (parseFloat(document.getElementById("rr_display_ssp").innerText||0) - dispatch.ssp).toFixed(2);
  document.getElementById("balance_urea").innerText = (parseFloat(document.getElementById("rr_display_urea").innerText||0) - dispatch.urea).toFixed(2);
}


function updateOrderTypeDashboard(challans){
  let party=0;
  let dump=0;

  challans.forEach(c=>{
    let mt=parseFloat(c.totalMT||0);
    if(c.orderType==="Party Order"){ party+=mt; }
    if(c.orderType==="Dump"){ dump+=mt; }
  });

  let total=party+dump;

  document.getElementById("party_order_total").innerText=party.toFixed(2);
  document.getElementById("dump_total").innerText=dump.toFixed(2);
  document.getElementById("total_dispatch").innerText=total.toFixed(2);

  let rr=parseFloat(document.getElementById("rr_display_dap")?.innerText||0);
  document.getElementById("balance_status").innerText=(rr-total).toFixed(2);
}

</script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js">
function updateStatusTable() {
  let dispatch = { dap:0, mop:0, npk:0, ssp:0, urea:0 };

  challans.forEach(ch=>{
    if (!Array.isArray(ch.products)) return;
    ch.products.forEach(p=>{
      let mt = (p.bags||0)/20; // 20 bags = 1 MT
      if (p.name.toLowerCase().includes("dap")) dispatch.dap += mt;
      if (p.name.toLowerCase().includes("mop")) dispatch.mop += mt;
      if (p.name.toLowerCase().includes("npk")) dispatch.npk += mt;
      if (p.name.toLowerCase().includes("ssp")) dispatch.ssp += mt;
      if (p.name.toLowerCase().includes("urea")) dispatch.urea += mt;
    });
  });

  document.getElementById("dispatch_dap").innerText = dispatch.dap.toFixed(2);
  document.getElementById("dispatch_mop").innerText = dispatch.mop.toFixed(2);
  document.getElementById("dispatch_npk").innerText = dispatch.npk.toFixed(2);
  document.getElementById("dispatch_ssp").innerText = dispatch.ssp.toFixed(2);
  document.getElementById("dispatch_urea").innerText = dispatch.urea.toFixed(2);

  document.getElementById("balance_dap").innerText = (parseFloat(document.getElementById("rr_display_dap").innerText||0) - dispatch.dap).toFixed(2);
  document.getElementById("balance_mop").innerText = (parseFloat(document.getElementById("rr_display_mop").innerText||0) - dispatch.mop).toFixed(2);
  document.getElementById("balance_npk").innerText = (parseFloat(document.getElementById("rr_display_npk").innerText||0) - dispatch.npk).toFixed(2);
  document.getElementById("balance_ssp").innerText = (parseFloat(document.getElementById("rr_display_ssp").innerText||0) - dispatch.ssp).toFixed(2);
  document.getElementById("balance_urea").innerText = (parseFloat(document.getElementById("rr_display_urea").innerText||0) - dispatch.urea).toFixed(2);
}


function updateOrderTypeDashboard(challans){
  let party=0;
  let dump=0;

  challans.forEach(c=>{
    let mt=parseFloat(c.totalMT||0);
    if(c.orderType==="Party Order"){ party+=mt; }
    if(c.orderType==="Dump"){ dump+=mt; }
  });

  let total=party+dump;

  document.getElementById("party_order_total").innerText=party.toFixed(2);
  document.getElementById("dump_total").innerText=dump.toFixed(2);
  document.getElementById("total_dispatch").innerText=total.toFixed(2);

  let rr=parseFloat(document.getElementById("rr_display_dap")?.innerText||0);
  document.getElementById("balance_status").innerText=(rr-total).toFixed(2);
}

</script>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      background-color: #f4f4f9;
      color: #333;
    }
    h2 {
      text-align: center;
      margin-bottom: 20px;
      color: #1a3c34;
      font-size: 24px;
      text-transform: uppercase;
    }
    .form-section, .summary-section {
      border: 1px solid #ddd;
      padding: 20px;
      margin-bottom: 20px;
      background-color: #fff;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .form-row {
      display: flex;
      gap: 20px;
      margin-bottom: 15px;
      flex-wrap: wrap;
    }
    .form-row > div {
      flex: 1;
      min-width: 200px;
    }
    label {
      font-weight: bold;
      display: block;
      margin-bottom: 5px;
      color: #1a3c34;
    }
    input, select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 6px;
      box-sizing: border-box;
      font-size: 14px;
      background-color: #e8f0fe;
      transition: border-color 0.2s, background-color 0.2s;
    }
    input:focus, select:focus {
      border-color: #1a3c34;
      background-color: #ffffff;
      outline: none;
    }
    input:invalid, select:invalid {
      border-color: #dc3545;
      background-color: #ffe6e6;
    }
    input[readonly] {
      background-color: #f0f0f0;
      cursor: not-allowed;
    }
    button {
      padding: 10px 20px;
      margin: 5px;
      background-color: #1a3c34;
      color: white;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      font-size: 14px;
      transition: background-color 0.2s;
    }
    button:hover {
      background-color: #14524a;
    }
    button.clear-data {
      background-color: #dc3545;
    }
    button.clear-data:hover {
      background-color: #b02a37;
    }
    button.edit-btn {
      background-color: #007bff;
    }
    button.edit-btn:hover {
      background-color: #0056b3;
    }
    button.delete-btn {
      background-color: #dc3545;
    }
    button.delete-btn:hover {
      background-color: #b02a37;
    }
    button.pdf-btn {
      background-color: #ff9900;
    }
    button.pdf-btn:hover {
      background-color: #e68a00;
    }
    button.remove-product {
      background-color: #dc3545;
      padding: 5px 10px;
    }
    button.remove-product:hover {
      background-color: #b02a37;
    }
    .invoice {
      page-break-after: always;
      border: 1px dashed #000;
      padding: 15px;
      margin-top: 20px;
      display: none;
      background-color: #fff;
      width: 148mm; /* A5 width */
      height: 210mm; /* A5 height */
      box-sizing: border-box;
    }
    .invoice.print-visible {
      display: block;
    }
    .invoice.transporter {
      background-color: #e6f3ff;
    }
    .invoice.dealer {
      background-color: #fff5e6;
    }
    .invoice.cf {
      background-color: #f5f5f5;
    }
    .invoice h3 {
      text-align: center;
      margin: 0 0 10px;
      color: #1a3c34;
      font-size: 16px;
    }
    .header {
      text-align: center;
      font-size: 12px;
      margin-bottom: 10px;
    }
    .header .company {
      font-size: 18px;
      font-weight: bold;
      color: #1a3c34;
    }
    .challan-info {
      display: flex;
      justify-content: space-between;
      margin-bottom: 10px;
      font-size: 12px;
    }
    .dealer-boxes {
      display: flex;
      justify-content: space-between;
      margin-bottom: 15px;
      gap: 10px;
    }
    .dealer-box {
      border: 1px solid #333;
      padding: 10px;
      width: 48%;
      background-color: #fff;
      border-radius: 6px;
      font-size: 12px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
      font-size: 12px;
    }
    table, th, td {
      border: 1px solid #333;
    }
    th, td {
      padding: 8px;
      text-align: left;
    }
    .notes {
      margin-top: 15px;
      font-size: 10px;
      line-height: 1.4;
    }
    .notes strong {
      display: block;
      margin-top: 8px;
    }
    .signature {
      margin-top: 30px;
      display: flex;
      justify-content: space-between;
      padding-bottom: 15px;
    }
    .signature div {
      width: 30%;
      text-align: center;
      border-top: 1px solid #333;
      padding-top: 8px;
      font-size: 10px;
    }
    .sort-buttons {
      margin-bottom: 15px;
    }
    .sort-buttons button {
      margin-right: 10px;
    }
    #productTable {
      margin-bottom: 20px;
    }
    #productTable th, #productTable td {
      padding: 10px;
    }
    .search-bar {
      margin-bottom: 15px;
    }
    .search-bar input {
      width: 300px;
      padding: 10px;
      border-radius: 6px;
      border: 1px solid #ccc;
      background-color: #e8f0fe;
    }
    .highlight {
      background-color: #ffff99;
    }
    .toast {
      position: fixed;
      top: 20px;
      right: 20px;
      padding: 10px 20px;
      border-radius: 6px;
      color: white;
      z-index: 1000;
      display: none;
    }
    .toast.success {
      background-color: #28a745;
    }
    .toast.error {
      background-color: #dc3545;
    }
    .loading-spinner {
      display: none;
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      border: 4px solid #f3f3f3;
      border-top: 4px solid #1a3c34;
      border-radius: 50%;
      width: 40px;
      height: 40px;
      animation: spin 1s linear infinite;
      z-index: 1000;
    }
    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    @media print {
      .no-print, .toast, .loading-spinner {
        display: none !important;
      }
      .invoice {
        display: none;
        width: 148mm; /* A5 width */
        height: 210mm; /* A5 height */
        margin: 0;
        padding: 10mm;
        box-sizing: border-box;
      }
      .invoice.print-visible {
        display: block !important;
        border: none;
        box-shadow: none;
      }
      body {
        margin: 0;
        padding: 0;
      }
      @page {
        size: A5;
        margin: 0;
      }
    }
    @media screen and (max-width: 600px) {
      .form-row {
        flex-direction: column;
      }
      .dealer-boxes {
        flex-direction: column;
      }
      .dealer-box {
        width: 100%;
      }
      button {
        width: 100%;
        margin: 5px 0;
      }
    }
  @media print { #statusSection { display:none !important; } }
</style>
</head>
<body>
  <div class="loading-spinner" id="loadingSpinner"></div>
  <div class="toast" id="toast"></div>
  <h2 class="no-print">ERP CHALLAN SYSTEM</h2>
  <div class="form-section no-print">
    <div class="form-row">
      <div>
        <label for="dealerName">Dealer Name</label>
        <input type="text" id="dealerName" list="dealerList" required aria-required="true" />
        <datalist id="dealerList"></datalist>
      </div>
      <div>
        <label for="subDealerName">Sub Dealer Name</label>
        <input type="text" id="subDealerName" list="subDealerList" required aria-required="true" />
        <datalist id="subDealerList"></datalist>
      </div>
    </div>
    <div class="form-row">
      <div>
        <label for="dealerAddress">Dealer Address</label>
        <input type="text" id="dealerAddress" required aria-required="true" />
      </div>
      <div>
        <label for="subDealerAddress">Sub Dealer Address</label>
        <input type="text" id="subDealerAddress" required aria-required="true" />
      </div>
    </div>
    <div class="form-row">
      <div>
        <label for="dealerMobile">Dealer Mobile</label>
        <input type="tel" id="dealerMobile" pattern="[0-9]{10}" required aria-required="true" />
      </div>
      <div>
        <label for="subDealerMobile">Sub Dealer Mobile</label>
        <input type="tel" id="subDealerMobile" pattern="[0-9]{10}" required aria-required="true" />
      </div>
    </div>
    <div class="form-row">
      <div>
        <label for="invoiceDate">Invoice Date</label>
        <input type="date" id="invoiceDate" required aria-required="true" />
      </div>
      <div>
        <label for="truckNo">Truck No</label>
        <input type="text" id="truckNo" required aria-required="true" />
      <div>
        <label for="orderType">Order Type</label>
        <select id="orderType" required>
          <option value="">Select Type</option>
          <option value="Party Order">Party Order</option>
          <option value="Dump">Dump</option>
        </select>
      </div>

      </div>
    </div>
    <div class="form-row">
      <div>
        <label for="wayBill">Way Bill No</label>
        <input type="text" id="wayBill" />
      </div>
      <div>
        <label for="miscCharges">Misc. Charges</label>
        <input type="number" id="miscCharges" step="0.01" min="0" />
      </div>
    </div>
    <div>
      <label>Products</label>
      <table id="productTable" role="grid">
        <thead>
          <tr>
            <th>Product Name</th>
            <th>Bags</th>
            <th>Metric Tons (MT)</th>
            <th>Action</th>
          </tr>
        </thead>
        <tbody id="productTableBody"></tbody>
      </table>
      <button type="button" onclick="addProductRow()">Add Product</button>
    </div>
    <div style="margin-top: 15px;">
      <strong>Total Bags: <span id="totalBags">0 Bags</span></strong><br>
      <strong>Total MT: <span id="totalMT">0.00 MT</span></strong>
    </div>
    <div style="margin-top: 15px;">
      <button type="button" onclick="saveData()">Save & Print</button>
      <button type="button" onclick="exportToExcel()">Export Summary to CSV</button>
      <button type="button" class="pdf-btn" onclick="exportInvoicesToPDF()">Export Invoices to PDF</button>
      <button type="button" class="pdf-btn" onclick="exportSummaryToPDF()">Export Summary to PDF</button>
      <button type="button" onclick="resetForm()">Reset Form</button>
      <button type="button" class="clear-data" onclick="clearData()">Clear All Data</button>
    </div>
  </div>
  <div id="summary" class="summary-section no-print">
    <h3>Saved Billing Challans Summary</h3>
    <div class="search-bar">
      <input type="text" id="searchInput" placeholder="Search by Dealer, Retailer, Mobile, or Challan No" aria-label="Search challans" />
    </div>
    <div class="sort-buttons">
      <button type="button" onclick="sortTable('challanNo')">Sort by Challan No</button>
      <button type="button" onclick="sortTable('invoiceDate')">Sort by Date</button>
      <button type="button" onclick="printSelected()">Print Selected</button>
    </div>
    <table id="summaryTable" role="grid">
      <thead>
        <tr>
          <th><input type="checkbox" id="selectAll" aria-label="Select all challans" /></th>
          <th>Challan No</th>
          <th>Date</th>
          <th>Dealer</th>
          <th>Dealer Mobile</th>
          <th>Retailer</th>
          <th>Retailer Mobile</th>
          <th>Truck</th>
          <th>Products</th>
          <th>Total Qty (Bags)</th>
          <th>Total MT</th>
          <th>Misc. Charges</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </div>
  <div id="invoices"></div>
  <script>
    // Initialize data with strict validation
    let dailyCounters = {};
    let challans = [];
// === RR Lock/Unlock & Persist ===
function lockRRValues() {
  const rr = {
    dap: parseFloat(document.getElementById("rr_dap")?.value || 0),
    mop: parseFloat(document.getElementById("rr_mop")?.value || 0),
    npk: parseFloat(document.getElementById("rr_npk")?.value || 0),
    ssp: parseFloat(document.getElementById("rr_ssp")?.value || 0),
    urea: parseFloat(document.getElementById("rr_urea")?.value || 0),
  };
  localStorage.setItem("rr_stock", JSON.stringify(rr));
  
  try {
    // Set fixed display cells from saved RR and make inputs readonly
    document.getElementById("rr_display_dap").innerText = (rr.dap||0).toFixed(2);
    document.getElementById("rr_display_mop").innerText = (rr.mop||0).toFixed(2);
    document.getElementById("rr_display_npk").innerText = (rr.npk||0).toFixed(2);
    document.getElementById("rr_display_ssp").innerText = (rr.ssp||0).toFixed(2);
    document.getElementById("rr_display_urea").innerText = (rr.urea||0).toFixed(2);
    ['dap','mop','npk','ssp','urea'].forEach(k => {
      const el = document.getElementById('rr_'+k);
      if (el) el.setAttribute('readonly','true');
    });
  } catch(e){ console.warn('RR display set error', e); }
  try { if (typeof updateStatusTable === 'function') updateStatusTable(); } catch(e) {}
["dap","mop","npk","ssp","urea"].forEach(k => {
    const el = document.getElementById("rr_"+k);
    if (el) el.setAttribute("readonly", true);
  });
  if (typeof updateStatusTable === "function") updateStatusTable();
}

function unlockRRValues() {
  localStorage.removeItem("rr_stock");
  ["dap","mop","npk","ssp","urea"].forEach(k => {
    const el = document.getElementById("rr_"+k);
    if (el) {
      el.removeAttribute("readonly");
      el.value = "";
    }
  });
  if (typeof updateStatusTable === "function") updateStatusTable();
}

// Load saved RR on page load
window.addEventListener("load", () => {
  try {
    const saved = localStorage.getItem("rr_stock");
    if (saved) {
      const rr = JSON.parse(saved);
      if (rr && typeof rr === "object") {
        (["dap","mop","npk","ssp","urea"]).forEach(k => {
          const el = document.getElementById("rr_"+k);
          if (el) { el.value = rr[k] ?? 0; el.setAttribute("readonly", true); }
        });
      }
    }
  } catch (e) { console.warn("RR load error", e); }
  if (typeof updateStatusTable === "function") updateStatusTable();
});

    let dealers = {};
    let subDealers = {};

    try {
      const storedDailyCounters = localStorage.getItem('dailyCounters');
      dailyCounters = storedDailyCounters ? JSON.parse(storedDailyCounters) : {};
      if (!dailyCounters || typeof dailyCounters !== 'object') {
        console.warn("Invalid dailyCounters data, resetting to empty object.");
        dailyCounters = {};
      }

      const storedChallans = localStorage.getItem('challans');
      challans = storedChallans
        ? JSON.parse(storedChallans)
        : [];
      if (!Array.isArray(challans)) {
        console.warn("Invalid challans data, resetting to empty array.");
        challans = [];
      } else {
        challans = challans.filter(c => c && c.challanNo && Array.isArray(c.products) && c.products.every(p => p.name && typeof p.bags === 'number' && typeof p.mt === 'string'));
      }

      const storedDealers = localStorage.getItem('dealers');
      dealers = storedDealers ? JSON.parse(storedDealers) : {};
      if (!dealers || typeof dealers !== 'object') {
        console.warn("Invalid dealers data, resetting to empty object.");
        dealers = {};
      }

      const storedSubDealers = localStorage.getItem('subDealers');
      subDealers = storedSubDealers ? JSON.parse(storedSubDealers) : {};
      if (!subDealers || typeof subDealers !== 'object') {
        console.warn("Invalid subDealers data, resetting to empty object.");
        subDealers = {};
      }
    } catch (e) {
      console.error("Error parsing localStorage data:", e.message);
      dailyCounters = {};
      challans = [];
      dealers = {};
      subDealers = {};
      localStorage.setItem('dailyCounters', JSON.stringify(dailyCounters));
      localStorage.setItem('challans', JSON.stringify(challans));
      localStorage.setItem('dealers', JSON.stringify(dealers));
      localStorage.setItem('subDealers', JSON.stringify(subDealers));
      showToast("Reset corrupted data. Please try again.", "error");
    }

    let editingChallanNo = null;
    const summaryTable = document.querySelector("#summaryTable tbody");
    const weightMap = {"INDORAMA MOP (50 KG)": 50};;

    // Utility Functions
    const showToast = (message, type = 'success') => {
      const toast = document.getElementById('toast');
      if (toast) {
        toast.textContent = message;
        toast.className = `toast ${type}`;
        toast.style.display = 'block';
        setTimeout(() => {
          toast.style.display = 'none';
        }, 3000);
      } else {
        console.warn("Toast element not found");
      }
    };

    const showSpinner = () => {
      const spinner = document.getElementById('loadingSpinner');
      if (spinner) spinner.style.display = 'block';
    };

    const hideSpinner = () => {
      const spinner = document.getElementById('loadingSpinner');
      if (spinner) spinner.style.display = 'none';
    };

    const sanitizeInput = (input, isNumeric = false) => {
      if (!input) return '';
      if (isNumeric) {
        return input.replace(/[^0-9]/g, '');
      }
      return input.replace(/[<>"'&]/g, '').toUpperCase();
    };

    // Highlight Search Matches
    const highlightText = (text, query) => {
      if (!query) return text;
      const regex = new RegExp(`(${query})`, 'gi');
      return text.replace(regex, '<span class="highlight">$1</span>');
    };

    // Product Row Management
    const calculateMT = (product, bags) => {
      return product && bags > 0 ? ((bags * weightMap[product]) / 1000).toFixed(2) : '0.00';
    };

    const updateTotals = () => {
      const rows = document.querySelectorAll("#productTableBody tr");
      let totalMT = 0;
      let totalBags = 0;
      rows.forEach(row => {
        const product = row.querySelector(".product-select")?.value;
        const bags = parseInt(row.querySelector(".bags-input")?.value) || 0;
        totalMT += parseFloat(calculateMT(product, bags));
        totalBags += bags;
      });
      const totalMTElement = document.getElementById("totalMT");
      const totalBagsElement = document.getElementById("totalBags");
      if (totalMTElement) {
        totalMTElement.textContent = `${totalMT.toFixed(2)} MT`;
      }
      if (totalBagsElement) {
        totalBagsElement.textContent = `${totalBags} Bags`;
      }
    };

    const addProductRow = (product = '', bags = '', mt = '') => {
      const tbody = document.getElementById("productTableBody");
      if (!tbody) return;
      const row = document.createElement("tr");
      row.innerHTML = `
        <td>
          <select class="product-select" required aria-required="true">
            <option value="">Select Product</option>
            <option ${product === "INDORAMA MOP (50 KG)" ? "selected" : ""}>INDORAMA MOP (50 KG)</option>
          </select>
        </td>
        <td><input type="number" class="bags-input" value="${bags}" min="1" required aria-required="true" /></td>
        <td><input type="text" class="mt-input" value="${mt ? mt + ' MT' : ''}" readonly /></td>
        <td><button type="button" class="remove-product" aria-label="Remove product">Remove</button></td>
      `;
      tbody.appendChild(row);
      row.querySelector(".product-select")?.addEventListener('change', updateMT);
      row.querySelector(".bags-input")?.addEventListener('input', updateMT);
      row.querySelector(".remove-product")?.addEventListener('click', () => removeProductRow(row));
      updateTotals();
    };

    const updateMT = (event) => {
      const row = event.target.closest("tr");
      if (!row) return;
      const product = row.querySelector(".product-select")?.value;
      const bagsInput = row.querySelector(".bags-input");
      let bags = bagsInput?.value.trim();

      if (!bagsInput) return;
      if (!/^\d+$/.test(bags)) {
        showToast("Quantity (Bags) must be a positive number!", "error");
        bagsInput.value = '';
        bags = 0;
      } else {
        bags = parseInt(bags);
        if (bags < 0) {
          showToast("Quantity (Bags) cannot be negative!", "error");
          bagsInput.value = 0;
          bags = 0;
        }
      }

      const mt = calculateMT(product, bags);
      const mtInput = row.querySelector(".mt-input");
      if (mtInput) mtInput.value = mt ? `${mt} MT` : '';
      updateTotals();
    };

    const removeProductRow = (row) => {
      if (document.querySelectorAll("#productTableBody tr").length > 1) {
        row.remove();
        updateTotals();
      } else {
        showToast("At least one product is required!", "error");
      }
    };

    // Challan Management
    const getChallanNo = (date) => {
      const dateStr = date.split('-').reverse().join('');
      dailyCounters[dateStr] = dailyCounters[dateStr] || 0;
      dailyCounters[dateStr]++;
      const challanNo = `${dateStr}-${dailyCounters[dateStr].toString().padStart(4, '0')}`;
      localStorage.setItem('dailyCounters', JSON.stringify(dailyCounters));
      return challanNo;
    };

    const updateDatalists = () => {
      const dealerList = document.getElementById("dealerList");
      const subDealerList = document.getElementById("subDealerList");
      if (!dealerList || !subDealerList) return;
      dealerList.innerHTML = '';
      subDealerList.innerHTML = '';
      Object.keys(dealers).forEach(name => {
        const option = document.createElement("option");
        option.value = name;
        dealerList.appendChild(option);
      });
      Object.keys(subDealers).forEach(name => {
        const option = document.createElement("option");
        option.value = name;
        subDealerList.appendChild(option);
      });
    };

    const renderInvoice = (challan, copy) => {
      if (!challan || !Array.isArray(challan.products)) {
        console.warn(`Invalid challan for rendering invoice: ${JSON.stringify(challan)}`);
        return null;
      }
      const invoiceDiv = document.createElement("div");
      const invoiceId = `invoice-${challan.challanNo}-${copy.name.replace(/\//g, '-')}`;
      invoiceDiv.id = invoiceId;
      invoiceDiv.className = `invoice ${copy.class}`;
      let productRows = '';
      challan.products.forEach((product, index) => {
        productRows += `
          <tr>
            <td>${index + 1}</td>
            <td><strong>${product.name}</strong></td>
            <td><strong>${product.bags} Bags</strong></td>
            <td><strong>${product.mt} MT</strong></td>
          </tr>`;
      });
      invoiceDiv.innerHTML = `
        <h3>${copy.name}</h3>
        <div class="header">
          <div class="company">INDORAMA INDIA PVT. LTD.</div>
          BRANCH OFFICE - Plot No 622/A, Sahid Nagar, Bhubaneswar - 751007, Odisha
        </div>
        <div class="header">
          GSTIN : 21AAECI6388L1ZH<br>Authorised H&T : M/s. Agro Enterprises, Balasore - 756001
        </div>
        <div class="challan-info">
          <span><strong>Challan No: ${challan.challanNo}</strong></span>
          <span><strong>Date: ${challan.invoiceDate}</strong></span>
        </div>
        <div class="dealer-boxes">
          <div class="dealer-box">
            <strong>Bill To:</strong><br>${challan.dealer}<br>${challan.dealerAddr}<br><strong>Mobile: ${challan.dealerMobile || ''}</strong>
          </div>
          <div class="dealer-box">
            <strong>Ship To:</strong><br>${challan.subDealer}<br>${challan.subDealerAddr}<br><strong>Mobile: ${challan.subDealerMobile || ''}</strong>
          </div>
        </div>
        <table>
          <tr><th>Truck No</th><td colspan="3">${challan.truck}</td></tr>
          ${challan.wayBill ? `<tr><th>Way Bill No</th><td colspan="3">${challan.wayBill}</td></tr>` : ''}
          <tr><th>S.No</th><th>Product</th><th>Quantity (Bags)</th><th>Quantity (MT)</th></tr>
          ${productRows}
          <tr><th>Misc. Charges</th><td colspan="3">₹${(challan.miscCharges || 0).toFixed(2)}</td></tr>
        </table>
        <div class="notes">
          <strong>Terms & Conditions:</strong><br>
          1. Goods once sold will not be taken back.<br>
          2. Safe transportation is the responsibility of the vehicle owner/transporter.<br>
          <strong>RECEIVED THE MATERIAL IN GOOD & SOUND CONDITION. AGREE TO PAY FOR ANY DAMAGE/SHORTAGE INCURRED IN TRANSIT.</strong>
        </div>
        <div class="signature">
          <div>AUTHORISED SIGNATURE</div>
          <div>DRIVER/TRANSPORTER SIGNATURE</div>
          <div>RECEIVER SIGNATURE</div>
        </div>
      `;
      invoiceDiv.innerHTML += `<p style='margin-top:15px;font-style:italic;'>Your consignment has been dispatched. Kindly confirm once it is received.<br><br>Thank you for your cooperation.</p>`;
    return invoiceDiv;
    };

    const loadChallans = (filter = '') => {
      return new Promise((resolve, reject) => {
        try {
          if (!summaryTable) {
            throw new Error("Summary table not found");
          }
          summaryTable.innerHTML = '';
          const invoicesDiv = document.getElementById('invoices');
          if (invoicesDiv) invoicesDiv.innerHTML = '';

          const filteredChallans = filter
            ? challans.filter(c => c && c.challanNo && (
                c.challanNo.toLowerCase().includes(filter) ||
                (c.dealer || '').toLowerCase().includes(filter) ||
                (c.subDealer || '').toLowerCase().includes(filter) ||
                (c.dealerMobile || '').toLowerCase().includes(filter) ||
                (c.subDealerMobile || '').toLowerCase().includes(filter)
              ))
            : challans.filter(c => c && c.challanNo);

          const copies = [
            { name: "TRANSPORTER COPY", class: "transporter" },
            { name: "DEALER/RETAILER COPY", class: "dealer" },
            { name: "C&F COPY", class: "cf" }
          ];

          filteredChallans.forEach(challan => {
            if (!challan || !Array.isArray(challan.products)) {
              console.warn(`Skipping invalid challan: ${JSON.stringify(challan)}`);
              return;
            }
            copies.forEach(copy => {
              const invoiceDiv = renderInvoice(challan, copy);
              if (invoiceDiv && invoicesDiv) {
                invoicesDiv.appendChild(invoiceDiv);
              }
            });
            const row = summaryTable.insertRow();
            const selectCell = row.insertCell(0);
            selectCell.innerHTML = `<input type="checkbox" class="select-challan" data-challan="${challan.challanNo}" aria-label="Select challan ${challan.challanNo}" />`;
            row.insertCell(1).innerHTML = highlightText(challan.challanNo || '', filter);
            row.insertCell(2).innerHTML = highlightText(challan.invoiceDate || '', filter);
            row.insertCell(3).innerHTML = highlightText(challan.dealer || '', filter);
            row.insertCell(4).innerHTML = highlightText(challan.dealerMobile || '', filter);
            row.insertCell(5).innerHTML = highlightText(challan.subDealer || '', filter);
            row.insertCell(6).innerHTML = highlightText(challan.subDealerMobile || '', filter);
            row.insertCell(7).innerHTML = highlightText(challan.truck || '', filter);
            row.insertCell(8).innerHTML = highlightText(Array.isArray(challan.products) ? challan.products.map(p => p.name || '').join(', ') : '', filter);
            row.insertCell(9).innerText = Array.isArray(challan.products) ? challan.products.reduce((sum, p) => sum + (p.bags || 0), 0) : 0;
            row.insertCell(10).innerText = Array.isArray(challan.products) ? challan.products.reduce((sum, p) => sum + parseFloat(p.mt || 0), 0).toFixed(2) : '0.00';
            row.insertCell(11).innerText = `₹${(challan.miscCharges || 0).toFixed(2)}`;
            const actionsCell = row.insertCell(12);
            const printBtn = document.createElement("button");
            printBtn.textContent = "Print";
            printBtn.setAttribute('aria-label', `Print challan ${challan.challanNo}`);
            printBtn.addEventListener('click', () => printChallan(challan.challanNo));
            const editBtn = document.createElement("button");
            editBtn.textContent = "Edit";
            editBtn.className = "edit-btn";
            editBtn.setAttribute('aria-label', `Edit challan ${challan.challanNo}`);
            editBtn.addEventListener('click', () => {
              editingChallanNo = challan.challanNo;
              const dealerNameInput = document.getElementById("dealerName");
              const subDealerNameInput = document.getElementById("subDealerName");
              const dealerAddressInput = document.getElementById("dealerAddress");
              const subDealerAddressInput = document.getElementById("subDealerAddress");
              const dealerMobileInput = document.getElementById("dealerMobile");
              const subDealerMobileInput = document.getElementById("subDealerMobile");
              const invoiceDateInput = document.getElementById("invoiceDate");
              const truckNoInput = document.getElementById("truckNo");
              const wayBillInput = document.getElementById("wayBill");
              const miscChargesInput = document.getElementById("miscCharges");
              const productTableBody = document.getElementById("productTableBody");

              if (dealerNameInput) dealerNameInput.value = challan.dealer || '';
              if (subDealerNameInput) subDealerNameInput.value = challan.subDealer || '';
              if (dealerAddressInput) dealerAddressInput.value = challan.dealerAddr || '';
              if (subDealerAddressInput) subDealerAddressInput.value = challan.subDealerAddr || '';
              if (dealerMobileInput) dealerMobileInput.value = challan.dealerMobile || '';
              if (subDealerMobileInput) subDealerMobileInput.value = challan.subDealerMobile || '';
              if (invoiceDateInput) invoiceDateInput.value = challan.invoiceDate || '';
              if (truckNoInput) truckNoInput.value = challan.truck || '';
              if (wayBillInput) wayBillInput.value = challan.wayBill || '';
              if (miscChargesInput) miscChargesInput.value = challan.miscCharges || 0;
              if (productTableBody) {
                productTableBody.innerHTML = '';
                if (Array.isArray(challan.products)) {
                  challan.products.forEach(p => addProductRow(p.name, p.bags, p.mt));
                } else {
                  addProductRow();
                }
              }
              showToast("Editing challan: " + challan.challanNo);
            });
            const deleteBtn = document.createElement("button");
            deleteBtn.textContent = "Delete";
            deleteBtn.className = "delete-btn";
            deleteBtn.setAttribute('aria-label', `Delete challan ${challan.challanNo}`);
            deleteBtn.addEventListener('click', () => {
              if (confirm(`Are you sure you want to delete challan ${challan.challanNo}?`)) {
                challans = challans.filter(c => c && c.challanNo !== challan.challanNo);
                localStorage.setItem('challans', JSON.stringify(challans));
                loadChallans().then(() => {
                  showToast("Challan deleted successfully!");
                }).catch(error => {
                  showToast("Error deleting challan: " + error.message, "error");
                });
              }
            });
            const dealerWhatsappBtn = document.createElement("button");
    dealerWhatsappBtn.textContent = "Dealer WhatsApp";
    dealerWhatsappBtn.className = "whatsapp-btn";
    dealerWhatsappBtn.addEventListener('click', () => {
      if (!challan.dealerMobile) { showToast("No dealer mobile!", "error"); return; }
      const productDetails = (Array.isArray(challan.products) ? challan.products : []).map(p => {
        const bags = p.bags || 0;
        const mt = (p.mt !== undefined && p.mt !== null && !isNaN(parseFloat(p.mt))) ? parseFloat(p.mt) : (bags/20);
        return `${p.name}: ${bags} Bags (${mt.toFixed(2)} MT)`;
      }).join("%0A");
      const totalBags = (Array.isArray(challan.products) ? challan.products : []).reduce((s,p)=>s+(p.bags||0),0);
      const totalMT = (Array.isArray(challan.products) ? challan.products : []).reduce((s,p)=>s+((p.mt!==undefined && p.mt!==null && !isNaN(parseFloat(p.mt)))?parseFloat(p.mt):(p.bags||0)/20),0).toFixed(2);
      const msg = `Mosaic Challan%0AChallan No: ${challan.challanNo}%0ADate: ${challan.invoiceDate}%0ADealer: ${challan.dealer}%0ASub-Dealer: ${challan.subDealer}%0A%0AProducts:%0A${productDetails}%0A%0ATotal: ${totalBags} Bags (${totalMT} MT)%0A%0AYour consignment has been dispatched. Kindly confirm once it is received.%0A%0AThank you for your cooperation.`;
      window.open(`https://wa.me/91${challan.dealerMobile}?text=${msg}`, "_blank");
    });

    const subDealerWhatsappBtn = document.createElement("button");
    subDealerWhatsappBtn.textContent = "Sub Dealer WhatsApp";
    subDealerWhatsappBtn.className = "whatsapp-btn";
    subDealerWhatsappBtn.addEventListener('click', () => {
      if (!challan.subDealerMobile) { showToast("No sub-dealer mobile!", "error"); return; }
      const productDetails = (Array.isArray(challan.products) ? challan.products : []).map(p => {
        const bags = p.bags || 0;
        const mt = (p.mt !== undefined && p.mt !== null && !isNaN(parseFloat(p.mt))) ? parseFloat(p.mt) : (bags/20);
        return `${p.name}: ${bags} Bags (${mt.toFixed(2)} MT)`;
      }).join("%0A");
      const totalBags = (Array.isArray(challan.products) ? challan.products : []).reduce((s,p)=>s+(p.bags||0),0);
      const totalMT = (Array.isArray(challan.products) ? challan.products : []).reduce((s,p)=>s+((p.mt!==undefined && p.mt!==null && !isNaN(parseFloat(p.mt)))?parseFloat(p.mt):(p.bags||0)/20),0).toFixed(2);
      const msg = `Mosaic Challan%0AChallan No: ${challan.challanNo}%0ADate: ${challan.invoiceDate}%0ASub-Dealer: ${challan.subDealer}%0ADealer: ${challan.dealer}%0A%0AProducts:%0A${productDetails}%0A%0ATotal: ${totalBags} Bags (${totalMT} MT)%0A%0AYour consignment has been dispatched. Kindly confirm once it is received.%0A%0AThank you for your cooperation.`;
      window.open(`https://wa.me/91${challan.subDealerMobile}?text=${msg}`, "_blank");
    });

    actionsCell.append(printBtn, editBtn, deleteBtn, dealerWhatsappBtn, subDealerWhatsappBtn);
          });
          updateDatalists();
          updateStatusTable();
          resolve();
        } catch (error) {
          console.error("Error in loadChallans:", error);
          showToast("Error loading challans: " + error.message, "error");
          reject(error);
        }
      });
    };

    const printChallan = (challanNo) => {
      try {
        showSpinner();
        const toast = document.getElementById('toast');
        if (toast) toast.style.display = 'none';
        const invoices = document.querySelectorAll('.invoice');
        if (!invoices || invoices.length === 0) {
          showToast("No invoices found to print!", "error");
          hideSpinner();
          return;
        }
        invoices.forEach(inv => inv.classList.remove('print-visible'));
        const copies = ["TRANSPORTER COPY", "DEALER/RETAILER COPY", "C&F COPY"];
        let hasValidInvoice = false;
        copies.forEach(copy => {
          const invoiceId = `invoice-${challanNo}-${copy.replace(/\//g, '-')}`;
          const invoice = document.getElementById(invoiceId);
          if (invoice) {
            invoice.classList.add('print-visible');
            hasValidInvoice = true;
          } else {
            console.warn(`Invoice not found: ${invoiceId}`);
          }
        });
        if (!hasValidInvoice) {
          showToast(`No invoices found for challan ${challanNo}!`, "error");
          hideSpinner();
          return;
        }
        setTimeout(() => {
          window.print();
          setTimeout(() => {
            invoices.forEach(inv => inv.classList.remove('print-visible'));
            hideSpinner();
          }, 1000);
        }, 1000);
      } catch (error) {
        console.error("Error in printChallan:", error);
        showToast("Error printing challan: " + error.message, "error");
        hideSpinner();
      }
    };

    const saveData = () => {
      try {
        showSpinner();
        const dealer = sanitizeInput(document.getElementById("dealerName")?.value.trim());
        const subDealer = sanitizeInput(document.getElementById("subDealerName")?.value.trim());
        const dealerAddr = sanitizeInput(document.getElementById("dealerAddress")?.value.trim());
        const subDealerAddr = sanitizeInput(document.getElementById("subDealerAddress")?.value.trim());
        const dealerMobile = sanitizeInput(document.getElementById("dealerMobile")?.value.trim(), true);
        const subDealerMobile = sanitizeInput(document.getElementById("subDealerMobile")?.value.trim(), true);
        const invoiceDate = document.getElementById("invoiceDate")?.value;
        const truck = sanitizeInput(document.getElementById("truckNo")?.value.trim());
        let wayBill = document.getElementById("wayBill")?.value.trim();
        const miscCharges = parseFloat(document.getElementById("miscCharges")?.value) || 0;

        if (wayBill && !/^\d+$/.test(wayBill)) {
          showToast("Way Bill No must contain only numbers!", "error");
          const wayBillInput = document.getElementById("wayBill");
          if (wayBillInput) wayBillInput.value = '';
          hideSpinner();
          return;
        }
        wayBill = sanitizeInput(wayBill, true);

        if (dealerMobile && !/^\d{10}$/.test(dealerMobile)) {
          showToast("Dealer Mobile must be a 10-digit number!", "error");
          const dealerMobileInput = document.getElementById("dealerMobile");
          if (dealerMobileInput) dealerMobileInput.value = '';
          hideSpinner();
          return;
        }

        if (subDealerMobile && !/^\d{10}$/.test(subDealerMobile)) {
          showToast("Sub-Dealer Mobile must be a 10-digit number!", "error");
          const subDealerMobileInput = document.getElementById("subDealerMobile");
          if (subDealerMobileInput) subDealerMobileInput.value = '';
          hideSpinner();
          return;
        }

        const rows = document.querySelectorAll("#productTableBody tr");
        const products = [];
        for (let row of rows) {
          const product = row.querySelector(".product-select")?.value;
          const bagsInput = row.querySelector(".bags-input");
          let bags = bagsInput?.value.trim();

          if (!/^\d+$/.test(bags)) {
            showToast("Quantity (Bags) must be a positive number!", "error");
            if (bagsInput) bagsInput.value = '';
            hideSpinner();
            return;
          }
          bags = parseInt(bags);
          if (bags <= 0) {
            showToast("Quantity (Bags) must be greater than 0!", "error");
            if (bagsInput) bagsInput.value = '';
            hideSpinner();
            return;
          }

          const mt = calculateMT(product, bags);
          if (!product) {
            showToast("Please select a product!", "error");
            hideSpinner();
            return;
          }
          products.push({ name: product, bags, mt });
        }

        if (!dealer || !subDealer || !dealerAddr || !subDealerAddr || !dealerMobile || !subDealerMobile || !invoiceDate || !truck || products.length === 0) {
          showToast("Please fill all required fields!", "error");
          hideSpinner();
          return;
        }
        if (!/^\d{4}-\d{2}-\d{2}$/.test(invoiceDate)) {
          showToast("Invalid date format!", "error");
          hideSpinner();
          return;
        }

        dealers[dealer] = { address: dealerAddr, mobile: dealerMobile };
        subDealers[subDealer] = { address: subDealerAddr, mobile: subDealerMobile };
        localStorage.setItem('dealers', JSON.stringify(dealers));
        localStorage.setItem('subDealers', JSON.stringify(subDealers));

        const challanNo = editingChallanNo || getChallanNo(invoiceDate);
        if (!editingChallanNo && challans.some(c => c && c.challanNo === challanNo)) {
          showToast("Challan number already exists!", "error");
          hideSpinner();
          return;
        }

        const challanData = {
          challanNo,
          dealer,
          subDealer,
          dealerAddr,
          subDealerAddr,
          dealerMobile,
          subDealerMobile,
          invoiceDate,
          truck,
          wayBill,
          products,
          miscCharges
        };

        if (editingChallanNo) {
          const index = challans.findIndex(c => c && c.challanNo === editingChallanNo);
          if (index !== -1) {
            challans[index] = challanData;
            showToast("Challan updated successfully!");
          } else {
            showToast("Challan not found for editing!", "error");
            hideSpinner();
            return;
          }
          editingChallanNo = null;
        } else {
          challans.push(challanData);
          showToast("Challan saved successfully!");
        }

        localStorage.setItem('challans', JSON.stringify(challans));
        loadChallans().then(() => {
          setTimeout(() => {
            printChallan(challanNo);
            resetForm();
          }, 500);
        }).catch(error => {
          console.error("Error loading challans in saveData:", error);
          showToast("Error loading challans: " + error.message, "error");
          hideSpinner();
        });
      } catch (error) {
        console.error("Error in saveData:", error);
        showToast("Error saving challan: " + error.message, "error");
        hideSpinner();
      }
    };

    const resetForm = () => {
      document.querySelectorAll("input:not([type=checkbox])").forEach(input => input.value = "");
      const productTableBody = document.getElementById("productTableBody");
      if (productTableBody) {
        productTableBody.innerHTML = '';
        addProductRow();
      }
      editingChallanNo = null;
      showToast("Form reset successfully!");
    };

    const printSelected = () => {
      try {
        const selectedCheckboxes = document.querySelectorAll('.select-challan:checked');
        if (selectedCheckboxes.length === 0) {
          showToast("Please select at least one challan to print!", "error");
          return;
        }
        showSpinner();
        const toast = document.getElementById('toast');
        if (toast) toast.style.display = 'none';
        const invoices = document.querySelectorAll('.invoice');
        if (!invoices || invoices.length === 0) {
          showToast("No invoices found to print!", "error");
          hideSpinner();
          return;
        }
        invoices.forEach(inv => inv.classList.remove('print-visible'));
        let hasValidInvoice = false;
        selectedCheckboxes.forEach(checkbox => {
          const challanNo = checkbox.getAttribute('data-challan');
          const copies = ["TRANSPORTER COPY", "DEALER/RETAILER COPY", "C&F COPY"];
          copies.forEach(copy => {
            const invoiceId = `invoice-${challanNo}-${copy.replace(/\//g, '-')}`;
            const invoice = document.getElementById(invoiceId);
            if (invoice) {
              invoice.classList.add('print-visible');
              hasValidInvoice = true;
            }
          });
        });
        if (!hasValidInvoice) {
          showToast("No valid invoices found for selected challans!", "error");
          hideSpinner();
          return;
        }
        setTimeout(() => {
          window.print();
          setTimeout(() => {
            invoices.forEach(inv => inv.classList.remove('print-visible'));
            hideSpinner();
          }, 1000);
        }, 1000);
      } catch (error) {
        console.error("Error in printSelected:", error);
        showToast("Error printing selected challans: " + error.message, "error");
        hideSpinner();
      }
    };

    const escapeCSVField = (field) => {
      if (typeof field !== 'string') field = String(field);
      if (field.includes(',') || field.includes('"') || field.includes('\n')) {
        return `"${field.replace(/"/g, '""')}"`;
      }
      return field;
    };

    const exportToExcel = () => {
      try {
        let csv = "Challan No,Date,Order Type,Dealer,Dealer Address,Dealer Mobile,Retailer,Retailer Address,Retailer Mobile,Truck,Way Bill No,Products,Total Qty (Bags),Total MT,Misc. Charges\n";
        for (let challan of challans) {
          if (!challan || !Array.isArray(challan.products)) {
            console.warn(`Skipping invalid challan in exportToExcel: ${JSON.stringify(challan)}`);
            continue;
          }
          const productDetails = challan.products.map(p => `${escapeCSVField(p.name)} (${p.bags} Bags, ${p.mt} MT)`).join('; ');
          const cols = [
            escapeCSVField(challan.challanNo || ''),
            escapeCSVField(challan.invoiceDate || ''),
            escapeCSVField(challan.orderType || '' || ''),
            escapeCSVField(challan.dealer || ''),
            escapeCSVField(challan.dealerAddr || ''),
            escapeCSVField(challan.dealerMobile || ''),
            escapeCSVField(challan.subDealer || ''),
            escapeCSVField(challan.subDealerAddr || ''),
            escapeCSVField(challan.subDealerMobile || ''),
            escapeCSVField(challan.truck || ''),
            escapeCSVField(challan.wayBill || ''),
            escapeCSVField(productDetails),
            challan.products.reduce((sum, p) => sum + (p.bags || 0), 0),
            challan.products.reduce((sum, p) => sum + parseFloat(p.mt || 0), 0).toFixed(2),
            `₹${(challan.miscCharges || 0).toFixed(2)}`
          ];
          csv += cols.join(",") + "\n";
        }
        const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = `billing_challan_summary_${new Date().toISOString().slice(0, 10)}.csv`;
        a.click();
        URL.revokeObjectURL(url);
        showToast("Summary exported to CSV!");
      } catch (error) {
        console.error("Error in exportToExcel:", error);
        showToast("Error exporting to CSV: " + error.message, "error");
      }
    };

    const exportInvoicesToPDF = () => {
      try {
        const selectedCheckboxes = document.querySelectorAll('.select-challan:checked');
        if (selectedCheckboxes.length === 0) {
          showToast("Please select at least one challan to export!", "error");
          return;
        }
        showSpinner();
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF({ unit: 'mm', format: 'a4' }); // A4 size (210mm x 297mm)
        let yOffset = 10;

        selectedCheckboxes.forEach((checkbox, idx) => {
          const challanNo = checkbox.getAttribute('data-challan');
          const challan = challans.find(c => c && c.challanNo === challanNo);
          if (!challan || !Array.isArray(challan.products)) {
            console.warn(`Skipping invalid challan in exportInvoicesToPDF: ${JSON.stringify(challan)}`);
            return;
          }
          const copies = ["TRANSPORTER COPY", "DEALER/RETAILER COPY", "C&F COPY"];
          copies.forEach((copy, index) => {
            // Check if content will exceed page height, add new page if needed
            if (yOffset > 260) {
              doc.addPage();
              yOffset = 10;
            }

            // Header
            doc.setFontSize(12);
            doc.text(copy, 105, yOffset, { align: 'center' });
            yOffset += 6;
            doc.setFontSize(14);
            doc.text("INDORAMA INDIA PVT. LTD.", 105, yOffset, { align: 'center' });
            yOffset += 5;
            doc.setFontSize(8);
            doc.text("BRANCH OFFICE - Plot No 622/A, Sahid Nagar, Bhubaneswar - 751007, Odisha", 105, yOffset, { align: 'center', maxWidth: 180 });
            yOffset += 4;
            doc.text("GSTIN : 21AAECI6388L1ZH<br>Authorised H&T : M/s. Agro Enterprises, Balasore - 756001", 105, yOffset, { align: 'center', maxWidth: 180 });
            yOffset += 6;

            // Challan Info
            doc.setFontSize(10);
            doc.text(`Challan No: ${challan.challanNo}`, 10, yOffset);
            doc.text(`Date: ${challan.invoiceDate}`, 190, yOffset, { align: 'right' });
            yOffset += 8;

            // Dealer and Sub-Dealer Info
            doc.text("Bill To:", 10, yOffset);
            doc.text(challan.dealer, 10, yOffset + 4);
            doc.text(challan.dealerAddr, 10, yOffset + 8, { maxWidth: 85 });
            doc.text(`Mobile: ${challan.dealerMobile || ''}`, 10, yOffset + 16);
            doc.text("Ship To:", 105, yOffset);
            doc.text(challan.subDealer, 105, yOffset + 4);
            doc.text(challan.subDealerAddr, 105, yOffset + 8, { maxWidth: 85 });
            doc.text(`Mobile: ${challan.subDealerMobile || ''}`, 105, yOffset + 16);
            yOffset += 24;

            // Product Table
            const productBody = [];
            productBody.push(['', 'Truck No', '', challan.truck || '']);
            if (challan.wayBill) {
              productBody.push(['', 'Way Bill No', '', challan.wayBill]);
            }
            challan.products.forEach((p, index) => {
              productBody.push([index + 1, p.name || '', `${p.bags || 0} Bags`, `${p.mt || 0} MT`]);
            });
            productBody.push(['', 'Misc. Charges', '', `₹${(challan.miscCharges || 0).toFixed(2)}`]);

            doc.autoTable({
              startY: yOffset,
              head: [['S.No', 'Field', 'Quantity (Bags)', 'Quantity (MT)']],
              body: productBody,
              margin: { left: 10, right: 10 },
              styles: { fontSize: 8, cellPadding: 2, overflow: 'linebreak' },
              headStyles: { fillColor: [26, 60, 52], textColor: [255, 255, 255], fontStyle: 'bold' },
              alternateRowStyles: { fillColor: [240, 240, 240] },
              columnStyles: {
                0: { cellWidth: 15 },
                1: { cellWidth: 105 },
                2: { cellWidth: 35 },
                3: { cellWidth: 35 }
              }
            });
            yOffset = doc.lastAutoTable.finalY + 8;

            // Notes
            doc.setFontSize(8);
            doc.text("Terms & Conditions:", 10, yOffset);
            yOffset += 4;
            doc.text("1. Goods once sold will not be taken back.", 10, yOffset, { maxWidth: 180 });
            yOffset += 4;
            doc.text("2. Safe transportation is the responsibility of the vehicle owner/transporter.", 10, yOffset, { maxWidth: 180 });
            yOffset += 4;
            doc.text("RECEIVED THE MATERIAL IN GOOD & SOUND CONDITION.", 10, yOffset, { maxWidth: 180 });
            yOffset += 4;
            doc.text("AGREE TO PAY FOR ANY DAMAGE/SHORTAGE INCURRED IN TRANSIT.", 10, yOffset, { maxWidth: 180 });
            yOffset += 12;

            // Signatures
            doc.text("AUTHORISED SIGNATURE", 10, yOffset);
            doc.text("DRIVER/TRANSPORTER SIGNATURE", 70, yOffset);
            doc.text("RECEIVER SIGNATURE", 130, yOffset);
            yOffset += 15;

            // Add page break for next copy or challan
            if (index < copies.length - 1 || idx < selectedCheckboxes.length - 1) {
              doc.addPage();
              yOffset = 10;
            }
          });
        });

        doc.save(`invoices_${new Date().toISOString().slice(0, 10)}.pdf`);
        showToast("Invoices exported to PDF!");
        hideSpinner();
      } catch (error) {
        console.error("Error in exportInvoicesToPDF:", error);
        showToast("Error exporting to PDF: " + error.message, "error");
        hideSpinner();
      }
    };

    const exportSummaryToPDF = () => {
      try {
        showSpinner();
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF({ unit: 'mm', format: 'a4' }); // A4 size (210mm x 297mm)
        doc.setFontSize(14);
        doc.text("Saved Billing Challans Summary", 105, 10, { align: 'center' });

        const tableData = challans.filter(c => c && Array.isArray(c.products)).map(challan => [
          challan.challanNo || '',
          challan.invoiceDate || '',
          challan.dealer || '',
          challan.dealerAddr || '',
          challan.dealerMobile || '',
          challan.subDealer || '',
          challan.subDealerAddr || '',
          challan.subDealerMobile || '',
          challan.truck || '',
          challan.wayBill || '',
          challan.products.map(p => `${p.name} (${p.bags} Bags, ${p.mt} MT)`).join(', '),
          challan.products.reduce((sum, p) => sum + (p.bags || 0), 0),
          challan.products.reduce((sum, p) => sum + parseFloat(p.mt || 0), 0).toFixed(2),
          `₹${(challan.miscCharges || 0).toFixed(2)}`
        ]);

        doc.autoTable({
          startY: 20,
          head: [['Challan No', 'Date', 'Dealer', 'Dealer Address', 'Dealer Mobile', 'Retailer', 'Retailer Address', 'Retailer Mobile', 'Truck', 'Way Bill', 'Products', 'Total Bags', 'Total MT', 'Misc. Charges']],
          body: tableData,
          margin: { left: 10, right: 10 },
          styles: { fontSize: 7, cellPadding: 2, overflow: 'linebreak' },
          headStyles: { fillColor: [26, 60, 52], textColor: [255, 255, 255], fontStyle: 'bold' },
          alternateRowStyles: { fillColor: [240, 240, 240] },
          columnStyles: {
            0: { cellWidth: 15 },
            1: { cellWidth: 12 },
            2: { cellWidth: 15 },
            3: { cellWidth: 20 },
            4: { cellWidth: 12 },
            5: { cellWidth: 15 },
            6: { cellWidth: 20 },
            7: { cellWidth: 12 },
            8: { cellWidth: 12 },
            9: { cellWidth: 12 },
            10: { cellWidth: 25 },
            11: { cellWidth: 12 },
            12: { cellWidth: 12 },
            13: { cellWidth: 12 }
          }
        });

        doc.save(`challan_summary_${new Date().toISOString().slice(0, 10)}.pdf`);
        showToast("Summary exported to PDF!");
        hideSpinner();
      } catch (error) {
        console.error("Error in exportSummaryToPDF:", error);
        showToast("Error exporting summary to PDF: " + error.message, "error");
        hideSpinner();
      }
    };

    const sortTable = (key) => {
      try {
        challans.sort((a, b) => {
          if (!a || !b) return 0;
          if (key === 'challanNo') {
            return (a.challanNo || '').localeCompare(b.challanNo || '');
          } else if (key === 'invoiceDate') {
            return new Date(a.invoiceDate || '1970-01-01') - new Date(b.invoiceDate || '1970-01-01');
          }
          return 0;
        });
        loadChallans().then(() => {
          showToast("Table sorted successfully!");
        }).catch(error => {
          console.error("Error sorting table:", error);
          showToast("Error sorting table: " + error.message, "error");
        });
      } catch (error) {
        console.error("Error in sortTable:", error);
        showToast("Error sorting table: " + error.message, "error");
      }
    };

    const clearData = () => {
      if (confirm("Are you sure you want to clear all saved challans and dealer data?")) {
        try {
          challans = [];
          dealers = {};
          subDealers = {};
          dailyCounters = {};
          localStorage.clear();
          loadChallans().then(() => {
            resetForm();
            showToast("All data cleared successfully!");
          }).catch(error => {
            console.error("Error clearing data:", error);
            showToast("Error clearing data: " + error.message, "error");
          });
        } catch (error) {
          console.error("Error in clearData:", error);
          showToast("Error clearing data: " + error.message, "error");
        }
      }
    };

    // Event Listeners for Uppercase Conversion and Mobile Validation
    document.getElementById("dealerName")?.addEventListener('input', () => {
      const input = document.getElementById("dealerName");
      if (input) {
        input.value = sanitizeInput(input.value);
        const name = input.value;
        const dealerAddressInput = document.getElementById("dealerAddress");
        const dealerMobileInput = document.getElementById("dealerMobile");
        if (dealerAddressInput) {
          dealerAddressInput.value = dealers[name] ? dealers[name].address : sanitizeInput(dealerAddressInput.value);
        }
        if (dealerMobileInput) {
          dealerMobileInput.value = dealers[name] ? dealers[name].mobile : '';
        }
      }
    });

    document.getElementById("subDealerName")?.addEventListener('input', () => {
      const input = document.getElementById("subDealerName");
      if (input) {
        input.value = sanitizeInput(input.value);
        const name = input.value;
        const subDealerAddressInput = document.getElementById("subDealerAddress");
        const subDealerMobileInput = document.getElementById("subDealerMobile");
        if (subDealerAddressInput) {
          subDealerAddressInput.value = subDealers[name] ? subDealers[name].address : sanitizeInput(subDealerAddressInput.value);
        }
        if (subDealerMobileInput) {
          subDealerMobileInput.value = subDealers[name] ? subDealers[name].mobile : '';
        }
      }
    });

    document.getElementById("dealerAddress")?.addEventListener('input', () => {
      const input = document.getElementById("dealerAddress");
      if (input) input.value = sanitizeInput(input.value);
    });

    document.getElementById("subDealerAddress")?.addEventListener('input', () => {
      const input = document.getElementById("subDealerAddress");
      if (input) input.value = sanitizeInput(input.value);
    });

    document.getElementById("dealerMobile")?.addEventListener('input', () => {
      const input = document.getElementById("dealerMobile");
      if (input) input.value = sanitizeInput(input.value, true);
    });

    document.getElementById("subDealerMobile")?.addEventListener('input', () => {
      const input = document.getElementById("subDealerMobile");
      if (input) input.value = sanitizeInput(input.value, true);
    });

    document.getElementById("truckNo")?.addEventListener('input', () => {
      const input = document.getElementById("truckNo");
      if (input) input.value = sanitizeInput(input.value);
    });

    document.getElementById("wayBill")?.addEventListener('input', () => {
      const input = document.getElementById("wayBill");
      if (input) {
        input.value = sanitizeInput(input.value, true);
        if (input.value && !/^\d+$/.test(input.value)) {
          showToast("Way Bill No must contain only numbers!", "error");
          input.value = '';
        }
      }
    });

    document.getElementById("searchInput")?.addEventListener('input', (e) => {
      loadChallans(e.target.value.toLowerCase()).catch(error => {
        console.error("Error in searchInput:", error);
        showToast("Error searching challans: " + error.message, "error");
      });
    });

    document.getElementById("selectAll")?.addEventListener('change', (e) => {
      document.querySelectorAll('.select-challan').forEach(checkbox => {
        checkbox.checked = e.target.checked;
      });
    });

    window.onload = () => {
      try {
        const productTableBody = document.getElementById("productTableBody");
        const invoiceDateInput = document.getElementById("invoiceDate");
        if (!productTableBody || !invoiceDateInput) {
          throw new Error("Required DOM elements not found");
        }
        loadChallans().then(() => {
          if (productTableBody && document.querySelectorAll("#productTableBody tr").length === 0) {
            addProductRow();
          }
          if (invoiceDateInput) {
            invoiceDateInput.value = new Date().toISOString().slice(0, 10);
          }
          showToast("Application initialized successfully!", "success");
        }).catch(error => {
          console.error("Error during loadChallans in window.onload:", error);
          showToast("Error loading challans: " + error.message, "error");
        });
      } catch (error) {
        console.error("Error initializing app:", error);
        showToast("Error initializing app: " + error.message, "error");
      }
    };
  
function updateStatusTable() {
  let dispatch = { dap:0, mop:0, npk:0, ssp:0, urea:0 };

  challans.forEach(ch=>{
    if (!Array.isArray(ch.products)) return;
    ch.products.forEach(p=>{
      let mt = (p.bags||0)/20; // 20 bags = 1 MT
      if (p.name.toLowerCase().includes("dap")) dispatch.dap += mt;
      if (p.name.toLowerCase().includes("mop")) dispatch.mop += mt;
      if (p.name.toLowerCase().includes("npk")) dispatch.npk += mt;
      if (p.name.toLowerCase().includes("ssp")) dispatch.ssp += mt;
      if (p.name.toLowerCase().includes("urea")) dispatch.urea += mt;
    });
  });

  document.getElementById("dispatch_dap").innerText = dispatch.dap.toFixed(2);
  document.getElementById("dispatch_mop").innerText = dispatch.mop.toFixed(2);
  document.getElementById("dispatch_npk").innerText = dispatch.npk.toFixed(2);
  document.getElementById("dispatch_ssp").innerText = dispatch.ssp.toFixed(2);
  document.getElementById("dispatch_urea").innerText = dispatch.urea.toFixed(2);

  document.getElementById("balance_dap").innerText = (parseFloat(document.getElementById("rr_display_dap").innerText||0) - dispatch.dap).toFixed(2);
  document.getElementById("balance_mop").innerText = (parseFloat(document.getElementById("rr_display_mop").innerText||0) - dispatch.mop).toFixed(2);
  document.getElementById("balance_npk").innerText = (parseFloat(document.getElementById("rr_display_npk").innerText||0) - dispatch.npk).toFixed(2);
  document.getElementById("balance_ssp").innerText = (parseFloat(document.getElementById("rr_display_ssp").innerText||0) - dispatch.ssp).toFixed(2);
  document.getElementById("balance_urea").innerText = (parseFloat(document.getElementById("rr_display_urea").innerText||0) - dispatch.urea).toFixed(2);
}


function updateOrderTypeDashboard(challans){
  let party=0;
  let dump=0;

  challans.forEach(c=>{
    let mt=parseFloat(c.totalMT||0);
    if(c.orderType==="Party Order"){ party+=mt; }
    if(c.orderType==="Dump"){ dump+=mt; }
  });

  let total=party+dump;

  document.getElementById("party_order_total").innerText=party.toFixed(2);
  document.getElementById("dump_total").innerText=dump.toFixed(2);
  document.getElementById("total_dispatch").innerText=total.toFixed(2);

  let rr=parseFloat(document.getElementById("rr_display_dap")?.innerText||0);
  document.getElementById("balance_status").innerText=(rr-total).toFixed(2);
}

</script>

<!-- Firebase Passive Realtime Sync (listeners only) -->
<script src="https://www.gstatic.com/firebasejs/10.12.3/firebase-app-compat.js">
function updateOrderTypeDashboard(challans){
  let party=0;
  let dump=0;

  challans.forEach(c=>{
    let mt=parseFloat(c.totalMT||0);
    if(c.orderType==="Party Order"){ party+=mt; }
    if(c.orderType==="Dump"){ dump+=mt; }
  });

  let total=party+dump;

  document.getElementById("party_order_total").innerText=party.toFixed(2);
  document.getElementById("dump_total").innerText=dump.toFixed(2);
  document.getElementById("total_dispatch").innerText=total.toFixed(2);

  let rr=parseFloat(document.getElementById("rr_display_dap")?.innerText||0);
  document.getElementById("balance_status").innerText=(rr-total).toFixed(2);
}

</script>
<script src="https://www.gstatic.com/firebasejs/10.12.3/firebase-firestore-compat.js">
function updateOrderTypeDashboard(challans){
  let party=0;
  let dump=0;

  challans.forEach(c=>{
    let mt=parseFloat(c.totalMT||0);
    if(c.orderType==="Party Order"){ party+=mt; }
    if(c.orderType==="Dump"){ dump+=mt; }
  });

  let total=party+dump;

  document.getElementById("party_order_total").innerText=party.toFixed(2);
  document.getElementById("dump_total").innerText=dump.toFixed(2);
  document.getElementById("total_dispatch").innerText=total.toFixed(2);

  let rr=parseFloat(document.getElementById("rr_display_dap")?.innerText||0);
  document.getElementById("balance_status").innerText=(rr-total).toFixed(2);
}

</script>
<script>
(function(){
  try {
    const firebaseConfig = {
      apiKey: "AIzaSyD9w2MtZUCDYnRdCGgfzogl8JtdIXHtzEQ",
      authDomain: "mosaicchallansystem.firebaseapp.com",
      projectId: "mosaicchallansystem",
      storageBucket: "mosaicchallansystem.firebasestorage.app",
      messagingSenderId: "1060932440296",
      appId: "1:1060932440296:web:57e2dcdfa38d777bd3395d",
      measurementId: "G-GB61QCT0W5"
    };
    if (!window._firebaseApp) window._firebaseApp = firebase.initializeApp(firebaseConfig);
    const db = firebase.firestore();

    const SYNC_KEYS = ['challans','dealers','subDealers','dailyCounters','rr_stock'];

    // Passive: Firestore -> local app only. We DO NOT patch localStorage.setItem to avoid interfering with original app logic.
    SYNC_KEYS.forEach(k => {
      db.collection('mosaic_app').doc(k).onSnapshot(snap => {
        if (!snap.exists) return;
        const payload = snap.data() && snap.data().data;
        try {
          // Update localStorage for app consumption (safe write)
          localStorage.setItem(k, JSON.stringify(payload));
        } catch(e){
          console.warn('localStorage set failed for', k, e);
        }
        try {
          // Update global variables used by app
          if (k === 'challans' && Array.isArray(payload)) window.challans = payload;
          if (k === 'dealers' && payload) window.dealers = payload;
          if (k === 'subDealers' && payload) window.subDealers = payload;
          if (k === 'dailyCounters' && payload) window.dailyCounters = payload;
          if (k === 'rr_stock' && payload) {
            document.getElementById('rr_display_dap').innerText = ((payload.dap||0)).toFixed(2);
            document.getElementById('rr_display_mop').innerText = ((payload.mop||0)).toFixed(2);
            document.getElementById('rr_display_npk').innerText = ((payload.npk||0)).toFixed(2);
            document.getElementById('rr_display_ssp').innerText = ((payload.ssp||0)).toFixed(2);
            document.getElementById('rr_display_urea').innerText = ((payload.urea||0)).toFixed(2);
          }
        } catch(e){ console.warn('apply snapshot failed', k, e); }
        // Trigger app UI refreshers safely
        try { if (typeof updateStatusTable === 'function') updateStatusTable(); } catch(e){}
        try { if (typeof loadChallans === 'function') loadChallans(document.getElementById('searchInput')?.value || ''); } catch(e){}
      });
    });
  } catch(err){
    console.warn('Passive Firebase init failed', err);
  }
})();

function updateOrderTypeDashboard(challans){
  let party=0;
  let dump=0;

  challans.forEach(c=>{
    let mt=parseFloat(c.totalMT||0);
    if(c.orderType==="Party Order"){ party+=mt; }
    if(c.orderType==="Dump"){ dump+=mt; }
  });

  let total=party+dump;

  document.getElementById("party_order_total").innerText=party.toFixed(2);
  document.getElementById("dump_total").innerText=dump.toFixed(2);
  document.getElementById("total_dispatch").innerText=total.toFixed(2);

  let rr=parseFloat(document.getElementById("rr_display_dap")?.innerText||0);
  document.getElementById("balance_status").innerText=(rr-total).toFixed(2);
}

</script>


<!-- Firebase Active Sync Patch -->
<script>
(function(){
  try {
    // Ensure Firebase app
    const firebaseConfig = {
      apiKey: "AIzaSyD9w2MtZUCDYnRdCGgfzogl8JtdIXHtzEQ",
      authDomain: "mosaicchallansystem.firebaseapp.com",
      projectId: "mosaicchallansystem",
      storageBucket: "mosaicchallansystem.firebasestorage.app",
      messagingSenderId: "1060932440296",
      appId: "1:1060932440296:web:57e2dcdfa38d777bd3395d",
      measurementId: "G-GB61QCT0W5"
    };
    if (!window._firebaseApp) window._firebaseApp = firebase.initializeApp(firebaseConfig);
    const db = firebase.firestore();
    const COL = 'mosaic_app';
    const KEYS = ['challans','dealers','subDealers','dailyCounters','rr_stock'];

    let _writeGuard = false; // prevent loops

    async function writeDoc(key, data){
      if (_writeGuard) return;
      _writeGuard = true;
      try{
        await db.collection(COL).doc(key).set({data, ts: Date.now()});
      } finally {
        _writeGuard = false;
      }
    }

    // Wrap specific mutators to write-through to Firestore
    function safeWrap(globalName, after){
      const orig = window[globalName];
      if (typeof orig !== 'function') return;
      window[globalName] = function(){
        const res = orig.apply(this, arguments);
        try{ after(); }catch(e){ console.warn('after hook failed', globalName, e); }
        return res;
      };
    }

    // Hooks
    function syncAll(){
      try{
        if (Array.isArray(window.challans)) writeDoc('challans', window.challans);
        const dealers = JSON.parse(localStorage.getItem('dealers')||'{}');
        const subDealers = JSON.parse(localStorage.getItem('subDealers')||'{}');
        const dailyCounters = JSON.parse(localStorage.getItem('dailyCounters')||'{}');
        const rr_stock = JSON.parse(localStorage.getItem('rr_stock')||'{}');
        writeDoc('dealers', dealers);
        writeDoc('subDealers', subDealers);
        writeDoc('dailyCounters', dailyCounters);
        writeDoc('rr_stock', rr_stock);
      }catch(e){ console.warn('syncAll err', e); }
    }

    // Wrap key functions that mutate data
    ['saveData','resetForm'].forEach(n=>safeWrap(n, syncAll));
    ['lockRRValues','unlockRRValues','deleteRRValues'].forEach(n=>safeWrap(n, ()=>writeDoc('rr_stock', JSON.parse(localStorage.getItem('rr_stock')||'{}'))));

    // Intercept Delete button workflow by watching challans array writes
    const _setItem = localStorage.setItem.bind(localStorage);
    localStorage.setItem = function(k, v){
      const res = _setItem(k, v);
      if (KEYS.includes(k)){
        try{ writeDoc(k, JSON.parse(v)); }catch(e){/*ignore*/ }
      }
      return res;
    };

    // Ensure base docs exist once
    KEYS.forEach(async k=>{
      const docRef = db.collection(COL).doc(k);
      const snap = await docRef.get();
      if (!snap.exists){
        let seed = null;
        try{ seed = JSON.parse(localStorage.getItem(k)||'null'); }catch(e){}
        if (seed==null){
          seed = (k==='challans')?[]:{};
          if (k==='rr_stock') seed = {dap:0,mop:0,npk:0,ssp:0,urea:0};
        }
        await docRef.set({data: seed, ts: Date.now()});
      }
    });

    console.log('Firebase Active Sync enabled.');
  } catch(err){
    console.warn('Active Firebase patch failed', err);
  }
})();

function updateOrderTypeDashboard(challans){
  let party=0;
  let dump=0;

  challans.forEach(c=>{
    let mt=parseFloat(c.totalMT||0);
    if(c.orderType==="Party Order"){ party+=mt; }
    if(c.orderType==="Dump"){ dump+=mt; }
  });

  let total=party+dump;

  document.getElementById("party_order_total").innerText=party.toFixed(2);
  document.getElementById("dump_total").innerText=dump.toFixed(2);
  document.getElementById("total_dispatch").innerText=total.toFixed(2);

  let rr=parseFloat(document.getElementById("rr_display_dap")?.innerText||0);
  document.getElementById("balance_status").innerText=(rr-total).toFixed(2);
}

</script>

</body>
</html>
