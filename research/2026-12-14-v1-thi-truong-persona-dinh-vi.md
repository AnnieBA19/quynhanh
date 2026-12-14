# Nghiên cứu thị trường, chân dung khách hàng và định vị Techcamp (bản v1)

14/12/2026 · agent market-research · Bản v1, chờ duyệt (Cổng 3). Bản gốc: https://claude.ai/artifact/QCWYgALb2AaUKuDmS4YqKL

## Tóm tắt

Techcamp nên định vị là **nơi học BA theo ngành, do người làm dự án chuyển đổi số thật dẫn dắt, bắt đầu từ ngân hàng**, thay vì cạnh tranh ở mảng BA cơ bản đã đông. Đây là bản v1 dựa trên nguồn công khai; các chỗ ghi **Giả định** cần khảo sát thực tế để xác nhận.

1. Lương BA tăng mạnh theo kinh nghiệm, từ 12,2 triệu (dưới 1 năm) lên 28 triệu (3–4 năm), nên người học thật ra mua khả năng vượt cửa vào nghề và rút ngắn quãng lương thấp.
2. Đối thủ chủ yếu bán BA cơ bản chuẩn IIBA kèm lời hứa việc làm; chỗ trống là BA theo ngành sâu và BA làm cùng AI.
3. Ngân hàng đang tuyển BA riêng cho khối ngân hàng số, và đã bắt đầu đào tạo AI cho nhân viên nghiệp vụ.
4. AI đang đổi cách làm BA chứ chưa thay BA: 69% BA thế giới thấy AI tác động tích cực, nhưng phần viết tài liệu đang bị AI làm thay.
5. Phân khúc đề xuất: người muốn làm BA ngân hàng là mũi nhọn doanh thu, người trái ngành là nguồn vào phễu qua cộng đồng 99,6 nghìn thành viên.

Việc cần làm tiếp: bạn đọc và bình luận theo góc nhìn của mình, duyệt bộ khảo sát 5 câu ở phần Giả định, rồi gửi dữ liệu ở phần cuối để làm bản v2.

## Đề cương nghiên cứu

Bản này là lần chạy đầu của agent Market Research, chỉ dùng nguồn thứ cấp công khai. Đây là nghiên cứu khám phá: nó đặt giả thuyết, còn khảo sát thực tế của bạn sẽ kiểm chứng.

| Mục | Nội dung |
| --- | --- |
| Câu hỏi chính | Techcamp nên định vị thế nào để được người học BA chọn và được AI nhắc tới? |
| Câu hỏi phụ | Thị trường nghề BA ở Việt Nam đang ra sao? Ai đang đào tạo BA, bán gì, giá bao nhiêu? Người học BA là ai, họ lo gì? |
| Quyết định phục vụ | Định vị lại Techcamp, chọn phân khúc ưu tiên, chọn chủ đề AEO và nội dung quý 1/2027 |
| Đối tượng | Người muốn vào nghề BA, BA đang đi làm muốn lên trình, BA ngành ngân hàng, doanh nghiệp và tổ chức cần đào tạo hoặc tư vấn |
| Phương pháp | Thứ cấp: báo cáo tuyển dụng và lương, tin tuyển dụng, website đối thủ, hồ sơ Techcamp |
| Không làm trong bản này | Khảo sát, phỏng vấn, số liệu nội bộ Techcamp |
| Ký hiệu độ tin cậy | **Cao**: nhiều nguồn độc lập. **Vừa**: một nguồn tốt. **Giả định**: suy luận, cần kiểm chứng |

## Thị trường nghề BA ở Việt Nam

Nghề BA trả lương tốt khi có kinh nghiệm, nhưng cửa vào nghề hẹp và lương khởi điểm thấp. Đây là mâu thuẫn trung tâm mà người học BA phải vượt qua, và cũng là chỗ Techcamp có thể đứng.

