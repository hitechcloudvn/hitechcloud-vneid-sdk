# Contributing / Hướng dẫn đóng góp

[English](#english) | [Tiếng Việt](#tiếng-việt)

Repositories / Kho lưu trữ:
**GitHub:** <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk> ·
**GitLab:** <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk>

---

## English

Thank you for your interest in contributing to the HiTechCloud VNeID SDK!

### Getting started

1. Fork the repository and clone your fork.
2. Create a feature branch: `git checkout -b feature/my-change`.
3. Make your changes (see the language sections below for local test commands).
4. Ensure all tests pass and docs are updated.
5. Open a Pull Request against `main` (GitHub) or a Merge Request against `main` (GitLab).

### Repository layout

```
sdk/nodejs/    TypeScript SDK (npm: @hitechcloudvn/vneid-sdk)
sdk/python/    Python SDK (PyPI: hitechcloud-vneid)
sdk/php/       PHP SDK (Composer: hitechcloudvn/vneid-sdk)
sdk/go/        Go SDK (module: .../sdk/go)
sdk/java/      Java SDK (Maven: vn.hitechcloud:vneid-sdk)
mcp/           MCP server (npm: @hitechcloudvn/vneid-mcp-server)
examples/      Runnable examples per language
docs/          Project documentation
openapi.json   OpenAPI 3.0 specification
```

### Running tests locally

```bash
# Node.js
cd sdk/nodejs && npm install && npm run build && npm test

# Python
cd sdk/python && pip install -e ".[dev]" && pytest

# PHP
cd sdk/php && composer install && vendor/bin/phpunit

# Go
cd sdk/go && go vet ./... && go test ./...

# Java
cd sdk/java && mvn test
```

CI runs the same commands on every push and pull request (see `.github/workflows/ci.yml`).

### Coding guidelines

- **Do not hardcode** keys, tokens, `api_key`, `license_id` or endpoints outside the
  documented environments (`https://ekyc-c06.hitechcloud.vn`,
  `https://ekyc-c06-sandbox.hitechcloud.vn`).
- Keep public APIs consistent across the five language SDKs: same resource names,
  same method names (camelCase in Node/Java/PHP, snake_case in Python), same behaviour.
- Every user-facing change must update the relevant `docs/` page and the root
  `CHANGELOG.md` under `[Unreleased] / [Chưa phát hành]`.
- **Documentation is bilingual Vietnamese–English**: every doc page uses the
  `## English` / `## Tiếng Việt` layout; code comments stay in English.

### Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add consent withdraw endpoint
fix: correct retry backoff on 429
docs: clarify SSO token exchange
chore: bump dev dependencies
```

### Pull / Merge requests

- Keep PRs/MRs focused: one logical change per request.
- Describe **what** changed and **why**; link related issues.
- CI must be green before review.
- Maintainers may ask for changes to keep the five SDKs in parity.

### Reporting issues

Open an issue on GitHub or GitLab with: SDK language and version, environment
(sandbox/production), a minimal reproduction, and the full error message
(with secrets redacted).

### Security

Never open a public issue for vulnerabilities. Email `support@hitechcloud.vn`
with reproduction details. See the Security section of the README.

### License

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE) of this repository.

---

## Tiếng Việt

Cảm ơn bạn quan tâm đóng góp cho HiTechCloud VNeID SDK!

### Bắt đầu

1. Fork repository và clone về máy.
2. Tạo nhánh tính năng: `git checkout -b feature/my-change`.
3. Thực hiện thay đổi (xem mục từng ngôn ngữ bên dưới để chạy test cục bộ).
4. Đảm bảo mọi test pass và tài liệu được cập nhật.
5. Mở Pull Request tới `main` (GitHub) hoặc Merge Request tới `main` (GitLab).

### Cấu trúc repository

```
sdk/nodejs/    SDK TypeScript (npm: @hitechcloudvn/vneid-sdk)
sdk/python/    SDK Python (PyPI: hitechcloud-vneid)
sdk/php/       SDK PHP (Composer: hitechcloudvn/vneid-sdk)
sdk/go/        SDK Go (module: .../sdk/go)
sdk/java/      SDK Java (Maven: vn.hitechcloud:vneid-sdk)
mcp/           MCP server (npm: @hitechcloudvn/vneid-mcp-server)
examples/      Ví dụ chạy được theo từng ngôn ngữ
docs/          Tài liệu dự án
openapi.json   Đặc tả OpenAPI 3.0
```

### Chạy test cục bộ

```bash
# Node.js
cd sdk/nodejs && npm install && npm run build && npm test

# Python
cd sdk/python && pip install -e ".[dev]" && pytest

# PHP
cd sdk/php && composer install && vendor/bin/phpunit

# Go
cd sdk/go && go vet ./... && go test ./...

# Java
cd sdk/java && mvn test
```

CI chạy đúng các lệnh trên mỗi lần push và pull request (xem `.github/workflows/ci.yml`).

### Quy ước code

- **Không hardcode** khóa, token, `api_key`, `license_id` hay endpoint ngoài các môi
  trường đã ghi trong tài liệu (`https://ekyc-c06.hitechcloud.vn`,
  `https://ekyc-c06-sandbox.hitechcloud.vn`).
- Giữ API công khai nhất quán trên cả năm SDK: cùng tên tài nguyên, cùng tên phương
  thức (camelCase trong Node/Java/PHP, snake_case trong Python), cùng hành vi.
- Mọi thay đổi ảnh hưởng người dùng phải cập nhật trang `docs/` liên quan và
  `CHANGELOG.md` gốc trong mục `[Unreleased] / [Chưa phát hành]`.
- **Tài liệu song ngữ Việt–Anh**: mỗi trang dùng bố cục `## English` / `## Tiếng Việt`;
  comment trong code giữ bằng tiếng Anh.

### Thông điệp commit

Dùng [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add consent withdraw endpoint
fix: correct retry backoff on 429
docs: clarify SSO token exchange
chore: bump dev dependencies
```

### Pull / Merge request

- Giữ PR/MR tập trung: mỗi request một thay đổi logic.
- Mô tả **điều gì** đã thay đổi và **vì sao**; liên kết issue liên quan.
- CI phải xanh trước khi review.
- Maintainer có thể yêu cầu chỉnh sửa để năm SDK luôn đồng bộ.

### Báo lỗi

Mở issue trên GitHub hoặc GitLab với: ngôn ngữ và phiên bản SDK, môi trường
(sandbox/production), ví dụ tái hiện tối thiểu, và thông báo lỗi đầy đủ
(đã che thông tin bí mật).

### Bảo mật

Không bao giờ mở issue công khai về lỗ hổng bảo mật. Gửi email tới
`support@hitechcloud.vn` kèm chi tiết tái hiện. Xem mục Bảo mật trong README.

### Giấy phép

Khi đóng góp, bạn đồng ý rằng các đóng góp của mình được phát hành theo
[Giấy phép MIT](LICENSE) của repository này.
