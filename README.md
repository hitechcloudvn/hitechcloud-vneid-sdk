# HiTechCloud eKYC — VNeID SDK

[English](#english) | [Tiếng Việt](#tiếng-việt)

[![CI](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Official multi-language SDK for the **HiTechCloud eKYC — VNeID** gateway
> (`https://ekyc-c06.hitechcloud.vn`). Verify chip CCCD, share & verify citizen data
> from VNeID, biometric face matching, VNeID SSO, organization identity and digital
> certificate (CTS/SmartCA) issuance — through the HiTechCloud Agent Gateway (AgentGW).

Repositories / Kho lưu trữ:
**GitHub:** <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk> ·
**GitLab:** <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk>

---

## English

### Overview

HiTechCloud operates an **Agent Gateway** that connects your application (TCDN — the
exploiting organization) to the Ministry of Public Security identity platform
(C06 / RAR center) and the VNeID app. These SDKs wrap the real gateway endpoints and
implement the two authentication layers the platform requires:

- **eID (chip CCCD)** — requests are signed with your **CSK private key** (RSA-SHA256).
- **VNeID services** — authenticated with an **`api_key`** plus a per-service **`target_code`**;
  SSO uses OAuth2 Bearer tokens.

Citizen data (`userInfo`) and biometric results (`biometricResult`) are always returned as a
**JWS (ES256)** string. The SDK includes a `Signature` helper in every language to sign eID
requests and to verify + parse the JWS payload with the C06 public key.

### Supported languages

| Language | Package | Manager |
|----------|---------|---------|
| Node.js (TypeScript) | `@hitechcloudvn/vneid-sdk` | npm |
| Python | `hitechcloud-vneid` | PyPI |
| PHP | `hitechcloudvn/vneid-sdk` | Composer |
| Go | `github.com/hitechcloudvn/hitechcloud-vneid-sdk/sdk/go` | Go modules |
| Java | `vn.hitechcloud:vneid-sdk` | Maven |

### Resources & endpoints

| Resource | Methods | Endpoint |
|----------|---------|----------|
| `eid` | `verifyChip` | `POST /eid/api/verify/request` |
| `dataShare` | `init`, `getTransaction` | `POST /api/tcdn/share-info/api/agent/init`, `.../api/get-transaction` |
| `biometric` | `faceMatching`, `getTransactionV2` | `POST /api/tcdn/{code}/v2/api/get-transaction` |
| `verifyInfo` | `init`, `getTransaction` | `POST /api/tcdn/verify-info/...` |
| `organization` | `init`, `getTransaction` | `POST /api/tcdn/share-info/...` (`type=ORG`) |
| `sso` | `buildAuthorizeUrl`, `exchangeToken`, `getUserInfo` | `POST /api/tcdn/sso-token/api/vneid/form/sso`, `GET /api/tcdn/sso-userinfo/api/vneid/sso` |
| `cts` | `init`, `reportResult` | `POST /api/tcdn/{code}/...`, `.../create-smartca-account/.../receive-result` |
| `consent` | `receiveResult`, `withdrawConsentResult`, `buildUniversalLink` | `POST /api/tcdn/{code}/agent/account/receive-result` |

See [`openapi.json`](openapi.json) and [`docs/api-reference.md`](docs/api-reference.md) for the full contract.

### Environments

| Environment | Base URL |
|-------------|----------|
| Production | `https://ekyc-c06.hitechcloud.vn` |
| Sandbox | `https://ekyc-c06-sandbox.hitechcloud.vn` |

### Quick start

#### Node.js (TypeScript)

```bash
npm install @hitechcloudvn/vneid-sdk
```

```ts
import { VNeIDClient } from "@hitechcloudvn/vneid-sdk";

const client = new VNeIDClient({
  apiKey: process.env.VNEID_API_KEY!,
  targetCode: process.env.VNEID_TARGET_CODE!,
  sandbox: true,
});

const init = await client.dataShare.init({ citizenPid: "036188001958" });
const txnId = init.data.txnId;
const url = client.consent.buildUniversalLink(txnId);
// ...after consent:
const tx = await client.dataShare.getTransaction(init.data.txnId);
const userInfo = client.signature.verifyJws(tx.userInfo, process.env.C06_PUBLIC_KEY!);
```

#### Python

```bash
pip install hitechcloud-vneid
```

```python
from hitechcloud_vneid import VNeIDClient

client = VNeIDClient(api_key="...", target_code="...", sandbox=True)
init = client.data_share.init(citizen_pid="036188001958")
tx = client.data_share.get_transaction(init["data"]["txnId"])
user_info = client.signature.verify_jws(tx["userInfo"], c06_public_key_pem)
```

#### PHP

```bash
composer require hitechcloudvn/vneid-sdk
```

```php
use HiTechCloud\VNeID\VNeIDClient;

$client = new VNeIDClient(['api_key' => '...', 'target_code' => '...', 'sandbox' => true]);
$init = $client->dataShare->init(['citizenPid' => '036188001958']);
$tx = $client->dataShare->getTransaction($init['data']['txnId']);
```

#### Go

```bash
go get github.com/hitechcloudvn/hitechcloud-vneid-sdk/sdk/go
```

```go
client := vneid.NewClient(vneid.WithAPIKey("..."), vneid.WithTargetCode("..."), vneid.WithSandbox())
init, _ := client.DataShare.Init(map[string]interface{}{"citizenPid": "036188001958"})
```

#### Java

```java
VNeIDClient client = VNeIDClient.builder()
    .apiKey("...").targetCode("...").sandbox(true).build();
Map<String,Object> init = client.dataShare().init(Map.of("citizenPid", "036188001958"));
```

### eID chip verification (RSA-SHA256 signed)

```python
from hitechcloud_vneid import VNeIDClient

client = VNeIDClient(
    api_key="...",
    license_id="LIC-HTC-0001",
    device_type="WEB",
    csk_private_key=open("csk-private.key").read(),
)
res = client.eid.verify_chip(id_card="001099008060", dscert="<base64>", dia_chi="hanoi")
# res["responds"]["exitcode"] == 0 means a valid DS Certificate
```

### Security

- Never commit CSK private keys, client certificates, `api_key` or `license_id`. See `.gitignore`.
- Production requires **mTLS** (TLS 1.3) and IP/Domain whitelisting.
- Always verify the JWS signature of `userInfo` / `biometricResult` with the C06 public key
  before trusting the data.
- Compliant with Vietnam Personal Data Protection Law 2025 (91/2025/QH15), Decree 356/2025/NĐ-CP,
  Circular 95/2025/TT-BCA.

### Documentation

| Document | Mô tả |
|----------|-------|
| [Getting Started](docs/getting-started.md) | Installation and first calls |
| [Authentication](docs/authentication.md) | eID CSK signing, `api_key`/`target_code`, SSO |
| [API Reference](docs/api-reference.md) | Full endpoint contract |
| [Error Handling](docs/error-handling.md) | Error hierarchy and retry policy |
| [Rate Limiting](docs/rate-limiting.md) | Quotas and backoff |
| [Release Process](docs/RELEASE.md) | How releases and tags are published |

### License

[MIT](LICENSE) © HiTechCloud Vietnam

---

## Tiếng Việt

### Tổng quan

HiTechCloud vận hành **Agent Gateway** kết nối ứng dụng của bạn (TCDN — đơn vị khai thác)
với nền tảng định danh của Bộ Công an (trung tâm C06 / RAR) và ứng dụng VNeID. Bộ SDK này
bao bọc các endpoint thật của gateway và triển khai hai tầng xác thực mà nền tảng yêu cầu:

- **eID (chip CCCD)** — request được ký bằng **khóa riêng CSK** (RSA-SHA256).
- **Dịch vụ VNeID** — xác thực bằng **`api_key`** kèm **`target_code`** riêng cho từng dịch vụ;
  SSO dùng OAuth2 Bearer token.

Dữ liệu công dân (`userInfo`) và kết quả sinh trắc học (`biometricResult`) luôn được trả về
dạng chuỗi **JWS (ES256)**. SDK có helper `Signature` ở mọi ngôn ngữ để ký request eID và
xác minh + giải mã payload JWS bằng khóa công khai C06.

### Ngôn ngữ hỗ trợ

| Ngôn ngữ | Package | Trình quản lý |
|----------|---------|---------------|
| Node.js (TypeScript) | `@hitechcloudvn/vneid-sdk` | npm |
| Python | `hitechcloud-vneid` | PyPI |
| PHP | `hitechcloudvn/vneid-sdk` | Composer |
| Go | `github.com/hitechcloudvn/hitechcloud-vneid-sdk/sdk/go` | Go modules |
| Java | `vn.hitechcloud:vneid-sdk` | Maven |

### Tài nguyên & endpoint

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

Xem [`openapi.json`](openapi.json) và [`docs/api-reference.md`](docs/api-reference.md) để biết đầy đủ hợp đồng API.

### Môi trường

| Môi trường | Base URL |
|------------|----------|
| Production | `https://ekyc-c06.hitechcloud.vn` |
| Sandbox | `https://ekyc-c06-sandbox.hitechcloud.vn` |

### Bắt đầu nhanh

#### Node.js (TypeScript)

```bash
npm install @hitechcloudvn/vneid-sdk
```

```ts
import { VNeIDClient } from "@hitechcloudvn/vneid-sdk";

const client = new VNeIDClient({
  apiKey: process.env.VNEID_API_KEY!,
  targetCode: process.env.VNEID_TARGET_CODE!,
  sandbox: true,
});

const init = await client.dataShare.init({ citizenPid: "036188001958" });
const txnId = init.data.txnId;
const url = client.consent.buildUniversalLink(txnId);
// ...sau khi đồng ý (consent):
const tx = await client.dataShare.getTransaction(init.data.txnId);
const userInfo = client.signature.verifyJws(tx.userInfo, process.env.C06_PUBLIC_KEY!);
```

#### Python

```bash
pip install hitechcloud-vneid
```

```python
from hitechcloud_vneid import VNeIDClient

client = VNeIDClient(api_key="...", target_code="...", sandbox=True)
init = client.data_share.init(citizen_pid="036188001958")
tx = client.data_share.get_transaction(init["data"]["txnId"])
user_info = client.signature.verify_jws(tx["userInfo"], c06_public_key_pem)
```

#### PHP

```bash
composer require hitechcloudvn/vneid-sdk
```

```php
use HiTechCloud\VNeID\VNeIDClient;

$client = new VNeIDClient(['api_key' => '...', 'target_code' => '...', 'sandbox' => true]);
$init = $client->dataShare->init(['citizenPid' => '036188001958']);
$tx = $client->dataShare->getTransaction($init['data']['txnId']);
```

#### Go

```bash
go get github.com/hitechcloudvn/hitechcloud-vneid-sdk/sdk/go
```

```go
client := vneid.NewClient(vneid.WithAPIKey("..."), vneid.WithTargetCode("..."), vneid.WithSandbox())
init, _ := client.DataShare.Init(map[string]interface{}{"citizenPid": "036188001958"})
```

#### Java

```java
VNeIDClient client = VNeIDClient.builder()
    .apiKey("...").targetCode("...").sandbox(true).build();
Map<String,Object> init = client.dataShare().init(Map.of("citizenPid", "036188001958"));
```

### Xác minh chip eID (ký RSA-SHA256)

```python
from hitechcloud_vneid import VNeIDClient

client = VNeIDClient(
    api_key="...",
    license_id="LIC-HTC-0001",
    device_type="WEB",
    csk_private_key=open("csk-private.key").read(),
)
res = client.eid.verify_chip(id_card="001099008060", dscert="<base64>", dia_chi="hanoi")
# res["responds"]["exitcode"] == 0 nghĩa là Chứng thư số (DS Certificate) hợp lệ
```

### Bảo mật

- **Không bao giờ** commit khóa riêng CSK, chứng chỉ client, `api_key` hay `license_id`. Xem `.gitignore`.
- Production yêu cầu **mTLS** (TLS 1.3) và whitelist IP/Domain.
- Luôn xác minh chữ ký JWS của `userInfo` / `biometricResult` bằng khóa công khai C06
  trước khi tin tưởng dữ liệu.
- Tuân thủ Luật Bảo vệ dữ liệu cá nhân 2025 (91/2025/QH15), Nghị định 356/2025/NĐ-CP,
  Thông tư 95/2025/TT-BCA.

### Tài liệu

| Tài liệu | Description |
|----------|-------------|
| [Bắt đầu](docs/getting-started.md) | Cài đặt và gọi API đầu tiên |
| [Xác thực](docs/authentication.md) | Ký CSK eID, `api_key`/`target_code`, SSO |
| [Tham chiếu API](docs/api-reference.md) | Hợp đồng endpoint đầy đủ |
| [Xử lý lỗi](docs/error-handling.md) | Phân cấp lỗi và chính sách retry |
| [Giới hạn tốc độ](docs/rate-limiting.md) | Hạn mức và backoff |
| [Quy trình phát hành](docs/RELEASE.md) | Cách phát hành releases và tags |

### Giấy phép

[MIT](LICENSE) © HiTechCloud Vietnam
