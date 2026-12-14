# Model Codex qua 9Router (0.6.2)

Tài liệu đối chiếu cho app gọi gateway (app.wecat.vn và các app khác). Cập nhật file này mỗi khi nâng upstream có đổi catalog Codex.

- Nguồn catalog: `open-sse/providers/registry/codex.js` tại upstream `v0.6.2` (`467e8ed7`; so với 0.5.123 chỉ thêm `gpt-6.3-astra`, không gỡ model nào). App gọi với prefix `cx/`, ví dụ `cx/gpt-5.6-terra`.
- Giá: USD/1 triệu token vào/ra, lấy từ `open-sse/providers/pricing.js`. Đây là ước tính 9Router dùng cho trang Usage, **không phải hóa đơn**: Codex dùng quota tài khoản ChatGPT.
- Bằng chứng production: số request thành công trong 14 ngày đến 16/10/2026, gộp theo model, không có dữ liệu khách hàng. Dòng ghi "7 ngày đến 14/12" là số đo mới hơn.
- Model có trong catalog chưa chắc tài khoản dùng được. Trước khi bật model mới trong app, thử ít nhất một lượt thật với đúng payload của app.

## Chat / vision

| Model (`cx/…`) | Giá vào/ra | app.wecat.vn | Production 14 ngày | Ghi chú |
|---|---|---|---|---|
| `gpt-5.6-luna` | 1 / 6 | có | primary 1 | rẻ nhất họ 5.6 |
| `gpt-5.6-terra` | 2,5 / 15 | có (mặc định text/copy đến 27/10) | primary ~131k | canary chat mỗi lượt rollout |
| `gpt-5.6-sol` | 5 / 30 | có | primary ~10k | kiểm qua HTTPS 16/10: 200 |
| `gpt-6-astra` | 10 / 50 | có | secondary 431 | đắt nhất |
| `gpt-6.3-astra`, `gpt-6.3-astra[1m]` | 8 / 40 | **chưa** | chưa có | **mới từ 0.6.2**; `responsesLite`; cần định danh Codex CLI ≥ 0.177.0 (đang 0.177.1). Chưa thử với tài khoản WeCat |
| `gpt-6.2-sol`, `gpt-6.2-sol[1m]` | 2 / 10 | **chưa** | chưa có | **mới từ 0.5.123**; `responsesLite`; cần định danh Codex CLI ≥ 0.166.0 (đang 0.177.1). Chưa thử với tài khoản WeCat |
| `gpt-6.2-astra`, `gpt-6.2-astra[1m]` | 8 / 40 | **chưa** | chưa có | **mới từ 0.5.123**; chưa thử với tài khoản WeCat |
| `gpt-6.1-sol` | 2 / 10 | **chưa** | secondary 38 | `responsesLite`; preset mặc định của Codex CLI upstream |
| `gpt-6.1-terra` | 1 / 5 | **chưa** | chưa có | **mới từ 0.5.112**; `responsesLite`, thinking GPT-6-Lite, context 500k trên Codex. Rẻ hơn `gpt-6-sol`; chưa thử với tài khoản WeCat |
| `gpt-6-sol` | 2 / 10 | có, **mặc định** text nặng (từ 27/10) | chưa có | `responsesLite`; từ 0.5.111 là model điều phối tool `gpt-image-*` (canary mỗi lượt rollout kiểm qua tool); chat thử 27/10: 200 |
| `gpt-6-luna` | 0,1 / 0,5 | có, **mặc định** text nhẹ/copy (từ 27/10) | chưa có | `responsesLite`; rẻ nhất catalog; chat thử 27/10: 200 (~3 s), câu mô tả sản phẩm dùng được |

Biến thể không dùng cho app: hậu tố `[1m]` (context mở rộng, cùng model upstream), hậu tố `-review` (tính vào quota review), `gpt-daybreak-blue-latest`, `gpt-reserve`, `codex-auto-review`.

## Ảnh

