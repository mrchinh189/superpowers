# 01 · Cốt lõi triết lý — Tác giả thực sự truyền tải điều gì

[← Về mục lục](README.md) · [Tiếp: 02 · Hệ thống Skills →](02-he-thong-skills.md)

---

## Một câu tóm gọn

> **Superpowers không phải là "công cụ viết code nhanh hơn". Nó là một bộ KỶ LUẬT ép một tác nhân thông minh (AI hoặc người) đi qua quy trình biến ý tưởng thành sản phẩm có kiểm chứng — và chống lại mọi cám dỗ "đi tắt".**

Mọi thứ còn lại trong repo chỉ là các kỹ thuật để thực thi câu trên một cách *không thể né tránh*.

---

## 11 luận điểm cốt lõi

```mermaid
mindmap
  root((Cốt lõi Superpowers))
    Hiểu trước, làm sau
      Spec phải được duyệt
      Không có dự án nào "quá đơn giản"
    Quy trình thay phỏng đoán
      Debug có hệ thống
      4 phase tìm gốc rễ
    Test trước tiên
      Xem nó fail đã
      Code tối thiểu
    Bằng chứng, không lời nói
      Chạy lệnh rồi mới tuyên bố
      Tuyên bố suông = nói dối
    Cô lập ngữ cảnh
      Subagent ngữ cảnh sạch
      Controller curate đúng việc
    Giảm độ phức tạp
      YAGNI - DRY
      Đơn vị nhỏ, ranh giới rõ
    Con người nắm quyền
      User trên Skill trên System
      Cổng phê duyệt
    Chống "lý sự"
      Bảng phản biện
      Letter = Spirit
    Kích hoạt tự động
      Hook tiêm ở session start
      Dù 1% cũng phải kiểm tra
    Review hai tầng
      Đúng spec trước
      Chất lượng sau
    Skill là tài liệu được TDD
      RED-GREEN-REFACTOR
      Test bằng subagent
```

### 1. Hiểu trước, làm sau — *Spec-first*

Câu mở đầu README của repo nói thẳng:

> *"As soon as it sees that you're building something, it doesn't just jump into trying to write code. Instead, it steps back and asks you what you're really trying to do."*

Skill `brainstorming` đặt một **HARD-GATE**: *không* được viết code, scaffold, hay gọi bất kỳ skill triển khai nào **cho tới khi** đã trình bày thiết kế và người dùng **duyệt**. Điều này áp dụng cho *mọi* dự án — kể cả một todo-list.

> 💡 **Với BA:** đây chính là nguyên tắc "không có dòng code nào trước khi yêu cầu được chốt". Cám dỗ lớn nhất của cả dev lẫn AI là nhảy vào giải pháp khi chưa hiểu vấn đề.

**Chống lại "cái bẫy đơn giản":** skill ghi rõ một anti-pattern — *"This Is Too Simple To Need A Design"*. Tác giả khẳng định: chính những dự án "tưởng đơn giản" mới là nơi giả định sai gây lãng phí nhiều nhất.

### 2. Quy trình thay cho phỏng đoán — *Systematic over ad-hoc*

Skill `systematic-debugging` mở đầu bằng **Iron Law**:

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
(Không vá lỗi khi chưa điều tra gốc rễ)
```

Tác giả đưa ra số liệu từ các phiên debug thực tế:

| Chỉ số | Tiếp cận có hệ thống | Vá lung tung |
|---|---|---|
| Thời gian sửa | 15–30 phút | 2–3 giờ vật lộn |
| Tỉ lệ sửa đúng lần đầu | 95% | 40% |
| Bug mới sinh ra | Gần như 0 | Thường xuyên |

> 💡 **Với BA:** chính là RCA (Root Cause Analysis) / 5-Whys. Khi hệ thống doanh nghiệp lỗi hay yêu cầu mâu thuẫn, đừng vá triệu chứng — truy ngược dòng dữ liệu tìm nguồn.

### 3. Test trước tiên — *Test-Driven*

Skill `test-driven-development` nêu nguyên lý nền:

> *"If you didn't watch the test fail, you don't know if it tests the right thing."*
> (Nếu bạn chưa tận mắt thấy test fail, bạn không biết nó có kiểm tra đúng thứ cần kiểm tra không.)

Vòng lặp **RED → GREEN → REFACTOR**:

```mermaid
flowchart LR
    RED["🔴 RED<br/>Viết test fail"] --> VR{"Fail đúng<br/>lý do?"}
    VR -->|"sai lý do"| RED
    VR -->|"đúng"| GREEN["🟢 GREEN<br/>Code tối thiểu"]
    GREEN --> VG{"Pass &<br/>không vỡ test khác?"}
    VG -->|"chưa"| GREEN
    VG -->|"rồi"| REF["🔵 REFACTOR<br/>Dọn dẹp, giữ xanh"]
    REF --> NEXT(["Test tiếp theo"])
    NEXT --> RED
