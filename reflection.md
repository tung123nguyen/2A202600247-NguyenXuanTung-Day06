# Individual reflection — Nguyễn Xuân Tùng (2A202600247)

## 1. Role

Brainstorm ý tưởng cho bài toán. Backend, Agent Engineer + prompt engineer. Phụ trách thiết kế chức năng agent và viết system prompt.

## 2. Đóng góp cụ thể

- Lên ý tưởng cho chủ đề.
- Thiết kế Agent flow (Nhận/Phản hồi bằng giọng nói/text → CoreAgent → tools → thực hiện hành động thao tác với các thiết bị trên ô tô)
- Viết và test 3 phiên bản system prompt, chọn v3 vì đảm bảo tính thống nhất, ổn định, trải nghiệm mượt mà, cá nhân hóa.

## 3. SPEC mạnh/yếu

- Mạnh nhất: failure modes — nhóm nghĩ ra được case "triệu chứng không cần thiết phải dùng LLM"
  không cần thiết, sau đó lập tức tư duy nhanh nhẹn đổi case
- Yếu nhất: Chưa đủ thời gian phát triển thêm tính năng

## 4. Đóng góp khác

## 5. Điều học được

Học được nhiều vấn đề liên quan đến Backend/Agent trong khi thực chiến:

- API thiết kế, quản lý như thế nào
- Triển khai Agent có memory phải quản lý ra sao, nếu cần memory personal đó là phải gắn loại memory personal phân biệt với system prompt không thì mô hình sẽ dùng memory lúc không cần thiết
- Học được kỹ năng thuyết trình đề tài trước các nhóm khác, phản biện mọi nghi ngờ, câu hỏi khó
- Thực chiến với Hackathon, trải nghiệm cảm giác trong thời gian ngắn build được sản phẩm tự tin đứng top 1 zone, vì tư duy khác biệt đa phần sẽ theo lối mòn tư duy bị tập trung vào chatbot tư vấn, hỗ trợ, nhưng nhóm em tập trung trực tiếp vào sản phẩm, nâng cấp chất lượng sản phẩm, trải nghiệm người dùng, về mặt ý tưởng tích hợp Agent tích hợp trên ô tô VinFast thực hiện thao tác thật, nhìn thấy vật lý thật, cá nhân hóa.

## 6. Nếu làm lại

Làm nhanh hơn, test nhanh hơn, phát triển nhiều tính năng hữu ích thành 1 hệ sinh thái

## 7. AI giúp gì / AI sai gì

- **Giúp:** dùng ChatGPT để brainstorm các edge case mà nhóm không nghĩ ra. Dùng Gemini để test prompt nhanh qua AI Studio.
- **Sai/mislead:**
  Bài học: AI brainstorm tốt nhưng không biết giới hạn scope.
