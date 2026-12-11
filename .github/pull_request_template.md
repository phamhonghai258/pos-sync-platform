## What
<!-- PR này làm gì? 1–3 gạch đầu dòng, viết theo kết quả chứ không kể lại code -->
-

## Why
<!-- Vấn đề / yêu cầu nghiệp vụ nào dẫn tới thay đổi này? Liên kết task trong plan (VD: Tuần 1 – Ngày 2) -->
-

## How
<!-- Cách làm và các quyết định kỹ thuật chính. Có phương án nào đã cân nhắc nhưng bỏ không? Vì sao? -->
- Approach:
- Trade-off / alternative đã cân nhắc:

## How to test
<!-- Các bước để reviewer tự chạy và kiểm tra được -->
1. `pnpm install`
2.
- [ ] Unit test pass (`pnpm test`)
- [ ] Lint pass (`pnpm lint`)
- [ ] Đã chạy thử local / Docker Compose

## Screenshots / Logs / Metrics
<!-- Response API, log, kết quả k6 (p95, RPS, CCU) nếu có. Xoá mục này nếu không áp dụng -->

## Interview notes
<!-- 1–2 câu "kể được khi phỏng vấn": khó khăn gặp phải, cách giải quyết, bài học. Nếu có thể, so sánh với cách làm bên Magento -->
- Challenge:
- Solution:
- Learned:

## Checklist
- [ ] Tên PR / commit theo Conventional Commits (`feat:`, `fix:`, `chore:`...)
- [ ] TypeScript strict, không dùng `any` khi không cần thiết
- [ ] Không commit secret / `.env`
- [ ] Đã cập nhật README / docs nếu cần