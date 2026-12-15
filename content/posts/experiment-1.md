---
title: "实验一：Linux 安装及基本命令练习"
date: 2026-11-29
draft: false
categories: ["Linux课程"]
tags: ["虚拟机", "SSH", "基本命令"]
---

## 一、实验目的

- 掌握虚拟机软件（Oracle VirtualBox）的基本使用方法，熟悉 Linux（Ubuntu）操作系统的安装流程；
- 学会通过克隆 / 导入导出方式快速部署第二台 Linux 虚拟机；
- 掌握使用 SSH 命令在两台 Linux 虚拟机之间进行远程连接；
- 熟悉目录查看、切换、列表等基本命令。

## 二、实验内容与步骤

### 1. 安装虚拟机软件并新建第一台虚拟机

在 VirtualBox 中新建 Linux 虚拟机，客户机操作系统选择 Ubuntu，分配内存、处理器与硬盘资源，挂载 ISO 镜像完成系统安装，安装完成后登录进入 Ubuntu 桌面。

![图1-1 VirtualBox 中第一台虚拟机 LINUX 的配置信息](../../images/exp1-1.png)

*图1-1　VirtualBox 中第一台虚拟机 LINUX 的配置信息*

图1-1 为 Oracle VirtualBox 管理器界面，明细页显示客户机操作系统为 Ubuntu 20.10（64-bit），内存大小 11113 MB，处理器 14 个，SATA 硬盘为 LINUX.vdi（普通，331.34 GB），虚拟机处于正在运行状态。

![图1-2 登录进入 Ubuntu 桌面](../../images/exp1-2.png)

*图1-2　登录进入 Ubuntu 桌面*

图1-2 为登录后的 Ubuntu 图形桌面，当前用户为 vboxuser，桌面左侧显示主目录、回收站、test、grep 等图标，表明系统已成功安装并登录进入图形环境。

### 2. 配置网络并验证第一台虚拟机

登录后打开终端，使用 `ip addr`、`hostname -I` 查看本机 IP 地址；使用 `ping -c 4 www.baidu.com` 测试外网连通性；通过 `systemctl status sshd` 查看 SSH 服务是否处于运行状态。

```bash
ip addr
hostname -I
ping -c 4 www.baidu.com
systemctl status sshd
```

![图1-3 使用 ip addr、hostname -I 查看虚拟机 IP 地址](../../images/exp1-3.png)

*图1-3　使用 ip addr、hostname -I 查看虚拟机 IP 地址*

图1-3 显示终端执行 `ip addr`，网卡 enp0s3 获得 IPv4 地址 10.0.2.15/24，并列出对应的 IPv6 地址；`hostname -I` 直接输出本机 IP 10.0.2.15 及 IPv6 地址串。

![图1-4 ping 测试外网连通性](../../images/exp1-4.png)

*图1-4　ping 测试外网连通性*

图1-4 执行 `ping -c 4 www.baidu.com`，域名解析到 183.2.172.177，4 个 ICMP 回显请求全部收到，丢包率 0%，平均往返时间约 42.37 ms，说明虚拟机可以正常访问外网。

![图1-5 查看 SSH 服务运行状态](../../images/exp1-5.png)

*图1-5　查看 SSH 服务运行状态*

图1-5 执行 `systemctl status sshd`，ssh.service 状态为 active（running），自 2026-11-29 16:41:47 起运行，主进程 PID 为 962，占用内存 2.2 M，SSH 服务已正常启动。

### 3. 基本目录命令练习

在终端中依次执行 `pwd`、`ls -l`、`cd`、`cd ~` 等命令，查看当前工作目录、目录内容并在目录间切换。

```bash
pwd
ls -l
cd ~
ls -l
cd ~/Desktop
```

![图1-6 基本目录命令执行结果](../../images/exp1-6.png)

*图1-6　基本目录命令执行结果*

图1-6 终端依次执行 `pwd`（显示当前路径 /home/vboxuser/Desktop）、`ls -l`（列出 Desktop 下的 grep、test）、`cd ~` 后 `ls -l`（列出主目录下各文件夹），再 `cd ~/Desktop` 返回，完成目录查看与切换练习。

### 4. 克隆 / 导入导出生成第二台虚拟机

基于第一台虚拟机生成第二台虚拟机 LINUX2，启动后分别查看两台机器的主机名与 IP 地址，确认二者处于同一网段且地址不冲突。

![图1-7 克隆 / 导入生成的第二台虚拟机 LINUX2](../../images/exp1-7.png)

*图1-7　克隆 / 导入生成的第二台虚拟机 LINUX2*

图1-7 可以看出 VirtualBox 管理器中同时列出 LINUX 与 LINUX2 两台正在运行的虚拟机；LINUX2 为 Ubuntu 20.10，内存 4000 MB、处理器 4 个，硬盘为 LINUX-disk001.vdi（331.34 GB）。

