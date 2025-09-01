<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบสะสมแต้มร้านอาหาร</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #ff6b6b;
            --secondary-color: #f06595;
            --background-color: #f4f7f9;
            --text-color: #333;
            --card-bg-gradient: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            --border-radius: 12px;
            --box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Sarabun', sans-serif;
            background-color: var(--background-color);
            color: var(--text-color);
            line-height: 1.6;
            padding: 20px;
        }

        .container {
            max-width: 500px;
            margin: 0 auto;
            background-color: #fff;
            padding: 20px;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
        }

        h1 {
            text-align: center;
            margin-bottom: 20px;
            color: var(--primary-color);
        }
        
        /* View Switcher */
        .view-switcher {
            display: flex;
            justify-content: center;
            margin-bottom: 20px;
        }

        .view-switcher button {
            flex: 1;
            padding: 12px;
            font-size: 16px;
            cursor: pointer;
            border: none;
            background-color: #eee;
            color: var(--text-color);
            border-radius: var(--border-radius);
            margin: 0 5px;
            transition: background-color 0.3s, color 0.3s;
        }

        .view-switcher button.active {
            background-color: var(--primary-color);
            color: #fff;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
        }

        /* Views */
        .view {
            transition: opacity 0.5s ease-in-out;
            opacity: 1;
            display: block;
        }
        
        .view.hidden {
            display: none;
            opacity: 0;
        }

        /* Customer View */
        #customer-view {
            text-align: center;
        }

        .loyalty-card {
            background: var(--card-bg-gradient);
            color: #fff;
            padding: 30px 20px;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            margin-top: 20px;
        }

        .loyalty-card h2 {
            font-size: 2em;
            margin-bottom: 10px;
        }
        
        .loyalty-card p {
            font-size: 1.2em;
        }

        .loyalty-card .points-label {
            font-size: 1em;
            opacity: 0.8;
        }

        .loyalty-card .points-value {
            font-size: 3em;
            font-weight: bold;
            margin-top: 5px;
        }
        
        /* Staff View */
        #staff-view h2 {
            margin-bottom: 15px;
            color: var(--primary-color);
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        input[type="tel"],
        input[type="number"] {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
        }
        
        .button-group {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        button.action-btn {
            flex: 1;
            padding: 12px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            color: #fff;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        #searchBtn {
            background-color: #3498db;
        }

        #searchBtn:hover {
            background-color: #2980b9;
        }
        
        #addPointsBtn {
            background-color: #2ecc71;
        }

        #addPointsBtn:hover {
            background-color: #27ae60;
        }

        #redeemBtn {
            background-color: #e74c3c;
        }

        #redeemBtn:hover {
            background-color: #c0392b;
        }

        .staff-info {
            background-color: #f0f0f0;
            padding: 15px;
            border-radius: var(--border-radius);
            margin-top: 20px;
            display: none; /* Initially hidden */
        }
        
        .staff-info.visible {
            display: block;
        }
        
        .staff-info p {
            margin-bottom: 8px;
        }
        
        .status-message {
            margin-top: 15px;
            text-align: center;
            font-weight: bold;
            padding: 10px;
            border-radius: 8px;
        }

        .status-message.success {
            background-color: #e8f9e8;
            color: #27ae60;
        }
        
        .status-message.error {
            background-color: #f9e8e8;
            color: #c0392b;
        }

    </style>
