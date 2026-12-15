---
title: "实验二：Linux 文件管理及文件过滤实践"
date: 2026-11-30
draft: false
categories: ["Linux课程"]
tags: ["文件管理", "Vim", "grep", "sed", "awk"]
---

## 一、实验目的

- 掌握 Linux 下文件的创建、复制、移动、删除、链接等管理操作；
- 熟悉 Vim 编辑器的进入、编辑、保存、查找与替换；
- 掌握 grep、sed、awk 及正则表达式、管道的基本用法，能够组合这些工具对文本文件进行查看、检索、过滤与统计。

## 二、实验内容与步骤

### 1. 文件管理操作

在主目录下创建 `file_experiment` 实验目录及 `dir1`、`dir2`、`dir3` 子目录，创建 `file1.txt`、`file2.txt`、`file3.log` 测试文件并写入内容；随后完成文件复制、目录递归复制与移动（重命名），使用 tree 查看最终目录结构。

```bash
mkdir -p file_experiment/{dir1,dir2,dir3}
ls -R
touch file1.txt file2.txt file3.log
echo "Hello Linux!" > file1.txt
echo "This is file2" > file2.txt
echo "Error: test log" > file3.log
cat file1.txt file2.txt file3.log
```

![图2-1 创建实验目录与测试文件](../../images/exp2-1.png)

*图2-1　创建实验目录与测试文件*

图2-1 里，终端执行 `mkdir -p file_experiment/{dir1,dir2,dir3}`，`ls -R` 列出三个空目录；`touch` 创建 file1.txt、file2.txt、file3.log，`echo` 写入内容后 `cat` 分别读出 Hello Linux!、This is file2、Error: test log。

![图2-2 文件管理器中的目录与文件](../../images/exp2-2.png)

*图2-2　文件管理器中的目录与文件*

图2-2 中，Nautilus 文件管理器打开 file_experiment 目录，显示 dir1、dir2、dir3 三个文件夹和 file1.txt、file2.txt、file3.log 三个文件，与命令行创建结果一致。

```bash
cp file1.txt dir1
cp file2.txt dir2
cp -r dir1 dir1_backup
mv file3.log dir3/error.log
sudo apt install tree
tree
```

![图2-3 文件复制与移动命令](../../images/exp2-3.png)

*图2-3　文件复制与移动命令*

图2-3 中，终端依次执行 `cp file1.txt dir1`、`cp file2.txt dir2`、`cp -r dir1 dir1_backup`、`mv file3.log dir3/error.log`，完成文件复制、目录递归复制与移动重命名。

![图2-4 tree 查看复制移动后的目录结构](../../images/exp2-4.png)

*图2-4　tree 查看复制移动后的目录结构*

图2-4 里，先 `sudo apt install tree` 安装 tree，目录树显示：dir1 含 file1.txt、file2.txt，dir1_backup 含 file1.txt，dir2 含 file2.txt，dir3 含 error.log；末尾统计 4 directories, 5 files。

```bash
ln file1.txt hard_link_file1
ln -s file1.txt soft_link_file1
file hard_link_file1 soft_link_file1
```

![图2-5 硬链接与软链接创建及对比](../../images/exp2-5.png)

*图2-5　硬链接与软链接创建及对比*

图2-5 中，进入 dir1 后 `ln file1.txt hard_link_file1`、`ln -s file1.txt soft_link_file1`；`file` 命令显示 hard_link_file1 为 ASCII text，soft_link_file1 为 symbolic link to file1.txt，二者链接类型不同。

### 2. Vim 编辑器练习

使用 Vim 新建 `student_scores.txt`，进入插入模式录入学生姓名、分数、性别与专业信息，练习显示行号、查找和替换操作（`/geology`、`:s/Geology/GEOLOGY/`、`:%s/male/Man/g`），保存退出后再追加 chen8、huang9、lin10 三条记录。

