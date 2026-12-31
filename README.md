# APA 7 Citation

English | [繁體中文（香港）](README.zh-HK.md) | [简体中文](README.zh-CN.md)

![Format](https://img.shields.io/badge/Format-Agent%20Skill-2F2FE4?style=flat-square)
![Standard](https://img.shields.io/badge/Standard-APA%207th%20Edition-2F2FE4?style=flat-square)
![Use%20Case](https://img.shields.io/badge/Use%20Case-Academic%20Writing-2F2FE4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2F2FE4?style=flat-square)

**APA 7 Citation** is a lightweight AI agent skill providing complete **APA 7th edition citation and reference formatting guidelines** for academic writing — covering in-text citations, reference lists, hanging indents, DOI/URL rules, APA 6→7 differences, and common error checks. Compatible with Claude Code, Codex, and Antigravity.

Released under the [MIT License](LICENSE).

## What It Covers

| Feature | Coverage |
| --- | --- |
| In-text citations | Parenthetical & narrative citations, all author counts, special cases |
| Reference list | Complete formatting rules, ordering, double-spacing |
| Reference types | 7+ core types (journal, book, chapter, website, report, etc.) with examples |
| Layout & styling | Hanging indent setup, DOI/URL formatting |
| APA 6 → 7 migration | Key changes between editions |
| Error checking | Common mistakes and corrections table |

## Install

```bash
git clone https://github.com/IcarusYe12138/apa7-citation.git ~/.agents/skills/apa7-citation
```

For Claude Code or other agents, symlink into the agent's skills directory:

```bash
ln -s ~/.agents/skills/apa7-citation ~/.claude/skills/apa7-citation
```

## Usage

Once installed, the skill activates automatically when you ask about APA citations, reference lists, or formatting:

- "Format this journal article in APA 7"
- "Check my in-text citations for APA 7th edition errors"
- "How do I set a hanging indent and format DOIs in APA 7?"
- "Convert these APA 6 references to APA 7"

## Frequently Asked Questions

**What does this AI agent skill actually do?**  
It equips coding and writing agents (Claude Code, Codex, Antigravity) with a concise, structured APA 7th edition rulebook so citations, reference lists, and formatting checks stay consistent during academic drafting.

**Does it cover both in-text citations and reference list formatting?**  
Yes — parenthetical and narrative in-text rules, all author-count tiers, hanging indents, DOI/URL conventions, and APA 6→7 changes are included in [`SKILL.md`](SKILL.md).

**Are there any runtime dependencies?**  
None. It is a single pure-Markdown `SKILL.md` file with zero external dependencies.

## Official References

- [APA Style Guidelines](https://apastyle.apa.org/style-grammar-guidelines)
- [Academic Writer](https://academicwriter.apa.org/)

## Related AI Agent Skills

| Repository | Purpose |
| --- | --- |
| [html-ppt-editor](https://github.com/IcarusYe12138/html-ppt-editor) | Universal Material 3 Expressive preview HUD, in-browser visual editor, 15-locale/RTL UI, and vector PDF exporter for HTML decks |
| [corporate-writing-skills](https://github.com/IcarusYe12138/corporate-writing-skills) | Bundled PR & corporate communications suite with Guardian-style English register and EN/ZH anti-AI polish |
| [latex-cv](https://github.com/IcarusYe12138/latex-cv) | Prebuilt XeLaTeX CV/resume templates and agent-driven workflow to shape, page-fit, and compile PDFs |
| [portfolio-site-kit](https://github.com/IcarusYe12138/portfolio-site-kit) | Zero-build trilingual (EN / 简中 / 繁中) personal portfolio static-site methodology for global + mainland-China reach |
| [html-research-dashboard](https://github.com/IcarusYe12138/html-research-dashboard) | Single-file, zero-dependency HTML decision dashboards & research reports (Linear, Apple/Kimi, news-press skins) |
| [polyu-course-site](https://github.com/IcarusYe12138/polyu-course-site) | Unofficial PolyU student skill turning syllabi and assignment briefs into bilingual HTML course pages |
| [apa7-citation](https://github.com/IcarusYe12138/apa7-citation) | Complete APA 7th edition citation, reference-list, hanging-indent, and APA 6→7 rules for academic writing |
| [codex-transcript](https://github.com/IcarusYe12138/codex-transcript) | Export Codex CLI JSONL session logs into single-file bilingual HTML transcripts with redacted secrets |
