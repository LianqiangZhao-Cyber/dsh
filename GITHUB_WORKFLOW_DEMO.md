# GitHub 工作流演示

这个文件用于演示一条可复现、可审查的 GitHub 协作流程。

## 本次流程

1. 从最新的 `main` 创建独立工作树和功能分支。
2. 在工作树中新增文件并检查改动。
3. 编写清晰的提交信息并提交。
4. 将功能分支推送到 GitHub。
5. 创建 Pull Request，由 GitHub Actions 验证改动。
6. 检查通过后，将 Pull Request 合并到 `main`。
7. 删除已合并的功能分支，并同步主分支。

## 常用命令

```bash
git switch main
git pull --ff-only
git switch -c docs/github-workflow-demo
git add GITHUB_WORKFLOW_DEMO.md .github/workflows/markdown-check.yml
git commit -m "docs: add GitHub workflow demo"
git push -u origin docs/github-workflow-demo
gh pr create --base main --head docs/github-workflow-demo
gh pr checks --watch
gh pr merge --merge --delete-branch
git switch main
git pull --ff-only
```

## 为什么使用 Pull Request

Pull Request 把分支差异、提交记录、自动检查和讨论集中到一个页面，
让合入主分支之前有明确的审查与验证环节。
