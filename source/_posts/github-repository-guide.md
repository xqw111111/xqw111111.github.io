---
title: GitHub 仓库使用指南：从下载项目到提交第一条 Pull Request
date: 2026-12-22 16:00:00
categories:
  - 技术
  - 开发工具
tags:
  - Git
  - GitHub
  - 版本控制
  - 开源协作
description: 从看懂仓库首页开始，介绍如何获取项目、上传代码、同步版本、使用分支和 Pull Request 协作，以及如何处理冲突和撤销误操作。
---

在 GitHub 上看到一个好用的工具，点开绿色的 Code 按钮，下载 ZIP，解压后却找不到安装程序。想给项目修个小问题，又不知道该选 Clone 还是 Fork。等到自己上传代码，终端明明提示提交成功，刷新网页却什么也没变。

这些问题对应三件不同的事：拿到项目、管理版本、和别人一起改代码。下面用一个名为 `csv-tools` 的示例项目，把这几个过程串起来。只想查某个操作，可以直接看第一张表。

<!-- more -->

## 1. 我现在该做什么？

| 现在的需求 | 从哪里开始 | 详见 |
| --- | --- | --- |
| 想找一个能直接安装的软件 | 先看 README 的安装说明，再找 Releases → Assets | 第 2 节 |
| 临时看一份源码 | Code → Download ZIP | 第 2 节 |
| 想在本地运行、修改，或者以后继续更新 | 复制仓库地址，执行 `git clone` | 第 3 节 |
| 把电脑里的项目第一次上传 | 创建空仓库，执行 `git init`，关联远程地址 | 第 4 节 |
| 已经有本地仓库，想提交新版本 | `status` → `add` → `commit` → `push` | 第 5 节 |
| 想同步同事的代码或在另一台电脑接着写 | 第一次用 `clone`，以后用 `pull` | 第 6 节 |
| 想在团队项目里开发功能 | 建分支，提交改动，发起 Pull Request | 第 7 节 |
| 想给没有写入权限的开源项目贡献代码 | Fork 到自己账号，再从自己的分支发起 Pull Request | 第 8 节 |
| 推送被拒绝，或两个人改了同一段代码 | 先看两边提交，再决定如何合并 | 第 9 节 |
| 想找回旧文件，或撤回错误提交 | 根据改动所在阶段选择 `restore` 或 `revert` | 第 10 节 |
| 想发布一个可供下载的版本 | 用 Tag 标记提交，创建 Release 并附上文件 | 第 11 节 |
| 遇到英文报错 | 按提示查原因 | 第 12 节 |

文中的 `your-name` 代表自己的 GitHub 用户名，`team-name` 代表团队账号，`original-owner` 代表原项目作者。示例默认主分支为 `main`。实际操作时以仓库里显示的地址、分支和文件名为准。各节可以独立查阅，创建仓库和克隆仓库是两种不同的起点。

## 2. 先看懂一个 GitHub 仓库

Git 是记录文件版本的工具。即使断网，也能在电脑上查看历史、创建分支、提交修改。GitHub 托管远程仓库，还提供问题讨论、代码审查、自动化测试和版本发布等功能。

