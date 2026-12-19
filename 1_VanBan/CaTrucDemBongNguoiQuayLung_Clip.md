# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – CaTrucDemBongNguoiQuayLung

Claude dựng: chép khối dưới vào `cfg_CaTrucDemBongNguoiQuayLung.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Thấy ai đứng quay lưng trong bóng tối, đừng vỗ vai',
    doan=[('Nguyên tắc sống còn khi đi làm ca đêm một mình', 'tuyệt đối không được vỗ vai.'),
          ('Ô camera số bốn ở hành lang tầng hai khu B', 'quay lưng về phía camera, bất động.'),
          ('Bàn tay tôi chỉ còn cách vai áo xám một gang tay.', 'Đèn pin trên tay tôi tắt phụt.'),
          ('Cổ áo bảo hộ của người phía trước trống hoác.', 'Cổ áo bảo hộ của người phía trước trống hoác.')],
    cuoi='Bạn có vỗ vai người ấy không?',
    tom_tat='Bảo vệ trực kho lạnh một mình thấy trên camera một người mặc đồ bảo hộ đứng quay lưng; lên tới nơi, định vỗ vai thì đèn tắt.',
    tieu_de='Trực kho đêm thấy người đứng quay lưng, đừng vỗ vai #shorts')]
```
