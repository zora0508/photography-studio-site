[main.html](https://github.com/user-attachments/files/28243920/main.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>攝影工作室 Photography Studio</title>
    
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/flatpickr/dist/flatpickr.min.css">
    
    <style>
        /* 基礎全域樣式 */
        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9;
            color: #333;
        }
        header {
            background-color: #1a1a1a;
            color: white;
            text-align: center;
            padding: 40px 20px;
        }
        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }
        h2 {
            border-bottom: 2px solid #333;
            padding-bottom: 10px;
            margin-top: 40px;
        }

        /* 作品集樣式 (Grid 網格) */
        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 15px;
        }
        .portfolio-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 8px;
            cursor: pointer;
            transition: transform 0.2s;
        }
        .portfolio-item img:hover {
            transform: scale(1.03);
        }

        /* 預約區塊樣式 */
        .booking-section {
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }
        .form-group {
            margin-bottom: 15px;
        }
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
        }
        button {
            background-color: #333;
            color: white;
            padding: 12px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
            width: 100%;
        }
        button:hover {
            background-color: #555;
        }

        /* 地圖區域 */
        .map-container iframe {
            width: 100%;
            height: 400px;
            border: 0;
            border-radius: 8px;
        }
    </style>
</head>
<body>

    <header>
        <h1>墨影攝影工作室</h1>
        <p>捕捉你最純粹的瞬間 | 婚紗攝影・個人寫真・商業攝影</p>
    </header>

    <div class="container">
        
        <section id="portfolio">
            <h2>作品集 Portfolio</h2>
            <div class="portfolio-grid">
                <div class="portfolio-item"><img src="https://picsum.photos/800/600?random=1" alt="作品1"></div>
                <div class="portfolio-item"><img src="https://picsum.photos/800/600?random=2" alt="作品2"></div>
                <div class="portfolio-item"><img src="https://picsum.photos/800/600?random=3" alt="作品3"></div>
            </div>
        </section>

        <section id="booking">
            <h2>線上預約 Booking</h2>
            <div class="booking-section">
                <form id="bookingForm">
                    <div class="form-group">
                        <label for="name">姓名</label>
                        <input type="text" id="name" required placeholder="請輸入您的姓名">
                    </div>
                    <div class="form-group">
                        <label for="phone">電話</label>
                        <input type="tel" id="phone" required placeholder="請輸入聯絡電話">
                    </div>
                    <div class="form-group">
                        <label for="datePicker">選擇預約日期</label>
                        <input type="text" id="datePicker" required placeholder="點擊選擇日期">
                    </div>
                    <div class="form-group">
                        <label for="timeSlot">選擇時段</label>
                        <select id="timeSlot" required>
                            <option value="">-- 請先選擇日期 --</option>
                        </select>
                    </div>
                    <button type="submit">確認送出預約</button>
                </form>
            </div>
        </section>

        <section id="location">
            <h2>工作室位置 Location</h2>
            <div class="map-container">
                <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m12!1m3!1d3615.0028901835154!2d121.5622835259468!3d25.033963838290232!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3442abb6da9c9e17%3A0x12d68b813d2130!2z6Ie65YyXMTAx!5e0!3m2!1szh-TW!2stw!4v1710000000000!5m2!1szh-TW!2stw" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
            </div>
        </section>

    </div>

    <script src="https://cdn.jsdelivr.net/npm/flatpickr"></script>
    <script src="https://cdn.jsdelivr.net/npm/flatpickr/dist/l10n/zh.js"></script>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
        import { getFirestore, collection, getDocs, addDoc, updateDoc, doc, query, where } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

        // ⚠️ 請在此處替換成你自己在 Firebase Console 申請的 config 金鑰！
        const firebaseConfig = {
            apiKey: "YOUR_API_KEY",
            authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
            projectId: "YOUR_PROJECT_ID",
            storageBucket: "YOUR_PROJECT_ID.appspot.com",
            messagingSenderId: "YOUR_SENDER_ID",
            appId: "YOUR_APP_ID"
        };

        // 初始化 Firebase
        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);

        // 全域變數，用來存放從 Firebase 撈出來的所有開放時段資料
        let allSlots = []; 

        // 頁面載入後，先去 Firebase 撈取所有「未被預約」的時段
        async function fetchAvailableSlots() {
            try {
                const slotsRef = collection(db, "available_slots");
                // 條件：只撈取 isBooked == false 的時段
                const q = query(slotsRef, where("isBooked", "==", false));
                const querySnapshot = await getDocs(q);
                
                allSlots = [];
                querySnapshot.forEach((doc) => {
                    allSlots.push({
                        id: doc.id,
                        ...doc.data()
                    });
                });

                // 取出所有有開放的「日期」（去除重複），用來點亮日曆
                const enableDates = [...new Set(allSlots.map(slot => slot.date))];

                // 初始化日曆套件
                flatpickr("#datePicker", {
                    locale: "zh",
                    dateFormat: "Y-m-d",
                    minDate: "today", // 不能選過去的時間
                    enable: enableDates, // 只有在資料庫裡有開放的日期才能點選
                    onChange: function(selectedDates, dateStr) {
                        updateTimeOptions(dateStr); // 當客人選了日期，更新時段下拉選單
                    }
                });

            } catch (error) {
                console.error("讀取資料失敗: ", error);
            }
        }

        // 根據選擇的日期，動態更新時段下拉選單
        function updateTimeOptions(selectedDate) {
            const timeSlotSelect = document.getElementById("timeSlot");
            timeSlotSelect.innerHTML = '<option value="">-- 請選擇時段 --</option>';

            // 篩選出符合該日期的時段
            const filteredSlots = allSlots.filter(slot => slot.date === selectedDate);

            filteredSlots.forEach(slot => {
                const option = document.createElement("option");
                option.value = slot.id; // value 綁定該時段在 Firestore 的 Document ID
                option.textContent = slot.time;
                timeSlotSelect.appendChild(option);
            });
        }

        // 處理表單送出（客人點擊預約）
        document.getElementById("bookingForm").addEventListener("submit", async (e) => {
            e.preventDefault(); // 防止網頁重整

            const name = document.getElementById("name").value;
            const phone = document.getElementById("phone").value;
            const date = document.getElementById("datePicker").value;
            const slotId = document.getElementById("timeSlot").value;
            const timeText = document.getElementById("timeSlot").options[document.getElementById("timeSlot").selectedIndex].text;