![图2-6 启动 Vim 准备编辑成绩文件](../../images/exp2-6.png)

*图2-6　启动 Vim 准备编辑成绩文件*

图2-6 里，空白 Vim 界面，底部处于插入模式，准备新建并编辑 student_scores.txt，此时文件尚未录入内容。

![图2-7 Vim 录入学生成绩数据](../../images/exp2-7.png)

*图2-7　Vim 录入学生成绩数据*

图2-7 中，Vim 中 `:set nu` 显示行号，已录入 zhang3、li4、wang5、zhao6、sun7 五条学生记录及一行 666。

![图2-8 Vim 查找与全文替换](../../images/exp2-8.png)

*图2-8　Vim 查找与全文替换*

图2-8 可以看到，wang5 的专业已被替换为 GEOLOGY，底行命令 `:%s/male/Man/g` 准备将全文 male 替换为 Man，窗口显示替换进行中的成绩列表。

![图2-9 行内替换执行过程](../../images/exp2-9.png)

*图2-9　行内替换执行过程*

图2-9 里，底行执行 `:s/Geology/GEOLOGY/` 对当前行进行替换，窗口显示替换后的成绩数据，展示了 Vim 行内查找替换的操作结果。

![图2-10 追加记录后的成绩文件内容](../../images/exp2-10.png)

*图2-10　追加记录后的成绩文件内容*

图2-10 里，文件追加 chen8 95 Male Computer Science、huang9 70 Female Surveying、lin10 82 Male Geology，结合前面的替换，性别列显示为 Man、feMan、Female 等，共 8 条记录。

### 3. 文件过滤实践

使用 grep 完成基础查找、性别匹配、忽略大小写、显示行号、反向匹配、正则匹配、统计行数及递归目录检索等练习；使用 sed 完成专业名称替换、备份修改、删除指定行与指定行范围打印；使用 awk 完成字段提取、分数条件过滤、总分与平均分统计、按专业分组统计，并以 `-F:` 处理 `/etc/passwd`；最后通过管道组合多条命令，并将高分结果重定向到 `high_scores.txt`。

```bash
# grep 常用检索
grep "ssh" student_scores.txt
grep -n "Male" student_scores.txt
grep -i "geology" student_scores.txt
grep -v "Female" student_scores.txt
grep -E "8[0-9]|9[0-9]" student_scores.txt

# sed 替换与删行
sed 's/Computer Science/CS/g' student_scores.txt
sed -i 's/Male/Female/g' student_scores.txt
sed -i.bak 's/Computer Science/CS/g' student_scores.txt
sed '3d' student_scores.txt
sed -n '2,4p' student_scores.txt
sed '/Geology/d' student_scores.txt

# awk 提取、过滤与统计
awk '{print $1, $2}' student_scores.txt
awk '$2 > 80' student_scores.txt
awk -F: '{print $1}' /etc/passwd

# 管道组合与重定向
cat student_scores.txt | sort -k2 -n | tail -3
grep -E "8[0-9]|9[0-9]" student_scores.txt > high_scores.txt
```

![图2-11-1 grep 各类检索结果（一）](../../images/exp2-11-1.png)

![图2-11-2 grep 各类检索结果（二）](../../images/exp2-11-2.png)

*图2-11　grep 各类检索结果*

![图2-12 grep 递归检索 /etc/ 结果续显](../../images/exp2-12.png)

*图2-12　grep 递归检索 /etc/ 结果续显*

图2-11、图2-12 里运用了各种关键词查找，其中主要查找了文件中含 ssh 的行；部分无权限读取的文件提示 Permission denied。

![图2-13 sed 替换与行删除操作结果](../../images/exp2-13.png)

*图2-13　sed 替换与行删除操作结果*

