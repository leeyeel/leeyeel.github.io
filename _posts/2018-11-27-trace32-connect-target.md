---
layout: post
title: "TRACE32 入门（二）：真机连不上，先查哪一段？"
date: 2018-11-27 12:00:00 +0000
permalink: /2018/11/27/trace32-connect-target/
categories: "嵌入式与汽车"
tags:
  - "Lauterbach"
  - "TRACE32"
  - "嵌入式调试"
description: "从 PowerView 到探头、从探头到目标核，分层排查连接故障，并理解 Up 和 Attach 的区别。"
excerpt: "从 PowerView 到探头、从探头到目标核，分层排查连接故障，并理解 Up 和 Attach 的区别。"
---

> 本篇是 [TRACE32 入门系列](/2018/11/26/trace32-getting-started/)的第 2 篇。

* TOC
{:toc}

第一次接 TRACE32，我建议先别连着点五次 **Up**。电脑能找到探头、探头能感知板子上电、调试器能访问 CPU，是三件不同的事。只要把这三段分开，就不容易在接线问题上反复改软件。

## 1. 从状态栏判断卡在哪一段

| 看到什么 | 先查什么 |
| --- | --- |
| PowerView 找不到探头 | USB 或网线、探头供电、启动时选的连接方式；先不改 CPU 型号 |
| PowerView 已显示探头，但状态为 `power down` | 目标板是否上电、参考电压是否到探头、地和连接器方向是否正确 |
| 状态是 `system down`，执行 Up 才报错 | 板上调试接口、CPU 型号、目标核、板级脚本、复位状态及调试授权 |
| 连接已建立，但源码停的位置不对 | 先看目标核与 PC，再查 [ELF 和源码是否匹配](/2018/11/28/trace32-elf-and-source/) |

![PowerView 状态栏显示 power down](/assets/images/trace32-series/02-link-state.webp)

*图 1：PowerView 已经打开，底部仍然显示目标侧的 power down。截图：Lauterbach [Debugger Tutorial，第 7 页](https://www2.lauterbach.com/pdf/debugger_tutorial.pdf#page=7)。*

在台架上按板卡和探头的接线要求操作，不把某块板的引脚或电压照搬到另一块板。报 `target reset detected` 时，我会先记录报错，再排查板子是否一直在复位、供电是否掉压、复位线是否符合板卡设计，而不是先禁用复位检测。[Lauterbach 的报错说明](https://support.lauterbach.com/kb/articles/arm-system-up-system-mode-attach-returns-target-reset-detected)也把这些作为优先检查项。

## 2. 先决定有没有东西要保留

- **新板或允许重新启动的实验板**：一般用 `SYStem.Up`。它通常会复位目标，并建立调试通信；是不是停在复位向量、复位涉及哪些核，要以板卡脚本和架构手册为准。
- **板上正在跑，故障现场还在**：先评估能不能用 `SYStem.Mode Attach`。它是接入已有运行状态的办法，但不是“保证无扰”；接入后按 **Break** 还是会停核。特别是看门狗、通信和外设不会因为 CPU 停了就自动一起暂停。
- **不确定时**：先翻匹配芯片和板子的启动脚本。看看它是不是会重置目标、加载镜像、改时钟或烧写 Flash。别只看脚本文件名。

![SYStem 窗口中的 CPU、调试模式和时钟选项](/assets/images/trace32-series/02-system.webp)

*图 2：在 SYStem 窗口确认 CPU 和 Mode。这里是手册里的 Arm 示例，不是一套通用默认值。截图：Lauterbach [Debugger Tutorial，第 11 页](https://www2.lauterbach.com/pdf/debugger_tutorial.pdf#page=11)。*

## 3. 怎么算真正连上

选中正确的目标核。如果测试允许停核，就暂停一次，在寄存器窗口确认 PC 可读、源码或反汇编窗口能定位到合理位置。做不到这一步，先别去试烧录。做到这一步，也还不能说明手上的 ELF 和板上程序是同一个版本，那是下一篇要解决的问题。

用手头允许调试的开发板做练习：在纸上写下“预期连接方式、目标核、是否允许复位、是否允许暂停”，再对照 [Arm Debugger: Attach or Up](https://repo.lauterbach.com/projects_download/training_manuals/arm_attach_or_up.pdf) 选操作。第一次连接先做到会区分问题属于哪一层，就已经够用。

上一篇：[从第一个断点到 Trace](/2018/11/26/trace32-getting-started/)。下一篇：[ELF 已加载，为什么还是看不到源码？](/2018/11/28/trace32-elf-and-source/)。