| Phát hiện | Bằng chứng | Độ tin cậy |
| --- | --- | --- |
| Lương BA tăng mạnh sau 3 năm | Lương trung vị BA: 12,2 triệu/tháng (dưới 1 năm), 14 triệu (1–2 năm), 28 triệu (3–4 năm), 37,4 triệu (5–8 năm), 41,35 triệu (trên 8 năm); khảo sát 1.839 người, năm 2025 ([ITviec 2025–2026](https://itviec.com/report/vietnam-it-salary-and-recruitment-market)) | Vừa |
| Bước nhảy khó nhất là từ 2 lên 3 năm kinh nghiệm | Lương gần gấp đôi giữa nhóm 1–2 năm và 3–4 năm (cùng nguồn) | Vừa |
| Tin tuyển BA không nhiều và tập trung ở công ty phần mềm | JobsGO ngày 14/12/2026 có 68 tin BA, phần lớn từ công ty phần mềm và outsourcing; mức lương ghi 7–40 triệu ([JobsGO](https://jobsgo.vn/viec-lam-business-analyst.html)) | Vừa (một trang tuyển dụng) |
| Ngân hàng tuyển BA riêng cho khối ngân hàng số | SHB, MB, GPBank đăng tin BA khối ngân hàng số, dữ liệu ([SHB](https://tuyendung.shb.com.vn/job/chuyen-vien-phan-tich-nghiep-vu-business-analyst-khoi-ngan-hang-so.35abb485.html), [MB qua ITviec](https://itviec.com/it-jobs/business-analyst-tieng-trung-khoi-cong-nghe-thong-tin-mb-bank-2044), [GPBank qua TopCV](https://www.topcv.vn/brand/gpbank/tuyen-dung/business-analyst-data-banking-j2148615.html)) | Vừa; chưa đếm được tổng số |
| Khu vực công đang đẩy mạnh số hóa theo Nghị quyết 57-NQ/TW | Dịch vụ công trực tuyến, VNeID, trung tâm điều hành đô thị thông minh ([VietnamPlus, 2/10/2026](https://www.vietnamplus.vn/nghi-quyet-57-dot-pha-chuyen-doi-nang-cap-toan-dien-quan-tri-so-va-kinh-te-so-post1139373.vnp)) | Cao về xu hướng; **Giả định** về việc nó tạo ra nhu cầu BA |
| AI đang đổi việc của BA, chưa thay thế BA | 69% BA thế giới nói AI đang tác động tích cực đến sự nghiệp (giảm từ 74% năm 2025); AI chủ yếu dùng để soạn thảo, tài liệu, lên ý tưởng (IIBA Global State of BA 2026, 2.120 người, dẫn lại qua [Masai](https://www.masaischool.com/blog/will-ai-replace-business-analysts/)). BA cần thêm kỹ năng AI, lập luận dữ liệu, quản trị thay đổi ([CIO, 7/8/2026](https://www.cio.com/article/4206393/how-ai-is-changing-the-business-analyst-role-for-the-better.html)) | Vừa (số liệu toàn cầu, không riêng Việt Nam) |
| Ngân hàng bắt đầu đào tạo AI cho nhân viên nghiệp vụ | Hiệp hội Ngân hàng mở khóa "Ứng dụng AI trong phân tích dữ liệu và tự động hóa báo cáo", 1–2 triệu/người, tháng 6/2026 ([VNBA](https://vnba.org.vn/vi/vnba/study/ung-dung-ai-trong-phan-tich-du-lieu-va-tu-dong-hoa-bao-cao-tai-ngan-hang-268.htm)) | Cao |

Ý nghĩa với Techcamp: người học không mua "kiến thức BA" mà mua khả năng vượt cửa vào nghề và rút ngắn quãng 1–3 năm lương thấp. Ngân hàng và khu vực công là hai mảng có nhu cầu nghiệp vụ sâu, đúng chỗ mạnh của CEO Techcamp (xuất thân FPT IS).

## Đối thủ

Hầu hết đơn vị đào tạo BA bán cùng một thứ: khóa BA cơ bản chuẩn IIBA, kèm lời hứa chứng chỉ hoặc việc làm. Chỗ còn trống là BA theo ngành sâu (ngân hàng, khu vực công) do người làm dự án thật dạy, và BA biết dùng AI.

| Đơn vị | Sản phẩm chính | Học phí | Thông điệp nổi bật | Nguồn |
| --- | --- | --- | --- | --- |
| BAC (TP.HCM) | BA cơ bản, nâng cao; BA cho ngân hàng, bảo hiểm; sắp có fintech | BA for Banking 3,9 triệu (4 buổi, 12 giờ) | Chuẩn IIBA, giảng viên từ ngân hàng, có dịch vụ giới thiệu việc | [ba.bacs.vn](https://ba.bacs.vn/), [bab.bacs.vn](https://bab.bacs.vn/) |
| COLE (Hà Nội) | IT Business Analyst thực chiến, hợp tác Trung tâm hướng nghiệp NEU | Không công bố trên trang NEU; 3,19 triệu theo một bài tổng hợp năm 2023 | "100% việc làm", "100% đậu IIBA", học lại miễn phí | [NEU, 9/2024](https://jobs.neu.edu.vn/posts/cung-cole-mo-khoa-su-nghiep-voi-nghe-business-analyst-202409191628) |
| FPT Software Academy | IT–BA Foundation, 2 tháng | 9,9 triệu (số liệu năm 2023) | Luyện chứng chỉ IIBA, thương hiệu FPT | [Topchuyengia, 11/2023](https://topchuyengia.vn/tu-van/hoc-business-analyst-o-dau) |
| MCI Academy | Applied BA in Software Development, 8 buổi | 8,5 triệu (số liệu năm 2023) | Ví dụ tài chính, ngân hàng | Cùng nguồn |
| MindX, FUNiX, Askany | BA cơ bản online hoặc kèm 1:1 | Không công bố | Giới thiệu việc, học linh hoạt, mentor | Cùng nguồn |
| Hiệp hội Ngân hàng (VNBA) | Khóa ngắn AI cho nhân viên ngân hàng | 1–2 triệu/ngày | Đào tạo nội bộ ngành | [VNBA](https://vnba.org.vn/vi/vnba/study/ung-dung-ai-trong-phan-tich-du-lieu-va-tu-dong-hoa-bao-cao-tai-ngan-hang-268.htm) |
| **Techcamp** | ITBA cơ bản; BA Bank Intensive (17 buổi, 2 tháng, tối đa 15 học viên, online buổi tối) | BA Bank 10,99 triệu (ưu đãi 9,891 triệu) | Cộng đồng "Tôi thử sức làm BA" 99,6 nghìn thành viên, workshop offline | [babank.techcamp.tech](https://babank.techcamp.tech) |

Nhận định:

- **Giá:** BA Bank của Techcamp đắt hơn khóa ngân hàng ngắn của BAC khoảng 2,8 lần nhưng dài hơn nhiều (17 buổi so với 4 buổi). Techcamp cần nói rõ học viên nhận được gì thêm, nếu không sẽ bị so bằng giá. Độ tin cậy: Vừa.
- **Lời hứa việc làm:** đối thủ dùng "100% việc làm". Techcamp không nên đua lời hứa này nếu không có số liệu học viên để chứng minh. **Giả định.**
- **Tài sản khó sao chép:** cộng đồng gần 100 nghìn người và kinh nghiệm dự án chuyển đổi số của CEO. Chưa thấy đối thủ nào trong danh sách có cả hai. **Giả định** (chưa kiểm hết đối thủ).
- **AI cho BA:** chưa thấy đơn vị đào tạo BA nào trong danh sách đặt AI làm thông điệp chính. **Giả định**, cần quét lại ở lần chạy tháng.

Học phí của FPT Software Academy, MCI, COLE lấy từ bài năm 2023 nên có thể đã đổi.

## Chân dung khách hàng

Bốn persona dưới đây là **giả định**, dựng từ số liệu thị trường, đối tượng mà đối thủ nhắm tới và sản phẩm hiện có của Techcamp. Chúng cần được xác nhận bằng khảo sát và phỏng vấn.

|  | P1. Người trái ngành muốn vào BA | P2. BA non tay muốn lên trình | P3. Người muốn làm BA ngân hàng | P4. Tổ chức cần đội BA (B2B, B2G) |
| --- | --- | --- | --- | --- |
| Là ai | 22–30 tuổi, học kinh tế, kế toán, ngoại ngữ hoặc đang làm sale, giao dịch viên, giáo viên; cả sinh viên năm cuối | BA 0–2 năm kinh nghiệm ở công ty phần mềm, lương khoảng 12–14 triệu | Dev, tester, BA phần mềm hoặc nhân viên nghiệp vụ ngân hàng muốn sang BA khối công nghệ ngân hàng | Trưởng phòng CNTT, chuyển đổi số ở ngân hàng, doanh nghiệp, cơ quan nhà nước |
| Muốn gì | Biết BA có hợp với mình không; có việc đầu tiên | Vượt mốc 3 năm, lương lên khoảng 28 triệu; thoát việc chỉ viết tài liệu | Hiểu nghiệp vụ ngân hàng để qua phỏng vấn và làm được dự án ngân hàng số | Đội ngũ viết yêu cầu đúng, dự án số hóa không trật |
| Nỗi lo | Học xong không ai tuyển vì không có kinh nghiệm; AI thay BA | Bị AI làm thay phần viết tài liệu; thiếu kiến thức ngành | Thuật ngữ và quy trình ngân hàng quá khác phần mềm thường | Chọn sai đơn vị, đào tạo không áp dụng được |
| Rào cản mua | Giá so với lương khởi điểm 12 triệu; không tin lời hứa việc làm | Thời gian buổi tối; ngờ học lại điều đã biết | Không chắc khóa học giúp qua vòng tuyển ngân hàng | Thủ tục mua sắm, cần hồ sơ năng lực, đơn vị có uy tín |
| Tìm thông tin ở đâu | Group Facebook, TikTok, Google, hỏi ChatGPT "trái ngành học BA được không" | LinkedIn, group chuyên môn, đồng nghiệp | Group BA, người quen đang làm ngân hàng, tin tuyển dụng | Quan hệ, hội thảo, giới thiệu, LinkedIn |
| Sản phẩm Techcamp hợp | Workshop miễn phí, ITBA cơ bản | BA Bank, khóa AI cho BA (chưa có) | BA Bank Intensive | Đào tạo doanh nghiệp, tư vấn chuyển đổi số |
| Căn cứ | Lương dưới 1 năm 12,2 triệu (ITviec); đối thủ nhắm sinh viên kinh tế, người trái ngành (COLE, BAC); cộng đồng tên "Tôi thử sức làm BA" | Bước lương 14 → 28 triệu (ITviec); BA dùng AI nhiều nhất cho soạn thảo (IIBA) | Ngân hàng tuyển BA ngân hàng số; BAC nhắm dev, tester chuyển nghề | Nghị quyết 57; VNBA mở khóa cho nhân viên ngân hàng |

Phân khúc nên ưu tiên (giả định): **P3 làm mũi nhọn, P1 làm nguồn vào phễu.** P3 sẵn sàng trả giá cao và khớp sản phẩm đắt nhất; P1 là số đông trong cộng đồng, nuôi bằng workshop và nội dung, rồi chuyển dần thành P2, P3. P4 là mảng doanh thu lớn nhưng chu kỳ bán dài, nên chạy song song qua quan hệ của CEO.

## Đề xuất định vị Techcamp

Đề xuất: **Techcamp là nơi đào tạo BA theo ngành, do người làm dự án chuyển đổi số thật dẫn dắt, bắt đầu từ ngân hàng.** Thay vì cạnh tranh ở mảng "BA cơ bản chuẩn IIBA" đã đông, Techcamp chiếm vị trí "BA hiểu nghiệp vụ ngành và biết dùng AI".

**Tuyên bố định vị (bản nháp):** Với người muốn làm BA ở ngân hàng và dự án chuyển đổi số, Techcamp là nơi học BA theo ngành giúp họ làm được việc của dự án thật ngay từ ngày đầu. Khác với các khóa BA cơ bản dạy chung, Techcamp dạy bằng nghiệp vụ ngành, tình huống dự án thật và cách làm BA cùng AI, dựa trên một cộng đồng gần 100 nghìn người làm và học BA.

### Bốn trụ cột

| Trụ cột | Ý nghĩa | Bằng chứng đã có | Bằng chứng còn thiếu |
| --- | --- | --- | --- |
| BA theo ngành | Ngân hàng trước, khu vực công sau | Khóa BA Bank Intensive; sự kiện "Giải mã nghề BA trong ngân hàng", "BA Banking 2026" | Giảng viên từng làm BA ngân hàng; học viên đã vào ngân hàng |
| Thực chiến từ dự án thật | Học bằng tình huống và tài liệu dự án, không chỉ lý thuyết | CEO xuất thân FPT IS; workshop "BAF Thực chiến #01"; lớp tối đa 15 người | Danh sách dự án CEO từng làm có thể công bố |
| BA làm cùng AI | Dạy BA dùng AI để làm nhanh và giữ phần việc mà AI không làm được | Workshop "Nhập môn Vibe Coding" | Khóa hoặc module AI cho BA; chưa có trên thị trường (giả định) |
| Cộng đồng lớn | Nơi người học BA hỏi đáp, tìm việc, gặp người đi trước | Group 99,6 nghìn thành viên | Số thành viên hoạt động, số người có việc BA nhờ cộng đồng |

### Thông điệp theo persona

| Persona | Thông điệp chính (nháp để thử) |
| --- | --- |
| P1. Trái ngành | "Thử sức làm BA trước khi bỏ tiền: biết mình hợp hay không sau một buổi workshop." |
| P2. BA non tay | "AI viết tài liệu nhanh hơn bạn. Hãy học phần việc mà ngân hàng trả lương gấp đôi." |
| P3. BA ngân hàng | "Hiểu nghiệp vụ ngân hàng như người trong nghề sau 2 tháng, học từ dự án ngân hàng số thật." |
| P4. Tổ chức | "Đội BA viết yêu cầu đúng ngay từ đầu, để dự án số hóa không phải làm lại." |

### Hai hướng khác đã cân nhắc

- **"Nơi vào nghề BA dễ nhất" (chỉ tập trung P1):** dễ bán số đông nhưng cạnh tranh trực tiếp với BAC, COLE, MindX bằng giá và lời hứa việc làm. Không khuyến nghị.
- **"Đơn vị tư vấn chuyển đổi số" (chỉ tập trung P4):** doanh thu mỗi hợp đồng lớn nhưng công ty mới thành lập khó có hồ sơ năng lực. Nên là hướng mở rộng sau khi đào tạo đã có uy tín.

### Liên kết với AEO

Định vị này khớp với 4 chủ đề AEO đã đề xuất: vào nghề BA 2027, BA ngân hàng, BA khu vực công, AI cho BA. Mục tiêu là khi người dùng hỏi AI "học BA ngân hàng ở đâu", Techcamp được nhắc tới.

## Giả định cần kiểm chứng

Tám giả định dưới đây quyết định định vị có đúng hay không. Mỗi dòng có cách kiểm tra rẻ nhất.

| # | Giả định | Cách kiểm chứng | Nếu sai thì đổi gì |
| --- | --- | --- | --- |
| G1 | Phần lớn thành viên group là người trái ngành hoặc sinh viên (P1) | Khảo sát 5 câu trong group: nghề hiện tại, số năm làm BA, ngành muốn vào | Đổi thông điệp phễu đầu |
| G2 | P3 (BA ngân hàng) sẵn sàng trả khoảng 10 triệu | Hỏi học viên BA Bank đã đăng ký vì sao chọn; hỏi người đã tư vấn mà không mua vì sao không mua | Đổi giá hoặc gói khóa |
| G3 | Nỗi lo số 1 của người học là "học xong không xin được việc" | Phỏng vấn sâu 5–8 người; đọc lại 50 bài hỏi đáp gần nhất trong group | Đổi thông điệp chính |
| G4 | Người học lo AI thay thế BA và muốn học BA dùng AI | Câu hỏi trong khảo sát; đăng thử 1 bài về chủ đề này và so tương tác | Bỏ hoặc giảm trụ cột AI |
| G5 | Chưa đơn vị nào chiếm vị trí "BA làm cùng AI" | Agent quét lại đối thủ ở lần chạy tháng | Tìm góc khác biệt khác |
| G6 | Khu vực công đang cần BA nhờ Nghị quyết 57 | Hỏi CEO về dự án và đầu mối đã có; xem tin tuyển BA của các đơn vị làm dự án công | Lùi mảng khu vực công ra sau |
| G7 | Người học tin đơn vị có giảng viên làm dự án thật hơn đơn vị có chứng chỉ IIBA | Thử hai mẫu quảng cáo hoặc hai tiêu đề bài viết, so lượt đăng ký | Thêm yếu tố chứng chỉ vào thông điệp |
| G8 | Workshop miễn phí là cửa vào chính dẫn đến mua khóa | So danh sách dự workshop với danh sách học viên | Đổi phễu |

**Bộ câu hỏi khảo sát ngắn để đăng trong group (nháp, cần bạn duyệt trước khi đăng):**

1. Bạn đang làm nghề gì? (sinh viên / trái ngành / dev, tester / BA dưới 2 năm / BA trên 2 năm / khác)
2. Bạn muốn làm BA trong ngành nào? (ngân hàng, tài chính / phần mềm / khu vực công / chưa biết)
3. Điều bạn lo nhất khi theo nghề BA là gì? (chọn 1)
4. Bạn nghĩ AI sẽ ảnh hưởng thế nào đến nghề BA? (thay thế / thay đổi cách làm / không ảnh hưởng / không biết)
5. Khi chọn khóa học BA, bạn tin điều gì nhất? (giảng viên làm dự án thật / chứng chỉ quốc tế / cam kết việc làm / học phí thấp / lời khuyên của người quen)

Nên nói rõ mục đích khảo sát, không thu thông tin cá nhân, và công bố lại kết quả cho cộng đồng để cảm ơn.

## Dữ liệu bạn nên cung cấp cho bản v2

Bạn không cần cung cấp thêm kiến thức marketing chung: khung nghiên cứu, persona và định vị đã có sẵn trong agent. Thứ làm bản sau tốt hơn là dữ liệu thật của Techcamp và góc nhìn của bạn, xếp theo mức độ quan trọng.

| Ưu tiên | Dữ liệu | Dùng để kiểm chứng | Dạng gửi |
| --- | --- | --- | --- |
| 1 | Danh sách học viên đã học (ẩn tên): nghề trước khi học, tuổi, khóa, học phí, kết quả sau học | G1, G2, G8; bằng chứng cho trụ cột | File Excel |
| 1 | Ghi chú cuộc gọi tư vấn: khách hỏi gì, vì sao không mua | G2, G3; danh sách phản đối khi bán | Ghi chú, ảnh chụp tin nhắn đã ẩn tên |
| 1 | Kết quả khảo sát 5 câu ở trên (sau khi bạn đăng) | G1, G3, G4, G7 | File xuất từ Google Forms |
| 2 | Danh sách đăng ký các workshop đã tổ chức và số người đến thật | G8; phễu | File Excel |
| 2 | 20–30 bài đăng hoặc câu hỏi tiêu biểu trong group, kèm số tương tác | G3, G4; ngôn ngữ của khách hàng | Ảnh chụp hoặc chép lại |
| 2 | Số liệu fanpage và group (thành viên hoạt động, nguồn thành viên mới) | Quy mô thật của cộng đồng | Ảnh chụp mục Thông tin chi tiết |
| 2 | Tiểu sử giảng viên và các dự án CEO có thể công bố | Bằng chứng trụ cột "thực chiến" | Văn bản |
| 3 | Doanh thu theo khóa và theo tháng (nếu được chia sẻ) | Phân khúc nào đáng ưu tiên | Số tổng, không cần chi tiết |
| 3 | Các khách doanh nghiệp, cơ quan đã làm việc hoặc đang tiếp cận | G6; mảng P4 | Danh sách ngắn |
| 3 | Đối thủ bạn hay gặp nhất khi khách so sánh | Thu hẹp bảng đối thủ | Tên và link |

**Về góc nhìn của bạn (taste):** sau khi đọc, bạn chỉ cần đánh dấu hoặc bình luận ngay trong tài liệu: persona nào sai với thực tế bạn gặp, thông điệp nào "không phải chất Techcamp", trụ cột nào bạn muốn bỏ. Agent sẽ ghi lại những nhận xét đó thành quy tắc cho các lần chạy sau.

Phiếu bổ sung thông tin 41 câu đã gửi trước đó ([Phiếu bổ sung thông tin Techcamp](https://claude.ai/artifact/XfaBd41djRmjypePNJ3N6g)) vẫn dùng được; phần A (định vị) và B (sản phẩm, giá) là quan trọng nhất cho bản v2.

## Nguồn

Các trang đã mở và đọc ngày 14/12/2026:

- [ITviec: Vietnam IT Salary & Recruitment Market Report 2025–2026](https://itviec.com/report/vietnam-it-salary-and-recruitment-market)
- [JobsGO: Việc làm Business Analyst](https://jobsgo.vn/viec-lam-business-analyst.html)
- [SHB: tin tuyển BA khối ngân hàng số](https://tuyendung.shb.com.vn/job/chuyen-vien-phan-tich-nghiep-vu-business-analyst-khoi-ngan-hang-so.35abb485.html)
- [VietnamPlus: Nghị quyết 57 đột phá chuyển đổi](https://www.vietnamplus.vn/nghi-quyet-57-dot-pha-chuyen-doi-nang-cap-toan-dien-quan-tri-so-va-kinh-te-so-post1139373.vnp)
- [Masai: Will AI replace business analysts? (dẫn IIBA Global State of BA 2026)](https://www.masaischool.com/blog/will-ai-replace-business-analysts/)
- [CIO: How AI is changing the business analyst role](https://www.cio.com/article/4206393/how-ai-is-changing-the-business-analyst-role-for-the-better.html)
- [VNBA: Ứng dụng AI trong phân tích dữ liệu tại ngân hàng](https://vnba.org.vn/vi/vnba/study/ung-dung-ai-trong-phan-tich-du-lieu-va-tu-dong-hoa-bao-cao-tai-ngan-hang-268.htm)
- [BAC: Khóa học BA](https://ba.bacs.vn/) và [BA for Banking](https://bab.bacs.vn/)
- [NEU: COLE – Mở khóa sự nghiệp với nghề BA](https://jobs.neu.edu.vn/posts/cung-cole-mo-khoa-su-nghiep-voi-nghe-business-analyst-202409191628)
- [Topchuyengia: Học Business Analyst ở đâu (11/2023)](https://topchuyengia.vn/tu-van/hoc-business-analyst-o-dau)
- [Phrase: Market research guide](https://phrase.com/blog/posts/market-research/) (phương pháp)
- Hồ sơ Techcamp nội bộ: [trang tóm tắt](https://claude.ai/artifact/Amn6K9XQrXtxLu91y5XJg8)
