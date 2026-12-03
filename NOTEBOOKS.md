# Kiến thức AWS theo domain: lưu trên Gemini Notebook

Kể từ 03/12/2026, các file kiến thức theo domain (thư mục `notes` và `troubleshooting` của domain 01 đến 10) **không còn lưu trong repo này**. Toàn bộ đã được đẩy lên Gemini Notebook (trước đây là NotebookLM), mỗi domain một notebook. Kiến thức mới sẽ được lưu trực tiếp trên Notebook.

Thư mục domain `01_Compute` đến `10_Cost_Governance` đã bị xóa khỏi repo, gồm cả các thư mục con `diagrams`, `practice`, `quizzes`, `capture` và `note-visual`. Muốn xem lại nội dung cũ, dùng lịch sử git (commit trước commit xóa).

## Danh sách notebook

| Domain | Notebook | Số nguồn | Liên kết |
|---|---|---|---|
| 01 | 01 Compute | 4 | [Mở](https://notebook.google.com/notebook/522d17ae-8947-4679-a4bf-0f8d9fe84d02) |
| 02 | 02 Storage | 2 | [Mở](https://notebook.google.com/notebook/86268680-3d9f-41ae-91e0-eb1805645ad0) |
| 03 | 03 Database | 7 | [Mở](https://notebook.google.com/notebook/0b19c015-4498-4406-8503-7a56afa44836) |
| 04 | 04 Networking | 15 | [Mở](https://notebook.google.com/notebook/eae2a0a5-5197-4cde-b881-a11d43f2e25a) |
| 05 | 05 Security Identity | 6 | [Mở](https://notebook.google.com/notebook/fd55a803-e5be-4901-b882-da5427c0a151) |
| 06 | 06 AI ML | 4 | [Mở](https://notebook.google.com/notebook/8452b68e-6e68-45db-94fb-9818800954c2) |
| 07 | 07 Data Engineering | 2 | [Mở](https://notebook.google.com/notebook/3c7b1bb6-b17b-4e40-8934-435da554d608) |
| 08 | 08 Serverless IaC | 5 | [Mở](https://notebook.google.com/notebook/cd9ef582-da74-413d-b713-42c4032ceeb5) |
| 09 | 09 Observability Operations | 11 | [Mở](https://notebook.google.com/notebook/eca2914a-f6ae-4b1b-b6b0-03ba15d016f3) |
| 10 | 10 Cost Governance | 8 | [Mở](https://notebook.google.com/notebook/e5fce8c9-9671-4d7e-9ed7-d4469ac43922) |

Tổng cộng 64 nguồn, khớp với 64 file `.md` trong `notes` và `troubleshooting` đã đẩy lên (đối chiếu ngày 03/12/2026).

## Ghi chú

- Tên notebook lấy theo tên thư mục domain, bỏ dấu gạch dưới.
- Mỗi nguồn là một file `.md` gốc, giữ nguyên tên file.
- Có thể thao tác qua MCP `gemini-notebook-mcp` (cài bằng `notebooklm-mcp-cli`) từ Claude Code, Codex hoặc Antigravity.
