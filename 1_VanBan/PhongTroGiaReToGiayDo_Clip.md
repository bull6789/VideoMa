# GỢI Ý CLIP KHÁM PHÁ 30–45 GIÂY – PhongTroGiaReToGiayDo

Claude dựng: chép khối dưới vào `cfg_PhongTroGiaReToGiayDo.py` (biến CLIPS). Các cặp câu có sẵn nguyên văn trong lời đọc. Nếu công cụ báo độ dài sai thì bớt/thêm một đoạn.

```python
CLIPS = [dict(
    hook='Phòng trọ rẻ một nửa, kèm tờ giấy luật lạ sau cánh cửa',
    doan=[('Phòng trọ giá rẻ bất thường giữa trung tâm thành phố', 'dán sau cánh cửa.'),
          ('Hai: Sau mười hai giờ đêm', 'kéo rèm che kín mặt kính.'),
          ('Bên ngoài lan can sắt không có chỗ đứng.', 'như đang tìm hơi ấm bên trong.')],
    cuoi='Bàn tay ngoài ban công tầng bốn là của ai?',
    tom_tat='Phòng trọ rẻ một nửa kèm tờ giấy đỏ quy định lạ; một đêm quên kéo rèm, người thuê thấy bàn tay áp vào kính ban công tầng bốn.',
    tieu_de='Phòng trọ rẻ một nửa và tờ giấy đỏ sau cửa #shorts')]
```
