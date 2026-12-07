---
layout: post
title: "TRACE32 入门（五）：做一次 Trace，回看停机前的执行流"
date: 2018-11-30 12:00:00 +0000
permalink: /2018/11/30/trace32-first-trace/
categories: "嵌入式与汽车"
tags:
  - "Lauterbach"
  - "TRACE32"
  - "嵌入式调试"
description: "用模拟器录下最近一段执行历史，读 Trace.List，再区分模拟数据与真机追踪。"
excerpt: "用模拟器录下最近一段执行历史，读 Trace.List，再区分模拟数据与真机追踪。"
---

> 本篇是 [TRACE32 入门系列](/2018/11/26/trace32-getting-started/)的第 5 篇。

* TOC
{:toc}

断点像把程序暂停拍张照片。Trace 更像行车记录仪：你要看的不是“现在是哪一行”，而是“到这里之前走了哪条路”。既然记录有容量，什么时候开始录、缓存满了以后保哪一段，就比把所有配置都勾上更重要。

## 1. 先用同一个 SRAM 示例录一小段

1. 回到[入门篇](/2018/11/26/trace32-getting-started/)里的 Arm 模拟器，启动 GNU C SRAM 示例。先停在要观察的函数之前；如果挂了会立即命中的旧断点，先确认是否有意保留。
2. 进 **Trace → Configuration**，对照官方 ISS 示例选 **Analyzer / Fifo**，按 **Init** 清空旧记录，并确认 **AutoArm** 开启。
3. **Go** 让程序跑一点，观察 Trace 状态和已用缓冲；再按 **Break**，等待记录停止。
4. 打开 **Trace → List → Default**。先找停机前的几条记录，核对地址、显示的函数和访问类型。模拟器里能看见的逐指令或数据访问细节，不保证你的实板也能记录。

![Trace 窗口的 Arm 状态和已用缓存](/assets/images/trace32-series/05-record.webp)

*图 1：录制时先看状态和 used，不要在缓冲区没有数据时分析列表。截图：Lauterbach [Trace Tutorial，第 8 页](https://www2.lauterbach.com/pdf/trace_tutorial.pdf#page=8)。*

## 2. Fifo 和 Stack 怎么选

- **偶发故障，想看报错前最后一段**：用 Fifo，满了会覆盖最早的数据。关键是故障发生后尽快停录，别把有用的一段覆盖掉。
- **想看启动初期，后面的不重要**：可考虑 Stack，保留开始录之后直到缓冲区填满的那段。不要把 “没有更晚的记录” 解释为 “程序没有继续跑”。
- **想看总耗时或调用次数**：先确认记录覆盖了要统计的区间，再用函数运行时间视图。函数可能在采集开始前已进入，或结束时还没返回，统计边界要算进去。

![Trace.Statistic.Func 的函数运行时间和调用次数统计](/assets/images/trace32-series/05-runtime.webp)

*图 2：先确定采集区间，再看函数统计。截图：Lauterbach [Trace Tutorial，第 13 页](https://www2.lauterbach.com/pdf/trace_tutorial.pdf#page=13)。*

## 3. 换到真机时不要照抄这套配置

先确认芯片提供的是哪种 Trace 源、记录存在片上还是外部工具、板子引出了哪组信号，以及目标能提供的是指令流、数据访问还是事件。不清楚的话先读相应处理器与探头手册，而不是套用 ISS 的 Analyzer 配置。对于耗时，模拟器里的数字也不能当成板子真实性能。

第一次做 Trace，自己能回答这三个问题就算通过：**缓存里保留的是哪一段？这些记录是什么事件？它们是否覆盖了故障发生前后的区间？** 进一步的触发、过滤、保存与离线回放可看 [Lauterbach Trace Tutorial](https://www2.lauterbach.com/pdf/trace_tutorial.pdf)。

上一篇：[断在哪里，谁写了这个变量？](/2018/11/29/trace32-breakpoints-and-variables/)。下一篇：[把每天重复的操作写成 CMM 脚本](/2018/12/01/trace32-practice-cmm/)。
