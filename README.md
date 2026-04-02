<img width="1084" height="733" alt="Playbook   Script Framework" src="https://github.com/user-attachments/assets/8be128a2-1113-4686-a8c8-b0541523cb96" />

# Playbook & Script Framework

> 让 Agent 像真正的员工一样工作：按流程执行，有记录可查，出错自动修复。

---

## 为什么需要这个框架

大多数人用 Claude Code，就像用一个更聪明的搜索引擎——直接发条消息让它帮忙。这样用，输出是随机的。

Playbook & Script 框架解决的是**可靠性问题**：如何让 Agent 在生产环境下稳定、可重复地完成复杂任务。

核心判断：

- 纯靠 Agent 自由发挥 → 灵活但不稳定
- 纯靠脚本写死流程 → 稳定但僵硬
- **P&S 框架在两个极端之间找到平衡**

---

## 架构概览

```
人类指示 → Agent → Playbook（协调层，灵活）
                 ↓ 调用
              Script（执行层，确定性）
                 ↓ 执行
              Output（结果）
```

**两层分工：**

| 层级 | 职责 | 特征 |
|------|------|------|
| Playbook | 判断、规划、协调 | 灵活，理解上下文 |
| Script | 文件操作、API 调用、数据转换 | 确定性，相同输入永远产生相同输出 |

**内置纠错反馈循环：**

- **内循环**：Agent 自主排查 → 修复 → 重新测试 → 更新文档
- **外循环**：内循环搞不定时，升级为人工干预

---

## 目录结构

```
项目根目录/
├── README.md              # 本文件
├── P&S Framework.md       # Agent 工作规则（面向 Claude Code）
├── playbooks/             # 协调层：Playbook 定义（Markdown）
├── scripts/               # 执行层：确定性执行脚本（.sh/.py）
└── .tmp/                  # 临时文件（不提交）
```

---

## Playbook 格式

每个 Playbook 包含五个章节：**目的 / 前提条件 / 步骤 / 判断标准 / 验证**。

「目的」是所有预置判断未覆盖情况时的兜底依据。遇到分叉先查「判断标准」，未覆盖时回到「目的」自行决策。

---

## Script 规范

- **单一职责**：一个 Script 只做一件事
- **确定性**：不包含 AI 调用或随机逻辑
- **可独立运行**：脱离 Playbook 也能在命令行直接测试

判断标准：**逻辑固定或会重复执行 → 写成 Script；需要理解上下文、做主观判断 → 在 Playbook 中处理。**

---

## 延伸阅读

完整的框架规则（Playbook 编写规范、Script 头部注释格式、纠错五步流程）见 [P&S Framework.md](./P&S%20Framework.md)。
