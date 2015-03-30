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

NAME="Tom Obama"
NAME="$AGE"

引用变量值：
- ${VARNAME}

撤销变量值：
- unset VARNAME
