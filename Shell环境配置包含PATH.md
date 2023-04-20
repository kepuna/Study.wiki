## ✅ Shell环境问题



使用Mac系统的朋友应该比较熟悉`zsh`和`bash`这两个shell。但二者具体有什么区别可能不太了解。本文将从这两个shell入手，对相关概念以及二者区别进行解释。

* zsh：很多人的 mac 中会使用 zsh 而不是 bash，多半因为 ==oh-my-zsh== 这个配置集，它兼容 bash，还有自动补全等好用的功能。
* bash：由 GNU 组织开发，保持了对 sh shell 的兼容性，是**各种 Linux 发行版默认配置的 shell**。
* sh 的全称是 Bourne shell，由 AT&T 公司的 Steve Bourne开发，为了纪念他，就用他的名字命名了。sh 是 UNIX 上的标准 shell，很多 UNIX 版本都配有 sh。**sh 是第一个流行的 shell**。



### 怎么查看自己使用的是哪一个shell？

在现代 Linux 上sh 已被 bash 代替，`/bin/sh`往往是指向`/bin/bash`的符号链接。查看当前 Linux或MacOS 的默认shell: 

```shell
# 输出 shell 环境变量
echo $SHELL

# 查看自己系统安装了哪些shell (mac是在/etc/shells文件记录了系统支持的shell版本)
cat /etc/shells
```



### shell如何配置

shell 在启动时都会去找**配置文件，然后运行它**。你安装的一些脚本，如果**想让它能够全局运行**，就需要在==配置文件==中设置路径。

**有过设置路径后还是不管用？**多半是因为把==配置写在了错误的配置文件里==。

* 应该先使用 `echo $SHELL`，确认自己当前用的是什么shell后，再去编辑它对应的配置文件



### bash和zsh的区别

二者均是shell的一种，zsh能基本完美兼容bash的命令，并且使用起来更加优雅。由于bash或zsh本质上都是解释器，它们所共同服务的是shell语言，因此在命令语法上基本相同，部分兼容性差异可参考：**zsh和bash的兼容性差异**。

* 二者互相切换：

```shell
# 切换bash
chsh -s /bin/bash
# 切换zsh
chsh -s /bin/zsh
# 也可以在终端app的系统偏好设置里手动设置
```

### bash中读取和设置环境变量path

MacOS中，bash shell 下读取配置文件顺序为：

```shell
# 系统级全局配置
/etc/profile
/etc/bashrc
/etc/bashrc_Apple_Terminal

# 当前用户专属配置
~/.bash_profile
~/.bashrc
```

当然`/etc/profile`和`/etc/paths`是系统级别的，系统启动就会读取，**后面几个是当前用户级**的环境变量。是bash shell 打开的时候读取的。

#### 1、全局配置

* `/etc/profile` 全局公有配置，不管是哪个用户登录时都会读取该文件。（⚠️ 建议不要修改这个文件 ）

* `/etc/bashrc` 全局公有配置，bash shell执行时，不管是何种方式，都会读取此文件。（一般在这个文件中添加系统级环境变量）

#### 2、单个用户设置

* `~/.bash_profile  `一般在这个文件中添加用户级环境变量 
* 若bash shell是以login方式执行时，才会读取此文件。该文件仅仅执行一次!
* 它会设置一些环境变量，命令别名

```shell
# vim ~/.bash_profile 修改该文件，可以增加新的PATH

# 设置命令别名
alias ll=’ls -la’
# 设置环境变量
export PATH=/opt/local/bin:/opt/local/sbin:$PATH
```

* `~/.bashrc` 同上

一般环境变量更改后，重启后才生效。如果**想立刻生效**，则可执行下面的语句：`$ source 相应的文件`

如果没特殊说明,设置PATH的语法都为：

```shell
# 中间用冒号隔开
export PATH=$PATH:<PATH1>:<PATH2>...
```

#### 3、各配置文件源码

