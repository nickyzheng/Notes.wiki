###bash 中的引号
- '单引号：强引用
- "双引号：弱引用
- `反引号：命令替换

```
zj@zj-ubuntu:~$ age=30
zj@zj-ubuntu:~$ echo "$age"
30
zj@zj-ubuntu:~$ echo $age
30
zj@zj-ubuntu:~$ echo '$age'
$age
```

###变量的声明和赋值

声明：
declare AGE:
- -i: 声明为整形
- -a: 声明为数组
- -r：声明变量为只读
- -x: 声明环境变量

NAME="Tom Obama"
NAME="$AGE"

引用变量值：
- ${VARNAME}

撤销变量值：
- unset VARNAME

```
zj@zj-ubuntu:~$ AGE=${A:-40}
zj@zj-ubuntu:~$ echo $AGE
40
zj@zj-ubuntu:~$ A=10
zj@zj-ubuntu:~$ AGE=${A-40}
zj@zj-ubuntu:~$ echo $AGE
10
```

环境变量：
作用范围是当前 shell 及其子 shell
export VARNAME
export VARNAME=value
declare -x VARNAME=value

查看所有环境变量：
- env
- printenv
- export

在变量后附加字符串
- export AGE="${AGE}000"

在变量前加字符串
- export PATH=/usr/local/apache/bin:$PATH

```
zj@zj-ubuntu:~$ AGE=30
zj@zj-ubuntu:~$ echo $AGE
30
zj@zj-ubuntu:~$ AGE="${AGE}000"
zj@zj-ubuntu:~$ echo $AGE
30000
```
```
zj@zj-ubuntu:~$ echo $AGE
10
zj@zj-ubuntu:~$ AGE=000$AGE
zj@zj-ubuntu:~$ echo $AGE
00010
```
导出为环境变量
- export