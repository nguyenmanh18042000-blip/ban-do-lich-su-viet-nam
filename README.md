# Bản Đồ Lịch Sử Việt Nam

Website tra cứu sự kiện lịch sử Việt Nam trên bản đồ tương tác, kèm trang quản trị dữ liệu và trắc nghiệm lịch sử.

**Thực hiện:** Nhóm 02 - Kỹ thuật phần mềm ứng dụng (Đại học Bách khoa Hà Nội).

## Yêu cầu

- **Node.js** 18+
- **SQLite** (tích hợp sẵn qua thư viện `sqlite3`, không cần cài đặt database server ngoài)

## Cài đặt nhanh

```bash
# 1. Cài dependency
npm install

# 2. Tạo file cấu hình từ mẫu (nếu chưa có .env)
cp .env.example .env        # Windows (cmd): copy .env.example .env

# 3. Khởi động (server tự kết nối SQLite, tạo bảng + tài khoản admin + dữ liệu mẫu nếu DB trống)
npm start
```

Khi chạy đúng, terminal sẽ in ra `Da ket noi SQLite database "..."` và `Server listening on port 3000`.

Truy cập:
- **Bản đồ công khai:**  (manh / manh180406)
- **Quản trị:** http://localhost:3000/admin (mặc định `admin` / `admin123`)

## Cấu trúc dự án

```
├── config/database.js      # Kết nối SQLite (helpers + transaction)
├── database/               # File cơ sở dữ liệu SQLite (history_map.sqlite)
├── models/                 # Truy vấn DB + schema + seed
├── controllers/            # Xử lý logic API
├── routes/index.js         # Gom tất cả API routes
├── middleware/             # Auth JWT, validate, upload
├── public/
│   ├── index.html          # Bản đồ công khai
│   ├── admin.html          # Quản trị
│   ├── data/               # GeoJSON lãnh thổ đã style
│   └── js/api.js           # Helper dùng chung frontend
├── map/                    # Dữ liệu bản đồ gốc (GeoJSON / QGIS)
└── server.js               # Entry point
```

## Chức năng chính

| Nhóm | Mô tả |
|------|--------|
| **Bản đồ tương tác** | Leaflet + OpenStreetMap + GeoJSON lãnh thổ, marker theo loại sự kiện, timeline theo năm |
| **Tra cứu & lọc** | Tìm theo từ khoá, loại, khoảng năm, danh bạ nhân vật lịch sử |
| **Chi tiết sự kiện** | Mô tả, diễn biến, sự kiện con, nhân vật, nguồn, hình ảnh, chia sẻ link |
| **Quiz lịch sử** | Làm bài trắc nghiệm theo đề (khi đăng nhập), chấm điểm và lưu lịch sử |
| **Góp ý** | Khách gửi góp ý/báo lỗi; admin xử lý trong trang quản trị |
| **Quản trị** | CRUD sự kiện, nhân vật, diễn biến, upload ảnh, bản nháp/xuất bản, xuất JSON |

## Biến môi trường

| Biến | Mặc định | Ý nghĩa |
|------|----------|---------|
| `PORT` | `3000` | Cổng chạy server |
| `DB_PATH` | `database/history_map.sqlite` | Đường dẫn file SQLite |
| `JWT_SECRET` | — | **Bắt buộc đổi** khi deploy |
| `SEED_SAMPLE` | `1` | Tắt nạp dữ liệu mẫu: `0` |
