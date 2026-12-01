# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

## 2. Bảng chạy tay lần tra DH0903

Lượt	Đơn đang xét	i sau lượt	checked sau lượt
1	    DH0901	            1	        1
2	    DH0902 — Đã hủy	    1	        1
3   	DH0902 — Đã hủy	    1	        1

Vì sao vòng lặp không dừng:
vì từ lượt 2 i không tăng vì continue bỏ qua phần còn lại của vòng lặp . điều kiện 1 < 2 luôn đúng nên chương trình không dừng 

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
checked += 1
if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
    return i, checked
i += 1

## 4. Đơn đã hủy có được cộng vào checked không
Mã cũ không đếm đơn đã hủy vì thực hiện continue trước checked += 1. Cần tăng checked trước khi kiểm tra trạng thái.
## 5. Tra mã DH0902 phải trả về gì
Trả về (None, 3). Đơn đã hủy coi như không có nên không được trả vị trí 1; hàm vẫn xét hết 3 đơn.
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Tốt nhất: xét 1 đơn, khi đơn đầu tiên hợp lệ và khớp mã — O(1).
Xấu nhất: xét n đơn, khi đơn cần tìm ở cuối hoặc không có đơn hợp lệ khớp mã — O(n).
Danh sách rỗng: xét 0 đơn.
## 7. Ba bộ dữ liệu thử

Dữ liệu     Mã tìm	    Kết quả mong đợi
today  	    DH1004	    (3, 4)
today 	    DH9999	    (None, 4)
[]	        DH1001	    (None, 0)
