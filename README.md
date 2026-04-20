<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Taqsis xizmati - Avtomobillarni tanlash</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, 'Segoe UI', 'Poppins', sans-serif;
        }
        body {
            background: linear-gradient(145deg, #f0f7ff 0%, #e9eef5 100%);
            padding: 2rem;
            min-height: 100vh;
        }
        .container {
            max-width: 1400px;
            margin: 0 auto;
        }
        h1 {
            font-size: 2.5rem;
            color: #1a2c3e;
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 0.5rem;
        }
        .sub {
            color: #2c4c6e;
            margin-bottom: 2rem;
            border-left: 4px solid #f5b042;
            padding-left: 1rem;
        }
        /* asosiy grid */
        .dashboard {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 2rem;
        }
        /* mashinalar ro'yxati */
        .cars-section {
            background: white;
            border-radius: 2rem;
            padding: 1.5rem;
            box-shadow: 0 20px 35px -12px rgba(0,0,0,0.1);
        }
        .car-card {
            background: #fefcf5;
            border-radius: 1.5rem;
            padding: 1rem;
            margin-bottom: 1.2rem;
            border: 1px solid #ffe6c7;
            transition: all 0.2s;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
        }
        .car-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 20px rgba(0,0,0,0.05);
            border-color: #f5b042;
        }
        .car-info {
            flex: 2;
        }
        .car-name {
            font-weight: bold;
            font-size: 1.3rem;
            color: #1f3b4c;
        }
        .car-desc {
            font-size: 0.8rem;
            color: #5e6f8d;
        }
        .rating-area {
            display: flex;
            align-items: center;
            gap: 6px;
            margin: 6px 0;
        }
        .stars {
            display: flex;
            gap: 4px;
            cursor: pointer;
        }
        .star {
            font-size: 1.5rem;
            color: #ccc;
            transition: 0.1s;
        }
        .star.active {
            color: #ffb73b;
            text-shadow: 0 0 2px orange;
        }
        .owner-rating-value {
            font-size: 0.8rem;
            background: #eef2fa;
            padding: 2px 8px;
            border-radius: 20px;
        }
        .km-block {
            margin: 6px 0;
            font-size: 0.85rem;
            background: #eef2fa;
            padding: 4px 8px;
            border-radius: 40px;
            display: inline-block;
        }
        .btn-order {
            background: #2c6e2f;
            color: white;
            border: none;
            padding: 8px 18px;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }
        .btn-order:hover {
            background: #1f5522;
            transform: scale(1.02);
        }
        /* zakaz qismi */
        .orders-section {
            background: white;
            border-radius: 2rem;
            padding: 1.5rem;
            box-shadow: 0 20px 35px -12px rgba(0,0,0,0.1);
        }
        .order-form {
            background: #f8fafd;
            border-radius: 1.2rem;
            padding: 1rem;
            margin-bottom: 1.5rem;
        }
        .order-form select, .order-form input, .order-form textarea {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #cbd5e1;
            border-radius: 60px;
            font-size: 0.9rem;
        }
        .order-form textarea {
            border-radius: 20px;
            resize: vertical;
        }
        .btn-submit {
            background: #1f6392;
            width: 100%;
            padding: 10px;
            border-radius: 40px;
            color: white;
            font-weight: bold;
            border: none;
            cursor: pointer;
        }
        .orders-list {
            max-height: 400px;
            overflow-y: auto;
        }
        .order-item {
            background: #ffffff;
            border-left: 5px solid #f5b042;
            padding: 12px;
            margin-bottom: 12px;
            border-radius: 16px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.05);
        }
        .delete-order {
            background: none;
            border: none;
            color: #b91c1c;
            cursor: pointer;
            float: right;
            font-weight: bold;
        }
        .odometer-badge {
            margin-top: 1rem;
            background: #e6f4ea;
            border-radius: 2rem;
            padding: 1rem;
            text-align: center;
        }
        .km-input-group {
            display: flex;
            gap: 8px;
            margin-top: 8px;
        }
        .km-input-group input {
            flex: 1;
            padding: 8px;
            border-radius: 60px;
            border: 1px solid #ccc;
        }
        .btn-km {
            background: #2c4c6e;
            color: white;
            border: none;
            border-radius: 40px;
            padding: 0 16px;
            cursor: pointer;
        }
        hr {
            margin: 1rem 0;
        }
        @media (max-width: 800px) {
            .dashboard {
                grid-template-columns: 1fr;
            }
            body {
                padding: 1rem;
            }
        }
        .section-title {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            border-bottom: 2px solid #ffcd94;
            display: inline-block;
        }
    </style>
