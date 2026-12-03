# xausd8

专注 **MetaTrader 4（MT4）/ MQL4** 方向的个人开源实践：交易面板框架（trading panel frameworks）、DPI 与字号适配、价格行为策略实验（price-action experiments），以及配套的开发工具链（developer tooling）。

## 项目分类（Projects）

### 交易面板框架（Trading Panel Frameworks）

- [mt4-strategy-panel-modular](https://github.com/xausd8/mt4-strategy-panel-modular) — 分层可视化策略面板：配置 / 界面 / 数据 / 交易 / 模块 / 事件拆分，6 族 19 因子信号投票与样本内回测，CSV 持久化。
- [quant-trading-panel-ea](https://github.com/xausd8/quant-trading-panel-ea) — 可拖动高级量化面板 EA：多信号投票、按风险定手数、分层架构。
- [mt4-oneclick-trading-panel](https://github.com/xausd8/mt4-oneclick-trading-panel) — 一键下单面板：下单 / 挂单 / 平仓 / 反手 / 锁仓 / 保本，分层 UI、控制器、交易模块。
- [mt4-oneclick-close-panel](https://github.com/xausd8/mt4-oneclick-close-panel) — 单文件一键下单 / 平仓面板：市价与挂单、按方向平仓、手数步进、SL/TP 计算、DPI 缩放。
- [mt4-strategy-panel](https://github.com/xausd8/mt4-strategy-panel) — 多策略管理面板：因子类型、方向、出场规则、手数与魔数，CSV 持久化，DPI 缩放。
- [mt4-strategy-panel-evolution](https://github.com/xausd8/mt4-strategy-panel-evolution) — 策略面板单文件版本演进集：v1.0 → v1.6，对照列数、指标集成与对象管理的迭代过程。

### 模板与适配（Templates & DPI）

- [mt4-panel-perf-template](https://github.com/xausd8/mt4-panel-perf-template) — 面板性能基底模板：对象注册表、拖动节流、可视行滚动、DPI 感知。
- [mt4-panel-table-scroll-bench](https://github.com/xausd8/mt4-panel-table-scroll-bench) — 大表格滚动性能实验集：对象注册表、可视行刷新、OnTimer 节流、DPI 感知的多版对比。
- [mt4-dpi-scale-demo](https://github.com/xausd8/mt4-dpi-scale-demo) — 单文件 DPI / 字号缩放演示：dpiScale × fontRatio、拖动、折叠、字号加减。

### 策略实验（Strategy Labs）

- [mt4-price-action-ea-labs](https://github.com/xausd8/mt4-price-action-ea-labs) — 价格行为实验 EA：K 线形态、影线阻力、突破 / 回调 / 假突破，含风控规则。
- [mt4-single-factor-platform](https://github.com/xausd8/mt4-single-factor-platform) — 单因子多策略平台：最多 14 条策略并行、信号箭头可视化、趋势过滤、最小止损倍数约束。

### 开发工具（Dev Tools）

- [mql4-dev-scripts](https://github.com/xausd8/mql4-dev-scripts) — MQL4 源码合并 / 拆分还原 PowerShell 工具链，外加图表对象列表导出脚本。

## 技术栈（Stack）

- MQL4 / MetaTrader 4，纯原生实现，无 DLL 依赖
- PowerShell 开发辅助脚本
- Git / GitHub 协作

## 风险声明（Disclaimer）

仓库内交易相关代码均为学习、研究与回测示例，不构成任何投资建议。交易存在亏损风险，实盘使用前请在策略测试器中充分回测并自行承担风险。

## 许可证（License）

各仓库均采用 MIT License。
