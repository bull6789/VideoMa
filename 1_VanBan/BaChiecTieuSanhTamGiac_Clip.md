# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – BaChiecTieuSanhTamGiac

Claude dựng: chép khối dưới vào `cfg_BaChiecTieuSanhTamGiac.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Đào móng thấy 3 chiếc tiểu sành xếp hình tam giác',
    doan=[('Mảnh đất rẻ bằng một nửa giá làng', 'cố tình lấp đi xây nhà.'),
          ('Dưới hố móng là ba chiếc tiểu sành cổ phủ đầy rêu đen.', 'ngay ngắn đến mức không thể là ngẫu nhiên.'),
          ('Lớp gạch men mới lát ở góc phòng phía Tây', 'thành một đường hình tam giác sắc lẹm.'),
          ('Tôi đang ngủ thì nghe từ phía nhà chú vọng sang', 'cốc, cốc, cốc.')],
    cuoi='Ai đang gõ dưới nền nhà?',
    tom_tat='Chủ nhà mới lấp ba chiếc tiểu sành dưới móng để xây cho nhanh; đêm nhập trạch, gạch nứt hình tam giác và dưới nền vang tiếng gõ.',
    tieu_de='Lấp 3 chiếc tiểu sành dưới móng để xây nhà #shorts')]
```
