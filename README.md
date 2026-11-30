# GroundAtlas Desktop — Native C++20 Architectural Site Analysis Workstation

> **100% Pure Compiled Native C++20 / Qt 6.8 / OpenGL 3.3 / MapLibre Native (0% Electron · 0% WebView)**
> Nạp hiện trạng khu đất OpenStreetMap toàn cầu trong 2 giây, đè lớp quy hoạch 2D/3D, nhập trực tiếp SketchUp `.skp`, cắt mặt cắt A–A' sống và xuất trọn Bộ hồ sơ kiến trúc 8 tệp chỉ với 1 cú bấm.

<p align="center">
  <a href="https://github.com/hienkhang2004-coder/GroundAtlas/raw/main/GroundAtlas-Desktop-2.4.0-Setup.exe">
    <strong>⬇ Tải bản cài Windows x64 miễn phí (v2.4.0 · 48.4 MB)</strong>
  </a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://groundatlas-license-server.groundatlas.workers.dev/">
    <strong>⚡ Mua bản quyền Pro Trọn đời 2.x (Early Bird 99.000đ)</strong>
  </a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://groundatlas.groundatlas.workers.dev/">
    <strong>🌐 Phiên bản Web</strong>
  </a>
</p>

---

## Hình ảnh thực tế trên GPU

![GroundAtlas Desktop 3D Quy hoạch Hà Nội và Đổ bóng 4096px](docs/screenshots/desktop-3d-quyhoach.png)

| Đồ họa 3D Kiến trúc & 69 Sơ đồ | Mặt cắt A–A' trực tiếp (Dark Studio) |
|---|---|
| ![Archviz Showcase](docs/screenshots/desktop-archviz.png) | ![Live Section Dark](docs/screenshots/desktop-section-dark.png) |

---

## Tính năng nổi bật (Độc quyền bản Desktop Native)

- **Thuần mã máy C++20 / OpenGL 3.3 (180–500 Hz):** khởi động tức thì, chạy trực tiếp trên GPU Windows, đổ bóng mềm Poisson PCF **4096px** và bầu trời vật lý giờ vàng mượt từng phút.
- **Nạp khu đất OpenStreetMap toàn cầu siêu tốc (~2 giây):** tích hợp OSM REST API v0.6 + tự chia lưới 2×2 cho khu vực dày đặc + 4 máy chủ Overpass dự phòng.
- **Đè lớp Quy hoạch sử dụng đất 1-Click (2D & 3D):** hỗ trợ bật/tắt nhanh lớp quy hoạch Hà Nội (`qhpk`, `khsdd`, `qhct`) hoặc dán **Custom XYZ Tile URL** hợp pháp riêng, phủ trực tiếp lên Bản đồ, 2D và phối cảnh 3D có bóng đổ thật.
- **Nhập trực tiếp mô hình 3D SketchUp (`.skp`):** kéo thả thẳng file `.skp`, `.dae`, `.obj`, `.glb`, `.stl` (hỗ trợ tối đa tới **1,5 triệu tam giác**) vào hiện trạng khu đất thật.
- **Cắt mặt cắt A–A' sống & Concept Massing 3D:** kéo mặt cắt trực tiếp trên viewport 3D, dựng khối phương án tự tính diện tích sàn, mật độ xây dựng (BCR) & hệ số sử dụng đất (FAR).
- **Xưởng xuất file Kiến trúc / Render toàn diện (Mới từ `v2.4.0`):**
  - **SketchUp gốc (`.SKP` nhị phân 1:1):** chống trùng mặt, tường chắn mái parapet, chỉ phân tầng, 5 Scene góc nhìn, nắng đổ bóng theo tọa độ thật, tích hợp sẵn thư viện **29 mẫu cây 2D pastel, ô tô low-poly & 20 mẫu người 2D**.
  - **AutoCAD (`.DXF` 21 lớp):** gộp bó vỉa đường, tim đường nét đứt, tên phố, nhãn tầng, đồng mức, mũi tên Bắc & khung tên.
  - **Blender (`.BLEND`), glTF PBR (`.GLB`), `.OBJ + .MTL`, `.DAE`:** tách sẵn Collection/Node theo lớp, vật liệu PBR vật lý cho Lumion / D5 / Twinmotion / Rhino / 3ds Max.
  - **In 3D (`.STL` khối đặc kín nước chuẩn 200 mm), Vector phân lớp Illustrator/Figma (`.SVG` 13 layer) & Cắt Laser 3 tầng cao**, cùng ảnh 4K/8K Alpha PNG, PDF A3 & GIF Timelapse nắng 3D.
- **Tự động báo cập nhật ngay trong app:** miễn phí mọi bản vá lỗi & tính năng mới dòng `2.x`; cài đè tự động giữ nguyên bản quyền Pro đã kích hoạt trên máy.

---

## So sánh Bản Free vs Bản Pro (Mua đứt 1 lần · Trọn đời 2.x)

