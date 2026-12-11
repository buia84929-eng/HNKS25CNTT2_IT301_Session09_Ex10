Phân tích và thiết kế: kiểm tra thẻ định dạng

1. Input / Output
- Hàm : check_tags
Đầu vào (kiểu dữ liệu) : Chuỗi mô tả (str)
Trả về khi hợp lệ : None
Trả về trong các bẫy : Chuỗi lỗi không khớp, thừa hoặc thiếu thẻ đóng. Thẻ tự đóng, chữ hoa và mô tả lồng sâu hợp lệ vẫn trả về None

- Hàm : review_message
Đầu vào (kiểu dữ liệu) : Chuỗi mô tả (str)
Trả về khi hợp lệ : Hợp lệ (n thẻ)
Trả về trong các bẫy : Từ chối: kèm lỗi đầu tiên nếu sai; nếu đúng thì đếm tất cả thẻ
			
2. Ngăn xếp lưu gì; chạy tay
- Thẻ (vị trí) : <b> (0)
Ngăn xếp sau thẻ : [("b", 0)]

- Thẻ (vị trí) : <i> (8)
Ngăn xếp sau thẻ : [("b", 0), ("i", 8)]

- Thẻ (vị trí) : </b> (14)
Ngăn xếp sau thẻ : Không khớp, báo lỗi

- Thẻ (vị trí) : </i> (18)
Ngăn xếp sau thẻ : Không xét

3. Ba kiểu sai và ba thông báo
- Sai thứ tự ngoặc : Thẻ không khớp
- Thừa ngoặc đóng : Không có thẻ mở
- Thiếu ngoặc đóng : Thẻ chưa đóng

4. Thẻ chưa đóng: báo thẻ nào 
- Báo thẻ mở sau cùng vì ngăn xếp hoạt động theo LIFO
- Chỉ đếm số thẻ là sai, ví dụ: <b><i></b></i> có đủ số thẻ nhưng lồng sai
- Nếu thêm thuộc tính: sửa find_tags và cách lấy tên thẻ, giữ nguyên thuật toán ngăn xếp

5. Bộ dữ liệu thử
- Mô tả : <b>Giảm <i>50%</b></i>
Kết quả mong đợi : Không khớp tại 14
Kết quả chạy thật : Đúng

- Mô tả : Giá < 100k, </u>bảo hành
Kết quả mong đợi : Không có thẻ mở tại 12
Kết quả chạy thật : Đúng

- Mô tả : <b>Hàng <i>mới
Kết quả mong đợi : Thẻ i tại 8 chưa đóng
Kết quả chạy thật : Đúng

- Mô tả : <ul><li>Màu đen<li>Màu trắng</ul>
Kết quả mong đợi : Không khớp tại 28
Kết quả chạy thật : Đúng

- Mô tả : <B>Hàng chính hãng</b>
Kết quả mong đợi : Hợp lệ (2 thẻ)
Kết quả chạy thật : Đúng

- Mô tả : <b>A</b><br/>
Kết quả mong đợi : Hợp lệ (3 thẻ)
Kết quả chạy thật : Đúng

- Mô tả : 20.000 cặp thẻ b lồng nhau
Kết quả mong đợi : None (hợp lệ)
Kết quả chạy thật : Đúng

- Mô tả : Không có thẻ nào
Kết quả mong đợi : Hợp lệ (0 thẻ)
Kết quả chạy thật : Đúng

Kết quả kiểm thử: 8/8 test đạt trong 0,07 giây

6. Độ phức tạp
- n : Độ dài mô tả
- t : Số lượng thẻ
- Thời gian thông thường : O(n + t)
- Thời gian xấu nhất : O(n^2) do find_tags có sẵn có thể tìm kiếm lặp lại
- Bộ nhớ phụ ngăn xếp : O(t) nếu tên thẻ có độ dài giới hạn
- Tổng bộ nhớ phụ xấu nhất : O(n + t)
- Không sử dụng đệ quy