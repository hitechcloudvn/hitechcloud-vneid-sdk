<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud VNeID SDK: Chip ID checks, VNeID data sharing, face matching and VNeID sign-in from five languages"></p>

# HiTechCloud VNeID SDK

**English** · [Tiếng Việt](README.vi.md)

SDKs for the HiTechCloud eKYC gateway to VNeID in Node.js, Python, PHP, Go and Java. The gateway connects an organisation to the identity platform of the Ministry of Public Security (C06) and the VNeID app. The SDK signs requests, keeps the calls in order and verifies the signed results. You need an API key and a target code per service, a CSK private key for chip checks, and, in production, mTLS and an allowed IP address.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-vneid-sdk-en.pptx), [PDF](docs/presentation/hitechcloud-vneid-sdk-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="Eight resources in every language: Chip ID card; Data sharing; Face matching; VNeID sign-in; Organisations; Certificates"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Start → Consent → Read → Verify"></p>

## How the gateway works

[![CI](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/actions/workflows/release.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Your organisation (TCDN in the API paths) talks to the HiTechCloud Agent Gateway, which talks to the C06 platform and the VNeID app. Two kinds of authentication are used:

- **Chip ID card (eID):** the request is signed with your CSK private key (RSA-SHA256).
- **VNeID services:** an `api_key` plus one `target_code` per service. Sign-in uses OAuth2 bearer tokens.

Citizen data (`userInfo`) and biometric results (`biometricResult`) always arrive as a JWS string signed with ES256. The `Signature` helper of each SDK signs eID requests and verifies these strings.

## Resources and endpoints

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

## Environments

| Environment | Base URL |
|-------------|----------|
| Production | `https://ekyc-c06.hitechcloud.vn` |
| Sandbox | `https://ekyc-c06-sandbox.hitechcloud.vn` |

## Install

The packages are not on npm, PyPI, Packagist or Maven Central yet, so the short commands you may find in older pages do not work. Install from this repository:

| Language | How |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-vneid @ git+https://github.com/hitechcloudvn/hitechcloud-vneid-sdk@v1.0.0#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-vneid-sdk/sdk/go@v1.0.0` |
| Node.js 18+ | clone, then `cd sdk/nodejs && npm install && npm run build`, and `npm install /path/to/sdk/nodejs` in your project (`@hitechcloudvn/vneid-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/vneid-sdk:*@dev"` |
| Java 11+ | `mvn install` in `sdk/java`, then use `vn.hitechcloud:vneid-sdk:1.0.0` |

## Quick start

Replace `000000000000` with a test ID number you are allowed to use.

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
// ...after consent:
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

## Chip ID card check

```python
from hitechcloud_vneid import VNeIDClient

client = VNeIDClient(
    api_key="...",
    license_id="LIC-HTC-0001",
    device_type="WEB",
    csk_private_key=open("csk-private.key").read(),
)
res = client.eid.verify_chip(id_card="000000000000", dscert="<base64>", dia_chi="hanoi")
# res["responds"]["exitcode"] == 0 means a valid DS Certificate
```

## Security and personal data

- Never commit CSK private keys, client certificates, `api_key` or `license_id`; `.gitignore` already lists the usual files.
- Production requires mTLS (TLS 1.3) and an allow list of IP addresses and domains.
- Verify the signature of `userInfo` and `biometricResult` with the C06 public key before you use the data.
- The results are personal data. Check your own duties under the Personal Data Protection Law 2025 (91/2025/QH15), Decree 356/2025/NĐ-CP and Circular 95/2025/TT-BCA; installing this SDK does not fulfil them for you.

## Documentation

The guides contain both languages on one page.

| Document | Content |
|---|---|
| [Getting started](docs/getting-started.md) | Installation and first calls |
| [Authentication](docs/authentication.md) | CSK signing, `api_key` and `target_code`, sign-in |
| [API reference](docs/api-reference.md) | All endpoints |
| [Error handling](docs/error-handling.md) | Error types and retries |
| [Rate limits](docs/rate-limiting.md) | Quotas and transaction limits |
| [Release process](docs/RELEASE.md) | How versions and tags are published |
| [openapi.json](openapi.json) | API specification |

## MCP server

[`mcp/`](mcp/README.md) holds a Node.js server that gives an AI assistant a small set of tools for this API. It runs on your machine with your own credentials.

## Development

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI also validates `openapi.json` and checks the PHP and Java SDKs.

## Source mirrors

[GitHub](https://github.com/hitechcloudvn/hitechcloud-vneid-sdk) · [GitLab](https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk)

## License

MIT, see [LICENSE](LICENSE). © HiTechCloud Vietnam

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
