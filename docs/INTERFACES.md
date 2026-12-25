# Interfaces

## External interfaces

| Đối tác | Chiều | Mục đích |
| --- | --- | --- |
| ST-LINK (SWD) | đọc, và ghi khi nạp | đọc biến, nạp firmware |
| Cổng log serial (VCP) | vào | log của board |
| STM32_Programmer_CLI | gọi tiến trình | lệnh đọc và nạp |
| Claude (Agent SDK) | ra | khung chat |
| File ELF của repo firmware | vào | địa chỉ và kiểu biến |

## Protocols

HTTP và WebSocket giữa UI và daemon; SWD qua pyOCD; serial cho log. Chat Claude gửi dữ liệu đo ra dịch vụ bên ngoài khi người dùng dùng khung chat.

## Ports and addresses

Daemon chỉ nghe `127.0.0.1`, cổng mặc định 8765 (dev server của UI: 5173). Log serial 115200 baud.

## Data formats

`targets.yaml` (YAML) mô tả board; `sessions/` chứa phiên đo và `flash_log.jsonl`, cài đặt ở `sessions/settings.json`. Bản cài đặt lưu trong `%LOCALAPPDATA%\RobotDiag`.
