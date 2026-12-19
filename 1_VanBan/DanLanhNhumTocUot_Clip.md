# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – DanLanhNhumTocUot

Claude dựng: chép khối dưới vào `cfg_DanLanhNhumTocUot.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Tháo dàn lạnh ra không thấy chuột, mà thấy búi tóc ướt',
    doan=[('Tôi từng nghĩ tiếng lạch cạch', 'một nhúm tóc dài ướt sũng.'),
          ('Điều hòa đang tắt, đèn báo trên dàn lạnh tối đen', 'không giống tiếng vật cứng va vào quạt chút nào.'),
          ('Búi tóc không đứt, cũng không tuột khỏi trục.', 'nằm khuất bên trong vách.')],
    cuoi='Thứ gì đang nằm sau bức vách?',
    tom_tat='Thợ điện lạnh đi sửa điều hòa đêm mưa, tháo mặt nạ thấy búi tóc ướt quấn trục quạt, kéo thì như có ai giữ phía sau vách.',
    tieu_de='Thợ điện lạnh tháo điều hòa thấy búi tóc ướt #shorts')]
```