![图1-8 两台虚拟机主机名与 IP 对照](../../images/exp1-8.png)

*图1-8　两台虚拟机主机名与 IP 对照*

图1-8 看到左右两个终端并排显示：左侧 LINUX2 的 enp0s3 地址为 10.0.2.15，右侧 LINUX 的 enp0s3 地址为 10.0.2.3，主机名分别为 LINUX2、LINUX，两台机器处于同一网段且地址不冲突。

### 5. 使用 SSH 从一台虚拟机远程连接另一台

在第一台机器上执行 `ssh vboxuser@10.0.2.15` 登录第二台机器，登录成功后执行 `uname -a`、`hostname` 查看对端系统信息，再 `exit` 退出。随后使用 `ssh-keygen -t rsa -b 2048` 生成密钥对，通过 `ssh-copy-id` 推送公钥，实现密钥免密登录。

```bash
ssh vboxuser@10.0.2.15
uname -a
hostname
exit
ssh-keygen -t rsa -b 2048
ssh-copy-id vboxuser@10.0.2.15
```

![图1-9 SSH 远程登录 LINUX2 并验证系统信息](../../images/exp1-9.png)

*图1-9　SSH 远程登录 LINUX2 并验证系统信息*

图1-9 执行 `ssh vboxuser@10.0.2.15` 登录成功，显示 Ubuntu 20.04.6 LTS 欢迎界面；先误输入大写 UNAME、HOSTNAME 提示 command not found，改用小写 `uname -a` 输出 Linux LINUX2 5.15.0-139-generic，`hostname` 输出 LINUX2；随后 `ssh-keygen -t rsa -b 2048` 生成 RSA 密钥对。

![图1-10 推送公钥并完成密钥免密登录](../../images/exp1-10.png)

*图1-10　推送公钥并完成密钥免密登录*

图1-10 中，`ssh-copy-id vboxuser@10.0.2.15` 提示成功添加 1 把密钥；再次执行 ssh 登录输入密钥口令后进入欢迎界面，`exit` 后显示 logout、Connection to 10.0.2.15 closed，密钥免密登录与退出流程完成。

## 三、思考题

**1. 为什么要使用虚拟机安装 Linux？直接安装双系统有什么优缺点？**

使用虚拟机安装 Linux 可以与宿主机系统隔离，互不影响，支持快照、克隆与出错回滚，不会破坏原有 Windows 系统，也便于在同一台机器上同时运行多台 Linux。双系统的优点是系统性能接近原生硬件；缺点是切换需要重启，安装涉及分区与引导配置，存在一定风险，且会占用固定磁盘空间，操作失误可能影响宿主机系统。

**2. 如果两台虚拟机无法互相 ping 通，如何解决？**

先检查两台虚拟机是否使用相同的网络模式（NAT 或桥接）并处于同一网段；检查 IP 地址是否冲突、克隆后是否重新生成了 MAC 地址；再检查对端防火墙是否放行、sshd 服务是否运行；最后确认网卡状态正常、链路可通。

**3. 导出 OVF 和直接克隆虚拟机有什么区别？各适用于什么场景？**

导出 OVF/OVA 是把整台虚拟机打包成文件，便于备份和迁移到其他宿主机；克隆是在同一台宿主机上快速生成一份完全相同的副本。跨机器备份、迁移时适合导出 OVF，在同一宿主上快速复制多台实验环境时适合克隆。

**4. 阐述 Linux 目录树结构以及常用目录操作命令。**

Linux 采用以根目录 `/` 为顶点的树形目录结构：`/bin` 存放基本命令，`/etc` 存放系统配置文件，`/home` 为普通用户主目录，`/root` 为超级用户主目录，`/tmp` 为临时文件目录。常用目录命令有 pwd（显示当前路径）、cd（切换目录）、ls（列出目录内容）、mkdir（创建目录）、cp（复制）、mv（移动 / 重命名）、rm（删除）等。

**5. 虚拟机与容器（如 Docker）在技术原理和主要用途上有何区别？**

虚拟机通过软件模拟完整硬件并运行独立的客户机操作系统，隔离性强但资源开销较大；容器共享宿主机内核，只打包运行环境与依赖，体积小、启动快、资源利用率高，但隔离性相对较弱。虚拟机适合需要完整操作系统环境的场景，容器适合轻量级、可快速部署的应用打包与运行。

## 四、实验总结

本次实验在 VirtualBox 中完成了两台 Ubuntu 虚拟机的创建、网络配置与互访验证，掌握了查看 IP、测试连通性、检查 SSH 服务等基本操作，并通过 SSH 完成了两台虚拟机之间的远程登录，进一步配置了 RSA 密钥免密登录。实验过程中体会到克隆虚拟机后需要关注 IP 与 MAC 地址冲突问题，网络模式选择会直接影响两台机器能否互通。后续还需进一步熟悉 SSH 服务排错流程和虚拟机快照、备份的使用。
