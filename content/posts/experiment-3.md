---
title: "实验三：Linux Shell 编程及 Makefile 实践"
date: 2026-12-13
draft: false
categories: ["Linux课程"]
tags: ["Shell脚本", "Bash", "Makefile"]
---

## 一、实验目的

- 掌握用 Vim 编写 Bash Shell 脚本的基本流程（新建、编辑、保存、赋予权限、运行）；
- 理解条件判断、case 语句、read 输入、日期时间戳、for 循环遍历参数等语法；
- 学会使用 `tee -a` 同时输出到屏幕和日志文件；
- 掌握 `bash -x` 脚本调试方法；掌握 Makefile 自动化编译 C 程序的基本写法。

## 二、实验内容与步骤

### 1. Shell 脚本编程

#### 脚本 1：年龄分房 `age_room.sh`

读取键盘输入的年龄，先校验是否为正整数，再用 if/elif/else 按年龄段分配房间：20–29 岁到 101，30–39 岁到 201，40–49 岁到 301，50–59 岁到 401，60–69 岁到 501，其余在门口等待。分别输入 25、35、45、55、65、18、70 和 abc 进行测试。

```bash
#!/bin/bash
clear
echo "===== 年龄分房系统 ====="
read -p "请输入年龄: " age

# 校验是否为正整数
if ! [[ "$age" =~ ^[0-9]+$ ]]; then
  echo "error! 输入不是有效数字"
  exit 1
fi

if   [ "$age" -ge 20 ] && [ "$age" -le 29 ]; then
  echo "Please go to room 101!"
elif [ "$age" -ge 30 ] && [ "$age" -le 39 ]; then
  echo "Please go to room 201!"
elif [ "$age" -ge 40 ] && [ "$age" -le 49 ]; then
  echo "Please go to room 301!"
elif [ "$age" -ge 50 ] && [ "$age" -le 59 ]; then
  echo "Please go to room 401!"
elif [ "$age" -ge 60 ] && [ "$age" -le 69 ]; then
  echo "Please go to room 501!"
else
  echo "Please wait at the door!"
fi
```

![图3-1 age_room.sh 脚本内容](../../images/exp3-1.png)

*图3-1　age_room.sh 脚本内容*

图3-1 里，Vim 中为年龄分房脚本完整代码：首行 `#!/bin/bash`，clear 清屏并输出欢迎横幅，`read -p` 读取年龄，正则校验是否为正整数，再用 if/elif/else 分 20–29、30–39、40–49、50–59、60–69 五个年龄段输出对应房间号，其余情况提示在门口等待。

![图3-2-1 输入 25，进入 room 101](../../images/exp3-2-1.png)

![图3-2-2 输入 35，进入 room 201](../../images/exp3-2-2.png)

![图3-2-3 输入 45，进入 room 301](../../images/exp3-2-3.png)

![图3-2-4 输入 55，进入 room 401](../../images/exp3-2-4.png)

![图3-2-5 输入 65，进入 room 501](../../images/exp3-2-5.png)

![图3-2-6 输入 18，提示在门口等待](../../images/exp3-2-6.png)

![图3-2-7 输入 70，提示在门口等待](../../images/exp3-2-7.png)

![图3-2-8 输入 abc，提示 error](../../images/exp3-2-8.png)

*图3-2　不同年龄输入的运行结果*

图3-2 八张运行截图依次为：输入 25 进入 room 101，35 进入 201，45 进入 301，55 进入 401，65 进入 501，18 与 70 均提示 wait at the door，输入 abc 提示 error!，覆盖了正常分段、边界外年龄和非法字符三类情况。

#### 脚本 2：备份与日志 `test2_backup.sh`

脚本遍历所有命令行参数，对存在的文件或目录执行 `cp -r` 备份，备份文件名带时间戳，运行信息通过 `tee -a` 同时输出到屏幕和带日期的日志文件；不存在的参数记录为失败。先 `chmod +x` 赋权，准备 test_dir 和 file2.c 作为测试数据后运行。

```bash
#!/bin/bash
LOG_DIR="./backup_logs"
mkdir -p "$LOG_DIR"
TS=$(date +%Y-%m-%d-%H-%M-%S)
LOG_FILE="$LOG_DIR/backup_$TS.log"

echo "Backup Process Begins" | tee -a "$LOG_FILE"

for item in "$@"; do
  if [ -e "$item" ]; then
    cp -r "$item" "$item.bak.$TS"
    echo "SUCCESS: $item" | tee -a "$LOG_FILE"
  else
    echo "FAILED: $item 不存在" | tee -a "$LOG_FILE"
  fi
done

echo "Backup Process Ends" | tee -a "$LOG_FILE"
```