例如，打开 [pandas-dev/pandas](https://github.com/pandas-dev/pandas)，地址中的 `pandas-dev` 是仓库所属的组织，`pandas` 是仓库名。遇到同名项目时，先确认所有者，避免把别人的副本当成原项目。

### 去哪里找信息

| 页面或文件 | 含义 | 什么时候看 |
| --- | --- | --- |
| Code | 代码与文件 | 浏览目录、切换分支、复制克隆地址 |
| README | 项目说明 | 先看项目用途、环境要求、安装方式和最小示例 |
| Releases | 发布版本 | 找安装包、压缩包、版本说明 |
| Issues | 问题与需求 | 搜索已知问题、报告错误、提出建议 |
| Pull requests | 合并请求，简称 PR | 查看哪些修改正在讨论或已经合并 |
| Actions | 自动化工作流 | 检查构建、测试、发布任务及其日志 |
| Commits / History | 提交记录 / 文件历史 | 查某次修改的内容、时间和原因 |
| LICENSE | 许可证 | 确认使用、修改和分发代码的条件 |
| CONTRIBUTING | 贡献指南 | 提交代码前查分支、测试和格式要求 |

有些项目会关闭部分功能。找不到 Issues 时，可以看 README 里指定的反馈渠道。

### 下载、克隆、派生，怎么选

**只想使用软件。** 先看 README。如果作者提供安装包，打开 Releases，选合适的版本，在 Assets（发布附件）中找匹配系统和处理器架构的文件。Windows 常见 `.exe` 和 `.msi`。标着 `Source code (zip)` 的通常是源码压缩包。对于 Python 库，作者可能建议直接通过包管理器安装。

**只想读一份代码。** 先选好分支或标签，再点 Code → Download ZIP。解压后有这一版的文件，没有 Git 提交历史，之后也不能直接在这个目录里用 `git pull` 更新。

**准备长期跟进。** 用 Clone（克隆）把仓库下载到本地。以后有更新，只需要同步差异。

**想给原作者提交修改。** 如果对原仓库没有写入权限，通常先 Fork（派生）到自己的 GitHub 账号，再 Clone 自己的副本。Fork 发生在 GitHub 上，Clone 发生在电脑上，两者可以一起使用。

### 只改一个错别字，需要下载整个项目吗？

可以直接在 GitHub 网页上完成。打开文件，点击铅笔图标，编辑后用 Preview（预览）检查内容。点击 Commit changes（提交更改），填写简短说明，再选择提交到当前分支，或新建分支发起 PR。可选项取决于仓库权限和分支规则。

如果要往已有仓库里上传几个文件，在文件列表上方选择 Add file → Upload files。网页上完成的提交也会进入远程历史。如果电脑里已经有这个仓库的副本，下次编辑前记得按第 6 节同步。

### 收藏项目和查找代码

- **Star** 用于收藏，**Watch** 用于订阅通知。只想以后能找到项目，点 Star 就够了。
- 在 GitHub 搜索框输入 `csv language:Python stars:>100 archived:false`，可筛选以 Python 为主要语言、星标超过 100 且未归档的相关项目。再看最近提交、发布记录和问题响应情况。
- 在仓库里打开具体文件，点击 **History** 查看它的历次修改。想知道某一行最后由哪次提交改动，可以看 **Blame**。
- 给别人引用代码时，在文件页面按 `y` 将分支链接切换到具体提交，再点行号或按住 Shift 选择多行。这样即使主分支继续更新，链接仍指向当时的内容。

## 3. 第一次在电脑上使用 GitHub

### 安装 Git，设置提交署名

从 [Git 官网](https://git-scm.com/downloads)安装后，在终端中检查版本。

```bash
git --version
```

第一次提交前，设置希望显示在提交记录中的名字和邮箱。下面的值需要替换为自己的信息。

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

`--global` 表示当前电脑用户的默认设置。工作项目和私人项目需要不同署名时，进入对应仓库，去掉 `--global` 再设置一次。

提交记录可能公开邮箱。希望隐藏个人邮箱，可以复制 [GitHub 邮箱设置](https://github.com/settings/emails) 中提供的 `noreply` 地址。用下面两条命令检查当前仓库实际采用的署名。

```bash
git config user.name
git config user.email
```

### 选 HTTPS 还是 SSH

两种方式都能克隆和推送。首次使用可以从 HTTPS 开始。

| 方式 | 地址示例 | 身份验证 |
| --- | --- | --- |
| HTTPS | `https://github.com/your-name/csv-tools.git` | 可通过凭据管理器在浏览器登录。若命令行要求输入密码，使用有相应权限的个人访问令牌 |
| SSH | `git@github.com:your-name/csv-tools.git` | 先在电脑上生成密钥对，把公钥添加到 GitHub，私钥留在本机 |

`user.name` 和 `user.email` 决定提交署名。能否推送取决于登录的账号和仓库权限。能下载公开仓库，也不代表能往里面写入。

### 把已有仓库克隆到本地

在 GitHub 仓库首页点击 Code → HTTPS，复制地址。进入准备存放项目的上级目录，执行：

```bash
git clone https://github.com/your-name/csv-tools.git
cd csv-tools
git remote -v
git status -sb
```

克隆会自动建立本地仓库，并将克隆来源命名为 `origin`。接着按 README 安装项目依赖。Git 只负责取回仓库里的内容，运行环境需要另外准备。

## 4. 把自己电脑上的项目上传到 GitHub

假设电脑里已经有一个 `csv-tools` 文件夹，里面有 `README.md` 和 `main.py`，此前没有使用 Git 管理。

### 第一步，建立空的远程仓库

打开 [New repository（新建仓库）](https://github.com/new)，选择 Owner（所有者）并填写 Repository name（仓库名）。Public 表示公开，Private 表示仅获授权的人可以访问。

本地已有项目时，创建远程仓库可以先不生成 README、.gitignore 和许可证，避免两边分别产生第一条提交。如果 GitHub 上已经有文件，最简单的做法通常是先克隆到新目录，再复制需要的本地文件，保留克隆得到的 `.git` 目录。

### 第二步，决定哪些文件要纳入版本管理

在项目根目录创建 `.gitignore`。下面以 Python 项目为例。

```text
.venv/
__pycache__/
*.pyc
.env
.env.*
!.env.example
*.log
```

虚拟环境、缓存和本地密钥通常无需上传。`.env.example` 可以保留变量名和占位值，方便其他人配置环境。

### 第三步，在本地留下第一个版本

在项目根目录打开终端，每次执行一行。

```bash
git init -b main
git status --short
git add -- README.md main.py .gitignore
git diff --cached --stat
git commit -m "初始化 CSV 处理工具"
```

`git init` 创建本地仓库。这次提交只包含明确选中的三个文件。项目里还有其他源码时，按实际情况补充路径。

### 第四步，关联 GitHub 并推送

```bash
git remote add origin https://github.com/your-name/csv-tools.git
git remote -v
git push -u origin main
```

`origin` 是远程仓库的简称，`main` 是这里要推送的分支。`-u` 建立本地分支和远程分支的跟踪关系。以后在这个分支执行 `git push` 即可。

刷新 GitHub 的 Code 页面，确认文件和提交说明都出现了。这套初始化步骤通常只做一次。

## 5. 日常更新：从修改文件到推送代码

假设刚给 `main.py` 增加了跳过空行的功能，也更新了 README。先检查改动，再决定哪些内容属于这一次提交。

```bash
git status -sb
git diff
git add -- main.py README.md
git diff --cached
git commit -m "读取 CSV 时跳过空行，并补充使用示例"
git push
```

这几条命令分别影响不同位置。

| 位置 | 保存什么 | 如何查看 |
| --- | --- | --- |
| 工作区 | 当前打开和编辑的文件 | `git status` 看文件列表，`git diff` 看已跟踪文件尚未暂存的差异 |
| 暂存区 | 准备放进下一次提交的版本 | `git diff --cached` |
| 本地仓库 | 已经提交的版本历史 | `git log -5 --oneline` |
| 远程仓库 | GitHub 已经收到的提交 | 打开相应分支的 Commits 页面 |

**为什么执行过 add，提交时还会漏掉刚写的几行？** 因为 `git add` 暂存的是当时的文件内容。假如暂存后又改了标题，就要再执行一次 `git add`，后面的改动才会进入本次提交。

### 看懂 git status 的两列

```text
## main...origin/main [ahead 1]
 M README.md
M  main.py
?? notes.txt
```

第一列表示暂存区的状态，第二列表示工作区的状态。

- `README.md` 的 M 在第二列，表示本地改过，还没暂存。
- `main.py` 的 M 在第一列，表示改动已暂存。
- `notes.txt` 前的 `??` 表示新文件尚未被跟踪。
- `ahead 1` 表示本地已有一个提交比最近记录的远程分支更新。

如果此时直接执行 `git push`，被推送的只有已经提交的版本。上面列出的三项未提交改动都留在电脑里。

### 常用的文件操作

| 需求 | 命令 |
| --- | --- |
| 只暂存一个文件 | `git add -- main.py` |
| 从文件中逐块选择改动 | `git add -p -- main.py` |
| 在仓库根目录暂存全部改动，包括删除 | `git add -A` |
| 重命名文件并暂存 | `git mv old.py new.py` |
| 删除已跟踪文件并暂存删除操作 | `git rm -- old.py` |
| 本地保留文件，下次提交后仓库不再跟踪它 | 先写入 `.gitignore`，再执行 `git rm --cached -- local.log` |
| 查看某个文件为什么被忽略 | `git check-ignore -v -- notes.txt` |

使用批量添加命令前，最好先看 `git status`。如果同时改了功能和无关的代码格式，可以分成两次提交。以后查问题或撤销其中一项时会方便很多。

## 6. 同步远程更新和换电脑

第一次在新电脑上使用项目，按第 3 节克隆。以后开始工作前，先看当前分支和工作区状态。工作区干净时，可以这样更新主分支。

```bash
git switch main
git pull --ff-only
```

`--ff-only` 要求本地分支能直接前进到远程版本。如果本地和远程分别有了新提交，Git 会先停下来，让人决定怎么整合。

### fetch、pull、push 有什么区别

| 命令 | 作用 | 适合什么时候用 |
| --- | --- | --- |
| `git fetch origin` | 取回远程更新，刷新本地的远程跟踪分支，保留当前工作区 | 先看看同事改了什么 |
| `git pull --ff-only` | 获取更新，并在能直接快进时更新当前分支 | 开工前同步已有项目 |
| `git push` | 把本地提交推送到远程 | 完成一次修改后共享 |

`origin/main` 是本机记录的远程主分支位置。想知道两边最新的差异，先执行 `fetch`。

```bash
git fetch origin
git log --oneline main..origin/main
git log --oneline origin/main..main
```

第二行列出远程有、本地主分支还没有的提交。第三行正好反过来。记住双点语法 `A..B` 取的是 B 有、A 没有的提交。

### 代码写到一半，临时要切换任务

先把正在写的内容临时收起来。`-u` 会包含未跟踪的新文件，不包括被忽略的文件。

```bash
git stash push -u -m "暂存 CSV 导出功能"
git stash list
```

切回原分支后，先通过 `git stash list` 确认那条记录的编号。假设它仍是列表第一条：

```bash
git stash apply "stash@{0}"
git status
```

确认恢复完整后，才用 `git stash drop "stash@{0}"` 删除对应备份。`apply` 会保留记录，方便恢复时出了问题再检查。

**换电脑之前**，记得把需要带走的版本提交并推送。另一台电脑克隆不到这台电脑上的暂存区、未推送提交、stash 和被忽略的文件。

## 7. 团队协作：用分支完成一次 Pull Request

假设团队仓库是 `team-name/csv-tools`，你有写入权限。有人在 Issue #42 里反馈，CSV 列名带空格会导致匹配失败。团队希望通过代码审查后再合并到主分支。

如果由自己报告问题，可以先在 Issues → New issue 里写清楚复现方法。比如用“CSV 表头带空格时无法读取 name 列”作为标题，正文给出最小输入、运行命令、实际报错、预期结果和软件版本。公开前先把真实数据换成可分享的样例。

### 从主分支新建功能分支

在团队仓库的本地副本中，先确认没有未处理的修改。

```bash
git status -sb
git switch main
git pull --ff-only
git switch -c fix/header-spaces
```

`git switch -c` 会创建并切换到新分支。之后的提交会留在这个分支上，团队主分支暂时保持原样。

### 提交修改并推送分支

修改 `main.py`，再用带空格和不带空格的列名分别测试。确认结果后执行：

```bash
git add -- main.py
git diff --cached
git commit -m "去除 CSV 列名两端的空格"
git push -u origin fix/header-spaces
```

### 在 GitHub 上发起 PR

进入 Pull requests → New pull request。先看清两个下拉框的方向。

| 页面字段 | 这次应该选择什么 |
| --- | --- |
| base（目标分支） | `main`，希望修改最终进入这里 |
| compare（来源分支） | `fix/header-spaces`，刚才提交修改的地方 |

检查 Files changed（文件改动），然后点 Create pull request。PR 的正文可以参考这个例子。

> **问题**　输入文件的列名是 `" name "` 时，程序找不到 `name` 列。
>
> **修改**　读取表头时清理列名两端的空格，保留数据行原有内容。
>
> **验证**　分别测试了正常列名、两端带空格的列名和含空格的数据行。
>
> Closes #42

这里的 `Closes #42` 用来关联问题。当 PR 合入仓库默认分支时，可以自动关闭对应 Issue。实际使用时，只填写本次确实解决的问题编号。

审查者提出修改意见后，在同一个分支继续修改、提交、推送即可，原 PR 会自动更新。**不需要每修改一次就重新开一个 PR。**

### 合并后回到主分支

等 GitHub 显示 **Merged（已合并）**，再同步本地。

```bash
git switch main
git pull --ff-only
git branch -d fix/header-spaces
```

最后一行用于清理本地分支。若团队选择了 Squash and merge（压缩合并），Git 可能无法按提交历史判断原分支已经合并。遇到删除警告时，先核对 PR 和最终代码，分支保留着也没关系。

## 8. 开源贡献：没有写入权限时怎么做

假设这次的 `csv-tools` 属于另一位开发者。你有权读取项目，但不能直接向原仓库推送。

先搜索 Issues 和 Pull requests，确认问题是否已经有人处理。阅读 CONTRIBUTING，再在原项目页面点击 Fork，创建自己账号下的副本。

### 先分清两个远程地址

| 名称 | 指向 | 常用操作 |
| --- | --- | --- |
| `origin` | 自己的副本 `your-name/csv-tools` | 推送自己的修改 |
| `upstream` | 原作者的仓库 `original-owner/csv-tools` | 获取原项目的最新代码 |

下面从一个还没有同名项目的目录开始，克隆自己的副本，再添加原仓库的地址。

```bash
git clone https://github.com/your-name/csv-tools.git
cd csv-tools
git remote add upstream https://github.com/original-owner/csv-tools.git
git remote -v
```

### 从原项目最新版本开始修改

```bash
git fetch upstream
git switch --no-track -c docs/install-example upstream/main
```

这会以原项目的最新主分支为起点，新建一个本地文档分支。修改 README 后推送到自己的副本。

```bash
git add -- README.md
git commit -m "补充安装和运行示例"
git push -u origin docs/install-example
```

回到原仓库创建 PR，必要时选择 **compare across forks（跨仓库比较）**。这次要核对仓库名和分支名两项。

- 接收修改的一方选 `original-owner/csv-tools` 的 `main`。
- 提供修改的一方选 `your-name/csv-tools` 的 `docs/install-example`。

### 以后怎么同步自己的 Fork

如果自己的主分支只用来跟随原项目，工作区干净时执行：

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

这里的 `fetch` 会把原项目的新提交取回本机，`merge` 再把它们合入本地主分支。最后一步才会更新 GitHub 上自己的 Fork。如果主分支已经分叉，先查看差异，避免覆盖自己的提交。

## 9. 推送失败和合并冲突

### 推送被拒绝，提示 non-fast-forward

典型情况是两个人都从同一个版本出发，同事先推送了代码。Git 为保护远程新增的提交，拒绝直接用你的本地分支更新它。

先检查当前分支，再比较两边。下面以双方都在 `main` 工作、且仓库允许直接推送为例。

```bash
git status -sb
git fetch origin
git log --oneline --graph --left-right main...origin/main
```

三点语法会列出两边各自独有的提交。看提交行的方向标记。

| 结果 | 含义 | 处理方式 |
| --- | --- | --- |
| 只有 `>` | 远程领先 | 工作区干净时执行 `git pull --ff-only` |
| 只有 `<` | 本地领先 | 确认目标分支和写入权限后推送 |
| 两种都有 | 两边都新增过提交 | 根据项目约定合并或变基 |
| 没有输出 | 两边指向同一提交 | 核对是否推错分支，或被仓库规则拦截 |

遇到这种情况，先别用 `git push --force`，以免覆盖其他人的提交。如果项目允许合并提交，确认工作区干净且当前在 `main`，执行 `git merge origin/main`。合并完成后先测试，再 `git push`。如果仓库要求通过 PR 合并，就走第 7 节的分支流程。

### 两个分支修改了同一行

合并暂停后，执行 `git status` 查找冲突文件。打开文件，可能看到这样的内容。

```python
<<<<<<< HEAD
columns = [name.strip() for name in columns]
=======
columns = [name.lower() for name in columns]
>>>>>>> origin/main
```

上半段是当前分支的处理方式，去掉两端空格。下半段来自正在合入的分支，把字母转为小写。如果项目要求两项都保留，就把整个冲突区域改成下面这一行。

```python
columns = [name.strip().lower() for name in columns]
```

删除所有冲突标记，确认 `" Name "` 的结果确实是 `"name"`。解决全部冲突后执行：

```bash
git add -- main.py
git diff --cached
git status
git commit -m "合并列名清理规则，保留去空格和转小写"
git push
```

若想退出这次尚未完成的合并，用 `git merge --abort`。如果实际进行的是 rebase（变基），对应的退出命令是 `git rebase --abort`。先看 `git status` 提示当前处在哪一步。

## 10. 误操作后怎么找回文件

先运行 `git status`、`git diff` 和 `git diff --cached`，分清改动的位置。需要覆盖文件前，先把还想保留的内容另存一份。

| 情况 | 操作 | 结果 |
| --- | --- | --- |
| 多暂存了一个文件 | `git restore --staged -- main.py` | 移出暂存区，保留工作区修改 |
| 想放弃已跟踪文件里尚未暂存的修改 | `git restore -- main.py` | 用暂存区版本覆盖工作区文件，未暂存修改会丢失 |
| 文件在本地误删，还没暂存删除操作 | `git restore -- main.py` | 从暂存区取回文件 |
| 最后一次提交说明写错，尚未推送 | 确认没有额外暂存内容，再用 `git commit --amend -m "正确说明"` | 重新生成最后一次提交，提交编号会改变 |
| 已经推送了一次错误的普通提交 | `git revert 提交编号`，确认结果后 `git push` | 新增一条抵消原改动的提交，保留历史 |

### 只想恢复某一个文件的旧版本

先查历史。加上 `--follow` 可以继续追踪单个文件重命名前的记录。

```bash
git log --oneline --follow -- main.py
```

假设查到目标提交编号是 `a1b2c3d`。把下面的编号换成自己的实际结果。先查看当时的内容，这一步不会修改文件。

```bash
git show a1b2c3d:main.py
```

只需要旧版中的一段代码，复制出来就够了。确实要恢复整个文件时，先保存当前工作，再执行：

```bash
git restore --source=a1b2c3d -- main.py
git diff -- main.py
```

检查结果后，像平时一样暂存、提交和推送。如果文件曾经改名，要用目标版本里实际存在的路径。

### 提交好像消失了

在做过切换、重置或变基的那台电脑上运行 `git reflog`，查看本地分支和 HEAD 的移动记录。找到目标提交后，可以先用 `git show 提交编号` 核对，再用 `git branch rescue 提交编号` 新建一条分支保留它。这个办法依赖本机仍有相应记录，不能保证找回从未提交过的文字。

### 如果误传了密码或令牌

第一件事是到对应平台撤销旧凭据并生成新凭据。再检查泄露范围，按 [GitHub 的敏感数据清理说明](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)处理历史记录。单独删除文件、补写 `.gitignore` 或执行 `revert`，之前的提交里仍可能保留原文。

## 11. 用 Tag 和 Release 发布版本

假设 `csv-tools` 已经完成第一版测试，准备发布 `v1.0.0`。Tag（标签）指向选定的提交，Release（发布版本）可以附带更新说明、安装包和其他下载文件。

先确认当前在正确的发布分支，工作区干净，最新提交已经推送。然后查看要标记的提交。

```bash
git status -sb
git log -1 --oneline
```

确认这就是要发布的版本后，创建带说明的标签，只推送这一个标签。

```bash
git tag -a v1.0.0 -m "首个稳定版本"
git push origin v1.0.0
```

在 GitHub 仓库的 Releases 页面新建发布，选择刚才的标签，写清新增功能、修复内容和升级注意事项。如果希望 Windows 用户解压后直接运行，还要先打包程序，再上传对应附件。只推送一个标签并不会自动生成可执行文件，除非项目已经配置了相应的构建工作流。

## 12. 常见报错速查

| 英文提示 | 中文含义 | 先做什么 |
| --- | --- | --- |
| `not a git repository` | 当前目录不在 Git 仓库内 | 先进入正确的项目目录。若下载的是 ZIP，考虑重新克隆 |
| `Author identity unknown` | 尚未配置提交署名 | 检查 `git config user.name` 和 `git config user.email` |
| `remote origin already exists` | 已有名为 origin 的远程地址 | 先看 `git remote -v`。确认地址有误时再用 `git remote set-url origin 新地址` |
| `Repository not found` | 找不到仓库，或当前账号无访问权限 | 核对仓库所有者、名称和登录账号 |
| `Permission denied (publickey)` | SSH 公钥认证失败 | 检查使用的密钥、公钥绑定的账号和仓库权限 |
| `src refspec main does not match any` | 本地找不到可以推送的 main 引用 | 用 `git branch --show-current` 看分支名，用 `git log -1` 确认是否已有提交 |
| `has no upstream branch` | 当前分支还没关联远程分支 | 确认分支名后执行 `git push -u origin 当前分支名` |
| `nothing to commit, working tree clean` | 当前没有待提交的改动 | 这是状态提示。再看是否还有未推送的提交 |
| `non-fast-forward` | 远程有本地尚未包含的提交 | 先 `git fetch origin`，按第 9 节比较两边 |
| `would be overwritten by merge` | 合并可能覆盖本地修改 | 先提交或用 stash 保存，确认保留后再同步 |
| `protected branch` | 目标分支受保护 | 查看仓库规则，通常需要新建分支并发起 PR |

如果只记三条排查命令，我会选 `git status -sb`、`git remote -v` 和 `git log -5 --oneline`。它们分别回答三个问题：我在哪个分支，代码会发到哪里，最近到底提交了什么。

## 官方参考

- [Git 命令参考手册](https://git-scm.com/docs) · [Pro Git 中文版](https://git-scm.com/book/zh/v2)
- [GitHub 下载文件与源码](https://docs.github.com/en/get-started/start-your-journey/downloading-files-from-github) · [克隆仓库](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) · [管理远程地址](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories)
- [创建 Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) · [同步 Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) · [管理 Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- [git restore](https://git-scm.com/docs/git-restore) · [git revert](https://git-scm.com/docs/git-revert) · [git stash](https://git-scm.com/docs/git-stash) · [git merge](https://git-scm.com/docs/git-merge)
