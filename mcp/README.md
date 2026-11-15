# HiTechCloud VNeID MCP Server / Máy chủ MCP HiTechCloud VNeID

[English](#english) | [Tiếng Việt](#tiếng-việt)

---

## English

A [Model Context Protocol](https://modelcontextprotocol.io) server exposing the main
HiTechCloud eKYC — VNeID gateway tools over stdio. npm package `@hitechcloudvn/vneid-mcp-server`, binary `hitechcloud-vneid-mcp`.

### Install & run

```bash
cd mcp && npm install
VNEID_API_KEY=... VNEID_TARGET_CODE=... npm start
```

### Environment

| Variable | Default | Description |
|----------|---------|-------------|
| `VNEID_BASE_URL` | `https://ekyc-c06-sandbox.hitechcloud.vn` | Gateway base URL |
| `VNEID_API_KEY` | — | VNeID service API key |
| `VNEID_TARGET_CODE` | — | Default `target_code` |

### Tools

| Tool | Description |
|------|-------------|
| `data_share_init` | Initialize a data-share transaction (share-info) |
| `get_transaction` | Fetch citizen data (userInfo JWS) for a transaction |
| `verify_info_init` | Initialize a verify-info (True/False) transaction |
| `face_matching` | Biometric face matching (v2/get-transaction) |
| `build_universal_link` | Build the VNeID App-to-App universal link |
| `withdraw_consent_result` | Report a withdraw-consent result |

### Claude Desktop config

```json
{
  "mcpServers": {
    "hitechcloud-vneid": {
      "command": "node",
      "args": ["/path/to/hitechcloud-vneid-sdk/mcp/server.js"],
      "env": {
        "VNEID_API_KEY": "...",
        "VNEID_TARGET_CODE": "...",
        "VNEID_BASE_URL": "https://ekyc-c06-sandbox.hitechcloud.vn"
      }
    }
  }
}
```

## Tiếng Việt

Một máy chủ [Model Context Protocol](https://modelcontextprotocol.io) cung cấp các công cụ chính của cổng
HiTechCloud eKYC — VNeID qua stdio. Package npm `@hitechcloudvn/vneid-mcp-server`, binary `hitechcloud-vneid-mcp`.

### Cài đặt & chạy

```bash
cd mcp && npm install
VNEID_API_KEY=... VNEID_TARGET_CODE=... npm start
```

### Biến môi trường

| Biến | Mặc định | Mô tả |
|------|----------|-------|
| `VNEID_BASE_URL` | `https://ekyc-c06-sandbox.hitechcloud.vn` | URL cơ sở của cổng |
| `VNEID_API_KEY` | — | API key dịch vụ VNeID |
| `VNEID_TARGET_CODE` | — | `target_code` mặc định |

### Công cụ

| Công cụ | Mô tả |
|---------|-------|
| `data_share_init` | Khởi tạo giao dịch chia sẻ dữ liệu (share-info) |
| `get_transaction` | Lấy dữ liệu công dân (userInfo JWS) của một giao dịch |
| `verify_info_init` | Khởi tạo giao dịch xác minh thông tin (True/False) |
| `face_matching` | Đối sánh khuôn mặt sinh trắc học (v2/get-transaction) |
| `build_universal_link` | Tạo universal link App-to-App của VNeID |
| `withdraw_consent_result` | Báo cáo kết quả rút lại sự đồng ý |

### Cấu hình Claude Desktop

```json
{
  "mcpServers": {
    "hitechcloud-vneid": {
      "command": "node",
      "args": ["/path/to/hitechcloud-vneid-sdk/mcp/server.js"],
      "env": {
        "VNEID_API_KEY": "...",
        "VNEID_TARGET_CODE": "...",
        "VNEID_BASE_URL": "https://ekyc-c06-sandbox.hitechcloud.vn"
      }
    }
  }
}
```
