# Changelog

- v3.0.6
- v3.0.5
- v3.0.4
- v3.0.3
- v3.0.2
- v3.0.1

## v3.0.9 (2026-12-28)

- **我刚刚在测谎小游戏结束后，没有自动点击确认**：修复 dev_modules/anti_macro_release_guard.py 中 blocked 确认退避状态被重置、_resilient_poll_once NameError、ACTIVE_STATES/确认态遗漏 confirming/escaping 及 _NOTICE_INCOMPLETE_TOKENS 遗漏「未识别确认按钮」的问题，并在 tests/test_v231_anti_macro_release_guard.py 补充回归测试。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.9](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.9)。