```

> 💡 **Với BA:** "viết test trước" = **viết Tiêu chí nghiệm thu (Acceptance Criteria) trước**, theo kiểu BDD *Given–When–Then*, *trước khi* ai code. Test-first trả lời "hệ thống *nên* làm gì", test-after chỉ trả lời "hệ thống *đang* làm gì".

### 4. Bằng chứng, không lời nói — *Evidence over claims*

Skill `verification-before-completion` có câu sắc lạnh:

> *"Claiming work is complete without verification is dishonesty, not efficiency."*
> (Tuyên bố hoàn thành mà không kiểm chứng là sự thiếu trung thực, không phải hiệu quả.)

**Iron Law:** *Nếu bạn chưa chạy lệnh kiểm chứng trong chính tin nhắn này, bạn không được phép nói nó "pass".* Skill còn liệt kê các "cờ đỏ" ngôn ngữ: "should", "probably", "Great!", "Perfect!", "Done!" khi *chưa* có bằng chứng.

> 💡 **Với BA:** đây là **Definition of Done** và **UAT có bằng chứng**. "Đội nói xong rồi" ≠ xong. Phải xem kết quả test/ảnh chụp/log thực tế.

### 5. Cô lập ngữ cảnh bằng subagent — *Context hygiene*

Triết lý trong `subagent-driven-development` và `dispatching-parallel-agents`:

> *"You delegate tasks to specialized agents with isolated context… They should never inherit your session's context or history — you construct exactly what they need."*

```mermaid
flowchart TB
    C["🎯 Controller / BA điều phối<br/>(giữ bức tranh tổng thể)"]
    C -->|"giao đúng ngữ cảnh task 1"| A1["Subagent 1<br/>ngữ cảnh sạch"]
    C -->|"giao đúng ngữ cảnh task 2"| A2["Subagent 2<br/>ngữ cảnh sạch"]
    C -->|"giao đúng ngữ cảnh task 3"| A3["Subagent 3<br/>ngữ cảnh sạch"]
    A1 -->|"kết quả + tóm tắt"| C
    A2 -->|"kết quả + tóm tắt"| C
    A3 -->|"kết quả + tóm tắt"| C
```

Hai lợi ích: (a) mỗi agent tập trung, không nhiễu; (b) controller giữ được "bộ nhớ" của mình cho việc điều phối.

> 💡 **Với Agentic AI BA:** đây là **mô hình vận hành đội AI**. Bạn là controller. Giá trị của bạn nằm ở việc *curate đúng ngữ cảnh* cho từng agent và *ghép* kết quả lại — chứ không phải tự làm hết.

### 6. Giảm độ phức tạp — *YAGNI, DRY, information hiding*

Xuyên suốt `brainstorming` và `writing-plans`:

- **YAGNI ruthlessly** — loại bỏ tính năng không cần.
- **Đơn vị nhỏ, ranh giới rõ:** mỗi đơn vị có một nhiệm vụ duy nhất, giao tiếp qua interface rõ ràng, hiểu/test độc lập được.
- Phép thử ranh giới: *"Có thể hiểu một đơn vị làm gì mà không cần đọc ruột của nó không? Có thể đổi ruột mà không làm vỡ bên dùng nó không?"* Nếu không → ranh giới còn kém.

> 💡 **Với BA:** chính là **phân rã nghiệp vụ thành module/bounded context** rành mạch, và chống "scope creep".

### 7. Con người nắm quyền — *Human in control*

Skill `using-superpowers` định nghĩa thứ tự ưu tiên tuyệt đối:

```mermaid
flowchart TB
    U["1️⃣ Lệnh tường minh của người dùng<br/>(CLAUDE.md, yêu cầu trực tiếp)"]
    S["2️⃣ Superpowers skills"]
    D["3️⃣ System prompt mặc định"]
    U -->|"ghi đè"| S -->|"ghi đè"| D
