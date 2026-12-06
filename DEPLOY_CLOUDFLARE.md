# Hướng dẫn đưa Xưởng Video Ngắn Tự Động lên Cloudflare (Hướng 2 — 100% Miễn phí)

Hệ thống chạy hoàn toàn trên mây (không cần bật laptop):
- **Cloudflare Workers + Static Assets** (`cloudflare-app/`): Chạy giao diện Web App xem, tải video, copy tiêu đề/mô tả YouTube và bấm nút Render.
- **Cloudflare R2** (`xuong-vd-auto`): Kho lưu trữ file `.mp4`, thumbnail và `.srt` (miễn phí 10 GB/tháng, miễn phí băng thông tải).
- **GitHub Actions** (`.github/workflows/render-video.yml`): Máy chủ Linux miễn phí chạy Python + FFmpeg + Edge-TTS để dựng video `1080×1920` rồi tự đẩy sang R2 (miễn phí 2.000 phút/tháng).

---

## 1. Danh sách đầu tệp & thư mục cần upload lên GitHub

Tạo 1 repository mới trên GitHub (ví dụ tên `xuong-vd-auto`, để **Private** hay **Public** đều được), rồi upload đúng các đầu mục sau:

```text
xuong-vd-auto/
├── .github/
│   └── workflows/
│       └── render-video.yml        # Quy trình tự động render video & đẩy lên R2
├── .gitignore                      # Chặn file rác/bí mật
├── BRAIN.md                        # Bộ não quy chuẩn xưởng
├── DEPLOY_CLOUDFLARE.md            # File hướng dẫn này
├── assets/
│   ├── fonts/                      # 5 file font BeVietnamPro-*.ttf
│   └── logo/
│       └── channel_logo.png        # Logo nền trong suốt gắn góc video
├── cloudflare-app/                 # Toàn bộ Web App & Worker trên Cloudflare
│   ├── package.json
│   ├── tsconfig.json
│   ├── wrangler.jsonc
│   ├── src/
│   │   └── index.ts
│   └── public/
│       ├── index.html
│       ├── styles.css
│       ├── app.js
│       ├── logo.png
│       └── sample_ep01.json
├── engine/
│   ├── requirements.txt            # Thư viện Python cho GitHub Actions
│   ├── generate_bgm.py             # Tự tạo nhạc nền CC0 không bản quyền
│   ├── render_episode.py           # Bộ máy dựng video 1080x1920 đa nền tảng
│   └── upload_to_r2.py             # Đẩy MP4 + cập nhật catalog.json lên R2
└── episodes/
    ├── index.md
    └── ep01_pain_of_paying/
        ├── episode.json            # Kịch bản cấu trúc để cloud tự render
        ├── script.md
        └── assets/
            ├── scene1_hook.jpg
            ├── scene2_brain.svg
            ├── scene3_tickets.jpg
            └── scene4_rule.svg
```

> **KHÔNG upload** các thư mục tạm nặng trên máy cá nhân: `engine/.venv/`, `cloudflare-app/node_modules/`, `assets/bgm/*.wav`, `episodes/*/audio_segments/`, `episodes/*/qa_frames/`, `episodes/*/voiceover.wav`. (File `.gitignore` đã tự loại bỏ sẵn nếu bạn push bằng Git.)

---

## 2. Tạo kho R2 trên Cloudflare (2 phút)

1. Vào **Cloudflare Dashboard** → mục **R2 Object Storage** → bấm **Create bucket**.
2. Đặt tên bucket chính xác là: `xuong-vd-auto` → bấm **Create bucket**.
3. Trong trang R2, bấm **Manage R2 API Tokens** → **Create API Token**:
   - Quyền: **Object Read & Write** → chọn áp dụng cho bucket `xuong-vd-auto`.
   - Lưu lại 3 giá trị hiện ra: `Account ID`, `Access Key ID`, `Secret Access Key`.

---

## 3. Cài Secrets cho GitHub Actions (để GitHub đẩy video sang R2)

1. Mở repo GitHub của bạn → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
2. Thêm lần lượt 4 secret sau:
   - `R2_ACCOUNT_ID` = Account ID Cloudflare của bạn
   - `R2_ACCESS_KEY_ID` = Access Key ID của R2 token
   - `R2_SECRET_ACCESS_KEY` = Secret Access Key của R2 token
   - `R2_BUCKET_NAME` = `xuong-vd-auto`
3. **Chạy thử Tập 1 trên mây ngay:** Vào tab **Actions** trên GitHub → chọn workflow **Render Short Video & Upload to Cloudflare R2** → bấm **Run workflow** (`episode_id` để mặc định `ep01_pain_of_paying`). Chờ ~1–2 phút xanh tick là video `.mp4` đã nằm gọn trong Cloudflare R2!

---

## 4. Deploy Web App lên Cloudflare Workers (3 phút)

1. Vào **Cloudflare Dashboard** → **Compute (Workers)** → **Workers & Pages** → bấm **Create** → **Import a repository** (kết nối GitHub chọn repo `xuong-vd-auto`).
2. Ở phần cấu hình Build:
   - **Root directory (Thư mục gốc):** `cloudflare-app`
   - **Build command:** *(để trống)*
   - **Deploy command:** `npx wrangler deploy`
3. Bấm **Save and Deploy** — Cloudflare tự đọc `cloudflare-app/wrangler.jsonc`, tự gắn R2 bucket `xuong-vd-auto` và phát hành Web App tại `https://xuong-vd-auto.<ten-ban>.workers.dev`.

---

## 5. (Tùy chọn) Bật nút "Render trên Cloud" ngay trong Web App

Để bấm nút **+ Render trên Cloud** trực tiếp từ trang web Cloudflare mà không cần mở GitHub:
1. Tạo 1 GitHub Fine-grained Personal Access Token (tại `GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens`):
   - Chọn riêng repo `xuong-vd-auto`.
   - Cấp quyền **Actions: Read and write**.
2. Vào Worker `xuong-vd-auto` trên Cloudflare Dashboard → **Settings** → **Variables and Secrets**:
   - **Variable (Plaintext):** `GITHUB_REPO` = `ten-github-cua-ban/xuong-vd-auto`
   - **Secret (Encrypted):** `GITHUB_TOKEN` = token vừa tạo
   - **Secret (Encrypted — khuyến nghị):** `ADMIN_PIN` = mã PIN riêng của bạn (ví dụ `246810`) để người lạ không bấm render bừa.
3. Mở lại đường link Web App của bạn — cả 2 đèn **R2 Storage** và **GitHub Cloud** sẽ chuyển xanh lá, sẵn sàng vận hành 100% trên mây!
