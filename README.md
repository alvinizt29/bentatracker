<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Benta Tracker System</title>
<!-- SheetJS for Excel export -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<style>
    body {
        font-family: Arial, sans-serif;
        margin: 20px;
    }
    h2 {
        text-align: center;
    }
    .form-container, .summary, .filter-container {
        margin-bottom: 20px;
        padding: 15px;
        border: 1px solid #ccc;
        border-radius: 8px;
    }
    input[type="number"], input[type="date"] {
        padding: 5px;
        margin: 5px;
    }
    button {
        padding: 5px 10px;
        margin: 5px;
    }
    table {
        width: 100%;
        border-collapse: collapse;
    }
    table, th, td {
        border: 1px solid #888;
    }
    th, td {
        padding: 8px;
        text-align: center;
    }
    .income {
        font-weight: bold;
    }
    /* Scrollable table body */
    table tbody {
        display: block;
        max-height: 300px; /* adjust as needed */
        overflow-y: auto;
    }
    table thead, table tbody tr {
        display: table;
        width: 100%;
        table-layout: fixed;
    }
</style>
</head>
<body>

<h2>BENTA Tracker</h2>

<!-- Transaction Input -->
<div class="form-container">
    <label>Amount Purchased:</label>
    <input type="number" id="amount" placeholder="Enter amount">
    <button onclick="addTransaction()">Add Transaction</button>
    <button onclick="clearForm()">Reset</button>
</div>

<!-- Date Range Filter & Export -->
<div class="filter-container">
    <label>Start Date:</label>
    <input type="date" id="startDate">
    <label>End Date:</label>
    <input type="date" id="endDate">
    <button onclick="filterByRange()">Filter Range</button>
    <button onclick="showAll()">Show All</button>
    <button onclick="exportToExcel()">Generate Excel</button>
    <button onclick="archiveToNotepad()">Archive</button>
</div>

<!-- Summary -->
<div class="summary">
    <p>Total Income: <span id="totalIncome">₱0</span></p>
    <p>Total Income for Today: <span id="todayIncome">₱0</span></p>
</div>

<!-- Transactions Table -->
<table>
    <thead>
        <tr>
            <th>No.</th>
            <th>Time/Day</th>
            <th>Amount Purchased</th>
            <th>Action</th>
        </tr>
    </thead>
    <tbody id="transactionTable">
        <!-- Transactions will appear here -->
    </tbody>
</table>

<script>
const deletePassword = "admin123";
let transactions = JSON.parse(localStorage.getItem('transactions')) || [];
let transactionCount = parseInt(localStorage.getItem('transactionCount')) || 0;
let currentDisplayed = transactions.slice();

// Get current time in 12-hour format
function getCurrentDateTime12Hour() {
    const now = new Date();
    const year = now.getFullYear();
    const month = String(now.getMonth() + 1).padStart(2, '0');
    const day = String(now.getDate()).padStart(2, '0');

    let hours = now.getHours();
    const minutes = String(now.getMinutes()).padStart(2, '0');
    const seconds = String(now.getSeconds()).padStart(2, '0');
    const ampm = hours >= 12 ? 'PM' : 'AM';
    hours = hours % 12;
    hours = hours ? hours : 12; 
    const hourStr = String(hours).padStart(2, '0');

    return `${year}-${month}-${day} ${hourStr}:${minutes}:${seconds} ${ampm}`;
}

// Save to localStorage
function saveToLocalStorage() {
    localStorage.setItem('transactions', JSON.stringify(transactions));
    localStorage.setItem('transactionCount', transactionCount);
}

// Add new transaction
function addTransaction() {
    const amount = parseFloat(document.getElementById('amount').value);
    if (isNaN(amount) || amount <= 0) {
        alert("Please enter a valid amount.");
        return;
    }

    transactionCount++;
    const currentTime = getCurrentDateTime12Hour();
    const transaction = { id: transactionCount, time: currentTime, amount };
    transactions.push(transaction);
    saveToLocalStorage();
    showAll();
    clearForm();
}

