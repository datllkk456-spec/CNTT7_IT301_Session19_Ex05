# PHÂN TÍCH LỖI: Máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Sử dụng mã nguồn ban đầu (chưa sửa lỗi):

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn sau vòng |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 < TD-11 → lo = mid = 2 | 4 |
| 2 | 2 | 5 | 3 | Q3-02 | Q3-02 < TD-11 → lo = mid = 3 | 3 |
| 3 | 3 | 5 | 4 | TD-05 | TD-05 < TD-11 → lo = mid = 4 | 2 |
| 4 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11 → lo = mid = 4 | 2 |
| 5 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11 → lo = mid = 4 | 2 |

**Nhận xét:** Từ vòng 4, giá trị `lo`, `hi`, `mid` không thay đổi. Chương trình lặp vô hạn và không tìm thấy TD-11.

## 2. Câu hỏi soát lỗi trả lời "không"

Câu hỏi: Sau mỗi vòng chưa tìm thấy, đoạn tìm kiếm có ngắn đi ít nhất một phần tử không?

**Trả lời: Không.**

- Lỗi xảy ra từ vòng 4 khi đoạn tìm kiếm còn hai phần tử.
- `mid = 4`, `routes[mid] = "TD-05"`.
- Vì `"TD-05" < "TD-11"` nên chương trình thực hiện `lo = mid`.
- Giá trị `lo` vẫn bằng 4, khiến đoạn tìm kiếm không thay đổi.

**Dòng lệnh gây lỗi:**

`lo = mid`

Phải sửa thành:

`lo = mid + 1`

Vì phần tử tại vị trí `mid` đã được kiểm tra và không phải mã cần tìm nên cần loại bỏ phần tử đó khỏi đoạn tìm kiếm.

## 3. Lỗi thứ hai: Chỉ sửa dòng tìm được ở câu 2, chạy find_route(routes, "AA-00")

Giả sử chỉ sửa `lo = mid + 1`, vẫn giữ nguyên `hi = mid`.

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn sau vòng |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 > AA-00 → hi = mid = 2 | 3 |
| 2 | 0 | 2 | 1 | Q1-01 | Q1-01 > AA-00 → hi = mid = 1 | 2 |
| 3 | 0 | 1 | 0 | BT-02 | BT-02 > AA-00 → hi = mid = 0 | 1 |
| 4 | 0 | 0 | 0 | BT-02 | BT-02 > AA-00 → hi = mid = 0 | 1 |
| 5 | 0 | 0 | 0 | BT-02 | BT-02 > AA-00 → hi = mid = 0 | 1 |

**Kết luận:** Hàm vẫn không dừng.

Lỗi thứ hai nằm ở dòng:

`hi = mid`

Khi đoạn tìm kiếm chỉ còn một phần tử, `mid = lo = hi`. Nếu tiếp tục gán `hi = mid`, đoạn tìm kiếm không thay đổi.

Cần sửa thành:

`hi = mid - 1`

Vì phần tử tại vị trí `mid` đã được kiểm tra và không phải mã cần tìm.

## 4. Vì sao Q1-07, BT-02 và Q1-01 không bị treo?

Ba mã này đều được tìm thấy trước khi thuật toán rơi vào trường hợp đoạn tìm kiếm không thay đổi.

- Q1-07: Được tìm thấy ngay vòng đầu tiên tại vị trí 2.
- BT-02: Được tìm thấy tại vị trí 0.
- Q1-01: Được tìm thấy tại vị trí 1.

Khi tìm thấy mã cần tìm, hàm thực hiện `return mid` ngay lập tức nên không tiếp tục vòng lặp.

Vì vậy, dù mã nguồn có cả hai lỗi, ba trường hợp trên vẫn cho kết quả đúng.

## 5. Chứng minh hàm sau khi sửa luôn dừng

Sau khi sửa hai dòng:

- Nếu `routes[mid] < route` thì `lo = mid + 1`.
- Nếu `routes[mid] > route` thì `hi = mid - 1`.

Trong mỗi vòng lặp chưa tìm thấy, phần tử tại vị trí `mid` được loại khỏi đoạn tìm kiếm.

Do đó, độ dài đoạn tìm kiếm `hi - lo + 1` luôn giảm ít nhất một phần tử sau mỗi vòng.

Độ dài đoạn tìm kiếm là số nguyên không âm khi điều kiện `lo <= hi` còn đúng. Vì vậy, sau một số vòng hữu hạn, `lo > hi` và hàm trả về `None`.

**Kết luận:** Hàm luôn dừng, không xảy ra vòng lặp vô hạn.

## 6. Số vòng nhiều nhất với 500 tuyến

Với 500 tuyến, số vòng tìm kiếm nhiều nhất là **9 vòng**.

Giải thích:

- Sau mỗi vòng, đoạn tìm kiếm được chia đôi.
- Ta có: 2⁸ = 256 < 500.
- 2⁹ = 512 ≥ 500.

Vì vậy, tối đa cần 9 vòng để tìm kiếm hoặc xác định mã tuyến không tồn tại.

## 7. Độ phức tạp

- **Độ phức tạp thời gian:** O(log n), vì sau mỗi vòng đoạn tìm kiếm giảm gần một nửa.
- **Độ phức tạp bộ nhớ phụ:** O(1), vì thuật toán chỉ sử dụng một số biến `lo`, `hi`, `mid`, không tạo thêm danh sách hoặc cấu trúc dữ liệu phụ.

## 8. Bộ dữ liệu thử

| STT | Dữ liệu đầu vào | Mã cần tìm | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|---|---|
| 1 | [] | Q1-07 | None | None |
| 2 | ["Q1-07"] | BT-02 | None | None |
| 3 | ["Q1-07"] | TD-11 | None | None |
| 4 | ["BT-02", "Q1-07"] | BT-02 | 0 | 0 |
| 5 | ["BT-02", "Q1-07"] | Q1-07 | 1 | 1 |
| 6 | ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"] | BT-02 | 0 | 0 |
| 7 | ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"] | TD-11 | 5 | 5 |
| 8 | ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"] | Q2-04 | None | None |

**Nhận xét:** Các trường hợp thử đều cho kết quả đúng sau khi sửa hai dòng lệnh. Hàm xử lý được danh sách rỗng, danh sách một phần tử, hai phần tử, tìm kiếm ở đầu, cuối và trường hợp mã tuyến không tồn tại.