| Tính năng | Bản Free (0đ · Vĩnh viễn) | Bản Pro Trọn đời 2.x (1 Seat = 1 Máy) |
|---|:---:|:---:|
| Xem bản đồ toàn cầu & Nạp khu đất OSM mọi vị trí | ✅ Không giới hạn | ✅ Không giới hạn |
| Khung nhìn 2D / 3D / Tách tầng / Xoay nắng 180Hz / 69 sơ đồ | ✅ Full | ✅ Full |
| Bật/tắt lớp Quy hoạch (2D & 3D) + Xem mặt cắt live | ✅ Full | ✅ Full |
| Xuất CAD `.DXF` 3D, SketchUp `.DAE`, `.GLB`/`.STL`, Laser Cut | 🔒 | ✅ Không giới hạn |
| Xuất ảnh 4K / 8K Alpha PNG, Báo cáo PDF A3, GIF, **Bộ 8 tệp 1-click** | 🔒 | ✅ Không giới hạn |
| Nhập trực tiếp `.skp` / 3D & Dựng khối Massing FAR/BCR | 🔒 | ✅ Không giới hạn |
| Chạy Offline 14 ngày · Tự chuyển máy (2 lần / 6 tháng) | — | ✅ Có sẵn |

- **Đợt 1 · Early Bird (100 suất đầu):** Cá nhân `1 Seat` chỉ **99.000đ** · Nhóm `3 Seats` **249.000đ** · Studio `5 Seats` **399.000đ** · Công ty `10 Seats` **690.000đ**.
- Thanh toán **VietQR** đối soát tự động — nhận mã bản quyền `GA2X-XXXX-XXXX-XXXX` ngay sau 5 giây tại [trang bản quyền chính thức](https://groundatlas-license-server.groundatlas.workers.dev/).

---

## Yêu cầu hệ thống & Cài đặt

- **Hệ điều hành:** Windows 10 / 11 (64-bit) — **tương thích mọi cấu hình từ `v2.3.3`** (NVIDIA, AMD Radeon, Intel HD/UHD/Iris Xe, màn hình DPI lẻ 125%/150%/175%, tự động tự cứu lỗi driver GPU, bản đồ ảnh CPU dự phòng chống đen nền và **Chế độ An toàn Software OpenGL** cho máy đời cũ / máy ảo / RDP).
- **Tùy chọn 1 — Bộ cài tiêu chuẩn (Khuyên dùng, 48.4 MB):** Tải [`GroundAtlas-Desktop-2.4.0-Setup.exe`](https://github.com/hienkhang2004-coder/GroundAtlas/raw/main/GroundAtlas-Desktop-2.4.0-Setup.exe) và mở chạy trực tiếp — không cần quyền Admin, tự tạo biểu tượng Desktop, Start Menu và liên kết file `.gatlas`.
- **Tùy chọn 2 — Bản Portable không cần cài đặt (58.0 MB):** Tải [`GroundAtlas-Desktop-2.4.0-Portable-Win64.zip`](https://github.com/hienkhang2004-coder/GroundAtlas/raw/main/GroundAtlas-Desktop-2.4.0-Portable-Win64.zip) → giải nén → mở `GroundAtlas.exe` chạy ngay.

### 🛡️ Lưu ý khi Windows hiện cảnh báo xanh (Windows SmartScreen / Smart App Control)

Vì **GroundAtlas Desktop** là phần mềm độc lập mới phát hành chưa gắn chứng chỉ ký số trả phí của Microsoft, lần đầu mở file vừa tải từ mạng Windows có thể hiện màn hình xanh **"Windows protected your PC" (*Unknown publisher*)**. Ứng dụng hoàn toàn sạch 100% (thuần mã máy C++20/Qt6/OpenGL):

1. **Cách nhanh nhất (SmartScreen):** Bấm chữ **`More info` (Thông tin thêm)** → bấm nút **`Run anyway` (Vẫn chạy)** để cài đặt bình thường.
2. **Hoặc bỏ chặn trước khi mở:** Chuột phải vào file vừa tải → chọn **Properties (Thuộc tính)** → ở góc dưới tích ô **`Unblock` (Bỏ chặn)** → bấm **Apply → OK**, rồi mở file (nếu dùng bản `.zip`, hãy `Unblock` file `.zip` trước khi giải nén).
3. **Kiểm chứng toàn vẹn tệp (`SHA-256`) & Quét VirusTotal:**

| Tệp phát hành | Dung lượng | Mã băm `SHA-256` ([`SHA256SUMS.txt`](SHA256SUMS.txt)) | Kiểm tra |
|---|---:|---|---|
| `GroundAtlas-Desktop-2.4.0-Setup.exe` | 48.39 MB | `72165b0cd050eea957b90681760606591a03e20d151e2e98ce9bf6f4eb6b2c78` | [VirusTotal ↗](https://www.virustotal.com/gui/file/72165b0cd050eea957b90681760606591a03e20d151e2e98ce9bf6f4eb6b2c78) |
| `GroundAtlas-Desktop-2.4.0-Portable-Win64.zip` | 57.95 MB | `3fb5cdbf79a550791117af6e57510436b772518067c8cccc1bee7daa547ac884` | [VirusTotal ↗](https://www.virustotal.com/gui/file/3fb5cdbf79a550791117af6e57510436b772518067c8cccc1bee7daa547ac884) |

## Giấy phép nguồn mở & Dữ liệu

Chi tiết giấy phép các thư viện nguồn mở được sử dụng (Qt 6.8 LGPLv3 liên kết động, MapLibre Native BSD-2, Monocypher CC0/BSD-2, Earcut ISC, OpenStreetMap ODbL 1.0) xem tại tệp [`LICENSES.txt`](LICENSES.txt).
