# Theo dõi chất lượng tăng trưởng Việt Nam

Dashboard 14 chỉ số: năng suất, hiệu quả đầu tư, tài chính, công nghiệp, doanh nghiệp, xã hội.

- `index.html`: dashboard (một file, số liệu nhúng sẵn trong khối `seed`).
- `data.json`: dữ liệu nguồn do skill `vn-growth-quality-indicators` tạo ra.

Cập nhật số liệu: chạy skill để có `data.json` mới, rồi chạy
`python scripts/inject_data.py data.json index.html index.html`
hoặc bấm "Nạp dữ liệu" trên trang để xem thử trước.