// Render table (latest 20 transactions)
function renderTable(data) {
    const tableBody = document.getElementById('transactionTable');
    tableBody.innerHTML = '';
    currentDisplayed = data.slice();

    const displayData = data.slice(-20); // latest 20 transactions

    displayData.forEach(tx => {
        const row = document.createElement('tr');
        row.innerHTML = `
            <td>${tx.id}</td>
            <td>${tx.time}</td>
            <td>₱${tx.amount.toFixed(2)}</td>
            <td><button onclick="deleteTransaction(${tx.id})">Delete</button></td>
        `;
        tableBody.appendChild(row);
    });

    if (tableBody.lastChild) {
        tableBody.lastChild.scrollIntoView({ behavior: "smooth" });
    }
}

// Update total income
function updateIncome(data) {
    const total = data.reduce((sum, tx) => sum + tx.amount, 0);
    document.getElementById('totalIncome').textContent = `₱${total.toFixed(2)}`;
}

// Update today's income
function updateTodayIncome() {
    const today = new Date();
    const year = today.getFullYear();
    const month = String(today.getMonth() + 1).padStart(2, '0');
    const day = String(today.getDate()).padStart(2, '0');
    const todayStr = `${year}-${month}-${day}`;

    const todayTransactions = transactions.filter(tx => tx.time.split(' ')[0] === todayStr);
    const totalToday = todayTransactions.reduce((sum, tx) => sum + tx.amount, 0);
    document.getElementById('todayIncome').textContent = `₱${totalToday.toFixed(2)}`;
}

// Delete transaction with password
function deleteTransaction(id) {
    const inputPassword = prompt("Enter password to delete this transaction:");
    if (inputPassword === deletePassword) {
        if (confirm("Are you sure you want to delete this transaction?")) {
            transactions = transactions.filter(tx => tx.id !== id);
            saveToLocalStorage();
            showAll();
        }
    } else {
        alert("Incorrect password. Transaction not deleted.");
    }
}

// Clear input form
function clearForm() {
    document.getElementById('amount').value = '';
}

// Filter by date range
function filterByRange() {
    const startDate = document.getElementById('startDate').value;
    const endDate = document.getElementById('endDate').value;
    if (!startDate || !endDate) {
        alert("Please select both start and end dates.");
        return;
    }

    const filtered = transactions.filter(tx => {
        const txDate = tx.time.split(' ')[0];
        return txDate >= startDate && txDate <= endDate;
    });

    renderTable(filtered);
    updateIncome(filtered);
}

// Show all transactions
function showAll() {
    renderTable(transactions);
    updateIncome(transactions);
    updateTodayIncome();
    document.getElementById('startDate').value = '';
    document.getElementById('endDate').value = '';
}

// Export to Excel
function exportToExcel() {
    if (currentDisplayed.length === 0) {
        alert("No data to export.");
        return;
    }

    const dataForExcel = currentDisplayed.map(tx => ({
        No: tx.id,
        Time: tx.time,
        Amount: tx.amount
    }));

    const totalAmount = currentDisplayed.reduce((sum, tx) => sum + tx.amount, 0);
    dataForExcel.push({ No: '', Time: 'Total', Amount: totalAmount });

    const ws = XLSX.utils.json_to_sheet(dataForExcel);
    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Transactions");

    const lastRow = XLSX.utils.decode_range(ws['!ref']).e.r;
    ['A', 'B', 'C'].forEach(col => {
        const cellAddress = col + (lastRow + 1);
        if (ws[cellAddress]) {
            ws[cellAddress].s = { font: { bold: true } };
        }
    });

    XLSX.writeFile(wb, "GCash_Transactions.xlsx");
}

// Archive to Notepad
function archiveToNotepad() {
    if (currentDisplayed.length === 0) {
        alert("No transactions to archive.");
        return;
    }

    let content = "GCash Transactions Backup\n\n";
    content += "No.\tTime/Day\tAmount Purchased\n";
    content += "------------------------------------\n";

    currentDisplayed.forEach(tx => {
        content += `${tx.id}\t${tx.time}\t₱${tx.amount.toFixed(2)}\n`;
    });

    const totalAmount = currentDisplayed.reduce((sum, tx) => sum + tx.amount, 0);
    content += "\nTotal Income: ₱" + totalAmount.toFixed(2);

    const blob = new Blob([content], { type: 'text/plain' });
    const link = document.createElement('a');
    link.href = URL.createObjectURL(blob);
    link.download = `GCash_Transactions_Backup_${new Date().toISOString().split('T')[0]}.txt`;
    link.click();
}

// Initial render
renderTable(transactions);
updateIncome(transactions);
updateTodayIncome();
</script>

</body>
</html>
