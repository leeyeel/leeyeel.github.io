---
layout: post
title: "UDS 诊断入门：从 ISO-TP 抓包到 DTC 表，怎么定位 0x19 的问题（Part V）"
date: 2019-03-06 20:36:20
categories: "嵌入式与汽车"
tags:
  - "UDS"
  - "DTC"
  - "ISO14229"
  - "汽车诊断"
description: "用原创离线报文串起 0x19 读故障流程，区分 ISO-TP 分帧、UDS 状态掩码和 ECU 记录配置。"
excerpt: "用原创离线报文串起 0x19 读故障流程，区分 ISO-TP 分帧、UDS 状态掩码和 ECU 记录配置。"
mathjax: false
---

> 这是 2019 年 UDS DTC 系列的补录，归档日期沿用原系列。正文沿用 ISO 14229-1:2013 的阅读顺序，后续版本差异另作说明。报文与数值均为教学示例，不代表某款 ECU。

前几篇按子功能介绍。这一篇只做一件事：手上有一段记录，怎样把它整理成一张可信的故障表？以下是手工构造的离线样例，不是某款车的实测报文。

## 1. 先分清三层

| 层次 | 在这次排查里负责什么 |
| --- | --- |
| CAN | 帧的传递与标识；CAN ID 不是 DTC |
| ISO-TP（ISO 15765-2） | 应用报文的长度、分帧、序号和流控 |
| UDS（ISO 14229） | 请求服务、使用哪种过滤、返回哪些诊断数据 |

假设抓包已确认是经典 CAN、普通寻址，示例省略 CAN ID，`00` 为教学填充：

```text
方向              CAN 数据
客户端 → ECU      03 19 02 08 00 00 00 00    单帧：3 字节 UDS 请求
ECU → 客户端      10 0B 59 02 7F 11 22 33    首帧：UDS 总长 11
客户端 → ECU      30 00 00 00 00 00 00 00    流控，不是 UDS 响应
ECU → 客户端      21 09 22 33 44 08 00 00    连续帧：序号 1
```

按首帧给出的总长取出 11 个字节，丢掉传输头和填充：

```text
59 02 7F | 11 22 33 09 | 22 33 44 08
```

`59 02` 是 `19 02` 的正响应；`7F` 出现在第三字节，是状态可用掩码。**如果整个 UDS 载荷以 `7F 19 …` 开头，才是针对 `0x19` 的否定响应。** 例如 `7F 19 78` 表示 ECU 已收到请求，尚未给出最终响应；它不是空故障列表。完全没收到 UDS 响应则是另一个问题，应先看寻址、传输和超时。

## 2. 离线解码时，先检查长度再循环

下面只接受已完成 ISO-TP 重组的 `0x19 0x02` 正响应，不连接设备、不发送报文：

```python
def decode_1902(payload):
    if len(payload) < 3 or payload[:2] != bytes.fromhex("59 02"):
        raise ValueError("不是完整的 0x19 0x02 正响应")
    avail, body = payload[2], payload[3:]
    if len(body) % 4:
        raise ValueError("DTC 列表不是完整的 4 字节记录")
    rows = []
    for i in range(0, len(body), 4):
        dtc, status = body[i:i+3], body[i+3]
        if dtc == b"\x00\x00\x00" and status == 0:
            continue  # 旧版分页场景的空占位；不是 CAN 填充
        rows.append((dtc.hex().upper(), status))
    return avail, rows

assert decode_1902(bytes.fromhex("59 02 7F 11 22 33 09 22 33 44 08")) == (
    0x7F, [("112233", 0x09), ("223344", 0x08)]
)
```

两条都命中 `08`，而第一条还置了 bit 0。保留原始 Status 字节，再判断所需位是否可用，比在解析阶段把不同状态合成一个“有／无故障”靠谱。响应只有 `59 02 7F` 时，是可解析的空列表；短了一截或记录长度不整齐，则不是。

## 3. 出问题时，我会按这张表往回找

| 现象 | 先看的地方 |
| --- | --- |
| 只有首帧，没有连续帧 | 流控、后续帧、寻址和日志是否捕获完整 |
| 收到 `7F 19 xx` | 解码 NRC，确认这是等待还是最终否定响应 |
| 有合法列表但没有预期 DTC | ECU、记忆区、掩码、操作周期和状态可用位 |
| 能读 DTC，不能解释快照 | 对应的记录号、DID 数据字典、长度与字节序 |
| 两次查到的数量不同 | 是否同一过滤、同一存储，以及状态是否已改变 |

Part I 提到的分页缓冲，可以把它理解成**服务端分段准备一条响应**，不是诊断仪要主动翻下一页。这和 ISO-TP 在总线上分帧是两件事。旧版描述中的全零记录属于 UDS 层的占位；而 CAN 帧末尾补的 `00` 属于传输帧长度之外。这两种零不能用同一段“去掉结尾所有零”的逻辑处理。

读到结果后，留下原始帧、重组载荷、查询条件和当时状态。下一次复看时，这四样通常比只保存一串故障码更有价值。

参考：[ISO 14229-1:2013](https://www.iso.org/standard/55283.html)、[ISO 14229-3:2022](https://www.iso.org/standard/77323.html)；[Linux 内核 ISO-TP 文档](https://docs.kernel.org/networking/iso15765-2.html)；[AUTOSAR DCM R24-11](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticCommunicationManager.pdf)。

## 系列文章

- [Part I：读 DTC 数量、列表与快照（0x00–0x07）](/2019/03/02/UDS-DTC-introduction/)
- [Part II：严重程度、支持清单与故障顺序（0x08–0x0E）](/2019/03/03/UDS-DTC-severity-and-history/)
- [Part III：镜像、排放、永久状态和 FDC（0x0F–0x15）](/2019/03/04/UDS-DTC-memory-and-counters/)
- [Part IV：扩展记录、用户存储和 WWH-OBD（0x16–0x19、0x42、0x55）](/2019/03/05/UDS-DTC-records-and-wwh-obd/)
- **Part V：从 ISO-TP 抓包到离线 DTC 解码（本文）**
