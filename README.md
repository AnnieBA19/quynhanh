# Techcamp Marketing Agents

Phòng Marketing AI của Techcamp Việt Nam, chạy trên Claude Code. Mỗi agent là một file trong `.claude/agents/`, mỗi quy trình là một skill trong `.claude/skills/`.

| Agent | Trạng thái | Việc |
| --- | --- | --- |
| `market-research` | v1 (14/12/2026) | Nghiên cứu thị trường, khách hàng, đối thủ, thương hiệu, xu hướng nghề BA |

## Cách dùng

1. Cài [Claude Code](https://claude.com/claude-code).
2. Clone repo này và mở Claude Code trong thư mục repo.
3. Gọi agent bằng lời, ví dụ:
   - `Dùng agent market-research: chạy bản tin tuần`
   - `Dùng agent market-research: nghiên cứu người muốn làm BA ngân hàng năm 2027`
   - hoặc gõ `/techcamp-market-research` để chạy skill trực tiếp.

Agent sẽ hỏi lại đề cương trước khi nghiên cứu sâu (Cổng 1), và không tự đăng khảo sát hay nhắn tin cho ai.

## Cấu trúc

```
CLAUDE.md                          Bối cảnh Techcamp và quy tắc chung cho mọi agent
.claude/agents/market-research.md  Định nghĩa agent Market Research
.claude/skills/techcamp-market-research/
  SKILL.md                         Quy trình 8 bước, 3 cổng duyệt
  templates/                       Mẫu đề cương, báo cáo, bản tin tuần, khảo sát
docs/market-research-flow.md       Sơ đồ flow và giải thích
insight-library/                   Kho insight dạng CSV (persona, đối thủ, câu hỏi, nhật ký AI...)
research/                          Các báo cáo đã chạy
```

## Tài liệu gốc

- Flow agent (bản có sơ đồ): https://claude.ai/artifact/ETEwksFJ2hcgwJjWLT5GVM
- Nghiên cứu v1: https://claude.ai/artifact/QCWYgALb2AaUKuDmS4YqKL
- Phương pháp: [Phrase – Market research guide](https://phrase.com/blog/posts/market-research/)
