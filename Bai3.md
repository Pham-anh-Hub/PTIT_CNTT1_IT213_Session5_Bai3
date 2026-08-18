# Bài tập 3

### Phân tích Các lỗi Logic và điểm yếu:
 **Có 4 vấn đề chính:**
- Tham số String rời rạc → LLM dễ truyền thiếu hoặc nhầm tham số.
- Không kiểm tra null → LocalDate.parse(null) hoặc xử lý roomType có thể gây lỗi runtime.
- Không kiểm tra format ngày → "15-07-2026" làm LocalDate.parse() phát sinh DateTimeParseException.
- Ném Exception trực tiếp → lỗi Tool có thể làm gián đoạn luồng hội thoại thay vì cho AI biết cần hỏi lại người dùng.

**Hướng xử lý**
```
        LLM
         ↓
    RoomCheckRequest
         ↓
    Validate null
         ↓
    Validate Regex yyyy-MM-dd
         ↓
    Parse LocalDate
         ↓
    Kiểm tra checkIn < checkOut
         ↓
    Nếu sai → RoomCheckResponse(isSuccess=false, message=...)
    Nếu đúng → xử lý DB
         ↓   
    RoomCheckResponse(isSuccess=true, ...)
```

**Giải pháp Defensive Programming**
- Nguyên tắc:

```Dữ liệu từ LLM luôn được xem là không đáng tin cậy → phải validate trước khi xử lý.```

- Thứ tự validate nên là:
  - Kiểm tra request có null không.
  - Kiểm tra checkInDate, checkOutDate, roomType có rỗng/null không.
  - Kiểm tra Regex yyyy-MM-dd.
  - Sau khi đúng format mới LocalDate.parse().
  - Kiểm tra checkInDate phải trước checkOutDate.
  - Nếu lỗi → không throw Exception, trả RoomCheckResponse với isSuccess = false.