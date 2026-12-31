# 目录审查演示

[42 秒视频](assets/demo.mp4) · [原始报告](live-review.md)

1. 在项目根目录运行 `python -m code_agent serve --allow-exec`，仅对可信项目启用测试。
2. 在本机网页配置真实模型，选择 `examples/buggy`，要求按测试契约定位缺陷并验证测试。
3. 观察扫描、读取、审查和报告四个阶段。筛选高风险项，展开 `add_tag` 对应的第 9 行。
4. 核对 6 项测试的输出，下载 Markdown。切换到 `examples/fixed` 可独立检查修复效果。

视频使用实际浏览器运行中的关键画面，压缩了网络等待和页面切换。字幕概括实测结果，未录制模型配置、桌面或音频。模型输出可能随运行变化。

离线复现工具与测试流程可运行 `python -m code_agent review examples/buggy --demo --allow-exec --trace`，离线模式不产生语义证据。
