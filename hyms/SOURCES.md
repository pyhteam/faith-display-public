# Nguồn và giấy phép dữ liệu

| File | Nguồn | Giấy phép | Phải ghi công |
| --- | --- | --- | --- |
| `hyms/Cov Nkauj Qhuas Vajtswv - Hmoob Dawb.json` (289 bài) | [HmongHymn](https://github.com/djsimanton/HmongHymn), Mekong Christian Media ("Hmong SDA Hymns") | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | Original work published by Mekong Christian Media (MekongChristianMedia.com) |
| `hyms/Cov Ntseeg Yexus Phoo Nkauj 2012 - Hmoob Ntsuab.json` (436 bài) | *Cov Ntseeg Yexus Phoo Nkauj* (2012), [Hmong District](https://www.hmongdistrict.org/hymnal-apps) của C&MA | Bản quyền thuộc nhà xuất bản và tác giả từng bài. Chủ repo xác nhận đã được tác giả cho phép: phi thương mại, phải ghi nguồn | Ghi tên sách và Hmong District |
| `hyms/Cov Ntseeg Yexus Phau Nkauj 2012 - Hmoob Dawb.json` (415 bài) | *Cov Ntseeg Yexus Phau Nkauj* (2012), [Hmong District](https://www.hmongdistrict.org/hymnal-apps) của C&MA | Bản quyền thuộc nhà xuất bản và tác giả từng bài. Chủ repo xác nhận đã được tác giả cho phép: phi thương mại, phải ghi nguồn | Ghi tên sách và Hmong District |

Năm bộ thánh ca tiếng Việt có từ trước trong `hyms/`: chủ repo xác nhận đã xin phép; **cần bổ sung tên nguồn** của từng bộ.

Kinh Thánh nằm ở [Crawl-Bible-Data](https://github.com/pyhteam/Crawl-Bible-Data).

## Thay đổi so với bản gốc

- Hmoob Dawb: chuyển HTML sang JSON, tách câu và điệp khúc. Điệp khúc do script nhận diện (khổ không đánh số). Lời giữ nguyên chính tả bản gốc.
- Hmoob Ntsuab 2012: đã so lời với bản in không nốt nhạc của sách (ghalliance.org): 425/435 bài khớp từng chữ; số còn lại chỉ khác do cách trình bày của PDF. Bài 116, 124, 286 trước đây bị gộp vào cuối bài 115, 123, 285, nay đã tách ra. Bài 436 không có trong sách in. Sửa tựa bài 135.
- Điệp khúc: 149 bài, xác định bằng số âm tiết (`tools/mark_chorus.py`) và nhãn "Nqe tshooj" trong sách in; tách 13 bài bị dính khổ. Lời không đổi.
  - Cần người soát điệp khúc: 116, 124, 286, 20, 40, 44, 53, 65, 69, 71, 79, 81, 90, 92, 94, 99, 113, 115, 123, 131, 135, 144, 156, 212, 289, 395, 408, 426.
  - Sách in ghi chủ bản quyền riêng (có thể chưa đủ): 2, 6 (Kanok); 33, 58 (Oxford); 34, 401 (Manna Music); 35 (Curwen/G. Schirmer); 64, 123, 328, 361 (Hope); 92 (United Methodist); 158, 166, 287, 332 (Singspiration/Benson); 210 (Broadman); 240, 316 (Word); 400 (Christian Publications).

- Hmoob Dawb 2012: chuyển từ PDF có nốt nhạc bằng `tools/hymnal_pdf/`; các chỗ máy đọc sai được sửa theo ảnh trang sách (`layout_hmoob_dawb_2012.json`). Đã so với bản gõ tay trong app Trình Chiếu Cơ Đốc (MediaTinlanh) để tìm chỗ nghi sai, rồi sửa theo sách in; không chép lời từ app. **Chưa có người đọc được tiếng Hmong soát lại.** Đủ 435 bài trong sách, trừ 20 bài ghi chủ bản quyền riêng ở trên.

- Thánh Ca HTTL Việt Nam: lời của 33 bài trước đây trống (8, 29–31, 33–40, 161–180, 520), bài 315 và các câu, điệp khúc thiếu của 55 bài khác lấy từ app [Trình Chiếu Cơ Đốc](https://mediatinlanh.com) (MediaTinlanh); lỗi gõ thấy rõ trong phần này đã sửa. Chưa đối chiếu với sách in.
- Thánh Ca HTTL Việt Nam và Tôn Vinh Chúa Hằng Hữu: sửa khoảng 170 chỗ gõ sai tìm được khi so với app trên. Tách điệp khúc bị dính của bài 128.

## Phiên bản

Mỗi bộ có `version` trong file và trong `hyms/index.json`; app so hai số này để hiện nút Cập nhật.
Sửa lời xong, chạy `python3 tools/build_index.py` rồi commit: bộ nào đổi thì version tự tăng.

## Tạo lại

```bash
git clone --depth 1 https://github.com/djsimanton/HmongHymn /tmp/HmongHymn
python3 tools/build_hymns_hmoob_dawb.py /tmp/HmongHymn
python3 tools/build_index.py
```
