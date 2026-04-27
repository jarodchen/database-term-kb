# 数据库术语知识库

系统化、结构化的数据库核心术语与技术概念知识库。

## 📖 内容概览

本知识库按照以下维度组织内容：

- **索引与查询优化**: B树、B+树、哈希索引、聚簇索引、覆盖索引等
- **存储与物理结构**: 数据页、区段、表空间、文件组织等
- **事务与并发控制**: ACID、隔离级别、MVCC、锁机制等
- **日志与持久化**: WAL、Redo Log、Undo Log、Binlog等
- **架构与设计模式**: 存储引擎、缓冲池、检查点等
- **特定功能索引**: 全文索引、空间索引、函数索引等

## 🚀 在线访问

**[👉 立即访问知识库](https://jarodchen.github.io/database-term-kb/)**

## 📂 项目结构

```
database-term-kb/
├── html/              # 构建后的静态资源（部署到 GitHub Pages）
│   ├── 01-索引与查询优化/
│   ├── 02-存储与物理结构/
│   ├── 03-事务与并发控制/
│   ├── 04-日志与持久化/
│   ├── 05-架构与设计模式/
│   ├── 06-特定功能索引/
│   └── ...
└── .github/
    └── workflows/
        └── deploy.yml # GitHub Actions 自动部署配置
```

## 🔄 自动化部署

本项目使用 GitHub Actions 自动部署到 GitHub Pages：

- **触发条件**: 推送代码到 `main` 分支或手动触发工作流
- **部署目标**: `html/` 目录下的所有静态资源
- **访问地址**: `https://jarodchen.github.io/database-term-kb/`

## 📝 更新内容

1. 修改或添加 Markdown 源文件（在源项目中）
2. 重新构建生成静态 HTML
3. 将生成的 HTML 文件提交到此仓库的 `html/` 目录
4. 推送到 GitHub，自动触发部署

## 💡 技术栈

- **静态站点生成器**: VitePress
- **部署平台**: GitHub Pages
- **自动化**: GitHub Actions

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

*欢迎提出建议和贡献！*
