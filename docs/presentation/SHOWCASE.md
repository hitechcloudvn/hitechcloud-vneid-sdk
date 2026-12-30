<p align="center"><img src="images/banner-en.png" alt="HiTechCloud VNeID SDK"></p>

# HiTechCloud VNeID SDK: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Chip ID checks, VNeID data sharing, face matching and VNeID sign-in from five languages.

Download: [PowerPoint](hitechcloud-vneid-sdk-en.pptx) · [PDF](hitechcloud-vneid-sdk-en.pdf)

## Identity checks without writing the crypto yourself

| Before | With this project |
| --- | --- |
| Chip requests must be signed with RSA-SHA256 by hand | verifyChip signs with your CSK key |
| A result is used before its signature is checked | verifyJws checks ES256 with the C06 public key |
| Each VNeID service has its own paths and codes | Eight resources with clear method names |

## Eight resources in every language

<img src="images/features-en.png" alt="Chip ID card; Data sharing; Face matching; VNeID sign-in; Organisations; Certificates">

## How a citizen shares data

<img src="images/flow-en.png" alt="Start → Consent → Read → Verify">

## One folder per language

| Part | What it does |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 or newer |
| Python | sdk/python, Python 3.8 or newer |
| PHP | sdk/php, PHP 8.0 or newer |
| Go | sdk/go, Go 1.21 or newer |
| Java | sdk/java, Java 11 or newer |
| mcp, openapi.json | MCP server for AI assistants and the API specification |

## First call on the sandbox

1. Ask HiTechCloud for a sandbox API key and target code
2. Install the SDK from this repository
3. Start a data-share transaction with a test ID number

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

## Read before production

- **Personal data.** You need consent and a legal basis; using the SDK does not make an application compliant by itself
- **Short transactions.** A transaction lives 30 minutes and allows three getTransaction calls
- **Not on public registries yet.** Install from the git tag or build from source; the README lists the command for each language

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-vneid-sdk-en.pdf)
