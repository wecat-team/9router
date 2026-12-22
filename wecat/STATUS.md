# Tình trạng 9Router WeCat

Cập nhật: **2026-12-22** (cả hai production chạy 0.6.5). Đây là nơi duy nhất ghi "đang ở đâu". Cập nhật file này trong cùng PR khi nâng upstream, và sau mỗi lần rollout production. Chỉ dùng tên vai trò primary/secondary; hostname, IP và credential không vào repo.

## Upstream

- Nguồn: [`decolua/9router`](https://github.com/decolua/9router), phát hành bằng tag `vX.Y.Z` trên `master`.
- Bản đang chạy production: **0.6.5**, commit `e6214d74f5830fb8f2301cdf449d471031f0e154` (fork `d7e0d31c` trên `master`, [PR #44](https://github.com/wecat-team/9router/pull/44)), vẫn kèm bản vá đường ảnh chờ upstream [#5782](https://github.com/decolua/9router/pull/5782); 0.6.3 giữ làm image rollback.
- Bản trước: **0.6.3** (`44e0aa4ffabc1ea8665b12a5de2a5bfb127a9cfd`, [PR #42](https://github.com/wecat-team/9router/pull/42)), chạy 16/12–22/12.
- PR #10 squash merge nên `master` không chứa tổ tiên upstream; `prepare-upstream` gặp 19 conflict (merge-base v0.5.95). Fork không sửa file nào trong số đó nên lấy nguyên bản upstream. PR nâng upstream sau nên giữ merge commit để tránh lặp lại.

### Nâng 0.6.5

- Upstream 0.6.3 → **0.6.5** (`e6214d74f5830fb8f2301cdf449d471031f0e154`; upstream không phát hành tag 0.6.4): 33 commit, 182 file, áp diff. Conflict 1 file fork-owned `src/sse/handlers/imageGeneration.js`: giữ khối `image_not_returned` của fork, bỏ `recordImageRequestUsage` vì upstream đã ghi usage ảnh qua `recordUsage`. Sau khi giải, phần khác upstream ở đường ảnh chỉ còn bản vá #5782. `treeDrift` sạch.
- **SQLite (schema 2 → 3):** thêm bảng `thinkingCache` lưu dữ liệu replay reasoning của Codex/Claude, mã hoá AES-GCM bằng khoá `auth/thinking-cache.key` trong volume (tạo lần đầu dùng). Giới hạn 128 MB/30.000 dòng, giữ 7 ngày. Bảng chỉ thêm, image 0.6.3 vẫn đọc được DB.
- **Codex:** executor lưu `reasoning.encrypted_content` của mỗi lượt và phát lại khi hội thoại nhiều lượt khớp phiên; Codex từ chối reasoning cũ thì tự gửi lại một lần không kèm reasoning. Giữ namespace của tool qua các provider; thêm mức `persistent` cho `gpt-6.3-astra`. Catalog, định danh CLI 0.177.1 và đường ảnh Codex không đổi; `app-handoff`: không cần bàn giao.
- **Catalog model:** tự đồng bộ danh sách model mỗi 6 giờ bằng một tài khoản mỗi provider (Codex gọi `backend-api/codex/models`), chỉ dùng cho dashboard và `/v1/models`, không tham gia định tuyến; model ngoài catalog vẫn đi tiếp. Tắt bằng `MODEL_CATALOG_SYNC=off`.
- **Usage:** ảnh thành công luôn được ghi một lần kể cả khi thiếu token; thêm `GET /api/usage/keys` và lọc `/api/usage/stats` theo `keyId`.
- **Dependency/bảo mật:** Next 16.4.6 → 16.5.3, `undici` 7.30.5, `node-forge` 1.4.5, `sharp` 0.35.6, ghim `semver`; không có install script mới. Node ghim theo upstream: `node:22.24.0-alpine@sha256:83d923b3…` trong `wecat/Dockerfile` và `validation.json`.
- Phần còn lại thuộc provider WeCat không dùng (Claude 5.6, Gemini, OpenRouter, Jina Search, Antigravity, OpenCode, CodeBuddy, DeepSeek, NVIDIA) và dashboard.
- Gate diagnostic trên nhánh: ops, contracts, mutation, critical, build amd64, container smoke đạt. Gate phát hành trên `master` `d7e0d31c` đạt, receipt khớp commit và image.
- **Rollout 22/12:** nâng gói hệ thống và reboot từng host trước (kernel 5.15.0-217, docker-ce 29.10.2; secondary 15:19–15:21, primary 15:24–15:26, ~45 s router mất kết nối mỗi host), rồi secondary 15:28 (gate rảnh lượt 1) và primary 15:39 (fast-swap, 33×502 lúc đổi). Dọn đĩa: primary 3,6 → 15 GB trống, secondary 4,3 → 5,7 GB; mỗi host chỉ giữ image 0.6.3 và backup boundary 0.6.5.

### Nâng 0.6.3

- Upstream 0.6.2 → **0.6.3** (`44e0aa4ffabc1ea8665b12a5de2a5bfb127a9cfd`): 11 commit, 68 file, áp diff, 0 conflict, `treeDrift` sạch; không file fork-owned nào bị upstream sửa, vẫn giữ bản vá #5782. Không đổi schema DB, catalog, executor hay đường ảnh Codex; định danh Codex CLI giữ 0.177.1. `app-handoff`: không cần bàn giao.
- **Dashboard:** bỏ lớp blur toàn màn hình làm GPU chạy liên tục, thu gọn font icon (3,8 MB), trang Usage nhẹ hơn.
- **Đường chat:** bộ đếm request đang chạy (chỉ cho trang Usage) viết lại, mỗi request một handle, tự hết sau 15 phút không hoạt động; không tham gia chọn tài khoản hay định tuyến.
- **Token Saver:** custom prompt thành nhiều preset kèm hội thoại mẫu; cài đặt cũ vẫn đọc được. Cả hai host không bật custom prompt, nên request không đổi. Claude Code có thêm model riêng cho compact (WeCat không dùng). Kiểm quyền API key chỉ tách hàm, giữ nguyên kết quả.
- **Dependency:** chỉ thêm `subset-font` và 5 package phụ thuộc, tất cả là devDependency (build font icon), không có install script.
- Gate diagnostic trên nhánh: ops, contracts, mutation, critical, build amd64, container smoke đạt.
- Trước rollout, operator duyệt xoá 5 bản sao DB trong `db/backups/` của primary (trùng hash với bản trong `/opt/9router`), đĩa từ 1,9 GB lên 6,4 GB trống.
- Gate phát hành trên `master` `805d27ba` đạt; receipt khớp image `sha256:21af1fcb…`, nạp sang hai host bằng `ship-image`.
- Rollout 16/12 (thứ tư, operator duyệt nâng ngay), hai host chạy song song vì không đổi đường Codex: **secondary 08:36 giờ VN** (`operator-rollout.py`, gate rảnh ngay lượt 1), **primary 08:38** (`fast-swap.py`). Cả hai đạt shadow/bảo toàn key/provider, canary 3/3, monitor 180 s, RestartCount=0; ảnh thật `gpt-6.1-terra-image`/`gpt-6.2-sol-image` thành công.
  - Primary: **33×502 trên `/v1/images/generations` trong 3 giây lúc đổi container** (ảnh đang chạy bị cắt; lúc đó ~40 ảnh/phút), sau đó toàn 200. App.wecat.vn tự gửi lại 502 trong 90 s. Đổi nhanh giữa đợt ảnh buổi sáng cắt khoảng số ảnh đang chạy: lượt sau ưu tiên khung 04–07h (W-017) hoặc giờ vắng.
  - Sau rollout xoá 2 bản sao DB mới trong `db/backups/` (trùng hash với `/opt`), đĩa primary 1,6 → 3,6 GB. `/opt/9router` còn backup các lượt 0.5.128, 0.5.131, 0.6.1, 0.6.2, 0.6.3 (~9 GB); dọn bớt khi operator duyệt.

### Nâng 0.6.2

- Upstream 0.6.1 → **0.6.2** (`467e8ed720641e9fb1fbb22545c56036c10078be`): 18 commit, 84 file, áp diff, 0 conflict, `treeDrift` sạch; không file fork-owned nào bị upstream sửa, vẫn giữ bản vá #5782. Không đổi schema DB, không đổi dependency (lockfile chỉ đổi số version), không đổi route `/v1`.
- **Định danh Codex CLI 0.167.1 → 0.177.1:** dùng chung cho chat và ảnh, nên mọi request Codex đều mang định danh mới. Gate offline không chứng minh được Codex chấp nhận; phải thử thật trên secondary trước primary, gồm cả model ảnh app đang dùng (`gpt-6.1-terra-image`, `gpt-6.1-sol-image`, `gpt-6.2-sol-image`), vì canary chuẩn chỉ thử `gpt-5.6-luna-image` và một model tool.
- **Codex xếp hàng:** 9router giữ response tới khi có output hoặc quá 4 phút (trước đây nhả sau ~79 s), để quá tải sau lúc chờ lâu vẫn chuyển được tài khoản thay vì trả 200 rỗng. Nginx primary (`/v1`: 86400 s) và Caddy secondary (không đặt giới hạn) không cắt. App có timeout đọc chat 120 s nên sẽ tự ngắt trước mốc 4 phút; nginx 13–14/12 cho chat p99 ≤14 s, nên hiếm gặp.
- **Catalog:** thêm `gpt-6.3-astra` (và `[1m]`), không gỡ model nào. Giá `gpt-6.2-sol`/`gpt-6.2-astra` trên trang Usage trước đây tính 0 USD, nay có giá; chỉ là ước tính, không đổi quota.
- Phần còn lại thuộc provider WeCat không dùng (Cursor, ChatGPT plan, Google AI Plan, OpenDesign, Antigravity, Kimi, Kiro, Ollama, MiniMax) và dashboard.
- Gate diagnostic trên nhánh: ops, contracts, mutation, critical, build amd64, container smoke đạt.
- Gate phát hành trên `master` `fc196dbe` đạt; receipt khớp image `sha256:19994c24…`, nạp sang hai host bằng `ship-image`.
- Rollout 14/12 (thứ hai, operator duyệt chạy ngay): **secondary 09:22 giờ VN** bằng `operator-rollout.py` (lượt 1 gate không rảnh trong 15 phút, chưa đổi gì; lượt 2 đạt), **primary 09:35** bằng `fast-swap.py`. Cả hai đạt shadow/bảo toàn key/provider, canary 3/3, monitor 180 s, RestartCount=0. Codex chấp nhận định danh 0.177.1: ảnh thật `gpt-6.1-terra-image` và `gpt-6.2-sol-image` thành công trên cả hai host. Primary không có 5xx trên `/v1` lúc đổi.
- **Đĩa primary còn 2,0 GB (94%)** sau rollout. Mỗi lượt đổi nhanh để lại 4 bản sao DB (~1 GB/bản): shadow và boundary, vừa trong volume `db/backups/` vừa trong `/opt`. Bản trong volume trùng hash với bản `/opt`. Phải dọn (operator duyệt) trước lượt rollout kế tiếp; `fast-swap.py` nên tự xoá bản trong volume sau khi copy xong.
- `app-handoff v0.6.1`: chỉ thêm `gpt-6.3-astra`, app không bắt buộc đổi.

### Nâng 0.6.1

- Upstream 0.5.131 → **0.6.1** (`2fb8f56fc8c3ea1a6c583e13a6dd46f8788563ce`): 29 commit, 213 file, áp diff, 0 conflict, `treeDrift` sạch; không file fork-owned nào bị upstream sửa. Catalog và đường model Codex không đổi (registry, `imageProviders/codex.js`, định danh CLI); contract 23 check và mutation đạt.
- **SQLite:** chỉ thêm cột nullable cho `apiKeys` (`note`, `limitType`, `limitValue`, `limitReset`, `expiresAt`) và index `usageHistory(apiKey, timestamp)`. Key cũ đọc ra là không giới hạn, không hết hạn. Image 0.5.131 vẫn đọc được DB mở rộng (như tiền lệ 0.5.99). Index tạo lúc khởi động đầu: primary có ~2,2 triệu dòng `usageHistory` (DB ~950 MB), nên lần đổi container đầu trên primary lâu hơn; bước shadow đo thời gian này trước handoff.
- **API key:** tính năng mới giới hạn USD/token theo kỳ và hạn dùng cho từng key; `/v1` trả `401 key_expired` / `429 quota_exceeded`. Chỉ áp dụng khi key được đặt giới hạn trong dashboard; key WeCat hiện không đặt. Không bật trong đợt nâng này.
- **Khoá 429 (đổi hành vi):** trước đây chỉ thăm dò usage Codex khi mọi tài khoản bị khoá. Từ 0.6.1, mỗi request có tài khoản đang khoá 429 sẽ kích hoạt thăm dò nền (tối đa một lần đọc usage/3 phút/tài khoản, có thể kèm refresh token) và gỡ khoá khi `limitReached === false`. `limitReached` lấy từ rate limit Codex thường, không có trường riêng cho quota ảnh: tài khoản hết lượt ảnh có thể bị gỡ khoá sớm rồi khoá lại ở lượt 429 kế tiếp. 72 giờ gần nhất primary không có khoá 30 phút nào (bản vá #5782), mọi khoá ≤5 phút. Theo dõi sau rollout: số dòng `released … 429 lock` / `cleared locks` và tỷ lệ 429 so với trước.
- **Codex:** giữ handshake tới `response.metadata`; request không stream bị upstream im lặng quá 120 s (`RESPONSES_JSON_IDLE_TIMEOUT_MS`) trả 504 thay vì treo; bỏ lookahead/lookbehind khỏi `pattern` của schema tool. Token refresh Codex không đổi (chỉ thêm provider mới).
- **Dependency (bảo mật):** `node-forge` 1.4.4, `ws` 8.23.2, `dompurify` 3.5.1, `cross-spawn` 7.1.2, `minimatch` 11 (eslint); thêm `@isaacs/nonrecursive-glob-match`, không install script.
- Phần còn lại thuộc provider WeCat không dùng (Google AI Plan, OpenCode Console, MiniMax, TTS, OpenRouter TTS, Claude lock probe) và dashboard đổi giao diện (liquid-glass); browser smoke của gate kiểm login và trang Providers.
- Gate phát hành trên `master` `1f3a58c0`: ops, contracts, mutation, critical 141/141, build amd64, container/browser smoke (dashboard giao diện mới) đạt; receipt khớp image `sha256:3aa68a31…`, nạp sang hai host bằng `ship-image`. `app-handoff v0.5.131`: không cần bàn giao.
- Trước rollout, đĩa primary còn 4,5 GB (dưới ngưỡng 7 GB): operator duyệt xoá image 0.5.119/0.5.123 và backup các lượt 0.5.119, 0.5.123-fastswap, 0.5.128 (giữ backup lượt 0.5.131 và thư mục `/opt` lượt 0.5.128), còn 12 GB.
- Rollout 13/12 (chủ nhật, operator duyệt chạy ngay): **secondary 16:04 giờ VN** bằng `operator-rollout.py`, **primary 16:15** bằng `fast-swap.py`. Cả hai đạt shadow/bảo toàn key/provider/cấu hình, canary (chat, `gpt-5.6-luna-image` 2 ảnh tham chiếu, tool ảnh qua `gpt-6-sol`), monitor 180 s, RestartCount=0. Primary: shadow có tạo index trên ~2,2 triệu dòng đạt sau 144 s; đổi container tới auth 33 s; 1×502 lúc đổi (request ảnh đang chạy). 10 phút đầu chưa có dòng `released … 429 lock` / `cleared locks` trên host nào.
  - Secondary: lệnh khởi chạy redirect nhầm stdout về `/dev/null` nên `secondary.log` trống; kết quả lấy từ `canary.json`/`result.json` trong thư mục backup. Lượt sau dùng `nohup setsid python3 … </dev/null >secondary.log 2>&1 &`.


### Nâng 0.5.131

- Upstream 0.5.128 → 0.5.131 (`4dc4d3d292479d348b3a5f4730eb7d7523e51be4`): 21 commit, 74 file, áp diff, 0 conflict, `treeDrift` sạch.
  - Upstream sửa hai file fork-owned: `imageGenerationCore.js` (thêm một dòng header usage cho chế độ binary) và `codex-native-image-generation.test.js`. Diff áp sạch, bản vá #5782 giữ nguyên.
  - Cây candidate chỉ khác upstream ở phần vá của fork.
- **Codex:**
  - Đường ảnh trả `usage` cho client: trường `usage` trong JSON (giữ dạng `input_tokens`/`output_tokens` của Codex), trong event `done` của SSE, và các header `X-Usage-*-Tokens` khi `response_format=binary`. Đây là mục 2 của [decolua/9router#5905](https://github.com/decolua/9router/issues/5905). Số này là token của model điều phối, không gồm chi phí vẽ ảnh.
  - Bỏ `uniqueItems` khỏi schema tool trước khi gửi, vì Codex trả 400 cho từ khoá này.
  - Thêm rule backoff cho các câu báo quota (`rate_limit_exceeded`, tokens/requests per minute, "exceeded your current quota"). `usage_limit_reached` có `resets_at` vẫn đi theo bản vá #5782.
  - Catalog và đường model không đổi, không cần bàn giao danh sách model. App có thể bắt đầu đọc `usage`.
- Dependency: chỉ `wreq-js` 3.2.0 → 3.3.0 (devDependency, cùng các binding), dùng cho provider Claude mà WeCat không dùng. SQLite không có migration.
- Bảo mật: không có route API mới. Không đổi `custom-server.js`, `dashboardGuard.js`, Dockerfile, `imageGeneration.js`. `auth.js` chỉ thêm tùy chọn lọc theo `authType`. `lazyRuntime` có thể tải `wreq-js` từ npm lúc chạy, nhưng chỉ khi dùng provider Claude. Proxy dispatcher thêm giới hạn keep-alive; cả hai host không dùng proxy.
- Phần còn lại thuộc provider WeCat không dùng (Claude TLS, xAI TTS/STT, Desearch, Mistral, Kiro, HuggingFace, Tailscale, Muse Web, GLM-5.4).
- Gate diagnostic trên nhánh candidate: ops, contracts, mutation, critical 141/141, build, container smoke đạt.
  - Máy operator đã lên Ubuntu 26.04, nên Playwright 1.58.2 không tự tải browser. Phải cài bản build cho ubuntu24.04 bằng `PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64 npx playwright install chromium-headless-shell` trong `wecat/`, hoặc dùng `WECAT_CHROME_EXECUTABLE`.
- Gate phát hành trên `master` `c9c3939d`: ops, contracts, mutation, critical 141/141, build amd64, container smoke đạt; receipt khớp image `sha256:944f5e1b…`, nạp sang hai host bằng `ship-image`.
- Rollout 10/12 (operator duyệt chạy ngay, giờ cao điểm): **primary 10:09 giờ VN bằng đổi nhanh** (`fast-swap.py`, không giữ traffic theo W-017), **secondary 10:32** bằng `operator-rollout.py`. Cả hai đạt shadow/bảo toàn key/provider, canary 3/3 và monitor 180 s, RestartCount 0.
  - Secondary lần 1 dừng trước khi đổi gì vì gate không rảnh trong 15 phút (traffic ảnh liên tục); chạy lại thì đạt.
  - Primary: `fast-swap.py` cần `/run/lock/9router-upgrade.lock` (tmpfs, mất sau reboot) và còn regex image của lượt cũ; lượt sau kiểm cả hai trước khi chạy.
  - Cả hai host còn `/var/run/reboot-required`, chưa reboot.

### Nâng 0.5.128

- Upstream 0.5.123 → 0.5.128 (`1f3117cd4102fa576654301a7d7f7b207361492b`): 41 commit, 132 file, áp diff, 0 conflict, `treeDrift` sạch; không file fork-owned nào bị upstream sửa.
- **Codex:** catalog và đường model không đổi (`app-handoff v0.5.123`: không cần bàn giao). Executor Codex giữ handshake SSE để chuyển sang tài khoản khác khi upstream báo quá tải ngay đầu luồng, thay vì trả lỗi cho client.
- SQLite không có migration; `pricingRepo` chỉ đổi logic tính giá ước tính. Lockfile chỉ đổi version, dependency giữ nguyên. Token refresh chỉ đổi Kiro (WeCat không dùng).
- Bảo mật: không đổi `custom-server.js`, auth, `dashboardGuard.js`, Dockerfile, `imageGeneration.js`.
- Gate phát hành trên `master` `222705f7`: ops, contracts, mutation, critical 139/139, build amd64, container smoke đạt; receipt khớp image. Rollout: secondary 14:39 giờ VN 06/12, primary 18:38 giờ VN 06/12 (chủ nhật, operator duyệt chạy sớm, 3 request/30 phút trước khi chạy). Cả hai đạt canary/monitor rồi reboot host.

### Nâng 0.5.123

- Upstream 0.5.119 → 0.5.123 (`5ae63d22847e07042e235b40e1d926b65e509013`): 35 commit, 152 file, áp diff, 0 conflict, `treeDrift` sạch; không file fork-owned nào bị upstream sửa. Upstream đã dời tag `v0.5.119` từ `1855aa44` sang `d1970ac9` (commit con, chỉ nâng version trong `package.json`), nên `git fetch --tags` báo *would clobber*: cập nhật tag local sau khi kiểm diff, đừng dùng `--force` mù.
- **Codex:** thêm `gpt-6.2-sol`, `gpt-6.2-astra` và bản `[1m]`, không gỡ model nào, định danh CLI giữ 0.167.1. So offline 576 tổ hợp request (9 model WeCat dùng × 8 mức reasoning × 4 kiểu body × stream/non-stream) qua translator và executor Codex: payload giống hệt 0.5.119, không tính session/cache/metadata. Không cần đổi app.
- **Bản vá kèm theo (chờ upstream [#5782](https://github.com/decolua/9router/pull/5782)):** khi Codex trả 429 `usage_limit_reached` có `resets_at`/`resets_in_seconds`, đường ảnh nay khoá tài khoản tới lúc reset (trần 30 phút như đường chat) thay vì backoff 2 s…5 phút rồi gọi lại. Hai test suite của bản vá vào `criticalSuites`. Đã xác nhận trên primary sau rollout: một tài khoản hết lượt ảnh bị khoá `gpt-image-2.6-flare` 1800 s thay vì tối đa 300 s. Upstream không trả trường reset thì vẫn dùng backoff cũ.
- Dependency: Next 16.4.3 → 16.4.6, node-forge 1.4.0 → 1.4.3; app không thêm package hay install script. SQLite không có migration, chỉ thêm setting `reaAllowEnabled` (mặc định tắt) và trường tùy chọn `upstreamModelId` của custom model.
- Bảo mật: không đổi `custom-server.js`, auth, `dashboardGuard.js`. Route mới `/api/media-providers/tts/elevenlabs/models` nằm trong `ALWAYS_PROTECTED`. **Không bật "REA allow"**: tùy chọn này xoá đoạn chính sách bảo mật khỏi system prompt của client. `/v1/models` thêm lượt gọi `opencode.ai` không đặt timeout do opencode là provider no-auth; app không dùng route này.
- Phần còn lại thuộc provider WeCat không dùng (Antigravity, Kiro, OpenDesign Go, DeepRelay, ElevenLabs, NVIDIA NIM, Cloudflare AI, Alibaba, Kimi, Mistral, Qoder…).

### Nâng 0.5.119

- Upstream 0.5.116 → 0.5.119 (`1855aa44473e88feac9d3f131b9c0c5fc9706b68`): 39 commit, 116 file, áp diff, 0 conflict, `treeDrift` sạch; không file fork-owned nào bị upstream sửa. Upstream chỉ nâng `cli/package.json`; `package.json` gốc vẫn ghi 0.5.116, nên công cụ fork lấy version từ tag và gắn `APP_VERSION` theo `upstreamVersion` trong `validation.json`. Từ image `0.5.119` build lại (PR #30), `wecat/Dockerfile` còn ghi `APP_VERSION` vào `package.json` trước khi build, nên dashboard/`/api/version` hiện đúng 0.5.119; gate kiểm số này trong image. Upstream đã có PR sửa gốc: [decolua/9router#5651](https://github.com/decolua/9router/pull/5651).
- **Lý do nâng gấp (W-019):** primary 0.5.116 crash 16 lần vì hết heap giờ cao điểm. 0.5.119 đưa `undici` 8.12.4 → **7.30.2** (bỏ HTTP/2 mặc định của 8.x), và ngừng quảng bá `zstd` khi runtime không giải được.
- **Codex:** định danh Codex CLI 0.159.0 → **0.167.1** (Codex trả 400 cho `gpt-6.1-sol` với bản cũ từ 10/11). Catalog Codex không đổi.
- **Ảnh Codex:** model tool `gpt-image-*` có ảnh tham chiếu (n=1, size auto, png) chuyển sang endpoint native `images/edits`; trước đó đi Responses và bị `Complexity 'medium'` ở một số tài khoản (W-018). Tài khoản từ chối `gpt-6-sol` làm model điều phối thì thử lại một lần với `gpt-5.6-terra`. Đường model chính `*-image` mà app.wecat.vn dùng không đổi; contract và mutation-check vẫn đạt.
- Khác: passthrough stream chỉ gửi một `[DONE]`; `/v1/models` thêm `thinking_levels` (trường mới, app không đọc); `imageGenerationCore` có bước thử lại do adapter quyết định. Phần còn lại thuộc provider WeCat không dùng (Claude Fable 5.2/Haiku 5.5, Gemini 4 Carbon, synthetic.new, SenseNova quốc tế, OpenCode, Qoder, NVIDIA NIM, MiniMax…).
- Bảo mật: không có route API mới; các route đổi (`providers/validate`, `providers/[id]/models`, `cli-tools/opencode-settings`, `usage/[connectionId]`) nằm sau chặn `/api/*` cần đăng nhập. `proxyFetch` chỉ thêm cập nhật nền phiên bản Claude CLI (gọi npm registry) khi request mang header Claude CLI; Codex không dùng. Log proxy chỉ ghi host, không ghi credential/URL đầy đủ. Không đổi `custom-server.js`, auth, SQLite/migration, `imageGeneration.js`, `dashboardGuard.js`.

### Nâng 0.5.116

- Upstream 0.5.112 → 0.5.116 (`1339107e624d1ab150c6a0c2c2ee22caa7e9db2f`): 29 commit, 95 file, áp diff, `treeDrift` sạch. Conflict chỉ ở hai file fork-owned tạm của bản vá #5477: upstream đã merge #5477 (điều chỉnh cho endpoint ảnh native) nên lấy nguyên bản upstream và gỡ khỏi `FORK_OWNED_FILES`.
- **Ảnh Codex (W-018):** 0.5.116 có sẵn bản sửa đường ảnh tool; request tool không ảnh tham chiếu, size `auto` đi endpoint native mới. Thêm `gpt-image-2.6-flare`, `gpt-image-2.6-sunburst`. Đường model chính (`*-image`) không đổi.
- **Dependency:** `undici` 7.30.1 → **8.12.4** (major; engines node >=22.19, image dùng 22.23.4). `proxyFetch` luôn gọi fetch của gói undici; test refresh Codex phải mock `undici` (trước đó 4 test gọi thật `auth.openai.com` với token giả), file test thành fork-owned.
- **Bảo mật:** route mới `/api/oauth/commandcode/auto-import` trả `apiKey` đọc từ `~/.commandcode/auth.json` nhưng upstream không thêm vào `ALWAYS_PROTECTED`/`LOCAL_ONLY_PATHS` như các auto-import khác; fork thêm (`src/dashboardGuard.js` thành fork-owned).
- Không đổi `custom-server.js`, auth, SQLite/migration, `imageGeneration.js` (bản vá #22 giữ nguyên).

### Nâng 0.5.112

- Upstream 0.5.111 → 0.5.112 (`1fe586bb1cf35e1ed0cb2150a8ef7d1db040b21d`): 14 commit, 48 file, áp diff (master mất tổ tiên upstream), 0 conflict, `treeDrift` sạch. Không đổi `custom-server.js`, auth, SQLite/migration, đường sinh ảnh, executor Codex hay `src/sse`; dependency không đổi (lockfile chỉ đổi version). DB tương thích rollback 0.5.111.
- **Codex:** chỉ thêm `gpt-6.1-terra` (`responsesLite`, giá ước tính 1/5, context 500k); không gỡ model nào, mọi model app.wecat.vn đang dùng giữ nguyên. Xem [MODELS](MODELS.md).
- **Chat non-stream:** upstream trả đúng status lỗi khi SSE có frame `error` trong `nonStreamingHandler`. Codex có `forceStream` nên chat `stream:false` đi qua `handleForcedSSEToJson` (không đổi): hành vi lỗi app nhận được không đổi.
- **Dockerfile upstream:** thêm `npm install wreq-js playwright-core` không ghim version, chỉ cho OpenCode Free và provider web (lazy runtime). **Không chép** sang `wecat/Dockerfile`: WeCat không dùng các provider này, và cài không qua lockfile trái chính sách lock của fork. `lazyRuntime` không được executor Codex dùng.
- Bảo mật: route mới `/api/oauth/minimax-code{,-global}/lease-{status,connect}` nhận đường dẫn data dir rồi kết nối unix socket theo đó; `dashboardGuard` khớp tiền tố nên các route này chỉ gọi từ local và bắt buộc đăng nhập. Header/IP/xác thực API key không đổi.
- Phần còn lại không thuộc đường WeCat dùng: MiniMax Code lease, provider Nace Drex (System One), CommandCode headers, CodeBuddy headers, NVIDIA reasoning alias, DeepSeek PoW hash, Copilot Claude 5.5 thinking, schema Gemini, bulk-add key.
- Gate operator trên candidate local (diagnostic cho khảo sát) đạt: ops, contracts, mutation, critical 93/93, build amd64, container smoke. Gate phát hành chạy lại trên commit `master` `42b7ee16` sau squash merge: đạt (critical 93/93, build, container smoke), receipt khớp image. Rollout: secondary 09:07 giờ VN 29/10, primary 00:00 giờ VN 30/10 qua watcher (0 request/30 phút); cả hai đạt canary/monitor, chi tiết ở mục Production.
- Bàn giao app (`app-handoff.mjs v0.5.111`): không model nào bị gỡ, chỉ thêm `gpt-6.1-terra`; app.wecat.vn không cần đổi (`appHandoff: not-needed`). Thêm `gpt-6.1-terra` vào app là tùy chọn, cần thử thật trước.

### Nâng 0.5.111

- Upstream 0.5.109 → 0.5.111 (`3a978a631ad65529c06e48ce495092d5bba29f46`): 17 commit, 56 file, áp diff (master mất tổ tiên upstream), 0 conflict, `treeDrift` sạch. Không đổi `custom-server.js`, auth, SQLite/migration, Dockerfile hay dependency (lockfile chỉ đổi version); DB tương thích rollback 0.5.109.
- **Ảnh Codex (ảnh hưởng WeCat):** upstream gỡ `gpt-5.6-{luna,terra,sol}-image` khỏi catalog, thêm `gpt-6-sol-image`; model điều phối tool `gpt-image-*` đổi `gpt-5.6-terra` → `gpt-6-sol`. Request tới 3 model đã gỡ vẫn đi tiếp tới đúng model chính kèm đủ ảnh tham chiếu; contract đổi sang kiểm passthrough (23 check), mutation-check giữ nguyên. app.wecat.vn ghi cứng danh sách model, không đọc `/v1/models`, nên không cần đổi app trước khi nâng. Rủi ro còn lại: tài khoản không được dùng `gpt-6-sol` sẽ lỗi tool ảnh; canary `gpt-image-2` (primary) và `gpt-image-2.5-sunburst` (secondary) kiểm đúng chỗ này. Chi tiết: [MODELS](MODELS.md).
- Phần còn lại không thuộc đường WeCat dùng: Ollama TTS/embedding, provider Runcrate, Kimi K3.1 Pro, OpenCode Free (TLS/fingerprint), DeepSeek, thinking Claude Haiku/GPT-5.6 qua OpenAI Compatible, Headroom, translator ảnh trong tool message, thẻ CLI Pi. `executors/base.js` chỉ thêm tham số tùy chọn cho OpenCode.
- Thử thật `gpt-6-sol-image` trước rollout (trên 0.5.109, ảnh mẫu, quality low): cả hai host đạt với 1 và 2 ảnh tham chiếu (15–23 s); tài khoản Pro (primary), Team/Plus (secondary) dùng được `gpt-6-sol`. Chưa thử với ảnh/prompt thật của app; đổi model mặc định của app là việc riêng.
- Gate operator chạy trên commit master `605a6b0e` sau squash merge (khác lượt 0.5.109). Rollout: secondary 19:37 giờ VN 26/10, primary 00:00 giờ VN 27/10 qua watcher; cả hai đạt canary/monitor, chi tiết ở mục Production.

### Nâng 0.5.109

- Upstream 0.5.104 → 0.5.109: 39 commit, 259 file, áp diff (master mất tổ tiên upstream), `treeDrift` sạch. Không có migration SQLite; SQLite chỉ thêm strip NUL byte khi bind.
- Ảnh Codex: model điều phối nhóm `gpt-image-*` đổi `gpt-5.6-sol` → `gpt-5.6-terra` (OpenAI từ chối sol trên gói Go); bỏ qua tài khoản Free khi tạo ảnh; plan đọc từ token thật. Nhóm `gpt-5.6-*-image` worker dùng không đổi. Contract 20 check và mutation-check đạt.
- Bảo mật: Node ghim `22.23.4-alpine` (CVE-2026-111497) trong `wecat/Dockerfile`/`validation.json`; `undici` 7.30.1; Next.js 16.1.6 → 16.4.2; dependency thêm `ws`, `ajv`, `playwright-core`, `wreq-js`, bỏ `express`, `http-proxy-middleware`. Không thêm `ffmpeg` (chỉ phục vụ `cx/transcribe`).
- Conflict khi áp diff: `.gitignore` (giữ cả hai) và `tests/unit/codex-refresh-token.test.js` (upstream nay cũng dùng lead 10 phút như fork đã sửa; lấy bản upstream). Gate lần 1 fail ở critical vì marker còn sót trong test này; sửa, amend, gate lần 2 đạt (ops, contracts, mutation, 89 critical, build amd64, container smoke, receipt gắn commit/image).
- Khác với 0.5.99/0.5.104: image được gate và build trên commit nhánh `1a2a1bd4` rồi ship/rollout trước khi merge; master sau squash merge có SHA khác nhưng cùng tree. Lần sau gate trên commit master.
- Vận hành cùng ngày (không thuộc fork): primary gia hạn được cert Let's Encrypt sau khi cài lại plugin nginx của certbot (renew fail từ 16/10, cert hết hạn 15/11); secondary dọn 8 image router cũ (ổ data 69% → 56%); hai tài khoản Codex Pro trên primary hết hạn ~2 giờ chiều 23/10 gây 227 lỗi ảnh rồi tự ổn sau gia hạn.

### Nâng 0.5.104

- Upstream gỡ `gpt-5.5`, `gpt-5.5-review`, `gpt-5.5-image`, `gpt-5.3-image` khỏi catalog Codex. Request tới các model này vẫn được chuyển lên upstream (đã test offline), chỉ mất khỏi `/v1/models`/dashboard; upstream coi `gpt-5.5` là model đã ngừng. app.wecat.vn đã chuyển cấu hình sang model 5.6 trước đợt nâng; contract giữ kiểm tra passthrough cho `gpt-5.5-image`.
- Ảnh dạng tool (`gpt-image-*`) đổi model điều phối `gpt-5.5` → `gpt-5.6-sol`. Contract kiểm tool model giữ nguyên và model điều phối còn trong catalog; canary thật chạy thêm `gpt-image-2` (primary) hoặc `gpt-image-2.5-sunburst` (secondary), song song với ảnh luna để không kéo dài thời gian giữ gate. Canary dùng 3 lượt gọi thật.
- `/v1/models` liệt kê thêm provider miễn phí không cần auth (opencode, …); khả năng gọi đã có từ 0.5.99. ACL theo key vẫn không bật.
- Danh sách model Codex theo catalog 0.5.104 và đối chiếu với app: [MODELS](MODELS.md).

## Fork

- [PR #10](https://github.com/wecat-team/9router/pull/10) đã squash merge theo bảo vệ lịch sử tuyến tính. Commit phát hành: `1bb26a28395bf77bceb6196bca8f8494c1108676`. [Validation PR](https://github.com/wecat-team/9router/actions/runs/38022476245) và [validation master](https://github.com/wecat-team/9router/actions/runs/38022748879) đạt; receipt master đã tải kiểm tra.
- Bảo vệ `master`: bắt buộc PR, lịch sử tuyến tính, chặn force-push và xóa nhánh, áp dụng cả admin. Từ 23/11/2026 không dùng GitHub Actions/CI-CD: workflow validation đã tắt (20/11) và check bắt buộc `WeCat release gate` đã gỡ theo đồng ý của operator. Gate phát hành chạy trên máy operator.
- Theo dõi vận hành: [issue #2](https://github.com/wecat-team/9router/issues/2). Lỗi mới mở theo template *WeCat build / regression*.

### Phát hành 0.5.99

- Operator ngày 2026-10-10 đã cho phép chạy Actions validation; chỉ khi đạt mới merge, chạy gate trên commit master, canary và rollout primary rồi secondary. Giữ nguyên API key/cấu hình và chuẩn bị rollback; không deploy tự động từ PR/push.
- [Validation thủ công trên candidate ban đầu](https://github.com/wecat-team/9router/actions/runs/38022169631) đã đạt, nhưng check `workflow_dispatch` không mở khóa check bắt buộc của PR. Commit tài liệu tiếp theo không có skip instruction để validation chạy theo sự kiện PR; giữ nguyên workflow và bảo vệ master.
- API key cũ mặc định không bị giới hạn sau khi thêm hai cột `accessRestricted`/`accessAllow`. Rollback image 0.5.95 đọc được DB mở rộng, nhưng không thực thi ACL mới: không bật hạn chế key trong đợt nâng đầu tiên.
- Gate operator trên SHA master đạt: ops, contracts, mutation, 95 test critical, build amd64, API/browser smoke (0 lỗi JavaScript) và receipt đúng commit/image/lock. 132 test bổ sung đạt. Test synthetic chạy lại trên image phát hành: 0.5.95 → 0.5.99 → 0.5.95 giữ key, sáu provider giả và usage; SQLite/backup schema đạt.
- Token ảnh Codex được ghi vào Usage khi provider trả usage; giá USD cho model `*-image` có thể dùng giá text hoặc bằng 0 nếu chưa cấu hình giá riêng. Không coi đó là hóa đơn/quota thực tế.
- Payload ảnh, binary endpoint, danh sách model Codex và refresh Codex không đổi. Review dependency lock giữ version cũ cho dependency hiện hữu; thêm AWS/Smithy và `enquirer`. `npm audit` vẫn có 9 cảnh báo có sẵn (7 high, 2 moderate), không thêm so với baseline; đây không phải kết luận không còn rủi ro bảo mật.
- Canary primary đạt ngày 10/10. Secondary lượt 11/10 tự rollback khi canary không đạt (W-016); ngày 12/10 operator đăng nhập lại sáu OAuth Codex trên chính secondary (không chép credential từ host khác), đối chứng 0.5.95 chat 200, rồi rollout lại đạt canary/monitor. Không bypass canary.

## Production

Image 0.6.5 đang chạy do gate operator build (amd64) trên `master` `d7e0d31c` ([PR #44](https://github.com/wecat-team/9router/pull/44)): `wecat-9router:0.6.5-d7e0d31cb785`, ID `sha256:40f105870f09b5f98695cf3bb9ede19d02ed78260a3d44b772843aefb4cd7983`. Image 0.6.3 (`sha256:21af1fcb…`) giữ làm rollback trên cả hai host; schema DB 2→3 (chỉ thêm bảng `thinkingCache`). Hai host chạy kernel 5.15.0-217, docker-ce 29.10.2 sau đợt nâng gói + reboot 22/12.

| Vai trò | Phiên bản đang chạy | Kết quả 22/12/2026 | Dữ liệu/cấu hình | Rollback giữ trên host |
|---|---|---|---|---|
| primary | 0.6.5 (15:39 giờ VN 22/12) | Đổi nhanh `fast-swap.py`, không giữ traffic (operator duyệt); shadow đạt (~6,5 phút do migration); swap→auth 71 s; chat 200 (~7 s), `gpt-5.6-luna-image` 2 ref 200 (~26 s), `gpt-image-2` 200 (~22 s); monitor 180 s đạt, RestartCount=0; 33×502 ảnh đang chạy lúc đổi | API key 4→4, provider 6→6 (8→6 xảy ra trước đợt này); schema 2→3 | image 0.6.3 + compose/env cũ + SQLite backup boundary |
| secondary | 0.6.5 (15:28 giờ VN 22/12) | Gate `hold-if-idle` (lượt 1); shadow đạt; chat 200 (~1.7 s), `gpt-5.6-luna-image` 2 ref 200 (~20 s), `gpt-image-2.5-sunburst` 200 (~17 s); monitor 180 s đạt, RestartCount=0 | API key 3→3, provider 6→6; schema 2→3 | image 0.6.3 + SQLite backup boundary trong bộ rollout |

Ledger hiện tại: [`releases/0.6.5-d7e0d31c.json`](releases/0.6.5-d7e0d31c.json) (cả hai production đã nâng và kiểm chứng; bàn giao app: không cần). Lịch sử: [`releases/0.6.3-805d27ba.json`](releases/0.6.3-805d27ba.json), [`releases/0.6.2-fc196dbe.json`](releases/0.6.2-fc196dbe.json), [`releases/0.6.1-1f3a58c0.json`](releases/0.6.1-1f3a58c0.json), [`releases/0.5.131-c9c3939d.json`](releases/0.5.131-c9c3939d.json), [`releases/0.5.128-222705f7.json`](releases/0.5.128-222705f7.json), [`releases/0.5.123-b38c1e70.json`](releases/0.5.123-b38c1e70.json), [`releases/0.5.119-0f77e496.json`](releases/0.5.119-0f77e496.json), [`releases/0.5.116-07fd4760.json`](releases/0.5.116-07fd4760.json), [`releases/0.5.112-06c0b645.json`](releases/0.5.112-06c0b645.json), [`releases/0.5.112-42b7ee16.json`](releases/0.5.112-42b7ee16.json), [`releases/0.5.111-605a6b0e.json`](releases/0.5.111-605a6b0e.json), [`releases/0.5.109-1a2a1bd4.json`](releases/0.5.109-1a2a1bd4.json), [`releases/0.5.104-fd6da50f.json`](releases/0.5.104-fd6da50f.json), [`releases/0.5.99-1bb26a28.json`](releases/0.5.99-1bb26a28.json), [`releases/0.5.95-556b4a96.json`](releases/0.5.95-556b4a96.json), [`releases/0.5.95.json`](releases/0.5.95.json).

- app.wecat.vn chỉ gọi primary; secondary phục vụ các key khác. Cảnh báo lỗi API qua Telegram (`wecat/ops/alert.py`) chạy cron trên cả hai host.

Lưu ý vận hành:

- Image chỉ có trên host, không có trong registry. Vì vậy `docker compose pull` toàn stack trên secondary sẽ lỗi ở service router. Script deploy của ứng dụng chỉ pull `api web worker backup`, nên không bị ảnh hưởng.
- Health/auth 200 không chứng minh inference tốt: lượt 11/10 secondary healthy nhưng chat 503 vì credential. Luôn đối chứng chat trên bản đang chạy trước khi kết luận regression. Chỉ một container mount volume router production; shadow đã dọn.
- Từ 0.5.99, cả hai host rollout bằng cùng script handoff của operator; RUNBOOK mục *Lệnh theo vai trò* mô tả quy trình và các mốc log.

## Còn mở

1. **`docker-compose.yml` của upstream trỏ `decolua/9router:latest`.** Không dùng file này cho production WeCat. Giữ nguyên vì là file upstream.
2. **Rollout primary giờ cao điểm (W-017).** Đã kiểm thật 13/11: dù gate thả hàng đợi theo nhịp, **việc giữ traffic** vài phút giờ cao điểm vẫn làm hết bộ nhớ TCP (upload ảnh base64 nằm trong buffer). Primary chỉ dùng script chuẩn trong khung 04–07h giờ VN (ngoài khung này 2–4 nghìn request/giờ). Cần nâng gấp giờ cao điểm thì dùng đổi nhanh không giữ traffic (RUNBOOK), chấp nhận ~30 s lỗi.
3. **Squash merge làm mất tổ tiên upstream.** `prepare-upstream` tự áp diff khi `master` không chứa upstream đã chấp nhận, và chặn cây lệch upstream ngoài file fork ([README](README.md#theo-dõi-upstream)). Dựng lại lần 0.5.99 → 0.5.104: 0 conflict. Sẽ dùng thật ở lần nâng kế tiếp.
5. **W-018 đã đóng phía gateway.** Từ 0.5.119 ảnh tool có/không ảnh tham chiếu đều đi endpoint native khi n=1, size auto, PNG; app vẫn chưa bật lại nhóm `gpt-image-*` (chờ A/B trong bàn giao 0.5.119).
6. **W-019 (heap OOM primary 0.5.116): validated.** Primary chạy 0.5.119 từ 13/11 đến 23/11 qua các ngày cao điểm, RestartCount=0.
7. **Bản vá đường ảnh chờ upstream [#5782](https://github.com/decolua/9router/pull/5782).** Khi upstream merge, gỡ `open-sse/handlers/imageGenerationCore.js` và hai file test khỏi `FORK_OWNED_FILES`. Canary chưa kiểm `gpt-image-2.6-flare`, model ảnh app dùng nhiều nhất; sau rollout phải xem traffic thật.
4. **Script rollout không có trong repo.** `operator-rollout.py` chỉ nằm trong bộ rollout trên host (chứa đường dẫn và tên container của từng host); RUNBOOK mô tả cách dùng và các mốc log.

## Lịch sử

| Ngày | Sự kiện |
|---|---|
| 2026-09-23 | primary 0.5.81 → 0.5.86 (build từ source, giữ patch IP) |
| 2026-09-24 | secondary 0.5.81 → 0.5.86 (image official, qua script rollout) |
| 2026-10-01 | Cả hai → 0.5.95. Sự cố gặp phải ghi ở [INCIDENTS](INCIDENTS.md) W-001…W-012 |
| 2026-10-01 | Bootstrap fork: gate, receipt, runbook ([PR #1](https://github.com/wecat-team/9router/pull/1), [PR #3](https://github.com/wecat-team/9router/pull/3)) |
| 2026-10-04 | Trang fork `.github/README.md`, STATUS, công cụ theo dõi/nâng upstream ([PR #4](https://github.com/wecat-team/9router/pull/4)); sửa browser smoke chập chờn W-014 ([PR #5](https://github.com/wecat-team/9router/pull/5)) |
| 2026-10-04 | Cả hai host chuyển sang image fork `wecat-9router:0.5.95-556b4a96b8a4`, build và deploy thủ công từ máy operator. Xóa package ghcr publish thử, không dùng. Homepage repo đổi từ 9router.com sang trang fork. Tắt toàn bộ CI/CD (workflow `wecat-*`) |
| 2026-10-10 | Nâng upstream 0.5.99 ([PR #10](https://github.com/wecat-team/9router/pull/10)); Actions validation được operator cho phép, bật lại check bắt buộc. primary → 0.5.99 (`wecat-9router:0.5.99-1bb26a28395b`), canary/monitor đạt |
| 2026-10-11 | secondary: canary 0.5.99 không đạt, tự rollback về 0.5.95 (W-015, W-016). Chặn bởi OAuth Codex refresh-invalid/401; chờ operator đăng nhập lại |
| 2026-10-12 | secondary: operator đăng nhập lại sáu OAuth Codex; rollout 0.5.99 đạt canary/monitor. Cả hai production chạy 0.5.99 |
| 2026-10-16 | Nâng upstream 0.5.104 ([PR #12](https://github.com/wecat-team/9router/pull/12)). secondary → 0.5.104 đạt. primary: canary đạt nhưng monitor fail do TCP OOM của host khi thả hàng đợi giờ cao điểm (W-017), rollback 0.5.99 |
| 2026-10-16 | primary → 0.5.104 lúc 23:15 giờ VN (không có traffic), canary/monitor đạt. Cả hai production chạy 0.5.104 |
| 2026-10-23 | Nâng upstream 0.5.109 ([PR #16](https://github.com/wecat-team/9router/pull/16)). secondary → 0.5.109 lúc 22:10 giờ VN đạt canary/monitor; primary → 0.5.109 lúc 23:04 giờ VN (watcher chờ traffic <50/30 phút) đạt canary/monitor. Cả hai production chạy 0.5.109 |
| 2026-10-26 | Nâng upstream 0.5.111 ([PR #17](https://github.com/wecat-team/9router/pull/17)): upstream gỡ `gpt-5.6-*-image` khỏi catalog (vẫn passthrough), tool ảnh chuyển sang `gpt-6-sol`. secondary → 0.5.111 lúc 19:37 giờ VN đạt canary/monitor |
| 2026-10-27 | primary → 0.5.111 lúc 00:00 giờ VN (watcher, 2 request/30 phút) đạt canary/monitor. Cả hai production chạy 0.5.111 |
| 2026-10-29 | Nâng upstream 0.5.112 ([PR #20](https://github.com/wecat-team/9router/pull/20)): Codex chỉ thêm `gpt-6.1-terra`. secondary → 0.5.112 lúc 09:07 giờ VN đạt canary/monitor |
| 2026-10-30 | primary → 0.5.112 lúc 00:00 giờ VN (watcher, 0 request/30 phút) đạt canary/monitor. Cả hai production chạy 0.5.112; bàn giao app not-needed |
| 2026-11-06 | secondary → image fork `0.5.112-06c0b645f32b` (áp upstream #5477, W-018) lúc 09:35 giờ VN, canary ảnh tool `gpt-image-2.5-sunburst` 200. primary giữ `42b7ee16` chờ upstream merge |
| 2026-11-09 | Nâng upstream 0.5.116 ([PR #26](https://github.com/wecat-team/9router/pull/26)). secondary → 0.5.116 lúc 11:08 giờ VN đạt canary/monitor. Cảnh báo lỗi API qua Telegram ([PR #27](https://github.com/wecat-team/9router/pull/27)) |
| 2026-11-10 | primary → 0.5.116 lúc 03:16 giờ VN (watcher, 7 request/30 phút) đạt canary/monitor. Chiều 10/11 và 12/11 primary crash heap OOM 16 lần (W-019) |
| 2026-11-13 | Nâng upstream 0.5.119 ([PR #28](https://github.com/wecat-team/9router/pull/28), undici về 7.x). secondary → 0.5.119 lúc 08:53 đạt. primary: lượt 09:07 hết bộ nhớ TCP khi giữ traffic, tự rollback (gián đoạn ~09:12–09:30); lượt đổi nhanh 10:06 đạt. Bàn giao app 0.5.119 đã gửi (chuyển mặc định sang model rẻ nhất) |
| 2026-11-23 | Nâng upstream 0.5.123 ([PR #32](https://github.com/wecat-team/9router/pull/32)) kèm bản vá khoá tài khoản ảnh theo thời điểm reset. Gỡ check bắt buộc, không dùng GitHub Actions nữa. secondary → 0.5.123 lúc 11:35 đạt; primary đổi nhanh lúc 11:43 đạt (32 lỗi 502). Bàn giao app: không cần |
| 2026-12-06 | Nâng upstream 0.5.128 ([PR #34](https://github.com/wecat-team/9router/pull/34)): Codex failover tài khoản khi quá tải đầu luồng, catalog không đổi. secondary → 0.5.128 lúc 14:39 đạt; primary → 0.5.128 lúc 18:38 (chủ nhật, operator duyệt, 3 request/30 phút) đạt. Reboot cả hai host. Bàn giao app: không cần |
| 2026-12-13 | Nâng upstream 0.6.1 ([PR #38](https://github.com/wecat-team/9router/pull/38)): giới hạn/hạn dùng theo API key (không bật), thăm dò quota Codex chạy nền, bản sửa bảo mật dependency. Dọn đĩa primary. secondary → 0.6.1 lúc 16:04, primary → 0.6.1 lúc 16:15 (đổi nhanh) giờ VN, cả hai đạt canary/monitor |
