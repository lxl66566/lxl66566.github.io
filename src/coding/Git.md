---
date: 2022-05-06
icon: brands/git-alt
category:
  - 编程
tag:
  - 工具
---

# Git

## 是什么

_Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency. ——[git-scm.com](https://git-scm.com/)_

版本控制，可以进行备份，协同开发。_Github 只支持 Git 作为唯一的版本库格式进行托管。_

## 学习

> 通过自顶向下的方式（从命令行接口开始）学习 Git 可能会让人感到非常困惑。很多时候您只能死记硬背一些命令行，然后像使用魔法一样使用它们。 ——[The Missing](https://missing-semester-cn.github.io/2020/version-control/)

- [learngitbranching](https://learngitbranching.js.org/?locale=zh_CN)
- [The Missing](https://missing-semester-cn.github.io/2020/version-control/)

## 安装与配置

### 安装（windows）

此处仅安装 Git Bash，不涉及 GUI。

::: tabs

@tab scoop

使用 [scoop](../farraginous/recommend_packages.md#scoop) 可以一行搞定：`scoop install git`。

注意安装完的提示，可以直接一行命令添加 `*.sh` 的打开方式绑定。

~~在 _windows 设置 - 应用 - 默认应用_ 中为 `.sh` 文件添加默认打开方式，添加为 `...\scoop\apps\git\current\git-bash.exe`（填写实际路径）。否则无法直接双击 `*.sh` 文件直接运行。~~ 现已无需手动添加。

@tab git for windows

> "Git for Windows SDK" is 5.33GB compared to "Git for Windows" 691MB compared to "Portable Git" 275MB.
> ::: right
> ——[pacman-for-git](https://github.com/mcgitty/pacman-for-git/blob/main/pacman-for-git.txt)
> :::
> git for windows 官方的安装包就是纯纯流氓。不推荐使用。

git for windows 的安装也算是一门学问，一共十几个英文步骤选项对新手极其折磨；当然你也可以一路确定，没什么大问题，就是占用空间多一点罢了。

:::

另外，git-bash 明明是基于 msys2 的玩意，却不让用 pacman 安装其他软件。

### 配置

建议在第一次使用前配置 git。当然不配置也没关系，~~后面慢慢摸索也就会了~~。

Git 的配置是大小写不敏感的，官方文档和 cmd output 都经常大小写混用，不要在意。

1. 配置个人信息
   ```sh
   git config --global user.name "Your Name"
   git config --global user.email "your-email@example.com"
   ```
   这里强烈建议将 email `your-email@example.com` 设为你的 Github 注册邮箱，使 Github 能够关联你的 commit 和帐号，方便数据统计等。
2. 配置代理：由于众所周知的原因，最好使用代理上 Github。请在 `<port>` 处填写你的本地代理端口：
   ```sh
   git config --global http.proxy http://127.0.0.1:<port>
   git config --global https.proxy http://127.0.0.1:<port>
   ```
   还需要配置 ssh 的代理：编辑 `~/.ssh/config`，输入如下内容[^6]：
   ```
   Host github.com   # "github.com" 匹配的是仓库的 remote host name, 可以通过 git remote -v 查看。
       User git
       Hostname ssh.github.com
       Port 443
       ProxyCommand connect -H 127.0.0.1:<port> %h %p # 如果你有系统 http 代理，请加上这行
       # 在 linux 系统上 ProxyCommand 会使用系统 default shell 执行，注意不要搞太复杂的管道等，避免兼容问题
   ```
3. 其他全局设置
   ```sh
   git config --global push.default current        # 设置默认推送，简化 git push
   git config --global push.autoSetupRemote true   # 默认设置上游，搭配上条
   git config --global core.quotepath false        # 取消中文转义，需要终端支持 utf-8
   git config --global --add safe.directory '*'    # 取消目录安全警告
   git config --global diff.algorithm histogram    # 更改为更智能的 diff 算法，可以减少合并冲突概率。详见页面底 external 1.
   git config --global init.defaultBranch main     # 更改默认分支为 main（linux 默认还是 master）
   git config --global rebase.autoSquash true      # 自动 squash
   git config --global core.ignorecase false       # （Windows）将文件名大小写改动也视为改动。https://t.me/withabsolutex/2156
   git config --global merge.conflictstyle zdiff3  # 更智能的 diff 展示（只负责展示，不负责冲突检测）
   git config --global feature.manyFiles true      # 性能优化：启用一组 git 预设，可以减小仓库大小、加速 checkout
   git config --global core.fsmonitor true         # 性能优化：通过向 OS 注册一个 daemon，加速 git status/add
   git config --global rerere.enabled true         # 记录解决冲突的历史；如果再解决类似的冲突可以自动重放，避免多次手动操作
   git config --global rerere.autoupdate true      # 解决完自动添加到暂存区
   # 全局忽略
   printf "node_modules\n__pycache__\n*.exe\n*.o\n" > ~/.gitignore_g
   git config --global core.excludesfile ~/.gitignore_g
   ```
   - 一些配置参考自[取消转义](#取消转义)、[external 8.](#external)
   - [设置 autocrlf](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings)。（无论 Windows 还是 Linux 都要设！）
4. vscode 插件：如果你使用 vscode 作为你的代码开发环境，那么推荐使用轻量级插件 `Git Graph` 以直观地查看 git 提交树与更改。
5. 其他 git 插件
   - [git-filter-repo](#删除大文件)
6. 然后当你了解了 git 的更多知识后，可以去看看 [external 7.](#external)。
7. 我的建议：
   - 不要设置 fetch.pruneTags！这个选项非常危险，每一次 git fetch 都会把你的 local tag 清掉，很难找回。
   - 不要设置 pull.rebase，参考[提交时间](#提交时间)。
   - 如果你一定要用 diff pager，导出 patch 时记得要肌肉记忆 `git -P diff`。

[^6]: 需要使用 [Vim](./vim.md)。你也可以修改环境变量 `EDITOR` 的值指定其他编辑器。但是不要将 `EDITOR` 设为 vscode，vscode 在 2025 年还没法作为默认编辑器处理 git 的编辑请求。

## 其他工具

- [gitui](https://github.com/extrawurst/gitui)：TUI git 工具，虽然我是命令党。
- [Commitizen](https://github.com/commitizen/cz-cli)：帮助写出规范的 commit message，但是如果你养成了习惯也不需要这个。

## 基础

- 在 windows git bash 中，`ctrl + insert` 复制，`shift + insert` 粘贴，跟普通的终端有些区别。
- 执行 git 命令前，请确认当前目录是否正确

### 创建仓库

```sh:no-line-numbers
git init
```

创建仓库后，目录下出现 `.git` 隐藏文件夹，即为仓库本体。因此若要删除仓库，最快捷的方法就是直接删除 `.git` 文件夹。

> 在 windows 下由于权限问题可能会出现无法删除的情况，此时请在 bash `rm -rf .git`

### 提交

提交你的修改。提交前需要**先将文件添加到暂存区**。

可以直接 `git add <file_path>`，但是一般的工程都会在主目录下使用 `.gitignore` 声明忽略的文件，然后直接 `git add -A`。

> 小知识：git stage 是同义于 git add 的。[ref](https://wkevin.github.io/GitChat/gitchat.html#修改完了为什么不是直接提交而是-git-add)

然后执行 `git commit -m "注释"` 提交。提交的注释有一定要求，如果是协作开发，请遵守。如果是个人项目，那随意。

- 言简意赅，清楚描述自己这次提交的修改内容
- 一般现在时

如果没有新增文件，可以将添加到暂存区和提交合成一条指令，`git commit -am "注释"`，即提交所有**已追踪文件**。

注释是 commit 级别的，一个 commit 只能添加一次注释（但是可以多行）。~~我初学时还想着为修改的每个文件添加不同注释~~

### 上传

将你的仓库上传到 github 等仓库托管平台。

#### 添加远程地址

::: code-tabs
@tab SSH

```sh
git remote add origin git@github.com:<yourgithubID>/<Repo>.git
```

@tab HTTPS

```sh
git remote add origin https://github.com/yourgithubID/gitRepo.git
```

:::

> 优先使用 ssh，不过需要配置，如果不想配置可以使用 https。\
> 可以理解为给 git 地址起了个别名，方便记忆。一般都用 `origin`。

#### 配置 ssh

首次使用 ssh 连接需要先配置 ssh 密钥。在 git bash 中输入下述指令：

```sh
ssh-keygen -t ed25519 -C "youremail@example.com"      # 这里的邮箱与你的 github 注册邮箱相同。
# 然后一路回车
cat ~/.ssh/id_ed25519.pub                             # 把这个文件的内容打印出来，然后复制到剪切板。或者你也可以用记事本打开，都行，只要拿到内容即可。
# 点击github右上角头像，进入 Settings-SSH and GPG keys，新建你的 ssh key 并粘贴内容。标题随便写。
ssh -T git@github.com   # 验证 ssh key 是否设置成功
```

- （疑难解答[^1]：ssh 密钥添加后出现 `ssh: connect to host github.com port 22: Connection refused` 错误）

[^1]: 可能是代理阻断了 ssh 22 端口造成。你需要将 github 远程的端口改为 443，参考[配置 2.](#配置)。

#### 推送

请确保已[添加远程地址](#添加远程地址)。

```sh
git push origin <branch>    # branch 为当前分支
git push origin <branch> -u     # 将当前分支设为默认
git push origin <branch> -f     # 强制覆盖上传，慎用
git push origin <branch> --force-with-lease # 官方建议使用此选项代替 -f，更加安全
```

现在你已经能完成基本的上传文件到 github 的操作。

### 下载

一般有两种下载方式，一种是本地已经有 git 仓库并且设置了 remote，此时使用 pull/fetch；如果本地没有 git 仓库，可以使用 clone。

```sh
git pull origin <branch>                  # 拉取远程分支并把文件检出，相当于 fetch + checkout。
git fetch origin                          # 从远程拉取最新分支，但是不要修改本地文件
git clone <gitrepo>                       # 在当前目录下创建文件夹并克隆完整仓库
git clone <gitrepo> --depth 1             # 仅克隆最新的一个提交，减少大小
git clone <gitrepo> --filter=blob:none    # Blobless clones
git clone <gitrepo> --filter=tree:0       # Treeless clones
```

关于 Blobless clones 和 Treeless clones 可以查看 [external 6.](#external)。简单概括，Treeless clones 是下载量最少的 clone 方式。

git fetch 其实也可以使用 Blobless fetch，不过需要开启 `extensions.partialClone` 配置。该设置项必须为特定仓库开启，无法在全局启用。

另外，指定 `--depth 1` 还有一些副作用：仓库 config 里的 remote.fetch 会被设为单分支 clone，也就是日后不管你怎么 `fetch --unshallow`（--unshallow 用于同步更早的 commit），其他远端分支的内容也不会被 fetch 到，需要手动修改 `git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"` 才能 fetch 其他分支。因此，一般情况下不推荐使用 `--depth 1`。

### 忽略文件（夹）

在仓库下新建 `.gitignore`，输入你需要忽略的文件或文件夹，以换行隔开。

`!` 开头的表示反选，即“不要忽略”。
:::warning
开发时请务必将你的无关文件添加进 `.gitignore`。
:::
注意其语法与 linux 文件系统类似，`/` 开头的为根目录，别搞错了。

#### 全局忽略

`git config --global core.excludesfile <ignore_file>` 可以配置一个全局 ignore，假如忘记添加 `.gitignore`，全局命中也能避免上传无关内容。

### 自动化脚本

这个其实是 linux bash 的相关内容，跟 git 没啥关系。不过在 Windows 进行开发、第一次接触脚本的用户还是可以看看。

新建 `xxx.sh`，输入每行一个指令，双击运行即可，本质是 bash 脚本，使用 `git-bash.exe` 执行了。

- 脚本执行完成后将自动关闭窗口。若需使之不自动关闭，请添加 `exec /bin/bash` 指令至脚本末尾。

### 设置

在前面的章节中已经用到了 `git config`。git 的配置分为仓库配置与全局配置，两者都是类似 toml 格式的文件。`git config xxx` 本质就是添加/修改配置文件中的条目。

```sh
git config --edit # 使用默认编辑器打开 local config 文件
git config --global --edit # 相对的，打开 global 文件
git config alias.p 'pull origin code'  # 向 alias.p 内写入值（添加命令别名）
```

前面也说过了，Git 的配置是大小写不敏感的，这里再提一次。

## 进阶

### 提交

- 撤销上次 commit：`git reset --soft HEAD~1`，其中 `--soft` 表示保留代码与 `git add` 的暂存区。
- 修改上次 commit 代码内容：`git commit --amend`。
- 仅修改 commit message：`git commit --amend --no-edit`。
- 还有比较常用的，回到上一个 commit 的状态，去除所有多余文件和改动：`git reset --hard HEAD && git clean -f -d`。前半句是恢复所有 tracked 的文件，后半句则是清理 untracked 的文件。

### 远程

```sh
git remote -v                 # 查看 remote url
git remote show <name>        # 查看远程仓库的当前状态（会发起网络请求）
git remote rm <remote name>   # 删除远程名字
git fetch origin <branch>     # 拉取远程
```

### tag

branch 会随着开发而移动；tag 不会自动移动，代表一个提交树上的“锚点”。

与 branch 有本地和远程之分，tag 也有本地与远程。

- 可以通过 `git push origin :refs/tags/TAGNAME` 删除远程的 tag。

#### Github release 和 tag 是啥关系

这两者不是一个概念；tag 是一个一般不动的标签，release 特指发布新版本；在实现上，每一个 Github release 会关联一个 tag，但是 tag 并不一定要有对应的 release。

Github 上，手动新建 release 会让你关联一个 tag 或者新建一个 tag。如果删除了一个 release 关联的 tag 并推送这个删除事件到远端，此时 release 信息会被保留，状态更改为 draft。

### 仓库查询

- 查看仓库内文件：`git ls-files`
- 查看仓库状态：`git status`
- 查看仓库提交记录：`git log`
  - 以树状图显示：`git log --graph --oneline --all`，很有用，特别是在服务器上。
- 查询 commit 详细信息：`git show --stat [commit]`；`[commit]` 留空则查询最近一次 commit 的信息

### 分支

```sh
git branch -a                    # 查看分支
git branch <new_branch_name>     # 新建分支
git switch <branch_name>         # 切换到分支
git checkout -b <branch_name>    # 新建并切换到分支，trick
git branch -m <old_name> <new_name> # 重命名分支
git branch --delete <branch_name>   # 删除分支
git push origin -d <branch_name> # 删除远程分支
```

- （疑难解答[^7]：_fatal: refusing to merge unrelated histories_）
- （疑难解答[^8]：_unable to delete 'origin/main': remote ref does not exist_）
- （疑难解答[^10]：`git push origin -d master` 时 github 拒绝删除分支）

[^7]: 当本地与远程交集为空时会出现此情况。解法：`git pull origin main --allow-unrelated-histories`

[^8]: 当远程不存在分支而本地存在分支时会出现此情况。执行 `git fetch --prune`。([ref](https://stackoverflow.com/questions/35941566/git-says-remote-ref-does-not-exist-when-i-delete-remote-branch))

[^10]: 这种情况一般是 Github 的默认分支保护机制。进入 repo _Settings_，将默认分支改为其他分支即可。

### 协作与解决冲突

1. 开启 histogram，减少冲突概率。
2. 如果线性分支并且有 squash，使用 rebase，保持提交树易读性。如果提交比较混乱，使用 merge，只需要解决一次冲突。

### 操作文件

```sh
git rm --cached filename.xxx -r  # --cached 指仅删除仓库内文件，不删除本地文件；-r 为递归
# 也可以用来删除被添加到暂存区 (git add) 的文件
git checkout [commit_hash] -- <path/to/file>  # 从某个 HEAD 指针恢复文件，注意空格
```

### 暂存变更

`git stash` 可以帮助你保存当前代码，本质上 stash 是一种特殊的 commit。虽然我用了“暂存”这个词，但是与 git add 添加进的“暂存区”完全是两个东西。

```sh
git stash                        # 临时保存代码（仅限于 tracked）
git stash pop                    # 恢复之前 stash 的代码（如果恢复成功，则这个 stash 的节点会被删除）
git stash drop                   # 强行删除最近 stash 的代码（不恢复到工作区）
git stash apply --index          # 恢复之前 stash 的代码，并且不删除 stash 节点
git stash push -u                # 将当前的 untracked 文件也加入 stash
git stash push -m "xxx"          # 临时保存代码，带注释
git stash push --keep-index      # 将当前状态推到 stash，并且保留暂存区的内容
```

当然也可以使用 `git fetch && git merge`。

### diff and patch

除了同步仓库，我们也可以将变更导出到文件（patch），并且在另一个设备上恢复这个变更。git diff 的输出就包含了变更，将其重定向到文件就是一个 patch。

```sh
git diff --staged > 1.patch      # 仅暂存区的变更
git diff > 1.patch               # 非暂存区的变更
git diff HEAD > 1.patch          # 工作区的变更（= 暂存区 + 非暂存区）
git apply 1.patch                # 应用 patch
# 一些其他小众指令
git diff HEAD --shortstat        # 快速展示当前变更
```

### 彻底删除提交

在[深入](#深入)中有提到，一旦 commit 过后，此次修改就不会消失。那么如果我无论如何就是想要让此次修改消失呢？([src](https://www.cnblogs.com/my_life/articles/16141241.html))

```sh
git reflog expire --expire-unreachable=0 --all
git gc --prune=0
```

### submodule

若想在 git 仓库内包含子仓库，需要将子仓库转换为 submodule。submodule 本质上是一个 symbol link，指向一个本地或网络仓库位置。

- 创建：`git submodule add <1> <2>`，添加一个现有仓库 `1` 到 位置 `2`。`1` 可以是本地位置或网络位置，而 `2` 一般是本仓库下的相对路径。
- 拉取：
  - 使用 clone 无法直接拉取 submodule，需要添加 `--recursive`。
  - 对于 pull 或者已经拉取的仓库，单独拉取 submodule，需要 `git submodule update --init --recursive` ([ref](https://stackoverflow.com/questions/1030169/))
- 更新：git 默认会使用 `.git/config` 里的 url 去拉取 submodule。如果你修改了 `.gitmodules` 的内容，必须用 `git submodule sync --recursive` 将内容同步到 `.git/config` 后，再执行 `git submodule update ...`。

### git hooks

在执行某些 git 命令前/后触发的脚本，通常用于自动化。遵循 shebang 的脚本均可，一般 bash 会比较多。

你可以直接将脚本写在 local 的 `.git/hooks` 对应文件里，也可以用 `core.hooksPath` 指定一个全局的 hooks 路径，。

注意：如果指定了全局 hook 路径，则 local 的 hook 脚本将不生效！一个解决方法是在全局 hook 里调用 local hook 脚本：

```bash
#!/bin/sh
# 执行当前仓库局部的 pre-commit
LOCAL_HOOK=".git/hooks/pre-commit"

if [ -f "$LOCAL_HOOK" ] && [ -x "$LOCAL_HOOK" ]; then
    "$LOCAL_HOOK" "$@"
    exit $?
fi
exit 0
```

## 深入

> 这里是原创内容，是我个人摸索/结合其他文章得出的、对提交树的理解。可能有误，需要自行辨认。

git 构成的结构可以看成一颗**提交树**。（实际上是 DAG，有向无环图）

git 的一个重要概念是 `HEAD`。`HEAD` （理解为指针）指向你当前所在的节点。

每次提交（包括 `git stash`）相当于在提交树上创造一个 `HEAD` 的子节点。只要有过 commit，它就不会消失。后文中默认 `节点` == `提交`。

每个 branch 也是指针，指向某个节点。后文中默认 `分支` --> `指针`。（but `指针` !== `分支`）

_remote branch_ (ex. `origin/main`) 和 _local branch_ (ex. `main`) 可以看成是不同的 branch。`git push` 就可以看成让 `origin/main` 指向 `main` 的过程（当然还有同步）。

### 畅游 git 提交树

每个节点的 hash 值是 40 位的，但是可以用（最短）前 4 位来代替，当然也可以用一个指针的名字来代替。

`git checkout <hash>` 可以让 `HEAD` 指向任意节点。如果没有任何分支指向 `HEAD` 同一节点，则进入 `HEAD detached` 模式。

`git checkout <branch_name>`（新版本 git 建议用 `switch` 代替 `checkout` 承载的 branch 功能）会退出 `HEAD detached` 模式，并将 `HEAD` 附着到分支指针上。

而 `git reset --hard <hash>` 则更进一步，若当前并非 `HEAD detached` 模式（即 `HEAD` 依附于一个分支），则在将 `HEAD` 指向节点的同时，也会让分支跟随着指向 `HEAD`。

- `--hard` 表示强制恢复节点处的文件（不删除未追踪文件），请确保当前没有 Uncommited Changes，否则。。。
- 还有其他让分支指向其他节点的方法：
  - 可以用 `git branch -f <branch> <point_to>`。这个分支不能是 `HEAD` 依附的分支。
  - 可以用 `git merge --ff-only <point_to>`。将当前 `HEAD` 依附的分支指向任意代子节点。
    - 不加 `--ff-only` 则没有子节点的限制，进化为合并操作。
  - （疑难解答[^9]：无法强制更新被工作区...所使用的分支）

[^9]: 我的这个例子是没有退出变基造成的。需要 `git rebase --quit`。

这样我们已经可以操作任意指针指向任意节点了。

还有一个小技巧，可以用 `-` 指代上次移动前的分支 / commit，对于临时切出去再回来的时候比较好用。

`git rebase -i`（即 `--interactive`，交互式）可以对提交树进行任意操作，例如：任意编辑注释，更改提交顺序，删除（`drop`）或合并（`squash`）节点等。需要使用编辑器[^6]。

`git merge ...` 创建一个节点，作为两个 branch 共同的子节点，并将两个 branch 都指向它。此时提交树已失去树结构，退化为 DAG。

默认情况下，不在 _根节点_ 和 _任意指针_ 连线路径上的节点会被隐藏，`git log -a` 是看不到的。可以用 `git reflog` 查看 hash 值。

### 任意组合提交树

现在我们已经不满足于 **畅游** 了，我们需要更进一步：将提交树改为我们想要的任意形状（）

`git cherry-pick <...nodes>` 将 `<...nodes>` 复制以后，按顺序接在 `HEAD` 的下方，成为 `HEAD` 的子链。

`git rebase <to> <from>` 会稍微复杂一点。首先 rebase 找到 `<to>` 和 `<from>` 的最近公共祖先，记为 `<pa>`，然后复制 `<pa>` 到 `<from>` 这条链（不包括 `<pa>` 自身），将其接到 `<to>` 上。

注意，这些命令都**不会改变**已存在的节点，如果遇到需要移动的情况，则会复制成不同节点。原先节点被隐藏，但我们仍然可以通过 hash 值移动到其所在位置。

## 其他技巧

### 打包仓库

虽然 git 一般都通过 git push、git pull 进行同步，但是对于一次性打包代码 + 不要把 `.gitignore` 里的文件打包进来的场合，使用 git archive 是最简单的。`git archive HEAD -o uno.zip` 可以直接将所有代码文件打包为 zip，便于发送等。

### 减少 rebase 冲突

git rebase 远没有想象中的智能。如果你认为本次 rebase 一定不会有问题，或者在 rebase 中有**优先保证某一个分支不变**的需求，可以使用 `-X ours` 或 `-X theirs` arg。可以将 -X 理解为“以某一方为主”，`ours` 指代 base 分支，`theirs` 指代你的当前分支（也就是 HEAD=theirs; git rebase base），这个语义看似有些反直觉，需要注意一下。

### 提交时间

每一个 commit 都有两个时间戳，一个是 Author Date，一个是 Committer Date。其中 Author Date 一般不会再次改变，但是 Committer Date 经常变，如果你 rebase 了（无论是 move 还是 squash），只要产生了新的 commit，那么 Committer Date 就会变为你更改的那个时刻。

我个人是很不喜欢这种行为的，我希望无论怎么移动怎么吸收，commit 中的时间信息不变。git rebase 提供了一个超长的 arg `--committer-date-is-author-date` 来达到 rebase 时不修改 Committer Date 的目的。然而这个名称又长又不合适，因为它的实际行为是「不改变 Committer Date」，而不是「让 Committer Date 与 Author Date 相同」。并且在 `git pull --rebase` 时就没有任何办法可以阻止其修改 Committer Date 了，实在有点无语。

### 用于备份

#### 使用 cp 方法

有了 `.sh` 脚本后，可以用 `cp -rfu` 将所需文件复制到仓库再提交上传，进行备份。

> -r：递归地复制目录。\
> -f：强制 cp 命令在不提示的情况下覆盖现有文件。\
> -u：仅在目标文件不存在或目标文件比源文件旧时才复制文件。

但是这样也太丑了一点。

#### 软链接方法

cp 方法的一大缺点是无法反映**删除**的变化。这可以通过软链接解决。

但是，git 只会将软链接识别成链接本身，而不是其指向的内容。并且这是无解的。

因此我们只能将文件本体放在 git 仓库内，然后将文件软链接出去在其他地方用。这需要考虑软链接能否被其他应用正常使用。例如我将 galgame 存档链出去，有的游戏能读，有的游戏不能读，还是需要看运气的。

#### git bare repo

后来试了一下 [git bare repo](https://github.com/rodrigofrancisco/dotfiles#backup-technique)。

linux 上倒是挺方便，但估计不能在 windows 下跨盘符使用。

#### [git-sync-backup](https://github.com/lxl66566/git-sync-backup)

我写的一个小玩具，用于将 git 仓库作为备份工具，在不同设备上可以自定义同步行为和本地路径。对于文件可以指定硬链接；对于文件夹就是整体复制。

### fetch 忽略分支

如果有些分支比较大，并且没有必要拉到本地（例如自动构建的 gh-pages 产物等），可以设置 fetch 时忽略这个分支。

```toml
# 编辑 .git/config，在相应 remote 里设置 fetch = ^refs/heads/your_branch
[remote "origin"]
url = git@github.com:lxl66566/lxl66566.github.io.git
fetch = +refs/heads/code:refs/remotes/origin/code
fetch = ^refs/heads/main
```

### 取消转义

git bash 默认会将中文以 `\` 转义的方式显示。要取消，需要：

1. 右键 - Options - Text - Locale，选择 `zh-CN`，字符选择 `UTF-8`。
2. `git config --global core.quotepath false`

### 合并 Pull request

需要手动干预 PR 的场合，[参考 Github - 合并 Pull Request](./github.md#合并-pull-request)

### 修改所有 commit

有时候我们需要对整个 repo 的提交树进行更改。一个例子是不小心提交了大文件，即使你后来立刻删除/revert 了，其仍会存在于仓库的提交记录内。因此遍历 commit 进行操作是有必要的。

下面均以删除文件为例。

::: danger

在修改之前，请务必 commit 未提交的修改！！警钟长鸣！警钟长鸣！这里（20230312）是血的惨痛教训。

:::

1. 查找大文件：
   ```sh
   # 需要在 git bash 或其他类 unix 环境下运行
   git rev-list --objects --all | grep "$(git verify-pack -v .git/objects/pack/*.idx | sort -k 3 -n | tail -15 | awk '{print$1}')"
   # another edition
   # git rev-list --all | xargs -rL1 git ls-tree -r --long | sort -uk3 | sort -rnk4 | head -15
   ```
   其中 `tail [-n]` 为显示的条目数。（疑难解答[^3]：_查找大文件时出现 `Cannot open existing pack file '.git/objects/pack/_.idx'` 错误_）
2. 清理。
   ::: tabs

   @tab filter-repo（推荐）

   [git-filter-repo](https://github.com/newren/git-filter-repo)

   git 官方推荐的清理工具。需要额外安装，并且可能失效。

   windows 下推荐使用 scoop 安装，安装过程详见仓库说明。（疑难解答[^4]：_运行 `git filter-repo` 出现 `name 'git' is not defined` 报错_）

   关于使用方法，2022 年那时候的文档挺烂的，看完根本不知道要咋搞。2026 去看了下发现改善许多了，可以直接看文档。

   ```sh:no-line-numbers
   git filter-repo --invert-paths -f --path "<path/of/file>"
   git filter-repo --invert-paths -f --path-glob '*/*.enc'
   ```

   git-filter-repo 还有一些好用的功能。例如，可以批量在整个提交树里查找并正则替换内容：在仓库外某个临时文件写入以下内容：

   ```
   # 例如
   # 匹配模式:查找内容==>替换内容
   regex:xxx\((.*?)\)==>xxx(\1)
   literal:some_content==>other_content
   ```

   然后 `git filter-repo --replace-text ../replacements.txt --force` 即可。

   @tab bfg-repo-cleaner

   [bfg-repo-cleaner](https://rtyley.github.io/bfg-repo-cleaner/) 是我某天刷 nix store 时看到的，尝试了一下，也能用。

   主要用法就 `--delete-files`, `--delete-folders` 两个。这两个是 match 名字而不是路径。

   bfg-repo-cleaner 是 Java 写的，也有一些 bug，我使用的时候经常能碰上抛出的 Exception。不太喜欢。

   @tab filter-branch

   [ref](https://harttle.land/2016/03/22/purge-large-files-in-gitrepo.html)

   不太推荐这种方式，比较慢（真的）。好处是无需安装，并且一定可用。

   ```sh
   git filter-branch -f --prune-empty --index-filter 'git rm -rf --cached --ignore-unmatch <path/of/file>' --tag-name-filter cat -- --all
   # another edition:
   # git filter-branch --tree-filter "rm -f <path/of/file>" -- --all
   ```

   :::

3. 清理完成后请使用 `git gc --prune=now` 进行碎片收集，上传时需要 `git push -f` 强制覆盖。

[^3]: 说明该项目并未触发 git 的 packfile 机制，无需删除大文件。若仍需查找，可以使用 `# another edition` 后的语句。

[^4]: 根据[这里](https://github.com/newren/git-filter-repo/issues/360)的描述做就行了。

### 大文件上传

> 此处暂不讨论 git-lfs.<br/>
> Github 对单次上传限制为 2G，在我看来是个非常脑瘫的举措。

首先，若有大文件，最该考虑的是 `git-lfs`。具有先见之明的做法可以极大减少后期维护的成本。

其次，我在网上找到了[这些资料](https://gist.github.com/banyudu/b5bac69767f49073e09985d82128e713)，但其中提到的 Stackoverflow 的[脚本](https://stackoverflow.com/questions/15125862/github-remote-push-pack-size-exceeded/51468389#51468389)并不能很好地运行。因此我根据上述原理支撑，自己写了一个脚本。适用于文件总体过大但每个 commit 都不超出大小限制的情况。

1. 导出所有 commit hash 并翻转使最早的 commit 被最先提交。
   ```sh
   git log --pretty=format:"%H" > temp.txt
   tac temp.txt > log_hash.txt
   ```
   注意，`tac` 反转可能会出现第一行与第二行换行缺失问题，请手动添加换行。
2. 分 commit 上传
   ```sh
   while IFS= read -r hash; do
   echo "pushing $hash"
   git push origin $hash:refs/heads/master -f
   done < log_hash.txt
   exec /bin/bash
   ```
   关于分支与是否加 `-f` 需要根据情况判断。

### reflog 查找

我曾经遇到过文件丢失的情况，这个文件理论上应该永远是 Uncommited changes，不需要被提交。于是在某次 git 操作时文件丢失了。

但是我记得我曾经有将此文件误提交的事情，虽然当时就 fixup 了。只要有提交过，文件就会在 reflog 中保留下来。这给了我恢复文件的可能性。

那么要如何知道是哪个 commit 中引入的此文件呢？让 GPT 写一个脚本，稍作修改得到：

```bash
for reflogEntry in $(git reflog | grep commit | awk '{print $1}'); do
   git show $reflogEntry -- $@
   if [ $? -eq 0 ]; then
      echo "Found in commit $reflogEntry"
   fi
done
```

然后就可以 `bash test.sh <file>` 了。

### 签名

一般情况下，git 提交都是不需要签名的。但是面对大项目的协同开发，有时没办法，如果不签名，CI 都过不去。因此学习如何签名也是有必要的。

```sh
gpg --generate-key   # 然后填写与 git 提交一样的名字与邮箱。
gpg --list-secret-keys --keyid-format=long   # 寻找私钥 ID 并复制
gpg --armor --export 83D******** # 打印公钥，上传到 Github
git config commit.gpgsign true   # 设置该仓库 commit 时自动签名
```

如果需要对已存在的 commit 签名，可以 `git rebase -i HEAD`，然后将其中的 `noop`(_no operation_) 改为 `exec git commit --amend --no-edit -S` 即可。

### 统计 git 分支大小

用 gpt 写了个。

```sh
# 假设已 checkout 到此分支
git ls-files | xargs -n1 du -h | awk '{print $1}' | paste -sd+ - | bc
```

可能需要安装 `bc`（`pacman -S bc`）。统计结果理论以 K 为单位。

### 批量修改 committer 和 signoff

重新 git config --local user.name 和 user.email 后，执行

`git rebase -i HEAD~N --exec 'git commit --amend --reset-author --signoff -m "$(git log -1 --pretty=%B | grep -v "Signed-off-by")"'`

### sparse-checkout

sparse-checkout 是 git 的一个 feature，本质上就是 checkout 白名单，在 checkout 时可以只改变工作区的某些目录。

sparse-checkout 有两种模式，默认的是 no-cone，可以使用跟 `.gitignore` 一样的语法进行比较复杂的白名单筛选目录，但是性能较低；而新的 cone 模式只通过前缀筛选目录，性能高，代价是损失了一些灵活性。

sparse-checkout 本质上是白名单。如果你的需求是黑名单，sparse-checkout 可能不太适合，因为黑名单只能工作在 no-cone 下，会影响性能。

```sh
git sparse-checkout init --cone           # cone 模式初始化
git sparse-checkout init --no-cone        # no-cone 模式初始化
git sparse-checkout set "/*" "!/docs"     # 设置筛选列表 (会覆盖之前设的内容) (例子为 no-cone 语法)
git sparse-checkout add docs/             # 为筛选列表添加元素
```

sparse-checkout 只影响工作区，不影响 `.git` 仓库本身，也就是仓库大小和 fetch 时拉取的数据都不会改变。

### git worktree

worktree 是方便并行开发的 git 功能。传统的多 branch 虽然允许开许多需求进行开发与合并，但是实际的代码文件在磁盘上只会有一份，因此不同的需求无法同时对工作区的文件进行更改。

worktree 允许磁盘上的不同位置存在多份代码，每个位置可以拥有自己的工作区、暂存区和 HEAD；而 git 仓库的 blob, tree, commit, config, hooks 在这些位置里共享。

```sh
git worktree add ../branch_name
git worktree remove ../branch_name
```

AI agent 时代，worktree 被发扬光大，多个 agent 可以同时在一个仓库里工作，而互相之间不会干扰。

### 自动更新工作区

我们可以使用 ssh 的本地路径作为 git remote，例如 `git remote set-url origin myhost:/root/programs/123`。这样 push 的时候可以 push 到远端 ssh 机器上的 git 仓库。我在一些环境下不好访问 Github，因此使用我的 server 作为中转，同时我的 server 也是一个开发机，跑 bench 的时候可以转移到 server 上开发。

但是 push 到 remote 之后默认只会修改 .git 仓库的指针，不会修改工作区的文件，因此每次 push 之后还要记得登到 ssh 机器上重置一下工作区。有一个方法可以在 push 时直接更新工作区到 HEAD：`git config receive.denyCurrentBranch updateInstead`

## 奇技淫巧

### 自动化 squash

最初目的是不要让 Github Actions 的每日 commit 过多（），于是想自动将所有 Github Actions 的 commits 压在一起。而 CI 流程让我无法手动 squash。话不多说，直接上脚本：

```sh
git commit -a --fixup HEAD
GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash HEAD~2
```

首先 `commit -a` 跟踪所有改动并提交，`--fixup HEAD` 表明这是一个对上次 commit 的修正。新的提交会被命名为 `fixup! <last commit message>`。

然后关于 `--autosquash`，[文档](https://git-scm.com/docs/git-rebase#Documentation/git-rebase.txt---autosquash)指出以 `squash! …​` or `fixup! …​` or `amend! …​` 开头的 commit 都会被 squash 进 `…` 对应的 commit。但是这个参数的使用条件被限制死了：

> _move commits that begin with squash!/fixup! ==under -i==_

也就是必需要进入 `--interactive` 环境下才可进行 _autosquash_。在平常这可能不是一个问题，手动在 vim `:q` 即可。但现在需要在全自动条件下执行，又无法绕开 `-i` 条件，那么我们要怎么办呢？

`GIT_SEQUENCE_EDITOR=:` 是绝杀，它重写了环境变量，使 git 无法打开编辑器。这样 _rebase_ 就会被强制结束，问题解决。

总结：

> _Asuka Minato：用 ci 的 repo 为啥要在意提交次数，人家 cn 源的 bot 那次数都没人管_\
> _AbsoluteX：话题结束，鉴定为吃太饱（_

另外我现在使用[改良后的自动化 squash 脚本](./snipets.md#gfixup)。

### 崭新出厂

像我这种喜欢用 Git 备份一切的人，也会用 Git 备份一些经常变化的大二进制文件，代表性仓库是 [backup](https://github.com/lxl66566/backup)。久而久之，Git 仓库会越来越大，因此一段时间以后让 repo “恢复出厂设置” 以减小文件大小是有必要的。（我的备份场景下，并不在乎历史版本追溯）

我之前用的一直是简单粗暴 `rm -rf .git && git init`，但是现在似乎也有了新的思路。

```sh
# 假设仓库已将最新修改 commit 到 main 分支
git checkout -b new                    # 切换临时分支
git branch -D main                     # 删除旧分支
git checkout --orphan main             # 全新分支
git add -A
git commit --signoff -a -m "init"
git push -f                            # 干掉 origin/HEAD 和 origin/main
git branch -D new
git reflog expire --expire=now --all   # 干掉所有引用
git gc --prune=now --aggressive        # gc，删除 blob
```

这样就能得到一个船新的、与之前完全一致的、最小化空间占用的 repo 了。虽然这样做弯弯绕绕，咋一看还不如 `rm -rf .git`；但是这样有一个极大的好处，就是步骤中的 commit 的文件列表和之前的 commit 是一致的，`git push -f` 上传到 Github 时经过比对，实际上不需要上传数据。如果你的仓库大小上了 GB 甚至数十 GB，这一点操作能为你节约不少上传时间和流量。而 git 仓库重建后的上传是需要全量上传的。

## jujutsu

兼容 Git 的另一套版本控制系统，带有不同设计理念与更多高级特性。查看 [jujutsu](./jujutsu.md) 文章了解更多。

用了一阵以后感觉不习惯，跑回 git 了。

## 第三方 Git 小工具

与 cargo 类似，`git xxx` 实际上会在系统里调用名为 `git-xxx` 的可执行文件。这里有一些插件，未给出链接的请自行搜索：

- git-cliff：自动生成 changelog
- git-absorb：将当前更改合并到某个 commit 内。
  - 我不太喜欢它，我选择用我自己的[脚本](./snipets.md#gfixup)。
- git-se：[git-simple-encrypt](https://github.com/lxl66566/git-simple-encrypt)，用于仓库加解密
- [weave](../gossip/userexp.md#weave)：基于 tree-sitter 代码理解的 git merge 辅助工具。确实可以降低 merge 的冲突概率。
- [sem](../gossip/userexp.md#sem)：基于 AST 语义理解的 diff。

## 自建 git 托管

有一些东西，不方便放在托管网站上（即便是 private），例如个人隐私，被 DMCA 的资源，等等。因此可以在 [VPS](../articles/proxy/vps.md) 上自建一个 git 托管解决。

我的需求非常简单，保持同步即可。因此这里也不讲什么 Gitea，直接利用最原始的 ssh([ref](https://www.zzxworld.com/posts/4-ways-to-self-host-git-service))：在 VPS 上建一个 bare repo 就结束了！之后上传只要指定 host 和路径就行了。

```sh
git push <host>:<path>/<name>.git
```

## external

1. [How different are different diff algorithms in Git?](https://link.springer.com/article/10.1007/s10664-019-09772-z)
2. [Commits are snapshots, not diffs](https://github.blog/2020-12-17-commits-are-snapshots-not-diffs/)
3. file structure [inside .git](https://wizardzines.com/comics/inside-git/)
4. [深入探討 Git 中的 Unreachable (無法到達的) 物件與清理方法](https://blog.miniasp.com/post/2024/06/18/How-to-Remove-Git-Unreachable-Objects)
5. [一文讲透 Git 底层数据结构和原理](https://www.jiqizhixin.com/articles/2020-05-20-3)
6. [Get up to speed with partial clone and shallow clone](https://github.blog/open-source/git/get-up-to-speed-with-partial-clone-and-shallow-clone/)
7. [How Core Git Developers Configure Git](https://blog.gitbutler.com/how-git-core-devs-configure-git/)，但是，在抄配置的时候一定要搞清楚每一项的含义！！！[坑](https://t.me/withabsolutex/2576)
8. [Improve Git monorepo performance with a file system monitor](https://github.blog/engineering/infrastructure/improve-git-monorepo-performance-with-a-file-system-monitor/)
