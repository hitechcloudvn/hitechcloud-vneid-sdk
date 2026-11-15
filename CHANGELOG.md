# Changelog / Nhật ký thay đổi

All notable changes to this project are documented in this file. / Mọi thay đổi đáng chú ý của dự án được ghi lại trong tệp này.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
/ Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
dự án tuân thủ [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] / [Chưa phát hành]

## [1.0.0] - 2026-11-16

### Added / Thêm mới

- Initial public release of the multi-language SDK for the HiTechCloud eKYC — VNeID gateway (`https://ekyc-c06.hitechcloud.vn`). / Phát hành công khai đầu tiên của bộ SDK đa ngôn ngữ cho gateway HiTechCloud eKYC — VNeID (`https://ekyc-c06.hitechcloud.vn`).
- Clients in 5 languages: Node.js (TypeScript), Python, PHP, Go, Java. / Client cho 5 ngôn ngữ: Node.js (TypeScript), Python, PHP, Go, Java.
- eID chip CCCD verification (`POST /eid/api/verify/request`) with RSA-SHA256 request signing via the CSK private key. / Xác minh chip CCCD eID (`POST /eid/api/verify/request`) với ký request RSA-SHA256 bằng khóa riêng CSK.
- Data share (`share-info`): `agent/init` + `get-transaction`. / Chia sẻ dữ liệu (`share-info`): `agent/init` + `get-transaction`.
- Biometric / face matching (`face-matching`, `biometric-share-info`): `v2/get-transaction` with `faceImage` and `request_type` (`sdk-match` / `sdk-liveness-match`). / Sinh trắc học / so khớp khuôn mặt (`face-matching`, `biometric-share-info`): `v2/get-transaction` với `faceImage` và `request_type` (`sdk-match` / `sdk-liveness-match`).
- Verify info (`verify-info`): True/False field verification against the national population database. / Xác minh thông tin (`verify-info`): xác minh trường True/False so với cơ sở dữ liệu quốc gia về dân cư.
- Organization identity (`type=ORG`, `shareOrgNumber`). / Định danh tổ chức (`type=ORG`, `shareOrgNumber`).
- VNeID SSO (OAuth2/OIDC): authorize URL builder, `form/sso` token exchange, `vneid/sso` userinfo. / VNeID SSO (OAuth2/OIDC): tạo URL authorize, đổi token `form/sso`, userinfo `vneid/sso`.
- Digital certificate (CTS / SmartCA) issuance via `create-smartca-account`. / Cấp chứng thư số (CTS / SmartCA) qua `create-smartca-account`.
- Consent lifecycle: `receive-result` and withdraw-consent result reporting, universal-link builder. / Vòng đời đồng ý (consent): báo kết quả `receive-result` và rút lại đồng ý, tạo universal link.
- `Signature` helper in every language: RSA-SHA256 signing & verification for eID, and ES256 JWS verification + payload parsing for `userInfo` / `biometricResult`. / Helper `Signature` ở mọi ngôn ngữ: ký & xác minh RSA-SHA256 cho eID, xác minh JWS ES256 + giải mã payload cho `userInfo` / `biometricResult`.
- Typed error hierarchy, automatic retry on 429/5xx, response-envelope parsing. / Phân cấp lỗi có kiểu, tự động retry trên 429/5xx, phân tích phong bì phản hồi (response envelope).
- Sandbox-safe framing (`https://ekyc-c06-sandbox.hitechcloud.vn`). / Khung an toàn sandbox (`https://ekyc-c06-sandbox.hitechcloud.vn`).
- OpenAPI 3.0 specification (`openapi.json`). / Đặc tả OpenAPI 3.0 (`openapi.json`).
- MCP server (Node) exposing the main eKYC tools. / MCP server (Node) cung cấp các công cụ eKYC chính.
- Bilingual Vietnamese–English documentation under `docs/`. / Tài liệu song ngữ Việt–Anh trong `docs/`.

[1.0.0]: https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/releases/tag/v1.0.0
