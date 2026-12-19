# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – TiengGoiTenNgoaiBoTre

Claude dựng: chép khối dưới vào `cfg_TiengGoiTenNgoaiBoTre.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Nửa đêm nghe gọi tên ngoài bờ tre, tuyệt đối không được thưa',
    doan=[('Ở quê tôi có một quy luật', "cũng tuyệt đối không được 'ơi'."),
          ('Minh ơi... ra ngoài này mẹ bảo', 'cái này chút con ơi...'),
          ('Ánh sáng lờ mờ từ ô thoáng hắt vào', 'là giọng của ai?')],
    cuoi='Thứ gì đang gọi bằng giọng mẹ?',
    tom_tat='Đêm mất điện, chàng trai nghe giọng mẹ gọi ngoài bờ tre, nhưng mẹ đang ngủ ngay trong buồng.',
    tieu_de='Giọng mẹ gọi ngoài bờ tre, nhưng mẹ đang ngủ trong buồng #shorts')]
```
