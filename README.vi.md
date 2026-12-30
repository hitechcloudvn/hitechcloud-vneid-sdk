<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="SDK HiTechCloud VNeID: Kiểm chip CCCD, chia sẻ dữ liệu VNeID, đối chiếu khuôn mặt và đăng nhập VNeID từ năm ngôn ngữ"></p>

# SDK HiTechCloud VNeID

[English](README.md) · **Tiếng Việt**

Bộ SDK cho cổng eKYC của HiTechCloud nối tới VNeID, bằng Node.js, Python, PHP, Go và Java. Cổng kết nối tổ chức của bạn với nền tảng định danh của Bộ Công an (C06) và ứng dụng VNeID. SDK ký yêu cầu, gọi đúng thứ tự và kiểm chữ ký của kết quả trả về. Bạn cần API key và target code cho từng dịch vụ, khoá riêng CSK để kiểm chip; môi trường production cần thêm mTLS và IP được cho phép.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-vneid-sdk-vi.pptx), [PDF](docs/presentation/hitechcloud-vneid-sdk-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Tám nhóm chức năng ở mọi ngôn ngữ: CCCD gắn chip; Chia sẻ dữ liệu; Đối chiếu khuôn mặt; Đăng nhập VNeID; Tổ chức; Chứng thư số"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Khởi tạo → Đồng ý → Nhận kết quả → Kiểm tra"></p>

## Cổng hoạt động ra sao

[![CI](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/release.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Tổ chức của bạn (TCDN trong đường dẫn API) gọi Agent Gateway của HiTechCloud; cổng gọi tiếp nền tảng C06 và ứng dụng VNeID. Có hai kiểu xác thực:

- **CCCD gắn chip (eID):** yêu cầu được ký bằng khoá riêng CSK của bạn (RSA-SHA256).
- **Dịch vụ VNeID:** dùng `api_key` kèm một `target_code` cho từng dịch vụ. Đăng nhập dùng bearer token OAuth2.

Dữ liệu công dân (`userInfo`) và kết quả sinh trắc học (`biometricResult`) luôn trả về dạng chuỗi JWS ký ES256. Lớp `Signature` trong mỗi SDK ký yêu cầu eID và kiểm các chuỗi này.

## Tài nguyên và endpoint

| Tài nguyên | Phương thức | Endpoint |
|------------|-------------|----------|
| `eid` | `verifyChip` | `POST /eid/api/verify/request` |
| `dataShare` | `init`, `getTransaction` | `POST /api/tcdn/share-info/api/agent/init`, `.../api/get-transaction` |
| `biometric` | `faceMatching`, `getTransactionV2` | `POST /api/tcdn/{code}/v2/api/get-transaction` |
| `verifyInfo` | `init`, `getTransaction` | `POST /api/tcdn/verify-info/...` |
| `organization` | `init`, `getTransaction` | `POST /api/tcdn/share-info/...` (`type=ORG`) |
| `sso` | `buildAuthorizeUrl`, `exchangeToken`, `getUserInfo` | `POST /api/tcdn/sso-token/api/vneid/form/sso`, `GET /api/tcdn/sso-userinfo/api/vneid/sso` |
| `cts` | `init`, `reportResult` | `POST /api/tcdn/{code}/...`, `.../create-smartca-account/.../receive-result` |
| `consent` | `receiveResult`, `withdrawConsentResult`, `buildUniversalLink` | `POST /api/tcdn/{code}/agent/account/receive-result` |

## Môi trường

| Môi trường | Base URL |
|------------|----------|
| Production | `https://ekyc-c06.hitechcloud.vn` |
| Sandbox | `https://ekyc-c06-sandbox.hitechcloud.vn` |

## Cài đặt

Các gói chưa có trên npm, PyPI, Packagist hay Maven Central nên các lệnh cài ngắn trong tài liệu cũ chưa chạy được. Hãy cài từ kho mã này:

| Ngôn ngữ | Cách cài |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-vneid @ git+https://github.com/hitechcloudvn/hitechcloud-vneid-sdk@v1.0.0#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-vneid-sdk/sdk/go@v1.0.0` |
| Node.js 18+ | clone kho mã, chạy `cd sdk/nodejs && npm install && npm run build`, rồi `npm install /đường/dẫn/sdk/nodejs` trong dự án của bạn (`@hitechcloudvn/vneid-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/vneid-sdk:*@dev"` |
| Java 11+ | `mvn install` trong `sdk/java`, rồi dùng `vn.hitechcloud:vneid-sdk:1.0.0` |

## Bắt đầu nhanh

Thay `000000000000` bằng số định danh thử mà bạn được phép dùng.

### Node.js (TypeScript)

```ts
import { VNeIDClient } from "@hitechcloudvn/vneid-sdk";

const client = new VNeIDClient({
  apiKey: process.env.VNEID_API_KEY!,
  targetCode: process.env.VNEID_TARGET_CODE!,
  sandbox: true,
});

const init = await client.dataShare.init({ citizenPid: "000000000000" });
const txnId = init.data.txnId;
const url = client.consent.buildUniversalLink(txnId);
// ...sau khi đồng ý (consent):
const tx = await client.dataShare.getTransaction(init.data.txnId);
const userInfo = client.signature.verifyJws(tx.userInfo, process.env.C06_PUBLIC_KEY!);
```

### Python

```python
from hitechcloud_vneid import VNeIDClient

client = VNeIDClient(api_key="...", target_code="...", sandbox=True)
init = client.data_share.init(citizen_pid="000000000000")
tx = client.data_share.get_transaction(init["data"]["txnId"])
user_info = client.signature.verify_jws(tx["userInfo"], c06_public_key_pem)
```

### PHP

```php
use HiTechCloud\VNeID\VNeIDClient;

$client = new VNeIDClient(['api_key' => '...', 'target_code' => '...', 'sandbox' => true]);
$init = $client->dataShare->init(['citizenPid' => '000000000000']);
$tx = $client->dataShare->getTransaction($init['data']['txnId']);
```

### Go

```go
client := vneid.NewClient(vneid.WithAPIKey("..."), vneid.WithTargetCode("..."), vneid.WithSandbox())
init, _ := client.DataShare.Init(map[string]interface{}{"citizenPid": "000000000000"})
```

### Java

```java
VNeIDClient client = VNeIDClient.builder()
    .apiKey("...").targetCode("...").sandbox(true).build();
Map<String,Object> init = client.dataShare().init(Map.of("citizenPid", "000000000000"));
```

## Kiểm chip CCCD

```python
from hitechcloud_vneid import VNeIDClient

client = VNeIDClient(
    api_key="...",
    license_id="LIC-HTC-0001",
    device_type="WEB",
    csk_private_key=open("csk-private.key").read(),
)
res = client.eid.verify_chip(id_card="000000000000", dscert="<base64>", dia_chi="hanoi")
# res["responds"]["exitcode"] == 0 nghĩa là Chứng thư số (DS Certificate) hợp lệ
```

## Bảo mật và dữ liệu cá nhân

- Không commit khoá riêng CSK, chứng thư client, `api_key` hay `license_id`; `.gitignore` đã liệt kê các tệp thường gặp.
- Production yêu cầu mTLS (TLS 1.3) và danh sách IP, tên miền được phép.
- Kiểm chữ ký của `userInfo` và `biometricResult` bằng khoá công khai C06 trước khi dùng dữ liệu.
- Kết quả là dữ liệu cá nhân. Hãy rà nghĩa vụ của bạn theo Luật Bảo vệ dữ liệu cá nhân 2025 (91/2025/QH15), Nghị định 356/2025/NĐ-CP và Thông tư 95/2025/TT-BCA; cài SDK không thay bạn thực hiện các nghĩa vụ đó.

## Tài liệu

Mỗi trang hướng dẫn có cả hai ngôn ngữ.

| Tài liệu | Nội dung |
|---|---|
| [Bắt đầu](docs/getting-started.md) | Cài đặt và lời gọi đầu tiên |
| [Xác thực](docs/authentication.md) | Ký bằng CSK, `api_key` và `target_code`, đăng nhập |
| [Tham chiếu API](docs/api-reference.md) | Toàn bộ endpoint |
| [Xử lý lỗi](docs/error-handling.md) | Các loại lỗi và cách thử lại |
| [Giới hạn tần suất](docs/rate-limiting.md) | Hạn mức và giới hạn giao dịch |
| [Quy trình phát hành](docs/RELEASE.md) | Cách phát hành phiên bản và tag |
| [openapi.json](openapi.json) | Đặc tả API |

## Máy chủ MCP

[`mcp/`](mcp/README.md) là máy chủ Node.js cung cấp cho trợ lý AI một số công cụ gọi API này. Máy chủ chạy trên máy bạn, bằng thông tin xác thực của bạn.

## Phát triển

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI còn kiểm tra `openapi.json` và các SDK PHP, Java.

## Kho mã song song

[GitHub](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk) · [GitLab](https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk)

## Giấy phép

MIT, xem [LICENSE](LICENSE). © HiTechCloud Vietnam

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
