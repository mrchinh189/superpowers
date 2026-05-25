# 04 · Ánh xạ vai trò BA — Biến Superpowers thành nghề của bạn

[← 03 · Quy trình end-to-end](03-quy-trinh-end-to-end.md) · [Về mục lục](README.md) · [Tiếp: 05 · Dự án xuyên suốt →](05-du-an-xuyen-suot.md)

---

## 4.1. Hai vai, một quy trình

Bạn đóng hai vai bổ trợ nhau trên *cùng* dây chuyền Superpowers:

```mermaid
flowchart TB
    subgraph ITBA["🧩 IT BA — người định nghĩa 'đúng'"]
        i1["Khai thác yêu cầu"]
        i2["Viết spec/BRD/SRS"]
        i3["Định nghĩa Acceptance Criteria"]
        i4["Nghiệm thu UAT"]
    end
    subgraph AIBA["🤖 Agentic AI BA — người vận hành 'đội AI'"]
        a1["Thiết kế prompt/SOP cho agent"]
        a2["Curate ngữ cảnh & điều phối"]
        a3["Review 2 tầng đầu ra agent"]
        a4["Đo lường & tinh chỉnh agent"]
    end
    ITBA -->|"spec & AC là 'test' cho agent"| AIBA
    AIBA -->|"đội AI tạo ra sản phẩm để IT BA nghiệm thu"| ITBA
```

- **IT BA** dùng Superpowers như *bộ kỷ luật phân tích yêu cầu*: chặng 1 (brainstorming) và 3 (writing-plans) gần như là công việc thường ngày của bạn, chỉ là được hệ thống hóa và "chống đi tắt".
- **Agentic AI BA** dùng Superpowers như *mô hình vận hành đội AI*: bạn là **controller** trong `subagent-driven-development`, và bạn áp dụng `writing-skills` + `persuasion-principles` để viết SOP mà agent *thật sự tuân thủ*.

---

## 4.2. Bảng ánh xạ lớn: Skill → Tài liệu/Hoạt động BA

| Skill Superpowers | Tài liệu/Hoạt động BA tương đương | Vai chính | Giá trị BA bổ sung |
|---|---|---|---|
| `using-superpowers` | Khung quản trị quy trình / "cách làm việc của đội" | Cả hai | Đảm bảo SOP được dùng nhất quán |
| `brainstorming` | Elicitation, workshop, phân tích phương án, BRD draft | IT BA | Hỏi đúng, một câu một lần, 2–3 phương án có trade-off |
| `writing-plans` | WBS, backlog có AC, kế hoạch sprint | IT BA | Không placeholder, AC đầy đủ, có cách test |
| `test-driven-development` | Acceptance Criteria / BDD (Given-When-Then) trước khi build | IT BA | "Định nghĩa đúng" trước khi code |
| `subagent-driven-development` | Mô hình điều phối đội (giao việc, kiểm soát, ghép) | Agentic AI BA | Curate ngữ cảnh, review 2 tầng |
| `dispatching-parallel-agents` | Phân công song song nhiều luồng độc lập | Agentic AI BA | Tách domain độc lập, tránh giẫm chân |
| `requesting-code-review` | Tổ chức review/QA giữa các mốc | Cả hai | Bắt lỗi sớm trước khi lan |
| `receiving-code-review` | Xử lý phản hồi nghiệm thu/stakeholder | Cả hai | Thẩm định trước khi sửa, không "diễn" |
| `systematic-debugging` | RCA / 5-Whys cho sự cố & defect yêu cầu | Cả hai | Tìm gốc rễ, không vá triệu chứng |
| `verification-before-completion` | Definition of Done, UAT có bằng chứng | Cả hai | "Có bằng chứng mới nói xong" |
| `using-git-worktrees` | Chuẩn bị môi trường UAT/sandbox cô lập | IT BA | Baseline rõ để phân biệt bug mới |
| `finishing-a-development-branch` | Nghiệm thu release & bàn giao | IT BA | Cổng "test xanh", quyết định rõ ràng |
| `writing-skills` | Xây thư viện SOP cho AI agent (kiểm thử được) | Agentic AI BA | TDD cho prompt, đo tỉ lệ tuân thủ |

---

## 4.3. Ánh xạ theo khung BABOK (cho IT BA)

```mermaid
flowchart LR
    subgraph BABOK["Vùng tri thức BABOK"]
        e1["Elicitation &<br/>Collaboration"]
        e2["Requirements<br/>Analysis & Design"]
        e3["Requirements Life<br/>Cycle Management"]
        e4["Solution<br/>Evaluation"]
    end
    e1 -.->|"≈"| s1["brainstorming"]
    e2 -.->|"≈"| s2["writing-plans + TDD (AC)"]
    e3 -.->|"≈"| s3["requesting/receiving-code-review<br/>+ verification"]
    e4 -.->|"≈"| s4["finishing-a-branch<br/>(UAT, release)"]
```

| Vùng BABOK | Superpowers tương ứng | Điểm Superpowers làm chặt hơn |
|---|---|---|
| Elicitation & Collaboration | `brainstorming` | Bắt buộc 2–3 phương án + cổng duyệt spec |
| Requirements Analysis & Design | `writing-plans` + AC theo `TDD` | Cấm placeholder; AC = "test" viết trước |
| Requirements Life Cycle Mgmt | review + `verification` | Mỗi tuyên bố cần bằng chứng tươi |
| Solution Evaluation | `finishing-a-branch` | Cổng "test xanh mới được phát hành" |

---

## 4.4. Agentic AI BA: bạn là "Controller"

Đây là phần *biến đổi* vai trò BA. Trong `subagent-driven-development`, **controller** là người:

