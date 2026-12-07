---
layout: post
title: "TRACE32 入门（三）：ELF 已加载，为什么还是看不到源码？"
date: 2018-11-28 12:00:00 +0000
permalink: /2018/11/28/trace32-elf-and-source/
categories: "嵌入式与汽车"
tags:
  - "Lauterbach"
  - "TRACE32"
  - "嵌入式调试"
description: "区分下载程序和只加载符号，并排查 ELF 版本、源文件路径、优化级别与调用栈。"
excerpt: "区分下载程序和只加载符号，并排查 ELF 版本、源文件路径、优化级别与调用栈。"
---

> 本篇是 [TRACE32 入门系列](/2018/11/26/trace32-getting-started/)的第 3 篇。

* TOC
{:toc}

最容易让人误判的一种情况是：PowerView 已经显示函数名，单步却总跳到看起来不该去的行。函数名存在，只能说明调试器读到了某些符号，不证明板上的机器码和你电脑上的源码、ELF 对得上。

## 1. 先确认你到底想加载什么

```text
; 板上已经运行对应构建，只在调试器里加载符号
Data.LOAD.Elf "app.elf" /NoCODE

; 仅用于已确认链接到可写 RAM 的实验程序，先暂停目标
Data.LOAD.Elf "ram-demo.elf"
```

第一条不向板上下载代码，适合在初步保留现场后加载匹配符号。它也不会帮你判断版本是否相同。第二条会向目标内存装载 ELF 中可加载的程序段，不是“打开一个文件看看”。Flash 要用匹配板卡的烧录流程，不要用上面这条 RAM 示例来试探地址。命令选项见 [TRACE32 Data 命令参考](https://www2.lauterbach.com/pdf/general_ref_d.pdf)。

## 2. 先看地址，再修源码路径

1. **确认构建身份**：优先从发布产物或 CI 找到那次构建对应的 ELF、源代码版本和链接映射。不要在手头的工作区重新编译一个同名文件就算匹配。
2. **找一处确定的地址**：在寄存器窗口读 PC，在 mixed 或 ASM 模式查看附近指令。再用固件的 map 或符号表核对预期位置。遇到 bootloader、多个镜像或 RAM 重定位，先查映射关系，再决定符号要怎么加载；不要只因为“偏了一段”就套用任意偏移。
3. **最后修路径**：如果函数、地址和行号对得上，但 PowerView 提示找不到源文件，检查 DWARF 里的编译机路径。比如构建机把仓库放在 `/build/firmware`，你本机的同版本源码在 `/home/me/src/firmware`，可用：

```text
sYmbol.SourcePATH.Translate "/build/firmware" "/home/me/src/firmware"
```

有相对路径时，查 [sYmbol.SourcePATH.SetBaseDir 和 Translate 的官方说明](https://www2.lauterbach.com/pdf/general_ref_s.pdf#page=266)。这只解决“源码在哪里”，不能修复“版本不对”。

![PowerView 的 mixed 模式在一个窗口内显示 C 源码和汇编](/assets/images/trace32-series/03-mixed-source.webp)

*图 1：看起来跳行时，切到混合视图，先弄清实际执行了哪条指令。截图：Lauterbach [Debugger Tutorial，第 15 页](https://www2.lauterbach.com/pdf/debugger_tutorial.pdf#page=15)。*

## 3. 有符号不代表每个变量都能看到

优化构建里，有的变量不再占一个稳定的地址，有的函数被内联，几个 C 语句也可能合成一段指令。先看当前栈帧，再看局部变量，不要因此认定 Watch 读错了。为了熟悉工具，可以自己编一个带 `-g` 的低优化实验版本作对照；正式故障只在优化版本上出现时，还是得回到原始产物。

![从调用栈窗口查看当前函数与调用者](/assets/images/trace32-series/03-stack.webp)

*图 2：调用栈用来找“是谁调用到这里”，局部变量则与所选帧有关。截图：Lauterbach [Debugger Tutorial，第 17 页](https://www2.lauterbach.com/pdf/debugger_tutorial.pdf#page=17)。*

做完后，用三句话验收：**这是哪个构建？这是哪个核的哪个地址？PowerView 打开的是哪一版源码？** 三个答案都说得清楚，再开始下断点。

上一篇：[真机连不上，先查哪一段？](/2018/11/27/trace32-connect-target/)。下一篇：[断在哪里，谁写了这个变量？](/2018/11/29/trace32-breakpoints-and-variables/)。
