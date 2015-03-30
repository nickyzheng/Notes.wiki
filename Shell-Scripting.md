bash 中的引号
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