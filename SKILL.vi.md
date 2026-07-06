<!--
Đây là BẢN TIẾNG VIỆT dành cho người đọc repo. Khi chạy, Claude vẫn nạp `SKILL.md` (tiếng Anh) và
trả lời theo ngôn ngữ người dùng. File này KHÔNG có YAML frontmatter để trình nạp skill không hiểu
nhầm thành một skill thứ hai.
-->

# Lark Base Architect — từ yêu cầu tới một Base sống

> **⚠️ QUY TẮC CÔNG CỤ (bắt buộc):** Đọc/ghi MỌI tài nguyên Lark qua `lark-cli` bằng Bash. Không
> dùng WebFetch/trình duyệt cho URL Lark — chúng cần auth mà chỉ `lark-cli` có và trả về trang đăng
> nhập vô dụng. Mọi thao tác Base/Doc đi qua `lark-cli base …` / `lark-cli docs …`.

> **⚠️ KHÔNG tự bịa flag, field JSON hay dashboard data_config.** Mẫu lệnh đã kiểm chứng nằm ở
> `references/build-recipes.md`. Field JSON và dashboard config có file SSOT riêng đi kèm skill
> `lark-base` đã cài — đọc trước khi viết payload.

Skill này nhận yêu cầu của một công ty/phòng ban và tạo ra một Lark Base chạy được **mà người dùng
không cần biết nội bộ Base**. Người dùng chỉ mô tả công việc; skill lo mô hình hoá dữ liệu, thiết kế
quan hệ (phần khó nhất), build và viết tài liệu.

## Ngôn ngữ
Giao tiếp với người dùng bằng **đúng ngôn ngữ họ đang dùng** — nhận diện từ tin nhắn của họ và phản
chiếu lại trong mọi câu trả lời và sản phẩm bàn giao. Nếu chưa rõ, hỏi một lần: *"Dùng ngôn ngữ nào
cho bản mẫu yêu cầu, kế hoạch, nhãn ERD và tài liệu hướng dẫn?"* Toàn bộ sản phẩm hướng tới người
dùng (câu hỏi, kế hoạch, nhãn ERD, tài liệu, gợi ý automation) làm bằng ngôn ngữ đã chọn. Suy luận
nội bộ và lệnh lark-cli giữ nguyên.

Repo phát hành song ngữ: **tiếng Anh** (`SKILL.md`, `references/*.md`) và **tiếng Việt**
(`SKILL.vi.md`, `references/requirement-template.vi.md`). Đưa cho người dùng bản mẫu yêu cầu đúng
ngôn ngữ của họ.

## Triết lý thiết kế
1. **Gặp người dùng ở đúng chỗ họ đang đứng — phỏng vấn trước khi kiến trúc.** Không phải ai cũng có
   spec rõ; nhiều người chỉ nói một câu ("làm như CRM bình thường"). ĐỪNG nhảy thẳng vào build. Hỏi
   vài câu trọng tâm, rồi trình **bản phác thảo khung** và hỏi **"khung này đúng chưa?"** Chỉ khi họ
   ưng mới làm kế hoạch chi tiết. Khai thác yêu cầu là một **vòng lặp**, không phải một lần trao tay.
2. **Yêu cầu trước, cấu trúc sau, build cuối cùng.** Không mở lark-cli tới khi kế hoạch được duyệt.
3. **Quan hệ là phần khó — làm cho nó tường minh và trực quan.** Trình ERD để con người soi sai một
   mũi tên trong vài giây.
4. **Mỗi thực thể cần một khóa định danh ổn định** để chống trùng khi import lại.
5. **Ưu tiên module Base native; đừng làm quá.** Base + View + Dashboard + Form + Automation phủ hầu
   hết nhu cầu. Dữ liệu trước, automation sau, AI cuối.
6. **Người dùng nhận một Base chạy được thật** — nên có tài liệu hướng dẫn (kèm gợi ý automation),
   không chỉ mấy cái bảng.

---

## Quy trình (6 bước)

