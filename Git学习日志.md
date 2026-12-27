# Git 学习日志

> **姓名**：dddqy403
> **日期**：2026-12-27
> **仓库地址**：https://github.com/dddqy403/git-test.git

---

## 一、Git 基本概念

### 1. 什么是 Git？

Git 是一个**分布式版本控制系统**，由 Linus Torvalds 于 2005 年开发。它能记录文件每一次的修改历史，让你随时可以回溯到任意一个历史版本，是软件开发中最重要的工具之一。

### 2. Git 与 GitHub 的关系

| | Git | GitHub |
|---|---|---|
| **本质** | 一个软件 / 工具 | 一个网站 / 在线平台 |
| **运行位置** | 安装在本地电脑上 | 云端服务器 |
| **作用** | 本地文件的版本管理 | 托管 Git 仓库，提供远程备份与协作 |
| **是否独立** | 可以脱离 GitHub 单独使用 | 依赖 Git 才能工作 |

**一句话概括**：Git 是"版本控制的工具"，GitHub 是"存放代码仓库的云端服务"。两者相互独立，但配合使用才能实现代码的远程备份和多人协作。

### 3. 三个工作区

Git 在本地有三个区域，理解它们才能理解各命令的作用：

```
工作区（Working Directory）  →  git add  →  暂存区（Staging Area）  →  git commit  →  本地仓库（Local Repo）
                                                                                             ↓
                                                                                         git push
                                                                                             ↓
                                                                                       远程仓库（Remote Repo，如 GitHub）
```

- **工作区**：你正在编辑的文件
- **暂存区**：准备要提交的改动（一个"中转站"）
- **本地仓库**：已经提交保存的版本历史
- **远程仓库**：GitHub 上的仓库，用于备份和共享

---

## 二、Git 安装与配置

### 1. 安装

本机已安装 Git，版本为 **2.55.0**（Windows 版）。

> 安装方法（供参考）：访问 https://git-scm.com/downloads 下载对应系统的安装包，一路默认安装即可。

### 2. 基础配置

提交代码前需要配置用户名和邮箱，它们会记录在每次提交中：

```bash
git config --global user.name "dddqy403"
git config --global user.email "1939952202@qq.com"
```

验证配置：

```bash
git config --global user.name   # 输出 dddqy403
git config --global user.email  # 输出 1939952202@qq.com
```

> `--global` 表示全局配置，对本机所有仓库生效；去掉则只对当前仓库生效。

---

## 三、基本操作过程

### 1. 在 GitHub 上创建测试仓库

- 访问 https://github.com/new
- 仓库名：`git-test`
- 描述：我的 Git 学习测试仓库
- 类型：Public（公开）
- 不勾选 "Add a README file"（创建空仓库）

### 2. 克隆仓库到本地

```bash
git clone https://github.com/dddqy403/git-test.git
```

将远程仓库完整复制到本地，此时本地会出现一个 `git-test` 文件夹，并自动建立了与远程仓库的关联。

### 3. 修改文件

在仓库中新建 `README.md`，写入内容：

```markdown
# Git 测试仓库

这是我的 Git 学习测试仓库，用于练习 Git 基本操作。
```

### 4. 暂存文件（git add）

```bash
git add README.md
```

把 `README.md` 的改动从工作区放入暂存区。此时 `git status` 显示：

```
Changes to be committed:
  new file:   README.md
```

### 5. 提交（git commit）

```bash
git commit -m "第一次提交：添加 README.md 文件"
```

把暂存区的内容提交到本地仓库，生成一条提交记录：

```
[main (root-commit) 02d8e16] 第一次提交：添加 README.md 文件
```

### 6. 推送到远程（git push）

```bash
git push -u origin main
```

把本地提交上传到 GitHub 远程仓库：

```
To https://github.com/dddqy403/git-test.git
 * [new branch]      main -> main
```

> `-u origin main` 表示将本地 `main` 分支与远程 `origin/main` 建立跟踪关系，之后只需 `git push` 即可。

### 7. 再次修改并提交推送

修改 `README.md`，追加学习记录，然后：

```bash
git add README.md
git commit -m "第二次提交：补充学习记录"
git push
```

### 8. 拉取远程内容（git pull）

```bash
git pull
```

从远程仓库拉取最新内容到本地。输出：

```
Already up to date.
```

表示本地已经是最新，与远程一致。

### 9. 最终仓库状态

```
98b68a4 第二次提交：补充学习记录
02d8e16 第一次提交：添加 README.md 文件
```

工作区干净，本地与远程完全同步。

---

## 四、命令用途总结

