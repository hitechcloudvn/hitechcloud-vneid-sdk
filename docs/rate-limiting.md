# Rate Limiting / Giới hạn tần suất

[English](#english) | [Tiếng Việt](#tiếng-việt)

Repositories / Kho lưu trữ: **GitHub:** <https://github.com/hitechcloudvn/hitechcloud-vneid-sdk> · **GitLab:** <https://gitlab.com/hitechcloudvn/hitechcloud-vneid-sdk>

---

## English

### Principles

- Each `api_key` and each service (`service-code`) has its own quota, configured by HiTechCloud.
- Exceeding the quota returns **HTTP 429** with a `Retry-After` header (seconds).
- Business code `-16` ("Service quota exceeded") also indicates you have hit the ceiling.

### Transaction constraints

| Constraint | Value |
|------------|-------|
| `transactionId` validity | 30 minutes |
| Max `get-transaction` calls | 3 per transaction |
| Allowed `request_time` drift | ≤ 2 minutes vs. platform clock |
| Consent-withdrawal result deadline | ≤ 72 hours |

### Automatic SDK handling

The SDK auto-retries on **429** and **5xx** per the `retries` setting (default 3):

- On 429: wait exactly the seconds given in `Retry-After`, then retry.
- On 5xx / connection errors: exponential backoff (`2^attempt` seconds).
- When retries are exhausted: raises `RateLimitError` (with `retry_after`) or `ServerError`.

```python
client = VNeIDClient(api_key="...", retries=5, timeout=30)
```

```ts
const client = new VNeIDClient({ apiKey: "...", retries: 5, timeout: 30000 });
```

### Recommendations

- Use a **unique** `request_id` for each request to avoid being treated as a duplicate (`-2`).
- Keep server clocks in sync (NTP) so `request_time` does not drift more than 2 minutes.
- Do not call `get-transaction` more than 3 times; cache the result you have fetched.
- For `-4` / `-14`: wait and retry; for `-5..-9`, `-17..-20`: stop and fix the root cause.

## Tiếng Việt

### Nguyên tắc

- Mỗi `api_key` và mỗi dịch vụ (`service-code`) có hạn mức riêng do HiTechCloud cấu hình.
- Vượt hạn mức trả về **HTTP 429** kèm header `Retry-After` (giây).
- Mã nghiệp vụ `-16` ("Dịch vụ vượt quá hạn mức cho phép") cũng cho biết bạn đã chạm trần.

### Ràng buộc giao dịch

| Ràng buộc | Giá trị |
|-----------|---------|
| Hiệu lực `transactionId` | 30 phút |
| Số lần gọi `get-transaction` tối đa | 3 lần / giao dịch |
| Lệch thời gian `request_time` cho phép | ≤ 2 phút so với giờ nền tảng |
| Thời hạn trả kết quả rút đồng ý | ≤ 72 giờ |

### SDK tự động xử lý

SDK tự retry khi gặp **429** và **5xx** theo cấu hình `retries` (mặc định 3):

- Với 429: chờ đúng số giây trong `Retry-After` rồi thử lại.
- Với 5xx / lỗi kết nối: exponential backoff (`2^attempt` giây).
- Hết số lần retry: ném `RateLimitError` (có `retry_after`) hoặc `ServerError`.

```python
client = VNeIDClient(api_key="...", retries=5, timeout=30)
```

```ts
const client = new VNeIDClient({ apiKey: "...", retries: 5, timeout: 30000 });
```

### Khuyến nghị

- Dùng `request_id` **duy nhất** cho mỗi yêu cầu để tránh bị coi là trùng (`-2`).
- Đồng bộ đồng hồ máy chủ (NTP) để `request_time` không lệch quá 2 phút.
- Không gọi lại `get-transaction` quá 3 lần; cache kết quả đã lấy.
- Với mã `-4` / `-14`: chờ rồi thử lại; với `-5..-9`, `-17..-20`: dừng và khắc phục nguyên nhân.
