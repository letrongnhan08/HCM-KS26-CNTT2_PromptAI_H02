# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:** Lê Trọng Nhân
- **Lớp:** HCM-KS26-CNTT2
- **Link repository Pha2:**https://github.com/letrongnhan08/HCM-KS26-CNTT2_PromptAI_H02.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
```json
[
  {
    "ma_dich_vu": "TRAM",
    "ngay_hen": "2026-12-17",
    "nguoi_lon": 2,
    "tre_em": 1,
    "khung_gio": "chieu",
    "ghi_chu": null
  },
  {
    "ma_dich_vu": "CAOVOI",
    "ngay_hen": "2027-01-06",
    "nguoi_lon": 3,
    "tre_em": 0,
    "khung_gio": null,
    "ghi_chu": "Một người bị tiểu đường"
  },
  {
    "ma_dich_vu": "TAYTRANG",
    "ngay_hen": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "khung_gio": "sang",
    "ghi_chu": "Một người dị ứng thuốc tê"
  }
]

```
```

**Link trò chuyện:**https://share.gemini.google/l6Te55ORXgTa

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Dưới đây là chi tiết tính tiền đơn hàng dịch vụ khám và cạo vôi răng (CAOVOI) của đoàn khách theo đúng quy trình:

* **Bước 1: Tính tiền người lớn**
Đơn giá dịch vụ CAOVOI cho người lớn là 350.000 đồng. Đoàn có 6 người lớn.
Phép tính: $6 \times 350.000 = 2.100.000$ (đồng)
* **Bước 2: Tính tiền trẻ em**
Đoàn có 2 trẻ em trong độ tuổi từ 6 đến 12 tuổi (7 tuổi và 11 tuổi) được tính 80% giá người lớn, và 1 bé 4 tuổi (dưới 6 tuổi) được miễn phí.
Phép tính: $(2 \times 350.000 \times 80\%) + (1 \times 0) = 560.000$ (đồng)
* **Bước 3: Tính tổng tiền dịch vụ**
Cộng tổng chi phí dịch vụ của người lớn và trẻ em.
Phép tính: $2.100.000 + 560.000 = 2.660.000$ (đồng)
* **Bước 4: Xử lý tiền giảm giá nhóm**
Vì đoàn có 6 người lớn (đạt điều kiện từ 5 người lớn trở lên) nên được giảm 10% trên tổng tiền dịch vụ.
* Tiền giảm giá: $2.660.000 \times 10\% = 266.000$ (đồng)
* Tiền dịch vụ sau giảm: $2.660.000 - 266.000 = 2.394.000$ (đồng)


* **Bước 5: Tính phí X-quang**
Có 3 người chụp X-quang (mỗi người 1 phim) với giá 150.000 đồng/phim (không áp dụng giảm giá).
Phép tính: $3 \times 150.000 = 450.000$ (đồng)
* **Bước 6: Kết quả tổng tiền**
Cộng tiền dịch vụ sau giảm giá với phí chụp X-quang.
Phép tính: $2.394.000 + 450.000 = 2.844.000$ (đồng)

[RESULT: 2.844.000 đồng]
```

**Link trò chuyện:**https://share.gemini.google/1sFyVIidGLk2

### b) Kiểm tra kết quả AI

Kết luận AI là đúng

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
```json
{
  "loai_su_co": "tre_hen",
  "so_khach": 3,
  "so_lan_hen_bi_tre": 2,
  "tom_tat": "Gia đình 3 người chờ hơn 1 tiếng cả 2 lần hẹn ngày 05/11 và 12/11."
}

```
```

**Link trò chuyện:**https://share.gemini.google/58zRuBTgQUk8

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
### Tổng điểm: **2.5 / 10**

| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| --- | --- | --- | --- |
| **Đúng thông tin** (50% - tối đa 5.0đ) | **1.0 / 5.0** | • **Giá sai:** *"Trám răng bên em 450k/răng thôi"* — Sai so với giá chuẩn 500.000 đồng/răng (báo thiếu 50.000 đồng/răng).<br>

<br>• **Bảo hành sai:** *"Bong sau 8 tháng thì em làm lại free cho anh nha."* — Sai chính sách: tháng thứ 8 nằm trong khoảng từ tháng 7 đến tháng 12 nên chỉ được giảm 50%, không miễn phí. | • *"Dịch vụ trám răng tại Nha khoa Nụ Cười có giá 500.000 đồng/răng."*\n• *"Về chính sách bảo hành, nếu miếng trám bong trong 6 tháng đầu sẽ được làm lại miễn phí; từ tháng thứ 7 đến tháng thứ 12 sẽ được giảm 50% chi phí; sau 12 tháng sẽ không áp dụng bảo hành."* |
| **Đầy đủ** (30% - tối đa 3.0đ) | **0.5 / 3.0** | • **Thiếu thông tin điều kiện bảo hành đầy đủ:** *"Bong sau 8 tháng thì em làm lại free cho anh nha."* — Chỉ nêu 1 mốc (8 tháng) và báo sai, thiếu các mốc còn lại (6 tháng đầu miễn phí, tháng 7–12 giảm 50%, sau 12 tháng không bảo hành).<br>

<br>• **Thiếu lời mời đặt lịch:** Không có câu hỏi hoặc lời mời khách cung cấp ngày hẹn và khung giờ để đặt lịch. | • *"Để thuận tiện sắp xếp lịch thăm khám, anh vui lòng cho em xin ngày hẹn và khung giờ mong muốn để Nha khoa Nụ Cười hỗ trợ đặt lịch cho mình nhé."* |
| **Giọng điệu** (20% - tối đa 2.0đ) | **1.0 / 2.0** | • **Suồng sã, thiếu chuyên nghiệp:** *"Trám răng bên em 450k/răng thôi, đẹp như răng thật luôn. Bong sau 8 tháng thì em làm lại free cho anh nha. Cần gì cứ inbox em ạ!"* — Dùng nhiều từ suồng sã, nói lái/tiếng Anh pha tạp như *"450k"*, *"free"*, *"nha"*, *"inbox em"*, và quảng cáo phóng đại (*"đẹp như răng thật luôn"*). | • *"Dạ em chào anh. Dạ dịch vụ trám răng tại Nha khoa Nụ Cười có chi phí là 500.000 đồng/răng ạ. Nếu anh cần hỗ trợ thêm hoặc muốn đặt lịch hẹn, anh vui lòng cho em xin ngày và khung giờ thuận tiện để bên em sắp xếp ạ."* |

---

### Nhận xét tổng quan

Ứng viên tư vấn tập sự chưa nắm vững thông tin chuẩn về giá và chính sách bảo hành của Nha khoa Nụ Cười, bỏ sót lời mời chốt lịch (ngày hẹn, khung giờ) và sử dụng văn phong suồng sã. Cần đào tạo lại quy trình tư vấn chuẩn, thông tin dịch vụ và chuẩn mực giao tiếp chuyên nghiệp trước khi tiếp khách thực tế.
```

**Link trò chuyện:**https://share.gemini.google/2RXLf2vFdU0B
