# APA 7 Citation（APA 第 7 版引用格式指南）

[English](README.md) | [繁體中文（香港）](README.zh-HK.md) | 简体中文

![Format](https://img.shields.io/badge/Format-Agent%20Skill-2F2FE4?style=flat-square)
![Standard](https://img.shields.io/badge/Standard-APA%207th%20Edition-2F2FE4?style=flat-square)
![Use%20Case](https://img.shields.io/badge/Use%20Case-Academic%20Writing-2F2FE4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2F2FE4?style=flat-square)

面向学术写作的轻量 AI Agent Skill，提供完整的 **APA 第 7 版（APA 7th edition）引用与参考文献排版规范**，支持 Claude Code、Codex 与 Antigravity。

基于 [MIT License](LICENSE) 发布。

## 涵盖内容

| 功能 | 覆盖范围 |
| --- | --- |
| 文内引用 | 括号式与叙述式引用、各类作者数量及特殊情况 |
| 参考文献列表 | 完整排版规则、排序与行距 |
| 文献类型 | 7+ 种常见类型附示例（期刊、书籍、网页、报告等） |
| 版面格式 | 悬挂缩进设置、DOI/URL 规范 |
| APA 6 → 7 | 两版关键差异对照 |
| 错误检查 | 常见错误与修正清单 |

## 安装

```bash
git clone https://github.com/IcarusYe12138/apa7-citation.git ~/.agents/skills/apa7-citation
```

如需在 Claude Code 或其他 Agent 中使用，创建符号链接即可：

```bash
ln -s ~/.agents/skills/apa7-citation ~/.claude/skills/apa7-citation
```

## 用法

检测到以下关键词或任务时，Skill 会自动激活：

- “APA 引用” / “参考文献格式” / “悬挂缩进”
- 按 APA 7 格式化期刊文章、书籍或网页条目
- 检查并修正 APA 6→7 差异与常见格式错误

## 常见问题

**这个 Skill 有运行依赖吗？**  
没有。核心为单一纯 Markdown 文件 [`SKILL.md`](SKILL.md)，零依赖即可加载。

**是否同时覆盖文内引用与参考文献列表？**  
是的，涵盖括号式/叙述式文内引用、作者数量规则、悬挂缩进及 DOI/URL 格式规范。

## 官方参考

- [APA Style Guidelines](https://apastyle.apa.org/style-grammar-guidelines)
- [Academic Writer](https://academicwriter.apa.org/)

## 相关 AI Agent Skills

| 仓库 | 用途 |
| --- | --- |
| [html-ppt-editor](https://github.com/IcarusYe12138/html-ppt-editor) | 通用 Material 3 Expressive HTML 演示预览 HUD、可视化编辑器、15 语系/RTL 与矢量 PDF 导出 |
| [corporate-writing-skills](https://github.com/IcarusYe12138/corporate-writing-skills) | 企业传播与公关写作套件：利益相关者分析、8 类文体、卫报体例与中英去 AI 腔 |
| [latex-cv](https://github.com/IcarusYe12138/latex-cv) | 预制 XeLaTeX 简历模板与 Agent 工作流：迭代打磨、控页数并交付可投递 PDF |
| [portfolio-site-kit](https://github.com/IcarusYe12138/portfolio-site-kit) | 零构建三语（EN / 简中 / 繁中）个人作品集静态站方法论，兼顾海外与内地可达 |
| [html-research-dashboard](https://github.com/IcarusYe12138/html-research-dashboard) | 单文件零依赖 HTML 决策仪表盘与调研报告（Linear、Apple/Kimi、报刊风） |
| [polyu-course-site](https://github.com/IcarusYe12138/polyu-course-site) | 非官方理大（PolyU）学生工具：将课程大纲与作业要求转为双语单文件 HTML 网页 |
| [apa7-citation](https://github.com/IcarusYe12138/apa7-citation) | 完整 APA 第 7 版引用、参考文献列表、悬挂缩进与 APA 6→7 规则 |
| [codex-transcript](https://github.com/IcarusYe12138/codex-transcript) | 将 Codex CLI JSONL 会话导出为双语单文件 HTML 审计记录（自动脱敏） |
