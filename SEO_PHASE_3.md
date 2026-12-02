# Yêu cầu SEO giai đoạn tiếp theo cho sodientu.com (02/12/2026)

Tài liệu cho Claude Code. Đọc hết trước khi làm. Giữ nguyên hệ thống build hiện có (`content/` → `npm run build` → `public/`) và các quy tắc nội dung trong `SEO_CONTENT_SPEC.md` (mục 7, 8, 9). Không tự chạy `firebase deploy`.

## 1. Kết quả hiện tại (Google Search Console, 28 ngày gần nhất)

- Trang được lập chỉ mục: tăng từ khoảng 5 lên **21** sau đợt đưa trang mới ngày ~19/11. **18 trang chưa được lập chỉ mục.**
- Lượt bấm theo trang:

| Trang | Lượt bấm | Ghi chú |
| --- | --- | --- |
| / (trang chủ) | 11 | +22% |
| /kien-thuc/kinh-nghiem-quan-ly-quan-tra-sua | 8 | trước đó 0, bài mạnh nhất |
| console.sodientu.com | 2 | trang đăng nhập, không nên index |
| /kien-thuc/cach-dinh-gia-ban-san-pham | 2 | mới |
| /kien-thuc/cach-tinh-luong-nhan-vien-theo-ca | 2 | mới |
| 1.sodientu.com ("Sổ Bán Hàng \| Quản lý bán hàng chuyên nghiệp") | 1 | trùng tên app đối thủ, cần xử lý |
| orders.sodientu.com | 1 | trang đặt món của quán |
| /huong-dan/thanh-toan-qr-chuyen-khoan | 1 | mới |
| /kien-thuc/cach-tinh-gia-von-ly-ca-phe | 1 | lượt hiển thị +1.252% |
| /nganh/phan-mem-quan-ly-quan-an | 1 | mới |
| /nganh/phan-mem-quan-ly-tap-hoa | 1 | mới |

- Truy vấn có lượt bấm gần như chỉ là thương hiệu: "sodi" (9), "sodientu" (1), "free" (1). Chưa có lượt bấm từ cụm không thương hiệu.
- Breadcrumbs: 9 hợp lệ, 0 lỗi. Review snippets: 0. Core Web Vitals: chưa đủ dữ liệu.
- Từ TikTok (tìm kiếm trong app dẫn tới video SoDi): "app ghi tiền nợ", "áp ghi nợ khách hàng", "app chốt ca", "chốt ca app có onl k". Đây là nhu cầu thật chưa có trang nào trên web trả lời.

## 2. Việc cần làm

### 2.1 Xử lý tên miền phụ (làm trước, báo lại trước khi sửa cấu hình ngoài repo này)

1. **1.sodientu.com**: tìm xem tên miền này trỏ tới đâu (Firebase site khác trong `.firebaserc`/`firebase.json`, hay hosting khác). Đề xuất một trong hai và chờ chủ dự án chọn:
   - chuyển hướng 301 toàn bộ về `https://sodientu.com` (ưu tiên), hoặc
   - thêm `<meta name="robots" content="noindex">` và đổi tiêu đề, bỏ chữ "Sổ Bán Hàng" (tên app của đối thủ).
2. **console.sodientu.com** (trang đăng nhập web console): thêm header `X-Robots-Tag: noindex` hoặc thẻ meta `noindex`. Nếu code nằm ở repo khác, ghi rõ đoạn cần thêm để chủ dự án tự làm.
3. **orders.sodientu.com**: giữ nguyên, không đổi.

### 2.2 Kiểm tra 18 trang chưa được lập chỉ mục

- Chạy build, mở `public/sitemap.xml`, đối chiếu với các URL thật. Kiểm tra:
  - URL trong sitemap khớp canonical (không có `.html`, không dấu `/` cuối, đúng `cleanUrls`).
  - Không có trang nào vừa nằm trong sitemap vừa có `noindex`.
  - Không có hai trang trùng nội dung hoặc trùng `<title>`.
  - Trang `/huong-dan` và `/kien-thuc` (danh sách) có liên kết tới mọi bài.
- Liệt kê kết quả trong báo cáo. Chủ dự án sẽ đối chiếu với mục Indexing → Pages trong Search Console.

