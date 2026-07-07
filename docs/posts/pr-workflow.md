# Pull Request 协作流程

Pull Request，简称 PR，是团队协作中常见的修改提交方式。

## 一、PR 是什么？

PR 的意思是：

我在自己的分支中完成了一些修改，请求把这些修改合并到 main 分支。

PR 不是简单上传文件，而是一个可以讨论、检查和修改的协作过程。

## 二、本项目中的 PR 流程

1. 从 main 分支创建 feature 分支
2. 在 feature 分支中修改 Markdown 文件
3. 提交 commit
4. push 到 GitHub
5. 创建 Pull Request
6. 邀请别人 Review
7. 根据意见继续修改
8. Review 通过后合并到 main

## 三、为什么不直接修改 main？

main 分支代表项目稳定版本。

如果所有人都直接修改 main，容易造成：

- 内容混乱
- 修改无法审查
- 错误直接进入主分支
- 多人修改时更容易冲突