</head>
<body>
<div class="container">
    <h1>🚖 Taqsis xizmati <span style="font-size: 1.8rem;">| Avto ijarasi</span></h1>
    <div class="sub">Mijozlar mashina tanlaydi, zakaz qoldiradi, haydovchilarga yulduzcha bering va kilometrni kuzating</div>

    <div class="dashboard">
        <!-- Chap: barcha mashinalar -->
        <div class="cars-section">
            <div class="section-title">🚗 Mavjud avtomobillar</div>
            <div id="carsList"></div>
            <div class="odometer-badge">
                <strong>📊 Yurgan kilometrni o‘lchash</strong>
                <div class="km-input-group">
                    <input type="number" id="kmInput" placeholder="Masofani kiriting (km)" value="0">
                    <button class="btn-km" id="addKmBtn">➕ Umumiy kilometrga qo‘shish</button>
                </div>
                <div style="margin-top: 12px; font-size: 1.2rem;">📈 Umumiy yurgan masofa: <strong id="totalKmDisplay">0</strong> km</div>
                <small>✍️ Har safar sayohat tugagach km qo'shing, barcha mashinalar umumiy statistikasi</small>
            </div>
        </div>

        <!-- O'ng: zakaz qilish va zakazlar ro'yxati -->
        <div class="orders-section">
            <div class="section-title">📝 Yangi zakaz qoldirish</div>
            <div class="order-form">
                <select id="orderCarSelect">
                    <option value="">-- Mashina tanlang --</option>
                </select>
                <input type="text" id="customerName" placeholder="Ismingiz" autocomplete="off">
                <input type="text" id="tripFrom" placeholder="Qayerdan (masalan: Chilonzor)">
                <input type="text" id="tripTo" placeholder="Qayerga (masalan: Yunusobod)">
                <textarea id="orderNote" rows="2" placeholder="Qo'shimcha talablar..."></textarea>
                <button class="btn-submit" id="submitOrder">✅ Zakazni yuborish</button>
            </div>

            <div class="section-title">📋 Mijozlar zakazlari</div>
            <div id="ordersList" class="orders-list">
                <!-- zakazlar shu yerga chiqadi -->
                <div style="color: gray; text-align:center;">Zakazlar ro'yxati bo'sh</div>
            </div>
        </div>
    </div>
</div>

