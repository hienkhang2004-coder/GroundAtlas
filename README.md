# GroundAtlas — Phần mềm Phân tích Khu đất Kiến trúc (Miễn phí 100%)

> **Miễn phí 100% cho cộng đồng Kiến trúc & Quy hoạch (`v2.6.3`)!**
> Toàn bộ tính năng **GroundAtlas Desktop (C++20 / Qt 6.8 / OpenGL 3.3 / MapLibre Native)** và **GroundAtlas Web** đều đã mở khóa trọn vẹn — **không cần mã bản quyền, không giới hạn xuất file**.

<p align="center">
  <a href="https://github.com/hienkhang2004-coder/GroundAtlas/raw/main/GroundAtlas-Desktop-2.6.3-Setup.exe">
    <strong>⬇ Tải bản cài Windows x64 miễn phí (v2.6.3 · 48.21 MB)</strong>
  </a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/hienkhang2004-coder/GroundAtlas/raw/main/GroundAtlas-Desktop-2.6.3-Portable-Win64.zip">
    <strong>📦 Bản Portable (.zip · 58.09 MB)</strong>
  </a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://groundatlas.groundatlas.workers.dev/">
    <strong>🌐 Mở bản Web (Miễn phí 100%)</strong>
  </a>
</p>

---

## Hình ảnh thực tế trên GPU

![GroundAtlas Desktop 3D Quy hoạch Hà Nội và Đổ bóng 4096px](docs/screenshots/desktop-3d-quyhoach.png)

| Đồ họa 3D Kiến trúc & 69 Sơ đồ | Mặt cắt A–A' trực tiếp (Dark Studio) |
|---|---|
| ![Archviz Showcase](docs/screenshots/desktop-archviz.png) | ![Live Section Dark](docs/screenshots/desktop-section-dark.png) |

---

## Toàn bộ tính năng mở khóa 100% miễn phí

### GroundAtlas Desktop Native `v2.6.3` (Windows x64 · 0% Electron / 0% WebView)
- **Mới ở `v2.6.3` — Quy hoạch phân loại đủ mã đất, Bảng chú giải ngoài & Quản lý nhiều lớp GeoJSON (GIS / Earth Engine):**
  - **Phân loại đầy đủ mã đất quy hoạch VN & chú giải tới 16 loại đất:** ưu tiên nhận diện chính xác Y tế (`YT`), Giáo dục (`GD`), Thể dục thể thao (`TDTT`), Công nghiệp/CCN (`CN`), Nông nghiệp/SXN (`NN`), ANQP, Tôn giáo (`TON`), HTKT/XLNT, Cây xanh (`CX`), Mặt nước (`MN`), Giao thông (`GT`) trước nhóm Công cộng (`CC`); hiển thị đủ tên tiếng Việt & `%` diện tích.
  - **Điều khiển nhãn chống đè chữ & Bảng chú giải bên ngoài:** chọn chế độ nhãn (`Tự động` tự ẩn khi `> 25` lô nhỏ, `Tắt`, `Chỉ mã đất`, `Mã + chiều cao`), chỉnh cỡ chữ `5.5–16 pt`, lọc chống chồng chéo ưu tiên lô lớn; chọn vị trí chú giải (`Bảng ngoài bên phải`, `Thanh chú giải dưới` tự xuống dòng, hoặc `Ẩn`).
  - **Lớp tùy chỉnh (GIS / Google Earth Engine) & quản lý độc lập từng file GeoJSON:** thêm vai trò thứ 8 `Lớp tùy chỉnh (GIS / GEE)` tự nhận diện màu ngập lụt/nhiệt/NDVI; hỗ trợ bật/tắt checkbox, đổi màu, chỉnh độ mờ (`10–100%`) và đẩy lên/xuống thứ tự chồng lớp cho từng file GeoJSON riêng lẻ.
