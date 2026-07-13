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
6. **Người dùng nhận một Base đang chạy thật** — gồm cả các automation họ đã duyệt, được build và bật
   sẵn. Tài liệu hướng dẫn mô tả từng automation (kích hoạt → điều kiện → kết quả) để họ hiểu cái gì
   chạy và vì sao, không chỉ mấy cái bảng.

---

## Quy trình (8 bước)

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

**Hoặc người dùng có sẵn một Lark Doc** mô tả công việc phòng ban — nhận **URL hoặc token** Doc và đọc
bằng `lark-cli docs` (không WebFetch — URL Lark cần auth). Một doc tốt thường có: **(1) Mục tiêu / KPI /
Goal**, **(2) cấu trúc phòng ban**, **(3) những vấn đề lặp đi lặp lại cần cải thiện**, và **(4) nội
dung khác — quy trình làm việc hiện tại**. Trích ra đúng tín hiệu như Phần B/C của mẫu (các "thứ" họ
quản lý + chúng liên hệ ra sao), thiếu đâu bù bằng phỏng vấn bên dưới, rồi chốt bản phác thảo khung
trước khi chi tiết hoá.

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

### Bước 6 — Đề nghị tạo dữ liệu mẫu (tùy chọn; hỏi trước)
Khi các bảng thật đã tồn tại, **hỏi người dùng có muốn nạp dữ liệu mẫu** để họ thấy view và dashboard
có số: *"Bạn có muốn tôi thêm ~20 record ví dụ để thấy nó chạy không? (Tôi sẽ bịa dữ liệu thật-nhưng-
giả.)"* Làm **trước** Bước 7 để 20 record giả đã có sẵn, khỏi kích hoạt automation "record tạo mới"
gửi thông báo hàng loạt.
- **Chỉ khi họ đồng ý.** Nếu từ chối, bỏ qua và sang thẳng Bước 7.
- Chèn **~20 record** vào (các) bảng chính bằng `base +record-batch-create` (`fields`+`rows`, ≤200
  dòng/lần) — giá trị thật-nhưng-hư-cấu, tôn trọng kiểu từng trường. **Tạo dòng cha trước, lấy `rec_…`
  id của chúng, rồi tạo dòng con tham chiếu tới** qua ô link (`[{"id":"rec_…"}]`) để quan hệ (và
  lookup/rollup) hiện ra. Không ghi trường formula / lookup / rollup. Xem `references/build-recipes.md`
  §Sample data.
- Giữ ẩn danh — chỉ tên/công ty bịa, không dùng tên thật.
- **Báo số lượng** và thêm: *"Cần thêm (hoặc bớt) thì báo, tôi chỉnh."* Nếu sau đó họ xin thêm, tạo
  batch nữa.

### Bước 7 — Đề xuất & build automation (chỉ sau khi duyệt) ⟵ cổng cứng
CLI giờ build được Base Automation (`base +workflow-*`), nên skill **build** những cái người dùng
duyệt — không còn để người dùng tự dựng tay. Cùng kỷ luật như cổng duyệt ở Bước 3: đề xuất trước,
chỉ build sau khi có "đồng ý" rõ ràng.
1. **Rút ra 3–6 automation ứng viên** từ cấu trúc đã build + mong muốn Phần F. Dùng bảng mẫu ở
   `references/build-recipes.md` §Automations làm nguồn ý tưởng (theo dõi quá hạn, hợp đồng sắp hết
   hạn, công nợ quá hạn, khách bị bỏ quên, giai đoạn→hợp đồng, lead giá trị cao…).
2. **Trình bằng ngôn ngữ người dùng**, mỗi cái dạng **Kích hoạt → Điều kiện → Hành động**, nêu rõ
   **bảng/trường thật** nó đụng tới và **ai được thông báo**. Với mỗi cái, nói rõ cần gì để build được:
   - **người nhận** — ưu tiên `ref` tới một **trường kiểu user** trên record (vd "Người phụ trách"),
     khỏi tra open_id; nếu gửi **group chat** thì cần `chat_id` (hỏi người dùng);
   - **ngưỡng** (vd số tiền ≥ X, N ngày) và **giờ hẹn** (cho trigger hẹn giờ - Timer).
3. **DỪNG chờ duyệt.** Người dùng chọn cái nào build, sửa câu chữ/điều kiện/người nhận, rồi chốt.
   **Không tạo workflow nào trước khi có "đồng ý".**