### Bước 0 — Tiền kiểm
Chạy kiểm tra auth + môi trường. Nếu báo "chưa đăng nhập", bảo người dùng chạy skill **lark-cli-setup**
trước rồi dừng.
```bash
bash "$SKILL_DIR/scripts/preflight.sh"
```
Hỏi người dùng **folder token đích** (nơi đặt Base). Không có thì tạo ở gốc Drive rồi chuyển sau —
nhưng hỏi trước.

### Bước 1 — Thu thập yêu cầu (mẫu trước; phỏng vấn khi mô tả sơ sài)
Nếu người dùng CHƯA viết file yêu cầu, đưa bản mẫu **đúng ngôn ngữ của họ**
(`references/requirement-template.md` cho EN, `references/requirement-template.vi.md` cho VI).

**Nhưng nhiều người sẽ không điền mẫu — họ gõ vài câu.** Không sao. ĐỪNG lặng lẽ bịa ra cả hệ thống.
Thay vào đó chạy **phỏng vấn ngắn + chốt khung** trước khi làm kế hoạch chi tiết:
1. **Hỏi 3–6 câu trọng tâm** — chỉ những câu thực sự thay đổi cấu trúc, kèm mặc định hợp lý để họ gật
   một tiếng là xong: các "thứ" họ quản lý + ID mỗi thứ (Phần B); các quan hệ chính và chiều của
   chúng (Phần C); vòng đời/trạng thái; 3–5 con số muốn thấy (Phần E); nơi đặt Base; và **nhắc nhở /
   automation** mong muốn (Phần F). Hỏi gọn một loạt, đừng nhỏ giọt từng câu.
2. **Phác thảo khung nhẹ** (trong chat) — chỉ danh sách thực thể, khóa định danh mỗi thứ, và bản đồ
   quan hệ một dòng (chưa cần chi tiết trường). Rồi hỏi **"Khung này đúng với công việc của bạn
   chưa? Sửa trước khi tôi chi tiết hoá."**
3. **Lặp** trên bản phác thảo tới khi người dùng ưng. Rồi mới sang Bước 2/3.

### Bước 2 — Trích xuất mô hình dữ liệu
Đọc yêu cầu đã điền. Đọc `references/schema-conventions.md` trước. Rồi suy ra: thực thể → bảng; khóa
định danh mỗi thực thể; thuộc tính → trường (gõ tay vs tính toán `formula`/`lookup`/`rollup` vs
`link`); quan hệ → chiều (1-N, N-N) và bên nào giữ `link` (N-N → bảng nối); vòng đời/trạng thái →
`select` + view lọc; câu hỏi quyết định → block dashboard.

### Bước 3 — Trình KẾ HOẠCH và chốt duyệt tường minh ⟵ cổng cứng
Trình (bằng ngôn ngữ người dùng): danh sách bảng · spec trường mỗi bảng · **ERD Mermaid** · views ·
dashboard · câu hỏi/giả định còn mở. Rồi **DỪNG và hỏi duyệt**: *"Cấu trúc này khớp cách công việc
của bạn chạy chưa?"* Không build tới khi người dùng đồng ý. Lặp Bước 3 bao nhiêu lần tùy nhu cầu.

### Bước 4 — Tinh chỉnh & tối ưu
Áp chỉnh sửa của người dùng. Chủ động tối ưu: gộp bảng thừa, tách select có thuộc tính thành bảng
riêng, hạ N-N thực chất là 1-N, bỏ trường không view/dashboard/workflow nào dùng. Trình lại phần đổi
và chốt lại.

### Bước 5 — Build qua lark-cli (chỉ sau khi duyệt)
Theo `references/build-recipes.md` **đúng thứ tự** (không thì quan hệ hỏng):
1. `+base-create` → lấy `base_token`. **Không** truyền `--time-zone` (API loại IANA hợp lệ như
   `Asia/Ho_Chi_Minh`). Base mới có sẵn **bảng rỗng mặc định tên `数据表`** ("Bảng dữ liệu", tiếng
   Trung) — ghi lại id.
