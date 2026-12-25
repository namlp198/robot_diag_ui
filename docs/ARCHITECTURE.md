# Architecture

## Context

Chạy trên PC của người phát triển firmware: đọc board qua ST-LINK (SWD) và cổng log serial, hiển thị trên UI chạy tại chỗ. File ELF và cấu hình board lấy từ `targets.yaml` và trang Settings. Quyết định thiết kế: `decisions/` (mục lục `0000_INDEX.md`).

## Modules

| Module | Trách nhiệm |
| --- | --- |
| `rdt` daemon | FastAPI, giữ probe, lấy mẫu, ghi và phát lại phiên |
| `rdt` backend, symbols | giao tiếp probe (pyOCD), đọc ký hiệu từ DWARF |
| `rdt` analyzers, sweep, flash | phân tích, quét, nạp có chốt chặn |
| `rdt` claude_bridge | hội thoại Claude và công cụ đọc dữ liệu |
| `rdt` cli, app | lệnh `rdt`, cửa sổ native (pywebview) |
| `ui/` | giao diện Svelte, daemon phục vụ bản build `ui/dist` |

## Folder structure

`rdt/` (Python), `ui/` (web), `tests/` (pytest), `scripts/` (chạy, build, thử nghiệm), `docs/`, `decisions/`, `tasks/`, `handoff/`, `sessions/` (dữ liệu đo, không vào git).

## Internal communication

UI gọi HTTP API (`/api/...`) và nhận dữ liệu qua WebSocket `/ws`. Chỉ daemon được truy cập probe; CLI và cửa sổ native dùng cùng daemon.
