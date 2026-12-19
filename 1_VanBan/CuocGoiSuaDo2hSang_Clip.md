# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – CuocGoiSuaDo2hSang

Claude dựng: chép khối dưới vào `cfg_CuocGoiSuaDo2hSang.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Có nhà gọi thợ lúc 2 giờ sáng không phải để sửa máy',
    doan=[('Làm thợ đi sửa đồ đêm mới hiểu', 'mà để tìm người thế mạng.'),
          ('Chiếc tủ đông không cắm điện', 'như một cái máy đang chạy hết công suất.'),
          ('Tiếng gõ phát ra từ bên trong tủ', 'đồng hồ điện thoại trong tay tôi nhích lên một phút.')],
    cuoi='Cái tủ đang đếm ngược tới khi nào?',
    tom_tat='Thợ điện lạnh nhận kèo 2 giờ sáng tiền công gấp ba, bị nhốt dưới hầm với chiếc tủ đông không cắm điện vẫn chạy và gõ đếm nhịp.',
    tieu_de='Kèo sửa tủ đông lúc 2 giờ sáng, tiền công gấp ba #shorts')]
```
