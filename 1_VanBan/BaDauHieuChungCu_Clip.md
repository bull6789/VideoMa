# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – BaDauHieuChungCu

Claude dựng: chép khối dưới vào `cfg_BaDauHieuChungCu.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='3 dấu hiệu căn hộ thuê từng có người khuất mặt ở lại',
    doan=[('3 dấu hiệu chứng tỏ căn chung cư', 'ngay lúc bạn đang tắm.'),
          ('Rồi nước bỗng lạnh buốt.', 'như có ai vừa mở một đường nước khác ở đâu đó.'),
          ('Ngay lúc ấy, tôi thấy vệt trượt.', 'Dấu hiệu thứ hai.')],
    cuoi='Còn dấu hiệu thứ ba là gì?',
    tom_tat='Người thuê căn studio giá mềm, đang tắm thì nước lạnh buốt và trên kính hiện vệt tay quệt từ phía bên ngoài, đúng dấu hiệu thứ hai.',
    tieu_de='3 dấu hiệu căn hộ thuê từng có người ở lại #shorts')]
```