| 命令 | 用途 |
|------|------|
| `git init` | 在本地初始化一个新的 Git 仓库 |
| `git clone <url>` | 将远程仓库完整克隆到本地 |
| `git status` | 查看当前工作区状态，显示哪些文件被修改、暂存 |
| `git add <file>` | 将文件改动从工作区添加到暂存区 |
| `git commit -m "说明"` | 将暂存区内容提交到本地仓库 |
| `git log --oneline` | 查看提交历史（简洁单行显示） |
| `git push` | 将本地提交推送到远程仓库 |
| `git pull` | 从远程仓库拉取最新内容并合并到本地 |
| `git remote -v` | 查看关联的远程仓库地址 |
| `git branch` | 查看当前分支 |

---

## 五、遇到的问题及解决

### 问题 1：克隆时提示证书吊销检查失败

**报错信息：**

```
fatal: unable to access 'https://github.com/dddqy403/git-test.git/':
schannel: next InitializeSecurityContext failed: CRYPT_E_REVOCATION_OFFLINE (0x80092013)
```

**原因分析**：Windows 下 Git 使用 schannel 进行 HTTPS 连接，在验证证书时会联网检查证书是否被吊销，网络环境下无法完成该检查，导致 TLS 握手失败。

**解决方法**：关闭证书吊销检查。

```bash
git config --global http.schannelCheckRevoke false
```

### 问题 2：本地环境存在代理导致无法连接 GitHub

**现象**：关闭吊销检查后仍无法 clone/push。

**原因分析**：本机环境变量中设置了代理（`http_proxy` / `https_proxy`），Git 默认走该代理，但该代理无法访问 GitHub，导致连接失败。

**解决方法**：让 Git 绕过代理，直接连接 GitHub。

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

（或在命令前临时清空代理变量）

### 问题 3：推送时弹出 GitHub 登录授权

**现象**：执行 `git push` 时，自动弹出浏览器窗口，显示 "Sign in to GitHub"，提示 "to continue to Git Credential Manager"。

**原因分析**：这是 Git Credential Manager（GCM）在请求身份验证。首次推送时 Git 需要确认操作者身份，会通过浏览器引导登录 GitHub。

**解决方法**：在弹窗中输入 GitHub 用户名（`dddqy403`）和密码，点击 Sign in 完成授权。授权成功后凭据会被记住，之后的推送/拉取无需再登录。

### 问题 4：提示 LF 将替换为 CRLF

**现象**：执行 `git add` 或 `git commit` 时出现警告：

```
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
```

**原因分析**：Windows 和 Linux/Mac 的换行符不同（Windows 用 CRLF，Linux 用 LF）。Git 在提交时会统一为 LF，检出时再转回 CRLF，这是 Git 的自动换行符转换机制。

**说明**：这只是一个提示性警告，不影响任何操作，可以忽略。

---

## 六、本地仓库与远程仓库的区别

| 对比项 | 本地仓库 | 远程仓库 |
|--------|----------|----------|
| **位置** | 自己电脑的硬盘上 | GitHub 等云端服务器上 |
| **是否需要联网** | 不需要，离线也能工作 | 需要联网才能访问 |
| **主要操作** | `git add`、`git commit` | `git push`、`git pull` |
| **作用** | 记录本地版本历史，日常开发 | 备份代码、多人协作、代码分享 |
| **数据独立性** | 完整的仓库，包含全部历史 | 同样完整，是本地仓库的"副本" |
| **安全性** | 电脑损坏可能丢失 | 云端有保障，可作为备份 |

**核心理解**：

- 本地仓库和远程仓库本质上是**两份内容相同的完整仓库**。
- `git commit` 只影响本地，`git push` 才把改动同步到远程。
- 这种"本地 + 远程"的分布式设计，正是 Git 相比 SVN 等集中式版本控制的优势——即使断网，本地依然可以正常提交和查看历史，联网后再同步。

---

## 七、学习小结

通过本次实践，我完成了：

1. ✅ 理解了 Git 的基本概念及其与 GitHub 的关系
2. ✅ 完成了 Git 的安装与基础配置（用户名、邮箱）
3. ✅ 在 GitHub 上创建了测试仓库 `git-test`
4. ✅ 完成了克隆、修改、暂存、提交、推送、拉取的全套操作
5. ✅ 掌握了 `git status`、`git add`、`git commit`、`git push`、`git pull` 等命令的用途
6. ✅ 解决了证书验证、代理、登录授权等实际遇到的问题

**核心体会**：Git 的核心工作流是「修改 → 暂存 → 提交 → 推送」四步，理解了"工作区 → 暂存区 → 本地仓库 → 远程仓库"这条数据流转链路，就能理解每个命令的意义。
