<p align="center">
  <img src="./assets/Aion2Flow.png" alt="Aion2Flow" width="256">
</p>

<p align="center">
  <a href="./README.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/JIANTING-XIAO/AION2DPS/releases">
    <img alt="Release" src="https://img.shields.io/github/v/release/JIANTING-XIAO/AION2DPS?display_name=release&style=flat-square">
  </a>
  <a href="./LICENSE.txt">
    <img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square">
  </a>
</p>

**Aion2Flow** 是一款專為 **AION 2（TW）** 設計的即時戰鬥分析工具。

## 特色

- 即時戰鬥列表，顯示戰鬥計時、DPS、總傷害與貢獻占比
- 提供單一戰鬥成員的詳細面板，可查看造成與承受的傷害、治療與護盾
- 支援按技能拆分統計，包括暴擊、命中率、多段攻擊、背擊、格擋、招架、閃避、無敵等資訊
- 最近戰鬥會自動封存，可在歷史紀錄與即時視圖之間快速切換
- 介面支援繁體中文、英文與韓文

## 安全性

- 不修改遊戲檔案
- 不注入遊戲程序
- 不讀取遊戲記憶體
- 無需額外安裝 Npcap / WinPcap
- 流量分析僅在本機完成

## 下載

預編譯版本：[GitHub Releases](https://github.com/JIANTING-XIAO/AION2DPS/releases)

## 執行需求

- Windows x64
- 啟動時需要系統管理員權限
- 若從原始碼建置，需要安裝 .NET 10 SDK

## 建置

```bash
dotnet build -c Release
```

## 執行

```bash
dotnet run --project src/Aion2Flow
```

## 測試

```bash
dotnet test
```

## AOT 發佈

```bash
dotnet publish src/Aion2Flow -c Release -r win-x64 -p:PublishAot=true
```

輸出目錄：

```text
src/Aion2Flow/bin/Release/net10.0-windows/win-x64/publish/
```
