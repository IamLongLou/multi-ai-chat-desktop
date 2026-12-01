# Ban tham mưu AI — ghi nhận thảo luận

> **Trạng thái:** Bản ghi thảo luận, chưa phải đặc tả được phê duyệt. Product Owner (PO) là người quyết định phạm vi, nội dung và thời điểm triển khai.
>
> **Cập nhật:** 2026-12-01

## Mục tiêu

PO muốn giảm thời gian chuyển nội dung thủ công giữa cuộc trao đổi với trợ lý trong IntelliJ/Junie, NotebookLM và các AI đang đăng nhập qua website. Công cụ đóng vai trò điều phối và chuyển thư; không tự quyết định thay PO. Mục tiêu là tham vấn có nghiên cứu nguồn, phản biện lần lượt và có thể lặp lại cho đến khi PO thấy đủ.

## Luồng mong muốn

1. PO nêu vấn đề và cùng trợ lý trong IntelliJ/Junie làm rõ câu hỏi, phạm vi và điều cần xác minh.
2. Khi PO xác nhận đã sẵn sàng, trợ lý soạn prompt nghiên cứu cho NotebookLM. Công cụ không tự suy đoán từ cuộc hội thoại rằng đã đến lúc gửi prompt.
3. NotebookLM tìm kiếm/tổng hợp tài liệu và nguồn. Ban đầu PO có thể gửi prompt và đưa kết quả về công cụ theo cách thủ công.
4. Công cụ lưu nguyên kết quả và trích dẫn; PO xem xét, chỉnh sửa hoặc duyệt gói nghiên cứu trước khi dùng làm bối cảnh chung.
5. Các AI trong hội đồng nhận câu hỏi, gói nghiên cứu đã duyệt và các ý kiến trước đó theo thứ tự. Thành viên sau có thể bổ sung hoặc phản biện; lượt cuối tổng hợp kết luận và bất đồng.
6. Công cụ lưu kết quả để PO đưa lại cho trợ lý trong IntelliJ/Junie. PO và trợ lý tiếp tục phân tích; nếu PO chưa hài lòng, có thể sửa câu hỏi/gói nghiên cứu và chạy vòng tiếp theo.

NotebookLM được định hướng là **bước nghiên cứu nguồn**, không phải thành viên tranh luận. Kết quả của NotebookLM cũng cần được đối chiếu với nguồn gốc, không mặc nhiên xem là đúng. Kết luận của hội đồng chỉ có tính tham khảo; PO giữ quyền quyết định cuối cùng.

## Vướng mắc kỹ thuật đã nhận diện

### Ranh giới với cuộc trò chuyện IntelliJ/Junie

- Ứng dụng desktop hoặc tiến trình PowerShell thông thường không thể biết đáng tin cậy khi nào PO và trợ lý đã chốt vấn đề, cũng không nên dò nội dung cửa sổ chat hay clipboard để suy đoán.
- Ứng dụng hội đồng cũng không thể tự chèn kết quả vào đúng cuộc trò chuyện đang mở nếu IDE/agent không cung cấp giao diện tích hợp được hỗ trợ.
- MCP có thể là cầu nối để trợ lý gọi các thao tác có chủ đích (ví dụ tạo hồ sơ tham vấn, gửi gói nghiên cứu, lấy kết quả), nếu môi trường Junie/IntelliJ hỗ trợ cấu hình server. MCP tự nó không đọc toàn bộ hội thoại, không tự quyết định lúc bắt đầu và không tự chèn tin nhắn vào chat.

### NotebookLM

- Tự động hóa giao diện, đăng nhập, chọn notebook, gửi câu hỏi và đọc câu trả lời có thể dễ hỏng khi giao diện hoặc giới hạn dịch vụ thay đổi.
- Một số thư viện/cầu nối cộng đồng có thể dựa trên giao diện không chính thức; cần đánh giá độ ổn định, điều khoản và rủi ro trước khi phụ thuộc vào chúng.
- Vì vậy, phương án ban đầu ít rủi ro là gửi prompt và nhập kết quả bán tự động, đồng thời giữ nguyên trích dẫn và có bước PO duyệt.

### Hội đồng và bàn giao kết quả

- Source hiện tại có workflow tuần tự và điều khiển các dịch vụ AI qua WebView/adapter giao diện; đây là nền có thể tận dụng, nhưng không đồng nghĩa đã có cầu nối với chat IntelliJ hoặc NotebookLM.
- Cần lưu dữ liệu theo từng lượt tham vấn có mã riêng, bao gồm yêu cầu, prompt nghiên cứu, kết quả nghiên cứu, trạng thái duyệt, transcript hội đồng và kết luận cuối.
- Khi workflow kết thúc, ứng dụng cần cung cấp trạng thái hoàn tất có cấu trúc và cách bàn giao dễ đọc (ví dụ `final.md` cùng transcript), thay vì chỉ dựa vào trạng thái dạng chữ.
- Lỗi ở một thành viên cần được ghi nhận rõ; không âm thầm coi một kết luận thiếu lượt là kết quả hoàn tất.

## Hướng MVP được đề xuất để thảo luận

1. Tiếp tục dùng ứng dụng hiện tại làm bộ điều phối thay vì viết một tiến trình PowerShell riêng làm trung tâm.
2. Tạo hồ sơ tham vấn và prompt NotebookLM; để PO gửi prompt thủ công.
3. Cho phép PO nhập kết quả NotebookLM, giữ nguồn dẫn và duyệt trước khi bắt đầu hội đồng.
4. Chạy hội đồng lần lượt bằng các tài khoản website đang được hỗ trợ; mỗi lượt nhận bối cảnh chung cùng ý kiến đã có.
5. Lưu transcript và kết luận thành Markdown để PO mở trong IDE hoặc yêu cầu trợ lý đọc lại.
6. Chỉ xem xét MCP hoặc tự động hóa NotebookLM sau khi MVP chứng minh được giá trị và đã xác nhận khả năng hỗ trợ trong môi trường thực tế.

PowerShell có thể là tiện ích phụ để mở/chạy tác vụ, nhưng không phù hợp làm thành phần tự quan sát chat IntelliJ. Việc chuyển kết quả về chat có thể vẫn cần một thao tác chủ động của PO hoặc tích hợp IDE được hỗ trợ.

## Các quyết định còn bỏ ngỏ

- Danh sách thành viên, thứ tự, vai trò và cách cấu hình lượt tổng hợp cuối.
- Gói NotebookLM cần có cấu trúc/độ dài nào; PO duyệt bằng giao diện nào; nhập bằng dán văn bản hay tệp.
- Mô hình lưu hồ sơ, vị trí lưu, vòng đời dữ liệu và cách xử lý thông tin nhạy cảm.
- Cách thể hiện lỗi, thử lại, hủy và chạy lại một lượt mà không làm mất transcript.
- Junie/IntelliJ trong môi trường sử dụng có hỗ trợ MCP phù hợp hay không.
- Có cần spike riêng để đánh giá khả năng dùng NotebookLM tự động hay tiếp tục bán tự động.
- Thay đổi này có được PO chấp thuận thành phạm vi của nhánh/sản phẩm hiện tại hay chỉ là hướng nghiên cứu.

## Ranh giới của bản ghi

Đây là bản tổng hợp cuộc thảo luận để tiếp tục thiết kế, không phải yêu cầu đã chốt để triển khai. Chưa có quyết định rằng phải thêm provider, tự động hóa NotebookLM, xây MCP server hay thay đổi phạm vi phát hành. Mọi bước triển khai cần được PO xác nhận riêng.