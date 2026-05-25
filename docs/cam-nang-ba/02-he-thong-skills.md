# 02 · Hệ thống Skills — Bộ máy vận hành

[← 01 · Cốt lõi triết lý](01-cot-loi-triet-ly.md) · [Về mục lục](README.md) · [Tiếp: 03 · Quy trình end-to-end →](03-quy-trinh-end-to-end.md)

---

## 2.1. "Skill" là gì?

Theo `writing-skills`, một **skill** là *"a reference guide for proven techniques, patterns, or tools"* — một cẩm nang tái sử dụng cho một kỹ thuật/mẫu hình đã được chứng minh.

> Skill **LÀ:** kỹ thuật tái dùng, mẫu hình, công cụ, tài liệu tham chiếu.
> Skill **KHÔNG phải:** câu chuyện "lần đó tôi đã giải quyết vấn đề ra sao".

Mỗi skill nằm trong một thư mục với file `SKILL.md` (bắt buộc) và các file phụ (chỉ khi cần):

```
skills/
  <ten-skill>/
    SKILL.md            # cẩm nang chính (bắt buộc)
    <file-phu>.*        # template, script, tài liệu nặng (tùy chọn)
```

Mỗi `SKILL.md` mở đầu bằng **frontmatter YAML** chỉ có 2 trường bắt buộc:

```yaml
---
name: ten-skill-co-gach-noi
description: Use when <điều kiện kích hoạt cụ thể>...
---
```

---

## 2.2. Cơ chế kích hoạt tự động (điều khiến nó "tự chạy")

Đây là phần "ma thuật" khiến README dám nói *"the skills trigger automatically, you don't need to do anything special."*

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant H as Hook session-start
    participant A as Agent
    participant SK as Kho Skills

    Note over H: Khi phiên khởi động
    H->>A: Tiêm toàn bộ nội dung skill<br/>"using-superpowers" (bọc EXTREMELY_IMPORTANT)
    U->>A: Gửi yêu cầu bất kỳ
    Note over A: Quy tắc: "dù chỉ 1% khả năng<br/>một skill áp dụng → PHẢI gọi"
    A->>A: Có skill nào liên quan?
    A->>SK: Gọi Skill tool để nạp nội dung
    SK-->>A: Trả về cẩm nang đầy đủ
    A->>U: "Đang dùng [skill] để [mục đích]"
    A->>A: Có checklist? → tạo TodoWrite cho từng mục
    A->>U: Thực thi đúng theo skill
```

**Ba mảnh ghép tạo nên tính tự động:**

1. **Hook `session-start`** (`hooks/session-start`): đọc `skills/using-superpowers/SKILL.md`, escape JSON, rồi tiêm vào ngữ cảnh phiên qua trường `additionalContext`. Nó còn xử lý đa nền tảng (Claude Code, Cursor) và cảnh báo thư mục skill cũ.

2. **Skill `using-superpowers`**: bộ luật "luôn gọi skill trước khi hành động", kèm **bảng cờ đỏ** các suy nghĩ ngụy biện.

3. **Quy tắc 1%:** ngưỡng kích hoạt đặt cực thấp để chống bỏ sót.

> 💡 **Bài học cho Agentic AI BA:** muốn một AI agent doanh nghiệp *tự* tuân theo SOP mà không cần nhắc mỗi lần, hãy **tiêm SOP vào ngữ cảnh khởi đầu** (system prompt/khởi tạo phiên) thay vì hy vọng nó "nhớ".

### Bảng cờ đỏ chống bỏ qua skill (trích `using-superpowers`)

| Suy nghĩ ngụy biện | Sự thật |
|---|---|
| "Câu này đơn giản thôi mà" | Câu hỏi cũng là việc. Kiểm tra skill. |
| "Cần thêm ngữ cảnh đã" | Kiểm tra skill *trước cả* khi hỏi làm rõ. |
| "Để khám phá codebase trước" | Chính skill chỉ bạn *cách* khám phá. Kiểm tra trước. |
| "Cái này khỏi cần skill chính thức" | Nếu có skill, dùng nó. |
| "Tôi nhớ skill này rồi" | Skill tiến hóa. Đọc bản hiện tại. |

---

## 2.3. Toàn cảnh 14 skills

```mermaid
flowchart TB
    subgraph META["🧭 Meta — siêu kỹ năng"]
        m1["using-superpowers<br/><i>cách tìm & dùng skill</i>"]
        m2["writing-skills<br/><i>tạo skill mới theo TDD</i>"]
    end
    subgraph COLLAB["🤝 Cộng tác & quy trình"]
        c1["brainstorming"]
        c2["writing-plans"]
        c3["executing-plans"]
        c4["subagent-driven-development"]
        c5["dispatching-parallel-agents"]
        c6["requesting-code-review"]
        c7["receiving-code-review"]
        c8["using-git-worktrees"]
        c9["finishing-a-development-branch"]
    end
    subgraph TEST["🧪 Kiểm thử"]
        t1["test-driven-development"]
    end
    subgraph DEBUG["🐞 Gỡ lỗi & kiểm chứng"]
        d1["systematic-debugging"]
        d2["verification-before-completion"]
    end