</head>
<body>

    <div class="container">
        <h1>Shabu Loyalty</h1>

        <div class="view-switcher">
            <button id="customerViewBtn" class="active">มุมมองลูกค้า</button>
            <button id="staffViewBtn">มุมมองพนักงาน</button>
        </div>

        <div id="customer-view" class="view">
            <div class="loyalty-card">
                <h2>บัตรสมาชิก</h2>
                <p id="customerNameDisplay">ชื่อลูกค้า</p>
                <div class="points-label">แต้มปัจจุบัน</div>
                <div id="customerPointsDisplay" class="points-value">0</div>
            </div>
        </div>
        
        <div id="staff-view" class="view hidden">
            <h2>จัดการแต้มลูกค้า</h2>
            
            <div class="form-group">
                <label for="phoneInput">เบอร์โทรศัพท์:</label>
                <input type="tel" id="phoneInput" placeholder="กรอกเบอร์โทรศัพท์ 10 หลัก" maxlength="10">
                <button class="action-btn" id="searchBtn">ค้นหา</button>
            </div>
            
            <div id="staff-info" class="staff-info">
                <p><strong>ชื่อ:</strong> <span id="staffNameDisplay"></span></p>
                <p><strong>แต้ม:</strong> <span id="staffPointsDisplay"></span></p>

                <div class="form-group">
                    <label for="amountInput">ยอดใช้จ่าย (บาท):</label>
                    <input type="number" id="amountInput" placeholder="กรอกยอดใช้จ่าย">
                </div>
                
                <div class="button-group">
                    <button class="action-btn" id="addPointsBtn">ยืนยันการให้แต้ม</button>
                    <button class="action-btn" id="redeemBtn">ยืนยันการแลกรางวัล (100 แต้ม)</button>
                </div>
            </div>
            
            <div id="statusMessage" class="status-message hidden"></div>

        </div>

    </div>

    <script>
        // DOM Elements
        const customerViewBtn = document.getElementById('customerViewBtn');
        const staffViewBtn = document.getElementById('staffViewBtn');
        const customerView = document.getElementById('customer-view');
        const staffView = document.getElementById('staff-view');
        const customerNameDisplay = document.getElementById('customerNameDisplay');
        const customerPointsDisplay = document.getElementById('customerPointsDisplay');
        const phoneInput = document.getElementById('phoneInput');
        const searchBtn = document.getElementById('searchBtn');
        const staffInfo = document.getElementById('staff-info');
        const staffNameDisplay = document.getElementById('staffNameDisplay');
        const staffPointsDisplay = document.getElementById('staffPointsDisplay');
        const amountInput = document.getElementById('amountInput');
        const addPointsBtn = document.getElementById('addPointsBtn');
        const redeemBtn = document.getElementById('redeemBtn');
        const statusMessage = document.getElementById('statusMessage');

        // Global variables
        const localStorageKey = 'shabuLoyaltyData';
        let customers = {};
        let currentCustomerPhone = null;

        // --- Core Functions ---

        /**
         * Loads customer data from localStorage. If no data exists, it creates sample data.
         * Then, it saves the data back to localStorage for persistence.
         */
        function loadData() {
            const data = localStorage.getItem(localStorageKey);
            if (data) {
                // If data exists, parse it from JSON string to JavaScript object
                customers = JSON.parse(data);
            } else {
                // If no data exists, create sample data
                customers = {
                    '0812345678': { name: 'สมศรี มีความสุข', points: 250 },
                    '0923456789': { name: 'ชาญชัย ใจดี', points: 85 },
                    '0634567890': { name: 'สุดา สบายดี', points: 120 }
                };
                saveData(); // Save the new sample data
            }

            // Set the first customer as the initial display on the customer view
            currentCustomerPhone = Object.keys(customers)[0];
            updateCustomerView();
        }

        /**
         * Saves the current customer data object to localStorage as a JSON string.
         * This function is crucial for data persistence.
         */
        function saveData() {
            localStorage.setItem(localStorageKey, JSON.stringify(customers));
        }

        /**
         * Displays a status message to the user, either success or error.
         * The message is hidden after a short timeout.
         */
        function showStatus(message, type) {
            statusMessage.textContent = message;
            statusMessage.className = `status-message ${type}`;
            statusMessage.classList.remove('hidden');
            setTimeout(() => {
                statusMessage.classList.add('hidden');
            }, 3000);
        }
        
        /**
         * Updates the display in the "Customer View" based on the currentCustomerPhone.
         * It shows the name and points of the selected customer.
         */
        function updateCustomerView() {
            if (currentCustomerPhone && customers[currentCustomerPhone]) {
                const customer = customers[currentCustomerPhone];
                customerNameDisplay.textContent = customer.name;
                customerPointsDisplay.textContent = customer.points;
            }
        }

        /**
         * Updates the display in the "Staff View" for the currently selected customer.
         */
        function updateStaffView() {
            if (currentCustomerPhone && customers[currentCustomerPhone]) {
                const customer = customers[currentCustomerPhone];
                staffNameDisplay.textContent = customer.name;
                staffPointsDisplay.textContent = customer.points;
                staffInfo.classList.add('visible'); // Show the info panel
            } else {
                staffInfo.classList.remove('visible'); // Hide the info panel if no customer is found
            }
        }

        // --- Event Listeners and Logic ---

        // View Switcher Buttons
        customerViewBtn.addEventListener('click', () => {
            customerViewBtn.classList.add('active');
            staffViewBtn.classList.remove('active');
            customerView.classList.remove('hidden');
            staffView.classList.add('hidden');
        });

        staffViewBtn.addEventListener('click', () => {
            staffViewBtn.classList.add('active');
            customerViewBtn.classList.remove('active');
            staffView.classList.remove('hidden');
            customerView.classList.add('hidden');
        });

        // Search for a customer
        searchBtn.addEventListener('click', () => {
            const phone = phoneInput.value;
            if (customers[phone]) {
                currentCustomerPhone = phone;
                updateCustomerView();
                updateStaffView();
                showStatus('พบข้อมูลลูกค้าแล้ว', 'success');
            } else {
                currentCustomerPhone = null; // Clear current customer
                updateStaffView(); // Hide the staff info panel
                showStatus('ไม่พบข้อมูลลูกค้า', 'error');
            }
        });

        // Add points
        addPointsBtn.addEventListener('click', () => {
            if (!currentCustomerPhone) {
                showStatus('กรุณาค้นหาลูกค้าก่อน', 'error');
                return;
            }

            const amount = parseFloat(amountInput.value);
            if (isNaN(amount) || amount <= 0) {
                showStatus('กรุณากรอกยอดใช้จ่ายที่ถูกต้อง', 'error');
                return;
            }

            // Calculate points: 1 point per 50 THB, rounded down
            const newPoints = Math.floor(amount / 50);
            customers[currentCustomerPhone].points += newPoints;

            updateCustomerView();
            updateStaffView();
            saveData(); // Save changes to localStorage
            showStatus(`เพิ่ม ${newPoints} แต้มสำเร็จ!`, 'success');
            amountInput.value = ''; // Clear the input field
        });

        // Redeem points
        redeemBtn.addEventListener('click', () => {
            if (!currentCustomerPhone) {
                showStatus('กรุณาค้นหาลูกค้าก่อน', 'error');
                return;
            }

            const customer = customers[currentCustomerPhone];
            const redeemAmount = 100;
            
            if (customer.points >= redeemAmount) {
                customer.points -= redeemAmount;
                updateCustomerView();
                updateStaffView();
                saveData(); // Save changes to localStorage
                showStatus(`แลก 100 แต้มสำเร็จ! เหลือ ${customer.points} แต้ม`, 'success');
            } else {
                showStatus('แต้มไม่พอสำหรับการแลกรางวัล', 'error');
            }
        });

        // Initial load
        window.onload = loadData;
        
    </script>

</body>
</html>
