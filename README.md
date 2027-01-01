# 认知功能测评系统 / Cognitive Assessment System

基于 Creyos（原 Cambridge Brain Sciences）12 项核心任务构建的本地离线认知测评平台，共集成 14 项任务，支持本地结果保存与 Excel 导出。

> **授权提示：本软件非开源。个人使用须事先联系作者取得授权，严禁任何商业使用。详情见 [LICENSE](./LICENSE)。**

---

## 功能概览

- **14 项认知任务**：Stroop 色词测试、数字广度（倒序）、空间广度、Number Ladder、Paired Associates、Token Search、Odd One Out、Spatial Planning、Rotations、Polygons、Double Trouble、Feature Match、Grammatical Reasoning、SART。
- **完全本地运行**：双击 `index.html` 即可使用，无需服务端、数据库、联网或安装。
- **可视化图例与来源标注**：首页每项任务配有刺激材料示意图与基于《Creyos Science Overview》的范式来源说明。
- **结果管理**：测试结果保存在本机浏览器，支持单任务导出与全局汇总导出为 `.xlsx`（含汇总表与试次明细）。

## 文件清单

| 文件 | 说明 |
|---|---|
| `index.html` | 平台主页面（全部界面、任务逻辑、样式） |
| `xlsx.full.min.js` | 本地 SheetJS 库，Excel 导出所必需，**请勿删除** |
| `LICENSE` | 授权条款：个人使用须经作者授权，禁止商业使用 |
| `README.md` | 本说明文件 |

## 使用方法

1. 将本仓库全部文件下载到同一文件夹（务必保持 `index.html` 与 `xlsx.full.min.js` 在同一目录）。
2. 双击 `index.html`，用浏览器打开即可开始测评。
3. 完成后点击「导出 Excel」，文件会下载到浏览器默认下载目录；也可在「结果管理」中批量汇总导出。

> 若启用 GitHub Pages，仓库根目录的 `index.html` 可直接作为站点首页访问。

## 授权与联系

**Copyright © 2026 Shisheng Chen. All rights reserved.**

- **个人 / 教学 / 科研使用**：须事先联系作者并取得书面授权。请通过本仓库 Issues / Discussions 与作者联系。
- **商业使用**：严格禁止，包括销售、商业机构部署、收费服务、SaaS 及商业产品集成等。

完整条款见 [LICENSE](./LICENSE)。

## 免责声明

本平台为研究与教育用途的本地化实现，数据仅保存在本机浏览器，不上传网络。"Creyos" 与 "Cambridge Brain Sciences" 为 Creyos Health Inc. 的商标；本平台非 Creyos 官方产品，不提供常模百分位或临床诊断，亦不构成医疗建议。按"现状"（AS IS）提供，不附带任何担保。
