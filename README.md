# Collaborative Markdown Blog

这是一个用于练习 GitHub 团队协作流程的 Markdown 静态博客项目。

## 项目描述

本项目模拟实验室团队协作场景，由 3-5 人共同维护一个 Markdown 知识库或静态博客。

项目使用 MkDocs 构建静态文档网站，并通过 GitHub Actions 自动部署到 GitHub Pages。

## 核心任务

本项目主要练习以下内容：

1. 每人创建独立分支撰写内容
2. 通过 Pull Request 提交修改
3. 至少完成一次 Code Review
4. 模拟并解决一次合并冲突
5. 使用 GitHub Actions 自动部署到 GitHub Pages

## 技术栈

* Markdown
* MkDocs
* Git
* GitHub
* Pull Request
* Code Review
* GitHub Actions
* GitHub Pages

## 项目结构

```text
Collaborative-Markdown-Blog/
├─ docs/
│  ├─ index.md
│  └─ posts/
│     ├─ git-basics.md
│     ├─ pr-workflow.md
│     └─ github-actions.md
├─ .github/
│  └─ workflows/
│     └─ deploy.yml
├─ mkdocs.yml
├─ requirements.txt
├─ .gitignore
└─ README.md
```

## 本地运行方式

1. 创建 Python 虚拟环境

```bash
python -m venv .venv
```

2. 激活虚拟环境

```bash
.venv\Scripts\activate.bat
```

3. 安装依赖

```bash
pip install -r requirements.txt
```

4. 启动本地预览

```bash
mkdocs serve
```

5. 打开浏览器访问

```text
http://127.0.0.1:8000
```

## 团队协作流程

本项目采用以下 GitHub 协作流程：

1. 从 main 分支创建自己的 feature 分支
2. 在 feature 分支中修改 Markdown 文件
3. 使用 git add 和 git commit 保存本地修改
4. 使用 git push 将分支上传到 GitHub
5. 创建 Pull Request
6. 邀请他人进行 Code Review
7. 根据 Review 意见继续修改
8. Review 通过后合并到 main 分支

## 示例命令

创建新分支：

```bash
git checkout main
git pull origin main
git checkout -b feature/your-task-name
```

提交修改：

```bash
git status
git add .
git commit -m "docs: update article"
git push -u origin feature/your-task-name
```

## 已完成内容

* Git 基础入门文章
* Pull Request 协作流程文章
* GitHub Actions 自动部署文章
* 合并冲突模拟与解决
* GitHub Actions 自动部署配置

## 自动部署

当 main 分支更新后，GitHub Actions 会自动运行：

1. 安装项目依赖
2. 构建 MkDocs 网站
3. 部署到 GitHub Pages

部署配置文件位于：

```text
.github/workflows/deploy.yml
```

## 参考项目

* firstcontributions/first-contributions
* tiimgreen/github-cheat-sheet

## 项目目的

通过这个项目，可以完整练习真实团队中常见的 GitHub 协作流程，包括分支管理、Pull Request、Code Review、冲突解决和自动化部署。