图2-13 里，`sed 's/Computer Science/CS/g'` 预览替换；`sed -i 's/Male/Female/g'`、`sed -i.bak 's/Computer Science/CS/g'` 写入文件并自动备份；`cat` 查看结果；`sed '3d'` 删除第 3 行、`sed -n '2,4p'` 打印 2–4 行、`sed '/Geology/d'` 删除含 Geology 的行。

![图2-14 awk 字段提取、过滤与分组统计](../../images/exp2-14.png)

*图2-14　awk 字段提取、过滤与分组统计*

图2-14 里，`awk '{print $1,$2}'` 输出姓名与分数；`awk '$2>80'` 过滤 80 分以上记录；求和与平均首次因引号写法报错 runaway string constant，修正后输出 total points: 655.00, average score: 81.88；分组统计输出各专业人数与平均分；`NR==1 || $2>85` 取首行或 85 分以上记录。

![图2-15 读取 passwd 与专业人数统计](../../images/exp2-15.png)

*图2-15　读取 passwd 与专业人数统计*

图2-15 里，`awk -F: '{print $1}' /etc/passwd` 逐行输出系统用户名（root、daemon……vboxuser、sshd）；`awk '{print $4}' | sort | uniq -c` 统计专业人数：CS 3、Geology 1、GEOLOGY 1、Geomatics 1、Surveying 2。

![图2-16 管道组合命令与结果重定向](../../images/exp2-16.png)

*图2-16　管道组合命令与结果重定向*

图2-16 进行了管道组合：grep Computer Science | awk 取列；`cat | sort -k2 -n | tail -3` 取分数最高的三行；awk | sort | uniq -c 统计专业；`awk '$2>80' | sed` 改写专业名；`grep -E "8[0-9]|9[0-9]" > high_scores.txt` 把高分结果写入文件，`cat` 显示 high_scores.txt 共 8 行。

## 三、思考题

**1. grep、sed、awk 三者可以互相替代吗？各自侧重点是什么？**

三者不能完全互相替代。grep 侧重于按行检索，从文件中找出匹配的行；sed 侧重于按规则对文本进行批量改写、替换与删行；awk 侧重于按字段（列）进行提取、条件过滤和统计，输出报表。例如：查找包含某关键词的行适合用 grep；批量替换文件中的专业名称适合用 sed；按专业计算人数和平均分适合用 awk。

**2. Vim 的普通模式和插入模式为什么要分开设计？**

Vim 采用多模式设计：普通模式下按键作为移动、复制、粘贴、保存等命令，插入模式下按键才作为文本输入。模式分离让同一套键盘同时承担命令与录入功能，提高编辑效率；如果像记事本一样直接输入，就无法用快捷键快速移动光标、复制行或保存退出。

**3. 如何使用一个命令统计 /etc/passwd 文件中各 shell 类型的使用次数？**

先以冒号为分隔符取出第 7 字段（登录 Shell），排序后用 `uniq -c` 统计每种 Shell 出现的次数：

```bash
awk -F: '{print $7}' /etc/passwd | sort | uniq -c
```

**4. 硬链接和软链接的区别是什么？各有什么优缺点？**

硬链接与原文件共享同一个 inode，只是多个文件名指向同一份数据，不能跨文件系统创建，也不能对目录创建；删除原文件后硬链接仍可访问数据。软链接（符号链接）是一个独立的小文件，里面保存目标文件的路径，可以跨文件系统、可以链接目录，但原文件被删除或移动后软链接会失效。

## 四、实验总结

本次实验完成了目录与文件的创建、复制、移动和链接操作，区分了硬链接与软链接；通过 Vim 练习了数据录入、查找与替换；并分别使用 grep、sed、awk 完成了检索、改写与统计，最后通过管道把多条命令串联起来处理成绩数据。

实践中体会到正则表达式中的特殊字符需要注意转义，sed 使用 `-i` 直接修改前应先预览或备份；awk 统计时字段分隔符和字段编号需要与文件实际格式对应。后续还需加强对 awk 分组统计和管道组合的熟练运用。
