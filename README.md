# Pinpoint Quick Audit

Script Python đăng nhập vào cổng **HCP** (Moodle nội bộ), lấy vé SSO để đổi lấy Access Token của **Pinpoint (zerorisk.io)**, sau đó gọi API `quick audit` cho một danh sách thiết bị và gửi báo cáo tổng hợp lên Discord.

Không cần trình duyệt/Playwright: toàn bộ luồng đăng nhập được mô phỏng bằng `requests`.

## Luồng đăng nhập

1. `GET {HCP_URL}/accor/login/index.php` → lấy `logintoken` (CSRF).
2. `POST` username/password + `logintoken` → session HCP (thành công khi redirect tới `home.php`).
3. `GET {HCP_URL}/accor/hcp/ntt/nttcreatetest.php` (không follow redirect) → đọc header `Location` dạng `/auth/login-url/{uuid}` để lấy vé một-lần.
4. `GET {PINPOINT_BASE_URL}/api/v2/users/sign_in?token={uuid}` → nhận Access Token (`result.token`, fallback header `X-Auth-Token`).

## Luồng audit

1. Với mỗi device ID trong `DEVICE_IDS`: chờ ngẫu nhiên 10–100 giây (giãn request), rồi gọi:
   ```
   POST {PINPOINT_BASE_URL}/api/v1/pinpoint/quickaudit
   {"quickAudit": {"device": "<id>", "isSecure": true}}
   ```
   với header `x-auth-token`.
2. Đếm thành công/thất bại, lưu các device lỗi.
3. Gửi báo cáo tổng hợp lên Discord (số lượng, thời gian chạy, link tới từng device lỗi).
4. Khi bắt đầu, script chờ ngẫu nhiên 300–1500 giây (5–25 phút) để tránh trùng giờ chạy.

## Cấu trúc thư mục

```
.
├── main.py           # Toàn bộ logic (login + quick audit + Discord)
├── .env.example      # Mẫu cấu hình
└── requirements.txt
```

## Yêu cầu

- Python 3.9+
- Tài khoản HCP có quyền truy cập module NTT (`nttcreatetest.php`)
- Gói: `requests`, `python-dotenv`

```bash
pip install -r requirements.txt
```

## Cấu hình

```bash
cp .env.example .env
```

| Biến | Ý nghĩa |
|---|---|
| `DEVICE_IDS` | Danh sách device ID, phân cách bằng dấu phẩy |
| `HCP_USERNAME` / `HCP_PASSWORD` | Tài khoản HCP |
| `HCP_URL` | Base URL HCP (mặc định `https://hcp.vigitrust.com`) |
| `PINPOINT_BASE_URL` | Base URL Pinpoint (mặc định `https://pinpoint.zerorisk.io`) |
| `DEVICE_URL_TEMPLATE` | (tuỳ chọn) Mẫu URL tới device, mặc định `{PINPOINT_BASE_URL}/devices/{id}` |
| `DISCORD_WEBHOOK` | Webhook Discord nhận báo cáo (bỏ trống = tắt) |

> ⚠️ Repo không chứa `.env` thật. Không commit file `.env`.

## Chạy

```bash
python3 main.py
```

Phù hợp chạy định kỳ bằng cron (mỗi ngày/tuần). Vì có random delay đầu vào 5–25 phút, nên đặt lịch trước khoảng trống.

```cron
# 08:00 mỗi ngày
0 8 * * * cd /opt/pinpoint-quick-audit && /usr/bin/python3 main.py >> cron.log 2>&1
```

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| `Đăng nhập HCP thất bại` | Kiểm tra tài khoản/mật khẩu, hoặc HCP đổi cấu trúc trang login. |
| `Không lấy được vé SSO` | Tài khoản không có quyền vào module NTT, hoặc HCP đổi URL redirect. |
| `Không lấy được Access Token` | Vé SSO hết hạn/đã dùng — chạy lại; kiểm tra `PINPOINT_BASE_URL`. |
| `Lỗi API Device ...` | Device ID sai, token hết hạn giữa chừng, hoặc API Pinpoint đổi endpoint. |
| Script im lâu | Đang trong thời gian chờ random (300–1500s đầu, 10–100s/device) — bình thường. |
