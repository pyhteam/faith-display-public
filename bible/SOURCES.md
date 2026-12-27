# Nguồn và giấy phép dữ liệu

| File | Nguồn | Giấy phép | Phải ghi công |
| --- | --- | --- | --- |
| `data/VCB.json` | [eBible.org: vieovcb](https://ebible.org/details.php?id=vieovcb), Biblica | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Xem trường `attribution` trong file |
| `data/KJV.json` | [eBible.org: eng-kjv2006](https://ebible.org/details.php?id=eng-kjv2006) | Public Domain | Không bắt buộc |
| `data/WEB.json` | [eBible.org: engwebp](https://ebible.org/details.php?id=engwebp) | Public Domain | Không bắt buộc |
| `data/BSB.json` | [eBible.org: engbsb](https://ebible.org/details.php?id=engbsb) | Public Domain | Không bắt buộc |
| `data/CUVS.json` | [eBible.org: cmn-cu89s](https://ebible.org/details.php?id=cmn-cu89s) | Public Domain | Không bắt buộc |
| `data/CUVT.json` | [eBible.org: cmn-cu89t](https://ebible.org/details.php?id=cmn-cu89t) | Public Domain | Không bắt buộc |
| `data/KRV.json` | [getBible.net: korean](https://api.getbible.net/v2/korean.json), từ Wikisource | Public Domain | Không bắt buộc |
| `data/THKJV.json` | [eBible.org: thaKJV](https://ebible.org/details.php?id=thaKJV), Philip Pope | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | Xem `attribution`; không bán, không sửa lời |
| `data/AYT.json` | [eBible.org: indayt](https://ebible.org/details.php?id=indayt), YLSA | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | Xem `attribution`; không dùng thương mại |
| `data/RV1909.json` | [eBible.org: spaRV1909](https://ebible.org/details.php?id=spaRV1909) | Public Domain | Không bắt buộc |
| `data/LSG1910.json` | [eBible.org: fraLSG](https://ebible.org/details.php?id=fraLSG) | Public Domain | Không bắt buộc |
| `data/LUT1912.json` | [eBible.org: deu1912](https://ebible.org/details.php?id=deu1912) | Public Domain | Không bắt buộc |

Các bản khác trong `data/` lấy từ Bible.com trước đây, chưa ghi nhận giấy phép.

## Thay đổi so với bản gốc

Bỏ chú thích, tham chiếu chéo và tiêu đề đoạn; chuyển USFM sang JSON. Bản tiếng Hoa bỏ khoảng trắng thừa giữa các chữ. Bản tiếng Thái bỏ ký tự ngắt dòng ẩn (U+200B), lời giữ nguyên. Một số câu không có trong VCB/WEB/BSB
(ví dụ Công vụ 8:37) là do bản dịch gốc, không phải cào thiếu.

## Phiên bản

Mỗi bản có `version` trong `data/index.json` (và trong file nếu lớn hơn 1); app so số này để hiện nút Cập nhật.
Sửa dữ liệu xong, chạy `python3 tools/build_index.py` rồi commit: bản nào đổi thì version tự tăng.

## Tạo lại

```bash
python3 tools/build_bibles.py
python3 tools/build_index.py
```