```

### Bảng tra cứu nhanh: skill nào — khi nào

| Skill | Nhóm | Loại | Kích hoạt khi… |
|---|---|---|---|
| `using-superpowers` | Meta | Rigid | Bắt đầu *mọi* hội thoại |
| `writing-skills` | Meta | Technique | Tạo/sửa/kiểm thử skill |
| `brainstorming` | Cộng tác | Flexible | Trước *mọi* việc sáng tạo (tính năng, component) |
| `writing-plans` | Cộng tác | Technique | Đã có spec, trước khi đụng code |
| `executing-plans` | Cộng tác | Technique | Thực thi plan ở phiên riêng, có checkpoint |
| `subagent-driven-development` | Cộng tác | Technique | Thực thi plan task độc lập, cùng phiên |
| `dispatching-parallel-agents` | Cộng tác | Pattern | Có ≥2 việc độc lập, chạy song song được |
| `requesting-code-review` | Cộng tác | Technique | Hoàn thành task/tính năng, trước khi merge |
| `receiving-code-review` | Cộng tác | Rigid | Nhận phản hồi review |
| `using-git-worktrees` | Cộng tác | Technique | Cần môi trường làm việc cô lập |
| `finishing-a-development-branch` | Cộng tác | Technique | Xong việc, cần quyết định merge/PR/giữ/hủy |
| `test-driven-development` | Kiểm thử | Rigid | Triển khai *bất kỳ* tính năng/bugfix |
| `systematic-debugging` | Gỡ lỗi | Rigid | Gặp *bất kỳ* bug/test fail/hành vi lạ |
| `verification-before-completion` | Gỡ lỗi | Rigid | Sắp tuyên bố "xong/đã sửa/pass" |

### Hai loại skill — quyết định mức "cứng/mềm"

```mermaid
flowchart LR
    Q{"Skill thuộc loại?"}
    Q -->|"Rigid (cứng)"| R["TDD, debugging, verification<br/><b>Tuân thủ TUYỆT ĐỐI</b><br/>không nới lỏng kỷ luật"]
    Q -->|"Flexible (mềm)"| F["Các mẫu hình<br/><b>Vận dụng linh hoạt</b><br/>theo ngữ cảnh"]
