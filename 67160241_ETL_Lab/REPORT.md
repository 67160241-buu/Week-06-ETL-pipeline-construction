# ETL Lab Report

Student ID: 67160241
Name: อรปรียา คล้ายสุวรรณ

## 1. Data Quality Problems Found
- province เขียนไม่ตรงกัน (Bangkok / BKK / bangkok / กรุงเทพฯ ฯลฯ)
- email และ province บางแถวว่าง (customer_id ซ้ำ 2 ราย: C004, C009)
- price ใน products.json บางตัวเป็น string มี comma ("1,299.00") และ category บางตัวเป็น null
- order_date รูปแบบไม่ตรงกัน 5 แบบ (YYYY/MM/DD, DD/MM/YYYY, YYYY-MM-DD, DD-Mon-YYYY) และมีค่า "not-a-date"
- orders มี qty ติดลบ, unit_price ติดลบ, discount_pct เกิน 100
- order_id ซ้ำ 3 รายการ (O0011, O0041, O0101)
- orders อ้างอิง customer_id / product_id ที่ไม่มีจริง (C999, P999)
- stores table ใน store.db มี 3 สาขา (Bangsaen/Chonburi, Bangkok Center/Bangkok, Rayong/Rayong)

## 2. Cleaning / Transformation Rules
- customers: ลบ customer_id ซ้ำ (เก็บแถวแรก), map province ผ่าน PROVINCE_MAP → ค่ามาตรฐาน, ถ้า map ไม่ได้หรือว่าง → "Unknown", email ว่าง → "N/A"
- products: flatten JSON (category.name → category, pricing.price → price), แปลง price เป็น numeric (ตัด comma ออก), category ว่าง/null → "Unknown"
- orders: ลบ order_id ซ้ำ (เก็บแถวแรก), parse date ด้วย 4 รูปแบบที่พบ, status → lowercase
- reject แถวที่ qty<=0, unit_price<=0, discount_pct<0 หรือ>100, หรือ parse date ไม่ได้
- กรองเฉพาะ status paid/completed เข้าสู่ sales, join กับ customers/products แล้ว reject แถวที่ customer_id หรือ product_id ไม่มีใน master
- คำนวณ gross_amount, discount_amount, sales_amount ตามสูตรที่กำหนด

## 3. Rejected Records
จำนวน: 7 รายการ

เหตุผลหลัก: order_id ซ้ำ 3, qty ติดลบ 1, discount_pct เกิน 100 1, date parse ไม่ได้ 1, unit_price ติดลบ 1
(หมายเหตุ: order ที่อ้างอิง C999/P999 มีสถานะ cancelled อยู่แล้ว จึงถูกกรองออกตั้งแต่ขั้น filter status ก่อนถึงขั้นตรวจ unknown customer/product)

## 4. ETL Validation
- Valid transformed rows: 100
- Warehouse rows: 100
- Duplicate order_id: 0
- Source total sales: 192074.66
- Warehouse total sales: 192074.66
- Validation status: PASS

## 5. Idempotency Test
จำนวน fact_sales หลัง run ครั้งที่ 1: 100

จำนวน fact_sales หลัง run ครั้งที่ 2: 100

อธิบายผล: จำนวนไม่เพิ่มขึ้น เพราะ load.py ใช้ order_id เป็น PRIMARY KEY ใน fact_sales และใช้ INSERT OR REPLACE (upsert) แทน INSERT ธรรมดา รัน pipeline ซ้ำกี่ครั้งก็จะอัปเดตแถวเดิมแทนการเพิ่มแถวใหม่
