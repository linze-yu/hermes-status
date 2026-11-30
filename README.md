# Hermes 运行状态

本仓库由 NAS 上的 Hermes 只读观测层自动推送（shell hook → 本地状态文件 → 定时生成 → GitHub Pages）。

**公开内容边界**：只含聚合指标（活性 / 计数 / 平台分布 / 粗化到小时的时间戳）。
不含会话标识、用户标识、消息内容、工具名。

- 线上：https://linze-yu.github.io/hermes-status/
- 数据源：`/opt/data/state/agent-status.json`
