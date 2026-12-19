# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – ThangMayDungTangToiOm

Claude dựng: chép khối dưới vào `cfg_ThangMayDungTangToiOm.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Thang máy tự dừng ở tầng tối om, không ai bấm',
    doan=[('Nếu nửa đêm đi thang máy chung cư', 'và cũng đừng bấm đóng cửa ngay.'),
          ('Số chín hiện lên trên bảng.', 'Không ai ở bên ngoài bấm gọi thang.'),
          ('Trước mắt tôi là một khoảng hành lang tối đen như mực.', 'Toàn bộ đèn cảm ứng ngoài sảnh tầng chín đều tắt ngấm.'),
          ('Từ cuối hành lang tối om của tầng chín', 'tiếng dép lê lẹt xẹt bắt đầu vang lên.'),
          ('Một bóng người lờ mờ hiện ra trong khoảng tối', 'giữa hành lang và cabin thang máy.')],
    cuoi='Bạn có bấm đóng cửa không?',
    tom_tat='Hai giờ sáng, thang máy tự dừng ở tầng chín tối om, cửa mở mãi không đóng và một bóng người đứng chờ ở ngưỡng cửa.',
    tieu_de='Thang máy tự dừng ở tầng không ai ở #shorts')]
```