```shell
`/etc/profile` 下的文件内容
# System-wide .profile for sh(1)
if [ -x /usr/libexec/path_helper ]; then
	eval `/usr/libexec/path_helper -s`
fi

if [ "${BASH-no}" != "no" ]; then
	[ -r /etc/bashrc ] && . /etc/bashrc
fi

# 全局配置，不管是哪个用户，「登录」时都会读取该文件，建议不修改这个文件
# bash首先执行 /etc/profile 脚本
# 执行 /usr/libexec/path_helper -s 命令
# path_helper这个可执行程序，读取目录/etc/paths.d下的文件内容，生成$PATH环境变量
# path_helper这个可执行程序，读取目录/etc/manpaths.d下的文件内容，生成$MANPATH环境变量
# 如果有 /etc/bashrc 脚本，再执行 /etc/bashrc 脚本

`/etc/paths.d` 下的文件内容:
/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/local/bin
/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/bin
/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/appleinternal/bin

`/etc/bashrc` 下的文件内容:
# System-wide .bashrc file for interactive bash(1) shells.
if [ -z "$PS1" ]; then
   return
fi

PS1='\h:\W \u\$ '
# Make bash check its window size after a process completes
shopt -s checkwinsize

[ -r "/etc/bashrc_$TERM_PROGRAM" ] && . "/etc/bashrc_$TERM_PROGRAM"

# 全局配置，「bash shell执行」时，不管是何种方式，都会读取此文件。
# 一般在这个文件中添加系统级环境变量
# bash执行完/etc/profile之后，再执行/etc/bashrc
# 如果 bash shell 没有被打开，直接返回父级shell /etc/profile
# 当bash shell被打开, PS1='\h:\W \u\$ ' 命令行提示符以指定格式在shell中展示
# 打开bash shell 后，在每个命令后检查窗口大小，如果有必要，就更新LINES和COLUMNS的值
# 如果有/etc/bashrc_Apple_Terminal脚本，再执行/etc/bashrc_Apple_Terminal 脚本

`/etc/bashrc_Apple_Terminal`
# bash执行完/etc/bashrc之后，如果有/etc/bashrc_Apple_Terminal，再执行/etc/bashrc_Apple_Terminal 脚本
# /etc/bashrc_Apple_Terminal 脚本执行细节此处略过

```

`~/.bash_profile` 内容

```shell
# .bash_profile file 代码

# Concepts:
#    1) .bashrc is the *non-login* config for bash, run in scripts and after
#        first connection.
#
#    2) .bash_profile is the *login* config for bash, launched upon first
#        connection (in Ubuntu)
#
#    3) .bash_profile imports .bashrc in our script, but not vice versa.
#
#    4) .bashrc imports .bashrc_custom in our script, which can be used to
#        override variables specified here.
#
# When using GNU screen:
#
#    1) .bash_profile is loaded the first time you login, and should be used
#       only for paths and environmental settings

#    2) .bashrc is loaded in each subsequent screen, and should be used for
#       aliases and things like writing to .bash_eternal_history (see below)
#
# Do 'man bashrc' for the long version or see here:
# http://en.wikipedia.org/wiki/Bash#Startup_scripts
#
# When Bash starts, it executes the commands in a variety of different scripts.
#
#   1) When Bash is invoked as an interactive login shell, it first reads
#      and executes commands from the file /etc/profile, if that file
#      exists. After reading that file, it looks for ~/.bash_profile,
#      ~/.bash_login, and ~/.profile, in that order, and reads and executes
#      commands from the first one that exists and is readable.
#
#   2) When a login shell exits, Bash reads and executes commands from the
#      file ~/.bash_logout, if it exists.
#
#   3) When an interactive shell that is not a login shell is started
#      (e.g. a GNU screen session), Bash reads and executes commands from
#      ~/.bashrc, if that file exists. This may be inhibited by using the
#      --norc option. The --rcfile file option will force Bash to read and
#      execute commands from file instead of ~/.bashrc.

## -----------------------
## -- 1) Import .bashrc --
## -----------------------

# Factor out all repeated profile initialization into .bashrc
#  - All non-login shell parameters go there
#  - All declarations repeated for each screen session go there
if [ -f ~/.bashrc ]; then
   source ~/.bashrc
fi

# Configure PATH
#  - These are line by line so that you can kill one without affecting the others.
#  - Lowest priority first, highest priority last.
export PATH=$PATH
export PATH=$HOME/bin:$PATH
export PATH=/usr/bin:$PATH
export PATH=/usr/local/bin:$PATH
export PATH=/usr/local/sbin:$PATH
export PATH=/usr/local/heroku/bin:$PATH # Heroku: https://toolbelt.heroku.com/standalone
```

* 若bash shell是以login方式执行时，才会读取此文件。(一般在这个文件中添加用户级环境变量)

* 该文件仅仅执行一次!
* 默认情况下,它设置一些**环境变量**：终端配色、命令别名alias、**PATH**

* `～/.bash_profile`中判断是否有`～/.bashrc`，有就会执行`～/.bashrc`

### zsh中读取和设置环境变量path

从 **macOS Catalina** 开始，Mac 使用 `zsh` 作为默认登录 Shell 和交互式 Shell。你还可以在较早版本的 macOS 中将 `zsh` 设置为默认 Shell。

默认情况下，Mac 使用 zsh 或 bash 作为登录 Shell 和交互式 Shell 的命令行解释器：

