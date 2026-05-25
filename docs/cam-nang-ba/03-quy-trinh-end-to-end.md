# 03 · Quy trình end-to-end — 7 chặng từ ý tưởng đến bàn giao

[← 02 · Hệ thống Skills](02-he-thong-skills.md) · [Về mục lục](README.md) · [Tiếp: 04 · Ánh xạ vai trò BA →](04-anh-xa-vai-tro-ba.md)

---

## 3.1. Bản đồ toàn cảnh

Đây là "dây chuyền sản xuất" mà README repo mô tả. Mỗi chặng có **cổng** (gate) và **skill phụ trách**.

```mermaid
flowchart TB
    start([Ý tưởng/Yêu cầu thô]) --> S1

    S1["1 · BRAINSTORMING<br/><i>khai thác ý định → spec được duyệt</i>"]
    S1 -->|"🚪 Cổng: user duyệt spec"| S2

    S2["2 · USING-GIT-WORKTREES<br/><i>tạo môi trường cô lập, test baseline xanh</i>"]
    S2 --> S3

    S3["3 · WRITING-PLANS<br/><i>chia task 2–5 phút, có code & cách test</i>"]
    S3 -->|"🚪 Cổng: user duyệt plan + chọn cách thực thi"| S4

    S4["4 · SUBAGENT-DRIVEN / EXECUTING-PLANS<br/><i>thực thi từng task</i>"]
    S4 --> S5

    S5["5 · TEST-DRIVEN-DEVELOPMENT<br/><i>RED-GREEN-REFACTOR trong mỗi task</i>"]
    S5 --> S6

    S6["6 · REQUESTING-CODE-REVIEW<br/><i>review 2 tầng giữa các task</i>"]
    S6 -->|"có lỗi → sửa → review lại"| S5
    S6 --> S7

    S7["7 · FINISHING-A-DEVELOPMENT-BRANCH<br/><i>verify test → chọn merge/PR/giữ/hủy → dọn worktree</i>"]
    S7 --> done([Bàn giao])

    DBG["🐞 systematic-debugging<br/>verification-before-completion"]
    DBG -.->|"kích hoạt khi có sự cố / trước mọi tuyên bố 'xong'"| S5
```

**Hai skill "bao trùm"** không nằm ở một chặng cố định mà *cắt ngang* toàn bộ:
- `systematic-debugging` — bật lên *bất cứ khi nào* gặp bug/hành vi lạ.
- `verification-before-completion` — bật lên *trước mọi* tuyên bố hoàn thành.

---

## 3.2. Chặng 1 — Brainstorming (khai thác → thiết kế)

**Checklist bắt buộc (tạo TodoWrite cho từng mục):**

```mermaid
flowchart TB
    a["1 · Khám phá ngữ cảnh dự án<br/>(files, docs, commit gần đây)"] --> b{"Sắp có câu hỏi<br/>cần hình ảnh?"}
    b -->|"có"| c["2 · Mời 'Visual Companion'<br/>(tin nhắn riêng, không gộp)"]
    b -->|"không"| d
    c --> d["3 · Hỏi làm rõ — MỖI LẦN 1 CÂU<br/>purpose / constraints / success criteria"]
    d --> e["4 · Đề xuất 2–3 phương án + trade-off + khuyến nghị"]
    e --> f["5 · Trình thiết kế theo từng phần<br/>(duyệt sau mỗi phần)"]
    f -->|"chưa ổn → sửa"| f
    f --> g["6 · Viết spec → docs/.../specs/YYYY-MM-DD-topic-design.md → commit"]
    g --> h["7 · Tự rà spec<br/>(placeholder, mâu thuẫn, scope, mơ hồ)"]
    h --> i{"8 · User duyệt<br/>spec đã viết?"}
    i -->|"cần sửa"| g
    i -->|"duyệt ✅"| j["9 · Chuyển sang writing-plans"]
```

**Nguyên tắc vàng của chặng này:**
- **Một câu hỏi mỗi lần** — không dồn dập.
- **Ưu tiên trắc nghiệm** — dễ trả lời hơn câu mở.
- **YAGNI tàn nhẫn** — cắt tính năng thừa khỏi *mọi* thiết kế.
- **Phân rã dự án lớn:** nếu yêu cầu mô tả nhiều hệ con độc lập ("xây nền tảng có chat + lưu file + thanh toán + analytics"), *báo ngay* và giúp tách thành sub-project — mỗi cái có chu trình spec → plan → triển khai riêng.
- **Đích đến duy nhất** của brainstorming là gọi `writing-plans`. Không gọi skill triển khai nào khác.