<script>
    // -------- MA'LUMOTLAR (mashinalar) ----------
    let cars = [
        { id: 1, name: "Toyota Camry", plate: "01 A 777 AA", owner: "Jasur aka", rating: 4.5, kmContribution: 0 },
        { id: 2, name: "Chevrolet Lacetti", plate: "01 B 123 BB", owner: "Shoxrux", rating: 4.2, kmContribution: 0 },
        { id: 3, name: "Hyundai Sonata", plate: "01 C 456 CC", owner: "Lobar opa", rating: 4.8, kmContribution: 0 },
        { id: 4, name: "Kia Rio", plate: "01 D 789 DD", owner: "Alisher", rating: 4.0, kmContribution: 0 },
        { id: 5, name: "Tesla Model 3", plate: "01 E 001 TT", owner: "Mirzohid", rating: 5.0, kmContribution: 0 }
    ];

    // zakazlar massivi
    let orders = [];

    // global umumiy kilometr (barcha sayohatlar uchun)
    let totalOdometer = 0;

    // localStorage dan yuklash
    function loadData() {
        const savedCars = localStorage.getItem("taqsis_cars");
        if(savedCars) {
            try {
                let parsed = JSON.parse(savedCars);
                if(Array.isArray(parsed)) cars = parsed;
            } catch(e) {}
        }
        const savedOrders = localStorage.getItem("taqsis_orders");
        if(savedOrders) {
            try {
                let parsedOrd = JSON.parse(savedOrders);
                if(Array.isArray(parsedOrd)) orders = parsedOrd;
            } catch(e) {}
        }
        const savedKm = localStorage.getItem("taqsis_totalKm");
        if(savedKm && !isNaN(parseFloat(savedKm))) {
            totalOdometer = parseFloat(savedKm);
        }
    }

    function saveCars() {
        localStorage.setItem("taqsis_cars", JSON.stringify(cars));
    }
    function saveOrders() {
        localStorage.setItem("taqsis_orders", JSON.stringify(orders));
    }
    function saveKm() {
        localStorage.setItem("taqsis_totalKm", totalOdometer);
    }

    // Yulduzcha qo'yish (mashina egasiga)
    function setRating(carId, newRating) {
        let car = cars.find(c => c.id === carId);
        if(car) {
            car.rating = Math.min(5, Math.max(0, parseFloat(newRating)));
            saveCars();
            renderCars();
        }
    }

    // mashinalarni ekranga chiqarish (rating yulduzlari bilan)
    function renderCars() {
        const container = document.getElementById("carsList");
        if(!container) return;
        if(cars.length === 0) {
            container.innerHTML = "<div>Mashinalar mavjud emas</div>";
            return;
        }
        container.innerHTML = "";
        cars.forEach(car => {
            const fullStars = Math.floor(car.rating);
            const hasHalf = (car.rating - fullStars) >= 0.5;
            let starsHtml = "";
            for(let i=1; i<=5; i++) {
                let active = (i <= fullStars) ? "active" : ((hasHalf && i === fullStars+1) ? "active" : "");
                // oddiy yulduzcha interaktiv
                starsHtml += `<span class="star ${active}" data-carid="${car.id}" data-starval="${i}">★</span>`;
            }
            const ratingValue = car.rating.toFixed(1);
            container.innerHTML += `
                <div class="car-card">
                    <div class="car-info">
                        <div class="car-name">${car.name} <span style="font-size:0.8rem;">${car.plate}</span></div>
                        <div class="car-desc">Egasi: ${car.owner}</div>
                        <div class="rating-area">
                            <div class="stars" data-carid="${car.id}">${starsHtml}</div>
                            <span class="owner-rating-value">${ratingValue} ★</span>
                        </div>
                        <div class="km-block">📌 ushbu mashina bilan umumiy km: ${car.kmContribution || 0} km</div>
                    </div>
                    <button class="btn-order" data-carid="${car.id}" data-carname="${car.name}">🚕 Zakaz qilish</button>
                </div>
            `;
        });

        // yulduzchalarga event listener
        document.querySelectorAll(".stars").forEach(starsDiv => {
            const carId = parseInt(starsDiv.dataset.carid);
            starsDiv.querySelectorAll(".star").forEach(starSpan => {
                starSpan.addEventListener("click", (e) => {
                    e.stopPropagation();
                    const starVal = parseInt(starSpan.dataset.starval);
                    setRating(carId, starVal);
                });
            });
        });

        // zakaz tugmalari
        document.querySelectorAll(".btn-order").forEach(btn => {
            btn.addEventListener("click", (e) => {
                const carId = parseInt(btn.dataset.carid);
                const carName = btn.dataset.carname;
                const selectEl = document.getElementById("orderCarSelect");
                if(selectEl) {
                    for(let i=0; i<selectEl.options.length; i++) {
                        if(selectEl.options[i].value == carId) {
                            selectEl.selectedIndex = i;
                            break;
                        }
                    }
                }
                document.getElementById("customerName")?.focus();
                alert(`"${carName}" tanlandi, zakaz maydonlarini to'ldiring`);
            });
        });
    }

    // zakaz qo'shish
    function addOrder(carId, customerName, from, to, note) {
        if(!carId || !customerName.trim()) {
            alert("Iltimos, mashina va ismingizni kiriting!");
            return false;
        }
        const selectedCar = cars.find(c => c.id == carId);
        if(!selectedCar) {
            alert("Mashina topilmadi");
            return false;
        }
        const newOrder = {
            id: Date.now(),
            carId: carId,
            carName: selectedCar.name,
            customer: customerName.trim(),
            from: from.trim() || "Belgilanmagan",
            to: to.trim() || "Belgilanmagan",
            note: note.trim() || "Izoh yo‘q",
            createdAt: new Date().toLocaleString(),
            status: "Yangi"
        };
        orders.unshift(newOrder);
        saveOrders();
        renderOrders();
        return true;
    }

    function deleteOrder(orderId) {
        orders = orders.filter(o => o.id != orderId);
        saveOrders();
        renderOrders();
    }

    function renderOrders() {
        const ordersContainer = document.getElementById("ordersList");
        if(!ordersContainer) return;
        if(orders.length === 0) {
            ordersContainer.innerHTML = "<div style='color: gray; text-align:center;'>📭 Hozircha zakazlar yo‘q</div>";
            return;
        }
        ordersContainer.innerHTML = "";
        orders.forEach(order => {
            const orderDiv = document.createElement("div");
            orderDiv.className = "order-item";
            orderDiv.innerHTML = `
                <button class="delete-order" data-id="${order.id}">✖</button>
                <strong>🚘 ${order.carName}</strong><br>
                <span>👤 ${order.customer}</span><br>
                📍 ${order.from} → ${order.to}<br>
                📝 ${order.note}<br>
                🕒 ${order.createdAt}<br>
                <span style="background:#f1f3f5; padding:2px 8px; border-radius:30px;">⭐ Egasining reytingi: ${getCarRatingById(order.carId)} ★</span>
            `;
            ordersContainer.appendChild(orderDiv);
        });
        document.querySelectorAll(".delete-order").forEach(btn => {
            btn.addEventListener("click", (e) => {
                const id = parseInt(btn.dataset.id);
                deleteOrder(id);
            });
        });
    }

    function getCarRatingById(carId) {
        const car = cars.find(c => c.id == carId);
        return car ? car.rating.toFixed(1) : "?";
    }

    // Selectni yangilash
    function updateCarSelect() {
        const select = document.getElementById("orderCarSelect");
        if(!select) return;
        select.innerHTML = '<option value="">-- Mashina tanlang --</option>';
        cars.forEach(car => {
            const option = document.createElement("option");
            option.value = car.id;
            option.textContent = `${car.name} (${car.plate}) - egasi ${car.owner} ★${car.rating.toFixed(1)}`;
            select.appendChild(option);
        });
    }

    // kilometr qo'shish va ayrim mashinalarga taqsimlash (ixtiyoriy, masalan eng ko'p zakaz olgan yoki hamma bir xil)
    // Lekin siz "yurgan kilometrni o'lchaydigan" qism - umumiy hisoblagich va har bir mashina uchun kmContribution
    // Qo'shimcha: yangi km qo'shganda eng oxirgi zakaz qilgan mashinaga yoki eng past km yurgan mashinaga?
    // Demo maqsadida foydalanuvchi qo'shgan kmni hamma mashinalarga teng taqsimlaymiz? Yoki foydalanuvchi qaysi mashina bilan
    // sayohat qilinganini tanlashi mumkin? Yaxshiroq: qo'shimcha sifatida "qaysi mashina yurdi" ni tanlash.
    // Keling, qulayroq: km qo'shganda qaysi mashinaga tegishli ekanligini tanlash imkoniyati.
    function addKilometers() {
        const kmVal = parseFloat(document.getElementById("kmInput").value);
        if(isNaN(kmVal) || kmVal <= 0) {
            alert("Iltimos, musbat kilometr sonini kiriting!");
            return;
        }
        // Qaysi mashinaga ushbu km qo'shiladi? (oddiy variant: hammaga bir tekisda bo'lsin, lekin eng real: mijoz tanlasin)
        // Yaxshisi: aynan sayohat qilingan mashinani tanlash uchun kichik select qo'shamiz
        const carIdForKm = prompt(`Ushbu ${kmVal} km qaysi mashinaga tegishli?\nMashina nomini yoki ID sini kiriting.\nMavjud mashinalar:\n${cars.map(c => `${c.id} - ${c.name}`).join("\n")}`, cars[0]?.id);
        let targetCar = null;
        if(carIdForKm && !isNaN(parseInt(carIdForKm))) {
            targetCar = cars.find(c => c.id === parseInt(carIdForKm));
        } else if(carIdForKm) {
            targetCar = cars.find(c => c.name.toLowerCase().includes(carIdForKm.toLowerCase()));
        }
        if(targetCar) {
            targetCar.kmContribution = (targetCar.kmContribution || 0) + kmVal;
            totalOdometer += kmVal;
            saveCars();
            saveKm();
            document.getElementById("totalKmDisplay").innerText = totalOdometer.toFixed(1);
            document.getElementById("kmInput").value = "";
            renderCars();
            alert(`${targetCar.name} ga ${kmVal} km qo'shildi. Umumiy km: ${totalOdometer.toFixed(1)} km`);
        } else {
            // agar topilmasa, faqat umumiy hisoblagichga qo'shamiz (lekin mashinalarga ham yozish kerak, misol uchun birinchi mashinaga)
            if(cars.length) {
                cars[0].kmContribution = (cars[0].kmContribution || 0) + kmVal;
                totalOdometer += kmVal;
                saveCars(); saveKm();
                document.getElementById("totalKmDisplay").innerText = totalOdometer.toFixed(1);
                renderCars();
                alert(`Mashina aniqlanmadi, km avtomatik ravishda "${cars[0].name}" ga yozildi. Umumiy km: ${totalOdometer.toFixed(1)}`);
            } else {
                alert("Hech qanday mashina mavjud emas, kilometr faqat umumiy hisobda saqlandi");
                totalOdometer += kmVal;
                saveKm();
                document.getElementById("totalKmDisplay").innerText = totalOdometer.toFixed(1);
            }
        }
        document.getElementById("kmInput").value = "";
    }

    // eventlar
    document.addEventListener("DOMContentLoaded", () => {
        loadData();
        renderCars();
        updateCarSelect();
        renderOrders();
        document.getElementById("totalKmDisplay").innerText = totalOdometer.toFixed(1);
        
        // zakaz submit
        const submitBtn = document.getElementById("submitOrder");
        if(submitBtn) {
            submitBtn.addEventListener("click", () => {
                const carId = parseInt(document.getElementById("orderCarSelect").value);
                const custName = document.getElementById("customerName").value;
                const fromLoc = document.getElementById("tripFrom").value;
                const toLoc = document.getElementById("tripTo").value;
                const noteText = document.getElementById("orderNote").value;
                if(addOrder(carId, custName, fromLoc, toLoc, noteText)) {
                    document.getElementById("customerName").value = "";
                    document.getElementById("tripFrom").value = "";
                    document.getElementById("tripTo").value = "";
                    document.getElementById("orderNote").value = "";
                    // select ni avval holiga qaytarish shart emas
                }
            });
        }
        
        const addKmBtn = document.getElementById("addKmBtn");
        if(addKmBtn) {
            addKmBtn.addEventListener("click", addKilometers);
        }
    });
</script>
</body>
</html>