```

Nếu người dùng nói "đừng dùng TDD", agent phải nghe người dùng — *kể cả khi skill nói "luôn TDD"*. Cộng với các **cổng phê duyệt** (duyệt spec, duyệt plan, chọn cách hoàn tất), con người luôn ở vị trí lái.

### 8. Chống "lý sự" có chủ đích — *Anti-rationalization engineering*

Đây là điểm tinh vi nhất. Tác giả biết một tác nhân thông minh sẽ *tự thuyết phục mình đi tắt* dưới áp lực. Nên mỗi skill kỷ luật đều có:

- Một câu chốt chặn cả lớp ngụy biện: **"Violating the letter of the rules is violating the spirit of the rules."**
- **Bảng phản biện (rationalization table)** liệt kê từng cái cớ và câu bác bỏ.
- **Danh sách cờ đỏ (red flags)** để tự soi.

Ví dụ trích từ `test-driven-development`:

| Cái cớ | Sự thật |
|---|---|
| "Đơn giản quá, khỏi test" | Code đơn giản vẫn vỡ. Test mất 30 giây. |
| "Để code xong test sau" | Test viết sau pass ngay → chẳng chứng minh điều gì. |
| "Đã tốn X giờ, xóa thì phí" | Ngụy biện chi phí chìm. Giữ code không tin được mới là nợ kỹ thuật. |

> 💡 **Với Agentic AI BA:** đây là bài học vàng khi *viết prompt/SOP cho AI agent doanh nghiệp* — xem chương [02](02-he-thong-skills.md#nguyên-lý-thuyết-phục).

### 9. Kích hoạt tự động — *Skills as default behavior*

Người dùng không cần "ra lệnh dùng skill". Hook `hooks/session-start` **tiêm** toàn bộ nội dung skill `using-superpowers` vào *mọi* phiên ngay khi khởi động, bọc trong thẻ `<EXTREMELY_IMPORTANT>`. Và quy tắc là:

> *"If you think there is even a 1% chance a skill might apply… you ABSOLUTELY MUST invoke the skill."*

Kết quả: kỷ luật trở thành **mặc định**, không phải lựa chọn.

### 10. Review hai tầng — đúng trước, tốt sau

`subagent-driven-development` tách bạch rõ:

```mermaid
flowchart LR
    impl["Hoàn thành task"] --> r1{"Tầng 1:<br/>ĐÚNG SPEC?<br/>(không thừa/thiếu)"}
    r1 -->|"chưa"| fix1["Sửa cho khớp spec"] --> r1
    r1 -->|"đạt ✅"| r2{"Tầng 2:<br/>CHẤT LƯỢNG?<br/>(bền, sạch)"}
    r2 -->|"chưa"| fix2["Sửa chất lượng"] --> r2
    r2 -->|"đạt ✅"| done["Đánh dấu xong"]
```

Thứ tự *bắt buộc*: kiểm "đúng spec" **trước**, "chất lượng" **sau**. Không bao giờ làm ngược.

> 💡 **Với BA:** "đúng spec" = nghiệm thu chức năng theo yêu cầu; "chất lượng" = phi chức năng (bảo trì, hiệu năng, bảo mật). Đừng đánh bóng thứ chưa đúng yêu cầu.

### 11. Skill là tài liệu được làm theo TDD — *Meta*

Skill `writing-skills` tuyên bố: **"Writing skills IS Test-Driven Development applied to process documentation."** Tác giả không viết hướng dẫn rồi hy vọng nó hiệu quả. Ông:

1. **RED:** Cho subagent gặp tình huống áp lực *khi chưa có skill*, ghi lại nó "lý sự" và vi phạm thế nào (verbatim).
2. **GREEN:** Viết skill nhắm đúng các ngụy biện đó.
3. **REFACTOR:** Tìm ngụy biện mới → bịt → test lại tới khi "không thể lách".

> 💡 **Với Agentic AI BA:** đây chính là cách *kiểm thử và tinh chỉnh prompt/SOP cho AI agent* một cách khoa học — không phải "viết cho hay" mà "viết cho agent tuân thủ được dưới áp lực".

---

## Bảng tổng hợp: luận điểm → bằng chứng trong repo

| # | Luận điểm | Skill/file nguồn | Câu/Iron Law tiêu biểu |
|---|---|---|---|
| 1 | Hiểu trước, làm sau | `brainstorming` | HARD-GATE: không code trước khi duyệt spec |
| 2 | Quy trình thay phỏng đoán | `systematic-debugging` | "No fixes without root cause investigation first" |
| 3 | Test trước tiên | `test-driven-development` | "No production code without a failing test first" |
| 4 | Bằng chứng, không lời nói | `verification-before-completion` | "No completion claims without fresh verification evidence" |
| 5 | Cô lập ngữ cảnh | `subagent-driven-development` | "They should never inherit your session's context" |
| 6 | Giảm độ phức tạp | `brainstorming`, `writing-plans` | "YAGNI ruthlessly", đơn vị nhỏ ranh giới rõ |
| 7 | Con người nắm quyền | `using-superpowers` | "User instructions always take precedence" |
| 8 | Chống lý sự | mọi skill kỷ luật | "Violating the letter is violating the spirit" |
| 9 | Kích hoạt tự động | `hooks/session-start` | "even a 1% chance… you MUST invoke" |
| 10 | Review hai tầng | `subagent-driven-development` | "spec compliance first, then code quality" |
| 11 | Skill là TDD | `writing-skills` | "No skill without a failing test first" |

---

> **Tiếp theo:** đi sâu vào *bộ máy* thực thi 11 luận điểm này → [02 · Hệ thống Skills →](02-he-thong-skills.md)
