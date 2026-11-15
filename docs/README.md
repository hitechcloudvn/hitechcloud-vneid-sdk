# eKYC — VNeID SDK Documentation / Tài liệu SDK eKYC — VNeID

[English](#english) | [Tiếng Việt](#tiếng-việt)

Repositories / Kho lưu trữ: **GitHub:** <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk> · **GitLab:** <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk>

---

## English

Welcome to the documentation of the HiTechCloud eKYC — VNeID SDK.

### Table of Contents

- [Getting Started](getting-started.md)
- [Authentication & Request Signing](authentication.md)
- [API Reference](api-reference.md)
- [Error Handling](error-handling.md)
- [Rate Limiting](rate-limiting.md)

### Quick Links

- [OpenAPI Specification](../openapi.json)
- [GitHub Repository](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk)
- [eKYC Portal](https://ekyc-c06.hitechcloud.vn)

### Two Service Layers

| Layer | Service | Authentication |
|-------|---------|----------------|
| eID (CCCD chip) | DS Certificate verification on the chip | RSA-SHA256 signing with CSK key + `license_id` |
| VNeID (AgentGW) | Data sharing, biometrics, SSO, organization identity, CTS | `api_key` + `target_code` per `service-code`; SSO uses OAuth2 Bearer |

### Environments

| Environment | Base URL |
|-------------|----------|
| Production | `https://ekyc-c06.hitechcloud.vn` |
| Sandbox | `https://ekyc-c06-sandbox.hitechcloud.vn` |

## Tiếng Việt

Chào mừng bạn đến với tài liệu của HiTechCloud eKYC — VNeID SDK.

### Mục lục

- [Bắt đầu nhanh](getting-started.md)
- [Xác thực & Ký yêu cầu](authentication.md)
- [Tham chiếu API](api-reference.md)
- [Xử lý lỗi](error-handling.md)
- [Giới hạn tần suất (Rate limiting)](rate-limiting.md)

### Liên kết nhanh

- [Đặc tả OpenAPI](../openapi.json)
- [Kho GitHub](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk)
- [Cổng eKYC](https://ekyc-c06.hitechcloud.vn)

### Hai lớp dịch vụ

| Lớp | Dịch vụ | Xác thực |
|-----|---------|----------|
| eID (chip CCCD) | Xác thực DS Certificate trên chip | Ký RSA-SHA256 bằng khoá CSK + `license_id` |
| VNeID (AgentGW) | Chia sẻ dữ liệu, sinh trắc học, SSO, định danh tổ chức, CTS | `api_key` + `target_code` theo `service-code`; SSO dùng OAuth2 Bearer |

### Môi trường

| Môi trường | Base URL |
|------------|----------|
| Production | `https://ekyc-c06.hitechcloud.vn` |
| Sandbox | `https://ekyc-c06-sandbox.hitechcloud.vn` |
