# Bản mô tả yêu cầu — <Tên phòng ban / công ty>

> Điền bằng lời lẽ đời thường. **Bạn KHÔNG cần biết gì về bảng, trường, hay Lark Base.** Chỉ mô tả
> công việc của bạn. Phần **B** và **C** quan trọng nhất — chúng giúp kiến trúc sư thiết kế đúng
> các mối liên kết dữ liệu. Dòng nào không áp dụng thì để trống; không chắc thì ghi "không rõ" thay
> vì đoán.
>
> **Ngại điền form?** Không sao — cứ mô tả công việc trong vài câu, hoặc đưa một **Lark Doc** mô tả
> mục tiêu/KPI, cấu trúc phòng ban, những vấn đề lặp lại, và quy trình làm việc hiện tại. Kiểu nào thì
> kiến trúc sư cũng **hỏi vài câu nhanh**, rồi trình **bản phác thảo khung** để bạn duyệt trước khi build.

---

## Phần A — Bối cảnh (ai & vì sao)
- **Phòng ban / đội:** …
- **Đội này làm gì (1–2 câu):** …
- **Những người SẼ DÙNG Base này:** … (ai nhập liệu, ai chỉ xem, ai duyệt/quản lý)
- **Mục tiêu chính 3–6 tháng tới (lý do xây cái này):** …
- **Nỗi đau lớn nhất hiện tại** (việc thủ công/chậm/dễ sai bạn muốn loại bỏ nhất): …

## Phần B — Những "thứ" bạn quản lý  ← quan trọng nhất
Liệt kê mọi **loại thứ** đội bạn theo dõi. Nghĩ tới danh từ: khách hàng, đơn hàng, cửa hàng, hợp
đồng, nhân viên, ticket, lô hàng, chiến dịch, sản phẩm… Với mỗi thứ:

| Cái thứ | Phân biệt 2 cái bằng gì (ID duy nhất) | Khoảng bao nhiêu? | Ai "sở hữu"/cập nhật |
|---------|----------------------------------------|-------------------|----------------------|
| VD: Đơn hàng | Số đơn | ~500 / tháng | Sales |
| … | … | … | … |

> Nếu một "thứ" không có ID tự nhiên, cứ ghi "không có" — kiến trúc sư sẽ tự tạo một cái.

Với 2–3 thứ quan trọng nhất ở trên, ghi bạn lưu **thông tin gì** về mỗi cái:
- **<Thứ 1>** lưu: … (VD: ngày, số tiền, trạng thái, khách hàng, cửa hàng, nhân viên sales)
- **<Thứ 2>** lưu: …
- **<Thứ 3>** lưu: …

Đánh dấu chi tiết nào là **tính toán** thay vì gõ tay (VD: "tổng = SL × giá", "số ngày quá hạn",
"tháng tái ký"): …

## Phần C — Các thứ liên kết ra sao  ← quan trọng nhất
Với mỗi cặp có liên quan, hoàn thành một câu. Đây là phần mà khảo sát thông thường không bao giờ nắm.

- Một **<Đơn>** thuộc về **một / nhiều** **<Khách>**? Và một **<Khách>** có **một / nhiều**
  **<Đơn>**? → …
- Một **<Đơn>** chứa **một / nhiều** **<Sản phẩm>**? Và một **<Sản phẩm>** xuất hiện trong **một /
  nhiều** **<Đơn>**? → …
- (thêm cặp của bạn) Một **<…>** liên quan tới **một / nhiều** **<…>** … → …

> Mẹo: "một X có nhiều Y, và một Y có nhiều X" = quan hệ nhiều-nhiều (kiến trúc sư sẽ thêm 1 bảng
> nối). "Một X có nhiều Y, nhưng mỗi Y chỉ thuộc một X" = quan hệ một-nhiều đơn giản.

## Phần D — Vòng đời & quy trình
- **Trạng thái** mỗi thứ chính đi qua (VD: Đơn: Mới → Xác nhận → Giao → Xong → Hủy): …
- **Duyệt / thông báo** cần có (VD: "báo group khi đơn quá hạn"): …
- **Dữ liệu đến từ đâu?** … (gõ tay / form người ta điền / import Excel / copy từ hệ thống khác) —
  nếu có Excel/CSV mẫu, đính kèm hoặc nói rõ.

## Phần E — Bạn muốn NHÌN THẤY gì (dashboard)
Liệt kê các con số lãnh đạo hoặc đội cần thấy nhanh. Mỗi con số: chỉ số, chia theo chiều nào, và
(tùy chọn) dạng biểu đồ.

| Tôi muốn thấy… | Chia theo… | Dạng (số / cột / đường / tròn / bảng) |
|----------------|------------|----------------------------------------|
| VD: Doanh thu tháng này | Cửa hàng | số lớn |
| VD: Đơn quá hạn | Nhân viên sales | cột |
| … | … | … |

- **Nhịp báo cáo:** ngày / tuần / tháng / quý — …

## Phần F — Nhắc nhở & tự động hoá bạn muốn (tùy chọn)
Những việc bạn muốn Base **tự làm**. Đừng lo cách làm — chỉ ghi mong muốn. Kiến trúc sư biến mỗi mong
muốn thành một automation cụ thể (Kích hoạt → Điều kiện → Hành động), trình cho bạn xem, và **sau khi
bạn duyệt** thì tự build và bật lên cho bạn. Cái nào không build tự động được (VD do giới hạn quyền)
sẽ được ghi thành hướng dẫn thiết lập từng bước trong tài liệu để bạn tự bật ở **Base → Automation**.
- "Báo **<ai / group nào>** khi **<có việc gì xảy ra>**" (VD: một hạn chót quá hạn): …
- "Nhắc **<ai>** **<trước bao lâu>** trước **<một mốc ngày>**" (VD: 7 ngày trước khi hợp đồng hết hạn): …
- "Tự động **<đổi trạng thái / gắn cờ record>** khi **<điều kiện>**": …

---

### Nếu bị kẹt
Bạn không cần điền hết. Ba dòng mở khoá được nhiều nhất:
1. **Phần A** – nỗi đau lớn nhất và mục tiêu chính.
2. **Phần B** – danh sách "thứ" và ID duy nhất của chúng.
3. **Phần E** – 3–5 con số muốn thấy trên dashboard.

Gửi lại file (hoặc dán vào) — kiến trúc sư sẽ thiết kế cấu trúc, cho bạn xem ERD để duyệt, rồi mới
build Base.
