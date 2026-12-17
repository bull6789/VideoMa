# VideoMa — kho trung chuyển kênh TẠP HÓA ÂM PHỦ

Chỉ dành cho kênh truyện ma Tạp Hóa Âm Phủ. Không bao giờ dùng cho kênh Hồ Sơ Lịch Sử.

| Thư mục / nhánh | Ai ghi | Nội dung |
|---|---|---|
| `1_VanBan/<TenTruyen>.txt` | Claude | Truyện đã được Thưởng duyệt. Muse tải về để làm giọng đọc. |
| `1_VanBan/<TenGoc>_AnhNen.md` | Claude | Danh sách ảnh nền riêng cần tạo kèm prompt. `<TenGoc>` = tên truyện bỏ đuôi `_Tap1`/`_Phan2` (các tập dùng chung). Không có file này = truyện dùng nền có sẵn, không cần tạo ảnh. |
| `3_AnhNen/<TenGoc>/w_<ten>.jpg` | Muse | Ảnh nền riêng, đặt đúng tên như trong file _AnhNen.md. Thiếu ảnh thì Claude chưa dựng. |
| `2_GiongDoc/<TenTruyen>_Full.mp3` | Muse | Giọng đọc. Tên file phải đúng `<TenTruyen>_Full.mp3`, trùng tên văn bản. |
| `4_DaDung/<TenTruyen>.txt` | Claude | Dấu "đã dựng xong" + 3 link video. |
| nhánh `<TenTruyen>` | Claude | 3 video: `<TenTruyen>.mp4` (ngang, YouTube/Facebook), `<TenTruyen>_TikTok_Doc.mp4` (dọc trọn bộ, TikTok), `<TenTruyen>_Shorts.mp4` (Shorts/Reels/TikTok). |

Claude tự kiểm tra kho 4 tiếng một lần, cả ngày lẫn đêm (khoảng 3:44, 7:44, 11:44, 15:44, 19:44, 23:44 giờ Việt Nam). Thấy giọng đọc mới thì dựng video và đưa lên nhánh mới.
Muse đăng xong thì tự xóa nhánh video của truyện đó.

Link tải video: `https://github.com/bull6789/VideoMa/raw/<TenTruyen>/<TenFile>.mp4`