![图3-3 test2_backup.sh 脚本内容](../../images/exp3-3.png)

*图3-3　test2_backup.sh 脚本内容*

图3-3 里，脚本设定日志目录 `./backup_logs`，`mkdir -p` 创建目录，`date` 生成时间戳 TS 并拼接日志文件名；`tee -a` 输出 Backup Process Begins；`for item in "$@"` 遍历参数，`[ -e ]` 判断文件 / 目录存在则 `cp -r` 备份为 `.bak.$TS` 并记 SUCCESS，否则记 FAILED，最后写入 Ends 日志。

![图3-4 赋权并准备测试数据](../../images/exp3-4.png)

*图3-4　赋权并准备测试数据*

![图3-5 备份脚本首次运行输出](../../images/exp3-5.png)

*图3-5　备份脚本首次运行输出*

图3-4 执行 `chmod +x test2_backup.sh` 赋予可执行权限，`mkdir -p test_dir` 创建测试目录，`touch file2.c` 创建测试文件，完成脚本运行前的准备工作。图3-5 里运行 `./test2_backup.sh test_dir file2.c`，输出 Backup Process Begins，两条 SUCCESS 记录分别对应 test_dir 与 file2.c（时间戳 2026-11-30-01-08-03），最后输出 Backup Process Ends。

![图3-6 查看备份文件与日志文件](../../images/exp3-6.png)

*图3-6　查看备份文件与日志文件*

图3-6 里，第二次运行后 `ls -la | grep bak` 列出 file2.c.bak、file2.c.bak.2026-11-30-…、student_scores.txt.bak、test_dir.bak、test_dir.bak.2026-11-30-… 等备份；`cat backup_logs/*.log` 显示 Begins、两条 SUCCESS、Ends 的日志内容。

![图3-7 bash -x 调试 age_room.sh](../../images/exp3-7.png)

*图3-7　bash -x 调试 age_room.sh*

图3-7 里，`bash -x` 调试轨迹以 `+` 前缀逐行打印：读取 age、正则校验、`[25 -ge 20]`、`[25 -le 29]` 等判断过程，最终输出 Please go to room 101，可看到变量取值与分支走向。

![图3-8 bash -x 调试 test2_backup.sh](../../images/exp3-8.png)

*图3-8　bash -x 调试 test2_backup.sh*

图3-8 调试轨迹打印了 LOG_DIR、TS、LOG_FILE 的取值，以及 for 循环中两个参数的存在判断、`cp -r` 备份和 tee 写日志的全过程，便于定位脚本执行细节。

#### 增强版与 case 改写（拓展）

编写增强版备份脚本 2，增加参数个数检查、文件 / 目录类型判断和成功 / 失败计数；另用 case 语句改写年龄分房脚本 1 并测试运行。

![图3-9 增强版备份脚本 2 内容](../../images/exp3-9.png)

*图3-9　增强版备份脚本 2 内容*

图3-9 里增强版脚本 2 含中文注释：先做参数个数检查（`$# -eq 0` 时提示用法并退出）；判断日志目录是否创建成功；设置成功 / 失败计数器；`[ -d ]` 区分文件与目录类型；`cp -r` 后按 `$?` 判断记成功或失败，最后统计成功、失败个数。

![图3-10 增强版脚本 2 调试运行结果](../../images/exp3-10.png)

*图3-10　增强版脚本 2 调试运行结果*

图3-10 运行了 `bash -x test2_backup_plus.sh test_dir file2.c`，目录与文件分别备份为 `.bak.2026-12-13-21-31-59`，计数 SUCCESS_COUNT=2、FAIL_COUNT=0，屏幕与日志输出"成功 2 个，失败 0 个"及日志保存路径。

![图3-11 case 语句改写的分房脚本 1](../../images/exp3-11.png)

*图3-11　case 语句改写的分房脚本 1*

图3-11 用 `case $age in` 改写脚本 1：`[2][0-9]` 到 `[6][0-9]` 依次匹配五个年龄段输出对应房间号，`*)` 兜底提示在门口等待，`esac` 结束分支判断。核心写法如下：

