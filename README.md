# OpenClawDemo

一个基于 OpenClaw 的内容阅读自动化原型。当前核心能力是从《The Economist》PDF 中提取目录与正文，生成中英对照内容，并通过 Telegram 按文章编号分发。

仓库也保留了一次 YouTube 频道内容简报的探索记录，供后续扩展为内容采集与日报工作流。

> 这是一个个人实验项目，不是开箱即用的生产级应用。脚本目前依赖特定的 OpenClaw、Telegram 和本地电子书目录环境。

## 功能

- 读取最新一期 PDF 的目录（Table of Contents）和页码。
- 调用 Kimi API 翻译文章标题与正文段落。
- 生成带编号的文章目录及 JSON 索引。
- 根据编号提取单篇文章，输出中英对照内容。
- 通过 OpenClaw CLI 将目录、帮助信息和文章内容发送到 Telegram。
- 支持 `read`、`list`、`menu`、`help` 等基础命令。

## 工作流

```text
《The Economist》PDF
        ↓
提取目录、文章标题和页码
        ↓
翻译标题并生成编号索引
        ↓
Telegram 菜单 / 命令触发
        ↓
按编号提取正文、翻译并分段发送
```

## 项目结构

```text
scripts/
├── economist_toc.py              # 提取完整目录、翻译标题、导出全文
├── economist_interactive.py      # 生成编号菜单和文章索引
├── economist_read.py             # 按编号读取、翻译并发送文章
├── economist_article.py          # 按标题提取文章
├── economist_bot.py              # /read、/list、/help 命令处理
├── economist_tg_bot.py           # Telegram 消息处理原型
├── economist_menu.py             # 交互菜单实验版本
├── economist_poller.py           # 命令轮询实验版本
├── economist_command_processor.py# 命令处理实验版本
├── bot_trigger.py                # 通过临时文件手动触发命令
└── economist_quick_read.py       # 读取文章的快捷入口

economist_index_*.json            # 已生成的文章编号索引
economist_toc_*.txt               # 已生成的中英目录
economist_full_content_*.txt      # 已提取的期刊全文
article_*.txt                      # 单篇文章中英对照结果
BOT_USAGE_GUIDE.md                 # Telegram Bot 使用说明
ECONOMIST_BOT_GUIDE.md             # 阅读助手使用说明
youtube-crawler-notes.md           # YouTube 抓取方案调研
蛋小黄内容简报_*.md                 # YouTube 内容简报样例
```

## 快速开始

### 1. 准备运行环境

- Python 3.10+
- OpenClaw CLI，并已配置 Telegram 消息通道
- `PyMuPDF`：`pip install PyMuPDF`
- 包含 `01_economist/te_日期/` 目录结构的本地 PDF 仓库
- 可用的 Kimi API 凭据

### 2. 配置本地环境

当前脚本中的 PDF 仓库路径、Telegram 会话目标及 Kimi API 凭据均为早期实验时的硬编码配置。运行前请按自己的环境修改相关脚本中的配置；不要把真实凭据提交到 Git。

建议先将这些配置改为环境变量或本地未跟踪的配置文件，例如：

```text
ECONOMIST_REPO_DIR=/path/to/ebook-repository
KIMI_API_KEY=your_api_key
TELEGRAM_CHAT_ID=your_chat_id
```

> 当前代码尚未统一读取上述环境变量；它们是推荐的改造方向，而非现成配置接口。

### 3. 生成文章菜单

```bash
python scripts/economist_interactive.py
```

脚本会寻找最新 PDF，提取文章列表，生成 `economist_index_*.json`，并将编号菜单发送到 Telegram。

### 4. 阅读指定文章

```bash
python scripts/economist_read.py 3
```

该命令会读取第 3 篇文章，逐段翻译，并通过 Telegram 发送中英对照内容。

### 5. 手动触发命令

适用于没有部署常驻 Webhook/Bot 服务的场景：

```bash
echo "read 3" > /tmp/bot_command.txt
python scripts/bot_trigger.py
```

支持的命令：

| 命令 | 说明 |
| --- | --- |
| `read 编号` | 阅读指定文章，例如 `read 3` |
| `list` | 发送前若干篇文章列表 |
| `menu` | 重新生成并发送完整目录 |
| `help` | 发送帮助信息 |

更多使用示例见 [BOT_USAGE_GUIDE.md](BOT_USAGE_GUIDE.md) 和 [ECONOMIST_BOT_GUIDE.md](ECONOMIST_BOT_GUIDE.md)。

## 已包含的示例结果

仓库包含 2026-02-14 一期的离线处理结果，可直接查看格式和数据结构：

- `economist_index_2026.02.14.json`：文章编号索引。
- `economist_toc_2026.02.14.txt`：中英对照目录。
- `economist_full_content_2026.02.14.txt`：从 PDF 提取的全文内容。
- `article_2026.02.14_*.txt`：单篇文章的中英对照结果。

## 当前限制与后续改进

- 路径和配置存在硬编码，主要面向原 Codespaces/Linux 环境；尚未适配 Windows。
- 没有依赖锁定文件（如 `requirements.txt`）或自动化测试。
- 多个 Bot/菜单脚本是不同实验阶段的实现，功能存在重叠，尚未收敛为单一入口。
- 当前索引样例的文章数量和板块分类仍需校验，目录解析规则有改进空间。
- 自动回复目前更适合通过手动触发或外部调度实现；完整 Telegram Webhook/轮询服务尚未产品化。
- 文章内容的获取、保存和分发应遵守原始出版物的版权和使用条款。

## 安全说明

请勿在源码、文档、提交记录或聊天消息中保存 API Key、Bot Token、Chat ID 等真实凭据。若仓库历史中曾出现真实密钥，应立即在对应服务商处撤销并重新生成。

## 许可证

当前仓库未声明许可证。若计划公开发布或复用，请补充合适的许可证文件。
