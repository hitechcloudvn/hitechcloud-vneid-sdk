# Release Process / Quy trình phát hành

[English](#english) | [Tiếng Việt](#tiếng-việt)

Repositories / Kho lưu trữ:
**GitHub:** <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk> ·
**GitLab:** <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk>

---

## English

Releases are built and published by CI/CD — **never build release artifacts locally**.
Pushing a `v*` tag triggers the release pipelines on both platforms:

- GitHub Actions `.github/workflows/release.yml` → GitHub Release
- GitLab CI `.gitlab-ci.yml` (`release` job) → GitLab Release

Both extract the release notes from the matching `## [X.Y.Z]` section of `CHANGELOG.md`.

### Versioning

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html):
`MAJOR.MINOR.PATCH` (e.g. `1.0.0`, `1.1.0`, `1.0.1`). Tags are prefixed with `v`
(e.g. `v1.0.0`).

### Release steps

1. **Update `CHANGELOG.md`**: move the entries under
   `## [Unreleased] / [Chưa phát hành]` into a new section
   `## [X.Y.Z] - YYYY-MM-DD`, then leave `## [Unreleased] / [Chưa phát hành]`
   empty for future work.
2. **Bump versions** in the manifests (keep them in sync):
   - `sdk/nodejs/package.json` → `"version"`
   - `sdk/python/pyproject.toml` → `version`
   - `sdk/java/pom.xml` → `<version>`
   - `mcp/package.json` → `"version"`
   - (`sdk/php/composer.json` and `sdk/go/go.mod` carry no version field)
3. **Commit** on `main`:

   ```
   chore: release vX.Y.Z
   ```

4. **Tag and push** (no force-push, ever):

   ```bash
   git tag vX.Y.Z
   git push origin main --tags
   ```

5. **CI does the rest**: builds, tests, extracts notes from `CHANGELOG.md`,
   and publishes the GitHub Release and GitLab Release for `vX.Y.Z`.

### Release notes extraction

The release jobs extract the notes with `awk`, from `## [X.Y.Z]` up to the next
`## [` heading. Keep the `CHANGELOG.md` heading format exactly:

```markdown
## [1.0.0] - 2026-11-16

### Added / Thêm mới

- ...
```

### Rules

- **Never** `git push -f`. History is preserved; fix forward instead.
- Only publish from CI — do not create releases or artifacts from a local machine.
- All five SDKs share one version number per repository release.
- After releasing, verify the Releases pages:
  - <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/releases>
  - <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk/-/releases>

---

## Tiếng Việt

Releases được CI/CD build và phát hành — **không bao giờ build gói phát hành ở máy cục bộ**.
Đẩy tag `v*` sẽ kích hoạt pipeline phát hành trên cả hai nền tảng:

- GitHub Actions `.github/workflows/release.yml` → GitHub Release
- GitLab CI `.gitlab-ci.yml` (job `release`) → GitLab Release

Cả hai trích xuất ghi chú phát hành từ mục `## [X.Y.Z]` tương ứng trong `CHANGELOG.md`.

### Quản lý phiên bản

Dự án tuân thủ [Semantic Versioning](https://semver.org/spec/v2.0.0.html):
`MAJOR.MINOR.PATCH` (ví dụ `1.0.0`, `1.1.0`, `1.0.1`). Tag có tiền tố `v`
(ví dụ `v1.0.0`).

### Các bước phát hành

1. **Cập nhật `CHANGELOG.md`**: chuyển các mục dưới
   `## [Unreleased] / [Chưa phát hành]` vào mục mới
   `## [X.Y.Z] - YYYY-MM-DD`, sau đó để trống `## [Unreleased] / [Chưa phát hành]`
   cho các thay đổi sau.
2. **Tăng phiên bản** trong các manifest (giữ đồng bộ):
   - `sdk/nodejs/package.json` → `"version"`
   - `sdk/python/pyproject.toml` → `version`
   - `sdk/java/pom.xml` → `<version>`
   - `mcp/package.json` → `"version"`
   - (`sdk/php/composer.json` và `sdk/go/go.mod` không có trường version)
3. **Commit** trên `main`:

   ```
   chore: release vX.Y.Z
   ```

4. **Tag và đẩy** (không bao giờ force-push):

   ```bash
   git tag vX.Y.Z
   git push origin main --tags
   ```

5. **CI làm phần còn lại**: build, test, trích xuất ghi chú từ `CHANGELOG.md`,
   và phát hành GitHub Release cùng GitLab Release cho `vX.Y.Z`.

### Trích xuất ghi chú phát hành

Các job phát hành trích xuất ghi chú bằng `awk`, từ `## [X.Y.Z]` cho tới tiêu đề
`## [` kế tiếp. Giữ nguyên định dạng tiêu đề trong `CHANGELOG.md`:

```markdown
## [1.0.0] - 2026-11-16

### Added / Thêm mới

- ...
```

### Quy tắc

- **Không bao giờ** `git push -f`. Lịch sử được giữ nguyên; sửa tiến về phía trước.
- Chỉ phát hành từ CI — không tạo release hay gói từ máy cục bộ.
- Cả năm SDK dùng chung một số phiên bản cho mỗi release của repository.
- Sau khi phát hành, kiểm tra trang Releases:
  - <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk/releases>
  - <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk/-/releases>
