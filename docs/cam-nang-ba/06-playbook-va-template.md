# 06 · Playbook & Template — Bộ công cụ dùng ngay

[← 05 · Dự án xuyên suốt](05-du-an-xuyen-suot.md) · [Về mục lục](README.md)

---

> Tất cả biểu mẫu dưới đây bám sát chuẩn trong repo Superpowers nhưng đã việt hóa & điều chỉnh cho BA doanh nghiệp. Copy về, điền vào, dùng.

## Mục lục nhanh

1. [Checklist khởi động phiên làm việc với AI agent](#1-checklist-khởi-động-phiên)
2. [Ngân hàng câu hỏi khai thác (brainstorming)](#2-ngân-hàng-câu-hỏi-khai-thác)
3. [Template Spec / Design Doc](#3-template-spec--design-doc)
4. [Template Plan (task bite-sized)](#4-template-plan)
5. [Template Acceptance Criteria (BDD)](#5-template-acceptance-criteria-bdd)
6. [Prompt giao việc cho Implementer agent](#6-prompt-giao-việc-cho-implementer-agent)
7. [Prompt Review 2 tầng](#7-prompt-review-2-tầng)
8. [Template SOP/Skill cho AI agent doanh nghiệp](#8-template-sopskill-cho-ai-agent)
9. [Checklist Verification trước khi nói "xong"](#9-checklist-verification)
10. [Template RCA debug có hệ thống](#10-template-rca-debug)
11. [Bảng "cờ đỏ" tự soi](#11-bảng-cờ-đỏ-tự-soi)

---

## 1. Checklist khởi động phiên

```markdown
- [ ] Đã nạp/đính kèm bộ SOP nội bộ vào ngữ cảnh khởi đầu của agent?
- [ ] Đã xác định đây là việc "sáng tạo" (cần brainstorm trước) hay "tra cứu"?
- [ ] Quy tắc 1%: có bất kỳ SOP nào có thể áp dụng? → kích hoạt để kiểm tra.
- [ ] Đã tạo TodoWrite cho checklist của SOP đang dùng?
- [ ] Đã thông báo: "Đang dùng [SOP] để [mục đích]"?
```

---

## 2. Ngân hàng câu hỏi khai thác

> Quy tắc: **một câu mỗi lần**, ưu tiên trắc nghiệm. Mục tiêu: làm rõ *purpose / constraints / success criteria*.

**Về mục đích & giá trị**
- "Bài toán cốt lõi cần giải là gì? Ai đau nhất với vấn đề này?"
- "Nếu chỉ làm được *một* thứ trong phiên bản đầu, đó nên là gì?"

**Về phạm vi (chống scope creep)**
- "Cái gì *chắc chắn nằm ngoài* phạm vi lần này?"
- "Yêu cầu này là một hệ thống hay nhiều hệ con? (nếu nhiều → phân rã)"

**Về quy tắc nghiệp vụ**
- "Ai được phép làm hành động X? Có ngoại lệ không?"
- "Khi [điều kiện biên] xảy ra, hệ thống nên: (A) chặn / (B) cảnh báo / (C) cho qua + ghi log?"

**Về tiêu chí thành công**
- "Làm sao chúng ta *biết* nó thành công? Đo bằng gì?"
- "Định nghĩa 'xong' cho tính năng này là gì?"

**Về phương án (luôn đưa 2–3)**
- "Tôi thấy 3 hướng: [1/2/3]. Tôi nghiêng về [1] vì [lý do]. Anh/chị thấy sao?"

---

## 3. Template Spec / Design Doc

> Lưu tại `docs/.../specs/YYYY-MM-DD-<chủ-đề>-design.md` và commit/lưu vết phiên bản.

```markdown
# [Tên tính năng] — Design / Spec
Ngày: YYYY-MM-DD · Tác giả (BA): … · Trạng thái: Draft/Đã duyệt

## 1. Mục tiêu
[Một câu: tính năng này xây gì, cho ai, giải vấn đề gì]

## 2. Phạm vi
- Trong phạm vi: …
- Ngoài phạm vi (YAGNI): …

## 3. Phương án đã cân nhắc
| Phương án | Mô tả | Trade-off | Chọn? |
|---|---|---|---|

## 4. Kiến trúc & luồng dữ liệu
[Sơ đồ + 2–3 câu mô tả các đơn vị, ranh giới, interface]

## 5. Quy tắc nghiệp vụ (BR)
- BR-01: …
- BR-02: …

## 6. Xử lý lỗi & biên
[Mỗi tình huống biên → hành vi mong đợi]

## 7. Chiến lược kiểm thử
[Unit/integration/UAT; AC chính]

## 8. Phụ thuộc & rủi ro
[Hệ thống liên quan, dữ liệu, tuân thủ/PII]
```

**Tự rà spec (bắt buộc trước khi trình duyệt):**
```markdown
- [ ] Không còn TBD/TODO/đoạn mơ hồ
- [ ] Các mục không mâu thuẫn nhau
- [ ] Scope đủ gọn cho MỘT plan (nếu không → phân rã)
- [ ] Không yêu cầu nào hiểu được theo 2 nghĩa
```

---

## 4. Template Plan

> Header bắt buộc + task bite-sized (mỗi bước 2–5 phút). Lưu `docs/.../plans/YYYY-MM-DD-<tên>.md`.

````markdown
# [Tên] — Implementation Plan
> Dùng subagent-driven-development hoặc executing-plans. Bước dùng checkbox [ ].
**Goal:** … **Architecture:** … **Tech Stack:** …
---
## Cấu trúc file (chốt phân rã trước khi định task)
- `path/a.ext` — trách nhiệm…
- `path/b.ext` — trách nhiệm…

### Task N: [Tên]
**Files:** Create/Modify/Test: `đường/dẫn`
- [ ] Bước 1: Viết test fail   ← (code thật)
- [ ] Bước 2: Chạy test → FAIL (lệnh + output kỳ vọng)
- [ ] Bước 3: Code tối thiểu   ← (code thật)
- [ ] Bước 4: Chạy test → PASS
- [ ] Bước 5: Commit (lệnh git thật)
````

**Cấm (lỗi plan):** "TBD/TODO", "thêm xử lý lỗi phù hợp", "viết test cho phần trên" (không kèm code), "tương tự Task N", tham chiếu type/hàm chưa định nghĩa.

**Tự rà plan:** ✔ mỗi yêu cầu spec có task · ✔ không placeholder · ✔ tên type/hàm nhất quán giữa các task.

---

## 5. Template Acceptance Criteria (BDD)

> Viết AC *trước* khi xây — đây là "test-first" của BA.

```gherkin
Tính năng: Duyệt đơn nghỉ phép 2 cấp

  Kịch bản: Nghỉ ≤ 3 ngày chỉ cần quản lý duyệt
    Cho rằng nhân viên có đơn nghỉ 2 ngày ở trạng thái "PendingManager"
    Khi quản lý trực tiếp bấm "Duyệt"
    Thì đơn chuyển sang "Approved"
    Và số phép còn lại bị trừ 2 ngày

  Kịch bản: Nghỉ > 3 ngày cần HR duyệt thêm
    Cho rằng nhân viên có đơn nghỉ 5 ngày ở trạng thái "PendingManager"
    Khi quản lý bấm "Duyệt"
    Thì đơn chuyển sang "PendingHR"   # chưa trừ số dư
```

---

## 6. Prompt giao việc cho Implementer agent

> Nguyên tắc: **tự đủ** (full text + ngữ cảnh curate sẵn), agent KHÔNG đọc lịch sử phiên.

```markdown
## Bối cảnh (curate sẵn)
Bạn đang xây [module] trong [dự án]. Task này nằm ở [vị trí trong luồng].
Quy tắc nghiệp vụ liên quan: [dán BR-xx nguyên văn].
Type/interface đã định nghĩa ở task trước: [dán nguyên văn].

## Nhiệm vụ
[Dán FULL TEXT của task từ plan — gồm files, các bước, code]

## Ràng buộc
- Tuân thủ TDD: viết test → xem fail → code tối thiểu → xem pass → commit.
- Chỉ động vào file được liệt kê. Không refactor ngoài phạm vi (YAGNI).
- Nếu thiếu thông tin → HỎI trước khi làm.

## Đầu ra mong đợi
Báo trạng thái: DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED,
kèm: tóm tắt thay đổi, kết quả test (số pass/fail), commit SHA.
```

---

## 7. Prompt Review 2 tầng

> Thứ tự bắt buộc: **Spec compliance TRƯỚC**, Code quality SAU.

**Tầng 1 — Spec Reviewer:**
```markdown
So sánh thay đổi (từ {BASE_SHA} đến {HEAD_SHA}) với yêu cầu sau:
[dán spec/BR liên quan]
Trả lời: (1) Mọi yêu cầu đã hiện thực? (2) Có gì THỪA so với yêu cầu?
Kết luận: ✅ Đúng spec / ❌ Liệt kê thiếu & thừa.
KHÔNG bình về chất lượng code ở bước này.
```

**Tầng 2 — Quality Reviewer (chỉ chạy sau khi Tầng 1 ✅):**
```markdown
Review chất lượng thay đổi từ {BASE_SHA} đến {HEAD_SHA}.
Phân loại issue: Critical (phải sửa) / Important (nên sửa) / Minor (ghi nhận).
Soi: xử lý lỗi, biên, đặt tên, trùng lặp, bảo mật, độ phủ test.
Luôn nêu điểm tốt trước khi nêu issue.
```

**Khi nhận review** (cho chính bạn/agent): KHÔNG "You're right!"/"Thanks!". Hãy: đọc hết → diễn đạt lại → kiểm chứng với codebase → sửa từng cái → phản biện nếu sai (có lý lẽ kỹ thuật).

---

## 8. Template SOP/Skill cho AI agent

> Dùng khi bạn (Agentic AI BA) viết quy trình mà agent doanh nghiệp phải tuân thủ.

```markdown
---
name: ten-sop-co-gach-noi
description: Use when [TÌNH HUỐNG KÍCH HOẠT cụ thể — KHÔNG tóm tắt quy trình]
---
# [Tên SOP]
## Iron Law
[Một câu mệnh lệnh không thể lách. VD: "KHÔNG hoàn tiền > X mà không có phê duyệt cấp 2."]

## Khi nào dùng / không dùng
[Triệu chứng, ngữ cảnh]

## Các bước bắt buộc
1. … (buộc thứ tự bằng "TRƯỚC khi…")
2. …

## Bảng ngụy biện (điền từ kết quả test RED)
| Cái cớ | Bác bỏ |
|---|---|
| "Đang gấp" | Khẩn cấp không bỏ qua bước kiểm tra |

## Cờ đỏ — DỪNG lại nếu nghĩ:
- "Trường hợp này chắc ngoại lệ…"
- "Làm nhanh cho xong…"
```

**Quy trình tạo SOP (TDD cho prompt):**
```markdown
- [ ] RED: chạy 3+ kịch bản áp lực KHI CHƯA có SOP → ghi ngụy biện verbatim
- [ ] GREEN: viết SOP nhắm đúng các ngụy biện đó → chạy lại, agent tuân thủ
- [ ] REFACTOR: tìm ngụy biện mới → thêm counter → lặp tới khi "không thể lách"
- [ ] Ghi bảng KPI tuân thủ (trước/sau)
```

---

## 9. Checklist Verification

> Iron Law: *chưa chạy lệnh kiểm chứng trong tin nhắn này thì KHÔNG được nói "pass".*

```markdown
Trước MỌI tuyên bố "xong/đã sửa/pass":
- [ ] Lệnh nào CHỨNG MINH điều này? → đã chạy ĐẦY ĐỦ (không phải lần trước)?
- [ ] Đã đọc TOÀN BỘ output, kiểm exit code, đếm số fail?
- [ ] "Bug đã sửa" → đã test lại ĐÚNG triệu chứng gốc?
- [ ] "Regression test hoạt động" → đã làm red-green (revert fix thấy fail)?
- [ ] "Agent báo xong" → đã tự kiểm chứng bằng diff/dữ liệu thực?
- [ ] "Đủ yêu cầu" → đã đối chiếu từng dòng spec (không chỉ 'test pass')?
```

Cờ đỏ ngôn ngữ cần tránh khi *chưa* có bằng chứng: "should", "probably", "seems", "Great!", "Perfect!", "Done!".

---

## 10. Template RCA debug

> Iron Law: KHÔNG vá khi chưa tìm ra gốc rễ. 4 phase.

```markdown
## Phase 1 · Điều tra gốc rễ
- Thông báo lỗi (đọc kỹ, đủ stack trace): …
- Tái hiện được không? Các bước: …
- Thay đổi gần đây (git diff/commit): …
- [Hệ nhiều thành phần] thêm log ở từng ranh giới → lỗi gãy ở tầng nào: …

## Phase 2 · Phân tích mẫu
- Ví dụ tương tự ĐANG chạy đúng: …
- Khác biệt giữa cái chạy & cái hỏng (liệt kê hết, dù nhỏ): …

## Phase 3 · Giả thuyết
- "Tôi cho rằng [X] là gốc rễ vì [Y]"
- Test tối thiểu, 1 biến: …

## Phase 4 · Sửa
- [ ] Viết test tái hiện bug (fail)
- [ ] Sửa GỐC RỄ (1 thay đổi, không "tiện tay")
- [ ] Verify: test pass, không vỡ test khác

## Nếu ≥3 lần fix vẫn lỗi → DỪNG, nghi vấn KIẾN TRÚC, bàn với người.
```

---

## 11. Bảng "cờ đỏ" tự soi

| Bối cảnh | Suy nghĩ cờ đỏ | Phải làm |
|---|---|---|
| Bắt đầu việc | "Đơn giản thôi, khỏi spec" | Vẫn brainstorm + trình design (ngắn cũng được) |
| Code/giao việc | "Test sau cũng được" | Viết AC/test trước |
| Debug | "Cứ thử đổi X xem sao" | Về Phase 1, tìm gốc rễ |
| Sắp báo cáo | "Chắc là pass rồi" | Chạy lệnh, đọc output, rồi mới nói |
| Nhận review | "You're absolutely right!" | Bỏ. Kiểm chứng rồi sửa, để code nói |
| Scope | "Thêm tính năng này cho 'pro'" | YAGNI — ai cần *bây giờ*? |
| Agent báo xong | "Tin agent" | Kiểm chứng độc lập bằng diff/dữ liệu |

---

## Kết

Bạn đã có: hiểu **cốt lõi triết lý** (01), **bộ máy skills** (02), **quy trình 7 chặng** (03), **ánh xạ nghề BA** (04), **dự án mẫu chạy thật** (05), và **bộ template dùng ngay** (06).

Tinh thần xuyên suốt — gói trong 4 câu của tác giả:

> **Test trước · Quy trình thay phỏng đoán · Đơn giản là mục tiêu · Bằng chứng thay lời nói.**

[↑ Về mục lục](README.md)
