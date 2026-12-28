# Changelog

- v3.0.6
- v3.0.5
- v3.0.4
- v3.0.3
- v3.0.2
- v3.0.1

## v3.0.13 (2026-12-29)

- **帮我再优化一下打怪逻辑。同时，在掉落与拾取中增加一个拾取的开关选项来控制是否拾取物品。**：1. 在掉落与拾取面板新增「开启物品拾取」总开关（auto_pickup）并同步前后端状态，同时在 pickup_region_hook / motion_stability_hook 全拾取入口强制生效；2. 修复打怪与拾取并行时的距离误判死锁（收紧原地拾取判距至 48×36px，未贴近且未触发拾取时放行继续走近）；3. 优化 box_fast_attack 打怪逻辑：增加目标粘性（24px 滞回防左右摇摆）、群怪转向密度优先、远距离掉落（>72px）不打断攻击范围内近身出手，以及面向转向 sample_seq 0.35s 超时防卡死，并补充完整回归测试。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.13](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.13)。

## v3.0.12 (2026-12-28)

- **彻底修复「无痛一键热升级后仍为原版本」的 5 处连锁根因**：移除 `DETACHED_PROCESS` 导致的 PowerShell 空跑退出；补齐 `CREATE_BREAKAWAY_FROM_JOB` 与安装包自脱离防 Job Object 连带秒杀；修复 `PrepareToInstall` 互斥锁竞态与含空格 `/DIR=` 传参截断；修复页面标题与版本徽章硬编码 `3.0.8` 问题。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.12](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.12)。

## v3.0.11 (2026-12-28)

- **2026-12-28 新客户端 `0.0.0.57`（`3c32d559...`）全量偏移与 UIText 适配**：适配世界/UI/角色偏移与非对齐 IL2CPP C 字符串，内置增量补丁偏移种子无感同步（全量包与增量包均免手工覆盖即刻生效）。
- **V3 启动器与 1→21 自动升级零人工稳定性修复**：修复补丁下载期误点「取消更新」；锁死自动买药门槛 `>= 200,000` 金币；新增登录自动刷新 `UIKeyConfig` 键位与法师远程键保护；默认 Lv.10–16 练级图调整为 1 跳 `100010000` 并排除顶部 `y<-420` 飘飘猪高危窄台、无药水自动 `>=65%` 安全血线撤退。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.11](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.11)。

## v3.0.10 (2026-12-28)

- **我在射手村训练场1框选区域打怪，一段时间后会自动走到隔壁地图射手村，帮我排查下这个问题**：在 multi_potion_router_hook.py 中新增 _is_beginner_fast_retreat_authorized() 门控，仅在 1-21 自动升级或 SOLO_LIFECYCLE 激活时允许触发低血自动回城，非激活状态下拦截回城并清理遗留的 low_hp_no_potion 信号，同时在 tests/test_classic_kpq_free_and_starter_1to21.py 补充对应回归用例。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.10](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.10)。

## v3.0.9 (2026-12-28)

- **我刚刚在测谎小游戏结束后，没有自动点击确认**：修复 dev_modules/anti_macro_release_guard.py 中 blocked 确认退避状态被重置、_resilient_poll_once NameError、ACTIVE_STATES/确认态遗漏 confirming/escaping 及 _NOTICE_INCOMPLETE_TOKENS 遗漏「未识别确认按钮」的问题，并在 tests/test_v231_anti_macro_release_guard.py 补充回归测试。
- **发行说明**：安装包与 SHA-256 校验值见 [Releases · v3.0.9](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.9)。
