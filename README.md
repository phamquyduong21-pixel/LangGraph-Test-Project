# AI Multi-Agent Project Management System

Hệ thống đa tác nhân (Multi-Agent) hỗ trợ lập kế hoạch và giám sát dự án xây dựng phần mềm, sử dụng LangGraph và LangChain.

## 🚀 Công nghệ sử dụng
- **Ngôn ngữ:** Python 3.x
- **Orchestration:** LangGraph & LangChain
- **LLM:** OpenAI (GPT-4o / GPT-3.5-turbo)
- **Database:** PostgreSQL với tiện ích mở rộng `pgvector`
- **Embedding:** OpenAI `text-embedding-3-large`

## 📂 Cấu trúc thư mục
- `src/`: Mã nguồn chính của ứng dụng.
  - `agents/`: Định nghĩa các Agent (Master, Planner, Critic).
  - `database/`: Quản lý kết nối và khởi tạo database.
  - `memory/`: Quản lý bộ nhớ ngắn hạn (STM) và dài hạn (LTM).
  - `tools/`: Các công cụ bổ trợ (gọi API, truy vấn dữ liệu).
- `data/`: Lưu trữ các file tài liệu đầu vào (PDF, Docx, Excel).
- `.env`: Cấu hình các biến môi trường (API Key, Database URL).
- `requirement.txt`: Danh sách các thư viện cần thiết.

## 🛠️ Cài đặt

1. **Cài đặt thư viện:**
   ```bash
   pip install -r requirement.txt
   