4. **Chỉ build cái đã duyệt.** Đọc SSOT workflow đi kèm skill `lark-base` đã cài trước —
   `lark-base-workflow-guide.md` (hướng dẫn vào) và `lark-base-workflow-schema.md` (SSOT của steps
   JSON); **không tự bịa** `steps[].type/data/next/children`. Lấy **id trường** bằng
   `base +field-list` (ref dùng fieldId `$.trigger.fldXXX`, không phải tên trường). Rồi mỗi automation:
   `base +workflow-create` với **`client_token` duy nhất** (workflow tạo ra ở trạng thái **tắt**), rồi
   `base +workflow-enable` cho cái người dùng muốn chạy. Xem `references/build-recipes.md` §Automations
   để lấy mẫu lệnh chính xác.
5. **Kiểm chứng & báo cáo** bằng `base +workflow-list` / `base +workflow-get`: liệt kê tên từng
   workflow và trạng thái bật/tắt.
6. **Dự phòng (đừng giả vờ thành công).** Nếu `+workflow-create` lỗi (tenant/quyền), giữ automation đó
   dưới dạng mô tả Kích hoạt→Điều kiện→Hành động để người dùng tự dựng ở **Base → Automation**, và nói
   thẳng. Không âm thầm chạy lại lệnh ghi có thể đã áp một phần.

### Bước 8 — Xuất ERD + tài liệu hướng dẫn vào MỘT Lark Doc
Tạo một Lark Doc bằng `docs +create` (xem `references/build-recipes.md` §Doc), gồm (bằng ngôn ngữ
người dùng): Tổng quan · ERD (whiteboard hoặc mermaid) · Tham chiếu bảng · Cách dùng (nhập ở
View/Form nào, đọc Dashboard ra sao, ghi chú theo vai trò) · **Automation — cái gì đang chạy & chạy
thế nào**: với mỗi workflow **đã build thật** ở Bước 7, mô tả bằng lời **Kích hoạt** (sự kiện gì gây
ra), **Điều kiện** (khi nào nó hành động), **Kết quả** (làm gì / báo ai), trạng thái **bật/tắt**, và
các trường nó đọc/ghi; vẽ một **`flowchart` Mermaid** *chỉ khi automation có rẽ nhánh hoặc lặp*
(If/Else, Switch, Loop) — luồng thẳng trigger→action thì khỏi cần sơ đồ; nếu có automation bị để lại
dạng dự phòng (Bước 7) thì liệt kê riêng và ghi "tự dựng ở Base → Automation" · Ghi chú bảo trì (khóa
định danh, trường tự tính, các trường link đã đổi tên, và **cách sửa/tắt automation** — giao diện
Base → Automation, hoặc `base +workflow-update` / `base +workflow-disable`).

Rồi trả về **URL Doc** và **URL Base**, và **xác nhận automation nào đang chạy** (và nếu có dự phòng,
cái nào để lại cho người dùng tự dựng ở Base → Automation) — theo ngôn ngữ người dùng.

---

## Lằn ranh an toàn
- Ẩn danh: không lộ tên công ty/tenant/đội thật hay token.
- Thao tác phá huỷ (`+table-delete`, `+field-update` là PUT, xoá `+base`) cần người dùng đồng ý rõ
  mỗi lần; ưu tiên thay đổi cộng thêm. (Xoá bảng mặc định `数据表` sau khi kiểm chứng là ngoại lệ hợp
  lý — vẫn nói với người dùng.)
- Automation cũng là thao tác ghi: `+workflow-create` / `+workflow-update` **chỉ chạy sau cổng duyệt
  Bước 7**, và chỉ `+workflow-enable` khi người dùng đồng ý rõ. Không build hay bật automation nào
  người dùng chưa chốt.
- Nếu một bước build hỏng giữa chừng, báo chính xác thực thể/trường nào đã tạo và DỪNG — không âm
  thầm chạy lại lệnh ghi có thể đã áp một phần.
- Giữ kế hoạch và Base đồng bộ: đổi cấu trúc lúc build thì cập nhật Doc.

## Files
- `references/requirement-template.md` / `.vi.md` — bản mẫu người dùng điền (Phần A–F).
- `references/schema-conventions.md` — heuristic kiểu trường, quy tắc link/lookup/formula (kèm bẫy
  trùng-tên-link & công thức-gộp-không-lọc-được), thứ tự build, khóa định danh, mẫu ERD Mermaid.
- `references/build-recipes.md` — mẫu lệnh `lark-cli` đã kiểm chứng, kèm dọn bảng mặc định và
  §Automations (đề xuất→duyệt→build qua `+workflow-*`). Steps JSON của workflow theo hai file SSOT đọc
  lúc build từ skill `lark-base` đã cài: `lark-base-workflow-guide.md` và `lark-base-workflow-schema.md`.
- `scripts/preflight.sh` — kiểm tra auth + môi trường.
- `SKILL.md` — bản tiếng Anh Claude nạp lúc chạy.
