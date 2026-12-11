# Quốc Thế

> Kho mã của **nguyenquocthexd11061990-cmd**, mới được khởi tạo và đang ở giai đoạn chuẩn bị.

## Giới thiệu

Đây là kho chứa dự án cá nhân **Quốc Thế**. Hiện kho mới có phần cấu hình môi trường làm việc. Mã nguồn và tài liệu sẽ được bổ sung dần.

<!-- TODO: Mô tả ngắn dự án: mục tiêu, vấn đề cần giải quyết, đối tượng sử dụng. -->

## Môi trường làm việc: Agent Office

Dự án được thiết lập để làm việc với **Agent Office**, một "văn phòng" nơi các AI coding agent (Claude, Codex, Cursor, Grok, OpenCode, …) ngồi tại các bàn làm việc. Mỗi agent thường làm trên git worktree và nhánh riêng, nhận việc từ hàng đợi rồi mở pull request.

Thư mục `.agent-office/` chứa:

| Đường dẫn | Mô tả |
| --- | --- |
| `queue.json` | Hàng đợi công việc giao cho các agent (số agent chạy đồng thời tối đa: `maxWorkers`) |
| `workers.json` | Danh sách agent đang làm việc và trạng thái của từng agent |
| `agent-office-mcp.json` | Cấu hình MCP server `agent-office` để agent quản lý đồng nghiệp |
| `claude-hooks.json`, `hook.cjs`, `agent-office-*-hook.*` | Hook tích hợp cho từng công cụ agent |
| `bin/office-queue`, `bin/office-workers` | Lệnh dòng lệnh để xem/quản lý hàng đợi và các agent |
| `scrollback/` | Nhật ký đầu ra terminal của các phiên làm việc |

> **Lưu ý:** Các file trong `.agent-office/` chứa đường dẫn máy cục bộ và token phiên. Nên cân nhắc thêm thư mục này vào `.gitignore` trước khi đẩy lên GitHub.

## Cấu trúc thư mục

```
.
├── .agent-office/   # Cấu hình Agent Office (xem bảng trên)
└── README.md
```

<!-- TODO: Cập nhật khi thêm mã nguồn. -->

## Bắt đầu

```bash
git clone https://github.com/nguyenquocthexd11061990-cmd/-Qu-c-Th-.git
cd -Qu-c-Th-
```

<!-- TODO: Bổ sung yêu cầu hệ thống, cách cài đặt và cách chạy dự án. -->

## Đóng góp

1. Tạo nhánh mới từ `main`.
2. Commit thay đổi với thông điệp rõ ràng.
3. Mở pull request để được review.

## Tác giả

**Nguyễn Quốc Thế** · GitHub: [nguyenquocthexd11061990-cmd](https://github.com/nguyenquocthexd11061990-cmd)