- 从 macOS Catalina 开始，**zsh** (Z shell) 是所有新建用户帐户的默认 Shell。

- **bash** 是 [[macOS Mojave 及更早版本](https://support.apple.com/zh-cn/HT201260)](https://support.apple.com/zh-cn/HT201260)中的默认 Shell。

  

MacOS中，zsh shell 下读取配置文件顺序为：

```shell
# 系统级全局配置
/etc/zprofile
/etc/zshrc
/etc/zshrc_Apple_Terminal

# 当前用户专属配置
~/.zprofile
~/.zshrc
```

如果你正在使用 bash 配置文件（例如，为了设置环境变量、别名或路径变量），则你应改为使用作用与它相同的 zsh 配置文件。例如：

* **/etc/zprofile** 的作用与**/etc/profile**相同
* **/etc/zshrc** 的作用与**/etc/zshrc**相同

- **~/.zprofile** 的作用与 **~/.bash_profile** 相同，并且在登录时运行（包括通过 SSH 运行）
- **~/.zshrc** 的作用与 **~/.bashrc** 相同，并针对每个新的“终端”会话运行



举个例子：在zsh 中将node的PATH添加到配置文件`~/.zshrc`中（首先确保你已经安装了node）

```shell
# 查看node的PATH
$ which node
# 如果执行 which node报错：zsh: command not found: node
$ whereis node
# 打印出node的绝对路径
/opt/homebrew/Cellar/node/19.8.1/bin/node
# 然后查看~/.zshrc配置文件的内容，找到 “ # User configuration “ 的部分.可以看到当前 zsh 支持的所有本地已配置环境变量
$ cat ~/.zshrc 
# 打开~/.zshrc编辑
$ vim ~/.zshrc 
# 将node的PATH添加到~/.zshrc配置文件中
export PATH=/opt/homebrew/Cellar/node/19.8.1/bin/node:$PATH
# 保存退出后，让修改立即生效
$ source ~/.zshrc
# 查看系统所有配置的PATH
echo $PATH
```

配置完毕生效后，即可在终端命令行工具中任意位置执行node命令了。

## ✅ Shell执行**可执行文件**的2种方式

* 通过`绝对路径`执行
* 通过配置文件中`PATH`执行

###  通过绝对路径执行

* 比如`/bin/ls`是一个可执行文件的绝对路径。我们可在终端命令行工具中输入 `/bin/ls`时来查看文件属性。

* 再比如 `/usr/local/bin/python`是一个可执行文件的绝对路径。在终端命令行工具中输入 `/usr/local/bin/python` 时来打开**python**解释器。

我们在在任何目录下都可以调用`/bin/ls`、`/usr/local/bin/python`命令，为什么在任何目录下都可以调用`/bin/ls`、`/usr/local/bin/python`命令？不仅如此，在任何目录下，仅仅在命令行输入`ls`、`python`就可以调用这些命令。这是为什么？这是因为环境变量`PATH`的帮助。

### 通过配置文件中`PATH`执行

比如，将`/usr/local/bin/python` 这个绝对路径添加到PATH中，即可在终端中直接使用 `python`命令打开**python**解释器。

shell读取配置文件的顺序上面已经说过了。可以根据自己的需求将某个绝对路径添加到对应的配置文件中。然后就可以在终端直接执行 `xxx命令`，而不需要通过绝对路径去执行命令了。



==解决MacOS下 zsh: command not found: xxx==

* 查看下当前shell环境下，对应配置文件中是否配置了xxx的PATH

* bash shell环境下个人用户配置一般进入到`~/.bash_profile` 和` ~/.bashrc`查看

* zsh shell环境下个人用户配置一般进入到`~/.zprofile` 和` ~/.zshrc`查看

* 这种问题一般都是因为 xxx的PATH没有配置，或者是配置在了错误的配置文件中（比如，`zsh shell`环境下却把xxx的PATH配置到了`~/.bash_profile` 或` ~/.bashrc`中，当你在终端执行 xxx命令时，所以还是报错zsh: command not found: xxx，这是你需要把xxx的PATH配置到`~/.zprofile` 或` ~/.zshrc`中，重启终端修改生效后，就可以执行node命令了）

  



## ✅ Mac 下查找某个文件：which、whereis、find

* **which**命令只是根据`PATH`环境变量查找。which node

* **whereis**命令只是根据标准**可执行文件路径**进行查找。 whereis node

如果要找的不是可执行文件，而且想在整个系统上找，怎么办？

* find / -name xxx

比如，在`/Users/miaomiao/`路径下查找名称为`hello.png`的文件，不知道这个文件具体在哪个目录下：

```shell
find /Users/miaomiao/ -name hello.png
```