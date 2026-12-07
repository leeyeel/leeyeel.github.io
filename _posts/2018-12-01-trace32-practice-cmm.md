---
layout: post
title: "TRACE32 入门（六）：把每天重复的操作写成 CMM 脚本"
date: 2018-12-01 12:00:00 +0000
permalink: /2018/12/01/trace32-practice-cmm/
categories: "嵌入式与汽车"
tags:
  - "Lauterbach"
  - "TRACE32"
  - "嵌入式调试"
description: "从一个不复位、不下载程序的 PRACTICE 脚本开始，练习 DO、PSTEP、PLIST 和 PMACRO.list。"
excerpt: "从一个不复位、不下载程序的 PRACTICE 脚本开始，练习 DO、PSTEP、PLIST 和 PMACRO.list。"
---

> 本篇是 [TRACE32 入门系列](/2018/11/26/trace32-getting-started/)的第 6 篇。

* TOC
{:toc}

第一次写 CMM，我不建议从“一键连接、擦除、烧录、开始调试”写起。先把每天重复的几步收起来，例如在已有会话里打开三个窗口。这个脚本容易检查，即使第一次写错，也不至于顺手重置目标板。

## 1. 从一个只打开窗口的脚本开始

把下面保存为 `inspect-view.cmm`。在[模拟器入门篇](/2018/11/26/trace32-getting-started/)建立会话并暂停后，在 PowerView 命令行执行 `DO inspect-view.cmm`，或用引号包住文件的完整路径。

```text
; 前提：目标会话已建立，程序已暂停
List
Register.view
Break.List
ENDDO
```

执行结束后，核对 PC 仍停在原来的位置，三个视图分别显示源码／汇编、寄存器和断点。脚本不会帮你建立连接，也不会加载符号；在未建立会话时，不要把窗口空白当成脚本没运行。

## 2. 碰到旧脚本，怎么查它走到了哪里？

- `PEDIT` 用来编辑脚本。要逐条看，用 `PSTEP inspect-view.cmm` 发起单步执行，不要先用 DO 跑完整份未知脚本。
- `PLIST` 显示脚本和当前执行位置。在这窗口设置的是**脚本断点**，不是目标 CPU 的程序断点；别到 Break.List 里找刚加的脚本断点。
- `PMACRO.list` 显示脚本调用层次和宏。脚本从正确位置跑过、用的却是错误路径时，就查宏的当前值来自外层脚本还是当前子程序。给同事分享截图前，注意隐藏本地路径、账号和环境中出现的凭证。

![PLIST 窗口与脚本断点菜单](/assets/images/trace32-series/06-plist.webp)

*图 1：PLIST 上的断点属于 PRACTICE 脚本。截图：Lauterbach [PRACTICE User’s Guide，第 19 页](https://www2.lauterbach.com/pdf/practice_user.pdf#page=19)。*

![PMACRO.list 显示脚本嵌套和宏](/assets/images/trace32-series/06-macros.webp)

*图 2：查宏值时，顺便核对它在哪一层定义。截图：Lauterbach [PRACTICE User’s Guide，第 20 页](https://www2.lauterbach.com/pdf/practice_user.pdf#page=20)。*

## 3. 真正放进项目时，把不同副作用分开

| 脚本 | 建议职责 |
| --- | --- |
| `inspect-view.cmm` | 打开窗口，不连板、不复位、不写入 |
| `symbols.cmm` | 对应镜像已经在板上，用 `Data.LOAD.Elf … /NoCODE` 载入匹配的符号 |
| `connect-<board>.cmm` | 给特定板子建立会话，明确是 Up 还是 Attach |
| `flash-<board>.cmm` | 单独烧写，标明目标、擦写范围和预先检查，不被普通查看脚本隐式调用 |

这类脚本最重要的说明是“执行前的状态要求”和“它会改什么”。先在能复位的实验环境里评审会写入或重启目标的脚本，再带到实际台架。可参考 [Lauterbach PRACTICE 视频索引](https://support.lauterbach.com/kb/articles/practice-tutorial)；其中也标明了早期视频与当前手册之间的版本差异。

上一篇：[做一次 Trace，回看停机前的执行流](/2018/11/30/trace32-first-trace/)。至此，连板、加载、观察、回放和脚本这五块就连起来了。
