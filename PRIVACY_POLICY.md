Chính sách quyền riêng tư - N-Helper

Phiên bản: 1.2.0 Ngày hiệu lực: 29/12/2026 Email liên hệ: kennyd.vapgroup@gmail.com

1. Cam kết không thu thập dữ liệu người dùng

N-Helper là tiện ích mở rộng hỗ trợ ôn tập cục bộ trên elearning.neu.edu.vn. Tiện ích không thu thập, không lưu trữ trên máy chủ bên ngoài và không truyền tải bất kỳ thông tin nhận dạng cá nhân nào, bao gồm:

Họ tên, mã sinh viên, email, tài khoản đăng nhập.
Mật khẩu, cookie, phiên đăng nhập.
Điểm số, lịch sử truy cập hoặc lịch sử làm bài cá nhân.
Quảng cáo, mã theo dõi (analytics/telemetry).
2. Dữ liệu lưu cục bộ trên thiết bị

Toàn bộ dữ liệu dưới đây chỉ nằm trong bộ nhớ trình duyệt (chrome.storage.local và IndexedDB) trên thiết bị của người dùng:

Kho câu hỏi và đáp án ôn tập (tải an toàn từ máy chủ sau khi thiết bị được duyệt), cùng các câu hỏi người dùng tự học từ trang xem lại bài (review.php).
Trạng thái đánh dấu thảo luận diễn đàn đã phúc đáp (chỉ lưu mã bài thảo luận cục bộ, không lưu danh tính người dùng).
Mã thiết bị ngẫu nhiên, trạng thái duyệt quyền sử dụng, tùy chọn cài đặt giao diện và trạng thái xác nhận điều khoản.
Google Gemini API Key cá nhân (chỉ khi người dùng tự thêm vào tiện ích).
3. Xác thực quyền sử dụng & Bảo vệ kho dữ liệu

Để hạn chế phát tán trái phép kho câu hỏi ôn tập, N-Helper yêu cầu duyệt thiết bị hoặc nhập mã kích hoạt trước khi mở tính năng và tải kho dữ liệu về máy:

Khi gửi yêu cầu duyệt hoặc kiểm tra trạng thái, tiện ích chỉ gửi deviceId (UUID ngẫu nhiên cục bộ, được băm SHA-256 kèm salt phía máy chủ thành mã thiết bị ẩn danh dạng NH-XXXX-XXXX), lời nhắn ngắn tùy chọn do người dùng tự nhập và mã kích hoạt dự phòng (nếu dùng).
Tuyệt đối không thu thập hoặc gửi họ tên tài khoản trường, mã sinh viên, mật khẩu, cookie, điểm số, lịch sử học tập hay địa chỉ IP.
Kho đáp án chỉ được cấp qua HTTPS cho thiết bị đã được quản trị viên duyệt. Nếu thiết bị bị khóa hoặc hết hạn, quyền truy cập bị thu hồi và kho đáp án cục bộ được dọn sạch khi kiểm tra lại.
4. Đồng bộ cộng đồng ẩn danh (tùy chọn - mặc định TẮT)

Khi người dùng chủ động bật công tắc Đồng bộ cộng đồng ẩn danh và cấu hình máy chủ Cloudflare Workers:

Chỉ gửi { deviceId (UUID ngẫu nhiên cục bộ), items: [{ subject, question, answer, isCorrect }] } qua HTTPS kèm mã phiên truy cập đã được duyệt.
Không gửi, không lưu họ tên, mã sinh viên, cookie, email, User-Agent hay địa chỉ IP.
Máy chủ băm SHA-256 kèm salt cho deviceId và áp dụng cơ chế biểu quyết tối thiểu 3 thiết bị độc lập giống nhau mới duyệt câu hỏi vào kho chung.
Người dùng có thể tắt tính năng này bất cứ lúc nào trong tab Tổng quan.
5. Sử dụng Google Gemini API (tùy chọn)

Khi người dùng chủ động nhập Gemini API Key cá nhân và bật tính năng Trợ lý AI:

Tiện ích gửi trực tiếp nội dung câu hỏi hoặc chủ đề thảo luận đang mở tới điểm cuối chính thức https://generativelanguage.googleapis.com bằng HTTPS và header x-goog-api-key.
Không gửi qua bất kỳ máy chủ trung gian nào của nhà phát triển.
API Key được quản lý theo cơ chế ẩn hoàn toàn trên giao diện (chỉ hiển thị 4 ký tự cuối để phân biệt) và không được trả ngược về trang web.
Lưu ý quan trọng về Gemini Free Tier: Nếu người dùng dùng API Key miễn phí của Google AI Studio, nội dung gửi qua API có thể được Google sử dụng để cải thiện dịch vụ theo điều khoản của Google. Người dùng không nên gửi thông tin cá nhân hoặc dữ liệu nhạy cảm.
6. Cách xóa toàn bộ dữ liệu
Xóa API Key: Mở tiện ích, vào tab Trợ lý AI và nhấn nút Xóa hoặc Xóa tất cả.
Xóa toàn bộ dữ liệu cục bộ: Gỡ cài đặt N-Helper khỏi Microsoft Edge để trình duyệt xóa sạch dữ liệu trong chrome.storage.local và IndexedDB.
7. Miễn trừ trách nhiệm & Tuân thủ pháp luật
N-Helper là công cụ hỗ trợ học tập cá nhân, không phải sản phẩm chính thức và không liên kết với Trường Đại học Kinh tế Quốc dân (NEU).
Mọi đáp án trong kho dữ liệu và gợi ý từ AI chỉ mang tính tham khảo. Người dùng tự chịu trách nhiệm kiểm chứng kiến thức và tuân thủ quy chế đào tạo cũng như pháp luật Việt Nam (Luật An ninh mạng 24/2018/QH14, Luật An toàn thông tin mạng 86/2015/QH13, Nghị định 13/2023/NĐ-CP, Luật Sở hữu trí tuệ).
8. Liên hệ

Mọi câu hỏi về quyền riêng tư, báo lỗi hoặc yêu cầu gỡ bỏ nội dung học liệu, vui lòng liên hệ: kennyd.vapgroup@gmail.com

English Summary (for Microsoft Edge Add-ons Review)

Effective Date: December 29, 2026 | Contact: kennyd.vapgroup@gmail.com

N-Helper is a local-first study assistant extension exclusively for elearning.neu.edu.vn.

No Data Collection: N-Helper does not collect, sell, or transmit personally identifiable information (name, student ID, password, cookies, grades, or browsing history) to the developer or any third-party analytics/ad service.
Access Approval & Protected Study Bank: To prevent unauthorized redistribution, N-Helper verifies access with the developer's Cloudflare Worker using only a random local deviceId (hashed with SHA-256 + salt server-side into an anonymous NH-XXXX-XXXX code), an optional user-typed note, and an optional backup license code. The study bank is NOT bundled inside the extension package; it is downloaded over HTTPS only after approval and stored locally in IndexedDB. If access is revoked or expires, the local study bank is cleared upon re-check.
Optional User-Provided AI (BYOK): Only when a user manually adds their own Google Gemini API key and enables AI features does the extension send the current question or forum prompt directly over HTTPS (x-goog-api-key header) to https://generativelanguage.googleapis.com. No developer proxy server is involved. API keys are stored write-only locally (masked on UI, never exposed to webpage scripts).
Optional Anonymous Community Sync (OFF by default): When a user explicitly opts in and supplies a Cloudflare Worker URL, only { randomDeviceUUID, [{ subject, question, answer, isCorrect }] } is exchanged over HTTPS. No names, student IDs, cookies, or IP addresses are collected or stored. The server hashes deviceId with SHA-256 + salt and requires at least 3 distinct devices to agree before promoting any answer to the shared pool.
Data Deletion: Users can remove saved API keys inside the extension popup under the AI tab, or uninstall the extension to remove all local storage and IndexedDB data.
Disclaimer: N-Helper is an independent study tool not affiliated with National Economics University (NEU). Users are responsible for verifying content and complying with applicable laws and academic regulations.