```

> Bản thân skill sẽ tự nói nó thuộc loại nào. Đây là nguyên tắc *biết khi nào cứng rắn, khi nào uyển chuyển* — rất quan trọng khi BA chuyển nó thành SOP nội bộ.

### Thứ tự ưu tiên khi nhiều skill cùng áp dụng

> *Process skills trước* (brainstorming, debugging — quyết định *cách tiếp cận*), *implementation skills sau* (hướng dẫn *thực thi*).
> - "Hãy xây X" → brainstorming trước.
> - "Sửa bug này" → debugging trước.

---

## 2.4. Nguyên lý thuyết phục — vì sao skill "ép" được sự tuân thủ

File `skills/writing-skills/persuasion-principles.md` là phần *cực kỳ* giá trị cho một **Agentic AI BA**. Nó dựa trên nghiên cứu Meincke et al. (2025), N=28.000 hội thoại AI: áp dụng kỹ thuật thuyết phục **tăng tỉ lệ tuân thủ từ 33% → 72%**.

7 nguyên lý (Cialdini) áp dụng vào thiết kế skill/prompt:

| Nguyên lý | Cách dùng trong skill | Ví dụ |
|---|---|---|
| **Authority** (uy quyền) | "YOU MUST", "Never", "No exceptions" | "Viết code trước test? Xóa đi. Làm lại. Không ngoại lệ." |
| **Commitment** (cam kết) | Buộc tuyên bố, buộc chọn A/B/C, dùng TodoWrite | "Bạn PHẢI thông báo: 'Tôi đang dùng [skill]'" |
| **Scarcity** (khẩn cấp) | "Before proceeding", "Immediately after X" | "Sau khi xong task, NGAY LẬP TỨC yêu cầu review" |
| **Social Proof** (số đông) | "Every time", "X without Y = failure" | "Checklist không có TodoWrite = bước bị bỏ. Mọi lần." |
| **Unity** (đồng nhất) | "our codebase", "we're colleagues" | "Chúng ta là đồng nghiệp, tôi cần đánh giá kỹ thuật trung thực của bạn" |
| **Reciprocity** | Dùng rất hạn chế (dễ thành thao túng) | — |
| **Liking** | **KHÔNG dùng** cho kỷ luật (gây nịnh hót) | — |

**Phối hợp theo loại skill:**

| Loại skill | Nên dùng | Tránh |
|---|---|---|
| Kỷ luật (TDD…) | Authority + Commitment + Social Proof | Liking, Reciprocity |
| Hướng dẫn/kỹ thuật | Authority vừa phải + Unity | Authority nặng |
| Cộng tác | Unity + Commitment | Authority, Liking |
| Tham chiếu | Chỉ cần rõ ràng | Mọi thuyết phục |

> **Phép thử đạo đức của tác giả:** *"Liệu kỹ thuật này có phục vụ lợi ích thật sự của người dùng nếu họ hiểu rõ nó không?"* — đây là ranh giới giữa "thiết kế hành vi" và "thao túng".

---

## 2.5. Tối ưu để skill được TÌM THẤY — CSO (Claude Search Optimization)

Một skill vô dụng nếu agent không *tìm thấy* nó. `writing-skills` nêu 4 nguyên tắc:

1. **Trường `description` giàu thông tin** — chỉ mô tả *KHI NÀO dùng*, **không** tóm tắt quy trình.
   - Phát hiện quan trọng: nếu `description` tóm tắt quy trình, agent sẽ *làm theo description* mà *bỏ qua* nội dung skill. Một description ghi "code review between tasks" khiến agent chỉ review *một* lần dù flowchart yêu cầu *hai* lần.
2. **Phủ từ khóa** — dùng đúng từ agent sẽ tìm: thông báo lỗi, triệu chứng ("flaky", "race condition"), tên công cụ.
3. **Đặt tên theo hành động** — `condition-based-waiting` > `async-test-helpers`; động từ/gerund.
4. **Tiết kiệm token** — skill nạp thường xuyên phải gọn (<150–200 từ); đẩy chi tiết sang file phụ, dùng cross-reference thay vì lặp.

```yaml
# ❌ TỆ: tóm tắt quy trình → agent đi tắt
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ✅ TỐT: chỉ điều kiện kích hoạt
description: Use when executing implementation plans with independent tasks in the current session
```

> 💡 **Với BA:** khi xây "thư viện SOP cho AI agent" trong doanh nghiệp, hãy đặt tên & mô tả mỗi SOP theo *tình huống kích hoạt*, không theo *nội dung* — để agent chọn đúng SOP.

---

## 2.6. Cách viết một skill mới (TDD cho tài liệu)

Quy trình tác giả bắt buộc cho *mọi* skill mới (và mọi lần sửa):

```mermaid
flowchart LR
    R["🔴 RED<br/>Cho subagent gặp tình huống áp lực<br/>KHI CHƯA có skill → ghi lại ngụy biện"]
    G["🟢 GREEN<br/>Viết skill nhắm đúng các ngụy biện đó"]
    F["🔵 REFACTOR<br/>Tìm ngụy biện mới → bịt → test lại<br/>tới khi 'không thể lách'"]
    R --> G --> F --> R
```

**Iron Law (giống TDD):** `NO SKILL WITHOUT A FAILING TEST FIRST`. Viết skill trước khi test? Xóa, làm lại.

Bốn loại skill cần bốn cách test khác nhau:

| Loại skill | Cách test | Tiêu chí thành công |
|---|---|---|
| Kỷ luật (rule) | Câu hỏi học thuật + kịch bản áp lực (kết hợp nhiều áp lực) | Agent tuân thủ dưới áp lực tối đa |
| Kỹ thuật (how-to) | Kịch bản áp dụng + biến thể + thiếu thông tin | Agent áp dụng đúng vào tình huống mới |
| Mẫu hình (mental model) | Kịch bản nhận diện + phản ví dụ | Agent biết *khi nào* nên/không nên áp dụng |
| Tham chiếu (API/doc) | Kịch bản truy xuất + áp dụng + kiểm tra lỗ hổng | Agent tìm & dùng đúng thông tin |

> 💡 Toàn bộ mục 2.4–2.6 chính là **giáo trình "viết & kiểm thử prompt/SOP cho AI agent"** mà một Agentic AI BA cần. Xem cách áp dụng cụ thể ở [05 · Dự án xuyên suốt — module Trợ lý AI](05-du-an-xuyen-suot.md#module-c--trợ-lý-ai-nội-bộ-góc-nhìn-agentic-ai-ba).

---

> **Tiếp theo:** ráp các skill thành một dòng chảy hoàn chỉnh → [03 · Quy trình end-to-end →](03-quy-trinh-end-to-end.md)