2. `+table-create` cho **mọi** bảng chỉ với trường **không-link, không-lookup**. Lấy `table_id`.
3. Thêm **`link`** (cần `table_id`). **Không đặt tên trường link trùng tên bảng** — trong công thức
   `[Tên]` sẽ bị hiểu là cả *bảng* (danh sách global), làm hỏng việc lấy theo dòng. Thêm hậu tố /
   rút gọn (`DS Hoạt động`, `HĐ`).
4. Thêm **`lookup` / `formula`**. Lưu ý: công thức gộp qua link (vd `MAX([Hoạt động].[Ngày])`)
   **không lọc/sắp được** trong view — nếu view cần, thêm một `lookup` của giá trị thô (lookup ngày
   thì sắp được). Xem `references/schema-conventions.md`.
5. **Xoá bảng mặc định `数据表`** (`+table-delete … --yes`) để Base không còn bảng rỗng chữ Trung —
   làm sau khi các bảng thật đã tồn tại và kiểm chứng.
6. `+view-create` mỗi view; đặt filter/visible fields.
7. `+dashboard-create` rồi `+dashboard-block-create` từng block (tuần tự, không song song).
8. Tùy chọn: `+form-create`, `+role-create`.
Kiểm chứng bằng `+table-list` / `+field-list`, báo URL Base.

### Bước 6 — Xuất ERD + tài liệu hướng dẫn vào MỘT Lark Doc
Tạo một Lark Doc bằng `docs +create` (xem `references/build-recipes.md` §Doc), gồm (bằng ngôn ngữ
người dùng): Tổng quan · ERD (whiteboard hoặc mermaid) · Tham chiếu bảng · Cách dùng (nhập ở
View/Form nào, đọc Dashboard ra sao, ghi chú theo vai trò) · **Gợi ý tự động hoá (⚠️ do người dùng
tự bật ở giao diện Base)** — CLI không build Automation ổn định, nên skill *gợi ý* và người dùng tự
dựng ở **Base → Automation**; mỗi gợi ý ghi rõ **Kích hoạt → Điều kiện → Hành động** (xem §Automations)
· Ghi chú bảo trì (khóa định danh, trường tự tính, các trường link đã đổi tên).

Rồi trả về **URL Doc** và **URL Base**, và **nhắc rõ người dùng** mở mục *Gợi ý tự động hoá* trong
tài liệu và tự thiết lập, vì chúng không được tạo tự động — vd: *"👉 Mở mục **Gợi ý tự động hoá**
trong tài liệu và bật các automation đó trong Base → Automation (skill không tự tạo được phần này)."*

---

## Lằn ranh an toàn
- Ẩn danh: không lộ tên công ty/tenant/đội thật hay token.
- Thao tác phá huỷ (`+table-delete`, `+field-update` là PUT, xoá `+base`) cần người dùng đồng ý rõ
  mỗi lần; ưu tiên thay đổi cộng thêm. (Xoá bảng mặc định `数据表` sau khi kiểm chứng là ngoại lệ hợp
  lý — vẫn nói với người dùng.)
- Nếu một bước build hỏng giữa chừng, báo chính xác thực thể/trường nào đã tạo và DỪNG — không âm
  thầm chạy lại lệnh ghi có thể đã áp một phần.
- Giữ kế hoạch và Base đồng bộ: đổi cấu trúc lúc build thì cập nhật Doc.

## Files
- `references/requirement-template.md` / `.vi.md` — bản mẫu người dùng điền (Phần A–F).
- `references/schema-conventions.md` — heuristic kiểu trường, quy tắc link/lookup/formula (kèm bẫy
  trùng-tên-link & công thức-gộp-không-lọc-được), thứ tự build, khóa định danh, mẫu ERD Mermaid.
- `references/build-recipes.md` — mẫu lệnh `lark-cli` đã kiểm chứng, kèm dọn bảng mặc định và
  §Automations.
- `scripts/preflight.sh` — kiểm tra auth + môi trường.
- `SKILL.md` — bản tiếng Anh Claude nạp lúc chạy.