| Model (`cx/…`) | Kiểu | app.wecat.vn | Production 14 ngày | Ghi chú |
|---|---|---|---|---|
| `gpt-5.6-luna-image` | model chính vẽ | có (mặc định ảnh đến 27/10) | primary ~83k | **gỡ khỏi catalog từ 0.5.111**, request vẫn đi tiếp (contract); canary ảnh mỗi lượt rollout |
| `gpt-5.6-terra-image` | model chính vẽ | có, mặc định Làm mới listing | primary ~12k | gỡ khỏi catalog từ 0.5.111, request vẫn đi tiếp (contract) |
| `gpt-5.6-sol-image` | model chính vẽ | có | primary ~8k | gỡ khỏi catalog từ 0.5.111, request vẫn đi tiếp (contract); thay `gpt-5.5-image` |
| `gpt-6-sol-image` | model chính vẽ | có, **mặc định** ảnh (từ 27/10) | chưa có | có trong catalog từ 0.5.111, thay nhóm `gpt-5.6-*-image`; thử 27/10 với 2 ảnh tham chiếu: 200, PNG 1254×1254, ~19–29 s. Ứng viên mặc định ảnh của app, chờ A/B ảnh thật |
| `gpt-6.1-terra-image` | model chính vẽ | có, nhiều nhất | 7 ngày đến 14/12: primary ~52k, secondary ~37k | **không có trong catalog**, request vẫn đi tiếp; gần như toàn bộ ảnh production dùng model này, kiểm riêng ở mỗi lượt rollout |
| `gpt-6.1-sol-image` | model chính vẽ | có | 7 ngày đến 14/12: primary ~21k | **không có trong catalog**, request vẫn đi tiếp |
| `gpt-6.2-sol-image` | model chính vẽ | **chưa** (key thử và app khác) | 7 ngày đến 14/12: primary ~2,5k, secondary ~1,1k | **không có trong catalog**, request vẫn đi tiếp |
| `gpt-image-2.5` | tool | **app đã thôi dùng** (05/11) | secondary 3 | **hỏng từ 05/11 (W-018)**: Codex không trả ảnh ở mọi tài khoản |
| `gpt-image-2.5-flare` | tool | **app đã thôi dùng** (05/11) | chưa có | **hỏng từ 05/11 (W-018)** |
| `gpt-image-2.5-sunburst` | tool | **app đã thôi dùng** (05/11) | secondary 852 | **hỏng từ 05/11 (W-018)**; vẫn là model canary secondary (bắt khi Codex trả ảnh lại) |
| `gpt-image-2` | tool | **app đã thôi dùng** (05/11) | primary ~850/ngày đến 05/11 | **hỏng từ 05/11 (W-018)**; vẫn là model canary primary |
| `gpt-image-1.5` | tool | **app đã thôi dùng** (05/11) | secondary 2 | **hỏng từ 05/11 (W-018)** |
| `gpt-image-2.6-flare` | tool | **chưa** | chưa có | **mới từ 0.5.116**; chưa thử với tài khoản WeCat |
| `gpt-image-2.6-sunburst` | tool | **chưa** | chưa có | **mới từ 0.5.116**; chưa thử với tài khoản WeCat |

