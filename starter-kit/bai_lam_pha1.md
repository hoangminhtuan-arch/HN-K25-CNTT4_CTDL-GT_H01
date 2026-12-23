# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:Hoàng Minh Tuấn**
- **Lớp:CNTT4**
- **Link repository:https://github.com/hoangminhtuan-arch/HN-K25-CNTT4_CTDL-GT_H01.git**
- **Hệ điều hành (Windows/macOS): Windown 11**
- **Phiên bản Python (gõ `python --version`):3.14.5**

## 4.1. Phân tích độ phức tạp


| Hàm         | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                                                     |
| ------------ | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| tim_don_giat | O(n)                                    | bắt buộc phải duyệt qua từng phần tử để tìm ra mã đơn giặt yêu cầu, xấu nhất sẽ không tìm thấy và trả về None |
| loc_trung    | O(n)                                    | duyệt qua từng phần tử để tìm ra kết quả yêu cầu                                                                            |
| goi_het      | 0(n)                                    |                                                                                                                                        |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X]  enqueue
- [X]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X]  size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X]  huy_nhan
- [X]  hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X]  hoan_tac đẩy thao tác vào _lam_lai
- [X]  lam_lai
- [X]  dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
def tong_kg(ds_kg):
    """Tổng số kg đồ trong list ds_kg, tính bằng đệ quy.
    Ví dụ: tong_kg([5, 3, 8]) trả 16; tong_kg([]) trả 0."""
    # HOAN_THIEN
    # pass
    if not ds_kg:
        return 0
    return ds_kg[0] + tong_kg(ds_kg[1:])


def la_doi_xung(ma):
    """Mã giảm giá đối xứng: đọc xuôi và đọc ngược giống nhau thì trả True, ngược lại trả False.
    Ví dụ: la_doi_xung("CPC") trả True; la_doi_xung("CP") trả False."""
    # SUA_LOI
    if len(ma) <= 1:
        return True
    if ma[0] != ma[-1]:
        return False
    return la_doi_xung(ma[1:-1])

```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

với trường hợp nếu là 0 thì vẫn thỏa mãn điều kiện
