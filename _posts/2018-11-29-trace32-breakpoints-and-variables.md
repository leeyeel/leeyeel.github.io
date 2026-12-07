---
layout: post
title: "TRACE32 入门（四）：断在哪里，谁写了这个变量？"
date: 2018-11-29 12:00:00 +0000
permalink: /2018/11/29/trace32-breakpoints-and-variables/
categories: "嵌入式与汽车"
tags:
  - "Lauterbach"
  - "TRACE32"
  - "嵌入式调试"
description: "用程序断点和写断点回答不同问题，并把 Watch、寄存器和原始内存放在一起看。"
excerpt: "用程序断点和写断点回答不同问题，并把 Watch、寄存器和原始内存放在一起看。"
---

> 本篇是 [TRACE32 入门系列](/2018/11/26/trace32-getting-started/)的第 4 篇。

* TOC
{:toc}

假设一个数组元素明明该是 0，却偶尔变成 1。程序跑一遍后再看 Watch，只能证明值变了；要找是谁改的，更合适的办法是让 CPU 在那次写入附近停下来。

## 1. 两种断点不是一回事

| 想知道什么 | 操作 |
| --- | --- |
| 有没有走到这个函数？ | `Break.Set sieve /Program`，换成示例中有的函数名 |
| 谁写了数组中的第 4 个元素？ | 在当前上下文中变量可用且硬件支持时，试 `Var.Break.Set flags[3] /Write` |
| 设完到底启用没有？ | `Break.List`，看类型、方法、状态和最终地址 |

先在[总入口](/2018/11/26/trace32-getting-started/)的 Arm SRAM 示例里停到目标函数，确认 `flags` 可用且确实还会再写该元素，再设写断点。按 Go 后记录停机原因、PC 和调用栈，定位到对应的写指令。不同核报告数据断点的位置不一定完全相同，**不要只把高亮那一行当作写入证据**；同时看反汇编和上一条指令。

![Break.List 中的 Program、Write、SOFT 和 ONCHIP](/assets/images/trace32-series/04-breakpoints.webp)

*图 1：Program/Write 是断点类型，SOFT/ONCHIP 是实现方法，不是同一列。截图：Lauterbach [Debugger Tutorial，第 21 页](https://www2.lauterbach.com/pdf/debugger_tutorial.pdf#page=21)。*

## 2. 断点没有停，按下面顺序检查

1. 先核对函数是不是实际执行了，当前所选核和 ELF 对不对。把断点放在能对应到机器指令的地方，而不是注释或空行。
2. **SOFT** 通常要改写目标指令，不能把 RAM 上可行的设法直接用于 Flash 或只读区。**ONCHIP** 不靠改写指令，却会占用有限的片上比较器。去 Break.List 查方法，必要时先移除无关断点。
3. 数据断点要核对实际地址、访问宽度，以及是否真的发生了访问。编译器有可能把一个值保留在寄存器中。另一个核或 DMA 写入某地址，也不保证当前核的数据断点会感知到。

## 3. Watch 显示 1，内存窗口为什么是另一串数？

**Watch** 按 C 类型和当前作用域解释变量；**Data.dump** 显示地址处的原始数据。它们在“看的是同一个对象、同一个时间点、同一种字节序和访问宽度”时，才能互相对照。读 RAM 时可以切 Byte 看逐字节内容；读外设时先查手册，有些状态寄存器一读就会清零，开自动刷新反而改变现场。

![Data.dump 切换为 Byte 显示逐字节内存数据](/assets/images/trace32-series/04-dump.webp)

*图 2：先确认地址与显示宽度，再解读内存。截图：Lauterbach [Debugger Tutorial，第 30 页](https://www2.lauterbach.com/pdf/debugger_tutorial.pdf#page=30)。*

练习最后只保留一个程序断点和一个数据断点，分别说出它们什么时候命中。硬件支持的选项参见 [Break 命令参考](https://www2.lauterbach.com/pdf/general_ref_b.pdf)和[官方断点视频](https://support.lauterbach.com/kb/articles/using-breakpoints-in-trace32)。

上一篇：[ELF 已加载，为什么还是看不到源码？](/2018/11/28/trace32-elf-and-source/)。下一篇：[做一次 Trace，回看停机前的执行流](/2018/11/30/trace32-first-trace/)。
