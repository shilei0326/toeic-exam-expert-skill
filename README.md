# TOEIC Exam Expert Skill

TOEIC（托业）官方水平考试出题与讲解专家。生成符合托业标准的题目，提供全面的答案解析、核心考点和商务词汇补充。

## Features

- ✅ 完全对标托业真题难度、词汇范围、语法考点
- ✅ 覆盖商务场景：职场、会议、邮件、差旅、客户沟通等
- ✅ 包含托业阅读全题型：
  - Part 5: Sentence Completion（句子填空）
  - Part 6: Text Completion（篇章填空）
  - Part 7: Reading Comprehension（阅读理解）
- ✅ 中文专业解析，包括核心考点、选项分析和词汇补充
- ✅ 一对一交互模式，一次一题

## Installation

### Claude Code / Cowork
```bash
claude plugin marketplace add shilei0326/toeic-exam-expert-skill
```

### WorkBuddy
Copy the `skills/toeic-exam-expert` directory to your WorkBuddy skills directory.

## Usage

Just start a conversation and the skill will automatically begin with a TOEIC reading question.

### Example Interaction

```
Question:
101. The CEO announced that the company ______ a new sustainability initiative at the annual shareholders' meeting next week.
(A) launches
(B) will launch
(C) was launching
(D) has launched

User: B

Answer:
正确答案：[B]

核心考点：
- 将来时态的使用（will + 动词原形）
- 时间状语与时态的一致性（next week）

选项分析：
- [A] launches - 错误
- [B] will launch - 正确
- ...
```

## Skill Structure

```
toeic-exam-expert-skill/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── toeic-exam-expert/
│       └── SKILL.md
└── README.md
```

## License

MIT
