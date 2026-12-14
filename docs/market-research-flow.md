# Flow agent Market Research

Bản có sơ đồ đẹp và bình luận được: https://claude.ai/artifact/ETEwksFJ2hcgwJjWLT5GVM

```mermaid
flowchart TD
    IN["Đầu vào<br/>Yêu cầu nghiên cứu · Hồ sơ Techcamp, AEO<br/>Kho insight · Web, cộng đồng, AI<br/>Nhịp: tuần, tháng, quý"] --> S0
    S0["0. Nhận yêu cầu, phân loại"] --> S1["1. Xác định đối tượng"]
    S1 --> S2["2. Xác định mục tiêu"]
    S2 --> G1(["Cổng 1: duyệt đề cương<br/>Marketing Engineer"])
    G1 --> S3["3. Chọn phương pháp"]
    S3 --> S4["4. Lập kế hoạch nghiên cứu"]
    S4 --> D{"Có hỏi người thật?"}
    D -- có --> G2(["Cổng 2: duyệt bảng hỏi, kế hoạch<br/>trước khi khảo sát, phỏng vấn"])
    D -- không --> S5
    G2 --> S5["5. Thu thập và phân tích"]
    S5 --> S6["6. Trình bày kết quả"]
    S6 --> G3(["Cổng 3: duyệt báo cáo<br/>Marketing Engineer; CEO nếu đổi định vị"])
    G3 --> OUT["Bàn giao cho agent<br/>Chiến lược & Thương hiệu · AEO<br/>Nội dung, Sáng tạo, Video · Phễu & Sự kiện<br/>Quảng cáo · CRM & Hỗ trợ bán hàng · Dữ liệu & Báo cáo"]
    G3 --> S7["7. Lưu kho insight, cảm ơn"]
    S7 -. cập nhật kho insight .-> IN
```

Nghiên cứu chỉ dùng nguồn có sẵn đi thẳng từ bước 4 sang bước 5; nghiên cứu hỏi người thật phải qua Cổng 2. Kết quả bước 7 quay về kho insight làm đầu vào cho lần chạy sau.

Chi tiết từng bước, nhịp chạy và bàn giao: `.claude/skills/techcamp-market-research/SKILL.md`.
