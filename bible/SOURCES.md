# Nguồn và giấy phép dữ liệu

| File | Nguồn | Giấy phép | Phải ghi công |
| --- | --- | --- | --- |
| `data/VCB.json` | [eBible.org: vieovcb](https://ebible.org/details.php?id=vieovcb), Biblica | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Xem trường `attribution` trong file |
| `data/KJV.json` | [eBible.org: eng-kjv2006](https://ebible.org/details.php?id=eng-kjv2006) | Public Domain | Không bắt buộc |
| `data/WEB.json` | [eBible.org: engwebp](https://ebible.org/details.php?id=engwebp) | Public Domain | Không bắt buộc |
| `data/BSB.json` | [eBible.org: engbsb](https://ebible.org/details.php?id=engbsb) | Public Domain | Không bắt buộc |

Các bản khác trong `data/` lấy từ Bible.com trước đây, chưa ghi nhận giấy phép.

## Thay đổi so với bản gốc

Bỏ chú thích, tham chiếu chéo và tiêu đề đoạn; chuyển USFM sang JSON. Một số câu không có trong VCB/WEB/BSB
(ví dụ Công vụ 8:37) là do bản dịch gốc, không phải cào thiếu.

## Phiên bản

Mỗi bản có `version` trong `data/index.json` (và trong file nếu lớn hơn 1); app so số này để hiện nút Cập nhật.
Sửa dữ liệu xong, chạy `python3 tools/build_index.py` rồi commit: bản nào đổi thì version tự tăng.

## Tạo lại

```bash
python3 tools/build_bibles.py
python3 tools/build_index.py
```