- **Bộ đọc GeoJSON Quy hoạch toàn diện (`v2.6.2`):** tự đồng bộ và lên màu ngay khi nạp GeoJSON vai trò `Quy hoạch` ở mục Lớp dữ liệu; đọc đủ mọi kiểu tên cột mã đất VN không phân biệt hoa/thường/dấu (`KYHIEU`, `LOAIDAT`, `MA_DAT`, `MUC_DICH`, `CHUC_NANG`…), tôn trọng màu gốc (`fill`/`color`), ghép nhãn `Point` trong lòng ô đất, hỗ trợ `GeometryCollection`, VN-2000 đủ 63 tỉnh (tự sửa đảo trục X/Y) và Web Mercator `EPSG:3857`.
- **Nâng cấp lớn xuất SketchUp `.SKP` chuẩn render & Vá ổn định GPU (`v2.6.1`):** bổ sung tum kỹ thuật mái, mái dốc nhà thấp tầng, băng kính mặt đứng quanh khu đất, đèn đường, vạch kẻ đường, mũi tên Bắc & thước tỉ lệ (tự ẩn theo Scene); vá triệt để báo giả `basemap-timeout`, `crash-sentinel` trên card RTX và lỗi màn hình đen Intel `GL_INVALID_ENUM 1280`.
- **12 Phong cách Diễn họa 3D đa sắc & viền nét kiến trúc:** Băng hà, Mô hình gỗ, Gốm lam, Đầm phá, Giấy điệp, Hoàng hôn, Bauhaus (Đỏ · Vàng · Lam), In báo, Bản vẽ xanh (Cyanotype), Đồng oxy hóa, Mùa lúa chín, Tím cực quang — phối màu đa sắc cố định theo từng công trình + dựng cạnh viền mực 3D trực tiếp bằng OpenGL.
- **Nhập ranh khu đất theo tọa độ VN-2000 (đủ 63 tỉnh thành):** dán trực tiếp bảng tọa độ góc ranh từ Sổ đỏ / Trích đo / Excel (tự nhận biết đảo trục X/Y) hoặc mở file AutoCAD `.DXF` / `.CSV` / `.TXT`, quy đổi chuẩn 7 tham số Helmert (QĐ 05/2007/QĐ-BTNMT), đo sẵn diện tích & kích thước cạnh và tự bay bản đồ tới khu đất.
- **Thuần mã máy C++20 / OpenGL 3.3 (180–500 Hz):** khởi động tức thì, chạy trực tiếp trên GPU Windows, đổ bóng mềm Poisson PCF **4096px** và bầu trời vật lý giờ vàng mượt từng phút.
- **Nạp khu đất OpenStreetMap toàn cầu siêu tốc (~2 giây):** tích hợp OSM REST API v0.6 + tự chia lưới 2×2 cho khu vực dày đặc + 4 máy chủ Overpass dự phòng.
- **Xưởng xuất file Kiến trúc & Render toàn diện (Mở khóa 100%):**
  - **SketchUp gốc (`.SKP` nhị phân 1:1):** chống trùng mặt, tường chắn mái parapet, chỉ phân tầng, 5 Scene góc nhìn, nắng đổ bóng theo tọa độ thật, tích hợp sẵn thư viện **29 mẫu cây 2D pastel, ô tô low-poly & 20 mẫu người 2D**.
  - **AutoCAD (`.DXF` 21 lớp):** gộp bó vỉa đường, tim đường nét đứt, tên phố, nhãn tầng, đồng mức, mũi tên Bắc & khung tên.
  - **Blender 5.2 (`.BLEND`), glTF PBR (`.GLB`), `.OBJ + .MTL`, `.DAE`:** tách sẵn Collection/Node theo lớp, vật liệu PBR vật lý cho Lumion / D5 / Twinmotion / Rhino / 3ds Max.
  - **In 3D (`.STL` khối đặc kín nước chuẩn 200 mm), Vector phân lớp Illustrator/Figma (`.SVG` 13 layer) & Cắt Laser 3 tầng cao**, cùng ảnh **4K/8K Alpha PNG**, **PDF A3**, **GIF Timelapse nắng 3D** và **Bộ hồ sơ 8 tệp 1-click**.
- **Nhập trực tiếp mô hình 3D SketchUp (`.skp`):** kéo thả thẳng file `.skp`, `.dae`, `.obj`, `.glb`, `.stl` (hỗ trợ tối đa tới **1,5 triệu tam giác**) vào hiện trạng khu đất thật.
- **Đè lớp Quy hoạch sử dụng đất 1-Click (2D & 3D):** bật/tắt nhanh lớp quy hoạch Hà Nội (`qhpk`, `khsdd`, `qhct`) hoặc dán **Custom XYZ Tile URL** hợp pháp riêng.
- **Cắt mặt cắt A–A' sống & Concept Massing 3D:** kéo mặt cắt trực tiếp trên viewport 3D, dựng khối phương án tự tính diện tích sàn, mật độ xây dựng (BCR) & hệ số sử dụng đất (FAR).

### GroundAtlas Web (`https://groundatlas.groundatlas.workers.dev`)
- Mở khóa 100% miễn phí cho mọi tài khoản Google: bán kính **R ≤ 3 km**, vẽ ranh **đa giác tùy ý**, xuất **PNG 4K**, **SVG**, **ZIP SVG**, **CAD DXF**, **mô hình 3D (GLB / OBJ / Rhino 3DM / DAE)**, **Slide PPTX Studio**, **Bóc tách lớp 3D**, **Camera kiến trúc (Axon/Iso/1P/2P)** & **CFD 2D/3D**.

