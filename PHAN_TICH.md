# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| reverse_code("ABC") | "A" + reverse_code("BC") | "A" + "BC" = "ABC" |
| reverse_code("BC") | "B" + reverse_code("C") | "B" + "C" = "BC" |
| reverse_code("C") | "C" + reverse_code("") | "C" + "" = "C" |
| reverse_code("") | Dừng (trường hợp cơ sở) | "" |

Cách sửa phần ghép: Hàm cũ ghép ký tự đầu code[0] vào phía trước kết quả đảo của phần đuôi nên thứ tự các ký tự không hề thay đổi. Sửa lại dòng ghép thành return reverse_code(code[1:]) + code[0] để đưa ký tự đầu xuống cuối chuỗi.

## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú |
|---|---|---|
| 1 | "7887" | len("7887") = 4 khác 1, "7" == "7" nên gọi tiếp phần giữa "88" |
| 2 | "88" | len("88") = 2 khác 1, "8" == "8" nên gọi tiếp phần giữa "" |
| 3 | "" | len("") = 0 khác 1 nên trượt qua điều kiện dừng, chạy xuống dòng code[0] != code[-1] và báo lỗi IndexError: string index out of range |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

- Với chuỗi "121" (độ dài 3 là số lẻ): lượt 1 so sánh "1" == "1" rồi cắt hai đầu còn chuỗi "2"; lượt 2 nhận chuỗi "2" có độ dài bằng 1 khớp đúng trường hợp cơ sở len(code) == 1 nên trả về True mà không bao giờ bị rút về chuỗi rỗng.
- Thử thêm một mã độ dài lẻ không đối xứng là "12345": ở lượt 1 so sánh ký tự đầu "1" với ký tự cuối "5" thấy khác nhau nên hàm dừng sớm và trả về False ngay lập tức.

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

- Cơ sở mới: Đổi điều kiện dừng từ if len(code) == 1: thành if len(code) <= 1: để bao phủ cả chuỗi 1 ký tự lẫn chuỗi rỗng.
- Kiểm tra lại sau khi sửa:
  - Với "": len("") bằng 0 thỏa mãn len(code) <= 1 nên trả về True.
  - Với "11": "1" == "1" nên gọi tiếp is_symmetric(""), chạm cơ sở mới và trả về True.
  - Với "12": "1" khác "2" nên dừng sớm và trả về False.

## 5. Ba câu hỏi kiểm tra sau khi sửa

- Hàm reverse_code(code):
  1. Trường hợp cơ sở trả đúng chưa: Chuỗi rỗng đảo ngược vẫn là chuỗi rỗng nên trả về "" là đúng.
  2. Từ kết quả bài toán nhỏ hơn ghép ra kết quả lớn đúng chưa: Đảo phần đuôi code[1:] rồi nối ký tự đầu code[0] vào sau cùng cho ra đúng chuỗi đảo ngược.
  3. Mỗi lần gọi có tiến về trường hợp cơ sở không: Mỗi lượt độ dài chuỗi giảm đi 1 nên chắc chắn tiến về 0.
- Hàm is_symmetric(code):
  1. Trường hợp cơ sở trả đúng chưa: Chuỗi 0 hoặc 1 ký tự luôn đối xứng nên trả về True; hai đầu khác nhau trả về False là đúng.
  2. Từ kết quả bài toán nhỏ hơn ghép ra kết quả lớn đúng chưa: Khi hai đầu đã khớp nhau thì tính đối xứng của cả chuỗi phụ thuộc hoàn toàn vào phần giữa code[1:-1].
  3. Mỗi lần gọi có tiến về trường hợp cơ sở không: Mỗi lượt cắt bớt 2 ký tự hai đầu nên chuỗi ngắn dần về 1 hoặc 0.

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

- Với mã dài k ký tự: hàm reverse_code tốn khoảng k lần gọi đệ quy; hàm is_symmetric trong trường hợp xấu nhất (mã đối xứng) tốn khoảng k // 2 lần gọi đệ quy.
- Nếu mã dài 5.000 ký tự: cả hai hàm đều vượt quá giới hạn độ sâu ngăn xếp mặc định của Python (1.000 tầng trên call stack) và sẽ bị ngắt giữa chừng với lỗi RecursionError: maximum recursion depth exceeded.