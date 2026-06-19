# BÀI 4: Phân tích & Lựa chọn Kỹ thuật Iterative Prompting

## 1. Đáp án lựa chọn: **Phương án C**

Phương án C là lựa chọn chính xác nhất vì nó thể hiện đúng tư duy của **Iterative Prompting (Prompt lặp và tối ưu)**. Đây là một quá trình làm việc liên tục giữa người dùng và AI nhằm cải thiện chất lượng kết quả thông qua các bước:

**Đánh giá kết quả → Nhận diện điểm chưa đạt → Cung cấp phản hồi cụ thể → Yêu cầu AI chỉnh sửa và tối ưu lại.**

Thay vì xem phản hồi đầu tiên của AI là kết quả cuối cùng, người dùng tận dụng khả năng ghi nhớ ngữ cảnh của phiên chat hiện tại để hướng dẫn AI cải thiện dần kết quả.

---

# 2. Phân tích tại sao phương án C đúng với quy trình Iterative Prompting

## Bước 1: Đánh giá kết quả ban đầu

Sau khi AI sinh ra thuật toán kiểm tra số nguyên tố, người dùng đánh giá chất lượng của lời giải và nhận ra rằng:

* Thuật toán đang duyệt từ `2` đến `n - 1`.
* Độ phức tạp thuật toán là **O(n)**.
* Với các số nguyên lớn, số lần lặp quá nhiều dẫn đến hiệu năng kém.

Ví dụ thuật toán ban đầu:

```java
for (int i = 2; i < n; i++) {
    if (n % i == 0) {
        return false;
    }
}
```

---

## Bước 2: Nhận diện vấn đề và chỉ ra điểm cần cải thiện

Người dùng không chỉ nói "code này chậm", mà phải đưa ra phản hồi cụ thể cho AI:

* Vấn đề nằm ở điều kiện dừng của vòng lặp.
* Không cần kiểm tra tất cả các số từ `2` đến `n - 1`.
* Chỉ cần kiểm tra đến căn bậc hai của `n`, vì nếu một số lớn hơn `sqrt(n)` là ước của `n` thì chắc chắn đã tồn tại một ước nhỏ hơn hoặc bằng `sqrt(n)`.

Việc chỉ rõ nguyên nhân giúp AI hiểu chính xác phần cần sửa.

---

## Bước 3: Tinh chỉnh Prompt để AI tối ưu lại

Một phản hồi theo đúng kỹ thuật Iterative Prompting có thể là:

> "Thuật toán hiện tại vẫn chưa tối ưu vì vòng lặp kiểm tra từ 2 đến n-1 gây độ phức tạp O(n). Hãy giữ nguyên các phần còn lại nhưng sửa thuật toán để vòng lặp chỉ kiểm tra đến căn bậc hai của n bằng `Math.sqrt(n)`, nhằm giảm độ phức tạp xuống O(√n). Giải thích sự khác biệt về hiệu năng trước và sau khi tối ưu."

Prompt này:

* Giữ nguyên ngữ cảnh của phiên chat cũ.
* Chỉ rõ vấn đề của kết quả trước.
* Đưa ra hướng cải thiện cụ thể.
* Yêu cầu AI giải thích sự thay đổi để người dùng hiểu hơn.

Đây chính là bản chất của **Iterative Prompting**: cải tiến kết quả qua nhiều vòng phản hồi thay vì tạo lại từ đầu.

---

# 3. Tại sao phương án A không hiệu quả

**Phương án A:**

> Bỏ cuộc và tự mình viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.

### Hạn chế:

* Không tận dụng được khả năng điều chỉnh và cải thiện kết quả của AI.
* Không thực hiện quy trình phản hồi và tinh chỉnh prompt.
* Làm mất lợi ích của việc cộng tác giữa người dùng và AI.

### Kết luận:

Phương án A không phải là Iterative Prompting vì quá trình cải thiện kết quả bị dừng lại ngay sau lần phản hồi đầu tiên.

---

# 4. Tại sao phương án B không hiệu quả

**Phương án B:**

> Tiếp tục mở một phiên chat mới từ đầu và dán lại prompt ban đầu nhưng đổi từ viết hoa, hy vọng AI sẽ tự hiểu và trả về kết quả khác tốt hơn.

### Hạn chế:

* Mất toàn bộ ngữ cảnh của cuộc trò chuyện trước đó.
* AI không biết kết quả cũ có điểm yếu gì cần cải thiện.
* Không cung cấp thêm yêu cầu kỹ thuật hoặc hướng dẫn cụ thể.
* Việc thay đổi cách viết hoa không làm rõ hơn mục tiêu tối ưu thuật toán.

### Kết luận:

Phương án B không tuân theo quy trình Iterative Prompting vì không có bước đánh giá kết quả và đưa ra phản hồi để AI sửa lỗi.

---

# 5. Bảng so sánh các phương án

| Phương án | Có đánh giá kết quả | Chỉ ra vấn đề | Cung cấp hướng cải thiện | Giữ ngữ cảnh hội thoại | Đánh giá                       |
| --------- | ------------------- | ------------- | ------------------------ | ---------------------- | ------------------------------ |
| A         | ❌                   | ❌             | ❌                        | ❌                      | Không phải Iterative Prompting |
| B         | ❌                   | ❌             | ❌                        | ❌                      | Không hiệu quả                 |
| C         | ✅                   | ✅             | ✅                        | ✅                      | ⭐ Phương án tối ưu             |

---

# 6. Kết luận chung

Đáp án đúng là **Phương án C**.

Phương án này thể hiện đầy đủ quy trình **Iterative Prompting** gồm:

1. **Đánh giá (Evaluation):** Kiểm tra kết quả ban đầu và phát hiện thuật toán có độ phức tạp O(n).
2. **Nhận diện lỗi (Identify Issues):** Xác định nguyên nhân là vòng lặp duyệt đến `n - 1`.
3. **Tinh chỉnh (Refinement):** Cung cấp yêu cầu cụ thể để AI sửa thành thuật toán duyệt đến `Math.sqrt(n)` với độ phức tạp **O(√n)**.

Nhờ giữ nguyên phiên trò chuyện và đưa ra phản hồi chính xác, AI có thể sử dụng ngữ cảnh trước đó để cải thiện chất lượng lời giải nhanh hơn, đúng với mục tiêu của kỹ thuật Iterative Prompting.
