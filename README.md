# Link Library

[![ClawHub](https://img.shields.io/badge/ClawHub-link--library-blue)](https://clawhub.ai/s/link-library)
[![Version](https://img.shields.io/badge/version-1.0.0-green)](https://github.com/Nowhitestar/link-library)
[![License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

> Personal knowledge base that captures web content and makes it retrievable for future conversations and writing.

Link Library 是一个 **OpenClaw Skill**，帮助你构建个人知识库。它可以自动保存网页内容（文章、推文、视频、播客、图片、PDF），并支持语义搜索，让你随时找到之前保存的内容。

---

## ✨ 特性

- 🤖 **智能保存** — 自动检测对话中的兴趣信号，无需显式指令即可保存
- 📝 **原文保存** — 完整保存原始内容，不截断、不丢失
- 🔍 **语义搜索** — 基于嵌入向量的智能检索
- 🏷️ **自动标签** — 自动生成摘要和标签
- 🌐 **多平台支持** — Twitter/X、微信公众号、知乎、YouTube、Bilibili 等
- 🔗 **知识图谱** — 支持条目之间的关联

---

## 📦 安装

### 通过 ClawHub 安装（推荐）

```bash
clawdhub install link-library
```

### 手动安装

```bash
cd ~/.openclaw/skills/
git clone https://github.com/Nowhitestar/link-library.git
```

---

## 🚀 使用方法

### 自动保存触发条件

**无需指令自动保存：**
- "帮我总结一下这篇文章"
- "记一下这个链接"
- "放进知识库"

**询问后保存：**
- 分享链接 + 积极评论（"这篇不错"、"有意思"、"学到了"）
- 询问链接相关内容

### 搜索已保存内容

```
"帮我找之前保存的关于 AI 的文章"
"我之前存的那篇推特 thread 在哪里？"
"用我知识库里的资料写一篇文章"
```

---

## 📁 存储结构

所有内容保存在 `~/.openclaw/workspace-main/library/`：

```
library/
├── articles/     # 网页文章、博客、知乎、微信公众号
├── tweets/       # Twitter/X 推文和 thread
├── videos/       # YouTube、Bilibili 视频
├── podcasts/     # 播客节目
├── papers/       # 学术论文、PDF
├── images/       # 信息图、视觉内容
└── misc/         # 其他内容
```

每个条目都是 Markdown 文件，包含：
- YAML 前置元数据（标题、来源、作者、标签等）
- 内容摘要
- **完整原文**
- 引用和笔记

---

## 🛠️ 支持的内容类型

| 类型 | URL 模式 | 获取方式 |
|------|----------|----------|
| 文章 | 通用网页 | Jina AI Reader |
| 微信文章 | mp.weixin.qq.com | Camoufox 浏览器 |
| 推文 | x.com, twitter.com | xreach CLI |
| Thread | x.com | xreach thread |
| YouTube | youtube.com | yt-dlp + 字幕 |
| Bilibili | bilibili.com | yt-dlp + 字幕 |
| 论文 | arxiv.org, PDF | web_fetch |
| 图片 | 图片 URL | 下载 + 描述 |

---

## 📋 条目模板

每个保存的条目遵循统一格式：

```yaml
---
title: "文章标题"
source: Twitter/X
url: https://x.com/...
author: "@username"
date_published: "2024-03-19"
date_saved: "2024-03-19"
type: tweet
-tags: [tag1, tag2, ...]
status: unread
---

# 文章标题

## Summary
简要摘要...

## Key Points
- 要点 1
- 要点 2

## Original Content
完整原文内容...

## Notes
个人笔记...
```

---

## 🔧 依赖

- OpenClaw >= 1.0
- qmd（用于语义搜索，可选）
- agent-reach（用于获取内容，可选）

---

## 🤝 贡献

欢迎提交 Issue 和 PR！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/amazing`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送分支 (`git push origin feature/amazing`)
5. 创建 Pull Request

---

## 📝 许可证

MIT License © 2024 Nowhitestar

---

## 🔗 相关链接

- [ClawHub 页面](https://clawhub.ai/s/link-library)
- [OpenClaw 文档](https://docs.openclaw.ai/)
- [问题反馈](https://github.com/Nowhitestar/link-library/issues)

---

> 💡 **提示**：Link Library 会自动索引保存的内容。每次新增文件后，记得运行 `qmd update && qmd embed` 更新搜索索引！
