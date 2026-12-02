---
layout:       post
title:        "GNOME Shell 占用 2.33 GiB 内存：X11 下重启后降到 499 MiB"
author:       "shensunbo"
header-style: text
catalog:      true
tags:
    - linux
    - tools
---

一个连续运行了将近 79 天的 `gnome-shell`，RSS 达到了 **2.33 GiB**。确认桌面使用 X11 后，通过 `Alt+F2` 输入 `r` 重启 Shell，再次检查，RSS 降到了 **约 499 MiB**，下降约 **79%**。

这篇文章记录实际命令和前后数据，说明如何读懂内存指标、判断能否单独重启桌面，以及为什么重启之后 PID 仍然没有变化。适用环境是本次使用的 **GNOME Shell 42.9、X11 会话**；Wayland 的处理方式另行说明。

## 1. 先看现场数据

在当前图形桌面的普通用户终端中执行，命令不依赖所在目录：

```bash
ps -C gnome-shell -o pid,etime,%cpu,%mem,rss,vsz
gnome-shell --version
gnome-extensions list --enabled
```

当时得到的结果是：

```text
    PID     ELAPSED %CPU %MEM   RSS    VSZ
 824419 78-21:47:42  3.4  3.7 2443272 7601424
GNOME Shell 42.9
ding@rastersoft.com
ubuntu-appindicators@ubuntu.com
ubuntu-dock@ubuntu.com
```

这里值得关注的是两个数字：运行时间已经达到 **78 天 21 小时**，RSS 为 **2443272 KiB**。

这说明当前桌面进程运行了很久、驻留内存较高，但不能据此认定存在内存泄漏。一次采样没有记录增长过程，也没有指出具体由哪个组件分配了这些内存。

## 2. gnome-shell 到底负责什么

