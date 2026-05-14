# Lab 2 - Research Notes and Test Protocol

## 1. Test setup

- Ngành: Lập trình
- Nhiệm vụ chung: Viết hàm Python tính Levenshtein distance bằng dynamic programming và unit test bằng pytest.
- Sản phẩm A: GitHub Copilot
- Sản phẩm B: Claude Code
- Tiêu chí đánh giá: entry point, workflow fit, chất lượng output, trust signals, giới hạn gói free/pro, moat và data flywheel.

## 2. Prompt dùng chung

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

## 3. Expected output benchmark

Một câu trả lời tốt cần có:

- Hàm xử lý đúng base case chuỗi rỗng.
- DP table hoặc optimized DP một chiều rõ ràng.
- Unit test đủ 7 nhóm yêu cầu.
- Test `kitten` -> `sitting` bằng 3.
- Không bịa dependency ngoài `pytest`.
- Nêu đúng complexity: O(mn) time; O(mn) hoặc O(min(m,n)) space tùy cách cài đặt.

## 4. Nguồn public dùng trong phân tích

1. GitHub Copilot Plans, https://github.com/features/copilot/plans
2. GitHub Docs - Copilot individual plans, https://docs.github.com/en/copilot/concepts/billing/individual-plans
3. Microsoft FY2024 Q2 Earnings, https://www.microsoft.com/en-us/investor/events/fy-2024/earnings-fy-2024-q2
4. Microsoft 2024 Annual Report, https://www.microsoft.com/investor/reports/ar24/index.html
5. Claude Pricing, https://claude.com/pricing
6. Claude Code Product, https://claude.com/product/claude-code
7. Claude Code Docs Overview, https://code.claude.com/docs/en/overview
8. Anthropic - Higher limits announcement, https://www.anthropic.com/news/higher-limits-spacex

## 5. Cảnh báo trung thực

Nội dung slide không giả mạo ảnh chụp. Các vị trí ảnh đã ghi rõ `[CHÈN ẢNH THẬT]`. Nhóm cần tự chụp khi chạy thực tế để đạt đúng yêu cầu evidence của repo.
