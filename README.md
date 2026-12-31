# CS2 Chat Translate

Dịch tin nhắn chat CS2 bằng Rust: đọc console.log qua -condebug, hiện bản dịch trên khung overlay riêng, F9 dịch ngay khi nhập, Ctrl+Shift+T gõ nhanh tiếng Việt sang Anh/Trung.

App Rust nhẹ cho Windows, overlay cửa sổ nổi trong suốt xuyên chuột, không chèn thư viện vào tiến trình CS2. Chạy CS2 ở Fullscreen Windowed để overlay hiện trên game.

## Cách dùng

1. Lấy API key Gemini miễn phí ở Google AI Studio, tạo `key.txt` cạnh exe và dán key vào. Không chia sẻ key.
2. Để `config.txt` cạnh exe, sửa các mục cần thiết.
3. Chạy exe. App ghi `cs2-live-translate.log` cạnh exe để debug, log không chứa API key.

## Trạng thái

- Đọc chat `[ALL]/[CT]/[T]` từ `console.log`, lọc radio nhân vật, dịch sang tiếng Việt.
- Khung chat riêng kiểu CS2-Echo, Ctrl+Shift+O kéo vị trí.
- F9 dịch ngay trong ô chat CS2, F10 đổi Anh/Trung, Ctrl+Shift+T gõ nhanh.
- Ý tưởng khung chat cảm hứng từ CS2-Echo. Chưa test trên máy Windows/CS2/API key thật.

## Build

```powershell
cargo build --release
```

Repo này mặc định bật feature `chat`. Bật cả hai phần bằng `cargo build --release --features voice,chat`.

## Giấy phép

MIT. Gemini là dịch vụ của Google, người dùng tự cấp API key và tuân thủ điều khoản của Google.
