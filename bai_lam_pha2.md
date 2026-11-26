# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 09
- **Họ tên:Vũ Nam Tùng**
- **Lớp:CNTT3**
- **Link repository Pha2:https://github.com/VuTungg/HN-KS26--CNTT3-PromptAI-H02-.git**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt chỗ workshop ra JSON

**KET QUA AI**

```text
[
  {
    "ma_lop": "NANTAY",
    "ngay_hoc": "2026-12-13",
    "nguoi_lon": 2,
    "tre_em": 1,
    "ca_hoc": "chieu",
    "ghi_chu": null
  },
  {
    "ma_lop": "BANXOAY",
    "ngay_hoc": "2027-01-10",
    "nguoi_lon": 3,
    "tre_em": 0,
    "ca_hoc": null,
    "ghi_chu": "1 người bị đau cổ tay"
  },
  {
    "ma_lop": "VEGOM",
    "ngay_hoc": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "ca_hoc": "sang",
    "ghi_chu": "1 bạn đi xe lăn"
  }
]
```

**Link trò chuyện:https://share.gemini.google/W6WUAcGoSIos**

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

````text
```python
adult_price = 550000
num_adults = 5
adult_total = num_adults * adult_price

child_price = int(adult_price * 0.70)
num_children = 2 # 8 và 12 tuổi đều nằm trong 6-12 tuổi; bé 4 tuổi miễn phí
child_total = num_children * child_price

tuition_total = adult_total + child_total
discount = int(tuition_total * 0.05) # 5 người lớn trở lên -> giảm 5%
tuition_after_discount = tuition_total - discount

firing_shipping = 4 * 80000
grand_total = tuition_after_discount + firing_shipping

print(f"{adult_total=:,}")
print(f"{child_price=:,}, {child_total=:,}")
print(f"{tuition_total=:,}")
print(f"{discount=:,}")
print(f"{tuition_after_discount=:,}")
print(f"{firing_shipping=:,}")
print(f"{grand_total=:,}")


````

```text
adult_total=2,750,000
child_price=385,000, child_total=770,000
tuition_total=3,520,000
discount=176,000
tuition_after_discount=3,344,000
firing_shipping=320,000
grand_total=3,664,000


```

- Tiền người lớn: 5 × 550.000 = 2.750.000 đồng
- Tiền trẻ em: 2 × (550.000 × 70%) + 1 × 0 = 2 × 385.000 + 0 = 770.000 đồng
- Tiền học: 2.750.000 + 770.000 = 3.520.000 đồng
- Giảm giá nhóm: 3.520.000 × 5% = 176.000 đồng (Tiền học sau giảm: 3.520.000 - 176.000 = 3.344.000 đồng)
- Phí nung và giao: 4 × 80.000 = 320.000 đồng
- Tổng tiền: 3.344.000 + 320.000 = 3.664.000 đồng

[RESULT: 3.664.000 đồng]

````

**Link trò chuyện:https://share.gemini.google/dKTqGtVOnZyo**

### b) Kiểm tra kết quả AI

đúng hết rồi
## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "hong_san_pham",
  "so_khach": 3,
  "so_san_pham_bi_hong": 5,
  "tom_tat": "Khách nhận hàng có 5 sản phẩm gốm bị nứt vỡ khi giao."
}
````

**Link trò chuyện:https://share.gemini.google/ywk3G8oim2wu**

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| --- | --- | --- | --- |
| Đúng thông tin (50%) | 0/5 | - Trích dẫn: *"Lớp vẽ gốm bên em 200k thôi nè"* — Lý do sai: Giá chuẩn của lớp VEGOM là 250.000 đồng/người lớn, báo sai 200k.<br>

<br>- Trích dẫn: *"Chị đổi trước 1 ngày thì free nha chị."* — Lý do sai: Đổi trước 1 ngày (24 giờ) thuộc khung từ 12 đến dưới 48 giờ, áp dụng phí 30.000 đồng/người chứ không miễn phí (chỉ miễn phí khi đổi trước từ 48 giờ trở lên). | *"Lớp vẽ gốm VEGOM có mức giá 250.000 đồng/người lớn ạ. Về chính sách đổi lịch, nếu anh/chị báo đổi trước giờ học từ 48 giờ trở lên sẽ được miễn phí; trường hợp đổi trước 1 ngày (thuộc khung từ 12 đến dưới 48 giờ) sẽ có phí 30.000 đồng/người ạ."* |
| Đầy đủ (30%) | 1,5/3 | - Trích dẫn: *"Hi chị ơi! Lớp vẽ gốm bên em 200k thôi nè, vui lắm luôn. Chị đổi trước 1 ngày thì free nha chị. Có gì chị nhắn em nha!"* — Lý do sai: Đã trả lời hai câu hỏi của khách nhưng thiếu lời mời khách cung cấp ngày học, ca học và số người để đặt chỗ. | *"Để ĐẤT VIỆT WORKSHOP hỗ trợ đặt chỗ, anh/chị vui lòng cho em xin thông tin ngày học, ca học và số lượng người tham gia nhé ạ."* |
| Giọng điệu (20%) | 0,5/2 | - Trích dẫn: *"Hi chị ơi!"*, *"200k thôi nè, vui lắm luôn"*, *"free nha chị"*, *"Có gì chị nhắn em nha!"* — Lý do sai: Dùng từ ngữ suồng sã, thiếu chuyên nghiệp (*Hi*, *nha*, *nè*, *free*), đồng thời tự ý xưng *chị* khi khách hàng xưng *tôi* (chưa rõ giới tính/xưng hô chuẩn). | *"Dạ em chào anh/chị, ĐẤT VIỆT WORKSHOP xin thông tin đến anh/chị chi tiết như sau ạ..."* |

Tổng điểm: 2/10
```

**Link trò chuyện:https://share.gemini.google/hqRUJaVQBOa8**
