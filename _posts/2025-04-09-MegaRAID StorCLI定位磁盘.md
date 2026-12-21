---
title: MegaRAID StorCLI定位磁盘
date: 2025-04-09+0800
categories: [运维,RAID]
tags: [MegaRAID,StorCLI,Broadcom,RAID]
description: 使用 StorCLI 命令点亮 MegaRAID/Broadcom RAID 控制器下的硬盘定位灯
---

Mega/Broadcom RAID控制器使用命令行StorCLI定位磁盘，点亮硬盘灯
```bash
storcli /{cx}/{ex}/{sx} start locate
```