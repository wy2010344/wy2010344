# 前端 / 跨端 UI 引擎

11 年开发经验。长期从零实现 UI 框架的底层：两条**完全独立**的框架路线——**mve**（信号驱动、细粒度更新）与 **better-react**（React 式更新、函数式无 JSX），除工具库 wy-helper（单仓两包：`wy-helper` / `wy-dom-helper`）外不共用任何实现；mve 再移植到 **Kotlin + Skia** 与 **Rust + Vello**。另有独立技术线：自研对象消息语言 **ooc**，通过 ooc-mve-bridge 以 mve 为 UI 运行时。

## 两条独立的框架路线

- **[mve](https://github.com/wy2010344/mve)** — 信号驱动 UI 框架（独立实现）：最小响应式核心 + 批量更新 + DOM 渲染 + 函数式组件模型；配套 50+ 交互 demo
- **[better-react](https://github.com/wy2010344/better-react)** — React 式更新 UI 框架（独立实现）：函数式、无 JSX，组件级重渲染
- **唯一复用层**：[wy-helper](https://github.com/wy2010344/wy-helper)（单仓两包：`wy-helper` / `wy-dom-helper`。纯工具库，无框架语义）
- **[js-reactivity-benchmark](https://github.com/wy2010344/js-reactivity-benchmark)** — 公开 reactivity benchmark 的 fork：新增 mve 适配器（`src/frameworks/mveSignals.ts`），基准覆盖 Solid / Vue / Preact Signals 等 18 个实现；单跑实测数据见仓库 README

## 跨语言移植（mve）

- **[wy-helper-kotlin](https://github.com/wy2010344/wy-helper-kotlin)** — Kotlin + Skia 移植，自研 Flex / Stack 布局与文字排版，292 tests · CI 全绿
- **[rust-mve](https://github.com/wy2010344/rust-mve)** — Rust + Vello 移植，自研一维布局（零 Taffy 依赖）+ `rsx!` 声明式宏

## 独立技术线

- **[ooc](https://github.com/wy2010344/ooc)** — 自研对象消息语言 + 完整工具链（解析 / 解释器 / 类型检查 / LSP / 代码生成 / 浏览器运行时）；通过 ooc-mve-bridge 以 mve 为 UI 运行时，含在线 Playground 与行情终端 Demo

## 工程与微前端

- **[es-pseudo-monorepo](https://github.com/wy2010344/es-pseudo-monorepo)** — pnpm + turbo + changesets 多包底座：统一根配置与发版链；子项目已各自独立成仓，库包经 changesets 自动版本与发布
- **[module-federation-demo](https://github.com/wy2010344/module-federation-demo)** — Module Federation 循环依赖验证，3 个线上 demo

## 地图与数据可视化（2026）

- **[rail-atlas](https://github.com/wy2010344/rail-atlas)** — 全国铁路交互地图：GTFS 3,267 站 / 12,101 车次，MapLibre 自定义图层，深浅主题 PWA ｜ [在线](https://wy2010344.github.io/rail-atlas/)
- **[region-map](https://github.com/wy2010344/region-map)** — 省 / 市 / 县 / 乡镇四级连续地图：边界由下级网格并集推导，按视野惰性加载 ｜ [在线](https://wy2010344.github.io/region-map/)
- **[nearby-bus](https://github.com/wy2010344/nearby-bus)** — 附近公交线网：GTFS / 高德 / OSM 多源抽象，无 UI 框架的纯 TS 前端 ｜ [在线](https://wy2010344.github.io/nearby-bus/)
- **[dayroute](https://github.com/wy2010344/dayroute)** — 步行 / 骑行行程规划：时间窗、多天、超时重排，离线估算与高德 / 百度 / 腾讯可切换 ｜ [在线](https://wy2010344.github.io/dayroute/)
- **[climate](https://github.com/wy2010344/climate)** — 六省气候等值面图册：宜居度打分与候鸟式旅居组合 ｜ [在线](https://wy2010344.github.io/climate/)
- **[chat-note](https://github.com/wy2010344/chat-note)** — 离线笔记 PWA：React + Dexie + Notion 同步 ｜ [在线](https://wy2010344.github.io/chat-note/)
- **[toolkit](https://github.com/wy2010344/toolkit)** — 手写工具集：微型 LLM、DFT 听音室、Loop Engineering 流程图、目录对比同步 ｜ [在线](https://toolkit-flax.vercel.app)

TypeScript · Rust · Kotlin · Java · Dart ｜ React / Vue / Flutter / 微信小程序 ｜ Canvas / Skia / GPU 渲染 ｜ 桌面端（Rust·iced / Kotlin Multiplatform）
