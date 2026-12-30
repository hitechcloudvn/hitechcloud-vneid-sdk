<p align="center"><img src="images/banner-vi.png" alt="SDK HiTechCloud VNeID"></p>

# Showcase: SDK HiTechCloud VNeID

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Kiểm chip CCCD, chia sẻ dữ liệu VNeID, đối chiếu khuôn mặt và đăng nhập VNeID từ năm ngôn ngữ.

Tải về: [PowerPoint](hitechcloud-vneid-sdk-vi.pptx) · [PDF](hitechcloud-vneid-sdk-vi.pdf)

## Xác minh danh tính mà không phải tự viết phần mật mã

| Trước đây | Với dự án này |
| --- | --- |
| Phải tự ký RSA-SHA256 cho yêu cầu kiểm chip | verifyChip ký bằng khoá CSK của bạn |
| Dùng kết quả khi chưa kiểm chữ ký | verifyJws kiểm ES256 bằng khoá công khai C06 |
| Mỗi dịch vụ VNeID một đường dẫn và mã riêng | Tám nhóm tài nguyên, tên hàm rõ ràng |

## Tám nhóm chức năng ở mọi ngôn ngữ

<img src="images/features-vi.png" alt="CCCD gắn chip; Chia sẻ dữ liệu; Đối chiếu khuôn mặt; Đăng nhập VNeID; Tổ chức; Chứng thư số">

## Công dân chia sẻ dữ liệu ra sao

<img src="images/flow-vi.png" alt="Khởi tạo → Đồng ý → Nhận kết quả → Kiểm tra">

## Mỗi ngôn ngữ một thư mục

| Thành phần | Nhiệm vụ |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 trở lên |
| Python | sdk/python, Python 3.8 trở lên |
| PHP | sdk/php, PHP 8.0 trở lên |
| Go | sdk/go, Go 1.21 trở lên |
| Java | sdk/java, Java 11 trở lên |
| mcp, openapi.json | Máy chủ MCP cho trợ lý AI và đặc tả API |

## Lời gọi đầu tiên trên sandbox

1. Xin HiTechCloud API key và target code cho sandbox
2. Cài SDK từ kho mã này
3. Khởi tạo giao dịch chia sẻ với số định danh thử

```bash
R=https://github.com/hitechcloudvn/hitechcloud-vneid-sdk
git clone $R vneid && pip install ./vneid/sdk/python
export VNEID_API_KEY=... VNEID_TARGET_CODE=...
python3 - <<'PY'
import os
from hitechcloud_vneid import VNeIDClient
client = VNeIDClient(api_key=os.environ["VNEID_API_KEY"],
                     target_code=os.environ["VNEID_TARGET_CODE"],
                     sandbox=True)
print(client.data_share.init(citizen_pid="000000000000"))
PY
```

## Đọc trước khi lên production

- **Dữ liệu cá nhân.** Bạn cần sự đồng ý và cơ sở pháp lý; dùng SDK không tự làm cho ứng dụng tuân thủ luật
- **Giao dịch ngắn hạn.** Một giao dịch có hiệu lực 30 phút và cho gọi getTransaction ba lần
- **Chưa có trên registry công khai.** Cài từ git tag hoặc build từ mã nguồn; README ghi lệnh cho từng ngôn ngữ

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-vneid-sdk-vi.pdf)
