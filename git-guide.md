# Git 使用指南

> **基于 Git 2.40+** | 深入浅出，理论与实践并重  
> 适合初学者、进阶者和团队协作者

---

## 📝 版本日志

| 版本 | 日期       | 更新内容                                                                          | 作者       |
| :--- | :--------- | :-------------------------------------------------------------------------------- | :--------- |
| v1.0 | 2025-11-23 | 初始发布：包含基础认知、操作、分支、远程协作等核心章节                            | stormhuang |
| v1.1 | 2025-11-23 | 新增高级技巧：Stash, Cherry-pick, Rebase, Submodule, Hooks, Worktree, LFS, Reflog | stormhuang |
| v1.2 | 2025-11-23 | 新增最佳实践、问题排查、实战案例章节                                              | stormhuang |
| v1.3 | 2025-11-23 | 扩展速查表至 50 个命令，FAQ 至 50 个问题                                          | stormhuang |

---

## 📚 目录

- [第一部分：基础认知](#第一部分基础认知)
- [第二部分：基础操作](#第二部分基础操作)
- [第三部分：分支管理](#第三部分分支管理)
- [第四部分：远程协作](#第四部分远程协作)
- [第五部分：高级技巧](#第五部分高级技巧)
- [第六部分：最佳实践](#第六部分最佳实践)
- [第七部分：问题诊断与排查](#第七部分问题诊断与排查)
- [第八部分：实战案例](#第八部分实战案例)
- [速查表](#速查表)
- [常见问题 FAQ](#常见问题-faq)

---

## 第一部分：基础认知

### 1.1 版本控制的演进 🟢

#### 为什么需要版本控制？

想象你在写一篇重要的论文：

- 第一版：初稿完成
- 第二版：导师提出修改意见
- 第三版：修改后发现不如第一版
- 第四版：想回到第二版的某些内容...

如果没有版本控制，你可能会这样命名文件：

```
论文_初稿.docx
论文_修改版.docx
论文_最终版.docx
论文_真正的最终版.docx
论文_这次真的是最终版.docx
```

这就是**手动版本控制**的痛点：混乱、低效、容易出错。

**版本控制系统**解决的核心问题：

1. **历史追溯**：任何时候都能回到过去的任意版本
2. **协作开发**：多人同时修改不同部分，自动合并
3. **变更追踪**：清楚知道谁在什么时候改了什么
4. **分支实验**：可以安全地尝试新想法，失败了也不影响主线

#### 集中式 vs 分布式版本控制

**集中式版本控制（如 SVN）**：

```mermaid
graph TB
    A[中央服务器<br/>唯一的版本库] -->|checkout| B[开发者A<br/>只有工作副本]
    A -->|checkout| C[开发者B<br/>只有工作副本]
    A -->|checkout| D[开发者C<br/>只有工作副本]

    style A fill:#ff6b6b
    style B fill:#4ecdc4
    style C fill:#4ecdc4
    style D fill:#4ecdc4
```

**流程说明**：

1. 中央服务器存储唯一的完整版本库
2. 开发者 A、B、C 只有工作副本，没有完整历史
3. 所有提交必须通过中央服务器
4. 开发者之间无法直接协作

**痛点**：

- 必须联网才能提交
- 中央服务器故障，所有人无法工作
- 历史记录只存在服务器，本地无法查看完整历史

**分布式版本控制（Git）**：

```mermaid
graph TB
    A[远程仓库<br/>完整版本库] <-->|push/pull| B[开发者A<br/>完整版本库]
    A <-->|push/pull| C[开发者B<br/>完整版本库]
    A <-->|push/pull| D[开发者C<br/>完整版本库]
    B <-->|sync| C
    B <-->|sync| D
    C <-->|sync| D

    style A fill:#95e1d3
    style B fill:#95e1d3
    style C fill:#95e1d3
    style D fill:#95e1d3
```

**流程说明**：

1. 远程仓库和每个开发者都拥有完整的版本库
2. 开发者可以与远程仓库双向同步
3. 开发者之间可以直接协作（无需通过中央服务器）
4. 每个节点都是平等的，都有完整历史

**优势**：

- 每个开发者都有完整的版本库
- 离线也能提交、查看历史、创建分支
- 任何一个副本都可以恢复整个项目
- 支持灵活的协作模式

#### Git 的诞生背景与设计理念

**诞生故事**：

- 2005 年，Linux 内核开发团队使用的商业版本控制系统 BitKeeper 收回免费使用权
- Linus Torvalds（Linux 之父）用 **10 天**时间开发了 Git
- 设计目标：速度快、简单设计、支持非线性开发、完全分布式、能高效管理大型项目

**设计哲学**：

1. **快照而非差异**：Git 存储的是文件的完整快照，而非文件差异
2. **几乎所有操作都是本地的**：查看历史、提交代码都不需要网络
3. **数据完整性**：所有数据都通过 SHA-1 哈希校验
4. **只添加数据**：Git 操作几乎只添加数据，很难丢失数据

---

### 1.2 Git 核心概念 🟢

#### 对象模型：Git 的四种对象

Git 的底层是一个**内容寻址文件系统**，所有数据都以对象形式存储：

```mermaid
graph LR
    A[Blob对象<br/>文件内容] -->|included in| B[Tree对象<br/>目录结构]
    B -->|referenced by| C[Commit对象<br/>提交信息]
    C -->|pointed by| D[Tag对象<br/>标签]

    style A fill:#ffd93d
    style B fill:#6bcf7f
    style C fill:#4d96ff
    style D fill:#ff6b9d
```

**流程说明**：

1. **Blob 对象**存储文件的实际内容
2. **Tree 对象**引用 Blob，组织目录结构
3. **Commit 对象**引用 Tree，记录提交信息和历史
4. **Tag 对象**引用 Commit，标记重要版本

**1. Blob 对象（Binary Large Object）**

- 存储文件的**内容**（不包含文件名）
- 相同内容的文件只存储一次（去重）

```bash
# 查看 blob 对象
git cat-file -p <blob-hash>
```

**2. Tree 对象**

- 类似于文件系统的目录
- 记录文件名、权限、指向 blob 或子 tree 的指针

```bash
# 查看 tree 对象
git cat-file -p <tree-hash>
# 输出示例：
# 100644 blob a906cb... README.md
# 040000 tree 99f1a6... src/
```

**3. Commit 对象**

- 指向一个 tree 对象（项目快照）
- 包含作者、提交者、提交信息
- 指向父提交（parent commit）

```bash
# 查看 commit 对象
git cat-file -p <commit-hash>
# 输出示例：
# tree 99f1a6...
# parent 3a0f2b...
# author John Doe <john@example.com> 1234567890 +0800
# committer John Doe <john@example.com> 1234567890 +0800
#
# feat: add user authentication
```

**4. Tag 对象**

- 附注标签（annotated tag）指向 commit
- 包含标签信息、创建者、日期

#### 工作区、暂存区、本地仓库、远程仓库

这是理解 Git 的**关键**！用购物类比：

```mermaid
graph LR
    A[工作区<br/>Working Directory<br/>商品货架] -->|git add| B[暂存区<br/>Staging Area<br/>购物车]
    B -->|git commit| C[本地仓库<br/>Local Repository<br/>已结账订单]
    C -->|git push| D[4. 远程仓库<br/>Remote Repository<br/>云端备份]
    D -->|git pull/fetch| C

    style A fill:#ffe66d
    style B fill:#a8dadc
    style C fill:#00ffcc
    style D fill:#66ffff
```

**流程说明**：

1. **工作区** → `git add` → **暂存区**：选择要提交的修改（像把商品放入购物车）
2. **暂存区** → `git commit` → **本地仓库**：正式提交到本地（像结账）
3. **本地仓库** → `git push` → **远程仓库**：同步到云端（像云端备份）
4. **远程仓库** → `git pull/fetch` → **本地仓库**：从云端获取更新

**工作区（Working Directory）**：

- 你能看到的项目文件夹
- 可以随意修改文件

**暂存区（Staging Area / Index）**：

- 临时存储区，像购物车
- 可以选择性地添加文件
- 提交前的"预览"

**本地仓库（Local Repository）**：

- `.git` 目录中的版本库
- 包含完整的提交历史

**远程仓库（Remote Repository）**：

- 托管在服务器上的版本库
- 如 GitHub、GitLab、Gitee

#### 引用系统：分支、HEAD、标签的本质

**分支（Branch）**：

- 本质是指向 commit 对象的**可变指针**
- 文件位置：`.git/refs/heads/`

```bash
# 查看分支指向的 commit
cat .git/refs/heads/main
# 输出：3a0f2b1c... (commit hash)
```

**HEAD**：

- 指向当前所在分支的指针
- 文件位置：`.git/HEAD`

```bash
# 查看 HEAD 指向
cat .git/HEAD
# 输出：ref: refs/heads/main
```

**标签（Tag）**：

- 指向特定 commit 的**不可变指针**
- 用于标记重要版本（如 v1.0.0）

```mermaid
graph LR
    A[HEAD] -->|points to| B[main分支]
    B -->|points to| C[Commit C3]
    D[develop分支] -->|points to| E[Commit C4]
    C -->|parent| F[Commit C2]
    E -->|parent| F
    F -->|parent| G[Commit C1]
    H[v1.0.0标签] -->|points to| F

    style A fill:#ff6b6b
    style B fill:#4ecdc4
    style D fill:#95e1d3
    style H fill:#ffd93d
```

**流程说明**：

1. **HEAD** 指向当前分支 **main**
2. **main 分支**指向最新提交 C3
3. **develop 分支**指向提交 C4
4. C3 和 C4 都基于共同祖先 C2
5. **v1.0.0 标签**标记了 C2 提交（重要版本）
6. 提交历史：C1 → C2 → (C3 和 C4 分叉)

#### SHA-1 哈希：数据完整性保证

**什么是 SHA-1？**

- 一种加密哈希算法
- 将任意内容转换为 40 位十六进制字符串
- 相同内容产生相同哈希，内容变化哈希必变

**示例**：

```bash
# 计算字符串的 SHA-1
echo "Hello Git" | git hash-object --stdin
# 输出：f09e9c379f5fe8f4ce718641c356df87906d87af

# 任何微小变化都会导致完全不同的哈希
echo "Hello Git!" | git hash-object --stdin
# 输出：完全不同的哈希值
```

**Git 如何使用 SHA-1？**

1. 每个对象（blob、tree、commit）都有唯一的 SHA-1 标识
2. 提交历史形成链条，任何篡改都会被发现
3. 引用对象时只需前几位（通常 7 位）即可

```bash
# 完整哈希
git log --oneline
# 3a0f2b1 feat: add login page

# Git 自动识别缩写
git show 3a0f2b1
```

---

### 1.3 Git 的三棵树 🟢

这是理解 Git 工作流的**核心模型**！

```mermaid
graph TB
    subgraph 1[" "]
        A[工作目录<br/>Working Directory<br/>实际文件]
    end

    subgraph 2[" "]
        B[暂存区<br/>Index/Staging Area<br/>下次提交的快照]
    end

    subgraph 3[" "]
        C[HEAD<br/>版本库<br/>最后一次提交]
    end

    A -->|git add| B
    B -->|git commit| C
    C -->|git checkout| A
    B -->|git restore --staged| A
    C -->|git reset| B

    style A fill:#ffe66d
    style B fill:#a8dadc
    style C fill:#00ffcc
```

**流程说明**：

1. **工作目录** → `git add` → **暂存区**：将修改添加到暂存区
2. **暂存区** → `git commit` → **HEAD**：将暂存区内容提交到版本库
3. **HEAD** → `git checkout` → **工作目录**：从版本库恢复文件到工作目录
4. **暂存区** → `git restore --staged` → **工作目录**：取消暂存
5. **HEAD** → `git reset` → **暂存区**：重置暂存区到指定提交

#### 三棵树的详细说明

**1. Working Directory（工作目录）**

- 你在文件系统中看到的实际文件
- 可以自由编辑、创建、删除文件
- 未被 Git 跟踪的文件称为 "untracked"

**2. Index/Staging Area（暂存区）**

- 存储在 `.git/index` 文件中
- 记录下次提交时将包含的文件快照
- 可以精确控制提交内容

**3. HEAD（版本库）**

- 指向当前分支的最新提交
- 包含完整的提交历史
- 是项目的"官方"版本

#### 文件状态流转图

```mermaid
stateDiagram-v2
    [*] --> Untracked: "1.新建文件"
    Untracked --> Staged: "2.git add"
    Staged --> Unmodified: "3.git commit"
    Unmodified --> Modified: "4.编辑文件"
    Modified --> Staged: "5.git add"
    Staged --> Modified: "6.继续编辑"
    Unmodified --> Untracked: "7.git rm"
    Modified --> Unmodified: "8.git restore"
    Staged --> Modified: "9.git restore --staged"
```

**流程说明**：

1. 新建文件 → **Untracked**（未跟踪）
2. `git add` → **Staged**（已暂存）
3. `git commit` → **Unmodified**（未修改，已提交）
4. 编辑文件 → **Modified**（已修改）
5. `git add` → **Staged**（重新暂存）
6. 继续编辑 → **Modified**（暂存后又修改）
7. `git rm` → **Untracked**（移除跟踪）
8. `git restore` → **Unmodified**（撤销修改）
9. `git restore --staged` → **Modified**（取消暂存）

**状态说明**：

- **Untracked**：新文件，Git 不知道它的存在
- **Unmodified**：已提交，未修改
- **Modified**：已修改，未暂存
- **Staged**：已暂存，等待提交

---

## 第二部分：基础操作

### 2.1 初始配置 🟢

#### 配置级别

Git 有三个配置级别，优先级从高到低：

```bash
# 1. 系统级配置（所有用户）
git config --system user.name "System User"
# 文件位置：/etc/gitconfig (Linux) 或 C:\Program Files\Git\etc\gitconfig (Windows)

# 2. 全局配置（当前用户）
git config --global user.name "Your Name"
# 文件位置：~/.gitconfig 或 ~/.config/git/config

# 3. 仓库级配置（当前仓库）
git config --local user.name "Project User"
# 文件位置：.git/config
```

#### 必备配置

```bash
# 配置用户信息（必须）
git config --global user.name "张三"
git config --global user.email "zhangsan@example.com"

# 配置默认分支名（推荐使用 main 而非 master）
git config --global init.defaultBranch main

# 配置默认编辑器
git config --global core.editor "code --wait"  # VS Code
# git config --global core.editor "vim"        # Vim

# 跨平台换行符处理
# Windows 用户：
git config --global core.autocrlf true
# Mac/Linux 用户：
git config --global core.autocrlf input

# 配置文件名大小写敏感（Mac/Windows 推荐）
git config --global core.ignorecase false

# 启用颜色输出
git config --global color.ui auto
```

#### 实用别名配置

```bash
# 状态简览
git config --global alias.st "status -sb"

# 简洁日志
git config --global alias.lg "log --graph --oneline --decorate --all"

# 详细日志
git config --global alias.lga "log --graph --all --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)'"

# 查看最后一次提交
git config --global alias.last "log -1 HEAD --stat"

# 撤销暂存
git config --global alias.unstage "restore --staged"

# 修改最后一次提交
git config --global alias.amend "commit --amend --no-edit"

# 查看所有别名
git config --global alias.aliases "config --get-regexp ^alias\."
```

#### 查看配置

```bash
# 查看所有配置
git config --list

# 查看特定配置
git config user.name

# 查看配置来源
git config --list --show-origin
```

---

### 2.2 仓库管理 🟢

#### 初始化仓库

**方式一：创建新仓库**

```bash
# 1. 创建项目目录
mkdir my-project
cd my-project

# 2. 初始化 Git 仓库
git init
# 输出：Initialized empty Git repository in /path/to/my-project/.git/

# 3. 创建初始文件
echo "# My Project" > README.md

# 4. 添加并提交
git add README.md
git commit -m "Initial commit"
```

**方式二：克隆现有仓库**

```bash
# 克隆远程仓库
git clone https://github.com/username/repo.git

# 克隆到指定目录
git clone https://github.com/username/repo.git my-folder

# 克隆指定分支
git clone -b develop https://github.com/username/repo.git

# 浅克隆（只克隆最近的提交，节省空间和时间）
git clone --depth 1 https://github.com/username/repo.git
```

#### .git 目录结构解析

```bash
.git/
├── HEAD              # 指向当前分支
├── config            # 仓库配置
├── description       # 仓库描述（仅供 GitWeb 使用）
├── hooks/            # 钩子脚本目录
│   ├── pre-commit.sample
│   └── pre-push.sample
├── info/             # 全局排除文件
│   └── exclude
├── objects/          # 所有对象（blob、tree、commit、tag）
│   ├── pack/         # 打包的对象
│   └── info/
├── refs/             # 引用（分支、标签）
│   ├── heads/        # 本地分支
│   ├── remotes/      # 远程分支
│   └── tags/         # 标签
├── logs/             # 引用日志（reflog）
└── index             # 暂存区
```

**查看关键文件**：

```bash
# 查看 HEAD 指向
cat .git/HEAD
# 输出：ref: refs/heads/main

# 查看分支指向的提交
cat .git/refs/heads/main
# 输出：3a0f2b1c... (commit hash)

# 查看对象类型
git cat-file -t 3a0f2b1c
# 输出：commit

# 查看对象内容
git cat-file -p 3a0f2b1c
```

#### .gitignore 工作原理与最佳实践

**.gitignore 的作用**：

- 告诉 Git 哪些文件不需要跟踪
- 避免提交临时文件、编译产物、敏感信息

**语法规则**：

```bash
# 忽略所有 .log 文件
*.log

# 但不忽略 important.log
!important.log

# 忽略当前目录下的 TODO 文件（不包括子目录）
/TODO

# 忽略 build/ 目录下的所有文件
build/

# 忽略 doc/ 目录下的所有 .txt 文件（包括子目录）
doc/**/*.txt

# 忽略 doc/ 目录下的 .pdf 文件（不包括子目录）
doc/*.pdf
```

**常见项目的 .gitignore 示例**：

```bash
# Node.js 项目
node_modules/
npm-debug.log
.env
dist/
.cache/

# Python 项目
__pycache__/
*.py[cod]
*.so
.Python
venv/
.env

# Java 项目
*.class
*.jar
*.war
target/
.idea/

# 操作系统文件
.DS_Store      # macOS
Thumbs.db      # Windows
*~             # Linux 备份文件

# IDE 配置
.vscode/
.idea/
*.swp
*.swo
```

**全局 .gitignore 配置**：

```bash
# 创建全局忽略文件
touch ~/.gitignore_global

# 配置 Git 使用全局忽略文件
git config --global core.excludesfile ~/.gitignore_global

# 添加常见忽略规则
cat >> ~/.gitignore_global << EOF
.DS_Store
Thumbs.db
*.swp
.idea/
.vscode/
EOF
```

**注意事项**：

- `.gitignore` 只对未跟踪的文件有效
- 如果文件已被跟踪，需要先移除：

  ```bash
  # 从 Git 中移除但保留本地文件
  git rm --cached <file>
  
  # 从 Git 中移除整个目录
  git rm -r --cached <directory>
  ```

---

### 2.3 日常工作流 🟢

#### 添加与提交

**git add 的多种用法**：

```bash
# 1. 添加指定文件
git add file1.txt file2.txt

# 2. 添加所有修改和新文件（推荐）
git add .

# 3. 添加所有修改和删除（不包括新文件）
git add -u

# 4. 添加所有变化（等同于 git add .）
git add -A

# 5. 交互式添加（部分暂存）
git add -p file.txt
# 会逐个显示修改块，询问是否暂存：
# y - 暂存此块
# n - 不暂存此块
# s - 分割成更小的块
# e - 手动编辑此块
# q - 退出
```

**git commit 最佳实践**：

```bash
# 1. 基本提交
git commit -m "feat: add user login feature"

# 2. 多行提交信息
git commit -m "feat: add user login feature" -m "- Add login form validation
- Implement JWT authentication
- Add remember me functionality"

# 3. 跳过暂存直接提交（仅对已跟踪文件有效）
git commit -am "fix: correct typo in README"

# 4. 修改最后一次提交（未推送前）
git commit --amend -m "feat: add user login and registration"

# 5. 修改最后一次提交但不改消息
git commit --amend --no-edit

# 6. 空提交（用于触发 CI/CD）
git commit --allow-empty -m "chore: trigger CI"
```

**提交消息规范（Conventional Commits）**：

```
<type>(<scope>): <subject>

<body>

<footer>
```

类型（type）：

- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档变更
- `style`: 代码格式（不影响代码运行）
- `refactor`: 重构
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建过程或辅助工具变动

示例：

```bash
git commit -m "feat(auth): add OAuth2 login support

- Implement Google OAuth2 integration
- Add Facebook login option
- Update user model to support social accounts

Closes #123"
```

#### 查看状态与差异

**git status 详解**：

```bash
# 详细状态
git status

# 简洁状态（推荐）
git status -s
# 输出示例：
# M  README.md      # 已修改，已暂存
#  M src/index.js   # 已修改，未暂存
# ?? new-file.txt   # 未跟踪

# 显示被忽略的文件
git status --ignored
```

**git diff 详解**：

```bash
# 1. 查看工作区与暂存区的差异（未暂存的修改）
git diff

# 2. 查看暂存区与最后一次提交的差异（已暂存的修改）
git diff --staged
# 或
git diff --cached

# 3. 查看工作区与最后一次提交的差异
git diff HEAD

# 4. 比较两个提交
git diff commit1 commit2

# 5. 比较两个分支
git diff main develop

# 6. 只显示文件名
git diff --name-only

# 7. 显示统计信息
git diff --stat

# 8. 查看指定文件的差异
git diff README.md

# 9. 单词级别的差异（更精确）
git diff --word-diff
```

#### 查看历史

**git log 的强大选项**：

```bash
# 1. 基本日志
git log

# 2. 单行显示（推荐）
git log --oneline

# 3. 图形化显示分支（强烈推荐）
git log --graph --oneline --all

# 4. 显示统计信息
git log --stat

# 5. 显示详细差异
git log -p

# 6. 限制显示数量
git log -n 5

# 7. 按时间过滤
git log --since="2 weeks ago"
git log --after="2024-01-01" --before="2024-12-31"

# 8. 按作者过滤
git log --author="张三"

# 9. 按提交消息过滤
git log --grep="fix"

# 10. 查看某个文件的历史
git log -- README.md

# 11. 自定义格式
git log --pretty=format:"%h - %an, %ar : %s"
# %h - 简短哈希
# %an - 作者名字
# %ar - 相对时间
# %s - 提交消息

# 12. 查看分支合并历史
git log --merges

# 13. 查看非合并提交
git log --no-merges
```

**git show 查看具体提交**：

```bash
# 查看最新提交
git show

# 查看指定提交
git show 3a0f2b1

# 查看指定文件在某次提交的内容
git show 3a0f2b1:src/index.js

# 查看标签
git show v1.0.0
```

**git blame 追踪代码变更**：

```bash
# 查看文件每一行的最后修改者
git blame README.md

# 查看指定行范围
git blame -L 10,20 README.md

# 显示邮箱
git blame -e README.md

# 忽略空白变化
git blame -w README.md
```

#### 撤销与修改

这是 Git 最容易混淆的部分！让我们用图表清晰展示：

```mermaid
graph TB
    A[工作区修改] -->|git restore file| B[撤销工作区修改]
    C[已暂存] -->|git restore --staged file| D[取消暂存]
    E[已提交未推送] -->|git reset --soft HEAD~1| F[撤销提交保留修改]
    E -->|git reset --mixed HEAD~1| G[撤销提交和暂存]
    E -->|git reset --hard HEAD~1| H[完全撤销]
    I[已推送] -->|git revert commit| J[创建反向提交]

    style A fill:#ffe66d
    style C fill:#a8dadc
    style E fill:#ccff99
    style I fill:#00ffcc
```

**流程说明**：

1. **工作区修改** → `git restore file` → 撤销工作区修改
2. **已暂存** → `git restore --staged file` → 取消暂存（保留工作区修改）
3. **已提交未推送** → `git reset --soft HEAD~1` → 撤销提交但保留暂存和工作区
4. **已提交未推送** → `git reset --mixed HEAD~1` → 撤销提交和暂存，保留工作区
5. **已提交未推送** → `git reset --hard HEAD~1` → 完全撤销（危险！）
6. **已推送** → `git revert commit` → 创建反向提交（安全）

**git restore（Git 2.23+ 新命令）**：

```bash
# 1. 撤销工作区的修改（恢复到暂存区状态）
git restore file.txt

# 2. 撤销所有工作区修改
git restore .

# 3. 取消暂存（从暂存区移除，但保留工作区修改）
git restore --staged file.txt

# 4. 同时撤销暂存和工作区修改
git restore --staged --worktree file.txt

# 5. 恢复到指定提交的状态
git restore --source=HEAD~2 file.txt
```

**git reset 三种模式详解**：

```mermaid
graph LR
    subgraph "reset --soft"
        A1[HEAD] -->|move| A2[目标提交]
        A3[暂存区] -->|keep| A3
        A4[工作区] -->|keep| A4
    end

    subgraph "reset --mixed 默认"
        B1[HEAD] -->|move| B2[目标提交]
        B3[暂存区] -->|reset| B4[目标提交状态]
        B5[工作区] -->|keep| B5
    end

    subgraph "reset --hard"
        C1[HEAD] -->|move| C2[目标提交]
        C3[暂存区] -->|reset| C4[目标提交状态]
        C5[工作区] -->|reset| C6[目标提交状态]
    end
```

**流程说明**：

**reset --soft**（最安全）：

1. 移动 HEAD 指针到目标提交
2. 暂存区保持不变
3. 工作区保持不变
4. 用途：撤销提交但保留所有修改，可以重新提交

**reset --mixed**（默认模式）：

1. 移动 HEAD 指针到目标提交
2. 重置暂存区到目标提交状态
3. 工作区保持不变
4. 用途：撤销提交和暂存，但保留工作区修改

**reset --hard**（危险！）：

1. 移动 HEAD 指针到目标提交
2. 重置暂存区到目标提交状态
3. 重置工作区到目标提交状态
4. 用途：完全撤销，回到指定提交状态（会丢失所有未提交的修改）

```bash
# 1. --soft：只移动 HEAD，保留暂存区和工作区
git reset --soft HEAD~1
# 用途：撤销提交但保留所有修改在暂存区，可以重新提交

# 2. --mixed（默认）：移动 HEAD，重置暂存区，保留工作区
git reset HEAD~1
# 或
git reset --mixed HEAD~1
# 用途：撤销提交和暂存，但保留工作区修改

# 3. --hard：移动 HEAD，重置暂存区和工作区（危险！）
git reset --hard HEAD~1
# 用途：完全撤销，回到指定提交状态

# 4. 重置到指定提交
git reset --hard 3a0f2b1

# 5. 重置单个文件（只能用 --mixed）
git reset HEAD file.txt
```

**git revert（安全的撤销）**：

```bash
# 1. 撤销指定提交（创建新的反向提交）
git revert 3a0f2b1

# 2. 撤销多个提交
git revert HEAD~3..HEAD

# 3. 撤销但不自动提交（可以修改后再提交）
git revert -n 3a0f2b1

# 4. 撤销合并提交（需要指定主线）
git revert -m 1 <merge-commit>
```

**对比总结**：

| 命令                | 影响范围               | 是否创建新提交 | 是否改变历史 | 使用场景         |
| ------------------- | ---------------------- | -------------- | ------------ | ---------------- |
| `git restore`       | 工作区/暂存区          | 否             | 否           | 撤销未提交的修改 |
| `git reset --soft`  | HEAD                   | 否             | 是           | 重新组织提交     |
| `git reset --mixed` | HEAD + 暂存区          | 否             | 是           | 撤销提交和暂存   |
| `git reset --hard`  | HEAD + 暂存区 + 工作区 | 否             | 是           | 完全回退（危险） |
| `git revert`        | 创建新提交             | 是             | 否           | 撤销已推送的提交 |

**黄金法则**：

- 未推送的提交：可以使用 `reset`
- 已推送的提交：必须使用 `revert`

#### 实战练习 🎯

**基础练习**：

1. 创建一个新仓库，添加 3 个文件并提交
2. 修改其中 2 个文件，使用 `git add -p` 部分暂存
3. 使用 `git diff` 查看各个阶段的差异

**进阶练习**：

1. 创建 5 个提交，使用 `git reset --soft HEAD~3` 合并最后 3 个提交
2. 故意提交一个错误，使用 `git revert` 撤销
3. 使用 `git log --graph --oneline` 查看历史

**挑战练习**：

1. 模拟误删文件场景，使用 `git reflog` 和 `git reset` 恢复
2. 创建复杂的提交历史，使用 `git log` 的各种选项过滤查看
3. 使用 `git blame` 和 `git log -S` 追踪某个函数的修改历史

---

## 第三部分：分支管理

### 3.1 分支的本质 🟢

#### 分支是什么？

**传统版本控制系统**：分支是复制整个代码库，非常耗时耗空间

**Git 的分支**：只是一个指向 commit 对象的**可变指针**，创建分支几乎瞬间完成！

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch develop
    commit id: "C3"
    checkout main
    commit id: "C4"
    checkout develop
    commit id: "C5"
```

**流程说明**：

1. 在 `main` 分支提交 C1, C2
2. 从 C2 创建 `develop` 分支
3. 在 `develop` 分支提交 C3
4. 切换回 `main` 分支提交 C4
5. 切换回 `develop` 分支提交 C5
6. 两个分支并行开发，互不影响

**分支的本质**：

```bash
# 查看分支文件
cat .git/refs/heads/main
# 输出：3a0f2b1c... (40 位 SHA-1 哈希)

# 这就是分支！只是一个包含 commit hash 的文本文件
```

#### HEAD 指针的作用

**HEAD** 是一个特殊的指针，指向当前所在的分支：

```mermaid
graph LR
    A[HEAD] -->|points to| B[main]
    B -->|points to| C[Commit C3]
    D[develop] -->|points to| E[Commit C4]
    C -->|parent| F[Commit C2]
    E -->|parent| F
    F -->|parent| G[Commit C1]

    style A fill:#ff6b6b
    style B fill:#4ecdc4
    style D fill:#95e1d3
```

**流程说明**：

1. **HEAD** 指向当前分支 `main`
2. `main` 分支指向最新提交 C3
3. `develop` 分支指向提交 C4
4. C3 和 C4 都基于共同祖先 C2
5. C2 基于 C1（初始提交）
6. HEAD → main → C3 → C2 → C1 形成提交链

```bash
# 查看 HEAD 指向
cat .git/HEAD
# 输出：ref: refs/heads/main

# 切换分支后
git checkout develop
cat .git/HEAD
# 输出：ref: refs/heads/develop
```

**Detached HEAD 状态**：

- HEAD 直接指向某个 commit，而不是分支
- 在这种状态下的提交不属于任何分支，容易丢失

```bash
# 进入 detached HEAD 状态
git checkout 3a0f2b1

# 查看 HEAD
cat .git/HEAD
# 输出：3a0f2b1c... (直接是 commit hash)

# 恢复：创建新分支保存工作
git checkout -b new-branch
```

#### 为什么 Git 的分支如此轻量？

**原因**：

1. 分支只是 41 字节的文件（40 字符 SHA-1 + 换行符）
2. 创建分支只是写入一个文件
3. 切换分支只是移动 HEAD 指针

**对比**：

- SVN 创建分支：复制整个代码库，可能需要几分钟
- Git 创建分支：写入 41 字节，不到 1 毫秒

---

### 3.2 分支操作 🟢

#### 创建与切换分支

**传统命令（Git 2.23 之前）**：

```bash
# 创建分支
git branch feature-login

# 切换分支
git checkout feature-login

# 创建并切换（常用）
git checkout -b feature-login

# 基于指定提交创建分支
git checkout -b hotfix 3a0f2b1
```

**新命令（Git 2.23+，推荐）**：

```bash
# 切换分支
git switch feature-login

# 创建并切换
git switch -c feature-login

# 切换到上一个分支
git switch -

# 基于指定提交创建分支
git switch -c hotfix 3a0f2b1
```

**为什么引入 switch 和 restore？**

`git checkout` 功能太多，容易混淆：

- 切换分支：`git checkout branch`
- 恢复文件：`git checkout -- file`
- 创建分支：`git checkout -b branch`

新命令职责更清晰：

- `git switch`：专门用于切换分支
- `git restore`：专门用于恢复文件

#### 查看与删除分支

```bash
# 查看本地分支
git branch

# 查看所有分支（包括远程）
git branch -a

# 查看远程分支
git branch -r

# 查看分支详细信息（包括最后一次提交）
git branch -v

# 查看已合并到当前分支的分支
git branch --merged

# 查看未合并到当前分支的分支
git branch --no-merged

# 删除分支（安全删除，未合并会警告）
git branch -d feature-login

# 强制删除分支
git branch -D feature-login

# 删除远程分支
git push origin --delete feature-login
```

#### 远程分支的跟踪关系

```bash
# 查看跟踪关系
git branch -vv

# 输出示例：
# * main    3a0f2b1 [origin/main] feat: add login
#   develop 4b1c3d2 [origin/develop: ahead 2] fix: bug

# 设置跟踪关系
git branch --set-upstream-to=origin/main main

# 或在推送时设置
git push -u origin feature-login

# 拉取远程分支并创建本地跟踪分支
git checkout --track origin/feature-login
# 或简写
git checkout feature-login  # Git 会自动创建跟踪分支
```

---

### 3.3 合并策略 🟡

#### Fast-forward 合并

当目标分支是当前分支的直接后继时，Git 会进行"快进"合并：

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    commit id: "C3"
    commit id: "C4"
    checkout main
    merge feature id: "Fast-forward" tag: "main指针直接移动"
```

**流程说明**：

1. 在 `main` 分支有提交 C1, C2
2. 从 C2 创建 `feature` 分支
3. 在 `feature` 分支提交 C3, C4
4. 切换回 `main` 分支（仍在 C2）
5. 合并 `feature` 分支 → Fast-forward：`main` 指针直接移动到 C4
6. 结果：`main` 和 `feature` 指向同一个提交 C4

```bash
# 1. 当前在 main 分支
git checkout main

# 2. 合并 feature 分支
git merge feature
# 输出：Updating 3a0f2b1..4b1c3d2
#      Fast-forward

# 3. 禁止 fast-forward（创建合并提交）
git merge --no-ff feature
```

**何时使用 --no-ff？**

- 想保留分支历史
- 团队规范要求明确的合并记录

#### 三方合并（3-way merge）

当两个分支都有新提交时，Git 会进行三方合并：

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    commit id: "C3"
    checkout main
    commit id: "C4"
    checkout feature
    commit id: "C5"
    checkout main
    merge feature id: "M1" tag: "合并提交"
```

**流程说明**：

1. 在 `main` 分支有提交 C1, C2
2. 从 C2 创建 `feature` 分支并提交 C3
3. 切换回 `main` 分支并提交 C4（分叉点）
4. 切换回 `feature` 分支并提交 C5
5. 合并 `feature` 到 `main` → 创建合并提交 M1
6. M1 有两个父提交：C4（main）和 C5（feature）

```bash
# 1. 切换到 main 分支
git checkout main

# 2. 合并 feature 分支
git merge feature
# Git 会自动创建一个合并提交

# 3. 如果有冲突，需要手动解决后提交
git add .
git commit -m "Merge feature into main"
```

**三方合并的"三方"**：

1. 共同祖先（C2）
2. 当前分支最新提交（C4）
3. 目标分支最新提交（C5）

#### Squash 合并

将多个提交压缩成一个提交：

```bash
# 1. 切换到 main 分支
git checkout main

# 2. Squash 合并（不会自动提交）
git merge --squash feature

# 3. 手动提交
git commit -m "feat: add complete login feature"
```

**优点**：

- 保持主分支历史简洁
- 隐藏开发过程中的琐碎提交

**缺点**：

- 丢失详细的提交历史
- 不适合需要追溯的场景

#### Rebase vs Merge

这是 Git 中最重要的概念之一！

**Merge 的特点**：

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    commit id: "C3"
    checkout main
    commit id: "C4"
    checkout feature
    commit id: "C5"
    checkout main
    merge feature id: "M" tag: "保留分支历史"
```

**流程说明**：

1. 从 C2 创建 `feature` 分支并提交 C3
2. `main` 分支提交 C4（产生分叉）
3. `feature` 分支继续提交 C5
4. 合并 feature 到 main → 创建合并提交 M
5. 保留了完整的分支历史和合并点

```bash
git checkout main
git merge feature
```

**优点**：

- 保留完整的历史记录
- 安全，不会改变已有提交

**缺点**：

- 历史记录可能很复杂
- 大量合并提交

**Rebase 的特点**：

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    commit id: "C3"
    checkout main
    commit id: "C4"
    checkout feature
    commit id: "C5"
```

**Rebase 前的状态** ☝️

执行 `git rebase main` 后：

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    commit id: "C4"
    branch feature
    commit id: "C3'" tag: "重放"
    commit id: "C5'" tag: "线性历史"
```

**Rebase 后的状态** ☝️

**流程说明**：

**Rebase 前**：

1. 从 C2 创建 `feature` 分支并提交 C3
2. `main` 分支提交 C4（产生分叉）
3. `feature` 分支继续提交 C5

**Rebase 后**：

1. feature 分支的 C3 和 C5 被"取下来"
2. 将它们重新应用到 main 的最新提交 C4 之后
3. 生成新的提交 C3' 和 C5'（SHA-1 已改变）
4. **feature 分支**现在基于 C4，包含 C3' 和 C5'
5. 结果：线性历史 main(C1 → C2 → C4) + feature(C3' → C5')

```bash
git checkout feature
git rebase main
```

**优点**：

- 线性的提交历史
- 更清晰易读

**缺点**：

- 改变了提交历史（危险！）
- 可能需要解决多次冲突

**Rebase 的黄金法则**：

> **永远不要 rebase 已经推送到公共分支的提交！**

**为什么？**

- Rebase 会改变提交的 SHA-1 哈希
- 其他人基于旧提交的工作会出问题
- 可能导致重复的提交

**使用场景**：

| 场景                               | 推荐方式        | 原因         |
| ---------------------------------- | --------------- | ------------ |
| 功能分支合并到主分支               | Merge           | 保留完整历史 |
| 更新功能分支（拉取主分支最新代码） | Rebase          | 保持线性历史 |
| 公共分支                           | 永远不要 Rebase | 避免历史混乱 |
| 本地未推送的提交                   | 可以 Rebase     | 整理提交历史 |

**实战示例**：

```bash
# 场景：在 feature 分支开发时，main 分支有了新提交

# 方式一：Merge（保留历史）
git checkout feature
git merge main
# 会创建一个合并提交

# 方式二：Rebase（线性历史）
git checkout feature
git rebase main
# 将 feature 的提交"移动"到 main 最新提交之后

# 如果有冲突，解决后继续
git add .
git rebase --continue

# 放弃 rebase
git rebase --abort
```

---

### 3.4 冲突解决 🟡

#### 冲突产生的原因

当两个分支修改了同一文件的同一部分时，Git 无法自动合并，就会产生冲突。

```mermaid
graph TB
    A[共同祖先<br/>C1: line = 'hello'] -->|modify| B[main分支<br/>C2: line = 'hello world']
    A -->|modify| C[feature分支<br/>C3: line = 'hello git']
    B -->|merge| D[合并时冲突<br/>Git不知道保留哪个]
    C -->|merge| D

    style D fill:#ff6b6b
```

**流程说明**：

1. **共同祖先** C1：文件内容为 `line = 'hello'`
2. **main 分支** C2：修改为 `line = 'hello world'`
3. **feature 分支** C3：修改为 `line = 'hello git'`
4. 合并时产生冲突：Git 不知道应该保留哪个版本
5. 需要手动解决冲突

#### 冲突标记解读

```bash
# 尝试合并
git merge feature
# 输出：Auto-merging file.txt
#      CONFLICT (content): Merge conflict in file.txt
#      Automatic merge failed; fix conflicts and then commit the result.

# 查看冲突文件
cat file.txt
```

冲突标记格式：

```
<<<<<<< HEAD (当前分支)
hello world
=======
hello git
>>>>>>> feature (要合并的分支)
```

**标记说明**：

- `<<<<<<< HEAD`：当前分支的内容开始
- `=======`：分隔符
- `>>>>>>> feature`：要合并的分支内容结束

#### 解决策略

**方式一：手动编辑**

```bash
# 1. 打开冲突文件，手动编辑
# 删除冲突标记，保留想要的内容
# 例如：hello world and git

# 2. 标记为已解决
git add file.txt

# 3. 完成合并
git commit -m "Merge feature: resolve conflicts"
```

**方式二：选择一方**

```bash
# 保留当前分支的版本
git checkout --ours file.txt

# 保留要合并分支的版本
git checkout --theirs file.txt

# 标记为已解决
git add file.txt
git commit
```

**方式三：使用合并工具**

```bash
# 配置合并工具（以 VS Code 为例）
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# 启动合并工具
git mergetool

# 合并完成后提交
git commit
```

#### 冲突预防技巧

1. **频繁同步主分支**

   ```bash
   # 定期将主分支合并到功能分支
   git checkout feature
   git merge main
   ```

2. **小步提交**

   - 每个提交只做一件事
   - 减少冲突范围

3. **代码审查**

   - 及时发现潜在冲突
   - 协调修改计划

4. **模块化开发**
   - 不同功能在不同文件
   - 减少同时修改同一文件的概率

#### git rerere（重用已记录的解决方案）

`rerere`（reuse recorded resolution）可以记住你如何解决冲突，下次遇到相同冲突时自动应用。

```bash
# 启用 rerere
git config --global rerere.enabled true

# 第一次解决冲突
git merge feature
# 手动解决冲突
git add .
git commit

# 下次遇到相同冲突时，Git 会自动应用之前的解决方案
git merge another-feature
# 输出：Resolved 'file.txt' using previous resolution.
```

---

### 3.5 标签管理 🟢

#### 轻量标签 vs 附注标签

**轻量标签（Lightweight Tag）**：

- 只是一个指向 commit 的指针
- 类似于不会移动的分支

```bash
# 创建轻量标签
git tag v1.0.0

# 为指定提交创建标签
git tag v0.9.0 3a0f2b1
```

**附注标签（Annotated Tag）**：

- 是一个完整的 Git 对象
- 包含标签信息、创建者、日期、消息
- **推荐使用**

```bash
# 创建附注标签
git tag -a v1.0.0 -m "Release version 1.0.0"

# 查看标签信息
git show v1.0.0
```

#### 语义化版本命名规范

遵循 [Semantic Versioning](https://semver.org/)：

```
主版本号.次版本号.修订号 (MAJOR.MINOR.PATCH)

例如：v1.2.3
```

**规则**：

- **MAJOR**：不兼容的 API 修改
- **MINOR**：向下兼容的功能新增
- **PATCH**：向下兼容的问题修正

**示例**：

```bash
git tag -a v1.0.0 -m "Initial release"
git tag -a v1.1.0 -m "Add user authentication"
git tag -a v1.1.1 -m "Fix login bug"
git tag -a v2.0.0 -m "Breaking change: new API"
```

#### 推送与删除标签

```bash
# 推送单个标签
git push origin v1.0.0

# 推送所有标签
git push origin --tags

# 删除本地标签
git tag -d v1.0.0

# 删除远程标签
git push origin --delete v1.0.0
# 或
git push origin :refs/tags/v1.0.0

# 查看所有标签
git tag

# 查看符合模式的标签
git tag -l "v1.*"

# 检出标签（会进入 detached HEAD 状态）
git checkout v1.0.0

# 基于标签创建分支
git checkout -b hotfix-1.0 v1.0.0
```

#### 实战练习 🎯

**基础练习**：

1. 创建两个分支，分别修改同一文件的不同部分，练习 fast-forward 合并
2. 创建两个分支，修改同一文件的同一行，练习解决冲突
3. 为项目创建第一个版本标签

**进阶练习**：

1. 使用 rebase 整理功能分支的提交历史
2. 模拟 Git Flow 工作流：创建 develop、feature、release 分支
3. 使用 `git rerere` 练习冲突解决复用

**挑战练习**：

1. 在有冲突的情况下，对比 merge 和 rebase 的区别
2. 模拟多人协作场景，练习远程分支的跟踪和同步
3. 使用 `git log --graph` 可视化复杂的分支历史

---

## 第四部分：远程协作

### 4.1 远程仓库管理 🟢

#### git remote 命令体系

```bash
# 查看远程仓库
git remote
# 输出：origin

# 查看远程仓库详细信息
git remote -v
# 输出：
# origin  https://github.com/user/repo.git (fetch)
# origin  https://github.com/user/repo.git (push)

# 添加远程仓库
git remote add origin https://github.com/user/repo.git

# 添加多个远程仓库
git remote add upstream https://github.com/original/repo.git

# 重命名远程仓库
git remote rename origin github

# 修改远程仓库 URL
git remote set-url origin https://github.com/user/new-repo.git

# 删除远程仓库
git remote remove origin

# 查看远程仓库详细信息
git remote show origin
```

#### HTTPS vs SSH 认证方式

**HTTPS 认证**：

```bash
# 克隆仓库
git clone https://github.com/user/repo.git

# 配置凭证存储（避免每次输入密码）
# Windows
git config --global credential.helper wincred

# macOS
git config --global credential.helper osxkeychain

# Linux
git config --global credential.helper store
# 或使用缓存（15分钟）
git config --global credential.helper cache
# 自定义缓存时间（1小时）
git config --global credential.helper 'cache --timeout=3600'
```

**SSH 认证（推荐）**：

```bash
# 1. 生成 SSH 密钥
ssh-keygen -t ed25519 -C "your_email@example.com"
# 或使用 RSA（兼容性更好）
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# 2. 启动 SSH 代理
eval "$(ssh-agent -s)"

# 3. 添加私钥到 SSH 代理
ssh-add ~/.ssh/id_ed25519

# 4. 复制公钥
# macOS
pbcopy < ~/.ssh/id_ed25519.pub
# Linux
cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard
# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub | clip

# 5. 将公钥添加到 GitHub/GitLab
# GitHub: Settings -> SSH and GPG keys -> New SSH key

# 6. 测试连接
ssh -T git@github.com

# 7. 克隆仓库
git clone git@github.com:user/repo.git

# 8. 将现有仓库从 HTTPS 切换到 SSH
git remote set-url origin git@github.com:user/repo.git
```

**对比**：

| 特性     | HTTPS        | SSH        |
| -------- | ------------ | ---------- |
| 配置难度 | 简单         | 稍复杂     |
| 安全性   | 需要 Token   | 更安全     |
| 防火墙   | 通常不被阻止 | 可能被阻止 |
| 速度     | 稍慢         | 更快       |
| 推荐场景 | 临时使用     | 日常开发   |

#### Commit 签名机制

**GPG 签名**：

```bash
# 1. 生成 GPG 密钥
gpg --full-generate-key

# 2. 查看 GPG 密钥
gpg --list-secret-keys --keyid-format=long

# 3. 导出公钥
gpg --armor --export <KEY_ID>

# 4. 将公钥添加到 GitHub
# GitHub: Settings -> SSH and GPG keys -> New GPG key

# 5. 配置 Git 使用 GPG
git config --global user.signingkey <KEY_ID>

# 6. 签名提交
git commit -S -m "Signed commit"

# 7. 自动签名所有提交
git config --global commit.gpgsign true

# 8. 验证签名
git log --show-signature
```

**SSH 签名（Git 2.34+，更简单）**：

```bash
# 1. 配置 Git 使用 SSH 签名
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub

# 2. 签名提交
git commit -S -m "SSH signed commit"

# 3. 自动签名
git config --global commit.gpgsign true
```

#### 多远程仓库配置

```bash
# 场景：Fork 了一个开源项目

# 1. 克隆自己的 Fork
git clone git@github.com:yourname/repo.git

# 2. 添加上游仓库
git remote add upstream git@github.com:original/repo.git

# 3. 查看远程仓库
git remote -v
# origin    git@github.com:yourname/repo.git (fetch)
# origin    git@github.com:yourname/repo.git (push)
# upstream  git@github.com:original/repo.git (fetch)
# upstream  git@github.com:original/repo.git (push)

# 4. 同步上游仓库
git fetch upstream
git checkout main
git merge upstream/main

# 5. 推送到自己的 Fork
git push origin main
```

---

### 4.2 推送与拉取 🟢

#### git push 的工作原理

```mermaid
sequenceDiagram
    participant L as 本地仓库
    participant R as 远程仓库

    Note over L: 1. 本地提交
    L->>L: 1. git commit

    Note over L,R: 2. 推送到远程
    L->>R: 2. git push origin main

    Note over R: 3. 远程仓库更新
    R->>R: 3. 更新 refs/heads/main

    Note over L,R: 4. 更新本地远程跟踪分支
    R-->>L: 4. 更新 origin/main
```

**流程说明**：

1. 在本地仓库执行 `git commit` 提交更改
2. 执行 `git push origin main` 将本地提交推送到远程
3. 远程仓库更新 `refs/heads/main` 引用
4. 本地的远程跟踪分支 `origin/main` 同步更新

```bash
# 1. 基本推送
git push origin main

# 2. 推送并设置跟踪关系
git push -u origin main
# 之后可以直接使用
git push

# 3. 推送所有分支
git push origin --all

# 4. 推送标签
git push origin --tags

# 5. 删除远程分支
git push origin --delete feature-branch

# 6. 强制推送（危险！）
git push --force origin main

# 7. 安全的强制推送
git push --force-with-lease origin main
```

**--force-with-lease 详解**：

```bash
# 场景：你 rebase 了本地分支，需要强制推送

# ❌ 危险：可能覆盖别人的提交
git push --force

# ✅ 安全：只有在远程分支没有新提交时才推送
git push --force-with-lease

# 如果远程有新提交，会拒绝推送：
# error: failed to push some refs to 'origin'
# hint: Updates were rejected because the remote contains work that you do not have locally.
```

#### git fetch vs git pull

**git fetch 流程**：

```mermaid
graph LR
    A1[远程仓库] -->|下载| B1[本地远程跟踪分支<br/>origin/main]
    B1 -->|不合并| C1[本地分支<br/>main]

    style A1 fill:#66ffff
    style B1 fill:#a8dadc
    style C1 fill:#ff66ff
```

**git pull 流程**：

```mermaid
graph LR
    A2[远程仓库] -->|下载| B2[本地远程跟踪分支<br/>origin/main]
    B2 -->|自动合并| C2[本地分支<br/>main]

    style A2 fill:#66ffff
    style B2 fill:#a8dadc
    style C2 fill:#ff66ff
```

**流程说明**：

**git fetch**：

1. 从远程仓库下载更新到本地远程跟踪分支（`origin/main`）
2. **不会**自动合并到本地分支（`main`）- 用虚线表示
3. 可以先查看更新内容，再决定是否合并
4. 更安全，可控性强

**git pull**：

1. 从远程仓库下载更新到本地远程跟踪分支（`origin/main`）
2. **自动合并**到当前本地分支（`main`）- 用实线表示
3. 相当于 `git fetch` + `git merge`
4. 更快捷，但可能产生意外冲突

**git fetch**：

```bash
# 1. 获取所有远程分支的更新
git fetch origin

# 2. 获取指定分支
git fetch origin main

# 3. 获取所有远程仓库的更新
git fetch --all

# 4. 查看远程分支
git branch -r

# 5. 查看远程分支与本地分支的差异
git log main..origin/main

# 6. 手动合并
git merge origin/main
```

**git pull**：

```bash
# git pull = git fetch + git merge

# 1. 基本拉取
git pull origin main

# 2. 拉取并 rebase
git pull --rebase origin main

# 3. 设置默认 rebase
git config --global pull.rebase true

# 4. 拉取所有分支
git pull --all
```

**git pull --rebase 的使用场景**：

```bash
# 场景：你在本地提交了，但远程也有新提交

# 方式一：merge（会产生合并提交）
git pull origin main
# 历史：C1 - C2 - C3(远程) - C4(本地) - M(合并提交)

# 方式二：rebase（线性历史）
git pull --rebase origin main
# 历史：C1 - C2 - C3(远程) - C4'(本地)

# 推荐：设置为默认行为
git config --global pull.rebase true
```

**对比总结**：

| 命令                | 下载更新 | 合并更新    | 使用场景             |
| ------------------- | -------- | ----------- | -------------------- |
| `git fetch`         | ✅       | ❌          | 查看远程更新但不合并 |
| `git pull`          | ✅       | ✅ (merge)  | 快速同步远程更新     |
| `git pull --rebase` | ✅       | ✅ (rebase) | 保持线性历史         |

---

### 4.3 团队协作模型 🟡

#### Git Flow

最经典的分支管理模型，适合有明确发布周期的项目。

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "v1.0.0" tag: "release"
    branch develop
    commit id: "init develop"
    branch "feature/login"
    commit id: "add login"
    commit id: "add auth"
    checkout develop
    merge feature/login
    branch "release/v1.1"
    commit id: "prepare release"
    checkout main
    merge release/v1.1 tag: "v1.1.0"
    checkout develop
    merge release/v1.1
    checkout main
    branch "hotfix/security"
    commit id: "fix security bug"
    checkout main
    merge hotfix/security tag: "v1.1.1"
    checkout develop
    merge hotfix/security
```

**流程说明**：

1. **main** 分支发布 v1.0.0
2. 创建 **develop** 分支用于日常开发
3. 从 develop 创建 **feature/login** 分支开发登录功能
4. 完成后合并 feature/login 回 develop
5. 从 develop 创建 **release/v1.1** 分支准备发布
6. release 分支测试通过后合并到 **main**（打标签 v1.1.0）和 **develop**
7. 从 main 创建 **hotfix/security** 分支修复紧急 bug
8. hotfix 完成后合并回 **main**（打标签 v1.1.1）和 **develop**

**分支类型**：

1. **main**：生产环境代码，只能从 release 或 hotfix 合并
2. **develop**：开发主分支，集成所有功能
3. **feature**：功能分支，从 develop 创建，完成后合并回 develop
4. **release**：发布分支，从 develop 创建，测试通过后合并到 main 和 develop
5. **hotfix**：紧急修复分支，从 main 创建，修复后合并到 main 和 develop

**完整流程**：

```bash
# 1. 初始化
git checkout -b develop main

# 2. 开发新功能
git checkout -b feature/user-profile develop
# ... 开发 ...
git checkout develop
git merge --no-ff feature/user-profile
git branch -d feature/user-profile

# 3. 准备发布
git checkout -b release/v1.1.0 develop
# ... 修复 bug、更新版本号 ...
git checkout main
git merge --no-ff release/v1.1.0
git tag -a v1.1.0 -m "Release version 1.1.0"
git checkout develop
git merge --no-ff release/v1.1.0
git branch -d release/v1.1.0

# 4. 紧急修复
git checkout -b hotfix/security-patch main
# ... 修复 ...
git checkout main
git merge --no-ff hotfix/security-patch
git tag -a v1.1.1 -m "Hotfix: security patch"
git checkout develop
git merge --no-ff hotfix/security-patch
git branch -d hotfix/security-patch
```

**优点**：

- 清晰的分支职责
- 适合多版本并行开发
- 支持紧急修复

**缺点**：

- 分支较多，复杂度高
- 不适合持续部署

#### GitHub Flow

简化的工作流，适合持续部署的项目。

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    branch "feature/login"
    commit id: "add login form"
    commit id: "add validation"
    checkout main
    commit id: "C2"
    checkout feature/login
    commit id: "fix bug"
    checkout main
    merge feature/login id: "PR merged" tag: "deploy"
    commit id: "C3"
```

**流程说明**：

1. 在 **main** 分支有提交 C1
2. 创建 **feature/login** 分支开发登录功能
3. 在 feature 分支提交"add login form"和"add validation"
4. main 分支继续开发（C2）
5. feature 分支修复 bug
6. 通过 **Pull Request** 合并 feature 到 main
7. 合并后立即部署，main 继续开发（C3）

**核心原则**：

1. main 分支永远可部署
2. 从 main 创建描述性分支
3. 定期推送到远程
4. 通过 Pull Request 合并
5. 合并后立即部署

**完整流程**：

```bash
# 1. 创建功能分支
git checkout -b feature/add-payment main

# 2. 开发并定期推送
git add .
git commit -m "feat: add payment form"
git push -u origin feature/add-payment

# 3. 创建 Pull Request
# 在 GitHub 网页上操作

# 4. 代码审查和讨论
# 根据反馈修改代码
git add .
git commit -m "fix: address review comments"
git push

# 5. 合并到 main
# 在 GitHub 上点击 "Merge pull request"

# 6. 删除分支
git checkout main
git pull
git branch -d feature/add-payment
git push origin --delete feature/add-payment

# 7. 部署
# 自动触发 CI/CD
```

**优点**：

- 简单易懂
- 适合持续部署
- 强调代码审查

**缺点**：

- 不适合多版本维护
- 需要完善的 CI/CD

#### GitLab Flow

结合 Git Flow 和 GitHub Flow 的优点。

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    commit id: "F1"
    commit id: "F2"
    checkout main
    merge feature
    commit id: "C3"
    branch pre-production
    checkout pre-production
    cherry-pick id: "C3"
    checkout main
    commit id: "C4"
    branch production
    checkout production
    cherry-pick id: "C3"
```

**流程说明**：

1. 在 **main** 分支提交 C1, C2
2. 创建 **feature** 分支开发功能（F1, F2）
3. 合并 feature 到 main
4. 在 main 继续开发（C3）
5. 创建 **pre-production** 分支并 cherry-pick C3（预发布环境测试）
6. main 继续开发（C4）
7. 创建 **production** 分支并 cherry-pick C3（生产环境部署）
8. 体现了**上游优先**原则：main → pre-production → production

**环境分支策略**：

- **main**：开发环境
- **pre-production**：预发布环境
- **production**：生产环境

**上游优先原则**：

- 修复总是从上游分支开始
- 逐级向下游合并

```bash
# 1. 在 main 修复 bug
git checkout main
git checkout -b bugfix/login-error
# ... 修复 ...
git checkout main
git merge bugfix/login-error

# 2. 合并到 pre-production
git checkout pre-production
git merge main

# 3. 测试通过后合并到 production
git checkout production
git merge pre-production
```

#### Forking Workflow（开源贡献模式）

适合开源项目的协作模式。

```mermaid
graph TB
    A[上游仓库<br/>original/repo] -->|Fork| B[你的 Fork<br/>yourname/repo]
    B -->|Clone| C[本地仓库]
    C -->|Push| B
    B -->|Pull Request| A
    A -->|Fetch| C

    style A fill:#ff6b6b
    style B fill:#4ecdc4
    style C fill:#95e1d3
```

**流程说明**：

1. **Fork**：在 GitHub 上 Fork 上游仓库到你的账号
2. **Clone**：克隆你的 Fork 到本地
3. **Push**：将本地修改推送到你的 Fork
4. **Pull Request**：从你的 Fork 向上游仓库发起 PR
5. **Fetch**：从上游仓库同步最新更新到本地
6. 适合开源项目贡献，保持上游仓库干净

**完整流程**：

```bash
# 1. Fork 项目
# 在 GitHub 上点击 "Fork"

# 2. 克隆你的 Fork
git clone git@github.com:yourname/repo.git
cd repo

# 3. 添加上游仓库
git remote add upstream git@github.com:original/repo.git

# 4. 创建功能分支
git checkout -b feature/new-feature

# 5. 开发并提交
git add .
git commit -m "feat: add new feature"

# 6. 推送到你的 Fork
git push origin feature/new-feature

# 7. 创建 Pull Request
# 在 GitHub 上操作

# 8. 同步上游仓库
git fetch upstream
git checkout main
git merge upstream/main
git push origin main

# 9. 更新功能分支
git checkout feature/new-feature
git rebase main
git push --force-with-lease origin feature/new-feature
```

**最佳实践**：

- 保持 Fork 与上游同步
- 每个 PR 只做一件事
- 遵循项目的贡献指南
- 及时响应审查意见

#### 实战练习 🎯

**基础练习**：

1. 模拟 GitHub Flow：创建分支、推送、模拟 PR 合并
2. 配置 SSH 密钥并切换到 SSH 认证
3. 练习 `git fetch` 和 `git pull` 的区别

**进阶练习**：

1. 实践 Git Flow：创建 develop、feature、release、hotfix 分支
2. 配置多个远程仓库，练习同步上游
3. 使用 `--force-with-lease` 安全地强制推送

**挑战练习**：

1. 为开源项目贡献代码（完整的 Forking Workflow）
2. 配置 GPG 或 SSH 签名
3. 设计适合自己团队的工作流

---

## 第五部分：高级技巧

### 5.1 Stash（储藏）🟡

#### 什么是 Stash？

想象你正在开发一个功能，突然需要切换分支修复紧急 bug，但当前的修改还不想提交。这时就需要 `git stash`！

```mermaid
graph LR
    A[工作区<br/>未完成的修改] -->|git stash| B[储藏栈<br/>临时保存]
    B -->|git stash pop| C[工作区<br/>恢复修改]

    style A fill:#ffe66d
    style B fill:#a8dadc
    style C fill:#ffe66d
```

**流程说明**：

1. **工作区**有未完成的修改（不想提交）
2. 执行 `git stash` 将修改临时保存到**储藏栈**
3. 工作区恢复干净，可以切换分支处理其他任务
4. 执行 `git stash pop` 恢复修改到**工作区**
5. 储藏栈是一个栈结构（LIFO：后进先出）

#### 基本用法

```bash
# 1. 储藏当前修改
git stash
# 或带消息
git stash save "WIP: working on login feature"

# 2. 查看储藏列表
git stash list
# 输出：
# stash@{0}: WIP on main: 3a0f2b1 feat: add login
# stash@{1}: WIP on develop: 4b1c3d2 fix: bug

# 3. 应用最新的储藏（不删除）
git stash apply

# 4. 应用并删除最新的储藏
git stash pop

# 5. 应用指定的储藏
git stash apply stash@{1}

# 6. 删除储藏
git stash drop stash@{0}

# 7. 清空所有储藏
git stash clear

# 8. 查看储藏的内容
git stash show
# 详细差异
git stash show -p
```

#### 高级用法

```bash
# 1. 储藏包括未跟踪的文件
git stash -u
# 或
git stash --include-untracked

# 2. 储藏包括被忽略的文件
git stash -a
# 或
git stash --all

# 3. 交互式储藏（选择性储藏）
git stash -p

# 4. 从储藏创建分支
git stash branch feature/new-branch stash@{0}
# 会创建新分支、应用储藏、删除储藏

# 5. 储藏时保留暂存区状态
git stash --keep-index
```

#### 应用场景

**场景一：紧急切换分支**

```bash
# 1. 正在开发功能
# ... 修改文件 ...

# 2. 突然需要修复 bug
git stash save "WIP: user profile feature"

# 3. 切换到主分支修复 bug
git checkout main
git checkout -b hotfix/critical-bug
# ... 修复 bug ...
git commit -m "fix: critical bug"

# 4. 切换回功能分支
git checkout feature/user-profile
git stash pop
```

**场景二：尝试不同的解决方案**

```bash
# 1. 尝试方案 A
# ... 修改 ...
git stash save "Solution A"

# 2. 尝试方案 B
# ... 修改 ...
git stash save "Solution B"

# 3. 对比两个方案
git stash show stash@{0}
git stash show stash@{1}

# 4. 选择更好的方案
git stash pop stash@{1}
```

---

### 5.2 Cherry-pick 🟡

#### 什么是 Cherry-pick？

选择性地将某个提交应用到当前分支，就像从树上挑选樱桃。

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    commit id: "C3"
    commit id: "C4" tag: "需要这个"
    commit id: "C5"
    checkout main
    cherry-pick id: "C4" tag: "cherry-picked"
    commit id: "C6"
```

**流程说明**：

1. 在 `main` 分支有 C1, C2
2. 创建 `feature` 分支并提交 C3, C4, C5
3. C4 是我们需要的提交（标记为"需要这个"）
4. 切换回 `main` 分支
5. Cherry-pick C4 到 `main` 分支（标记为"cherry-picked"）
6. 在 `main` 继续开发 C6

#### 基本用法

```bash
# 1. Cherry-pick 单个提交
git cherry-pick 3a0f2b1

# 2. Cherry-pick 多个提交
git cherry-pick 3a0f2b1 4b1c3d2

# 3. Cherry-pick 提交范围
git cherry-pick A..B
# 注意：不包括 A，只包括 B

# 4. Cherry-pick 时保留原作者信息
git cherry-pick -x 3a0f2b1
# 会在提交消息中添加 "(cherry picked from commit ...)"

# 5. Cherry-pick 但不自动提交
git cherry-pick -n 3a0f2b1
# 可以修改后再提交

# 6. 解决冲突后继续
git cherry-pick --continue

# 7. 放弃 cherry-pick
git cherry-pick --abort
```

#### 使用场景

**场景一：Bug 修复跨分支应用**

```bash
# 1. 在 develop 分支修复了 bug
git checkout develop
git commit -m "fix: login error"
# commit hash: 3a0f2b1

# 2. 需要将修复应用到 main 分支
git checkout main
git cherry-pick 3a0f2b1

# 3. 也需要应用到 release 分支
git checkout release/v1.0
git cherry-pick 3a0f2b1
```

**场景二：从废弃分支抢救提交**

```bash
# 1. 功能分支被废弃，但有一个有用的提交
git log feature/abandoned
# 找到有用的提交：4b1c3d2

# 2. 在新分支中应用
git checkout -b feature/new-approach
git cherry-pick 4b1c3d2
```

#### 注意事项

⚠️ **潜在问题**：

- 会创建新的提交（不同的 SHA-1）
- 可能导致重复的提交
- 可能产生冲突

**最佳实践**：

- 优先使用 merge 或 rebase
- Cherry-pick 适合少量提交
- 记录 cherry-pick 的来源

---

### 5.3 交互式 Rebase 🔴

#### 什么是交互式 Rebase？

`git rebase -i` 是 Git 最强大的功能之一，可以重新组织提交历史。

**交互式 Rebase 的作用**：

```mermaid
graph TB
    A[原始提交历史] -->|start| B[交互式 Rebase]
    B -->|option| C1[合并提交<br/>squash]
    B -->|option| C2[修改提交信息<br/>reword]
    B -->|option| C3[删除提交<br/>drop]
    B -->|option| C4[重新排序<br/>reorder]
    B -->|option| C5[拆分提交<br/>edit]
    C1 -->|result| D[整理后的历史]
    C2 -->|result| D
    C3 -->|result| D
    C4 -->|result| D
    C5 -->|result| D

    style A fill:#ffe66d
    style B fill:#ff6b6b
    style D fill:#51cf66
```

**流程说明**：

1. 从**原始提交历史**开始
2. 执行 `git rebase -i` 进入**交互式模式**
3. 可以进行多种操作：
   - **squash**：合并多个提交为一个
   - **reword**：修改提交信息
   - **drop**：删除不需要的提交
   - **reorder**：重新排列提交顺序
   - **edit**：拆分或修改提交内容
4. 最终得到**整理后的干净历史**

**基本用法**：

```bash
# 1. 交互式 rebase 最近 3 个提交
git rebase -i HEAD~3

# 2. 交互式 rebase 到指定提交
git rebase -i 3a0f2b1

# 3. 交互式 rebase 到分支起点
git rebase -i main
```

#### 交互式命令

执行 `git rebase -i` 后会打开编辑器：

```
pick 3a0f2b1 feat: add login
pick 4b1c3d2 fix: typo
pick 5c2e4f3 feat: add logout

# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# d, drop = remove commit
```

**命令说明**：

| 命令   | 简写 | 作用                       |
| ------ | ---- | -------------------------- |
| pick   | p    | 保留提交                   |
| reword | r    | 保留提交，但修改消息       |
| edit   | e    | 保留提交，但停下来修改     |
| squash | s    | 合并到上一个提交，保留消息 |
| fixup  | f    | 合并到上一个提交，丢弃消息 |
| drop   | d    | 删除提交                   |

#### 常见操作

**1. 修改提交消息**

```bash
# 修改最近 3 个提交的消息
git rebase -i HEAD~3

# 将 pick 改为 reword
reword 3a0f2b1 feat: add login
pick 4b1c3d2 fix: typo
pick 5c2e4f3 feat: add logout

# 保存后会逐个打开编辑器修改消息
```

**2. 合并提交（Squash）**

**Squash 前的提交历史**：

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    commit id: "C3: add login"
    commit id: "C4: fix typo"
    commit id: "C5: add validation"
```

**执行 Squash 操作**：

```bash
# 合并最近 3 个提交
git rebase -i HEAD~3

pick 3a0f2b1 feat: add login
squash 4b1c3d2 fix: typo
squash 5c2e4f3 add validation

# 保存后会打开编辑器编辑合并后的消息
```

**Squash 后的提交历史**：

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'main'}} }%%
gitGraph
    commit id: "C1"
    commit id: "C2"
    commit id: "C3': add login feature" tag: "合并了3个提交"
```

**流程说明**：

1. **Squash 前**：有 5 个提交（C1, C2, C3, C4, C5）
2. 执行 `git rebase -i HEAD~3` 选择最近 3 个提交
3. 将 C4 和 C5 **squash** 到 C3
4. **Squash 后**：C3、C4、C5 合并成一个新提交 C3'
5. 提交历史更简洁：C1 → C2 → C3'（包含了原来 3 个提交的所有修改）

**3. 删除提交**

```bash
git rebase -i HEAD~3

pick 3a0f2b1 feat: add login
drop 4b1c3d2 fix: typo  # 删除这个提交
pick 5c2e4f3 feat: add logout
```

**4. 重新排序提交**

```bash
git rebase -i HEAD~3

pick 5c2e4f3 feat: add logout
pick 3a0f2b1 feat: add login  # 调换顺序
pick 4b1c3d2 fix: typo
```

**5. 拆分提交**

```bash
git rebase -i HEAD~3

edit 3a0f2b1 feat: add login  # 标记为 edit
pick 4b1c3d2 fix: typo
pick 5c2e4f3 feat: add logout

# 保存后 Git 会停在 3a0f2b1

# 撤销这个提交但保留修改
git reset HEAD^

# 分别提交
git add login.html
git commit -m "feat: add login form"
git add auth.js
git commit -m "feat: add authentication logic"

# 继续 rebase
git rebase --continue
```

#### 自动化整理：--fixup 与 --autosquash

```bash
# 1. 发现之前的提交有问题
git log --oneline
# 3a0f2b1 feat: add login
# 4b1c3d2 feat: add profile

# 2. 创建 fixup 提交
git add .
git commit --fixup 3a0f2b1
# 会创建提交消息：fixup! feat: add login

# 3. 自动 squash
git rebase -i --autosquash HEAD~3
# Git 会自动将 fixup 提交移动到目标提交后面并标记为 fixup

# 4. 配置为默认行为
git config --global rebase.autosquash true
```

#### 保留分支结构的变基：--rebase-merges

```bash
# 普通 rebase 会丢失合并提交
git rebase main

# 保留合并提交结构
git rebase --rebase-merges main
```

#### 注意事项

⚠️ **危险操作**：

- 永远不要 rebase 已推送的公共提交
- 会改变提交历史
- 可能需要强制推送

**最佳实践**：

- 只在本地分支使用
- 推送前整理提交历史
- 保持提交原子性

---

### 5.4 Submodule 与 Subtree 🔴

当一个项目需要引用另一个项目（如通用库、第三方组件）时，Git 提供了两种解决方案。

#### Git Submodule（子模块）

**核心概念**：
Submodule 只是在主项目中保存了一个**指向子项目特定提交的指针**。主项目并不包含子项目的源码，只包含一个 `.gitmodules` 文件和引用信息。

```mermaid
graph LR
    A[主项目<br/>Main Repo] -->|references| B[子项目<br/>Sub Repo]
    A -->|contains| C[.gitmodules<br/>配置信息]

    style A fill:#ffe66d
    style B fill:#4ecdc4
    style C fill:#a8dadc
```

**流程说明**：

1.  **主项目**包含一个 `.gitmodules` 配置文件，记录子模块的 URL 和路径。
2.  **主项目**不直接包含子模块代码，而是存储一个指向子模块特定提交（Commit ID）的指针。
3.  **子项目**是一个完全独立的 Git 仓库，有自己的版本历史。

**常用操作**：

```bash
# 1. 添加子模块
git submodule add https://github.com/user/lib.git libs/lib
# 结果：
# - 创建 libs/lib 目录
# - 创建 .gitmodules 文件
# - 记录子项目的 commit id

# 2. 克隆包含子模块的项目
# 方式一：克隆后初始化
git clone https://github.com/user/main.git
git submodule init
git submodule update

# 方式二：一步到位（推荐）
git clone --recursive https://github.com/user/main.git

# 3. 更新子模块
# 进入子目录更新
cd libs/lib
git pull origin main
# 回到主项目提交指针变更
cd ../..
git add libs/lib
git commit -m "chore: update submodule reference"

# 4. 批量更新所有子模块
git submodule update --remote
```

**⚠️ 常见坑点**：

1. **Detached HEAD**：进入子模块目录后，默认处于 Detached HEAD 状态。如果修改代码，必须先 checkout 分支。
2. **忘记推送子模块**：主项目引用了子模块的新提交，但子模块本身没推送。其他人拉取主项目后无法获取子模块代码。

#### Git Subtree（子树）

**核心概念**：
Subtree 将子项目的代码**完整地合并**到主项目的历史中。对主项目的使用者来说，它就像普通目录一样，无需任何特殊配置。

```mermaid
gitGraph
    commit id: "Main Init"
    commit id: "Main Work"
    branch "subtree/lib"
    commit id: "Lib Init"
    commit id: "Lib Work"
    checkout main
    merge subtree/lib tag: "subtree add"
    commit id: "Main Continue"
```

**流程说明**：

1.  **Main Init/Work**：主项目正常开发。
2.  **Lib Init/Work**：子项目（Lib）独立开发。
3.  **subtree add**：将子项目 Lib 的历史合并到主项目 Main 中。
4.  **Main Continue**：合并后，主项目包含子项目的代码副本，继续开发。

**常用操作**：

```bash
# 1. 添加子树（将远程仓库合并到指定前缀目录）
git subtree add --prefix=libs/lib https://github.com/user/lib.git main --squash
# --prefix: 指定存放目录
# --squash: 压缩子项目历史（推荐，保持主项目历史整洁）

# 2. 拉取子项目更新
git subtree pull --prefix=libs/lib https://github.com/user/lib.git main --squash

# 3. 推送修改回子项目（高级）
git subtree push --prefix=libs/lib https://github.com/user/lib.git main
```

#### Submodule vs Subtree 对比

| 特性         | Submodule                    | Subtree                            |
| :----------- | :--------------------------- | :--------------------------------- |
| **本质**     | 引用（指针）                 | 代码合并（副本）                   |
| **克隆体验** | 需要额外命令 (`--recursive`) | 无需额外操作，开箱即用             |
| **代码管理** | 严格的版本控制               | 像普通文件一样管理                 |
| **历史记录** | 独立                         | 合并到主项目（除非 squash）        |
| **复杂度**   | 高（容易踩坑）               | 中（命令较长）                     |
| **适用场景** | 引用第三方库，且极少修改     | 引用自己团队的库，需要频繁双向修改 |

**最佳实践建议**：

1. **首选 Subtree**：除非你有强烈的理由（如必须保持严格的提交引用分离），否则优先使用 Subtree。它对团队其他成员更友好，不需要每个人都掌握复杂的子模块命令。
2. **Submodule 慎用**：如果必须使用 Submodule，确保团队所有人都了解其工作机制，并配置好 CI/CD 脚本自动处理 `submodule update`。

---

### 5.5 Git Hooks（钩子） 🔴

Git Hooks 是在 Git 执行特定事件（如 commit、push）前后自动触发的脚本。

#### 客户端钩子 vs 服务端钩子

| 类型       | 常用钩子       | 触发时机          | 用途                       |
| :--------- | :------------- | :---------------- | :------------------------- |
| **客户端** | `pre-commit`   | `git commit` 之前 | 检查代码格式、运行单元测试 |
| **客户端** | `commit-msg`   | 编辑提交信息之后  | 检查提交信息格式           |
| **客户端** | `pre-push`     | `git push` 之前   | 运行集成测试               |
| **服务端** | `pre-receive`  | 处理推送之前      | 权限检查、拒绝非快进推送   |
| **服务端** | `post-receive` | 推送完成之后      | 触发 CI/CD、通知部署       |

#### 实战：配置 pre-commit 钩子

**手动配置**：
在 `.git/hooks/pre-commit` 文件中写入 Shell 脚本：

```bash
#!/bin/sh
echo "Running tests..."
npm test
if [ $? -ne 0 ]; then
    echo "Tests failed! Commit aborted."
    exit 1
fi
```

**使用 Husky（推荐）**：
现代前端项目通常使用 Husky 来管理钩子（详见 6.1 节）。

---

### 5.6 Git Worktree（工作树） 🔴

**痛点**：
正在 `feature` 分支开发，突然需要修复 `main` 分支的 Bug。
传统做法：`git stash` -> `git checkout main` -> 修复 -> `git checkout feature` -> `git stash pop`。
**Worktree 做法**：同时在两个目录下操作同一个仓库的不同分支！

```mermaid
graph TB
    A[.git 仓库核心] -->|shared by| B[主工作树<br/>/path/to/project]
    A -->|shared by| C[副工作树<br/>/path/to/project-hotfix]

    style A fill:#ffe66d
    style B fill:#4ecdc4
    style C fill:#4ecdc4
```

**流程说明**：

1.  **.git 仓库核心**：所有工作树共享同一个 `.git` 目录（版本库）。
2.  **主工作树**：默认的工作目录，对应主分支。
3.  **副工作树**：通过 `git worktree add` 创建的独立目录，可以检出不同的分支，与主工作树互不干扰。

**常用操作**：

```bash
# 1. 添加新工作树（在 ../project-hotfix 目录检出 main 分支）
git worktree add ../project-hotfix main

# 2. 查看所有工作树
git worktree list
# /path/to/project         (main)
# /path/to/project-hotfix  (main)

# 3. 在新目录修复 Bug
cd ../project-hotfix
# ... 修复代码 ...
git commit -m "fix: critical bug"

# 4. 完成后删除工作树
cd ../project
git worktree remove ../project-hotfix
```

**优势**：

- 无需切换分支，无需 Stash
- 并行编译/运行不同分支的代码
- 依赖安装互不干扰（如果 `node_modules` 在工作树内）

---

### 5.7 Git LFS（大文件存储） 🟡

Git 不擅长处理大文件（二进制文件），因为每次提交都会存储完整副本，导致仓库体积迅速膨胀。

**Git LFS (Large File Storage)** 将大文件替换为文本指针，实际文件存储在远程服务器。

```mermaid
graph LR
    A[本地仓库] -->|git push| B{Git LFS 过滤器}
    B -->|小文件/代码| C[Git 远程仓库]
    B -->|大文件| D[LFS 存储服务器]
    C -->|指针文件| A

    style C fill:#ff6b6b
    style D fill:#4ecdc4
```

**流程说明**：

1.  **git push**：推送时，Git LFS 过滤器会拦截大文件。
2.  **小文件/代码**：直接推送到 Git 远程仓库。
3.  **大文件**：上传到专门的 LFS 存储服务器。
4.  **指针文件**：Git 仓库中只存储一个指向 LFS 文件的轻量级指针（文本文件）。

**常用操作**：

```bash
# 1. 安装 LFS（只需执行一次）
git lfs install

# 2. 跟踪大文件（生成 .gitattributes）
git lfs track "*.psd"
git lfs track "assets/videos/**"

# 3. 正常提交
git add .gitattributes
git add assets/video.mp4
git commit -m "feat: add intro video"

# 4. 查看 LFS 文件
git lfs ls-files
```

**注意**：

- 必须先安装 LFS 扩展
- `.gitattributes` 必须提交到仓库
- GitHub/GitLab 对 LFS 都有免费额度限制

---

### 5.8 Reflog（引用日志） 🔴

**Reflog 是 Git 的"后悔药"**。它记录了 HEAD 指针的每一次移动（checkout, commit, reset, merge...）。即使你删除了分支、重置了提交，只要 Reflog 还在，就能找回来！

```mermaid
graph TB
    A[HEAD 指针移动] -->|auto record| B[记录到 Reflog]
    B -->|check| C{是否误操作?}
    C -->|Yes| D[查看 git reflog]
    D -->|find| E[找到目标 Commit ID]
    E -->|reset| F[git reset --hard ID]
    F -->|done| G[恢复成功]
    C -->|"No"| H[正常工作]

    style A fill:#ffe66d
    style D fill:#4ecdc4
    style F fill:#ff6b6b
    style G fill:#95e1d3
```

**流程说明**：

1.  **记录**：任何导致 HEAD 移动的操作（提交、切换分支、重置等）都会被自动记录到 Reflog 中。
2.  **查找**：当发生误操作（如误删分支、错误重置）时，使用 `git reflog` 查看历史记录。
3.  **恢复**：找到误操作前的 Commit ID，使用 `git reset --hard` 跳回到那个状态，从而"复活"丢失的代码。

```bash
# 1. 查看引用日志
git reflog
# 输出示例：
# 3a0f2b1 HEAD@{0}: commit: fix bug
# 4b1c3d2 HEAD@{1}: checkout: moving from main to feature
# 5c2e4f3 HEAD@{2}: reset: moving to HEAD~1

# 2. 救命操作：恢复误删的提交
# 假设你误执行了 git reset --hard HEAD~1，丢失了 3a0f2b1
git reset --hard 3a0f2b1
# 或者
git reset --hard HEAD@{0}

# 3. 救命操作：恢复误删的分支
# 假设你删除了 feature 分支，最后一次提交是 4b1c3d2
git checkout -b feature-restored 4b1c3d2
```

**Reflog vs Log**：

- `git log`：查看**提交历史**（公共的，永久的）
- `git reflog`：查看**操作历史**（本地的，临时的，默认保存 90 天）

---

## 第六部分：最佳实践

### 6.1 提交规范体系 🟢

虽然在 2.3 节简单介绍了提交消息格式，但在团队协作中，我们需要强制性的规范体系。

#### Conventional Commits 详解

标准格式：

```text
<type>(<scope>): <subject>

<body>

<footer>
```

**常用 Type 对照表**：

| Type       | 含义                        | 示例                                      |
| :--------- | :-------------------------- | :---------------------------------------- |
| `feat`     | 新功能                      | `feat(user): add login form`              |
| `fix`      | 修复 Bug                    | `fix(auth): handle token expiration`      |
| `docs`     | 文档变更                    | `docs: update readme`                     |
| `style`    | 代码格式（不影响逻辑）      | `style: format code with prettier`        |
| `refactor` | 重构（无新功能或 Bug 修复） | `refactor(core): simplify error handling` |
| `perf`     | 性能优化                    | `perf(img): lazy load images`             |
| `test`     | 测试相关                    | `test: add unit tests for login`          |
| `build`    | 构建系统变更                | `build: upgrade webpack to v5`            |
| `ci`       | CI 配置变更                 | `ci: add github actions workflow`         |
| `chore`    | 其他杂项                    | `chore: update dependencies`              |
| `revert`   | 回退提交                    | `revert: feat(user): add login form`      |

#### 自动化工具链（Husky + Commitlint）

依靠自觉是不够的，我们需要工具来强制执行规范。

```mermaid
graph LR
    A[git commit] --> B{Husky 拦截}
    B -->|pre-commit| C[Lint-staged<br/>代码格式检查]
    C -->|通过| D{Commitlint<br/>消息格式检查}
    D -->|通过| E[允许提交]
    C -->|失败| F[拒绝提交]
    D -->|失败| F

    style A fill:#ffe66d
    style C fill:#a8dadc
    style D fill:#4ecdc4
    style F fill:#ff6b6b
```

**流程说明**：

1.  开发者执行 `git commit`。
2.  **Husky** 触发 Git 钩子。
3.  **pre-commit** 钩子运行 `lint-staged`，只检查暂存区文件的代码格式（ESLint/Prettier）。
4.  **commit-msg** 钩子运行 `commitlint`，检查提交消息是否符合 Conventional Commits 规范。
5.  只有所有检查通过，才会生成提交。

**配置示例** (`package.json`)：

```json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix", "prettier --write"]
  }
}
```

---

### 6.2 良好的分支习惯 🟢

#### 分支命名规范

统一的命名能让分支用途一目了然。

| 类别     | 命名模板                  | 示例                           |
| :------- | :------------------------ | :----------------------------- |
| **功能** | `feature/<模块>-<简述>`   | `feature/auth-login-page`      |
| **修复** | `bugfix/<Issue号>-<简述>` | `bugfix/123-fix-login-crash`   |
| **热修** | `hotfix/<版本号>-<简述>`  | `hotfix/v1.0.1-security-patch` |
| **发布** | `release/v<版本号>`       | `release/v1.1.0`               |
| **文档** | `docs/<简述>`             | `docs/update-api-guide`        |

#### 分支清理策略

分支越多，仓库越乱。

1.  **合并后立即删除**：GitHub/GitLab 支持 "Delete branch after merge" 选项，务必勾选。
2.  **定期清理本地分支**：

```bash
# 删除所有已经合并到 main 的本地分支
git branch --merged main | grep -v "main" | xargs git branch -d

# 强力清理（修剪远程不存在的本地跟踪分支）
git fetch -p
# -p, --prune: 在获取之前删除远程已经不存在的远程跟踪分支
```

---

### 6.3 代码审查 (Code Review) 清单 🟡

Code Review 不仅仅是找 Bug，更是知识共享的过程。

**提交者自查清单**：

- [ ] **原子性**：一个 PR 只做一件事吗？
- [ ] **描述**：PR 描述清晰吗？包含截图或录屏吗？
- [ ] **测试**：包含单元测试吗？本地运行通过吗？
- [ ] **自测**：自己作为 Reviewer 先看了一遍代码吗？

**审查者检查清单**：

1.  **设计与架构**：

    - 代码是否属于正确的位置？
    - 是否引入了不必要的复杂度？
    - 是否遵循了单一职责原则？

2.  **功能与逻辑**：

    - 边界情况（Edge Cases）处理了吗？
    - 是否有并发问题？
    - 错误处理是否完善？

3.  **可读性与维护性**：

    - 变量命名清晰吗？
    - 注释解释了"为什么"而不是"做什么"吗？
    - 是否有重复代码？

4.  **安全与性能**：
    - 是否有 SQL 注入或 XSS 风险？
    - 是否有敏感信息泄露？
    - 循环中是否有耗时操作？

---

### 6.4 安全与隐私 🔴

#### 绝对禁止提交的内容

- **密钥与 Token**：API Keys, AWS Secrets, SSH Keys
- **配置文件**：包含密码的 `config.js`, `.env`
- **构建产物**：`dist/`, `build/`, `node_modules/`
- **系统文件**：`.DS_Store`, `Thumbs.db`

#### 敏感信息泄露补救

一旦敏感信息提交并推送到远程，**简单的删除或 `git revert` 是没用的**，因为历史记录中依然存在。

**正确做法**：使用 BFG Repo-Cleaner 或 git-filter-repo。

```bash
# 使用 BFG 删除文件（比 git filter-branch 快 10-50 倍）
java -jar bfg.jar --delete-files .env my-repo.git

# 清理 reflog 并强制回收空间
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# 强制推送（所有协作者必须重新克隆）
git push --force
```

**预防措施**：

1.  **配置全局 .gitignore**。
2.  **使用 gitleaks**：在 CI 流程中扫描敏感信息。
3.  **使用 git-secrets**：AWS 提供的工具，防止提交密钥。

---

## 第七部分：问题诊断与排查

### 7.1 常见错误与修复 🟡

#### 1. Detached HEAD State（游离 HEAD）

**现象**：

```bash
git checkout 3a0f2b1
# Note: switching to '3a0f2b1'.
# You are in 'detached HEAD' state.
```

**原因**：HEAD 指针直接指向了一个 Commit，而不是指向一个分支。
**风险**：在此状态下的新提交不属于任何分支，切换走后很容易丢失。

**修复**：

```bash
# 1. 临时救急：创建一个新分支指向当前提交
git checkout -b temp-branch

# 2. 如果不需要保留修改，直接切回主分支
git checkout main
```

#### 2. 拒绝合并不相关的历史

**现象**：

```bash
git pull origin main
# fatal: refusing to merge unrelated histories
```

**原因**：通常发生在本地初始化了一个仓库，远程也初始化了一个仓库（如带有 README），然后试图合并它们。

**修复**：

```bash
git pull origin main --allow-unrelated-histories
```

#### 3. HTTPS 认证失败（SSL 错误）

**现象**：

```bash
# fatal: unable to access '...': SSL certificate problem: self signed certificate
```

**原因**：公司内网使用自签名证书，或代理设置问题。

**修复**：

```bash
# 临时禁用 SSL 验证（不推荐，有安全风险）
git config --global http.sslVerify false

# 正确做法：配置证书路径
git config --global http.sslCAInfo /path/to/cert.pem
```

#### 4. 换行符问题（LF vs CRLF）

**现象**：

```bash
# warning: LF will be replaced by CRLF in file.txt
```

**原因**：Windows 使用 CRLF，Linux/Mac 使用 LF。

**修复**：

```bash
# Windows 用户推荐设置：提交时转换为 LF，检出时转换为 CRLF
git config --global core.autocrlf true

# Mac/Linux 用户推荐设置：提交时转换为 LF，检出时不转换
git config --global core.autocrlf input
```

---

### 7.2 使用 git bisect 二分查找 Bug 🔴

当你知道代码在某个版本是好的，但在最新版本坏了，却不知道是哪次提交引入的 Bug 时，`git bisect` 是神器。

```mermaid
graph LR
    A[v1.0<br/>Good] -->|range| B[...] -->|check| C[Commit X<br/>Bad?] -->|range| D[...] -->|end| E[v2.0<br/>Bad]

    style A fill:#95e1d3
    style C fill:#ffe66d
    style E fill:#ff6b6b
```

**流程说明**：

1.  **Good**：标记一个已知的"好"提交（v1.0）。
2.  **Bad**：标记一个已知的"坏"提交（v2.0）。
3.  **Bisect**：Git 自动检出中间的提交（Commit X）。
4.  **Test**：你运行测试，告诉 Git 这个提交是 Good 还是 Bad。
5.  **Repeat**：Git 继续二分查找，直到定位到引入 Bug 的那个提交。

**实战操作**：

```bash
# 1. 开始二分查找
git bisect start

# 2. 标记当前（坏）提交
git bisect bad

# 3. 标记已知的（好）提交
git bisect good v1.0.0

# 4. Git 自动检出中间提交，运行测试
npm test

# 5. 根据测试结果告诉 Git
# 如果测试通过
git bisect good
# 如果测试失败
git bisect bad

# 6. 重复步骤 4-5，直到 Git 告诉你：
# 3a0f2b1 is the first bad commit

# 7. 结束二分查找，回到原来的分支
git bisect reset
```

**自动化二分查找**：
如果你有自动化测试脚本，可以一键完成：

```bash
git bisect start HEAD v1.0.0
git bisect run npm test
```

---

### 7.3 仓库体积瘦身 🟡

当仓库因为误传大文件变得巨大时。

**分析大文件**：

```bash
# 查看前 10 个大对象
git verify-pack -v .git/objects/pack/pack-*.idx | sort -k 3 -n | tail -10
```

**使用 git-filter-repo 清理（推荐）**：
需先安装 `git-filter-repo`（Python 工具）。

```bash
# 1. 分析仓库
git filter-repo --analyze

# 2. 删除指定路径的大文件（彻底从历史中移除）
git filter-repo --path path/to/large/file --invert-paths

# 3. 强制推送到远程（需谨慎，会重写历史）
git push --force
```

---

## 第八部分：实战案例

### 8.1 案例一：从 SVN 迁移到 Git 🟡

很多老项目仍在使用 SVN，迁移到 Git 不仅仅是代码的复制，更重要的是**保留提交历史**。

**工具准备**：`git-svn`

**迁移步骤**：

1.  **建立作者映射文件** (`authors.txt`)
    SVN 只有用户名，Git 需要用户名和邮箱。

    ```text
    svn_user1 = User One <user1@example.com>
    svn_user2 = User Two <user2@example.com>
    ```

2.  **克隆 SVN 仓库**

    ```bash
    # --stdlayout: 假设 SVN 使用标准的 trunk/branches/tags 结构
    # --no-metadata: 不保留 git-svn 的元数据（让历史更干净）
    git svn clone svn://svn.example.com/project \
        --authors-file=authors.txt \
        --stdlayout \
        --no-metadata \
        my-project
    ```

3.  **转换分支和标签**
    `git-svn` 会将 SVN 分支和标签都作为远程分支导入，需要转换成本地分支和标签。

    ```bash
    # 转换标签
    git for-each-ref refs/remotes/origin/tags | cut -d / -f 5- |
    while read ref; do
        git tag -a "$ref" -m "Convert tag $ref" "refs/remotes/origin/tags/$ref"
        git branch -r -d "origin/tags/$ref"
    done
    
    # 转换分支
    git for-each-ref refs/remotes | cut -d / -f 4- | grep -v @ |
    while read branchname; do
        git branch "$branchname" "refs/remotes/origin/$branchname"
        git branch -r -d "origin/$branchname"
    done
    ```

4.  **推送到新的 Git 远程仓库**

    ```bash
    git remote add origin git@github.com:user/new-repo.git
    git push -u origin --all
    git push origin --tags
    ```

---

### 8.2 案例二：单体仓库拆分 (Monorepo Split) 🔴

**场景**：
一个庞大的单体仓库 `monorepo` 包含 `frontend` 和 `backend` 两个目录。现在想把 `backend` 拆分出去作为一个独立的仓库，**且必须保留 `backend` 目录相关的提交历史**。

**工具**：`git-filter-repo` (推荐) 或 `git subtree`

**方案一：使用 git-filter-repo（最快、最干净）**

```bash
# 1. 克隆一份全新的仓库副本（不要在原仓库操作！）
git clone monorepo backend-repo
cd backend-repo

# 2. 只保留 backend 目录，并将其提升到根目录
git filter-repo --path backend/ --to-subdirectory-filter /

# 3. 此时仓库只剩下 backend 的内容和历史，且文件已在根目录
# 添加新的远程仓库并推送
git remote add origin git@github.com:user/backend.git
git push -u origin main --force
```

**方案二：使用 git subtree（操作简单，适合保留原仓库）**

```bash
# 1. 在原仓库中，将 backend 目录分离到一个新分支
git subtree split --prefix=backend -b split-backend

# 2. 创建新仓库
mkdir backend-repo
cd backend-repo
git init

# 3. 拉取分离出的分支
git pull ../monorepo split-backend

# 4. 推送
git remote add origin git@github.com:user/backend.git
git push -u origin main
```

**对比**：

- `git-filter-repo`：彻底重写历史，仓库体积最小，适合永久拆分。
- `git subtree`：保留原仓库完整性，操作相对安全。

---

## 速查表

| 场景     | 命令                                     | 说明                            |
| :------- | :--------------------------------------- | :------------------------------ |
| **配置** | `git config --global user.name "Name"`   | 设置全局用户名                  |
|          | `git config --global user.email "mail"`  | 设置全局邮箱                    |
|          | `git config --global alias.co checkout`  | 设置别名 (co -> checkout)       |
|          | `git config --global core.editor "code"` | 设置默认编辑器为 VS Code        |
|          | `git config --list`                      | 查看所有配置                    |
| **创建** | `git init`                               | 在当前目录初始化仓库            |
|          | `git clone <url>`                        | 克隆远程仓库                    |
|          | `git clone <url> <dir>`                  | 克隆到指定目录                  |
| **基础** | `git status`                             | 查看文件状态                    |
|          | `git add .`                              | 添加所有修改到暂存区            |
|          | `git add -p`                             | 交互式添加（部分暂存）          |
|          | `git commit -m "msg"`                    | 提交暂存区修改                  |
|          | `git commit --amend`                     | 修改最后一次提交                |
|          | `git diff`                               | 查看工作区与暂存区差异          |
|          | `git diff --staged`                      | 查看暂存区与版本库差异          |
| **分支** | `git branch`                             | 查看本地分支                    |
|          | `git branch -a`                          | 查看所有分支（含远程）          |
|          | `git switch -c <branch>`                 | 创建并切换分支                  |
|          | `git switch -`                           | 切换到上一个分支                |
|          | `git branch -d <branch>`                 | 删除已合并分支                  |
|          | `git branch -D <branch>`                 | 强制删除分支                    |
|          | `git branch -m <new>`                    | 重命名当前分支                  |
| **合并** | `git merge <branch>`                     | 合并分支                        |
|          | `git merge --abort`                      | 终止合并                        |
|          | `git rebase <branch>`                    | 变基分支                        |
|          | `git rebase -i HEAD~3`                   | 交互式变基（整理历史）          |
| **远程** | `git remote -v`                          | 查看远程仓库地址                |
|          | `git remote add origin <url>`            | 添加远程仓库                    |
|          | `git fetch`                              | 拉取远程更新但不合并            |
|          | `git pull`                               | 拉取并合并 (`fetch` + `merge`)  |
|          | `git pull --rebase`                      | 拉取并变基 (`fetch` + `rebase`) |
|          | `git push`                               | 推送本地修改                    |
|          | `git push -u origin <branch>`            | 推送并设置上游关联              |
|          | `git push --force-with-lease`            | 安全强制推送                    |
|          | `git push origin --delete <branch>`      | 删除远程分支                    |
| **撤销** | `git restore <file>`                     | 丢弃工作区修改                  |
|          | `git restore --staged <file>`            | 取消暂存                        |
|          | `git reset --soft HEAD~1`                | 撤销提交，保留修改              |
|          | `git reset --mixed HEAD~1`               | 撤销提交和暂存，保留修改        |
|          | `git reset --hard HEAD~1`                | 彻底回退到上个版本（危险）      |
|          | `git revert <commit>`                    | 撤销指定提交（生成新提交）      |
| **高级** | `git stash`                              | 暂存工作现场                    |
|          | `git stash pop`                          | 恢复并删除暂存                  |
|          | `git cherry-pick <commit>`               | 摘取特定提交                    |
|          | `git reflog`                             | 查看操作历史（救命）            |
|          | `git bisect start`                       | 开始二分查找 Bug                |
| **标签** | `git tag v1.0`                           | 打轻量标签                      |
|          | `git tag -a v1.0 -m "msg"`               | 打附注标签                      |
|          | `git push origin --tags`                 | 推送所有标签                    |
| **清理** | `git clean -fd`                          | 删除未跟踪的文件和目录          |

---

## 常见问题 FAQ

### 💡 基础概念

**Q1: Git 和 GitHub 有什么区别？**
**A**: Git 是版本控制工具（软件），GitHub 是托管 Git 仓库的平台（网站）。类似于 Word 和 Google Docs 的关系。

**Q2: `git init` 会覆盖我的文件吗？**
**A**: 不会。它只是创建一个隐藏的 `.git` 目录来存储版本信息，不会修改你现有的任何文件。

**Q3: 什么是 "Detached HEAD"（游离 HEAD）？**
**A**: 意味着你检出了一个具体的 Commit 而不是分支。在此状态下的提交不属于任何分支，切换走后很容易丢失。修复：`git switch -c new-branch`。

**Q4: 为什么需要暂存区（Staging Area）？**
**A**: 它允许你精细控制提交内容。你可以只提交文件的一部分修改，或者分批提交多个文件的修改，而不是一次性提交所有变更。

**Q5: `git commit` 后如何撤销？**
**A**: 未推送前：`git reset --soft HEAD~1`（撤销提交但保留修改在暂存区）。

**Q6: 什么是 "Fast-forward" 合并？**
**A**: 当目标分支是当前分支的直接祖先时，Git 只是简单地移动指针，不创建合并提交。

**Q7: `origin` 是什么意思？**
**A**: 它是远程仓库的默认别名。你可以叫它任何名字，但约定俗成叫 `origin`。

**Q8: `HEAD` 到底是什么？**
**A**: HEAD 是一个指针，指向当前所在分支的最新一次提交。

**Q9: 为什么我的提交哈希值和别人的不一样？**
**A**: 哈希值基于内容、作者、时间、父提交等计算。任何一点不同（甚至是提交时间差一秒），哈希值都会完全不同。

**Q10: 什么是裸仓库（Bare Repository）？**
**A**: 没有工作区的仓库（通常在服务器上），只包含 `.git` 目录的内容，不能直接在里面编辑文件。

---

### 🛠️ 日常操作

**Q11: 如何修改最后一次提交的信息？**
**A**: `git commit --amend -m "新消息"`。注意：不要修改已推送的提交！

**Q12: 如何撤销 `git add`？**
**A**: `git restore --staged <file>`。

**Q13: 如何丢弃工作区的所有修改？**
**A**: `git restore .`（危险操作，不可恢复）。

**Q14: 如何查看某个文件的修改历史？**
**A**: `git log -p <file>` 或 `git blame <file>`。

**Q15: 如何忽略已经跟踪的文件？**
**A**: 先在 `.gitignore` 添加规则，然后运行 `git rm --cached <file>` 从版本控制中移除（但保留本地文件），最后提交。

**Q16: `git pull` 和 `git fetch` 到底用哪个？**
**A**: 推荐日常使用 `git pull --rebase`。谨慎时先 `git fetch` 查看变化。

**Q17: 如何暂存部分文件？**
**A**: `git add <file1> <file2>`。或者使用交互式模式 `git add -p` 暂存文件的部分内容。

**Q18: 如何重命名文件？**
**A**: `git mv old_name new_name`。这相当于 `mv` + `git add`。

**Q19: 如何删除远程分支？**
**A**: `git push origin --delete <branch_name>`。

**Q20: 如何清理本地无效的远程追踪分支？**
**A**: `git fetch -p`（prune）。

---

### 🌿 分支与合并

**Q21: 为什么我的分支图乱七八糟？**
**A**: 可能是因为频繁使用 `git pull`（默认 merge）而不是 `git pull --rebase`，或者在公共分支上使用了 `rebase`。

**Q22: 两个分支内容完全一样，为什么合并时还有冲突？**
**A**: 可能是换行符问题（LF vs CRLF）或文件权限变化。检查 `core.autocrlf` 设置。

**Q23: 代码合并冲突太复杂，想放弃合并怎么办？**
**A**: `git merge --abort`。如果是 rebase 过程中，`git rebase --abort`。

**Q24: 如何把多个提交合并成一个？**
**A**: 使用交互式变基：`git rebase -i HEAD~n`，将 `pick` 改为 `squash`。

**Q25: 误删了分支怎么办？**
**A**: 使用 `git reflog` 找到该分支最后一次提交的哈希，然后 `git branch <branch_name> <hash>` 复活它。

**Q26: 如何将一个分支的特定文件复制到当前分支？**
**A**: `git checkout <source_branch> -- <path/to/file>`。

**Q27: 什么是 Cherry-pick？**
**A**: 将其他分支的某个特定提交"复制"到当前分支。

**Q28: `git branch -d` 和 `-D` 有什么区别？**
**A**: `-d` 会检查分支是否已合并，未合并则拒绝删除；`-D` 是强制删除。

**Q29: 如何重命名本地分支？**
**A**: `git branch -m old_name new_name`。如果已在当前分支，`git branch -m new_name`。

**Q30: 为什么我 push 时提示 "non-fast-forward"？**
**A**: 远程仓库有你本地没有的提交。先 `git pull`（或 `git pull --rebase`）同步远程变化。

---

### ⚙️ 配置与环境

**Q31: 如何设置 Git 别名？**
**A**: `git config --global alias.co checkout`。

**Q32: 为什么 `git status` 显示文件名乱码？**
**A**: `git config --global core.quotepath false`。

**Q33: 如何让 Git 忽略文件权限变化？**
**A**: `git config core.filemode false`。

**Q34: 如何配置 SSH 密钥？**
**A**: `ssh-keygen -t ed25519 -C "email"`，然后将公钥添加到 GitHub 设置中。

**Q35: 如何让 Git 记住密码？**
**A**: Windows: `git config --global credential.helper wincred`。Mac: `osxkeychain`。

**Q36: 如何设置默认编辑器为 VS Code？**
**A**: `git config --global core.editor "code --wait"`。

**Q37: 如何查看所有的 Git 配置？**
**A**: `git config --list --show-origin`。

**Q38: 如何处理换行符问题（LF vs CRLF）？**
**A**: Windows 设为 `true`，Mac/Linux 设为 `input`。`git config --global core.autocrlf <value>`。

**Q39: `.gitignore` 不生效怎么办？**
**A**: 文件可能已经被跟踪了。参考 Q15。

**Q40: 如何为不同项目设置不同的用户名？**
**A**: 在项目目录下运行不带 `--global` 的命令：`git config user.name "Work Name"`。

---

### 🔧 故障排查与高级

**Q41: 我刚才提交了敏感密码，怎么办？**
**A**: 不要只用 `git revert`！使用 `bfg` 或 `git-filter-repo` 彻底清除历史，并立即修改密码。

**Q42: 仓库体积太大了怎么办？**
**A**: 检查是否有大文件误入历史。使用 `git verify-pack` 分析，`git-filter-repo` 清理，或使用 Git LFS。

**Q43: `git stash pop` 冲突了怎么办？**
**A**: 解决冲突，然后 `git add .`，最后手动 `git stash drop`（因为冲突时 pop 不会由自动删除）。

**Q44: 如何查找是哪次提交引入了 Bug？**
**A**: 使用 `git bisect` 进行二分查找。

**Q45: 如何统计代码行数？**
**A**: `git ls-files | xargs wc -l`。

**Q46: 如何将一个子目录分离成独立仓库？**
**A**: 使用 `git subtree split` 或 `git-filter-repo`。

**Q47: 为什么我的 Git 补全不工作？**
**A**: 确保安装了 `bash-completion` 并在 shell 配置文件中 source 了 git-completion 脚本。

**Q48: 如何修改已提交的作者信息？**
**A**: 使用 `git filter-branch`（旧）或 `git-filter-repo`（新）进行批量修改。

**Q49: 如何备份我的 Git 仓库？**
**A**: `git clone --mirror` 可以创建一个包含所有分支和标签的完整镜像备份。

**Q50: Git 报错 "refusing to merge unrelated histories"？**
**A**: 两个仓库历史不相关（如分别初始化的）。使用 `git pull --allow-unrelated-histories`。

---

> **祝你的 Git 之旅一路顺风，Commit 永远清晰，Push 永远顺畅！** 🚀