```bash
case $age in
  [2][0-9]) echo "Please go to room 101!" ;;
  [3][0-9]) echo "Please go to room 201!" ;;
  [4][0-9]) echo "Please go to room 301!" ;;
  [5][0-9]) echo "Please go to room 401!" ;;
  [6][0-9]) echo "Please go to room 501!" ;;
  *)        echo "Please wait at the door!" ;;
esac
```

![图3-12 case 版脚本 1 运行结果](../../images/exp3-12.png)

*图3-12　case 版脚本 1 运行结果*

图3-12 里，调试运行中输入 45，case 命中 `[4][0-9]` 分支，输出 Please go to room 301，说明 case 改写版本与 if/elif 版本结果一致。

### 2. Makefile 实践

准备 `main.c`、`hello.c`、`hello.h` 三个 C 源文件，分别编写基础版、变量版和增强版 Makefile，完成编译、运行、清理以及多目标管理。

![图3-13 main.c 源文件内容](../../images/exp3-13.png)

*图3-13　main.c 源文件内容*

![图3-14 hello.c 源文件内容](../../images/exp3-14.png)

*图3-14　hello.c 源文件内容*

![图3-15 hello.h 头文件内容](../../images/exp3-15.png)

*图3-15　hello.h 头文件内容*

![图3-16 基础版 Makefile 内容](../../images/exp3-16.png)

*图3-16　基础版 Makefile 内容*

![图3-17 基础版编译、运行与清理结果](../../images/exp3-17.png)

*图3-17　基础版编译、运行与清理结果*

![图3-18 变量版 Makefile 内容](../../images/exp3-18.png)

*图3-18　变量版 Makefile 内容*

![图3-19 变量版编译、运行与清理结果](../../images/exp3-19.png)

*图3-19　变量版编译、运行与清理结果*

![图3-20 增强版 Makefile 内容](../../images/exp3-20.png)

*图3-20　增强版 Makefile 内容*

![图3-21 增强版各目标执行结果](../../images/exp3-21.png)

*图3-21　增强版各目标执行结果*

## 三、思考题

**1. 脚本 1 除 if/elif 外，能否用 case 语句改写？给出核心写法。**

可以。用 case 匹配十位数字分段，写法见上文图3-11 对应代码块：`[2][0-9]` 到 `[6][0-9]` 分别对应五个年龄段，`*)` 作为兜底分支。

**2. 脚本 2 中 `tee -a` 的作用是什么？如果只用 `>` 或 `>>` 重定向，会丢失屏幕输出还是丢失文件写入？**

`tee -a` 可以把命令输出同时写到屏幕和追加到日志文件中，`-a` 表示追加而不是覆盖。如果只用 `>` 或 `>>` 重定向，输出只会写入文件，屏幕上将看不到运行信息，即丢失屏幕显示；文件写入仍然保留。

**3. 若要让备份同时生成压缩包（.tar.gz），应把 `cp -r` 替换成什么命令？**

应使用 tar 打包压缩命令：

```bash
tar -czf 备份名.tar.gz 文件或目录
```

其中 `-c` 打包、`-z` 调用 gzip 压缩、`-f` 指定压缩包文件名。

**4. 如何在脚本中加入"参数个数检查"：没有传入待备份文件时提示用法并退出？**

```bash
if [ $# -eq 0 ]; then
  echo "错误：未指定要备份的文件或目录！"
  echo "用法: $0 <文件1> [文件2] [文件3] ..."
  exit 1
fi
```

用以上代码，其中 `$#` 表示命令行参数个数，为 0 时打印用法提示并以非零状态退出。

## 四、实验总结

本次实验编写并调试了两个 Bash 脚本：年龄分房脚本通过条件判断和输入校验实现分段分配；备份脚本通过 for 循环遍历参数，使用 `tee -a` 同时输出屏幕与日志，并在增强版中加入参数检查、类型判断和成功失败统计。Makefile 部分从基础规则逐步过渡到变量、自动变量和多个伪目标，理解了"目标—依赖—命令"的结构，以及 Tab 缩进、`.PHONY` 伪目标声明的作用。调试过程中使用 `bash -x` 跟踪变量取值与分支走向。增强版 distclean 在清理目录型备份时因 `rm -f` 不能删除目录而报错，后续可改为 `rm -rf` 处理目录备份。
