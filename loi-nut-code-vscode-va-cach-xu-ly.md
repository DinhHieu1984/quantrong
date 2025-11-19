# Lỗi nút Code (VSCode) và cách xử lý

## Mô tả lỗi

Khi chạy OpenHands với local runtime, Code panel (VSCode integration) hiển thị lỗi "Forbidden" và không thể xem code trong các file.

## Nguyên nhân

1. **VSCode server không khởi động đúng cách**: OpenHands tự động khởi động VSCode server với connection token, nhưng có thể gặp vấn đề về CORS hoặc authentication.

2. **Port conflict**: VSCode server mặc định chạy trên port 60001, có thể bị conflict với các service khác.

3. **Connection token issues**: VSCode server yêu cầu connection token để bảo mật, nhưng có thể gây ra lỗi khi truy cập từ iframe.

## Cách xử lý

### Bước 1: Kiểm tra VSCode server process

```bash
ps aux | grep openvscode
```

Nếu có process đang chạy, dừng nó:

```bash
pkill -f openvscode-server
```

### Bước 2: Khởi động VSCode server thủ công

Chạy VSCode server mà không cần connection token:

```bash
cd /workspace/project
/openhands/.openvscode-server/bin/openvscode-server --host 0.0.0.0 --port 60001 --disable-workspace-trust --without-connection-token &
```

### Bước 3: Khởi động OpenHands với cấu hình VSCode khác

Sử dụng port khác cho VSCode server của OpenHands:

```bash
unset SESSION_API_KEY
export INSTALL_DOCKER=0
export RUNTIME=local
export VSCODE_PORT=60002
make run FRONTEND_PORT=12000 FRONTEND_HOST=0.0.0.0 BACKEND_HOST=0.0.0.0
```

### Bước 4: Truy cập VSCode

Sau khi hoàn thành các bước trên:

1. **VSCode standalone**: Truy cập http://localhost:60001/?folder=/workspace/project/OpenHands
2. **OpenHands interface**: Truy cập https://work-1-idmurjcethcmyvtf.prod-runtime.all-hands.dev

## Kết quả mong đợi

- ✅ VSCode server chạy trên port 60001 mà không cần token
- ✅ OpenHands chạy với VSCode server riêng trên port 60002
- ✅ Code panel hiển thị đúng với syntax highlighting
- ✅ File explorer hoạt động bình thường
- ✅ Git integration hoạt động

## Lưu ý quan trọng

1. **Chạy VSCode server trước**: Luôn khởi động VSCode server thủ công trước khi chạy OpenHands.

2. **Port management**: Đảm bảo không có conflict giữa các port (60001 cho VSCode standalone, 60002 cho OpenHands VSCode).

3. **Session API Key**: Nhớ unset SESSION_API_KEY để tránh lỗi 401 Unauthorized.

4. **Working directory**: VSCode server cần được chạy từ đúng working directory (/workspace/project).

## Troubleshooting

### Nếu vẫn gặp lỗi "Forbidden"

1. Kiểm tra log của VSCode server:
```bash
ps aux | grep openvscode
```

2. Restart toàn bộ:
```bash
pkill -f openvscode
pkill -f openhands
# Sau đó chạy lại từ Bước 2
```

### Nếu không thể truy cập port 60001

1. Kiểm tra port có bị chiếm không:
```bash
netstat -tlnp | grep 60001  # hoặc
lsof -i :60001
```

2. Thử port khác:
```bash
/openhands/.openvscode-server/bin/openvscode-server --host 0.0.0.0 --port 60003 --disable-workspace-trust --without-connection-token &
```

## Tóm tắt

Lỗi VSCode "Forbidden" trong OpenHands có thể được giải quyết bằng cách chạy VSCode server thủ công mà không cần connection token, đồng thời cấu hình OpenHands sử dụng port VSCode khác để tránh conflict.