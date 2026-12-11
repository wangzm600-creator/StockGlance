# 一瞥行情 StockGlance

> 把重要的价格，排在桌面一角。

Windows 11 桌面悬浮行情组件：最多 5 个标的同屏，A 股、上金所 Au99.99 和伦敦金自由组合，抬头一瞥就够了。不登录、不交易、无遥测，不上传自选股。

![五标的混合面板实机截图](assets/stockglance-panel.png)

当前版本 **v1.3.1**（构建于 2026-08-13）· 安装器 78 KB · 免管理员权限 · 仅支持 Windows 11（x64 已完整实机验证，ARM64 兼容但未完整实测）

## 下载

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [StockGlance-Setup.exe](https://github.com/wangzm600-creator/StockGlance/releases/download/v1.3.1/StockGlance-Setup.exe) | 78 KB | 安装器，下载后双击即装 |
| [StockGlance-1.3.1-win11.zip](https://github.com/wangzm600-creator/StockGlance/releases/download/v1.3.1/StockGlance-1.3.1-win11.zip) | 60 KB | 完整包：安装器 + 使用说明 + 校验文件 |
| [StockGlance-Setup.exe.sha256](https://github.com/wangzm600-creator/StockGlance/releases/download/v1.3.1/StockGlance-Setup.exe.sha256) | 89 B | 校验和 sidecar |
| [使用说明（全文）](docs/README.md) | 5.4 KB | 功能、操作、隐私与卸载说明 |

也可以打开 **[网页版下载页](https://wangzm600-creator.github.io/StockGlance/)**：带实机截图与安装指引，一键下载。
国内网络若下载缓慢或失败，多为网络对 GitHub 文件域的限制，可换代理或稍后重试；仓库页面本身一般可正常打开。

## 特性

- **混合标的列表**：沪深 A 股、上金所 Au99.99、伦敦金 XAU 任意组合；2–5 个标的自动排成对齐的圆角列表，单标的用卡片。
- **悬浮总在最前**：拖动空白处移动，解锁后拖右下角缩放；锁定位置防误碰；睡眠唤醒、显示器变化后自动回到可见工作区。
- **克制的刷新**：10 / 15 / 20 秒可选；失败保留最后价格并退避重试；睡眠暂停轮询，网络恢复立即刷新。
- **外观随你**：圆角方卡 / 胶囊 / 圆形；曜石黑 / 雾白 / 海军蓝 / 自定义色；70–100% 透明度；自定义宽高；Per-Monitor V2 高分屏适配。
- **隐私留在本机**：设置只存 `%LOCALAPPDATA%\StockGlance\settings.json`；仅向行情域名请求当前标的。
- **干净的装卸**：当前用户免管理员安装；升级保留设置并拒绝误降级；卸载移除程序与启动项、保留设置。

## 安装（三步）

1. 下载 `StockGlance-Setup.exe`。浏览器若提示“可能有害”，选择保留。
2. 双击安装，一路下一步。默认装到 `%LOCALAPPDATA%\Programs\StockGlance`，不需要管理员权限。
   若 SmartScreen 提示“未知发布者”：点 **“更多信息” → “仍要运行”**。安装包暂无商业数字签名，此提示属正常；校验和一致即说明文件未被篡改。
3. 勾选“立即启动一瞥行情”。首次启动自动打开设置页：选标的 → 点“验证全部” → 点“应用”。

![设置页实机截图](assets/stockglance-settings.png)

首次使用要点：五个观察位每位可选“未使用 / A 股 / Au99.99 / 伦敦金”；A 股填六位代码（北交所 920xxx 为实验性支持），黄金无需代码；Au99.99 单位 CNY/克，伦敦金 USD/盎司。日常双击卡片开设置，`F5` 刷新，右键卡片锁定 / 隐藏 / 退出；关闭按钮只隐藏到托盘。

## 校验

```
SHA-256 (StockGlance-Setup.exe)
15948759944c1d180479a151e5c4c5dfdf42b09e1bacb8f2142c1a90544967df
```

```cmd
certutil -hashfile StockGlance-Setup.exe SHA256
```

本轮验证：50 项单元测试、39 项设置页回归、113 项兼容测试全部通过；安装 → 原子升级 → 卸载 → 设置保留生命周期通过；150% DPI 实机截图无重叠。

## 常见问题

- **Windows 10 能装吗？** 不能。安装器安装前自动检查，仅支持 Windows 11 + 系统自带 .NET Framework 4.8，无第三方运行时依赖。
- **行情是实时的吗？** “每 10–20 秒刷新”是请求频率，不是交易所零延迟。A 股默认腾讯公开网页行情、备用东方财富；伦敦金用腾讯网页行情；Au99.99 用上金所官方延时页，必要时回退当日收盘价并明确标注“官方延时 / 官方收盘价”。
- **自选股会上传吗？** 不会。不登录、不交易、无遥测。
- **如何升级 / 卸载？** 直接运行新版安装器即原子升级并保留设置；卸载走 Windows 设置 → 应用 → 已安装的应用，或开始菜单卸载快捷方式。
- **日志在哪？** `%LOCALAPPDATA%\StockGlance\logs\StockGlance.log`（当前 + 一个 1 MB 历史）。

## 声明

行情仅供参考，不构成投资建议。行情来源：腾讯 / 东方财富公开网页行情、上海黄金交易所官方延时页；公开或商业分发前需取得行情展示与再分发许可并完成代码签名。本仓库提供作者自构建发行包，供个人与测试用户使用。
