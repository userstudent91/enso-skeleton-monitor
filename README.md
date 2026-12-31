# 🌊 ENSO 骨架实时监测系统

> **ENSO Skeleton Real-Time Monitor**
> 对热带太平洋 EOF1 型骨架的每一个节点做特定标记的实时监测网页系统

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-在线访问-brightgreen)](https://userstudent91.github.io/enso-skeleton-monitor/)
[![Data Source](https://img.shields.io/badge/数据源-NOAA%20CPC-blue)](https://www.cpc.ncep.noaa.gov/data/indices/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)](https://www.python.org/)
[![No Dependencies](https://img.shields.io/badge/前端依赖-零依赖-orange)]()

---

## 📋 目录

- [项目简介](#-项目简介)
- [在线演示](#-在线演示)
- [核心功能](#-核心功能)
- [骨架节点定义](#-骨架节点定义)
- [标记规则](#-标记规则)
- [监测指标](#-监测指标)
- [文件结构](#-文件结构)
- [快速开始](#-快速开始)
- [部署到 GitHub Pages](#-部署到-github-pages)
- [自动更新机制](#-自动更新机制)
- [科学背景](#-科学背景)
- [技术栈](#-技术栈)
- [常见问题](#-常见问题)
- [许可证](#-许可证)

---

## 🎯 项目简介

ENSO（厄尔尼诺-南方涛动）是热带太平洋最重要的海气耦合现象。本项目基于 **NOAA CPC 实时海温指数**，构建了一套**骨架节点实时监测系统**：

- 🦴 将热带太平洋 EOF1 主模态抽象为 **12 个骨架节点**（赤道带 6 个 + 南北离赤道带各 3 个）
- 🏷️ 对**每一个骨架节点**赋予特定标记：编号徽章 + 纬带形状 + 距平填色 + 警戒环 + 强度半径
- 📊 实时监测三类几何指标：**异常重心西移/东移**、**南北跨度收缩/扩张**、**EP/CP 再平衡**
- 🔄 支持三种打开方式：双击独立网页 / 本地服务实时页 / GitHub Pages 在线页

---

## 🌐 在线演示

**GitHub Pages 在线访问：**

👉 https://userstudent91.github.io/enso-skeleton-monitor/

> 无需安装任何软件，浏览器直接打开即可。

---

## ✨ 核心功能

| 功能 | 说明 |
|------|------|
| 🦴 骨架节点地图 | 12 个节点按经纬度定位，SVG 矢量渲染，支持悬停查看详细信息 |
| 🏷️ 五重特定标记 | 每个节点拥有唯一编号、纬带形状、距平颜色、警戒环、强度半径 |
| 📈 逐点时间序列 | 每个节点独立展示 24 个月距平变化曲线 |
| 📊 几何指标卡片 | 异常重心经度、南北跨度、EP/CP 强度比、主导周期 |
| 🔔 警戒分级 | 正常 / 注意 / 警戒 / 严重 四级，警戒级以上脉冲动画 |
| 🔄 实时刷新 | 页面每 60 秒自动重载数据；后台循环每 6 小时抓取 NOAA 最新指数 |
| 📱 响应式布局 | 适配桌面与手机浏览器 |
| 📦 独立网页 | 单文件内嵌全部数据，双击即可打开，无需服务器 |

---

## 🦴 骨架节点定义

骨架节点对齐 ENSO 系列实验报告面板 3 的「EOF1 骨架」概念，覆盖热带太平洋关键区域：

| 节点 ID | 名称 | 经度 | 纬度 | 纬带 | 主要权重区域 |
|:---:|------|:---:|:---:|:---:|------|
| S01 | 西太平洋暖池节点 | 130°E | 0° | 赤道 | Niño4 (85%) |
| S02 | 日界线节点 | 180°E | 0° | 赤道 | Niño3.4 (55%) + Niño4 (40%) |
| S03 | 赤道中太平洋节点 | 190°E | 0° | 赤道 | Niño3.4 (75%) |
| S04 | 赤道中东太平洋节点 | 210°E | 0° | 赤道 | Niño3 (45%) + Niño3.4 (45%) |
| S05 | 赤道东太平洋节点 | 240°E | 0° | 赤道 | Niño3 (70%) |
| S06 | 赤道远东太平洋节点 | 270°E | 0° | 赤道 | Niño1+2 (75%) |
| S07 | 北离赤道中太平洋节点 | 200°E | 10°N | 北带 | Niño3.4 (70%) |
| S08 | 南离赤道中太平洋节点 | 200°E | 10°S | 南带 | Niño3.4 (70%) |
| S09 | 北离赤道东太平洋节点 | 240°E | 10°N | 北带 | Niño3 (70%) |
| S10 | 南离赤道东太平洋节点 | 240°E | 10°S | 南带 | Niño3 (70%) |
| S11 | 北离赤道西太平洋节点 | 150°E | 10°N | 北带 | Niño4 (80%) |
| S12 | 南离赤道西太平洋节点 | 150°E | 10°S | 南带 | Niño4 (80%) |

> 节点距平 = Σ（区域权重 × 该区域月距平）× 纬带缩放系数

---

## 🏷️ 标记规则

每个骨架节点拥有 **五重特定标记**，确保逐点可区分：

### 1️⃣ 编号徽章
- 唯一 ID（S01–S12），悬浮于标记正上方
- 徽章边框颜色与警戒级联动

### 2️⃣ 纬带形状
| 纬带 | 形状 | 节点 |
|------|:---:|------|
| 赤道带（0°） | ● 圆形 | S01–S06 |
| 北离赤道带（10°N） | ▲ 上三角 | S07, S09, S11 |
| 南离赤道带（10°S） | ▼ 下三角 | S08, S10, S12 |

### 3️⃣ 距平填色
- 冷距平 → 蓝色（#2166AC）
- 暖距平 → 红色（#B2182B）
- 零距平 → 灰白色（#F7F7F7）
- 满量程：±2.5°C

### 4️⃣ 警戒外环
| 等级 | 阈值（\|距平\|） | 环色 | 动画 |
|:---:|:---:|:---:|:---:|
| 正常 | < 0.5°C | 灰色 #94A3B8 | 无 |
| 注意 | 0.5–1.0°C | 黄色 #F59E0B | 无 |
| 警戒 | 1.0–1.5°C | 红色 #EF4444 | 脉冲 |
| 严重 | ≥ 1.5°C | 深红 #991B1B | 脉冲 |

### 5️⃣ 强度半径
- 基础半径 6 px，最大 12 px
- 随 |距平| 线性放大：`r = 6 + 6 × min(|a| / 2.5, 1.0)`

### 悬停信息
鼠标悬停任意节点可查看：
- 节点名称与位置（经度/纬度）
- 当前距平值与 3 个月趋势
- 位相判定（El Niño / La Niña / 中性）
- 警戒等级
- EOF1 型区域权重明细

---

## 📊 监测指标

### 盆地级指标

| 指标 | 定义 | 用途 |
|------|------|------|
| ONI | Niño3.4 三月滑动均值 | 判定 ENSO 位相（±0.5°C 阈值） |
| 位相 | ONI ≥ +0.5 → El Niño；≤ −0.5 → La Niña | 当前状态 |
| 进行中事件 | 连续 ≥5 个月 \|距平\| ≥ 0.5°C | 事件追踪 |
| 主导周期 | Niño3.4 距平自相关首峰 | 周期诊断（参考报告面板 1） |

### 几何指标（对齐报告面板 3 三阶段诊断）

| 指标 | 定义 | 监测意义 |
|------|------|------|
| 异常重心经度 | 赤道带 6 节点 \|距平\| 加权经度均值 | 重心西移/东移（阶段二） |
| 南北跨度 | \|距平\| ≥ 0.5°C 激活节点纬度极差 | 跨度收缩/扩张（阶段一） |
| EP/CP 强度比 | 东太平洋节点(S05,S06) vs 中太平洋节点(S03,S04) 平均\|距平\| | EP/CP 再平衡（阶段三） |

---

## 📁 文件结构

```
enso-skeleton-monitor/
├── index.html                              # GitHub Pages 入口 / 独立网页（内嵌数据）
├── dashboard.html                          # 实时仪表盘（读 skeleton.json，60s 自动刷新）
├── skeleton.json                           # 骨架实时数据（12 节点 × 24 月 + 几何指标）
├── data.json                               # 全区指数缓存（网络失败回退源）
├── fetch_data.py                           # NOAA CPC 实时抓取 / ONI / 事件检测 / 周期估计
├── build_skeleton.py                       # 骨架节点计算与标记生成 → skeleton.json
├── make_standalone.py                      # 内嵌数据生成独立网页
├── monitor_loop.py                         # 后台守护循环（默认 6h，ENSO_INTERVAL 可调）
├── verify.py                               # 语法校验脚本
├── package_for_github.py                   # 打包为 zip 上传包
├── README.md                               # 本文件
├── .gitignore                              # Git 忽略规则
└── .github/
    └── workflows/
        └── refresh.yml                     # GitHub Actions：每 6h 自动刷新数据
```

---

## 🚀 快速开始

### 方式 1：双击独立网页（最简单，无需服务器）

直接打开 `index.html`（即独立网页版），浏览器即可显示完整监控界面。

> 顶部蓝色提示条会显示内嵌数据的生成时间。

### 方式 2：本地实时（需要 Python 3.8+）

```bash
# 终端进入项目目录
cd enso-skeleton-monitor

# 启动后台刷新循环（每 6 小时抓 NOAA 实时数据）
python monitor_loop.py

# 另开一个终端，启动本地 HTTP 服务
python -m http.server 8000

# 浏览器访问
# http://localhost:8000/dashboard.html
```

### 方式 3：GitHub Pages 在线（推荐）

见下方 [部署到 GitHub Pages](#-部署到-github-pages) 章节。

---

## 📤 部署到 GitHub Pages

### 步骤 1：创建仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角 **「+」→「New repository」**
3. Repository name 填写：`enso-skeleton-monitor`
4. 选择 **Public**（Pages 免费托管需要公开仓库）
5. **不要**勾选 "Add a README"
6. 点击 **「Create repository」**

### 步骤 2：上传文件

**方式 A：网页上传（无需 git）**

1. 仓库页点击 **「uploading an existing file」**
2. 将项目文件拖入上传区域（或点击 choose your files 选择）
3. 点击 **「Commit changes」**

**方式 B：命令行**

```bash
cd enso-skeleton-monitor
git init
git add -A
git commit -m "ENSO skeleton real-time monitor"
git branch -M main
git remote add origin https://github.com/<你的用户名>/enso-skeleton-monitor.git
git push -u origin main
```

### 步骤 3：开启 Pages

1. 仓库页 → **Settings** → 左侧 **Pages**
2. Source 选择 **「Deploy from a branch」**
3. Branch 选择 **`main`**，文件夹选择 **`/ (root)`**
4. 点击 **Save**
5. 等待 1–3 分钟，访问：`https://<你的用户名>.github.io/enso-skeleton-monitor/`

### 步骤 4：验证

打开上述 URL，应看到完整的骨架实时监测仪表盘。

---

## 🔄 自动更新机制

### GitHub Actions 定时刷新

仓库内置 `.github/workflows/refresh.yml`，部署后自动生效：

| 项目 | 配置 |
|------|------|
| 触发方式 | 每 6 小时（cron: `0 */6 * * *`）+ 手动触发 |
| 执行内容 | 拉取 NOAA 实时指数 → 重算骨架 → 生成独立网页 → 提交回仓库 |
| 效果 | Pages 在线数据自动保持最新 |

> 也可在 Actions 页面手动点击 **「Run workflow」** 立即刷新。

### 本地后台循环

```bash
# 默认每 6 小时刷新一次
python monitor_loop.py

# 自定义间隔（秒），例如每 1 小时：
ENSO_INTERVAL=3600 python monitor_loop.py
```

---

## 🔬 科学背景

### ENSO 与 EOF1 骨架

ENSO 主模态（EOF1）的空间结构在热带太平洋呈现稳定的"骨架"特征（跨资料相关 0.9947，方差贡献约 45%）。本系统将这一骨架离散化为 12 个监测节点，实现对空间结构的逐点实时追踪。

### 三阶段几何诊断

对齐 ENSO 系列实验报告面板 3 的分阶段重组诊断：

| 阶段 | 时间 | 几何特征 | 本系统对应指标 |
|:---:|------|------|------|
| 一 | 1950s–1980s初 | 南北跨度收缩 | 南北跨度（ns_span_deg） |
| 二 | 1980s初–1990s中 | 重心西移 | 异常重心经度（centroid_lonE） |
| 三 | 1990s中–至今 | EP/CP 再平衡 | EP/CP 强度比（ep_cp_ratio） |

### 数据源

- **NOAA CPC SST Indices**：`https://www.cpc.ncep.noaa.gov/data/indices/sstoi.indices`
- 包含 Niño1+2、Niño3、Niño3.4、Niño4 四个区域的月均 SST 及距平
- 更新频率：约每月一次

---

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| Python 3.8+（标准库） | 数据抓取、骨架计算、标记生成 |
| HTML5 / CSS3 / JavaScript (ES6) | 前端渲染与交互 |
| SVG | 骨架节点地图矢量渲染 |
| GitHub Pages | 在线托管 |
| GitHub Actions | 定时自动刷新 |

> 前端零第三方依赖，后端仅用 Python 标准库。

---

## ❓ 常见问题

### Q: 打开页面显示"离线嵌入数据模式"？
A: 说明您是通过 `file://` 协议直接打开的独立网页。数据为内嵌快照（顶部有生成时间）。如需实时刷新，请用 `python -m http.server` 启动服务后访问 `dashboard.html`，或访问 GitHub Pages 在线版。

### Q: 数据多久更新一次？
A: GitHub Actions 每 6 小时自动刷新；本地 `monitor_loop.py` 默认也是 6 小时（可通过 `ENSO_INTERVAL` 环境变量调整）。NOAA 源数据约每月更新一次。

### Q: 手机浏览器能打开吗？
A: 可以。页面采用响应式布局，支持 iOS Safari、Android Chrome/Edge 等现代浏览器。

### Q: 如何修改骨架节点？
A: 编辑 `build_skeleton.py` 中的 `NODES` 列表，修改节点坐标、权重或增删节点，然后重新运行 `python build_skeleton.py && python make_standalone.py`。

### Q: 如何修改警戒阈值？
A: 编辑 `build_skeleton.py` 中的 `alert_level()` 函数，调整 0.5 / 1.0 / 1.5 三个阈值。

---

## 📄 许可证

本项目基于 [MIT License](https://opensource.org/licenses/MIT) 开源。

```
MIT License

Copyright (c) 2025 ENSO Skeleton Monitor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<div align="center">

**数据源：NOAA Climate Prediction Center**

**Made with ❤️ for Climate Science**

</div>
