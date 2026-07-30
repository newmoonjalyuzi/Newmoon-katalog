<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jalyuzi & Karnizlar — Asosiy Katalog</title>
    <style>
        :root {
            --primary: #1e272e;
            --secondary: #00d2d3;
            --danger: #ff4d4d;
            --warning: #ffb142;
            --success: #2ed573;
            --telegram: #0088cc;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f1f2f6;
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: #2f3542;
            min-height: 100vh;
            padding-bottom: 50px;
        }

        /* Top Header */
        header {
            background: rgba(30, 39, 46, 0.9);
            backdrop-filter: blur(5px);
            color: #fff;
            padding: 20px;
            text-align: center;
            position: relative;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        header h1 {
            font-size: 2rem;
            letter-spacing: 1px;
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }

        .btn-header-edit {
            display: none;
            background: var(--warning);
            border: none;
            padding: 4px 8px;
            font-size: 0.9rem;
            border-radius: 6px;
            cursor: pointer;
            color: #000;
        }

        .admin-mode .btn-header-edit { display: inline-block; }

        .admin-toggle-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            padding: 10px 18px;
            background: #575fcf;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }

        .admin-toggle-btn:hover { background: #3c40c6; }

        .container {
            max-width: 1300px;
            margin: 30px auto;
            padding: 0 20px;
        }

        /* Admin Boshqaruv Bar */
        .admin-bar {
            display: none;
            background: rgba(255, 255, 255, 0.95);
            padding: 15px 20px;
            border-radius: 12px;
            margin-bottom: 25px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
        }

        .admin-mode .admin-bar { display: flex; }

        .btn-action {
            padding: 8px 16px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
            color: white;
        }
        .btn-bg { background: #34e7e4; color: #000; }
        .btn-add { background: var(--success); }
        .btn-tg { background: var(--telegram); }

        /* KATEGORIYALAR GRIDI */
        .categories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
            margin-top: 20px;
        }

        .category-card {
            position: relative;
            height: 250px;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0,0,0,0.15);
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            background: #333;
        }

        .category-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 12px 25px rgba(0,0,0,0.3);
        }

        .category-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            opacity: 0.8;
            transition: 0.3s;
        }

        .category-card:hover .category-img {
            opacity: 0.95;
            transform: scale(1.05);
        }

        .category-title-overlay {
            position: absolute;
            bottom: 0;
            left: 0; right: 0;
            padding: 20px;
            background: linear-gradient(transparent, rgba(0,0,0,0.85));
            color: white;
            font-size: 1.5rem;
            font-weight: bold;
            text-shadow: 0 2px 4px rgba(0,0,0,0.5);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .btn-cat-edit {
            display: none;
            position: absolute;
            top: 10px; right: 10px;
            background: rgba(255,255,255,0.9);
            color: #000;
            border: none;
            padding: 6px 10px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            z-index: 10;
        }

        .admin-mode .btn-cat-edit { display: block; }

        /* MAHSULOTLAR RO'YXATI VIEW */
        .products-view {
            display: none;
        }

        .products-view.active {
            display: block;
        }

        .view-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            background: rgba(255,255,255,0.9);
            padding: 15px 20px;
            border-radius: 12px;
        }

        .btn-back {
            padding: 10px 20px;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }

        .search-input {
            width: 100%;
            padding: 14px 20px;
            font-size: 1.1rem;
            border: none;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            outline: none;
            margin-bottom: 25px;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
        }

        .product-card {
            background: rgba(255,255,255,0.95);
            border-radius: 14px;
            overflow: hidden;
            box-shadow: 0 6px 18px rgba(0,0,0,0.1);
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .product-img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            background: #ddd;
        }

        .product-body {
            padding: 18px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-title {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: var(--primary);
        }

        .color-select-label {
            font-size: 0.85rem;
            color: #666;
            margin-bottom: 5px;
            font-weight: 600;
        }

        .color-select {
            width: 100%;
            padding: 8px 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
            margin-bottom: 12px;
            outline: none;
        }

        .btn-order-tg {
            width: 100%;
            padding: 10px;
            background: var(--telegram);
            color: white;
            border: none;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            text-decoration: none;
            font-size: 0.9rem;
            margin-top: auto;
        }

        .btn-order-tg:hover { background: #0077b5; }

        .prod-actions {
            display: none;
            position: absolute;
            top: 10px; right: 10px;
            gap: 5px;
        }

        .admin-mode .prod-actions { display: flex; }

        /* MODALLAR */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.7);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .modal.active { display: flex; }

        .modal-content {
            background: white;
            width: 100%;
            max-width: 500px;
            padding: 25px;
            border-radius: 12px;
            position: relative;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
        }

        .submit-btn {
            width: 100%;
            padding: 12px;
            background: var(--success);
            color: white;
            border: none;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <header>
        <h1>
            <span id="siteTitleText">Jalyuzi va Karnizlar katalogi</span>
            <button class="btn-header-edit" onclick="editSiteTitle()">✏️</button>
        </h1>
        <button class="admin-toggle-btn" id="adminToggleBtn">⚙️ Admin Panel</button>
    </header>

    <div class="container">

        <!-- Admin Paneli Boshqaruvi -->
        <div class="admin-bar">
            <span><strong>Admin Rejimi:</strong> Ma'lumotlarni tahrirlashingiz mumkin.</span>
            <div>
                <button class="btn-action btn-tg" onclick="openTgOperatorModal()">✈️ Operator Nikneymi</button>
                <button class="btn-action btn-bg" onclick="triggerBgUpload()">🖼️ Sayt Foni</button>
                <button class="btn-action btn-add" onclick="openProductModalForAdd()">➕ Yangi Model</button>
                <input type="file" id="bgFileInput" accept="image/*" style="display: none;" onchange="changeSiteBackground(this)">
            </div>
        </div>

        <!-- 1-BOSQICH: KATEGORIYALAR VITRINASI -->
        <div id="categoriesView">
            <h2 style="margin-bottom: 15px; text-shadow: 0 1px 3px rgba(255,255,255,0.8);">Kategoriyalar</h2>
            <div class="categories-grid" id="categoriesGrid"></div>
        </div>

        <!-- 2-BOSQICH: MAHSULOTLAR VA MODELLAR -->
        <div class="products-view" id="productsView">
            <div class="view-header">
                <button class="btn-back" onclick="showCategoriesView()">⬅️ Bosh Bo'limlarga Qaytish</button>
                <h2 id="currentCategoryTitle">Bo'lim Nomi</h2>
            </div>

            <input type="text" id="searchInput" class="search-input" placeholder="Model nomi yoki rang kodi bo'yicha qidiring...">

            <div class="products-grid" id="productsGrid"></div>
        </div>

    </div>

    <!-- MAHSULOT QO'SHISH / TAHRIRLASH MODALI -->
    <div class="modal" id="productModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 id="productModalTitle">Modelni Tahrirlash</h3>
                <button onclick="closeModal('productModal')" style="border:none; background:none; font-size: 1.5rem; cursor:pointer;">✕</button>
            </div>
            <form id="productForm">
                <input type="hidden" id="editProductId">

                <div class="form-group">
                    <label>Bo'lim (Kategoriya):</label>
                    <select id="prodCategory" required></select>
                </div>
                <div class="form-group">
                    <label>Model Nomi:</label>
                    <input type="text" id="prodModel" placeholder="Masalan: SNJ 5840" required>
                </div>
                <div class="form-group">
                    <label>Ranglar/Kodlar (vergul bilan):</label>
                    <input type="text" id="prodColors" placeholder="SNJ 5840-101, SNJ 5840-102" required>
                </div>
                <div class="form-group">
                    <label>Model Rasmi:</label>
                    <input type="file" id="prodImage" accept="image/*">
                </div>
                <button type="submit" class="submit-btn">Saqlash</button>
            </form>
        </div>
    </div>

    <!-- KATEGORIYA RASMINI TAHRIRLASH MODALI -->
    <div class="modal" id="categoryModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Bo'lim Rasmini O'zgartirish</h3>
                <button onclick="closeModal('categoryModal')" style="border:none; background:none; font-size: 1.5rem; cursor:pointer;">✕</button>
            </div>
            <form id="categoryForm">
                <input type="hidden" id="editCatName">
                <div class="form-group">
                    <label>Yangi Rasm Tanlang:</label>
                    <input type="file" id="catImageFile" accept="image/*" required>
                </div>
                <button type="submit" class="submit-btn">Rasmni Yangilash</button>
            </form>
        </div>
    </div>

    <!-- TELEGRAM OPERATOR NIKNEYMINI TAHRIRLASH MODALI -->
    <div class="modal" id="tgModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Telegram Operator Sozlamasi</h3>
                <button onclick="closeModal('tgModal')" style="border:none; background:none; font-size: 1.5rem; cursor:pointer;">✕</button>
            </div>
            <form id="tgForm">
                <div class="form-group">
                    <label>Operator Telegram Username ( @ siz yozing ):</label>
                    <input type="text" id="tgUsernameInput" placeholder="Masalan: admin_jalyuzi" required>
                </div>
                <button type="submit" class="submit-btn">Saqlash</button>
            </form>
        </div>
    </div>

    <script>
        const ADMIN_PASSWORD = "newmoon999";

        // Boshlang'ich Sozlamalar
        let siteTitle = localStorage.getItem('jalyuzi_site_title') || "Jalyuzi va Karnizlar katalogi";
        let tgOperator = localStorage.getItem('jalyuzi_tg_operator') || "telegram_username";

        const defaultCategories = [
            { name: "Turk SNJ", image: "https://via.placeholder.com/500x350/2c3e50/ffffff?text=Turk+SNJ" },
            { name: "Rollo", image: "https://via.placeholder.com/500x350/e67e22/ffffff?text=Rollo" },
            { name: "Combo xitoy", image: "https://via.placeholder.com/500x350/7f8c8d/ffffff?text=Combo+Xitoy" },
            { name: "Dikey", image: "https://via.placeholder.com/500x350/16a085/ffffff?text=Dikey" },
            { name: "Plisse", image: "https://via.placeholder.com/500x350/8e44ad/ffffff?text=Plisse" },
            { name: "Mexanizmlar", image: "https://via.placeholder.com/500x350/2980b9/ffffff?text=Mexanizmlar" },
            { name: "Karnizlar", image: "https://via.placeholder.com/500x350/27ae60/ffffff?text=Karnizlar" }
        ];

        const defaultProducts = [
            { id: 1, category: "Turk SNJ", model: "SNJ 5840", colors: ["SNJ 5840-101", "SNJ 5840-102"], image: "https://via.placeholder.com/400x300?text=SNJ+5840" },
            { id: 2, category: "Turk SNJ", model: "SNJ 5835", colors: ["SNJ 5835-201", "SNJ 5835-202"], image: "https://via.placeholder.com/400x300?text=SNJ+5835" },
            { id: 3, category: "Turk SNJ", model: "SNJ 5372", colors: ["SNJ 5372-01", "SNJ 5372-05"], image: "https://via.placeholder.com/400x300?text=SNJ+5372" }
        ];

        let categories = JSON.parse(localStorage.getItem('jalyuzi_categories')) || defaultCategories;
        let products = JSON.parse(localStorage.getItem('jalyuzi_products_db')) || defaultProducts;
        let siteBg = localStorage.getItem('jalyuzi_site_bg') || '';

        let activeCategory = null;
        let isAdminMode = false;

        // Dastlabki yuklashlar
        document.getElementById('siteTitleText').innerText = siteTitle;
        if(siteBg) { document.body.style.backgroundImage = `url('${siteBg}')`; }

        const categoriesGrid = document.getElementById('categoriesGrid');
        const categoriesView = document.getElementById('categoriesView');
        const productsView = document.getElementById('productsView');
        const productsGrid = document.getElementById('productsGrid');
        const searchInput = document.getElementById('searchInput');
        const adminToggleBtn = document.getElementById('adminToggleBtn');

        // Admin Toggle
        adminToggleBtn.addEventListener('click', () => {
            if(!isAdminMode) {
                const pass = prompt("Admin parolini kiriting:");
                if(pass === ADMIN_PASSWORD) {
                    isAdminMode = true;
                    document.body.classList.add('admin-mode');
                    adminToggleBtn.innerText = "✖️ Admin Paneldan Chiqish";
                } else if(pass !== null) { alert("Noto'g'ri parol!"); }
            } else {
                isAdminMode = false;
                document.body.classList.remove('admin-mode');
                adminToggleBtn.innerText = "⚙️ Admin Panel";
            }
            renderCategories();
            if(activeCategory) renderProducts();
        });

        // SAYT SARLAVHASINI TAHRIRLASH
        function editSiteTitle() {
            const newTitle = prompt("Yangi sayt sarlavhasini kiriting:", siteTitle);
            if(newTitle && newTitle.trim() !== '') {
                siteTitle = newTitle.trim();
                document.getElementById('siteTitleText').innerText = siteTitle;
                localStorage.setItem('jalyuzi_site_title', siteTitle);
            }
        }

        // TELEGRAM OPERATORNI TAHRIRLASH
        function openTgOperatorModal() {
            document.getElementById('tgUsernameInput').value = tgOperator;
            document.getElementById('tgModal').classList.add('active');
        }

        document.getElementById('tgForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const val = document.getElementById('tgUsernameInput').value.trim().replace('@', '');
            if(val) {
                tgOperator = val;
                localStorage.setItem('jalyuzi_tg_operator', tgOperator);
                alert("Operator username saqlandi: @" + tgOperator);
                closeModal('tgModal');
            }
        });

        // KATEGORIYALARNI CHIQRISH
        function renderCategories() {
            categoriesGrid.innerHTML = '';
            categories.forEach(cat => {
                const card = document.createElement('div');
                card.className = 'category-card';
                card.onclick = (e) => {
                    if(!e.target.classList.contains('btn-cat-edit')) {
                        openCategoryView(cat.name);
                    }
                };

                card.innerHTML = `
                    <button class="btn-cat-edit" onclick="openCatModal('${cat.name}')">✏️ Rasmni o'zgartirish</button>
                    <img src="${cat.image}" class="category-img" alt="${cat.name}">
                    <div class="category-title-overlay">
                        <span>${cat.name}</span>
                        <span style="font-size: 1rem; opacity: 0.8;">➡️</span>
                    </div>
                `;
                categoriesGrid.appendChild(card);
            });
        }

        function openCategoryView(catName) {
            activeCategory = catName;
            document.getElementById('currentCategoryTitle').innerText = catName + " bo'limi";
            categoriesView.style.display = 'none';
            productsView.classList.add('active');
            renderProducts();
        }

        function showCategoriesView() {
            activeCategory = null;
            productsView.classList.remove('active');
            categoriesView.style.display = 'block';
        }

        // MAHSULOTLARNI CHIZISH
        function renderProducts() {
            productsGrid.innerHTML = '';
            const query = searchInput.value.toLowerCase().trim();

            const filtered = products.filter(p => {
                const isCat = p.category === activeCategory;
                const matchesModel = p.model.toLowerCase().includes(query);
                const matchesColor = p.colors.some(c => c.toLowerCase().includes(query));
                return isCat && (matchesModel || matchesColor);
            });

            if(filtered.length === 0) {
                productsGrid.innerHTML = '<div style="grid-column: 1/-1; text-align:center; padding: 30px; background:white; border-radius:10px;">Ushbu bo\'limda hali mahsulotlar mavjud emas.</div>';
                return;
            }

            filtered.forEach(p => {
                const card = document.createElement('div');
                card.className = 'product-card';

                const optionsHTML = p.colors.map(c => `<option value="${c}">${c}</option>`).join('');

                card.innerHTML = `
                    <div class="prod-actions">
                        <button class="btn-action" style="background:var(--warning); color:#000;" onclick="openProductModalForEdit(${p.id})">✏️ Tahrirlash</button>
                        <button class="btn-action" style="background:var(--danger);" onclick="deleteProduct(${p.id})">🗑️ O'chirish</button>
                    </div>
                    <img src="${p.image}" class="product-img" alt="${p.model}">
                    <div class="product-body">
                        <div class="product-title">${p.model}</div>
                        <div class="color-select-label">Rang / Kodni tanlang:</div>
                        <select class="color-select" id="colorSelect_${p.id}">
                            ${optionsHTML}
                        </select>
                        <button class="btn-order-tg" onclick="sendToTelegram(${p.id})">
                            ✈️ Telegram orqali so'rash
                        </button>
                    </div>
                `;
                productsGrid.appendChild(card);
            });
        }

        // TELEGRAMGA YUBORISH FUNKSIYASI
        function sendToTelegram(productId) {
            const p = products.find(item => item.id === productId);
            if(!p) return;

            const selectedColor = document.getElementById(`colorSelect_${productId}`).value;
            const message = `Assalomu alaykum! Men katalogingizdan mahsulot tanladim:\n\n📌 *Kategoriya:* ${p.category}\n🏷️ *Model:* ${p.model}\n🎨 *Tanlangan rang/kod:* ${selectedColor}\n\nIltimos, ushbu model bo'yicha batafsil ma'lumot berishingizni so'rayman.`;

            const encodedMessage = encodeURIComponent(message);
            const tgUrl = `https://t.me/${tgOperator}?text=${encodedMessage}`;

            window.open(tgUrl, '_blank');
        }

        searchInput.addEventListener('input', renderProducts);

        // KATEGORIYA RASMI TAHRIRI
        function openCatModal(catName) {
            document.getElementById('editCatName').value = catName;
            document.getElementById('categoryModal').classList.add('active');
        }

        document.getElementById('categoryForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const catName = document.getElementById('editCatName').value;
            const file = document.getElementById('catImageFile').files[0];

            if(file) {
                const reader = new FileReader();
                reader.onload = function(evt) {
                    const idx = categories.findIndex(c => c.name === catName);
                    if(idx !== -1) {
                        categories[idx].image = evt.target.result;
                        localStorage.setItem('jalyuzi_categories', JSON.stringify(categories));
                        renderCategories();
                        closeModal('categoryModal');
                    }
                };
                reader.readAsDataURL(file);
            }
        });

        // SAYT FONI
        function triggerBgUpload() { document.getElementById('bgFileInput').click(); }

        function changeSiteBackground(input) {
            if(input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    siteBg = e.target.result;
                    document.body.style.backgroundImage = `url('${siteBg}')`;
                    localStorage.setItem('jalyuzi_site_bg', siteBg);
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        // MAHSULOT MODALI
        function populateCatSelect() {
            const select = document.getElementById('prodCategory');
            select.innerHTML = categories.map(c => `<option value="${c.name}">${c.name}</option>`).join('');
        }

        function openProductModalForAdd() {
            populateCatSelect();
            if(activeCategory) document.getElementById('prodCategory').value = activeCategory;
            document.getElementById('productModalTitle').innerText = "➕ Yangi Model Qo'shish";
            document.getElementById('editProductId').value = '';
            document.getElementById('productForm').reset();
            document.getElementById('productModal').classList.add('active');
        }

        function openProductModalForEdit(id) {
            populateCatSelect();
            const p = products.find(prod => prod.id === id);
            if(!p) return;

            document.getElementById('productModalTitle').innerText = "✏️ Modelni Tahrirlash";
            document.getElementById('editProductId').value = p.id;
            document.getElementById('prodCategory').value = p.category;
            document.getElementById('prodModel').value = p.model;
            document.getElementById('prodColors').value = p.colors.join(', ');
            document.getElementById('productModal').classList.add('active');
        }

        document.getElementById('productForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const id = document.getElementById('editProductId').value;
            const category = document.getElementById('prodCategory').value;
            const model = document.getElementById('prodModel').value;
            const colors = document.getElementById('prodColors').value.split(',').map(c => c.trim()).filter(c => c !== '');
            const file = document.getElementById('prodImage').files[0];

            if(id) {
                const idx = products.findIndex(p => p.id == id);
                if(idx !== -1) {
                    products[idx].category = category;
                    products[idx].model = model;
                    products[idx].colors = colors;
                    if(file) {
                        const reader = new FileReader();
                        reader.onload = function(evt) {
                            products[idx].image = evt.target.result;
                            saveProducts();
                        };
                        reader.readAsDataURL(file);
                    } else { saveProducts(); }
                }
            } else {
                if(file) {
                    const reader = new FileReader();
                    reader.onload = function(evt) {
                        products.unshift({
                            id: Date.now(),
                            category: category,
                            model: model,
                            colors: colors,
                            image: evt.target.result
                        });
                        saveProducts();
                    };
                    reader.readAsDataURL(file);
                } else { alert("Iltimos, rasm yuklang!"); }
            }
        });

        function deleteProduct(id) {
            if(confirm("Ushbu modelni o'chirmoqchimisiz?")) {
                products = products.filter(p => p.id !== id);
                saveProducts();
            }
        }

        function saveProducts() {
            localStorage.setItem('jalyuzi_products_db', JSON.stringify(products));
            closeModal('productModal');
            if(activeCategory) renderProducts();
        }

        function closeModal(modalId) {
            document.getElementById(modalId).classList.remove('active');
        }

        // Ilk yuklanish
        renderCategories();
    </script>
</body>
</html>