1. Đọc plan, **trích đầy đủ** từng task + ngữ cảnh, tạo TodoWrite.
2. **Curate** đúng ngữ cảnh cho mỗi subagent (agent *không* kế thừa lịch sử phiên).
3. Trả lời câu hỏi của agent *trước* khi nó làm.
4. Điều phối **review 2 tầng** (đúng spec → chất lượng).
5. Ghép kết quả, giữ bức tranh tổng thể.

Đây *chính xác* là vai BA điều phối một đội thực thi — chỉ khác đội là AI.

### RACI mẫu cho một task do AI agent thực thi

| Hoạt động | Agentic AI BA (Controller) | Implementer agent | Reviewer agent | Stakeholder/PO |
|---|:---:|:---:|:---:|:---:|
| Định nghĩa yêu cầu & AC | **A/R** | C | I | C |
| Curate ngữ cảnh cho agent | **R** | I | – | – |
| Thực thi task (TDD) | A | **R** | – | – |
| Review đúng spec | **A** | C | **R** | I |
| Review chất lượng | **A** | C | **R** | – |
| Nghiệm thu cuối / UAT | **A/R** | I | C | **C/A** |

*(R = thực hiện, A = chịu trách nhiệm cuối, C = tham vấn, I = thông báo)*

### Nguyên tắc curate ngữ cảnh (rút từ skill)

> *"You construct exactly what they need."* — Bạn dựng *chính xác* thứ agent cần, không hơn không kém.

```mermaid
flowchart TB
    bad["❌ Đổ cả lịch sử phiên + mọi tài liệu<br/>→ agent nhiễu, lạc trọng tâm, tốn token"]
    good["✅ Gói gọn: task đầy đủ + ràng buộc + ngữ cảnh tối thiểu cần thiết + output mong đợi<br/>→ agent tập trung, dễ thành công"]
    bad -.->|"thay bằng"| good
```

---

## 4.5. Agentic AI BA: viết SOP/prompt mà agent *tuân thủ*

Đây là nơi `writing-skills` + `persuasion-principles` ([xem 02.4–02.6](02-he-thong-skills.md#24-nguyên-lý-thuyết-phục--vì-sao-skill-ép-được-sự-tuân-thủ)) trở thành kỹ năng lõi của bạn. Khi viết một SOP cho AI agent doanh nghiệp (ví dụ: "agent xử lý yêu cầu hoàn tiền"), áp dụng:

| Thành phần SOP | Lấy từ Superpowers | Mục đích |
|---|---|---|
| `description` "Use when…" | CSO | Agent chọn đúng SOP đúng lúc |
| Iron Law / câu chốt chặn | Authority | Loại bỏ "đi tắt" |
| Bảng ngụy biện | Anti-rationalization | Bịt từng cái cớ cụ thể |
| Danh sách cờ đỏ | Self-check | Agent tự soi khi sắp vi phạm |
| Buộc thông báo + checklist | Commitment | Tăng tuân thủ |
| Test bằng kịch bản áp lực | TDD cho tài liệu | Đo tỉ lệ tuân thủ *trước* khi triển khai |

> **Đo lường:** nghiên cứu trong repo cho thấy kỹ thuật thuyết phục đưa tuân thủ từ 33%→72%. Hãy coi "tỉ lệ tuân thủ SOP của agent" là một **KPI** bạn theo dõi và cải thiện qua từng vòng REFACTOR.

---

## 4.6. Bốn nguyên tắc Superpowers áp vào quản trị BA hằng ngày

```mermaid
flowchart LR
    p1["Evidence over claims<br/>→ Mọi báo cáo trạng thái phải kèm bằng chứng"]
    p2["Spec-first / HARD-GATE<br/>→ Không build khi yêu cầu chưa chốt"]
    p3["Two-stage review<br/>→ Đúng yêu cầu TRƯỚC, chất lượng SAU"]
    p4["YAGNI<br/>→ Cắt scope creep tàn nhẫn"]
```

| Nguyên tắc | Câu hỏi BA tự hỏi mỗi ngày |
|---|---|
| Evidence over claims | "Tôi đã *thấy* bằng chứng, hay chỉ *nghe* báo xong?" |
| Spec-first | "Yêu cầu đã được chốt & duyệt chưa, trước khi đội bắt tay?" |
| Two-stage review | "Cái này *đúng yêu cầu* chưa? (rồi mới hỏi nó *tốt* chưa)" |
| YAGNI | "Tính năng này có ai thật sự cần *bây giờ* không?" |

---

## 4.7. Những điểm cần điều chỉnh khi mang vào doanh nghiệp

Superpowers viết cho coding agent cá nhân; doanh nghiệp có thêm ràng buộc. Lưu ý:

| Khía cạnh | Superpowers gốc | Điều chỉnh cho doanh nghiệp |
|---|---|---|
| Người duyệt cổng | "your human partner" (1 người) | Có thể là PO + Tech Lead + Compliance |
| Lưu spec | `docs/.../specs/` trong repo | Có thể là Confluence/SharePoint + truy vết phiên bản |
| "Discard work" | Xóa nhánh local | Cần chính sách lưu trữ/audit, hiếm khi xóa thật |
| Review | subagent tự động | Kết hợp gate người (Security/Compliance review) |
| Dữ liệu cho agent | Toàn quyền local | Tuân thủ quyền truy cập, PII, data governance |

> Tinh thần giữ nguyên (kỷ luật + bằng chứng + cổng người), nhưng *hiện thực hóa* các "cổng" thành quy trình duyệt nhiều bên của doanh nghiệp.

---

> **Tiếp theo:** xem tất cả chạy thật trên một dự án doanh nghiệp → [05 · Dự án xuyên suốt →](05-du-an-xuyen-suot.md)