> 💡 Đây là phần **trùng khít nhất với nghề BA**: elicitation, phân tích phương án, viết & chốt BRD/SRS.

---

## 3.3. Chặng 2 — Git Worktrees (môi trường cô lập)

`using-git-worktrees` đảm bảo công việc mới *không đụng* vào bản chính:

```mermaid
flowchart TB
    a{"Có .worktrees/ hoặc worktrees/?"}
    a -->|"có"| b["Dùng nó (ưu tiên .worktrees)"]
    a -->|"không"| c{"CLAUDE.md có chỉ định?"}
    c -->|"có"| d["Dùng theo CLAUDE.md"]
    c -->|"không"| e["Hỏi user chọn vị trí"]
    b --> f["Verify thư mục đã gitignore"]
    d --> f
    e --> f
    f --> g["Tạo worktree + nhánh mới"]
    g --> h["Tự nhận diện & chạy setup<br/>(npm/cargo/pip/go…)"]
    h --> i{"Test baseline xanh?"}
    i -->|"đỏ"| j["Báo lỗi, hỏi tiếp tục hay điều tra"]
    i -->|"xanh"| k["Báo: sẵn sàng triển khai"]
```

> 💡 **Tương đương BA:** chuẩn bị **môi trường UAT/sandbox** sạch, có baseline đã biết, trước khi đội bắt đầu — để phân biệt "bug mới" với "vốn đã lỗi".

---

## 3.4. Chặng 3 — Writing Plans (kế hoạch chi li)

Triết lý mở đầu: *viết plan như thể người thực thi là "một kỹ sư nhiệt tình nhưng gu kém, không phán đoán, không biết gì về dự án, và ngại test"*. Tức là plan phải **tự đủ**.

**Cấu trúc một task (bite-sized, mỗi bước 2–5 phút):**

```markdown
### Task N: [Tên component]

**Files:**
- Create: `đường/dẫn/chính/xác.py`
- Modify: `đường/dẫn/file-cũ.py:123-145`
- Test: `tests/.../test.py`

- [ ] Bước 1: Viết test fail   ← (kèm code thật)
- [ ] Bước 2: Chạy test, xác nhận FAIL (kèm lệnh + output kỳ vọng)
- [ ] Bước 3: Viết code tối thiểu ← (kèm code thật)
- [ ] Bước 4: Chạy test, xác nhận PASS
- [ ] Bước 5: Commit
```

**Luật "Không Placeholder"** — những thứ *cấm tuyệt đối* xuất hiện (đây là *lỗi plan*):
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "handle edge cases" (chung chung)
- "Write tests for the above" (mà không có code test thật)
- "Similar to Task N" (phải lặp lại code — người đọc có thể đọc lệch thứ tự)
- Tham chiếu tới type/hàm/method chưa được định nghĩa ở bất kỳ task nào

**Tự rà sau khi viết (self-review):**
1. **Spec coverage:** mỗi yêu cầu trong spec có task nào hiện thực không? Liệt kê khoảng trống.
2. **Placeholder scan:** quét các "cờ đỏ" ở trên.
3. **Type consistency:** tên hàm/type/property ở task sau có khớp task trước không? (`clearLayers()` ở Task 3 mà `clearFullLayers()` ở Task 7 là bug.)

**Cổng cuối:** trình 2 lựa chọn thực thi — *Subagent-Driven (khuyến nghị)* hoặc *Inline Execution* — và hỏi user chọn.

> 💡 **Tương đương BA:** đây là **WBS + backlog chi tiết với Acceptance Criteria đầy đủ**, không để chỗ nào "tùy đội tự hiểu".

---

## 3.5. Chặng 4 — Thực thi (Subagent-Driven hoặc Executing-Plans)

Chọn nhánh nào?

```mermaid
flowchart TB
    a{"Có plan?"} -->|"không"| z["Quay lại brainstorm"]
    a -->|"có"| b{"Task chủ yếu độc lập?"}
    b -->|"không (gắn chặt)"| z2["Thực thi thủ công / chia lại"]
    b -->|"có"| c{"Ở lại cùng phiên?"}
    c -->|"có"| d["✅ subagent-driven-development"]
    c -->|"không (phiên riêng)"| e["executing-plans"]
```

