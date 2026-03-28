# ME PRO NID NOI — Django Backend

## 🚀 วิธีติดตั้งและรัน

### 1. ติดตั้ง Dependencies
```bash
pip install -r requirements.txt
```

### 2. สร้างฐานข้อมูล
```bash
python manage.py makemigrations
python manage.py migrate
```

### 3. สร้าง Admin Account
```bash
python manage.py createsuperuser
```

### 4. ใส่ข้อมูลตัวอย่าง (สินค้า + หมวดหมู่)
```bash
python manage.py seed_data
```

### 5. รันเซิร์ฟเวอร์
```bash
python manage.py runserver
```

เปิดเบราว์เซอร์ที่ → http://127.0.0.1:8000/

---

## 📁 โครงสร้างโปรเจกต์

```
mepronicnoi_backend/
├── manage.py
├── requirements.txt
├── db.sqlite3                    ← ฐานข้อมูล (auto)
├── media/                        ← รูปภาพที่อัปโหลด
├── mepronicnoi/                  ← Project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── store/                        ← Main App
    ├── models.py                 ← Category, Product, Order, OrderItem
    ├── views.py                  ← Views + API Endpoints
    ├── urls.py                   ← URL Routes
    ├── forms.py                  ← OrderForm, RegisterForm
    ├── admin.py                  ← Admin Panel config
    ├── management/commands/
    │   └── seed_data.py          ← ข้อมูลตัวอย่าง
    └── templates/store/
        ├── base.html             ← Layout หลัก (Navbar, Cart, Footer)
        ├── home.html             ← หน้าแรก
        ├── products.html         ← หน้าสินค้า
        ├── checkout.html         ← หน้าชำระเงิน
        ├── order_success.html    ← หน้าสั่งซื้อสำเร็จ
        ├── login.html            ← เข้าสู่ระบบ
        ├── register.html         ← สมัครสมาชิก
        ├── my_orders.html        ← ประวัติการสั่งซื้อ
        ├── product_modal.html    ← Modal popup สินค้า
        └── modal_js.html         ← JavaScript สำหรับ Modal
```

---

## 🌐 URL Routes

| URL | คำอธิบาย |
|-----|----------|
| `/` | หน้าแรก |
| `/products/` | หน้าสินค้าทั้งหมด |
| `/products/?category=footwear` | กรองตามหมวดหมู่ |
| `/products/?q=basketball` | ค้นหาสินค้า |
| `/checkout/` | หน้าชำระเงิน |
| `/order/success/<id>/` | หน้าสั่งซื้อสำเร็จ |
| `/my-orders/` | ประวัติการสั่งซื้อ (ต้อง login) |
| `/login/` | เข้าสู่ระบบ |
| `/register/` | สมัครสมาชิก |
| `/logout/` | ออกจากระบบ |
| `/admin/` | Admin Panel |

## 🔌 API Endpoints (JSON)

| Method | URL | คำอธิบาย |
|--------|-----|----------|
| GET | `/api/products/` | ดึงสินค้าทั้งหมด |
| GET | `/api/products/<id>/` | ข้อมูลสินค้าชิ้นเดียว |
| GET | `/api/search/?q=...` | ค้นหาสินค้า |
| GET | `/api/cart/` | ดูตะกร้าสินค้า |
| POST | `/api/cart/add/` | เพิ่มสินค้าลงตะกร้า |
| POST | `/api/cart/remove/` | ลบสินค้าออกจากตะกร้า |

---

## ⚙️ Admin Panel

เข้าที่ http://127.0.0.1:8000/admin/ เพื่อ:
- เพิ่ม/แก้ไข/ลบสินค้า
- จัดการหมวดหมู่
- ดูและอัปเดตสถานะออร์เดอร์
- จัดการสมาชิก

---

## 🔧 เชื่อมต่อ Frontend เดิม

เพิ่ม JavaScript นี้ในไฟล์ `products.js` เดิม:

```javascript
// ดึงสินค้าจาก Django API
async function loadProductsFromAPI() {
    const res = await fetch('http://127.0.0.1:8000/api/products/');
    const data = await res.json();
    // render สินค้าลงใน product-grid
}

// เพิ่มสินค้าลงตะกร้า
async function addToCartAPI(productId, size, qty) {
    const res = await fetch('http://127.0.0.1:8000/api/cart/add/', {
        method: 'POST',
        headers: {'Content-Type': 'application/json', 'X-CSRFToken': getCookie('csrftoken')},
        body: JSON.stringify({product_id: productId, size, qty})
    });
    return await res.json();
}
```
