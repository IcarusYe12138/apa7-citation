# APA 7 Citation（APA 第 7 版引用格式指南）

[English](README.md) | 繁體中文（香港） | [简体中文](README.zh-CN.md)

![Format](https://img.shields.io/badge/Format-Agent%20Skill-2F2FE4?style=flat-square)
![Standard](https://img.shields.io/badge/Standard-APA%207th%20Edition-2F2FE4?style=flat-square)
![Use%20Case](https://img.shields.io/badge/Use%20Case-Academic%20Writing-2F2FE4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2F2FE4?style=flat-square)

為學術寫作設計的輕量 AI Agent Skill，內置完整的 **APA 第 7 版（APA 7th edition）引用與參考文獻排版規範**，支援 Claude Code、Codex 與 Antigravity。

以 [MIT License](LICENSE) 發佈。

## 涵蓋內容

| 功能 | 覆蓋範圍 |
| --- | --- |
| 文內引用 | 括號式與敘述式引用、各類作者數量及特殊情況 |
| 參考文獻列表 | 完整排版規則、排序與行距 |
| 文獻類型 | 7+ 種常見類型附範例（期刊、書籍、網頁、報告等） |
| 版面格式 | 懸掛縮排設定、DOI/URL 規範 |
| APA 6 → 7 | 兩版關鍵差異對照 |
| 錯誤檢查 | 常見錯誤與修正清單 |

## 安裝

```bash
git clone https://github.com/IcarusYe12138/apa7-citation.git ~/.agents/skills/apa7-citation
```

如需於 Claude Code 或其他 Agent 使用，建立符號連結即可：

```bash
ln -s ~/.agents/skills/apa7-citation ~/.claude/skills/apa7-citation
```

## 用法

當對話涉及以下關鍵詞或任務時，Skill 會自動啟動：

- 「APA 引用」/「參考文獻格式」/「懸掛縮排」
- 格式化期刊論文、書籍或網頁的 APA 7 引用條目
- 檢查並修正 APA 6→7 的格式差異與常見錯誤

## 常見問題

**這個 Skill 有任何運行依賴嗎？**  
沒有。本倉庫核心為單一純 Markdown 檔 [`SKILL.md`](SKILL.md)，零依賴即可載入。

**是否同時支援文內引用與參考文獻列表？**  
是，涵蓋括號式／敘述式文內引用、作者數量規則、懸掛縮排及 DOI/URL 格式規範。

## 官方參考

- [APA Style Guidelines](https://apastyle.apa.org/style-grammar-guidelines)
- [Academic Writer](https://academicwriter.apa.org/)

## 相關 AI Agent Skills

| 倉庫 | 用途 |
| --- | --- |
| [html-ppt-editor](https://github.com/IcarusYe12138/html-ppt-editor) | 通用 Material 3 Expressive HTML 簡報預覽 HUD、可視化編輯器、15 語系/RTL 與矢量 PDF 匯出 |
| [corporate-writing-skills](https://github.com/IcarusYe12138/corporate-writing-skills) | 企業傳播與公關寫作套件：持份者分析、8 類文體、衛報體例與中英去 AI 腔 |
| [latex-cv](https://github.com/IcarusYe12138/latex-cv) | 預製 XeLaTeX 履歷範本與 Agent 工作流：迭代打磨、控頁數並匯出可投遞 PDF |
| [portfolio-site-kit](https://github.com/IcarusYe12138/portfolio-site-kit) | 零建構三語（EN / 简中 / 繁中）個人作品集靜態站方法論，兼顧海外與內地訪問 |
| [html-research-dashboard](https://github.com/IcarusYe12138/html-research-dashboard) | 單文件零依賴 HTML 決策儀表板與調研報告（Linear、Apple/Kimi、報刊風格） |
| [polyu-course-site](https://github.com/IcarusYe12138/polyu-course-site) | 非官方理大（PolyU）學生工具：將課程大綱與作業要求轉為雙語單文件 HTML 網頁 |
| [apa7-citation](https://github.com/IcarusYe12138/apa7-citation) | 完整 APA 第 7 版引用、參考文獻列表、懸掛縮排與 APA 6→7 規則 |
| [codex-transcript](https://github.com/IcarusYe12138/codex-transcript) | 將 Codex CLI JSONL 會話匯出為雙語單文件 HTML 審計記錄（自動脫敏） |
