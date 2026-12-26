# Shell

优先级: keyword > alias > func > command(builtin) > command.

## command

### `alias`

> [unalias](#unalias)

- `alias`: 列出已定义的别名.
- `alias <别名>`: 查看其定义.
- `alias <别名>=<cmd>`: 定义别名.

### `awk`

按行读取文本 -> 按分隔符拆成字段 -> 对每行执行模式-动作.

```shell
awk '[模式] { [动作] }' ...
```

- 模式(pattern): 决定哪些行需要处理, 可以省略.
- 动作(action): 对匹配的行执行什么操作, 写在 `{}` 中.

如果不写模式, 则对每一行都执行动作; 如果不写动作, 则默认输出匹配的行.

#### 变量

- `-v <var>=<value>`: 在执行前给变量赋值, 可在 `BEGIN` 块和动作中直接使用.

内置变量:

- `$0`: 整行.
- `$1`,`$2`...: 第 n 个字段.
- `NF`: 当前行被分隔符切分后共多少字段. `$NF` 是最后一个字段.

### `bg`

make suspended process continued in background
```bash
bg %1
```
"%" is referring to the fact that I want to refer to the specific process

> [fg](#fg) | [jobs](#jobs)

### `c++filt`

将 C++ 修饰名(mangled name)还原为可读的函数签名, 属于 binutils.

```sh
c++filt _Z3fooi
#: foo(int)

nm a.out | c++filt
```
### `chgrp`

`chgrp [opt] <group> <file/dir>`

### `column`
- `-t`: 

### `curl`

- `-I`: 查看状态码.
- `-L`:
- `-O [path]`: 下载文件, 保留原始文件名.
- `-o [new name] [path]`: 下载并重命名文件.

### `diff`

```bash
diff [选项] 文件1 文件2
```
- `-c`: 显示上下文，默认3行
- `-u`: 统一格式（git使用的格式），更紧凑

```bash
diff <(ls qwe) <(ls asd)
```

### `du`

- `-d N`/`--max-depth=N`: 限制层级.
- `-h`: human avaible
- `-s`: summary, 仅总计. 功能上等同于 `-d 0`.

### `echo`

> 不同 shell 的处理可能不同.

- `-e`: 允许解析转义字符.

### `env`

列出环境变量.

### `fg`

> [bg](#bg) | [jobs](#jobs)

### `file`

给出文件基本类型信息.

```sh
#: 可查看库是否包含调试信息
file <>.so
```

### `find`

```bash
find . -name src -type d
find . -path '**/test/*.py' -type f
find . -mtime -1
find . -name "*.tmp" -exec rm {} \;
```

- `-name <name>`: 按名称匹配.
- `-iname <name>`: 忽略名称大小写.
- `-path <path>`: 按路径匹配.
- `-ipath <path>`: 忽略路径大小写.
- `-maxdepth n`: 全局选项，最多递归n层

### `getent`

- `getent group`: 查看所有组信息.
    - `<group>`: 查看指定组.

### `grep`

- `-r` / `--recursive`: 递归
- `-n` / `--line-number`: 显示行号.
- `-l`: 仅显示路径，不显示行号和内容
- `-L [string]`: 检索不包含 string 的文件
- `-i`: 不区分大小写.
- `--color=auto`: 显示颜色.

### `groups`

查看当前用户所在组.

- `groups <user>`: 查看指定用户.

### `history`

### `ip`

- `ip addr`: 列出 IP 地址.

### `jobs`

> [bg](#bg) | [fg](#fg)

### `kill`
kill jobs.
allow to send any sort of Unix signal
```bash
kill -STOP %1
```

### `less`

- <kbd>ctrl</kbd>+<kbd>u</kbd> scroll up
- <kbd>ctrl</kbd>+<kbd>d</kbd> scroll down
- <kbd>q</kbd> quit

### `ln`

```
ln [目标路径] [链接路径]
```

- `-s`: 创建软链接
- `-f`: 强制执行，如果目标位置已存在同名链接，会直接覆盖，无需手动删除旧链接

### `ls`

- `-F`: 根据类型在文件末尾添加标识符.
- `--ignore="PATTERN"`: 使用通配符隐藏特定文件名的文件.

### `more`

- <kbd>space</kbd>: 下一屏
- <kbd>enter</kbd>: 下一行
- <kbd>b</kbd>: 前一屏
- <kbd>q</kbd>: 退出

### `printf`

> 由 POSIX 标准定义, 行为高度一致.

### `pwd`
echo current location

### `readlink`

```bash
man readlink
readlink [option] <file>
```

- `-f`: 输出文件绝对路径.

### `realpath`

输出文件绝对路径.

```bash
man realpath
realpath [option] <file>
```

### `setfacl`

需安装包 `acl`.

`setfacl [opt] [ACL rule] <file/dir>`

- `[ACL rule]`: `[type][:name][:right]`
    - `[type]`: u / g
    - `[:right]`: rwx

### `sh`

- `-c <str>`: 将 str 当作命令而非脚本路径.

### systemd

#### `systemd-detect-virt`

systemd 套件中的一个命令行工具, 用于检测当前系统是否运行在虚拟化环境中, 并识别具体的虚拟化技术类型.

### `tar`

- `-f <file>`: 指定文件.
- `-t`: 列出内容.
- `-v`: 详细信息.
- `-x`: 解包.
- `-z`: 通过 gzip 解压缩(处理 `.gz`).
- `-C <path>`: 指定解压目录.

### `test`

POSIX 标准的条件求值命令. shell 脚本中做条件判断的底层命令.
`[ ]` 和 `[[ ]]` 本质上都是它的语法糖。

```sh
test ...
[ ... ]
```

- `-d <path>`: 是目录为真.
- `-e <path>`: 文件存在为真.
- `-f <path>`: 是文件为真.
- `-n <str>`: 字符串非空为真.
- `-z <str>`: 字符串为空为真.


### `tee`
takes its input and writes it to a file, but also to standard out.

### `touch`
create an empty file or change timestamps of file

### `umask`

设置新建文件/目录的默认权限掩码. 实际权限 = 默认权限 & ~umask.

- 文件默认权限 `666`, 目录默认权限 `777`.
- `umask`: 查看当前掩码.
- `umask <mask>`: 设置掩码.
    - `022`: 文件 `644`, 目录 `755`.
    - `002`: 文件 `664`, 目录 `775`.
- `-S`: 以符号形式显示/设置, 如 `umask -S` 输出 `u=rwx,g=rx,o=rx`.

### `unalias`

- `-a`: 取消全部 `alias`.

### `unzip`

`unzip <zip>`: 解压到当前目录.

- `-d <dir>`: 解压到指定目录, 不存在则自动创建.
- `-l`: 列出内容不解压.

### `useradd`

添加用户.

- `-d <dir>`: 指定用户登录时的主目录路径(配合 `-m` 使用).
- `-m`: 创建用户主目录, 如果不存在则自动创建, 并从骨架目录(默认 `/etc/skel`)复制初始文件.
  > 创建时内部逻辑会直接设置所有者和所有组, 若没有权限则报错.
- `-M`: 不创建用户主目录, 即使系统配置默认创建.

### `usermod`

```sh
man usermod
```

- `-d <dir> <user>`: 修改用户 `$HOME`.
    - `-d <dir> -m <user>`: 同时将原目录下所有文件复制到目标目录.
- `-G <group1>[,gourp2...] <user>`: 将用户加到组内.
    - `-aG`: 以追加形式添加.

### `visudo`

直接编辑 sudoers 文件.

可通过修改 `EDITOR=<editor>` 设置编辑器.

### `wc`

默认输出格式.

```
行数 词数 字节数
```

### `which`

find command
```bash
which echo
```

### `nohup`
encapsulating whatever command you're executing and ignoring wherever you get a hang up signal

### history substring search

## keyword

### `time`

计时.

多核执行时, user 是所有核上用户态的累加, 可能大于 real.

- `-p`: POSIX 输出格式.

## 特殊参数/符号

### `/dev/null`
is kind of like a special device in Unix system where can write and it will be discarded

### stream

#### `|`

#### `>`
standard output
overwrite

##### 0
```sh
sudo echo "500" > brightness
```
doesnot work, cause `>` was set by shell,
in this case, is run `sudo` with arguments `echo` and `"500"`, and send its output to the file called brightness

##### `2>`

redirecting the standard error

##### `&>`

Redirecting the standard output and error.

#### `<`
standard input
overwrite

#### `>>`
append

#### `<<`
append

##### `<< 'EOF'`

进入 here-document 输入模式, 直到单独一行的 EOF 结束

### `&`
make program running in the background

### `!!`
execute last command

### `;`
Concatenate command in the same line.

### `<(cmd)`

进程替换. 相当于将 `cmd` 的输出变成一个可读文件.
Execute `cmd` and get the output to kind of like a temporary file and it will
give the file handle to the command.
```bash
echo <(echo echo)
```

#### `cmd <() <()`

把两个进程替换的结果作为两个参数传给 cmd. 每个参数都是一个临时文件路径.
```bash
diff <(ls) <(ls)
```

### `#`
as root

### `--`

停止处理后续标志.

Sometimes, you want to pass something that _looks_ like a flag as a
normal argument. For example, imagine you wanted to remove a file
called `-r`. Or you want to run one program "through" another, like
`ssh machine foo`, and you want to pass a flag to the "inner" program
(`foo`). The special argument `--` makes a program _stop_ processing
flags and options (things starting with `-`) in what follows, letting
you pass things that look like flags without them being interpreted
as such: `rm -- -r` or `ssh machine --for-ssh -- foo --for-foo`.after this will

### `_`

占位符.

```sh
sh -c "cmd" _ {}
```

其中 `_` 作为 `$0`, `{}` 作为 `$1`.

### globbing

#### `*`
match any length of characters

#### `?`
match any single character

#### `{}`

```bash
cat qwe.{c,h}
#: equal
cat qwe.c qwe.h

touch pro{1,2}/test{1,2,3}.py
#: equal
touch pro1/test1.py pro1/test2.py pro1/test3.py pro2/test1.py pro2/test2.py pro2/test3.py

touch {a..j}
#: equal
touch a b ... j
```
将一组命令作为一个整体执行, 将整组的标准输出重定向.
```sh
{
  ...
} > /dev/null
```

## 环境变量

`env` / `printenv` 列出当前进程所有环境变量.

### $PATH
follow this to find where command is,

### $SSH_CONNECTION

通过 SSH 登录时, OpenSSH 的 sshd 会设置这个环境变量.

## 命令行快捷键

### 移动

- ctrl+a: 光标移动到行首
- ctrl+e: 光标移动到行尾
- ctrl+左右方向键: 单词间移动

### 删除/剪切

### 查找

- `ctrl`+`r`: 查找命令历史.

## script

### operator

#### logical

- `||`: will execute the left one and if didn't work, then execute the right one
- `&&`: only execute the second part if the first run without errors


#### comparison

- `-eq`: equal
- `-ne`: non equal
- `-le`: less or equal


### variable
use `$`.

- in `""`: was expanded.
- in `''`: just itself.


#### `$*`

- MCD function
	```bash
	mcd() {
		mkdir -p "$1"
		cd "$1"
	}
	```
	`$1` like `argv` in `bash`, 

	to execute this script in bash and load it
	```bash
	source file-name
	```

* `$0` the name of the script
* `$1` through `$9` will be the first through the ninth arguments
* `$?` get error code from the previous command
	* `$? = 0` work success, or `true`
	* `$? = 1` work doesnot, or `false`
* `$_` will get the last argument of the previous command
* `$#` the number of arguments that be giving to the command
* `$$` the process ID of this command that is running
* `$@` will expand to all the arguments 


### `#!`
is the way that the shell will know how to run this program

#### env
use `#!/usr/bin/env python`. 
it's gonna search in that path for python binary and then use that to interpret this file.
that will make this more portable so it can be run in more machine.


### `cd`
use `cd ... || exit`.
if you don't have permissions, or it doesn't exist, that will give a nonzero error command.


### `for`

```bash
for file in "$@"; do
	...
done
```
```sh
for i in I; do ...; done
```

### `[ ... ]`
Equal `test ...`.


#### `[[ ... ]]`
`bash` keyword. Stronger.

### comment

#### `#`

当存在`\`时，优先进行`\`拼接，然后再处理`#`注释。
因此会将该行到结尾都注释。


## tool

### shellcheck

### man

### colorstorm

主题构建工具[github](https://github.com/benbusby/colorstorm).

`colorstorm`: 生成一个随机的深色主题进入编辑.

- `-l`: 生成随机浅色主题.
- `-m`: 生成随机单色主题.
- `-i <path>`: 加载参考图片.
- `-f <path>`: 加载已有主题.

### tldr
neat tool
will have some nice kind of explanatory examples of how you want to use this command

### fd
by default will use regex and will ignore gitfiles.
color-code, have better Unicode support.

### tree

### broot

### ncdu

### lsof

### `rsync`

### stow

批量建立软链接，可用于管理配置文件.
> 不接受包含 `/` 的路径.

- `--dotfiles`: 将 `dot-` 映射为 `.`.
  > stow 2.3.x 及之前该选项存在问题.
- `-n`: 模拟操作，不实际执行
- `-v`: 显示详情

### xdg-utils

Linux 图形化环境工具包.

#### xdg-open

调用系统默认关联的程序去打开.

## job control

```shell
man signal
```

- `jobs` show jobs
- `bg` to continue job
- `fg`

### SIGINT
<kbd>ctrl</kbd>+<kbd>c</kbd>

### SIGKILL
cannot be captureed

### SIGQUIT
<kbd>ctrl</kbd>+<kbd>\\</kbd>

### SIGSTOP
<kbd>ctrl</kbd>+<kbd>z</kbd>