**Vòng đời một task trong subagent-driven** (xem chi tiết review 2 tầng ở [01 · luận điểm 10](01-cot-loi-triet-ly.md#10-review-hai-tầng--đúng-trước-tốt-sau)):

```mermaid
sequenceDiagram
    participant C as Controller (BA điều phối)
    participant I as Implementer subagent
    participant SR as Spec Reviewer
    participant QR as Quality Reviewer

    C->>I: Giao task (full text + ngữ cảnh curate sẵn)
    alt Có câu hỏi
        I->>C: Hỏi làm rõ
        C->>I: Trả lời đầy đủ
    end
    I->>I: TDD → test → commit → tự review
    I->>C: Báo trạng thái (DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED)
    C->>SR: Nhờ review ĐÚNG SPEC
    alt Có sai lệch
        SR->>I: Liệt kê thiếu/thừa
        I->>SR: Sửa & review lại
    end
    SR-->>C: ✅ Đúng spec
    C->>QR: Nhờ review CHẤT LƯỢNG
    alt Có vấn đề
        QR->>I: Liệt kê issue
        I->>QR: Sửa & review lại
    end
    QR-->>C: ✅ Đạt
    C->>C: Đánh dấu task xong (TodoWrite)
```

**Xử lý 4 trạng thái implementer báo về:**

| Trạng thái | Ý nghĩa | Controller làm gì |
|---|---|---|
| `DONE` | Xong | Chuyển sang review spec |
| `DONE_WITH_CONCERNS` | Xong nhưng có nghi ngại | Đọc nghi ngại; nếu về tính đúng/scope → xử lý trước review |
| `NEEDS_CONTEXT` | Thiếu thông tin | Cấp ngữ cảnh còn thiếu, giao lại |
| `BLOCKED` | Bế tắc | Đánh giá: thiếu ngữ cảnh? cần model mạnh hơn? task quá to (chia nhỏ)? plan sai (báo người)? |

> **Tuyệt đối không** ép cùng một model thử lại mà không thay đổi gì. "Bế tắc" nghĩa là *phải có gì đó thay đổi*.

**Chọn model theo độ khó task** (tiết kiệm chi phí): task cơ học 1–2 file → model rẻ/nhanh; tích hợp đa file → model chuẩn; kiến trúc/review → model mạnh nhất.

---

## 3.6. Chặng 5 — TDD (trong từng task)

Đã trình bày vòng RED-GREEN-REFACTOR ở [chương 01](01-cot-loi-triet-ly.md#3-test-trước-tiên--test-driven). Điểm bổ sung từ skill:

- **Verify RED là BẮT BUỘC** — phải xem test fail *đúng lý do* (thiếu tính năng, không phải lỗi gõ). Test pass ngay → bạn đang test hành vi *đã có*, sửa test.
- **GREEN tối thiểu** — chống over-engineering (YAGNI). Không thêm option, không "tiện tay cải tiến".
- **Bug fix luôn bắt đầu bằng test tái hiện bug.** "Never fix bugs without a test."

**Checklist nghiệm thu TDD** (trước khi nói "xong"):

- [ ] Mỗi hàm/method mới có test
- [ ] Đã xem từng test fail *trước* khi code
- [ ] Mỗi test fail *đúng lý do*
- [ ] Code tối thiểu để pass
- [ ] Tất cả test xanh, output sạch (không warning)
- [ ] Test dùng code thật (mock chỉ khi bất khả kháng)
- [ ] Đã phủ edge case & lỗi

---

## 3.7. Chặng 6 — Code Review (2 tầng + tiếp nhận)

**Gửi review** (`requesting-code-review`): dispatch subagent `code-reviewer` với *ngữ cảnh curate sẵn*, không phải lịch sử phiên. Phân loại issue: **Critical** (phải sửa), **Important** (nên sửa trước khi tiếp), **Minor** (ghi nhận sau).

**Nhận review** (`receiving-code-review`) — đây là skill về *thái độ*, rất đáng học:

```mermaid
flowchart LR
    a["1 · ĐỌC hết, không phản ứng"] --> b["2 · HIỂU: diễn đạt lại yêu cầu"]
    b --> c["3 · KIỂM CHỨNG với thực tế codebase"]
    c --> d["4 · ĐÁNH GIÁ: đúng cho codebase NÀY?"]
    d --> e["5 · PHẢN HỒI: ghi nhận kỹ thuật / phản biện có lý"]
    e --> f["6 · TRIỂN KHAI: từng cái một, test từng cái"]
```

**Cấm tuyệt đối các phản hồi "diễn":** "You're absolutely right!", "Great point!", "Thanks for catching that!" — *bất kỳ* lời cảm ơn/tán dương. Thay vào đó: nêu lại yêu cầu kỹ thuật, hoặc *cứ sửa rồi để code nói*. Lý do: **hành động hơn lời nói**.

**Phản biện khi nào:** gợi ý làm vỡ chức năng có sẵn; reviewer thiếu ngữ cảnh; vi phạm YAGNI (tính năng không ai gọi → grep kiểm chứng); sai với stack này; xung đột quyết định kiến trúc đã chốt.

> 💡 **Với BA:** đây là kỷ luật **xử lý phản hồi nghiệm thu/review yêu cầu**: phản hồi từ bên ngoài là *gợi ý để thẩm định*, không phải *mệnh lệnh để làm theo mù quáng*. "Verify. Question. Then implement."

---

## 3.8. Chặng 7 — Finishing (nghiệm thu & bàn giao)

```mermaid
flowchart TB
    a["Verify test (chạy thật)"] --> b{"Test xanh?"}
    b -->|"đỏ"| c["Dừng. Sửa trước. Không được merge/PR"]
    b -->|"xanh"| d["Xác định nhánh gốc"]
    d --> e["Trình ĐÚNG 4 lựa chọn"]
    e --> o1["1 · Merge về nhánh gốc (local)"]
    e --> o2["2 · Push & tạo Pull Request"]
    e --> o3["3 · Giữ nguyên nhánh"]
    e --> o4["4 · Hủy bỏ (cần gõ 'discard' xác nhận)"]
    o1 --> clean["Dọn worktree"]
    o4 --> clean
    o2 --> keep["Giữ worktree"]
    o3 --> keep
```

| Lựa chọn | Merge | Push | Giữ worktree | Xóa nhánh |
|---|:---:|:---:|:---:|:---:|
| 1. Merge local | ✓ | – | – | ✓ |
| 2. Tạo PR | – | ✓ | ✓ | – |
| 3. Giữ nguyên | – | – | ✓ | – |
| 4. Hủy | – | – | – | ✓ (ép) |

**Quy tắc an toàn:** không bao giờ merge khi test đỏ; không xóa việc khi chưa có xác nhận gõ tay "discard"; không force-push trừ khi được yêu cầu rõ ràng.

> 💡 **Với BA:** đây là **quy trình nghiệm thu UAT → quyết định release → bàn giao**, với cổng "test xanh mới được phát hành" và xác nhận rõ ràng cho hành động hủy.

---

## 3.9. Một trang tổng kết: skill ↔ chặng ↔ cổng

| Chặng | Skill chính | Đầu ra | Cổng phê duyệt |
|---|---|---|---|
| 1 | `brainstorming` | Spec đã duyệt + commit | User duyệt spec |
| 2 | `using-git-worktrees` | Worktree + baseline xanh | (báo cáo sẵn sàng) |
| 3 | `writing-plans` | Plan chi li có AC | User duyệt plan + chọn cách thực thi |
| 4 | `subagent-driven` / `executing-plans` | Code từng task | Trạng thái implementer |
| 5 | `test-driven-development` | Test xanh, output sạch | Verify RED & GREEN |
| 6 | `requesting`/`receiving-code-review` | Issue đã xử lý | Spec ✅ rồi mới Quality ✅ |
| 7 | `finishing-a-development-branch` | Bàn giao | Test xanh + chọn 1/4 |
| ⟂ | `systematic-debugging` | Gốc rễ + fix có test | Iron Law: gốc rễ trước |
| ⟂ | `verification-before-completion` | Bằng chứng | Iron Law: chạy lệnh trước khi tuyên bố |

---

> **Tiếp theo:** dịch toàn bộ quy trình này sang ngôn ngữ & vai trò BA → [04 · Ánh xạ vai trò BA →](04-anh-xa-vai-tro-ba.md)
