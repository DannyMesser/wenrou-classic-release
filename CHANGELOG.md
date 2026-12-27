# Changelog

- v3.0.6
- v3.0.5
- v3.0.4
- v3.0.3
- v3.0.2
- v3.0.1

## v3.0.10 (2026-12-28)

- **我在射手村训练场1框选区域打怪，一段时间后会自动走到隔壁地图射手村，帮我排查下这个问题**：在 multi_potion_router_hook.py 中新增 _is_beginner_fast_retreat_authorized() 门控，仅在 1-21 自动升级或 SOLO_LIFECYCLE 激活时允许触发低血自动回城，非激活状态下拦截回城并清理遗留的 low_hp_no_potion 信号，同时在 tests/test_classic_kpq_free_and_starter_1to21.py 补充对应回归用例。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.10](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.10)。

## v3.0.9 (2026-12-28)

- **我刚刚在测谎小游戏结束后，没有自动点击确认**：修复 dev_modules/anti_macro_release_guard.py 中 blocked 确认退避状态被重置、_resilient_poll_once NameError、ACTIVE_STATES/确认态遗漏 confirming/escaping 及 _NOTICE_INCOMPLETE_TOKENS 遗漏「未识别确认按钮」的问题，并在 tests/test_v231_anti_macro_release_guard.py 补充回归测试。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.9](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.9)。
