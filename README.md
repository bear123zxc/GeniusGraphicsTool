# Genius Graphics Tool

Tool cài launcher, mod đồ họa và hỗ trợ sửa lỗi cho người chơi Genius Warriors.

Bản v1.0.5 đóng gói sẵn .NET 8 cho Windows x64. Người chơi tải một EXE và mở trực tiếp. Nếu bản cũ văng trước khi hiện cửa sổ, tải bản mới theo liên kết bên dưới. Máy dùng bản thử MÁY19 cũng cần mở EXE chính thức một lần để nhận các lần cập nhật sau.

## Tải tool

Tải **GeniusGraphicsTool.exe** trong [bản phát hành mới nhất](https://github.com/bear123zxc/GeniusGraphicsTool/releases/latest). Từ bản v1.0.2, tool kiểm tra cập nhật mỗi lần mở, tải bản mới và kiểm tra dung lượng cùng SHA-256 trước khi chạy.

Người đang dùng v1.0.1 hoặc cũ hơn cần tải và mở v1.0.2 một lần để chuyển sang kênh cập nhật GitHub.

## Phát hành bản mới

Build và kiểm tra EXE trên máy local. Tăng phiên bản trong `ToolUpdates.cs`, tạo `update.json` từ EXE cuối cùng, rồi tạo GitHub Release với tag `vX.Y.Z`. Đính kèm đúng hai file `GeniusGraphicsTool.exe` và `update.json`; chỉ phát hành khi cả hai đã tải lên hoàn tất và hash/dung lượng khớp. Người chơi sẽ nhận bản mới khi mở tool.