### 2.3 Bài mới (ưu tiên theo thứ tự)

Theo đúng mẫu front matter và layout đang có. Mỗi bài trả lời thẳng câu hỏi trong 2–3 câu đầu, rồi mới đi vào chi tiết.

| Thứ tự | Thư mục / slug | Tiêu đề gợi ý | Từ khóa chính | Liên kết nội bộ bắt buộc |
| --- | --- | --- | --- | --- |
| 1 | kien-thuc/app-ghi-no-khach-hang | App ghi nợ khách hàng: bỏ sổ, không quên ai nợ | app ghi nợ khách hàng | huong-dan/so-no-cong-no-khach-hang, nganh/phan-mem-quan-ly-tap-hoa |
| 2 | kien-thuc/app-chot-ca-quan-cafe | App chốt ca cho quán cà phê: có xem online được không? | app chốt ca | huong-dan/mo-ca-chot-ca, kien-thuc/chong-that-thoat-khi-giao-ca, nganh/phan-mem-quan-ly-quan-cafe |
| 3 | kien-thuc/cach-tinh-gia-von-ly-tra-sua | Cách tính giá vốn ly trà sữa, có ví dụ cụ thể | cách tính giá vốn trà sữa | kinh-nghiem-quan-ly-quan-tra-sua, cach-tinh-gia-von-ly-ca-phe |
| 4 | kien-thuc/mo-quan-tra-sua-nho-can-bao-nhieu-von | Mở quán trà sữa nhỏ cần chuẩn bị gì, bao nhiêu vốn | mở quán trà sữa nhỏ | kinh-nghiem-quan-ly-quan-tra-sua, nganh/phan-mem-quan-ly-quan-cafe |
| 5 | kien-thuc/cach-ghi-so-thu-chi-quan-nho | Cách ghi sổ thu chi cho quán nhỏ | sổ thu chi | bao-cao-doanh-thu-loi-nhuan |

Lưu ý nội dung:
- Bài 2: SoDi đồng bộ nhiều máy và chủ xem lịch sử chốt ca từ xa, có quy định báo cho chủ khi chốt ca lệch tiền và tổng kết cuối ngày gửi về điện thoại. Chỉ nói những điều này, không thêm tính năng khác.
- Bài 3, 4: số tiền là ví dụ, ghi rõ "ví dụ", "giả sử". Không đưa con số thị trường (giá mặt bằng, vốn trung bình) nếu không có nguồn; nếu cần thì để `<!-- TODO: cần nguồn -->`.
- Bài 1, 2 thêm mục hỏi đáp ngắn (3–4 câu) theo `faq` front matter.

### 2.4 Củng cố bài đang có lượt vào

- `kinh-nghiem-quan-ly-quan-tra-sua`: thêm khối "Bài liên quan" trỏ tới bài 3 và 4 khi đã có; thêm 1 câu dẫn tới `nganh/phan-mem-quan-ly-quan-cafe`.
- `cach-tinh-gia-von-ly-ca-phe`: kiểm tra title ≤ 60 ký tự và description 140–160 ký tự; thêm liên kết tới bài 3.
- Trang chủ: khối "Bài viết mới" hiển thị bài 1 và 2 sau khi xong.

### 2.5 Sitemap

- Cập nhật `lastmod` cho các trang đã sửa, thêm trang mới, build lại.

## 3. Báo cáo khi xong

- Danh sách file tạo/sửa.
- Kết quả kiểm tra mục 2.2.
- Đề xuất cho 1.sodientu.com và console.sodientu.com (mục 2.1), chưa thực hiện nếu cần cấu hình ngoài repo.
- 5 URL nên "Request indexing" trong Search Console: bài 1, bài 2, bài 3, `nganh/phan-mem-quan-ly-quan-cafe`, `kien-thuc/cach-tinh-gia-von-ly-ca-phe`.

## 4. Chủ dự án tự làm sau khi deploy

- Search Console → URL inspection → Request indexing cho 5 URL ở mục 3.
- Sau 2–3 tuần: Performance → Search results → 3 tháng → Export, gửi để chọn chủ đề tiếp.
