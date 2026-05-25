# Cẩm nang Superpowers cho Agentic AI BA & IT BA doanh nghiệp

> Tài liệu trực quan giúp bạn **nắm trọn cốt lõi** mà tác giả repo `superpowers` (Jesse Vincent) muốn truyền tải, và **hiện thực hóa** nó vào công việc Business Analyst doanh nghiệp qua một **dự án xuyên suốt**.

---

## 1. Tài liệu này dành cho ai

Bạn đang đóng hai vai:

- **Agentic AI BA** — người thiết kế, điều phối và kiểm soát các "AI agent" làm việc trong doanh nghiệp (viết prompt/SOP cho agent, định nghĩa luồng, kiểm soát chất lượng đầu ra).
- **IT BA ứng dụng doanh nghiệp** — người biến nhu cầu nghiệp vụ thành đặc tả (spec), kế hoạch triển khai, tiêu chí nghiệm thu (UAT), và nghiệm thu bàn giao.

Superpowers vốn được viết cho *coding agent*, nhưng phần "xương sống" của nó — **quy trình kỷ luật biến ý tưởng thành sản phẩm có kiểm chứng** — chính là nghề BA. Cẩm nang này dịch ngôn ngữ "agent lập trình" sang ngôn ngữ "BA doanh nghiệp".

---

## 2. Cách đọc (lộ trình đề xuất)

```mermaid
flowchart LR
    A["00 · README<br/>(bạn đang ở đây)"] --> B["01 · Cốt lõi triết lý<br/><i>tác giả truyền tải gì</i>"]
    B --> C["02 · Hệ thống Skills<br/><i>bộ máy vận hành ra sao</i>"]
    C --> D["03 · Quy trình end-to-end<br/><i>7 chặng từ ý tưởng → bàn giao</i>"]
    D --> E["04 · Ánh xạ vai trò BA<br/><i>skill ↔ nghiệp vụ BA</i>"]
    E --> F["05 · Dự án xuyên suốt<br/><i>Cổng nội bộ doanh nghiệp</i>"]
    F --> G["06 · Playbook & Template<br/><i>biểu mẫu dùng ngay</i>"]
```

| # | File | Nội dung | Bạn nhận được gì |
|---|------|----------|------------------|
| 01 | [01-cot-loi-triet-ly.md](01-cot-loi-triet-ly.md) | 11 luận điểm cốt lõi của tác giả | Hiểu *vì sao* Superpowers tồn tại |
| 02 | [02-he-thong-skills.md](02-he-thong-skills.md) | Bộ máy skills, cơ chế auto-trigger, tâm lý chống "lý sự" | Hiểu *cách* hệ thống ép kỷ luật |
| 03 | [03-quy-trinh-end-to-end.md](03-quy-trinh-end-to-end.md) | 7 chặng workflow + sơ đồ quyết định | Bản đồ vận hành đầy đủ |
| 04 | [04-anh-xa-vai-tro-ba.md](04-anh-xa-vai-tro-ba.md) | Skill ↔ tài liệu/hoạt động BA, RACI | Biết áp dụng vào đâu trong nghề |
| 05 | [05-du-an-xuyen-suot.md](05-du-an-xuyen-suot.md) | Dự án "Cổng nội bộ" phân rã 3 module | Xem toàn bộ quy trình chạy thật |
| 06 | [06-playbook-va-template.md](06-playbook-va-template.md) | Spec/Plan/Prompt/Checklist mẫu | Bộ công cụ copy-paste dùng ngay |

---

## 3. Bản đồ tư duy: cú lật ngược tư duy của Superpowers

Cốt lõi của tác giả gói trong **một cú lật ngược**: đừng để agent (hay con người) lao vào làm ngay. Hãy *hiểu trước, kiểm chứng từng bước, có cổng phê duyệt của con người*.

```mermaid
flowchart TB
    subgraph BAD["❌ Lối làm phản xạ (ad-hoc)"]
        direction LR
        b1["Nghe yêu cầu"] --> b2["Đoán & code ngay"] --> b3["Tự nói 'xong rồi'"] --> b4["Lỗi & làm lại"]
    end
    subgraph GOOD["✅ Lối làm Superpowers (có kỷ luật)"]
        direction LR
        g1["Khai thác ý định"] --> g2["Spec được duyệt"] --> g3["Plan chi li"] --> g4["Test trước → code tối thiểu"] --> g5["Kiểm chứng bằng bằng chứng"] --> g6["Bàn giao"]
    end
    BAD -.->|"thay bằng"| GOOD
```

Bốn câu thần chú của tác giả (trích `README` repo):

> - **Test-Driven Development** — Viết test trước, luôn luôn.
> - **Systematic over ad-hoc** — Quy trình thay cho phỏng đoán.
> - **Complexity reduction** — Đơn giản là mục tiêu hàng đầu.
> - **Evidence over claims** — Kiểm chứng trước khi tuyên bố thành công.

---

## 4. Từ điển thuật ngữ (EN ↔ ngôn ngữ BA)

Đây là chiếc "cầu" để bạn đọc tài liệu gốc mà không lạc:

| Thuật ngữ Superpowers | Tương đương trong nghề BA | Ý nghĩa cốt lõi |
|---|---|---|
| **Skill** | SOP / quy trình chuẩn | Một hướng dẫn tái sử dụng cho một tình huống |
| **brainstorming** | Elicitation + phân tích yêu cầu | Khai thác ý định, đề xuất 2–3 phương án |
| **spec / design doc** | BRD / SRS / FRD đã được duyệt | Tài liệu đặc tả được chốt |
| **writing-plans** | WBS / backlog chi tiết có AC | Kế hoạch chia nhỏ thành task 2–5 phút |
| **TDD (test-first)** | Acceptance Criteria / BDD trước | Định nghĩa "đúng" *trước khi* làm |
| **subagent** | Thành viên đội (người/agent) được giao việc có ngữ cảnh riêng | Đơn vị thực thi cô lập ngữ cảnh |
| **controller / orchestrator** | BA điều phối, PM kỹ thuật | Người giao việc, kiểm soát, ghép kết quả |
| **spec compliance review** | Rà soát đúng yêu cầu | "Làm đúng cái cần, không thừa thiếu" |
| **code quality review** | Rà soát chất lượng kỹ thuật | "Làm tốt, bền vững" |
| **verification-before-completion** | UAT / Definition of Done | Có bằng chứng mới được nói "xong" |
| **systematic-debugging** | RCA / 5-Whys phân tích sự cố | Tìm gốc rễ trước khi vá |
| **worktree** | Môi trường/nhánh làm việc cô lập | Không đụng vào "bản chính" |
| **finishing-a-branch** | Nghiệm thu & bàn giao release | Chốt: merge / PR / giữ / hủy |

---

## 5. Nguồn gốc & độ tin cậy của tài liệu

Toàn bộ nội dung được rút trực tiếp từ mã nguồn repo (phiên bản `5.0.6`), gồm 14 skill trong `skills/`, hook `hooks/session-start`, agent `agents/code-reviewer.md`, và các nguyên lý trong `skills/writing-skills/`. Mỗi khi trích dẫn, tài liệu chỉ rõ skill nguồn để bạn đối chiếu.

> **Tiếp theo:** đọc [01 · Cốt lõi triết lý →](01-cot-loi-triet-ly.md)
