<p align="center">
  <img src="./assets/Aion2Flow.png" alt="Aion2Flow" width="256">
</p>

<p align="center">
  <a href="./README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/JIANTING-XIAO/AION2DPS/releases">
    <img alt="Release" src="https://img.shields.io/github/v/release/JIANTING-XIAO/AION2DPS?display_name=release&style=flat-square">
  </a>
  <a href="./LICENSE.txt">
    <img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square">
  </a>
</p>

**Aion2Flow** 是一款面向 **AION 2（TW）** 的实时战斗分析工具。

## 亮点

- 实时战斗列表，显示战斗计时、DPS、总伤害和贡献占比
- 提供单个战斗成员的详情面板，可查看造成与承受的伤害、治疗和护盾
- 支持按技能拆分统计，包括暴击、命中率、多段攻击、背击、格挡、招架、闪避、无敌等信息
- 最近战斗会自动归档，可在历史记录和实时视图之间快速切换
- 界面支持繁体中文、英文和韩文本地化

## 安全性

- 不修改游戏文件
- 不注入游戏进程
- 不读取游戏内存
- 无需额外安装 Npcap / WinPcap
- 流量分析仅在本机完成

## 下载

预构建版本下载地址：[GitHub Releases](https://github.com/JIANTING-XIAO/AION2DPS/releases)

## 运行要求

- Windows x64
- 启动时需要管理员权限
- 如果从源码构建，需要安装 .NET 10 SDK

## 构建

```bash
dotnet build -c Release
```

## 运行

```bash
dotnet run --project src/Aion2Flow
```

## 测试

```bash
dotnet test
```

## AOT 发布

```bash
dotnet publish src/Aion2Flow -c Release -r win-x64 -p:PublishAot=true
```

输出目录：

```text
src/Aion2Flow/bin/Release/net10.0-windows/win-x64/publish/
```
