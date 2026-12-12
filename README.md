# YIG · 一次一件事

一款主打 **iOS 原生液态玻璃（Liquid Glass）** 体验的单线程秩序 PWA。专为对抗「隐形混乱」「大脑后台耗电」与「决策疲劳」而设计。

## 核心理念
- **倒空大脑（Dump）**：拇指区悬浮输入，不设日期/标签/优先级，支持区分「事项」与「情绪杂念」，杂念一键放下释放。
- **直觉分流（Triage）**：3D 堆叠卡片 1:1 物理拖拽，左滑隐藏进冷冻库，右滑加入今日（硬性上限 3 件）。
- **此刻一事（Focus）**：全屏只留 1 件任务，支持高能/常规/低电（2 分钟微启动）与「安心玩」无内疚休息模式。
- **温柔结案（Order）**：没有红色逾期与完成率惩罚，未完事项无痛回流冷冻库。

## iOS 专属优化
- 完整适配 `viewport-fit=cover`、`100dvh` 与 `env(safe-area-inset-top/bottom)`（灵动岛与底部指示条零遮挡）
- 底部悬浮液态玻璃 Tab Bar 与拇指区快捷输入条
- 支持 Safari「添加到主屏幕」以全屏原生 PWA 形态运行（含 `manifest.webmanifest` 与离线 Service Worker）
- 支持浅色晨光玻璃 / OLED 深邃夜幕一键切换

## 一键发布到 GitHub
```bash
gh repo create YIG --public --source=. --remote=origin --push
```
推送到 `main` 后，在仓库 `Settings → Pages` 中将 Source 设为 **GitHub Actions** 即可自动上线。
