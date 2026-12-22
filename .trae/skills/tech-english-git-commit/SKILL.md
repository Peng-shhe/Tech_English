---
name: tech-english-git-commit
description: Stage and commit Tech_English repo changes. Use when the user says git commit, commit, or 提交. Excludes Office lock files; uses PowerShell here-string messages; never pushes unless asked.
---

# Tech_English Git Commit

在 `e:\Tech_English` 仓库中完成一次干净的本地提交。仓库工作语言为中文，最终用中文汇报。

## 最快路径

1. `git status` + `git diff --stat HEAD`（在 `e:\Tech_English` 下）查看改动；对已修改的文档可用 `git diff <file>` 快速确认内容。
2. 暂存：显式列出文件路径，不要用 `git add -A`/`git add .`。
   - 跟踪文件的修改/删除：`git add -u`。
   - 新增文件：逐个 `git add <path>`（中文路径直接传，PowerShell 中含空格或特殊字符时加引号）。
   - **永远排除 Office 锁文件**：`~$*.pptx`、`~$*.docx` 等 `~$` 开头的临时文件。
3. 提交信息用 PowerShell here-string（heredoc `<<'EOF'` 在 PowerShell 会报错）：

```powershell
git commit -m @"
<一行中文概要>

- <要点1>
- <要点2>
"@
```

4. `git status --short` 验证工作区干净（仅剩 `~$*` 锁文件可接受），报告提交短哈希与变更统计。

## 规则

- 只提交，**不推送**；用户明确说“推送/push”时才执行 `git push`。
- 提交信息用中文，首行为简洁概要（如“新增Part 4讲稿”“更新演讲稿：…”），正文列要点。
- 不 amend、不 force、不 reset/clean，除非用户明确要求。
- 构建产物（`Spectroscopy_and_Spectral_Imaging.pptx`、`build_v2.py`、`演讲稿.md`、`_media/`）属于正常版本内容，可提交；临时检查脚本与 `_render/`、`_sheets*` 等中间产物不要提交。
