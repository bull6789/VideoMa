# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – CongHauDamThangGoMa

Claude dựng: chép khối dưới vào `cfg_CongHauDamThangGoMa.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Trổ cổng hậu thẳng ra gò mả, nửa đêm cổng tự mở',
    doan=[('Người xưa cấm kỵ xây cổng hậu', 'mà là đường dẫn vong vào nhà.'),
          ('Dưới ánh trăng suông mờ đục', 'khóa cổng trước khi ngủ.'),
          ('Trên nền xi măng khô ráo xuất hiện từng dấu chân bùn đất ướt nhẹp.', 'hướng về bậc tam cấp trước hiên nhà.'),
          ('Dấu chân bùn đi lên bậc tam cấp', 'trước cửa buồng anh họ tôi.')],
    cuoi='Ai vừa bước vào buồng anh tôi?',
    tom_tat='Anh họ phá tường trổ cổng hậu thẳng ra gò mả; đêm giỗ, cổng khóa tự mở, dấu chân bùn đi thẳng vào buồng anh.',
    tieu_de='Trổ cổng hậu thẳng ra gò mả, nửa đêm cổng tự mở #shorts')]
```
