# Báo cáo đợt 2 — Bổ sung & đồng bộ toàn diện (2026-12-17)

Từ 866 thẻ (đợt chuẩn hóa 1) lên **1.010 thẻ / 44 cột**.

## Bổ sung 144 mẫu thiếu
Đối chiếu danh sách mẫu chuẩn từng cấp (Minna, Try!, So-matome, Shinkanzen), khử trùng với bộ hiện có:
- N5 +28 (37 → 65), N4 +27 (97 → 124), N3 +11 (260 → 271), N2 +12 (343 → 355), N1 +66 (129 → 195).
- N3/N2 gần như đủ mẫu lõi từ trước; phần thiếu chủ yếu là liên từ đọc hiểu N3 và vài mẫu văn viết N2.
- Thẻ mới đủ nội dung như thẻ cũ: nghĩa, kết hợp, phân tích cách nhớ, từ đi kèm, bối cảnh, tính ý chí, sắc thái, lưu ý, phân biệt, mẫu tương đương, dấu hiệu đề thi, 3 ví dụ + dịch, audio text. Nguồn ghi "Bổ sung chuẩn JLPT", id từ 27001.

## Gọn cột
- Bỏ `cấp_độ_kết_hợp` và `độ_khó_kết_hợp` (nói trùng thông tin với `điểm_kết_hợp`): 46 → 44 cột.
- Giữ `front_img`/`back_img` và các cột audio URL (cột hệ thống của Vocaburn).

## Đồng bộ mặt thẻ & phân loại
- Tạo lại mặt trước đồng nhất cho cả 1.010 thẻ (hộp kết hợp + hộp mẫu, nhãn nghĩa nhỏ cho mẫu trùng tên/tách nghĩa); hết 47 mặt cũ khác chuẩn.
- Nhóm "Cấu trúc & Diễn đạt khác": 131 → 18 thẻ (114 thẻ phân loại lại theo nghĩa/bối cảnh).
- `mẫu_tương_đương`: 15 → 741/1.010 thẻ (chỉ ghi tương đương rõ ràng, kèm khác biệt ngắn).
- Furigana: bổ sung ruby cho 842 ví dụ chưa có; hiện ~99,6% ví dụ có furigana.
- Điền `lưu_ý_cách_dùng` cho 61 thẻ trống (rút từ insight chuyên sâu của chính thẻ).
- Xếp lại 24 unit theo cấp → nhóm chủ đề → họ, order 1–1.010 liên tục.

## Kiểm tra
- Front duy nhất 1.010/1.010, id duy nhất, order liên tục.
- Không cột lõi nào trống; Data/Data_Formula khớp 100% (0 diff), công thức back/chú_ý theo cột mới.

## Còn lại
- Audio URL vẫn 150/1.010 (chưa sinh mp3 cho thẻ còn lại).
- Chưa có cột đục lỗ (cloze) cho Practice.
- Nhóm "Cấu trúc & Diễn đạt khác" còn 18 thẻ thật sự khó xếp; họ "Mẫu ngữ pháp độc lập" 527 thẻ (nhiều mẫu không thuộc họ chung rõ ràng).

## Show More 2 tầng + cập nhật VPS (2026-12-17)
- Mặt sau áp logic Show More như deck từ vựng 41: hiện ngay nghĩa + bối cảnh + chip chú ý + cách kết hợp + ví dụ 1; bấm Show More mở phân tích cách nhớ, từ đi kèm, ví dụ 2–3, lưu ý, phân biệt, mẫu tương đương, dấu hiệu đề thi, insight chuyên sâu (tag `g_insight` mới).
- Đã cập nhật trực tiếp deck ngữ pháp (id 3) trên VPS Vocaburn: 901 → 1.010 thẻ, giữ id/tiến độ 866 thẻ cũ, thêm 144 thẻ mới, xóa 35 thẻ trùng đã gộp; backup DB trước khi ghi.

## Đợt sửa 745 điểm nội dung (2026-12-17)
Rà đọc từng thẻ 1.010 thẻ: 745 finding (88 cao, 374 trung bình, 283 thấp) trên 582 thẻ. Đã sửa toàn bộ bằng 1.143 mục sửa cột, gộp 7 thẻ trùng thật (〜によって, 〜にきまっている/に決まっている, 〜すぎる, 〜ついでに/序でに, たとえ〜ても/例え…ても, 〜ではないか, 〜ことになっている) → **1.003 thẻ** (N5 65, N4 124, N3 266, N2 353, N1 195).
- Xóa sạch 32 thẻ `lưu_ý` chứa raw dict/HTML hỏng (và audio text liên quan).
- Sửa `kết_hợp_ngắn` 189 thẻ (gồm họ lỗi Aだ/Nだ), `lưu_ý` 136, `mẫu_tương_đương` 95 (sai/ngược nghĩa đã sửa hoặc để trống; còn 701 thẻ có tương đương), nhãn sắc thái/văn phong/trang trọng/ý chí/mức độ, ví dụ/dịch 96+107 mục, nghĩa 63.
- Đồng bộ lại mặt trước 248 thẻ, hộp kết hợp 189 thẻ, furigana cho ví dụ mới.
- Kiểm tra: front/id duy nhất 1.003/1.003, order liên tục, không cột lõi trống, Data/Data_Formula 0 diff, raw dict còn 0.
- Đã cập nhật deck ngữ pháp id 3 trên VPS (backup DB trước khi ghi, site HTTP 200).
- Còn lại: audio URL 150/1.003, insight 251 thẻ, chưa có cloze, ⭐⭐⭐ vẫn 628/1.003 (62%) — nhãn mức độ đã sửa các trường hợp ngược rõ ràng nhưng chưa hiệu chỉnh toàn thang.
