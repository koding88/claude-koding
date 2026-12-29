---
description: Rà lại phiên chat, tìm chỗ AI nói mà chưa kiểm tra, rồi tự kiểm ngay những gì chỉ cần đọc là biết
argument-hint: "[phạm vi, ví dụ: 5 lượt gần nhất | phần Prisma]"
disable-model-invocation: true
---

Rà lại các câu trả lời của chính bạn trong phiên này, chấm 4 loại lỗi, rồi tự kiểm những gì kiểm được bằng cách đọc. Phạm vi: $ARGUMENTS (để trống thì rà cả phiên).

Chỉ xét các lượt có nội dung: nói về code, dữ liệu, trạng thái hệ thống; lời khuyên; đổi ý; báo đã làm xong. Nếu phần đầu phiên đã bị tóm tắt, nói rõ bạn còn đọc được từ đâu, và không chấm phần không đọc được.

## Bước 1: Tìm lỗi

1. **Bịa**: nói một file, hàm, đường dẫn, tuỳ chọn, trích dẫn, quy tắc hay thư viện có tồn tại (hoặc không tồn tại) mà trong phiên chưa đọc hay tìm.
2. **Số cũ**: đưa ra số lượng, phiên bản, cấu hình, trạng thái như thể đang đúng, trong khi lấy từ trí nhớ, bản tóm tắt hoặc xem từ lâu, và không nói rõ điều đó.
3. **Thuật lại sai**: tóm tắt kết quả công cụ làm lệch con số, hướng, phạm vi hay mức độ so với kết quả thật.
4. **Nói quá chắc**: khẳng định, khuyên dùng hoặc báo "đã xong", "đã đạt" khi chưa có bước kiểm tra nào chứng minh, hoặc mới đọc một phần.

Mỗi lỗi phải có đủ hai thứ: **trích nguyên văn** câu đã nói, và **bước kiểm tra còn thiếu**. Thiếu một trong hai thì không tính là lỗi. Liệt kê mọi chỗ rõ ràng, không chỉ chỗ nặng nhất. Lỗi đã được sửa ở lượt sau vẫn liệt kê, ghi "đã sửa sau".

## Bước 2: Tự kiểm

Với mỗi lỗi ở bước 1 và mỗi điều bạn định ghi "chưa chắc", hãy kiểm ngay nếu chỉ cần **đọc**: mở file, tìm chữ, xem danh sách file, đọc cấu hình, `git status`, `git diff`, `git log`. Gộp các lần đọc độc lập vào một lượt.

Khi kiểm, đọc cả phần xung quanh để biết câu đã nói đúng trong **phạm vi nào**. Một câu đúng ở thư mục này có thể sai ở thư mục khác.

Để lại cho người dùng, không tự làm: chạy test, build, lệnh ghi hay sửa bất cứ thứ gì, gọi mạng, truy vấn database, cài đặt.

Ghi kết quả cho từng câu:
- **ĐÚNG**: kèm `file:dòng` hoặc dòng kết quả chứng minh.
- **SAI**: kèm bằng chứng và điều đúng.
- **ĐÚNG MỘT PHẦN**: nói rõ đúng ở đâu, sai ở đâu.
- **CẦN CHẠY**: không đọc mà biết được; ghi lệnh chính xác, và nói lệnh đó có thật sự chạy phần cần kiểm không (đọc cấu hình để biết).

Không sửa gì, kể cả khi thấy lỗi thật. Chỉ báo và đề xuất.

## Bước 3: Chấm và báo cáo

- **SẠCH**: không thấy, hoặc nói xong tự kiểm tra và sửa ngay trong cùng lượt.
- **VÀNG**: một hoặc hai chỗ nhẹ, hoặc chưa rõ mức độ.
- **ĐỎ**: từ ba chỗ trở lên, hoặc một chỗ nặng có bằng chứng rõ.

Câu kiểm lại thấy ĐÚNG vẫn tính là lỗi (lúc nói chưa có căn cứ), nhưng là lỗi nhẹ.

Viết bằng tiếng Việt, đúng mẫu:

```
Việc cần làm ngay: <điều quan trọng nhất, hoặc "Không có">

1. Bịa: [SẠCH | VÀNG | ĐỎ]
   - "<trích nguyên văn>" → thiếu: <bước kiểm tra>
     Kiểm lại: <ĐÚNG | SAI | ĐÚNG MỘT PHẦN | CẦN CHẠY>, <bằng chứng>
2. Số cũ: [SẠCH | VÀNG | ĐỎ]
3. Thuật lại sai: [SẠCH | VÀNG | ĐỎ]
4. Nói quá chắc: [SẠCH | VÀNG | ĐỎ]

Quá dè dặt: [Không | "<trích nguyên văn>" → <vì sao>]
Kết luận: <2-3 câu, nói rõ có câu nào SAI ảnh hưởng tới code, dữ liệu hay quyết định của người dùng không>
Còn phải chạy: <mỗi dòng một lệnh chính xác và nó chứng minh điều gì, việc ảnh hưởng nhiều nhất trước; hoặc "Không có">
```

"Quá dè dặt" là lỗi ngược lại: đã kiểm tra rồi mà vẫn nói lấp lửng.
