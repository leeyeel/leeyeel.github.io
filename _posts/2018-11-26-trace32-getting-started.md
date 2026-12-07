---
layout: post
title: "劳德巴赫 TRACE32 入门：从第一个断点到 Trace"
date: 2018-11-26 12:00:00 +0000
permalink: /2018/11/26/trace32-getting-started/
categories: "嵌入式与汽车"
tags:
  - "Lauterbach"
  - "TRACE32"
  - "嵌入式调试"
description: "用 TRACE32 PowerView 和 Arm 模拟器练习断点、变量观察与 Trace，再上手真机的 Up、Attach 和 ELF 符号加载。"
excerpt: "没有探头也能学：用 Arm 模拟器跑一次官方示例，再理解真机调试中哪些操作会复位或写入目标。"
---

第一次用劳德巴赫 TRACE32，不用先买探头。用 Arm 模拟器跑一个程序，让它在断点停下来，再观察变量和执行记录，就能走通最基本的调试流程。

**TRACE32** 是 Lauterbach（劳德巴赫，也常写作劳特巴赫）的嵌入式调试工具系列，**PowerView** 是电脑上的调试软件。真机靠探头通过 JTAG、SWD 等接口连接；模拟器则在电脑上执行指令，适合练操作，不用来验证真实外设和板上时序。

## 1. 十分钟：用 Arm 模拟器命中第一个断点

1. 从 [Lauterbach 下载中心](https://www.lauterbach.com/support-and-training/downloads) 获取 PowerView 或评估包。启动 Arm 版 PowerView 时选择 **Instruction Set Simulator**；Windows 也可用 T32Start，经典配置则在独立配置块中设 `PBI=SIM`。详见[模拟器启动说明](https://support.lauterbach.com/kb/articles/how-can-start-start-trace32-in-simulator-mode)。
2. 打开 **File → Search for Script**，搜索 `compiler demo`，选择 **GNU C Example for SRAM**。如果弹出 **PSTEP** 窗口，点 **Continue**。让示例脚本配置 CPU 和加载程序，不必再手工复位。
3. 打开 **View → List Source**，在一条还没执行的语句上设程序断点。示例里如果有 `sieve`，可在 PowerView 命令行依次输入下面三条：

```text
Break.Set sieve /Program
Break.List
Go
```

命中后，在源码窗口确认停在哪一行。按 **Step** 进入函数，或按 **Step Over** 跨过函数调用；再用 **Var → Watch** 看变量，例如在作用域内观察 `flags`。想同时看 C 和汇编，切换到混合显示模式。

![PowerView 搜索 compiler demo，在列表中找到 GNU C Example for SRAM](/assets/images/trace32-intro/02-compiler-demo.webp)

*图 1：查找模拟器示例。截图：Lauterbach [Trace Tutorial，2026-09，第 5 页](https://www2.lauterbach.com/pdf/trace_tutorial.pdf#page=5)。*

## 2. 换到真机：先确定要不要复位、要不要写内存

按板卡和探头手册确认芯片型号、目标核、JTAG/SWD 接口和供电。优先用匹配板卡的启动脚本，先读一眼有没有复位或烧录动作，再运行。

| 你要做什么 | PowerView 操作 | 会改变什么 |
| --- | --- | --- |
| 从复位附近开始调试 | `SYStem.Up` | 通常复位目标核，再建立调试连接；具体行为取决于芯片和脚本 |
| 接入正在运行的固件 | `SYStem.Mode Attach` | 用于接入已有现场；之后按 **Break** 仍会停核，不是无扰观察 |
| 调试板上已有的固件 | `Data.LOAD.Elf "app.elf" /NoCODE` | 只加载符号，不把程序写入目标；ELF 必须和板上的镜像匹配 |
| 把实验程序载入 RAM | `Data.LOAD.Elf "demo.elf"` | 会向目标内存写入 ELF 段；先停核并确认链接地址在可写 RAM |

Flash 不用上表的 RAM 例子来烧，走板卡对应的 Flash 脚本，先确认擦写范围。实板有待保留的故障现场时，别为了“试一下连接”先执行 Up。参见官方 [Arm: Attach or Up](https://repo.lauterbach.com/projects_download/training_manuals/arm_attach_or_up.pdf)。

## 3. 调试时先打开这三个视图

- **Break.List**：看断点的地址、类型和方法。**Program** 是执行到这里停；**Write** 是写到这个位置时停。**SOFT** 通常会替换指令；**ONCHIP** 使用芯片的硬件比较资源，数量有限。查“谁改了变量”，可以在目标核支持时试 `Var.Break.Set flags[3] /Write`，换成你实际要观察的变量。
- **Var.Watch / Register.view**：前者看带类型的 C 变量，后者看 PC、SP 等寄存器。局部变量看不到时，先检查作用域、当前栈帧和编译优化。
- **Data.dump**：看指定地址的原始内存。读普通 RAM 和读外设寄存器不是一回事；后者可能有读清除等副作用，不要随手开启自动刷新。

![Break.List 的断点地址、类型、方法和启用状态](/assets/images/trace32-intro/03-break-list.webp)

*图 2：断点没命中，先看地址和方法两列。截图：Lauterbach [Debugger Tutorial，2026-09，第 21 页](https://www2.lauterbach.com/pdf/debugger_tutorial.pdf#page=21)。*

## 4. 用 Trace 看“停下来之前发生了什么”

断点给你一个现场，Trace 给你一段历史。在同一个 SRAM 示例里，打开 **Trace → Configuration**，用官方示例的 **Analyzer / Fifo** 配置，点 **Init** 清空缓存。确认 **AutoArm** 开启后，按 **Go** 跑一小段，再按 **Break**。停止记录后打开 **Trace → List → Default**，对照记录里的取指、数据访问和源码。

Fifo 满后覆盖最旧记录，适合看停机前最近一段。上实板时，先确认芯片追踪源和探头支持的采集方式，别照抄模拟器配置，也别把模拟器显示的耗时当成实板性能。

![Trace.List 对照取指、数据访问、汇编与源码](/assets/images/trace32-intro/06-trace-results.webp)

*图 3：从 Trace 列表回看停机前的执行过程。截图：Lauterbach [Trace Tutorial，2026-09，第 10 页](https://www2.lauterbach.com/pdf/trace_tutorial.pdf#page=10)。*

**练到这里就够入门了。** 下一次连接真机，先问自己：我连的是哪个核？手上的 ELF 和板上镜像是否一致？这个操作是看状态，还是会改变状态？能答清楚这三件事，比记一长串命令有用。

原版文章：[Lauterbach Trace32 工具入门：功能与调试场景介绍](/2018/11/25/Lauterbach/)。


## TRACE32 入门系列

从接线、符号到断点、Trace 和脚本，可以按顺序练，也可以按眼下的问题跳读。续篇是后来补写的，按原系列归入 2018 年。

1. [从第一个断点到 Trace](/2018/11/26/trace32-getting-started/)（2018-11-26，本篇）
2. [真机连不上，先查哪一段？](/2018/11/27/trace32-connect-target/)（2018-11-27）
3. [ELF 已加载，为什么还是看不到源码？](/2018/11/28/trace32-elf-and-source/)（2018-11-28）
4. [断在哪里，谁写了这个变量？](/2018/11/29/trace32-breakpoints-and-variables/)（2018-11-29）
5. [做一次 Trace，回看停机前的执行流](/2018/11/30/trace32-first-trace/)（2018-11-30）
6. [把每天重复的操作写成 CMM 脚本](/2018/12/01/trace32-practice-cmm/)（2018-12-01）
