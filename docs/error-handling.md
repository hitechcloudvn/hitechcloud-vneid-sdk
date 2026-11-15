# Error Handling / Xử lý lỗi

[English](#english) | [Tiếng Việt](#tiếng-việt)

Repositories / Kho lưu trữ: **GitHub:** <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk> · **GitLab:** <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk>

---

## English

The platform uses several layers of error codes: HTTP status, `exitcode` (eID), and
`responseCode`/`resultCode` (VNeID). Rely on the **code** (stable) rather than the message.

### SDK exception hierarchy

| Class | When |
|-------|------|
| `HiTechCloudVNeIDError` | Base class for all SDK errors |
| `AuthenticationError` | HTTP 401 — invalid token/signature/license_id |
| `AuthorizationError` | HTTP 403 — IP outside whitelist, connection suspended |
| `NotFoundError` | HTTP 404 |
| `ValidationError` | HTTP 400 — missing or malformed field |
| `RateLimitError` | HTTP 429 — has the `retry_after` attribute |
| `BiometricError` | HTTP 501 — biometric verification error |
| `ServerError` | HTTP 500/503 |

```python
from hitechcloud_vneid import VNeIDClient
from hitechcloud_vneid.exceptions import (
    AuthenticationError, RateLimitError, ValidationError, HiTechCloudVNeIDError,
)

try:
    tx = client.data_share.get_transaction(txn_id)
except RateLimitError as e:
    print("Thử lại sau", e.retry_after, "giây")
except AuthenticationError:
    print("api_key hoặc chữ ký không hợp lệ")
except HiTechCloudVNeIDError as e:
    print("Lỗi:", e.message, e.status_code)
```

### HTTP codes

| HTTP | Meaning |
|------|---------|
| 200 | Success |
| 400 | Missing required field / malformed field (eID) |
| 401 | Token expired; invalid signature/license_id |
| 403 | Forbidden; IP outside whitelist; connection suspended |
| 404 | Requested resource does not exist |
| 500 | Server error |
| 501 | Biometric error |
| 503 | Service temporarily unavailable |

### `exitcode` — eID business codes (HTTP 200)

| exitcode | Content |
|----------|---------|
| 0 | Success — DS Certificate valid |
| 1 | Invalid CCCD number |
| 2 | Malformed license_id |
| 3 | Invalid device_type |
| 4 | Invalid dia_chi |
| 6 | Certificate on the chip is invalid |
| 7 | Invalid connection account |
| 9 | License expired |
| 11 | Invalid credentials |

### `responseCode` / `resultCode` — VNeID services

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Citizen approved sharing |
| 2 | Citizen declined sharing |
| -1 | Could not retrieve information |
| -4 | Transaction in progress, retry later |
| -5 | Invalid input |
| -7 | Service not found |
| -9 | Transaction id not found |
| -11 | Citizen declined sharing (on get-transaction) |
| -14 | Timeout |
| -16 | Service quota exceeded |
| -17 | Invalid citizen information (level 1, expired CCCD…) |

### Retry strategy

- **Do not retry**: 400/401/403 and codes `-5..-9`, `-17..-20`.
- **Retryable (backoff)**: 500/503 and `-4`, `-14`. The SDK auto-retries 429/5xx per the
  `retries` setting (default 3) with exponential backoff; 429 honors the `Retry-After` header.

## Tiếng Việt

Nền tảng dùng nhiều lớp mã lỗi: HTTP status, `exitcode` (eID), và `responseCode`/`resultCode`
(VNeID). Hãy dựa vào **mã** (ổn định) thay vì message.

### Phân cấp exception của SDK

| Lớp | Khi nào |
|-----|---------|
| `HiTechCloudVNeIDError` | Lớp cơ sở cho mọi lỗi SDK |
| `AuthenticationError` | HTTP 401 — token/chữ ký/license_id không hợp lệ |
| `AuthorizationError` | HTTP 403 — IP ngoài whitelist, tạm ngừng kết nối |
| `NotFoundError` | HTTP 404 |
| `ValidationError` | HTTP 400 — thiếu/sai định dạng trường |
| `RateLimitError` | HTTP 429 — có thuộc tính `retry_after` |
| `BiometricError` | HTTP 501 — lỗi xác thực sinh trắc học |
| `ServerError` | HTTP 500/503 |

```python
from hitechcloud_vneid import VNeIDClient
from hitechcloud_vneid.exceptions import (
    AuthenticationError, RateLimitError, ValidationError, HiTechCloudVNeIDError,
)

try:
    tx = client.data_share.get_transaction(txn_id)
except RateLimitError as e:
    print("Thử lại sau", e.retry_after, "giây")
except AuthenticationError:
    print("api_key hoặc chữ ký không hợp lệ")
except HiTechCloudVNeIDError as e:
    print("Lỗi:", e.message, e.status_code)
```

### Mã HTTP

| HTTP | Ý nghĩa |
|------|---------|
| 200 | Thành công |
| 400 | Thiếu trường bắt buộc / sai định dạng (eID) |
| 401 | Token hết hạn; chữ ký/license_id không hợp lệ |
| 403 | Không có quyền; IP ngoài whitelist; tạm ngừng kết nối |
| 404 | Địa chỉ yêu cầu không tồn tại |
| 500 | Lỗi máy chủ |
| 501 | Lỗi sinh trắc học |
| 503 | Dịch vụ tạm thời không khả dụng |

### `exitcode` — nghiệp vụ eID (HTTP 200)

| exitcode | Nội dung |
|----------|----------|
| 0 | Thành công — DS Certificate hợp lệ |
| 1 | Số CCCD không hợp lệ |
| 2 | license_id sai định dạng |
| 3 | device_type không hợp lệ |
| 4 | dia_chi không hợp lệ |
| 6 | Chứng thư trên chip không hợp lệ |
| 7 | Tài khoản kết nối không hợp lệ |
| 9 | Giấy phép hết hạn |
| 11 | Invalid credentials |

### `responseCode` / `resultCode` — dịch vụ VNeID

| Code | Ý nghĩa |
|------|---------|
| 0 | Thành công |
| 1 | Công dân đồng ý chia sẻ |
| 2 | Công dân không đồng ý chia sẻ |
| -1 | Không lấy được thông tin |
| -4 | Giao dịch đang xử lý, thử lại sau |
| -5 | Đầu vào không hợp lệ |
| -7 | Không tìm thấy dịch vụ |
| -9 | Không tìm thấy mã giao dịch |
| -11 | Công dân không đồng ý chia sẻ (khi get-transaction) |
| -14 | Timeout |
| -16 | Vượt hạn mức dịch vụ |
| -17 | Thông tin công dân không hợp lệ (Mức 1, hết hạn CCCD…) |

### Chiến lược retry

- **Không retry**: 400/401/403 và các mã `-5..-9`, `-17..-20`.
- **Có thể retry (backoff)**: 500/503 và `-4`, `-14`. SDK tự retry 429/5xx theo cấu hình
  `retries` (mặc định 3) với exponential backoff; 429 tôn trọng header `Retry-After`.