- **Model chính vẽ** (`<model>-image`): 9Router bỏ hậu tố `-image` rồi gọi model đó kèm tool sinh ảnh. Chi phí theo model chính.
- **Tool** (`gpt-image-*`): **upstream đã sửa từ 0.5.116** (merge nội dung #5477: bỏ `reasoning.effort`, hiện đúng lỗi `response.failed`). 0.5.116 còn chuyển request tool **không ảnh tham chiếu, size `auto`, n=1, png** sang endpoint native `backend-api/codex/images/generations`; từ **0.5.119** request tool **có ảnh tham chiếu** (cùng điều kiện) đi endpoint native `images/edits`, hết lỗi `Complexity 'medium'`; tài khoản từ chối `gpt-6-sol` làm model điều phối thì thử lại một lần với `gpt-5.6-terra`. Trước 0.5.116: **cả nhóm hỏng từ 05/11/2026 (W-018)** — Codex trả 502 "did not return an image" ở mọi tài khoản, trên cả hai production; đây là thay đổi phía Codex, 9Router không đổi gì. app.wecat.vn đã map sang `gpt-6-sol-image` ([#482](https://github.com/wecat-team/wecat-product-intelligence/pull/482)). Mô tả bên dưới là hành vi khi nhóm này chạy lại. Model điều phối là `gpt-6-sol` từ 0.5.111 (0.5.109: `gpt-5.6-terra`, 0.5.104: `gpt-5.6-sol`, trước đó `gpt-5.5`), model vẽ là chính model tool. Nếu tài khoản nào không được dùng model điều phối thì mọi tool ảnh trên tài khoản đó lỗi; canary `gpt-image-*` bắt trường hợp này.
- Ảnh tham chiếu: `image` là chuỗi khi có một ảnh, `images` là mảng khi có nhiều ảnh; `response_format=binary` đặt trên query.

## Đã gỡ hoặc không có trong catalog

- `gpt-5.5`, `gpt-5.5-review`, `gpt-5.5-image`, `gpt-5.3-image`: upstream gỡ từ 0.5.104 vì coi là model đã ngừng. Request vẫn được chuyển lên upstream, nhưng có thể trả 400 bất cứ lúc nào. app.wecat.vn đã thôi dùng (map sang `gpt-5.6-sol-image` / `gpt-5.6-terra`, migration 0080).
- `gpt-5.6-luna-image`, `gpt-5.6-terra-image`, `gpt-5.6-sol-image`: upstream gỡ từ 0.5.111 vì coi `gpt-6-sol-image` thay thế. Request vẫn được chuyển lên upstream với model chính `gpt-5.6-*` kèm đủ ảnh tham chiếu (contract kiểm offline mỗi lần gate), chỉ mất khỏi `/v1/models`/dashboard. app.wecat.vn ghi cứng danh sách model nên không bị ảnh hưởng. Đổi mặc định sang `gpt-6-sol-image` là việc riêng của app, chỉ làm sau khi thử thật đạt.
- Nhóm tool `gpt-image-*` tuy có trong catalog nhưng hỏng từ 05/11 (W-018, phía Codex); không dùng cho đến khi thử thật đạt lại.
- Chỉ `gpt-6-sol-image` có trong catalog (model ảnh dạng model chính). Các `gpt-6-…-image` khác vẫn được chuyển thành model chính kèm tool sinh ảnh. `gpt-6-luna-image` thử 27/10 với 2 ảnh tham chiếu: 200, ~20 s (rẻ nhất, nhưng không có trong catalog nên cùng rủi ro bị chặn như nhóm `gpt-5.6-*-image`). Model khác chưa được kiểm; app từng ghi nhận `gpt-6-astra-image` kèm ảnh tham chiếu trả 502 (19/09). Không bật model nào cho đến khi thử đạt với ảnh tham chiếu.

## Khi cập nhật danh sách model ở app

1. Chỉ thêm model có trong bảng trên. Gỡ model khỏi app trước khi gateway gỡ nó.
2. Model mới: thử một lượt thật với đúng payload của app (vision, JSON có cấu trúc, ảnh tham chiếu) và ghi kết quả vào PR của app.
3. Đổi model mặc định hoặc gỡ model: migration cấu hình đã lưu, có bảng backup để downgrade (tiền lệ migration 0080).
4. Sau deploy app: kiểm usage gateway theo model; không còn request tới model đã gỡ.
5. Khi nâng 9Router có đổi catalog: cập nhật file này trong cùng PR nâng upstream, và sau rollout chạy bàn giao cho repo app theo [APP-SYNC](APP-SYNC.md) (`node wecat/app-handoff.mjs`).
