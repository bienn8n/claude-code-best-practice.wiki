Welcome to the claude-code-best-practice wiki!

Tổng hợp bí kíp làm chủ Claude Code (Best Practices)
​Claude Code là một "Agentic Engineering Tool" (Công cụ kỹ thuật dạng tác nhân). Để tận dụng tối đa sức mạnh của nó, cộng đồng đã đúc kết bộ quy tắc giúp Claude trở nên "hoàn hảo" hơn trong việc lập trình.
​1. Core Concepts:
​Để dùng Claude Code hiệu quả, bạn cần hiểu cấu trúc hệ thống của nó:
. ​Commands (.claude/commands/): Các điểm kích hoạt (entry-point) cho workflow. Bạn có thể gọi nhanh bằng /tên-lệnh.
. ​Sub-Agents (.claude/agents/): Các "đệ tử" chuyên biệt. Mỗi agent có tên, màu sắc, bộ công cụ (tools) và quyền hạn riêng.
. ​Skills (.claude/skills/): Các kiến thức hoặc luồng công việc có thể tái sử dụng, giúp Claude học thêm kỹ năng mới khi cần.
. ​Hooks (.claude/hooks/): Các kịch bản chạy tự động bên ngoài vòng lặp của agent dựa trên các sự kiện cụ thể.
. ​MCP Servers: Kết nối Claude với các công cụ bên ngoài, cơ sở dữ liệu hoặc API.
​Memory: Sử dụng file CLAUDE.md để lưu trữ ngữ cảnh dự án lâu dài.
​2. Workflows:
​Luồng làm việc giúp tăng năng suất:
. ​RPI (Research - Plan - Implement): Luôn yêu cầu Claude Nghiên cứu -> Lập kế hoạch -> rồi mới Thực thi. Tránh để Claude nhảy vào code ngay lập tức.
. ​Ralph Wiggum Loop: Sử dụng plugin này cho các tác vụ chạy tự động dài hơi, giúp Claude tự lặp lại cho đến khi hoàn thành công việc.
. ​Chế độ Plan Mode: Luôn bắt đầu với /plan để thống nhất hướng giải quyết trước khi chuyển sang thực hiện.
​3. Tips & Tricks:
​Quản lý ngữ cảnh (Context)
. ​Giới hạn CLAUDE.md: Không nên để file này vượt quá 150 dòng để tránh làm nhiễu bộ nhớ của AI.
. ​Sử dụng /compact: Khi phiên làm việc quá dài (chiếm >50% ngữ cảnh), hãy dùng lệnh này để tóm tắt lại, giúp tiết kiệm chi phí và tăng độ chính xác.
. ​Chia nhỏ Agent: Thay vì dùng một Agent chung cho tất cả, hãy tạo các Sub-agent cho từng tính năng (ví dụ: backend-agent, ui-agent).
​Kỹ thuật và công cụ
. ​Commit thường xuyên: Hãy yêu cầu Claude commit ngay sau khi hoàn thành một tác vụ nhỏ.
. ​Sử dụng iTerm: Thay vì dùng terminal tích hợp trong IDE (như VS Code) để tránh các lỗi treo/crash.
. ​Voice Prompting: Sử dụng các công cụ như Wispr Flow để ra lệnh bằng giọng nói, giúp tăng tốc độ làm việc lên gấp nhiều lần.
. ​Wildcard Permissions: Sử dụng cú pháp như Bash(npm run *) trong phần quyền hạn để giảm bớt các câu hỏi xác nhận phiền phức từ hệ thống.
​Debugging
 . Lệnh /doctor: Dùng để chẩn đoán lỗi hệ thống.
. ​Chạy Terminal ngầm: Yêu cầu Claude chạy terminal như một background task để nó có thể theo dõi log liên tục trong khi đang sửa code.
  ​Cung cấp Screenshot: Nếu gặp lỗi giao diện, đừng ngần ngại gửi ảnh chụp màn hình để Claude "nhìn" thấy vấn đề.
​
​Tránh "Agent Dumb Zone": Khi ngữ cảnh quá đầy, Claude bắt đầu trở nên "ngu ngơ". Lúc này bắt buộc phải /compact hoặc khởi động lại session mới. Chia dự án lớn thành các nhiệm vụ cực nhỏ (atomic tasks) giúp AI xử lý ổn định hơn.
​Claude Code là một công cụ mạnh mẽ nhưng cần "kỷ luật" trong cách ra lệnh và quản lý file cấu hình.