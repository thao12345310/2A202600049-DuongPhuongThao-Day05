# Bài tập UX: Phân tích sản phẩm AI thật
## Phân tích MoMo — Trợ thủ AI Moni

**Sản phẩm:** MoMo — Trợ thủ AI Moni  
**Thời gian:** 40 phút | **Cá nhân** | **Output:** sketch giấy + phân tích 4 paths

---

## Phần 1 — Khám phá

### Marketing hứa gì?
- **Quản lý chi tiêu từ đông** — AI phân loại chi tiêu tự động, không cần user thao tác
- **Phân tích & Insight thông minh** — Đưa ra nhận xét hữu ích về chi tiêu pattern
- **Đúo và quyết định tài chính tốt hơn** — Giúp user kiểm soát tiền bạc
- **Có nhận hạ 100%** — Độ chính xác cao

### Thực tế dùng thử là gì?
- AI cung cấp những lựa chọn từ động (auto-categorize)
- **Khi không chắc**, AI hỏi lại user xác nhận
- Đôi khi có vấn đề với phân loại (misclassify)
- Có memory từ lịch sử nhưng không luôn chính xác

---

## Phần 2 — Phân tích 4 Paths

### 1️⃣ **Path 1: Khi AI đúng**
**User thấy gì?**
- Giao dịch được phân loại đúng + highlight rõ ràng
- Hệ thống confirm tự động, không cần user can thiệp
- Insight được hiển thị liền mạch
- User không cần suy nghĩ, chỉ cần xem + "agree"

**Đánh giá:** ✅ Tốt — Marketing khớp thực tế

---

### 2️⃣ **Path 2: Khi AI không chắc**
**Hệ thống xử lý thế nào?**
- AI hỏi lại user để xác nhận
- Cho user chọn từ các options
- Tiết kiệm effort user so với phải sửa manually

**Đánh giá:** ✅ Tốt — User không bị "lạc")

---

### 3️⃣ **Path 3: Khi AI sai** ⚠️
**User biết bằng cách nào?**
- User phát hiện AI sai (sau khi có gợi ý hoặc khi check transaction)
- AI không proactive notify về sai lầm

**Sửa bằng cách nào?**
- User phải tìm cách sửa manually
- Sau đó AI sẽ "học lại" từ correction
- Số bước: 2-3 bước (phát hiện → tìm sửa → confirm)

**Đánh giá:** ⚠️ Trung bình — Không có proactive error handling

---

### 4️⃣ **Path 4: Khi user mất tin** 🔴
**Có exit không?**
- ❌ Không có clear exit path
- Không có con người (human agent) để fallback
- Không có hotline / live support (dễ thấy)
- User sẽ "bỏ app" hoặc không tin AI nữa

**Vấn đề lớn nhất:** 
- Marketing nói "100% chính xác" nhưng khi AI sai → user không biết hỏi ai, gọi ai
- Fallback bị ẩn hoặc không tồn tại
- User mất niềm tin → bỏ feature → bỏ app

**Đánh giá:** 🔴 **YẾU NHẤT** — Đây là điểm gãy lớn nhất

---

## Gap giữa Marketing vs Thực tế

| Marketing | Thực tế | Gap |
|-----------|---------|-----|
| "100% chính xác" | AI sai khi phân loại phức tạp | Expectations quá cao |
| "Quyết định tài chính tốt hơn" | Chỉ phân loại basic | Quá promise |
| Giải pháp AI toàn bộ | Khi sai → phải manual hoặc abandon | Không có fallback rõ ràng |

---

## Phần 3 — Sketch As-Is vs To-Be

### 🔴 **Path yếu nhất: Khi user mất tin (Path 4)**

#### As-Is (Hiện tại) — Bên trái
```
User hỏi AI
    ↓
AI trả lời không đúng
    ↓
User mất niềm tin
    ↓
Không có contact support
    ↓
❌ User bỏ app
```

**Chỗ gãy:** User không biết hỏi ai khi không tin AI → tức giận → uninstall

---

#### To-Be (Đề xuất) — Bên phải
```
User hỏi AI
    ↓
AI trả lời không đúng
    ↓
User mất niềm tin
    ↓
🟢 AI mở "fallback options":
    • Slide thư cony (website hướng dẫn)
    • Chat với CSKT (live support)
    • Gọi hotline (human agent)
    ↓
✅ User chọn option để được hỗ trợ
```

**Thay đổi:**
- Thêm 3 fallback options khi user nghi ngờ AI
- Đặt visible & dễ tìm thay vì ẩn sau menu
- Có con người (human agent via hotline/chat) thay backup AI
- User sẽ cảm thấy có support, không bị "bỏ rơi"

---

## Phần 4 — Data Flywheel Insight

**Hệ thống tự cải thiện qua data:**

```
Người dùng sử dụng MoMo
    ↓
Tạo dữ liệu giao dịch
    ↓
Thu hút & giữ chân User (feedback loop)
    ↓
AI Moni xử lý & học
    ↓
Trải nghiệm tốt hơn → Quay lại Người dùng sử dụng MoMo
```

**Implication:** Nếu Path 4 bị gãy → flywheel dừng → user không quay lại → AI không học → downward spiral

---

## Nộp bài

**Yêu cầu:**
1. ✅ Ghi chú phân tích **4 paths** (cái này bạn đã làm)
2. ✅ **Sketch as-is + to-be** rõ ràng trên giấy (cái này bạn đã làm)
3. ✅ Nhận xét **path yếu nhất** (Path 4 — mất tin, không có fallback)
4. ✅ Nhận xét **gap marketing vs thực tế** (100% chính xác nhưng AI sai + không có support)

**Nice to have:**
- Screenshot màn hình MoMo app + annotate chỗ support ẩn/chỗ gãy
- Kiểm tra xem fallback options (hotline, chat, help) ở đâu trong app

---

## Tiêu chí chấm (10 điểm + bonus)

| Tiêu chí | Điểm | Bạn |
|----------|------|-----|
| Phân tích 4 paths đủ + nhận xét path yếu nhất | 4 | ✅ Path 4 |
| Sketch as-is + to-be rõ ràng | 4 | ✅ Rõ ràng |
| Nhận xét gap marketing vs thực tế | 2 | ✅ 100% vs thực tế |
| **Bonus:** Nhóm vote sketch hay nhất | +bonus | 🚀 |
| **Bonus:** Data flywheel insight | +bonus | ✅ Thêm giá trị |

---

## Key Takeaway

**MoMo Moni** là ví dụ điển hình của **AI feature bị oversell**:
- Marketing: "AI magic" (100% chính xác, full automation)
- Reality: "AI helper with guardrails" (con người vẫn cần involved)
- **Gãy điểm:** User mất tin → không có fallback → bỏ feature

**Lesson:** Không phải AI luôn là câu trả lời. Đôi khi cần **layered support**: AI primary → fallback to human. Transparent về giới hạn AI → user sẽ tin hơn.

---

*Bài tập UX — Ngày 5 — VinUni A20 — AI Thực Chiến · 2026*  
*Analysis based on actual MoMo user journey*