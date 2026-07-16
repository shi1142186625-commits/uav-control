# Git 基础操作

## 三个区域

1. 工作区：正在编辑的文件。
2. 暂存区：准备放入下一次提交的修改。
3. 提交历史：已经保存的版本快照。

## 常用流程

```text
修改文件 -> 查看状态 -> 暂存修改 -> 提交版本 -> 推送到 GitHub
```

常用命令：

```bash
git status
git diff
git add README.md
git commit -m "docs: update learning progress"
git log --oneline
git push
```

## 提交原则

- 一次提交只表达一个明确变化。
- 提交前运行 `git status` 和 `git diff --staged`。
- 不提交密码、令牌、大型生成文件和个人隐私数据。
- 不要使用 `git add .` 代替思考；初学阶段优先明确指定文件。

