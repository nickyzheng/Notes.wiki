####bash:
- 文件名通配
- 命令补全，路径补全
- 命令历史
- 命令行编辑
- 命令行展开
- 管道和重定向
- 命令别名

####命令行编辑：
- Ctrl+a 跳至行首
- Ctrl+e 跳至行尾
- Ctrl+u 删除至行首
- Ctrl+k 删除至行尾
- Ctrl+l 清屏
- Ctrl+c 取消

```
zj@zj-ubuntu:~$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
```

```
zj@zj-ubuntu:~$ type ls
ls is aliased to `ls --color=auto'
zj@zj-ubuntu:~$ type echo
echo is a shell builtin
```

```
zj@zj-ubuntu:~$ echo $HISTSIZE $HISTFILE $HISTFILESIZE
1000 /home/zj/.bash_history 2000
```
history
!n 执行改命令
!! 执行上一条命令
!-n 执行倒数第 n 条
!echo 最近一次以 echo 开头的命令

调用上一条命令的最后一个参数：
- Esc .
- !$

```
zj@zj-ubuntu:/etc$ echo $HISTCONTROL
ignoreboth 两者皆不记录
ignorespace 不记录以空白开头的命令
ignoredups 不记路重复命令
```

####文件名通配
- * 任意长度任意字符
- ？任意单个字符
- []匹配指定范围内的任意单个字符
- man 7 glob
- [^]指定范围之外的任意单个字符
`[^a-z] = [^[:lower:]]`

