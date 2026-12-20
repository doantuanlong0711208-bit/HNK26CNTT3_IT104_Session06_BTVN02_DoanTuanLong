# Báo cáo phân tích cách nhúng phông

- **Mức mạng giả lập đã chọn:** `Slow 4G` (tắt bộ nhớ đệm — *Disable cache*)
- **Số lần đo mỗi bản:** 2 lần (đối chiếu từ ảnh DevTools `All` và `Font`)

## 1. Bảng tổng hợp số đo thực tế

| Bản | Phông của `h1` / đoạn văn / câu thơ (`blockquote`) | Số tệp phông | Dung lượng phông | CSS của Google tải trước hay sau `style.css` |
| --- | --- | --- | --- | --- |
| `ban-link` | `Merriweather` (700) / `Source Sans 3` (400) / `Source Sans 3` *(nghiêng giả)* | **6** (`6 / 9 requests`) | 153 kB (`Finish: ~2.13–2.16 s`) | **Trước / song song** (`index.html:9` trước `style.css` ở `index.html:10`) |
| `ban-import` | `Merriweather` (700) / `Source Sans 3` (400) / `Source Sans 3` *(nghiêng giả)* | **6** (`6 / 9 requests`) | 153 kB (`Finish: ~2.18 s`) | **Sau** `style.css` (`Initiator: style.css:1`) |
| `ban-import-sau` | Phông dự phòng *(không tải được phông web)* | **0** (`0 / 2 requests`) | 0.0 kB (`Finish: ~52–57 ms`) | **Không tải** (bị trình duyệt bỏ qua) |
| `ban-moi-kieu` | `Merriweather` (700) / `Source Sans 3` (400) / `Source Sans 3` *(nghiêng thật)* | **9** (`9 / 12 requests`) | 382 kB (`Finish: ~3.38–3.43 s`) | **Trước / song song** (`index.html:9` trước `style.css` ở `index.html:10`) |

## 2. Giải thích chỗ dự đoán lệch số đo

- **Về số tệp phông của `ban-moi-kieu`:** Nhìn vào URL nhúng rất nhiều kiểu (`Merriweather` 4 độ đậm × 2 kiểu đứng/nghiêng = 8 kiểu, và dải biến thiên `200..900` đứng + nghiêng của `Source Sans 3`), ban đầu dễ đoán trình duyệt sẽ tải hàng chục tệp. Thực tế trình duyệt chỉ tải các `@font-face` thực sự dùng trên trang (9 tệp phông gồm cả bản nghiêng thật và tệp biến thiên nặng), nhưng tổng dung lượng vẫn vọt lên **382 kB** — gấp khoảng **2,5 lần** `ban-link` (**153 kB**).
- **Về `ban-import-sau`:** Dự đoán và số đo khớp nhau — **0 tệp phông** được tải và không có yêu cầu nào tới `fonts.googleapis.com` vì quy tắc `@import` bị đặt sau `body { ... }`, trái chuẩn CSS nên bị trình duyệt bỏ qua hoàn toàn.
- **Về thứ tự tải của `ban-link` so với `ban-import`:** Ở `ban-link`, tệp CSS của Google khởi tạo ngay từ HTML (`index.html:9`, trước `style.css` ở `index.html:10`). Ở `ban-import`, CSS của Google có `Initiator: style.css:1`, tức là phải chờ tải và phân tích `style.css` xong mới bắt đầu yêu cầu.
- **Thông báo từ W3C CSS Validator (`jigsaw.w3.org/css-validator/`) cho `ban-import-sau/css/style.css`:**
  - URI: `style.css` — Dòng **8** — **Lỗi (1):**
  > Không được phép sử dụng @import sau bất kỳ câu lệnh hợp lệ nào khác ngoài @charset và @import. `@import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap');`

## 3. Chọn bản phù hợp nhất cho câu lạc bộ

Chọn **`ban-link`** cho câu lạc bộ thơ Trăng Non (người xem dùng điện thoại mạng chậm 3G):

1. **Nhẹ hơn rất nhiều so với `ban-moi-kieu`:** Cùng hiển thị đúng `Merriweather` và `Source Sans 3`, nhưng `ban-link` chỉ tải **6 tệp phông (153 kB, ~2.16 s trên Slow 4G)** trong khi `ban-moi-kieu` phải tải **9 tệp phông (382 kB, ~3.43 s trên Slow 4G)** — nặng gấp ~2,5 lần và kéo dài thời gian tải trên mạng di động chậm.
2. **Tải sớm hơn `ban-import` và hoạt động đúng (khác `ban-import-sau`):** `ban-link` dùng thẻ `<link>` đặt trước `css/style.css` kèm `preconnect` nên CSS của Google bắt đầu tải ngay từ `index.html:9` thay vì bị trì hoãn chờ `style.css` như `ban-import` (`Initiator: style.css:1`), đồng thời tránh lỗi bỏ qua `@import` khiến trang mất hoàn toàn phông web như `ban-import-sau`. *(Nếu sau này muốn câu thơ `<blockquote>` dùng nghiêng thật mà vẫn nhẹ, chỉ cần thêm đúng `ital,wght@0,400;1,400` cho `Source Sans 3`.)*