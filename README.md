# 📥 BloggerVault (博主金库)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.9+](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/downloads/)

这是一个用于**自动化备份**特定博主文章的工具。它可以抓取文章全文、保留原始排版，并将图片本地化存储，确保即使在离线状态下也能拥有完整的阅读体验。

## ✨ 核心功能

* **全文抓取**：自动提取文章标题、正文、发布时间及分类。
* **图片本地化**：自动下载文章内的所有图片，并修改 HTML/Markdown 引用指向本地路径。
* **多格式支持**：支持导出为 **Markdown** (方便预览) 或 **PDF** (方便打印/长期保存)。
* **增量更新**：自动检测已下载的文章，仅抓取博主新发布的更新。
* **目录索引**：自动生成 `index.md` 索引页，方便快速检索。

## 🚀 快速开始

### 1. 克隆仓库
```bash
git clone [https://github.com/你的用户名/项目名.git](https://github.com/你的用户名/项目名.git)
cd 项目名

```

### 2. 安装依赖

```bash
pip install -r requirements.txt

```

### 3. 配置目标

在 `config.yaml` 中添加你想抓取的博主主页链接：

```yaml
targets:
  - name: "博主名称A"
    url: "[https://example.com/author/a](https://example.com/author/a)"
  - name: "博主名称B"
    url: "[https://another-blog.com/b](https://another-blog.com/b)"

```

### 4. 运行备份

```bash
python main.py

```

## 📂 存储结构

备份后的文件将按以下结构组织：

```text
archives/
├── 博主名称A/
│   ├── images/          # 文章图片
│   ├── 2023-01-01_文章标题.md
│   └── index.md         # 该博主的文章列表
└── 博主名称B/

```

## ⚖️ 免责声明

本工具仅用于**个人学习和备份**用途。请在使用时遵守：

1. **Robots 协议**：尊重目标网站的爬虫限制。
2. **版权声明**：备份内容归原作者所有，请勿在未获授权的情况下进行商业传播。
3. **频率控制**：请合理设置抓取间隔，避免对目标服务器造成压力。

---

⭐ 如果这个项目对你有帮助，欢迎点个 Star！