GNOME Shell 是 GNOME 桌面的核心组件，承担顶部栏、活动概览、通知、应用切换等界面功能，并与 Mutter 一起完成窗口管理和画面合成。Mutter 在 X11 下承担窗口管理器和合成管理器的角色，在 Wayland 下承担合成器的角色。[GNOME 架构说明](https://gjs.guide/extensions/overview/architecture.html)

因此，它的内存开销包含桌面界面对象、图标和纹理等资源，也可能包含扩展带来的开销。窗口数量、显示配置和桌面交互都会改变工作负载，不能仅用一个固定的内存阈值判断所有机器是否正常。

本次启用的三个扩展如下：

| 扩展 | 用途 |
| --- | --- |
| `ding@rastersoft.com` | 桌面图标 |
| `ubuntu-appindicators@ubuntu.com` | 应用托盘图标 |
| `ubuntu-dock@ubuntu.com` | Ubuntu 应用栏 |

GNOME Shell 扩展能够修改 Shell 的内部行为，启用后其代码可以成为 Shell 进程的一部分。因此，仅凭 `gnome-shell` 的总内存占用，无法判断是哪一个扩展存在问题。[扩展运行机制](https://gjs.guide/extensions/overview/architecture.html#extensions)

这里没有进行逐项禁用对照，不能把三个扩展中的任何一个列为本次内存占用的根因。

## 3. RSS 和 VSZ 不是同一回事

这条 `ps` 命令的字段含义如下：

| 字段 | 本次数据 | 含义 |
| --- | --- | --- |
| `PID` | `824419` | 进程编号 |
| `ELAPSED` | `78-21:47:42` | 从进程启动至今的时间，格式为“天-时:分:秒” |
| `%CPU` | `3.4` | 累计 CPU 时间与进程运行时间的比值，不是瞬时 CPU 占用 |
| `%MEM` | `3.7` | RSS 占整机物理内存的比例 |
| `RSS` | `2443272` | 驻留物理内存，单位为 KiB |
| `VSZ` | `7601424` | 虚拟地址空间大小，单位为 KiB |

这些字段的定义可参考 [ps 手册](https://man7.org/linux/man-pages/man1/ps.1.html)。RSS 包含共享驻留页，也不等同于进程独占的内存。

使用二进制单位换算：

```text
RSS = 2443272 / 1024 / 1024 ≈ 2.33 GiB
VSZ = 7601424 / 1024 / 1024 ≈ 7.25 GiB
```

所以，这次看到的是约 **2.33 GiB 的驻留内存**，不能把 VSZ 的 7.25 GiB 当成实际占用的物理内存。

同样，`%CPU` 为 3.4 也不能证明此刻仍在持续消耗 3.4% 的 CPU。它是跨越这段进程运行时间的平均指标。

## 4. 重启之前，先确认 X11 还是 Wayland

在桌面终端中执行：

```bash
echo "$XDG_SESSION_TYPE"
```

本次返回：

```text
x11
```

这个结果决定了后续操作的影响范围：

| 会话类型 | 处理方式 | 对当前工作的影响 |
| --- | --- | --- |
| X11 | 可以通过运行对话框重启 Shell | 桌面短暂重绘，应用通常保留 |
| Wayland | 不能用同样的方法单独重启 Shell，需要注销后重新登录 | 当前会话中的应用会关闭，需要先保存工作 |

[GNOME 调试文档](https://gjs.guide/extensions/development/debugging.html#restarting-gnome-shell)明确区分了这两种会话。GNOME Shell 42.9 的[运行对话框源码](https://github.com/GNOME/gnome-shell/blob/42.9/js/ui/runDialog.js)也会在 Wayland 下拒绝重启请求。

本次实际验证的是 X11，不能把操作结果直接套用到 Wayland。

## 5. X11 下使用 Alt+F2 重启 Shell

本次采用的步骤是：

1. 保存正在编辑的文件。
2. 按 `Alt+F2` 打开 GNOME 的运行对话框。
3. 输入 `r`，按回车。
4. 等待桌面恢复，再运行内存检查命令。

这里的 `r` 是 GNOME 运行对话框的内部命令，**不是在终端里输入的 shell 命令**。GNOME Shell 42.9 同时把 `r` 和 `restart` 映射到重启操作，见[对应版本源码](https://github.com/GNOME/gnome-shell/blob/42.9/js/ui/runDialog.js#L33-L39)。

正常情况下，桌面会短暂闪烁，顶部栏、Dock 和扩展重新加载，应用窗口通常保留。这不同于注销整个桌面会话；但仍应先保存工作，不把“通常保留”当成绝对保证。

不要用强制杀死 `gnome-shell` 或重启显示管理器来代替这一步。它们的影响范围不同，可能使当前桌面会话退出。如果内置重启命令不可用，保存工作后注销、重新登录是另一条恢复路径。

## 6. 复测：RSS 从 2.33 GiB 降到 499 MiB

重启后，在桌面终端再次执行同一条命令：

```bash
ps -C gnome-shell -o pid,etime,%cpu,%mem,rss,vsz
```

得到：

```text
    PID     ELAPSED %CPU %MEM   RSS    VSZ
 824419 78-21:50:15  3.4  0.7 511244 4980796
```

前后对比如下：

| 指标 | 操作前 | 操作后 |
| --- | --- | --- |
| RSS 原始值 | `2443272 KiB` | `511244 KiB` |
| RSS 换算值 | 约 `2.33 GiB` | 约 `499 MiB` |
| 物理内存占比 | `3.7%` | `0.7%` |
| VSZ | 约 `7.25 GiB` | 约 `4.75 GiB` |

按 RSS 计算：

```text
减少的驻留内存 = (2443272 - 511244) / 1024 / 1024
              ≈ 1.84 GiB

降幅 = (2443272 - 511244) / 2443272 × 100%
     ≈ 79.08%
```

这里的 1.84 GiB 指 **该进程 RSS 的差值**。它不是对整机可用内存增量的测量，也不代表这些内存全部属于不可回收的泄漏。

## 7. 为什么 PID 和运行时间没变

前后输出里，PID 都是 `824419`，`ELAPSED` 也没有归零。这很容易让人怀疑：是不是根本没有重启？

GNOME Shell 42.9 的[重新执行实现](https://github.com/GNOME/gnome-shell/blob/42.9/src/shell-global.c)使用了 `execvp()`。这类操作会替换当前进程中的程序映像，而不是先退出、再创建一个新 PID 的进程。

Linux 的 [execve 手册](https://man7.org/linux/man-pages/man2/execve.2.html#NOTES)明确说明，执行新程序时 PID 保持不变。因此，重新初始化 Shell 后，PID 和进程启动时间仍可保留，堆和其他程序资源则会重新建立。

这次的输出与该机制一致：PID 没变，RSS 却从 2443272 KiB 降到了 511244 KiB。不能只用“PID 是否变化”判断 Shell 是否完成重启。

## 8. 内存下降，不等于已经修复泄漏

本次有直接数据支持的结论是：

- 当前桌面为 X11，GNOME Shell 版本为 42.9。
- 操作前进程已运行将近 79 天，RSS 约 2.33 GiB。
- 执行 Shell 重启操作后，RSS 降到约 499 MiB，下降约 79%。

目前仍未确认：

- 操作前的内存是怎样随时间增长的。
- 占用来自 Shell、扩展、图形栈，还是多种因素共同作用。
- 相同使用方式下，内存是否会再次持续增长。

如果需要继续排查，可以在日常使用时定期记录时间和 RSS：

```bash
date '+%F %T %z'
ps -C gnome-shell -o pid,etime,%mem,rss,vsz
```

后续可做的对照实验是：记录原有扩展启用状态，逐个临时禁用扩展，每次通过重启 Shell 建立可比的起点，保持接近的窗口数量和操作方式，比较相同时间段内的增长量，测试后恢复原来的启用状态。不要把“刚禁用后没有马上降内存”当成排除或确认某个扩展的证据。

这些长期采样和扩展对照并未在本次执行。当前已经验证的是一次有效的内存占用恢复操作；是否需要继续处理，应由后续增长趋势决定。
