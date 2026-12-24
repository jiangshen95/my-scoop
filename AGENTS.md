# AGENTS.md

本文件适用于整个仓库，供 AI 编码代理和自动化工具遵循。除非用户当次指令明确覆盖，否则必须遵守。

## 仓库概况

- 这是个人 Scoop bucket，远端 `origin` 为 `git@github.com:jiangshen95/my-scoop.git`，主分支为 `main`。
- `bucket/*.json`：Scoop manifest，一个应用一个文件。
- `scripts/<app>/`：仅该应用使用的注册表、安装上下文等辅助文件。
- `.github/workflows/excavator.yml`：每 4 小时自动检查并推送版本更新；Excavator 可能随时向 `main` 提交新版本。
- `main` 直接供 Scoop 使用，必须始终保持 JSON 有效、版本与哈希正确，不得提交半成品或冲突标记。

## 强制工作流

### 1. 开始前必须先拉取

每次开始操作本仓库之前（包括继续上一轮未完成的工作），必须先执行：

```bash
git status --short
git pull --rebase origin main
```

- 不得基于过期的本地 `main` 修改文件、创建提交或推送。
- 工作区已有未提交改动时，先确认其归属，不要覆盖、丢弃或擅自提交与本次任务无关的改动。
- `git pull --rebase` 遇到冲突时，保留远端最新的自动更新结果，并在最新版本上重新应用本次修改；无法判断时停止并向用户说明。
- 禁止使用 `git reset --hard`、`git checkout -- .`、`git clean -fd` 等命令丢弃工作区改动。

### 2. 只做任务所需的修改

- 保持改动最小，不批量格式化、不更新无关应用、不改写 Git 历史。
- 新增应用前先搜索 `bucket/` 是否已有同名 manifest。
- 不提交下载的安装包、二进制文件、缓存、日志或密钥。

### 3. 完成后自动提交并推送

任务完成且验证通过后，无需再次询问用户，必须直接执行：

```bash
git add <本次修改的文件>
git diff --cached --check
git commit -m "<message>"
git push origin main
```

- 只暂存本次任务相关文件；不要用 `git add -A` 或 `git add .` 将无关改动一并提交。
- 没有实际文件改动时不创建空提交，也不推送。
- 推送被拒绝（non-fast-forward）时，执行 `git pull --rebase origin main`，重新验证后再推送。
- 如果拉取后 Excavator 已更新同一 manifest，以最新版本为准重新应用本次修改，不得覆盖为较旧版本。
- 禁止使用 `git push --force`、`--force-with-lease` 或 `git commit --no-verify`。

## Scoop manifest 规范

### 基本约定

- 文件名：`bucket/<app>.json`，`<app>` 小写并与 Scoop 应用名一致。
- 使用 4 空格缩进、UTF-8，不写 JSON 注释，不加尾逗号；保持与现有 manifest 一致的格式。
- `description` 使用简洁英文；`homepage` 指向项目主页；`license` 使用 SPDX 标识。
- 仅收录 Windows 资产；`architecture` 按实际上游构建填写（如 `64bit`），不要虚构不存在的架构。
- `version` 使用最新稳定 release；下载 URL 必须指向该版本不可变的官方资产地址。
- `hash` 必须是该资产真实的 SHA-256；优先核对上游 `checksums.txt` 等官方校验信息，没有时下载后计算。
- 优先使用官方便携包（zip/tar.gz）。若只有安装器，优先采用 Scoop 可展开的官方安装包，并按仓库现有模式编写 `pre_install` 或 `installer`，不要直接执行未知安装器。
- 每个新 manifest 都必须配置可用的 `checkver` 和 `autoupdate`；`autoupdate` 的 URL 使用 `$version` 或上游实际的命名规则，并确保替换后能命中真实资产。
- 根据实际情况填写 `bin`、`shortcuts`、`extract_dir`、`notes`；`notes` 用于说明数据目录位于 Scoop 之外、内置更新器会替换程序文件、首次运行要求等注意事项。
- 需要额外注册表或安装脚本时，放入 `scripts/<app>/`，并遵循现有 manifest 的引用方式。

### 提交前验证

- JSON 语法有效，例如：`python3 -m json.tool "bucket/<app>.json" >/dev/null`。
- 下载 URL 可访问，SHA-256 与 manifest 一致。
- `checkver` 能命中最新版本，`autoupdate` 替换 `$version` 后生成的 URL 与实际资产一致。
- 在 Windows 且具备 Scoop 工具时，额外使用 Scoop 官方 `bin/checkver.ps1`、`bin/checkhashes.ps1` 校验；必要时实际执行 `scoop install <app>` 验证。
- 清理临时文件，确认 `git diff` 只包含预期改动。

## 提交信息

- 提交信息使用英文、祈使语气，简洁说明本次变更；沿用仓库现有格式：
  - 新增应用：`<app>: Add version <version>`，例如 `plume: Add version 0.2.1`
  - 版本更新：`<app>: Update to version <version>`
  - 修复或调整：`<app>: <imperative summary>`
  - 仓库级文档、CI 或维护任务：`docs: ...`、`ci: ...`、`chore: ...`
- 一个提交只表达一件事；不要提交临时文件、下载产物或合并冲突标记。

## 其他约束

- 未经任务明确要求，不修改 `scripts/`、`.github/` 或其他应用的文件。
- 不主动修改 Excavator 工作流或发布流程；如确需修改，先向用户说明影响。
- 不泄露、不提交 token、密码、Cookie、邮箱凭据等任何敏感信息。
- 本文件同样受上述拉取、验证、提交和推送流程约束。
