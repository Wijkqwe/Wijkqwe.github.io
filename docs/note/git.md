# git

- [git 官方文档](https://git-scm.com/about)

## terminology

### tree
folder

### blob
file

## history model
directed acyclic graph

## submodule

> 一些项目使用文本记录子模块的哈希, 从而规避一些问题.

## data structure

### git's on disk data store
content address store where objects are addressed by their hash
```
type blob = array<byte>
type tree = map<string, tree | blob>
type commit = struct {
	parents array<commit>
	author string
	message string
	snapshot tree
}
type object = blob | tree | commit
objects = map<string, object>

def store(O)
	id = sha1(O) // hash
	objects[id] = O

def load(id)
	return objects[id]
```
```
references = map<string string>
```

## command

- [cheat sheet](https://git-scm.com/cheat-sheet)
- [git commands](https://git-scm.com/docs/git#_git_commands)

### 查

#### 帮助

- `git help`: 

#### 提交

- `git show [commit]`: 查看特定提交
	- `--name-only`: 仅列出修改了哪些文件
	- `[commit] -- [file]`: 特定提交的特定文件
- `git log`: 查看历史提交
	- `-- [filepath]`: 查看该文件有关commit
	- `--abbrev-commit`: 显示短哈希
    - `--author="<name>"`: 列出特定作者的提交, 支持正则.
	- `--decorate`: 在提交信息旁显示分支、标签等引用信息
    - `--grep=<pattern>`: 列出提交信息中包含特定内容的提交.
	- `--merges <特定分支>`: 仅显示发生合并操作的提交
    - `--numstat`: 查看统计情况, 分别列出新增和删除的行数.
	- `--oneline`: more compact representation
		等价于`--pretty=oneline --abbrev-commit`
	- `--pretty=<format> / format:"<自定义格式>"`: 设置输出格式。
	    - `<format>` 有一些内置格式: 
		    - oneline
		    - full
		    - ...
		- 同时，可以通过占位符和颜色自定义`format`的样式。
	- `--simplify-by-decoration`: 只显示有分支/标签引用的提交，隐藏那些没有分支变化的提交。
	- `--stat`: 查看统计情况
- `git blame <file>`: 逐行查看每行代码的最后修改的提交(时间, 编辑者).
    - `-L <start>[,<end>]`: 从 start 行开始, 到 end 行结束. 若 end 为空则到最后一行.
- `git rev-list --count <branch>`: 查看某分支的提交数.
    - `<branch>` = `HEAD` 时为当前分支.

#### 状态

- `git status`:查看git仓库当前状态
	- `-s`: 简洁信息
	- `-u`: 详细信息

#### 更改

- `git diff`: 查看所有未暂存(未`add`)文件的修改
	- `--staged`: 查看所有已暂存(未`commit`)文件的修改
	- `--stat`: 查看统计情况
	- `[file]`: 查看特定文件的修改
    - `<commitA> <commitB> -- <file>`: 比较两次提交中某个文件.

#### 分支

- `git branch`: 列出本地分支
    - `-a`: 包括远程分支
    - `-v`: 更多分支(不包括远程分支)
    - `-vv`: show extra information
    - `--merged`: 已合并到当前分支的分支
    - `--no-merged`: 未合并到当前分支的分支

#### 对象

- `git ls-files`: 列出所有被跟踪的文件.
    - `[dir]`: 列出指定目录下被跟踪的文件.
    - `--stage`: 查看索引中的文件及其对象哈希.

#### 远程

- `git remote`:
    - `-v`:

#### 子模块

- `git submodule status`:

#### stash

- `git stash list`: 列出所有 stash.
- `git stash show [stash@{n}]`: 查看 stash 内容, 默认 0.

### 改

#### 提交

- `git commit --amend [-m ""]`: 将暂存区内容追加到最近一次提交.
    - `--amend --no-edit`: 不修改提交信息.
    - `--amend --reset-author`: 修改最近一次提交的作者信息.
- `git store <path>`: 恢复未暂存(未`add`)的文件.
    `--staged`:  从暂存区中恢复, 工作区修改保留.
- 拆分提交.
    1. `git rebase` `e`: 停留在对应的哈希.
    1. `git reset HEAD^`: 撤销提交并保留更改.
    1. "分别提交".
    1. `git rebase --continue`: 继续.

#### 远程

- `git remote rename <name> <new-name>`: 修改名称.
- `git remote set-url <name> <url>`: 修改 URL.

#### 分支

- `git branch -m [<旧分支名>] <新分支名>`: 重命名.
- `git branch -f <父分支> <子分支>`: 将<父分支>移动到<子分支>的位置.
  需要当前不在<父分支>上.
- `git merge --ff-only <子分支>`: 将当前分支快进到子分支上.

### 删

#### 远程

- `git remote remove <name>`:

#### 分支

- `gb -d <branch>`: 删除已合并分支.
- `gb -D <branch>`: 删除未合并分支.
- `gp <remote> --delete <branch>`: 删除远程分支.

#### 索引

- `git rm --cached <file>`: 从 git 跟踪里删掉文件, 本地文件不变.
    - `-r <dir>`: 递归删除目录.
      > 可以直接 `git rm -r --cached .` 清空当前仓库索引.

#### stash

- `git stash clear`: 清空 stash.
- `git stash drop [stash@{0}]`: 删除指定 stash, 默认 0.

### 增

#### 更改

- `git add <path>`: 暂存.
    - `-p / --patch`: 交互式提交, 依次处理每一个修改块.

#### 分支

- `gck -b <branch>`: 新建分支并切换到该分支. 工作区更改保留.

#### 仓库

- `git clone <url> [path]`: 

#### 子模块

- `git submodule update --init --recursive`: 子模块初始化.

---

### 提交

- `git commit`
    - `--amend`: 打开编辑器修改最近一次提交的信息
    - `--amend -m ""`: 直接指定最近一次提交的信息
- `git stash`: 临时保存未提交的修改.
    - `git stash pop`
- `git bisect`: 通过二分查找定位引入 bug 的具体提交.
- `git rebase`: 压缩提交，压缩后需强制推送
    - `HEAD~n`: 从`HEAD`开始的n个提交
    - `-i`: 交互式
    - `--abort`: 放弃正在进行的操作

### 初始化

- `git init`

### 对象库

- `git cat-file`:
    - `-P <hash>`: print out the content

### branch and merge

#### `git branch`

- `--set-upstream-to=<branch>`:
- `-m [<旧分支名>] <新分支名>`: 重命名.

#### `git checkout`

- `git checkout <hash/reference>`: move the head pointer
- `git checkout <file>`: abanden change, throw away the change and back to the HEAD
- `-b`: create a new branch and checkout in it
- `--orphan`: create a new branch without a commit.

#### `git merge`

可以直接将远程分支合并到本地分支。

- `--abort`: back to
- `--continue`: after deal with merge conflect file and add them, continue merge

##### `git mergetool`

#### list branches
- `git branch`: 列出本地分支
- `git branch -a`: 包括远程分支
- `git branch -vv`: show extra information
- `git branch --merged`: 已合并到当前分支的分支
- `git branch --no-merged`: 未合并到当前分支的分支

#### create branch
- `git branch <new-branch-name>`: 基于当前分支创建新分支
- `git branch <new-branch-name> <commit-hash>`: 基于特定分支创建新分支
- `git checkout -b <new-branch-name>`: 创建并切换到新分支
- `git checkout -b <new-branch-name> <commit-hash>`: 基于特定分支创建并切换到新分支
- `git switch -c <new-branch-name>`: 创建并切换到新分支

#### 切换分支
- `git checkout <branch-name>`: 切换到已有分支
- `git checkout -b <new-branch-name> <commit-hash>`: 基于特定分支创建并切换到新分支
- `git switch <branch-name>`: 切换到已有分支
- `git checkout -`: 切换到上一分支

#### 删除分支
- `git branch -d <branch-name>`: 删除已合并分支
- `git branch -D <branch-name>`: 强制删除分支（即使未合并）
- `git push origin --delete <remote-branch-name>`: 删除远程分支

### remote

#### `git remote`

- `add <name> <url>`:
- `rename <name> <new-name>`:
- `remove <name>`: 删除

#### `git push`

```bash
git pull <remote> <local branch>[:<remote branch>]
```

- `--tags`: 推送全部tag信息
- `-u`: 记录远程分支的默认值
- `--force`: 强制推送
- `--force-with-lease`: 更安全地强制推送

#### `git fetch`
```bash
git fetch <远程主机名> [<分支名>]
```

#### `git pull`

equal `git fetch, git merge`.
```bash
git pull <远程主机> <远程分支>[:<本地分支>]
```

#### `git clone`

```bash
git clone <url> [folder name]
```

- `-b <分支名>`: 克隆特定分支
- `--bare`: 仅克隆裸仓库，可从裸仓库克隆完整工作目录
- `--shallow`: without history
- `--recursive`: 克隆包含子模块（submodule）的仓库时，自动初始化并更新全部子模块，一次性获得完整项目代码。
- `--depth <N>`: 保留最近 N 次提交.

### config

#### `git config`

### stash

- `git stash`: 将工作区修改打包为一个提交压入栈.
- `git stash pop`: 出栈.
- `git stash drop`: 冲突时 pop 不会自动删除 stash, 需手动清理.

### tag

#### `git tag <tag_name> [<版本号>]`

- `-a <tag_name>`: 添加
- `-m <说明>`
- `-d <tag_name>`: 删除

#### `git push --tags`

推送全部tag信息

## shell integration

