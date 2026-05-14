# Group Members - Lab 2 Product Comparison

## Nhóm

| Họ tên | Mã học viên | Vai trò |
|---|---|---|
| Nguyễn Công Hùng | 2A202600140 | Test GitHub Copilot, tổng hợp S1-S3 |
| Hà Huy Hoàng | 2A202600054 | Test Claude Code, tổng hợp S4-S5 |

## Ngành chọn

- Ngành: [B] Lập trình
- Sản phẩm A: GitHub Copilot
- Sản phẩm B: Claude Code
- Nhiệm vụ chung: Viết hàm Python tính khoảng cách Levenshtein + unit test
- Gói test giả định/ghi nhận: Copilot Free + Claude Code/Claude.ai Free hoặc Pro có giới hạn sử dụng

## Prompt dùng chung

```text
Write a Python function levenshtein_distance(a: str, b: str) -> int to calculate the Levenshtein edit distance between two strings using dynamic programming.

Requirements:
- Use type hints.
- Add a clear docstring.
- Include pytest unit tests for:
  1. two equal strings
  2. empty string cases
  3. insertion
  4. deletion
  5. substitution
  6. a common example: kitten -> sitting
  7. unicode/Vietnamese text
- Explain the time and space complexity.
```