---

## Cài đặt & Nâng cấp (Windows 10 / 11 64-bit)

- Nếu máy bạn đang cài bản `2.3.x`, `2.4.0`, `2.5.0`, `2.6.0`, `2.6.1` hoặc `2.6.2`: chỉ cần tải bộ cài **`v2.6.3`** bên dưới và cài đè — ứng dụng tự giữ toàn bộ dự án đang có.
- **Tùy chọn 1 — Bộ cài tiêu chuẩn (Khuyên dùng, 48.21 MB):** Tải [`GroundAtlas-Desktop-2.6.3-Setup.exe`](https://github.com/hienkhang2004-coder/GroundAtlas/raw/main/GroundAtlas-Desktop-2.6.3-Setup.exe) và chạy trực tiếp (không cần quyền Admin, tự tạo shortcut Desktop, Start Menu & liên kết file `.gatlas`).
- **Tùy chọn 2 — Bản Portable không cần cài đặt (58.09 MB):** Tải [`GroundAtlas-Desktop-2.6.3-Portable-Win64.zip`](https://github.com/hienkhang2004-coder/GroundAtlas/raw/main/GroundAtlas-Desktop-2.6.3-Portable-Win64.zip) → giải nén → mở `GroundAtlas.exe` chạy ngay.

### 🛡️ Lưu ý khi Windows hiện cảnh báo xanh (Windows SmartScreen)

Vì **GroundAtlas Desktop** là dự án cộng đồng phi lợi nhuận độc lập chưa mua chứng chỉ EV Code Signing trả phí của Microsoft, lần đầu mở file vừa tải từ mạng Windows có thể hiện bảng xanh **"Windows protected your PC" (*Unknown publisher*)**. Ứng dụng sạch 100% (thuần mã máy C++20/Qt6/OpenGL):

1. **Cách nhanh nhất:** Bấm **`More info` (Thông tin thêm)** → bấm **`Run anyway` (Vẫn chạy)**.
2. **Hoặc bỏ chặn trước khi mở:** Chuột phải vào file vừa tải → **Properties (Thuộc tính)** → tích **`Unblock` (Bỏ chặn)** → **Apply → OK**.
3. **Kiểm chứng toàn vẹn tệp (`SHA-256`) & Quét VirusTotal:**

| Tệp phát hành | Dung lượng | Mã băm `SHA-256` ([`SHA256SUMS.txt`](SHA256SUMS.txt)) | Kiểm tra |
|---|---:|---|---|
| `GroundAtlas-Desktop-2.6.3-Setup.exe` | 48.21 MB | `9e79e117435bf1ab0e513c73edb4d43bf9a285f7d8819b7a0b03c0a704321be8` | [VirusTotal ↗](https://www.virustotal.com/gui/file/9e79e117435bf1ab0e513c73edb4d43bf9a285f7d8819b7a0b03c0a704321be8) |
| `GroundAtlas-Desktop-2.6.3-Portable-Win64.zip` | 58.09 MB | `5f602effac77aa2d33becb6bd3b9e202c97ea0ca96145f1cd1a4ea114134b852` | [VirusTotal ↗](https://www.virustotal.com/gui/file/5f602effac77aa2d33becb6bd3b9e202c97ea0ca96145f1cd1a4ea114134b852) |

---

## ☕ Ủng hộ dự án (Hoàn toàn tự nguyện) & Tri ân

- **Cảm ơn chân thành các Early Supporters** (các anh chị kiến trúc sư và các bạn sinh viên đã mua gói / ủng hộ trong giai đoạn đầu) — sự tin tưởng của mọi người đã giúp dự án có nguồn lực hạ tầng để mở miễn phí 100% cho cả cộng đồng.
- Bạn không bao giờ bị giới hạn tính năng hay bắt buộc đóng góp. Nếu GroundAtlas giúp đồ án của bạn đỡ vất vả hơn, bạn có thể mời tác giả ly cà phê duy trì máy chủ dữ liệu & bản đồ tại [trang Ủng hộ dự án](https://groundatlas.groundatlas.workers.dev/account.html#support-project) hoặc qua chuyển khoản **MB Bank · `0978786930` · `BẠCH THÁI KHANG`** (nội dung: `UNG HO GROUNDATLAS`).

## Giấy phép nguồn mở & Dữ liệu

Chi tiết giấy phép các thư viện nguồn mở được sử dụng (Qt 6.8 LGPLv3 liên kết động, MapLibre Native BSD-2, Monocypher CC0/BSD-2, Earcut ISC, OpenStreetMap ODbL 1.0) xem tại tệp [`LICENSES.txt`](LICENSES.txt).
