# HCMC_3D_DIGITAL_TWIN — Bản Sao Số 3D TP. Hồ Chí Minh (WebGL Three.js r128)

Trình xem tương tác 3D trực tuyến cho **Bản Sao Số 3D TP. Hồ Chí Minh (`HCMC_3D_DIGITAL_TWIN`)**:
- **Link cố định GitHub Pages:** `https://phietgemini-rgb.github.io/hcmc-3d-digital-twin/`
- **Repository:** `https://github.com/phietgemini-rgb/hcmc-3d-digital-twin`
- **Quy mô xuất bản (`v3.21`):** `143` ô quy hoạch (`572 km²`), `341` tiểu ô LOD3 PBR (`100%` Draco), `123` tệp GLB công trình biểu tượng (`122` mục chỉ mục `world-index.json`, `~871 MB`, `0` tệp > 95 MB).
- **Cập nhật `v3.21` (`26/12/2026`):** Vá bug `TEXCOORD_0` -> `TEX_COORD` trong `draco_compress_worker.mjs`, đồng bộ & nén Draco (texture 512px) 2 Hero Landmarks P4 mới (`president_place_q1`, `dh_su_pham_tphcm`), chuẩn hóa tọa độ đèn đêm & phản xạ sóng FBM v6 Hoàng hôn Thủ Thiêm / Đêm Sài Gòn (Landmark 81, Bitexco, Cầu Ba Son, Saigon Marina IFC, Empire City), tối ưu nạp tile theo hướng nhìn (`Frustum-weighted priority`), và hoàn thiện thanh **Quick Landmarks Tour** gọn đẹp trên cả Desktop lẫn Mobile `375x812` (`0` nhãn POI chồng nhau).
- **Hệ tọa độ chuẩn (`EPSG:32648`):** Gốc `(0, 0, 0)` tại Tâm Quận 1 (`10.7798°N, 106.6990°E`), `+X` hướng Đông, `+Y` cao độ mét MSL, `+Z` hướng Nam.
- **Dữ liệu đồng bộ từ Google Drive:** Các ô lưới `2×2 km` Ring 1 (`.glb` + `_scatter_trees.bin` 4 loài cây nhiệt đới Sài Gòn + nền vệ tinh + địa danh biểu tượng).
