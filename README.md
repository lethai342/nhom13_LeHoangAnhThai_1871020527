# 🚒 Robot Cứu Hộ PCCC

## 📌 Giới thiệu
Dự án mô phỏng robot cứu hộ trong môi trường cháy nổ (PCCC). Robot có nhiệm vụ:
- Di chuyển trong bản đồ
- Tìm kiếm nạn nhân
- Tránh chướng ngại vật
- Tối ưu đường đi

Hệ thống gồm 2 bản đồ:
- 🟢 Map dễ (simple map)
- 🔴 Map khó (complex map)

---

## 🧠 Mô tả bài toán

Robot hoạt động trong một lưới (grid map), bao gồm:
- `S`: Điểm bắt đầu
- `G`: Nạn nhân (goal)
- `#`: Tường / vật cản
- `.`: Đường đi
- `F`: Vùng nguy hiểm (lửa)

Mục tiêu:
> Tìm đường đi ngắn nhất (hoặc an toàn nhất) từ `S` đến `G`.

---

## 🗺️ Bản đồ

### 🟢 Map dễ
