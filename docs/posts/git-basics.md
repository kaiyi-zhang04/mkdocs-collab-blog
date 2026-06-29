# Git 基础入门

Git 是一个版本控制工具，可以记录项目文件的修改历史。

## 一、为什么需要 Git？

在多人协作项目中，如果所有人都直接修改同一份文件，就容易出现：

- 不知道谁改了什么
- 文件被别人覆盖
- 出错后无法恢复
- 多个人同时修改同一处内容时产生冲突

Git 可以帮助我们记录每一次修改，并支持多人在不同分支上协作。

## 二、本项目中的基本流程

本项目采用以下流程：

1. 从 main 分支创建自己的 feature 分支
2. 在 feature 分支中修改 Markdown 文件
3. 提交 commit
4. push 到 GitHub
5. 创建 Pull Request
6. 等待 Code Review
7. Review 通过后合并到 main

## 三、commit 和 push 的区别

`git commit` 是把修改保存到本地仓库。

`git push` 是把本地提交上传到 GitHub 远程仓库。

所以，commit 不等于上传。只有 push 之后，GitHub 页面上才会看到修改。