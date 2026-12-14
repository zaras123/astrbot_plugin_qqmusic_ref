# AstrBot Cloud 复核材料：astrbot_plugin_qqmusic_ref v2.1.35

[版本页](https://cloud.astrbot.app/plugin/zaras123/astrbot_plugin_qqmusic_ref?tab=versions) 显示 2026-12-14 v2.1.35 未通过，VirusTotal malicious=1, suspicious=0, harmless=0, undetected=64。v2.1.34 已通过。页面未提供分析 ID、被扫描对象哈希或引擎名称。

请协助复核 v2.1.35，并提供命中引擎、检测名称、分析时间和对应文件 SHA-256 或 URL（若有子文件请提供路径），以便核对审核样本及向相关厂商复查。

## 本地证据

[卡巴斯基扫描摘要](ref-235-scan.txt)

- [Ref 源码差异](https://github.com/zaras123/astrbot_plugin_qqmusic_ref/compare/16e1e8c...cf1669d)；受检提交 cf1669dc5b9b4a20b253648a2e4433f0c1c227e5。16 个文件变动，含 6 个测试文件；依赖清单和前端资源未变。
- 安装包 astrbot_plugin_qqmusic_ref-2.1.35.zip，SHA-256 fff25eb52347cd6cae2dd109547453e9c2c461539f68ac6a27fa81fcc35f32d9。未确认与市场扫描样本相同。
- Kaspersky 21.25 本机仅报告模式扫描该 ZIP 及 git archive cf1669d 解压副本，293 个对象全部 OK，检出、可疑、跳过、错误均为 0。另一次 Defender 检查未完成，不计入结论。
- Bandit 分别扫描两个提交的运行时 Python（排除 tests 和 scripts）。2.1.34 和 2.1.35 均为 0 高、0 中、24 低；按规则、文件名和代码片段比对未新增。低级别项：21 个异常处理提示、2 个非加密随机选择、1 个布尔能力字段 local_requires_token。该字段不是凭据。
- 新增语音分段使用本地 FFmpeg 参数列表；MCP 桥接监听 127.0.0.1，校验 Bearer 凭据。以上为静态检查，不保证所有运行路径安全，不能替代 VirusTotal 的原始判定。
