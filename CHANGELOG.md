# 温柔冒险 更新日志（CHANGELOG）

> 最新版本：**3.1.12**（界面显示：`温柔冒险 3.1.12`；Windows 全量无卸载自动原地升级安装包：`WenRouMaoXian-3.1.12-Setup.exe`；支持 `3.1.1+` 使用轻量增量补丁包 `WenRouMaoXian-3.1.12-Patch.exe`；`<= 3.1.0` 自动走全量 `Setup.exe`；配套独立发卡器：`温柔冒险发卡系统.exe`）  
> 冻结历史备份：`1.0` ~ `2.4.8` 目录及对应 `.zip` / 安装包均完整保留；自 2.0.0 起全部正式安装包均为**全量原地升级包**，自动检测当前电脑版本与安装路径（支持从 `1.9.0` / `1.9.x` / `2.0.x` / `2.2.x` / `2.3.x` / `2.4.x` / `3.0.x` / `3.1.x` 及更早版本直接无缝原地升级），无需卸载即可升级至最新版本，自动备份并完整保留 `%APPDATA%\温柔冒险` 下的账号配置、硬件绑定与卡密激活状态。

---

## v3.1.12 (2027-01-02)

### 龙骑光速全面细化（模拟压键盘 / 被撞先放技能或不归位 / 手移自打 / 手动接管自动让权）、怪物技能路由全模式兼容修复、框选/定点持续压键修复、自动拾取全模式解锁与 UI 去竞态、非 1–30 级禁自动拖药水及 S01 底层算法加固

- **`[龙骑光速细化与持续压键盘]`（`dev_modules/continuous_attack_hook.py`、`dev_modules/box_fast_attack.py`、`dev_modules/theme_branding_hook.py`）**：
  - 新增「**模拟压键盘**」（`dragon_knight_lightspeed_hold_enabled`）与「**框选一直攻击**」（`combat_region_continuous_attack`），并修复原生定点长按模式无怪/濒死/单帧缺怪即松键导致「定点/框选只打一下」的问题；喝药/补 Buff 脉冲结束后 0 帧延迟自动续按，切单体技能路由安全先松旧键再按新键，击退腾空态（`motion_state in {6,7}`）不空挥浪费 CD。
  - 修复默认 `attack_interval_mode="300-500"` 下龙骑光速（非压键盘）与刷怪预判静默失效的问题。
- **`[被怪物撞击后策略（全职业通用）]`（`dev_modules/knockback_combat_hook.py`、`dev_modules/platform_mode_hook.py`）**：
  - 新增三态策略 `knockback_return_policy`：默认 **`attack_before_return`（被撞落地直接放技能，清完再归位）**、可选 **`stay_no_return`（被撞后同层就地重锚不自动归位）** 与 `return_first`（传统先归位）；同步打通台子护边与定点/框选/龙牧回位门禁（保留 `<28px` 悬崖防坠保护）。
- **`[手移自打：手动移跳 · 自动锁头放技能]`（`dev_modules/manual_move_assist_hook.py`、`dev_modules/rig_core_arbiter.py`、`dev_modules/soak_patrol_hook.py`、`dev_modules/human_presence_hook.py`）**：
  - 全链路屏蔽行走、跳跃、爬绳、瞬移与自动归位，绝不发 `kmbox.release_all()` 抢物理方向/跳跃键；仅自动锁怪放技能、按怪物路由切单体、喝药、补 Buff 及脚下隔离拾取；移动/跳跃时不抢方向键，落地站定才单次短按锁头，且开启自动联动 `attack_enabled=True`、切回常规模式自动清除防卡死；仲裁器、自动换线/加点/跨图/经验卡与鼠标漂移全面豁免防劫持。
- **`[手动接管自动让权，无操作 N 秒自动恢复]`（`dev_modules/manual_input_yield_hook.py`、`dev_modules/rig_core_arbiter.py`、`dev_modules/stuck_key_recovery_hook.py`）**：
  - 融合硬件 `KmboxHotkeyMonitor`（带微震动突发防抖）与 DMA 意图偏离双通道，抑制态自动刷新基线；手操时仅松开机器人自有键并保持自动喝药，默认 5 秒（1–30 秒可配）无操作后平滑恢复挂机；手移自打模式下自动豁免。
- **`[怪物技能路由全模式兼容]`（`dev_modules/ext_config_registry.py`、`dev_modules/monster_skill_routing_hook.py`、`dev_modules/monster_skill_routing_ui.py`、`dev_modules/box_fast_attack.py`）**：
  - `ext_config_registry` 包装 `automation_engine.replace`，根治 `8220001`（驮狼雪人/头狼）必杀配置克隆丢失全部扩展字段的根因；封堵 `_run_periodic_actions` 近身群攻旁路，统一接近/包络/龙骑光速预判/龙牧定点转向/定点侧追及 `key_skill_overrides` 重映射；路由 UI 实时读取输入框并展示后端真实解析键（含 DMA 自动识别），新增 `8220001`（驮狼雪人/头狼）名称与「雪人谷·头狼单体」预设。
- **`[自动拾取全模式修复与非 1–30 级禁自动拖药水]`（`dev_modules/pickup_priority_hook.py`、`dev_modules/pickup_map_monster_ui.py`、`dev_modules/wenrou_gi_map_theme.py`、`dev_modules/multi_potion_router_hook.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - 修复 `app.js` 劫持总开关 `auto_pickup` 与禁用死锁、抽屉勾选未联动 `selected_loot_enabled`、主从开关层级颠倒及 6 控件双重 POST / 500ms 开关弹跳；修复 `pickup_priority_hook` 每帧重置 `_pickup_registered_at` 与全拾取模式 300px 装备在框选/定点一直攻击/龙骑光速/龙牧定点下的僵死问题。
  - 全链路严格门禁自动开包拖药水至快捷键，仅允许 1–30 级起号激活态放行，杜绝普通模式打开包裹拖白药水到快捷键。
- **`[多控面板与 S01 底层算法加固]`（`control_panel/server.py`、`control_panel/power_cycle_scheduler.py`、`scripts/cross_panel_banker_bridge.py`、`ai_hub/fleet_supervisor.py`、`dev_modules/physics_kinematics.py`、`dev_modules/fallingism_stand_selector.py`、`dev_modules/skill_range_hook.py`、`dev_modules/ui_layout_dma_reader.py`）**：
  - 多控面板热切旧方案自动复位新增扩展字段防跨方案残留，并开放透明接口字段；同步合入 S01 物理运动学/站位选择/DMA 布局读取/热路径并发与跨面板桥接加固。

---

## v3.1.11 (2027-01-02)

### 无缝升级假失败修复与杀软备份隔离、牧师 103000105 经验卡战斗直吃与签名修复、双层群体治愈优化、地铁图垂直瞬移绕过绳旁拦截、跨面板鉴权修复

- **`[自动经验卡修复与战斗直吃]`（`dev_modules/auto_exp_card.py`、`dev_modules/multi_potion_router_hook.py`、`dev_modules/auto_ap_sp_hook.py`）**：
  - 修复 `CrossMapTravelController` 空闲时默认保留 `_active_shop_trip_kind = "sell"` 导致 `multi_potion_router_hook.is_safe_out_of_combat_for_potion_ui()` 与 `auto_ap_sp_hook._is_safe_to_peek_window()` 在 `phase="idle"` 下永久误拦经验卡、药水维护与 AP/SP 维护的 bug（现仅在 `BUSY_PHASES` 或 `active=True` 时拦截）。
  - 修复 `_read_fresh_consume_inv()` 两处调用签名 bug：改为按 `offset_scan.world_manager_slot.slot_rva` → `pi_ctrl._offsets["world_manager_slot_rva"]` → `DEFAULT_OFFSETS["world_manager_slot_rva"]` 解析后调用 `resolve_world_manager(read_fn, mod_base, slot_rva)`，并使用 `read_inventory_snapshot(read_fn, wm_ptr, offs)`；外层异常不再静默吞掉，改为写入 tracker 并退避 `8s`。
  - 新增 `_is_safe_for_exp_card_ui()`，允许在战斗中/附近有怪/腾空时直接吃 2×/1.5× 经验卡，保留测谎、商城、登录、模态窗、GM 小黑屋、角色死亡及 `BUSY_PHASES` 门禁。
  - 新增 `_refresh_counts_from_cached_inventory()`，在状态查询与 `waiting_safe` 时零额外 DMA 被动刷新经验卡数量；已在 `rig-13` 实机热重载成功消耗 `2023207` 1.5× 经验卡。
- **`[牧师群体治愈 2301002 双层打怪优化]`（`dev_modules/monster_skill_routing_hook.py`、`dev_modules/skill_range_hook.py`）**：
  - `score_full_map_cluster_candidates(..., engine=self)` 识别 `2301002` 后增加 `-25 <= oy - ry <= 135` 非对称双层聚集判定，对可同时覆盖正下方一层的站位增加 `two_layer_bonus=0.35` 与 `heal_two_layer_lower_mass` 字段。
  - `2301002` 攻击包络对 `4230102`/`3230101` 或地图 `103000105` 放宽 `down_y` 至 `130.0`，覆盖 120–125px 层间距高怪模型。
- **`[地铁图 103000105 垂直瞬移绕过绳旁拦截]`（`dev_modules/stuck_key_recovery_hook.py`）**：
  - `SUBWAY_VERTICAL_TP_LIMIT_PX` 从 `150.0` 调至 `150.5`（兼容 `dy=150` 浮点边界）；
  - 新增 `_can_subway_vertical_tp_bypass_rope()`，仅在接地、未确认上绳（`not mount_confirmed`）、非水平瞬移且存在无反向冷却冲突的合法目标台时绕过绳旁 guard 与未上绳 `catch/climb_up/climb_down`，保留 `dest_x` 目标台范围校验防止分裂台面往返弹跳。
- **`[无缝升级与杀软误杀止血]`（`dev_modules/update_downloader.py`、`installer/WenRouMaoXian_Patch.iss`、`control_panel/server.py`、`control_panel/panel.html`）**：
  - 非提权升级改用 `ProcessStartInfo`（`UseShellExecute=$false`）保留 `.Handle` + `.WaitForExit()`，新增 `_checkSetupLogSuccess()` 交叉核验 `setup_log`、`VERSION.txt` 与关键文件完整性，恢复杀软干扰导致的 `exit_code=-1` 假失败（`recovered_from_setup_log=true`）；结束调用进程优先 `CloseMainWindow()` 缓冲 `800ms`。
  - 增量补丁备份路径隔离至 `%LOCALAPPDATA%\WenRouMaoXian_Backups\_patch_backup_<timestamp>`，避免杀软回滚安装目录时连同备份删空。
  - 新增 `check_install_integrity()` 与 `CRITICAL_INSTALL_FILES` 校验，接入升级后复检与 `/api/app-update/check` 返回字段 `install_integrity`；更新弹窗补充杀软加白指引与缺文件红框告警。
- **`[跨面板桥接与 close-game 潜伏 bug 修复]`（`scripts/cross_panel_banker_bridge.py`、`dev_modules/crash_recovery_hook.py`）**：
  - `_split_worker_url()` 同时发送 `X-Authorization-Desktop` 与 `X-WM-Token`，修复 `POST /api/kmbox/release` 返回 `403 DESKTOP_REQUIRED`。
  - `/api/host-lifecycle/close-game` 将不存在的 `_hlh.probe_host_processes(...)` 修复为复用本模块 `inspect_dma_processes(store, game_keyword="Maplestory_Classic.exe")` 并校验 `dma_alive`。

---

## v3.1.10 (2027-01-02)

### 新版客户端 `0ce5cc02` 偏移与 MemSight 512 KiB 分块修复整合、全图窄跳台物理助跑保护、掉落选怪即时弹出待选栏、主攻技能键位防回弹修复、自动吃双倍/1.5倍经验卡（等 Buff 消失防弹窗卡住）

- **`[偏移与 MemSight 整合]`**：合并新版客户端 `0ce5cc02...` 全量已验证偏移档案（`offset_profiles.json` / `offset_bundle.json` / `*_seed.json`）、`memsight_bridge.py` `512 KiB` 分块冷扫描修复，以及 `anti_macro_illusion_hook` 默认关闭开关。
- **`[全图窄跳台物理助跑与平滑起跳]`（`dev_modules/motion_stability_hook.py`、`dev_modules/smooth_motion_hook.py`、`dev_modules/platform_mode_hook.py`）**：
  - `repair_stepping_stone_jump_edges` 自动收紧全图窄跳台（`<=96px`、跨距 `10–48px`）`landing_x` 与左右边距；
  - `_patch_stepping_stone_platform_movement` 在 `laoyou_platform.platform_movement` 起跳前接入 `OnlineKinematicsEstimator` 实时 `vx` 与 `predict_jump_arc()` 校验，彻底拦截窄跳台 `vx≈0` 原地空跳掉缝，空间不足时自动向台内回撤蓄力助跑再全速起跳（沼泽地3 `107000200` 在 `100%/120%/140%` 移速下 `504/504` 全过）。
- **`[主攻技能/普通攻击键位防回弹]`（`dev_modules/multi_potion_router_hook.py`、`dev_modules/rig_core_arbiter.py`、`dev_modules/skill_range_ui.py`、`dev_modules/skill_range_hook.py`）**：
  - 修复非起号阶段法师（`200..299`）每次 `1.2s` 轮询被 `_maybe_sync_beginner_three_snails_attack` 强行覆写回固定技能并清空其余槽位 `key_skill_overrides` 的问题；
  - 修复「设键」未标记 `manual_key_override=True` 导致每秒被 DMA 同步改回、以及旧物理键级覆盖残留冲突的问题。
- **`[掉落与自动拾取选怪弹窗修复]`（`dev_modules/pickup_map_monster_ui.py`、`dev_modules/wenrou_gi_map_theme.py`）**：
  - 在怪物快选栏紧下方新增即时展开的「当前选中怪物掉落待选栏」（`#wmSelectedMonsterDropsDrawer`），选怪后立即在视野内弹出分类掉落物供直接勾选并双向同步；
  - 补齐 `僵尸蘑菇↔无魂蘑菇`、`僵尸猴↔无魂猴`、`骷髅犬/士兵/士官/指挥官↔石膏*`、`蝙蝠魔↔蝙蝠怪斗士` 等 8 组别名及 `(PC)/(PQ)` 后缀归一化，未收录怪物亦给出明确引导提示。
- **`[自动吃双倍 / 1.5 倍经验卡]`（`dev_modules/auto_exp_card.py`、`dev_modules/ui_layout_dma_reader.py`、`dev_modules/multi_potion_router_hook.py`、`dev_modules/theme_branding_hook.py`）**：
  - 在「自动打怪与范围」新增「自动吃经验卡」开关与 4 档优先级（`优先 2 倍` / `优先 1.5 倍` / `仅 2 倍` / `仅 1.5 倍`），自动过滤超出等级上限的等级卡与商城交换券；
  - 吃卡前通过 `UIBuffView` 实时检测当前经验加成 Buff 与本地跟踪计时器（`fail-closed`），必须等当前经验 Buff 消失才脱战双击消耗；若遇未识别的既有 Buff 触发覆盖确认弹窗，立即自动点击取消并进入冷却，防止弹窗卡死。

---

## v3.1.9 (2027-01-01)

### 龙骑光速竞争式抢怪学习策略与掉落双指标优化、策略弹窗实时背包挑选白名单/卖店物品、WZJS 技能攻击范围 1/2 实机对齐、天空之城绳索接力与卡键闭包修复

- **`[龙骑光速 · 竞争式提前量优化与掉落双指标归因]` 全面重构 `dev_modules/dk_respawn_predictor.py` 与 `dev_modules/dma_pacing_hook.py` 闭环学习策略**：
  - **修复 `ks_lost` 反向拖慢与 2 波命中锁死缺陷**：修正原 `_resolve_ks_lost` 将刷新后死亡误判为"未偏晚"并反向减 `lead_ms` 的逻辑错误；当怪物在技能有效打击窗口内刷新却被对手抢杀时判定为 `too_late`，主动加大 `lead_ms`（`+35~50ms`），仅在刷新晚于技能命中窗口或空挥超时时记录 `_whiff_ceiling_ms` 并小幅回调（`-30/-25ms`），并将 `lead_ms` 上限由 `950ms / 0.75*cast` 放宽至 `1250ms / 0.88*cast`；
  - **新增 10 波竞争滑动胜率与份额驱动探索**：在竞争地图中（最近 10 波存在被抢且胜率 `<75%` 或仅擦边抢到少量怪），即使零星抢赢 2 波也不再把 `lead_ms` 拉回或停滞，而是保持并温和前探（`+15~25ms`）直至胜率达标或触碰物理空挥上限后贴顶收敛；纯单刷零竞争时保持原有平稳节拍；
  - **新增地面掉落物爆发辅助归因与采样提速**：实时追踪战斗区内新增地面掉落物（`pickup_entities`，如 10 只怪波次死亡后新增 `>=3` 个区域内掉落物即判定为抢到首刀击杀，与 `UIScreenMsg`/总经验双重校验），同步将龙骑光速期间 `PICKUP_SAMPLE_INTERVAL_SECONDS` 从 `0.25s/0.28s` 提速至 `0.12s`，死后宽限调优至 `0.45s`（胜出立即结算不等待），并过滤漏波导致的 `2x` 周期污染与同帧瞬杀补录。
- **`[通用底层]` 多控台「策略设置」弹窗新增背包与全物品库可视化挑选（`control_panel/panel.html`、`control_panel/server.py`）**：
  - 后端新增 `GET /api/instances/<id>/party-inventory/(state|catalog)` 与 `GET /api/instances/<id>/cross-map/item-search` 透传代理，支持实时拉取指定机台背包（`?inv=1&fresh=1`）与中文名检索；
  - `#rigStrategyModal` 中「装备保护白名单 ID」与「指定回城卖店物品 ID」新增已选物品中文名标签（`物品名 (ID) ×`）与实时背包选择器（按全部/装备/消耗/设置/其他分栏、名称/ID 筛选、卷轴徽标、`+白名单` / `+回城卖` 一键互斥切换），同时支持全物品库模糊搜索补加并兼容手输逗号分隔 ID。
- **`[通用底层]` 修复 WZJS 同步技能攻击范围 2x 放大问题（`dev_modules/skill_catalog.json`）**：
  - 将 `v3.1.7` 从 `3.0.1` 客户端 WZJS 同步的 28 个攻击/增益技能范围及其 `level_ranges` 统一除以 2 与实机坐标空间对齐（如 `2301002` 群体治愈 `300/200/200 → 150/100/100`、`2311004` 圣光 `170/50/50 → 85/25/25`、`1311001` 枪连击 `16..150/70 → 8..75/35`、`1311006` 龙咆哮 `400/350/250 → 200/175/125` 等）；保留 `2301001` 瞬移（`150/150/150`）及 WZJS 无显式范围的旧实测技能（如 `2001005` 魔法双击 `280/70/50`）不变。
- **`[通用底层]` 导航物理与恢复钩子修复（`dev_modules/motion_stability_hook.py`、`dev_modules/stuck_key_recovery_hook.py`）**：
  - `reweight_graph_descent_edges` 新增 `_is_ballistic_relay_reachable` 抛物线校验，修复天空之城 `200010100` 正常可达向下接力被误剪/重罚；`repair_rope_relay_edges_with_kinematics` 改为 duck-type 判断并剥离旧 `wm_kinematics_relay` 边以消除 Haste `140%/123%` 飞越；
  - 修复 `_patch_automation_engine()` 中循环闭包晚绑定变量捕获串扰，并对齐全量 `run_all_tests.py` 7 大门禁（`1209` + `57` + `20` + `22` + `15` + `22/22` 全绿）。

---

## v3.1.8 (2027-01-01)

### 默认回城卖物与锁物保护、全队「只退游戏不关机」定时休息弹窗、地铁 4 区大幽灵路径修复、移除低血停攻拦截（完整包含 v3.1.7 WZJS 攻击范围包）

- **`[通用底层]` 全队默认「只退游戏、不关机」（`control_panel/power_cycle_scheduler.py`、`control_panel/panel.html`）**：
  - `PowerCycleConfig` 新增 `close_game_only: bool = True`（已同步普通版 `18900` 与废弃都市版 `18910`），停机/开机阶段跳过 `systemctl stop/start stealth-vm@<vm>`，保持 VM 与桌面常驻；
  - `18900` 控台顶部菜单新增「定时关机 / 重启…」弹窗（`#powerCycleModal`），支持循环开关机时长、固定维护窗口、关机前自动卖物与「仅退游戏不关机」勾选配置。
- **`[普通版专属]` 回城药店默认自动出售未锁定装备/材料（`dev_modules/cross_map_travel_hook.py`）**：
  - `DEFAULT_CONFIG["auto_sell_unprotected_equips"]` 与 `DEFAULT_CONFIG["auto_sell_unprotected_etc"]` 默认设为 `True`，未锁定的装备（Tab 0）与材料（Tab 3）回城自动出售，严格保留 `equip_sell_whitelist_ids`、`protected_item_ids`、卷轴、任务物品、绑定药水与飞镖。
- **`[普通版专属]` 地铁一号线<第4地区>（`103000105` / 大幽灵）路径与防抖修复（`dev_modules/platform_mode_hook.py`、`dev_modules/stuck_key_recovery_hook.py`、`dev_modules/motion_stability_hook.py`）**：
  - 收紧底层铁轨 `has_upper` 抢锁条件（增加 `abs(m.x - player.x) <= 680.0` 横向距离上限）；
  - `_resolve_subway_vertical_goal_y` 在 `walk`/`teleport` 中间态同向更近时优先取 `raw_dest_y`，防多层叠板跳过中间目标层；
  - 将 `waypoint_tolerance < navigation_walk_gap` 到达容差兜底扩展至 `free_platform` / `platform_center` / `work_platform_center`。
- **`[普通版专属]` 移除因血量停止攻击拦截（`dev_modules/box_fast_attack.py`、`tests/test_box_fast_dk_precast.py`、`tests/test_pickup_master_toggle_and_combat_opt.py`）**：
  - 删除 `_can_strike_now` 中 `if not _is_lightspeed(config) and _needs_urgent_heal(...)` 的停攻门控，龙咆哮（`1311006`）等技能在未开 0 帧模式下也不再因掉血停止攻击（自动吃药/加血本身逻辑保留）。

---

## v3.1.7 (2027-01-01)

### 客户端 WZJS 技能范围全量同步 + 自动等级检测、地铁垂直瞬移防反弹、小路灯 3.0.1 偏移自愈、诊断记录一键清理与跨面板硬锁/钱庄桥接修复

- **`[客户端 WZJS 真实技能范围与自动等级检测]` 全量同步 3.0.1 客户端实测技能范围表并自动按角色实时技能等级切换档位（`dev_modules/skill_catalog.json`、`dev_modules/skill_range_hook.py`、`dev_modules/auto_ap_sp_hook.py`）**：
  - 依据 3.0.1 客户端 Addressables WZJS v6 解包真值全量更新 30 个显式范围技能的 `lt/rb`/`range`/`mob_count`/`directional`，并为随等级变化技能生成分段 `level_ranges`（如 `2301002` 群体治愈 1–15 级 `250/150/150` → 16–30 级 `300/200/200`、`2311004` 圣光 150→160→170、`1311001` 枪连击、`1311006` 龙咆哮等）；
  - 新增 `_resolve_level_meta()` 自动从只读 DMA `CharacterData+0x50` 已学技能等级实时匹配档位，升级加点瞬间同步，无需手动输入等级；并在接口 `slot_envelopes` 透出 `skill_level`。
- **`[祭祀地铁上下反复瞬移根治]` 补齐垂直瞬移防过冲、反转冷却退避与同层清怪粘性（`dev_modules/stuck_key_recovery_hook.py`、`dev_modules/monster_skill_routing_hook.py`）**：
  - 阻断 `_v205_teleport_transfer` 越界回落原生垂直瞬移绕过防反弹的问题，修正活跃路点与最终路点异号冲突；
  - 新增通用垂直反转冷却（`up ↔ down` 退避 `2.5s → 5.0s → 8.0s`，同向多段爬层仍允许 `0.65s` 连跳）并强化同层近怪与当前目标粘性。
- **`[小路灯 3.0.1 新客户端自愈 & 攻击范围路由修复]`（`dev_modules/cross_map_travel_hook.py`、`dev_modules/monster_skill_routing_hook.py`、`dev_modules/skill_range_hook.py`、`dev_modules/classic_leveling_runner.py`）**：
  - 适配 12-31 新客户端 `0ce5cc02` `Scene` 基类偏移 `+24`，为 `street_lamp.LampReader.sample` 的 `"Npc"` 与 `"LayerModal"` 增加多偏移探测、`_named_game_object_fields` 与 `Transform` 子节点回退缓存；
  - 修复分怪路由扫描截断（改读真实技能包络 `max_x`、放宽纵向截断至 `450px`）、补全 `_combat_approach_point`/`_select_nearest_attack_target`/`_only_dying_in_reach` 非对称纵距支持，并限定 `103010001` `range_override` 仅作用于 `attack_key` 槽位。
- **`[运行记录一键清理修复]` 根治诊断页「导出 / 清理」按钮自递归爆栈且无清理接口（`dev_modules/wenrou_gi_shell_js_p2.py`、`dev_modules/macro_api_hook.py`）**：
  - 拆分「导出诊断包」与「清理记录」两个按钮，新增 `POST /api/diagnostics/local/clear` 安全清盘接口与多机共享目录低频 `lstat` 状态协同清零。
- **`[跨面板硬件锁与钱庄桥接修复]`（`dev_modules/cross_panel_hw_lock.py`、`control_panel/server.py`、`scripts/cross_panel_banker_bridge.py`）**：
  - 新增 `%APPDATA%\WenRouShared\hw_locks` 跨面板硬件互斥锁与 `409` 冲突保护；修复 `StdlibHttpClient` 按 origin 独立从 `GET /` 获取并隔离 `wm_session_token`（根治 `:18900`/`:18910` 403 报错），并在 `pre_shutdown` 提前将 `rig-13` 回城移交至 `:18910`。

## v3.1.6 (2026-12-31)

### 坠落主义 `103010001` 全木箱无红药放行 & 最底层安全回血、抓绳防二段跳飞出、`tab=4` 卖垃圾对齐与 `10万–20万` 金币买药门槛

- **`[坠落主义 103010001 下层放行与安全兜底]` 取消 0 红药下层限制、增设最底层安全区原地回血并修复抓绳飞出（`dev_modules/classic_leveling_runner.py`、`dev_modules/starter_leveling_1to21.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - **全木箱放行**：取消 `0` 红药时强制缩回上层/双箱限制，有无红药均放行使用全部 3 个安全箱台（`(-1312, 172)`、`(-1694, 437)`、`(-966, 438)`）下层清怪；
  - **下层就近沉底安全回血 + 不提前熄火**：`rest_in_map` 在 `y >= 380` 触发时改前往最底层安全地面 `(-950, 786)`（`y >= 650`）回血，不再关闭攻击横穿两层怪堆爬顶；且仅在真正站上顶部安全杆（`y=-35`）或最底层安全区（`y>=650`）后才停止攻击；在 `103000000` / `103000002` 无红药复活后须回血至安全线（`92%`）再出门；
  - **抓 `1号绳 (-1333)` 防左二段跳飞出**：在 `_maybe_recover_travel_stagnation` 对地面贴近向上绳索的停滞改走 `_safe_rope_grab_nudge`（按住 `up` 轻量对齐 + 垂直单跳），彻底消除 `(-1314, 172)` 滞留 5s 后左二段跳越过 `x=-1365` 掉进底层怪堆的问题。
- **`[微额补药限定射手村 + 10万–20万买药门槛]` 杜绝穷鬼频繁往返回城买 1 瓶药（`dev_modules/starter_leveling_1to21.py`、`control_panel/panel.html`、`dev_modules/wenrou_subpage_panels.py`、`dev_modules/wenrou_gi_shell_js_p2.py`）**：
  - 限定 `微额补药` 与 `缺钱卖垃圾再买药` **仅在射手村阶段（`Lv.<21` 且 `1000xxxxx`）执行**，离开射手村 / `Lv.21+` 彻底禁用微额买药；
  - `min_restock_mesos` 默认保持 `200,000`（`20万`），支持面板配置低至 `100,000`（`10万`）并在双端 UI 暴露输入项，同时将多控「填入推荐预设」中的 `allow_starter_micro_restock` / `sell_before_restock_when_poor` 改为默认 `false`。
- **`[商店 Tab 4 卖垃圾修复 & PageUp 主红药位自动升级]`（`dev_modules/cross_map_travel_hook.py`、`dev_modules/multi_potion_catalog.py`）**：
  - **商店 `tab=4`（其他栏）兜底对齐**：保留默认隐藏过滤同时，当商店实际展示出 `4031801` 路卡斯的推荐书 / `4161001` 新手指南等物品导致 `ui_rows > filtered` 时，自动切换未过滤 DP 锚点匹配（严格误差门控并禁用盲目移位点击），`4031801`/`4161001` 仅作行对齐锚点绝不出售；
  - **主红药键升级**：当 `PageUp` 占着青苹果等食物（`201xxxx`）而背包/副键已有橙水（`2000001`）时，自动把橙水升换到 `PageUp`。

## v3.1.5 (2026-12-31)

### 龙骑光速刷新学习与逐条 `UIScreenMsg` 抢怪首刀精准判定、以及 `103010001` 坠落主义智能上下换台修复

- **`[龙骑光速 · 刷新预测与逐条抢怪首刀归因]` 新增 `dev_modules/dk_respawn_predictor.py`、`dev_modules/ui_screen_msg_reader.py`、`dev_modules/dk_mob_exp_catalog.py`，升级 `dev_modules/box_fast_attack.py`、`dev_modules/dma_pacing_hook.py` 与双端监控状态展示**：
  - **双层混合刷新学习**：融合全图波次脉冲中位节拍与刷怪簇死亡 CD，按 `(map_id, channel)` 持久化到 `%APPDATA%\温柔冒险\dk_respawn_patterns.json`，切进同图未见频道自动热启动并在清窗期于 `T_spawn - lead_ms` 闭环自校准抢怪预出手；兼容方向技能先转身再攻击与对称全屏技（如 `1311006` 龙咆哮），光速战斗期跳过常规急回血打断。
  - **`UIScreenMsg(Clone)` 逐条浮动经验词条直读 + 怪物基础经验 `>50%` 首刀判定**：缓存 `UIScreenMsg(Clone)` 6 槽 `UnityEngine.UI.Text (+0xE8 m_Text)` 仅单批次 12 项轻量探针读取，精准识别 `得到经验值 (+XX)` 并自动剥离 `组队加经验(+X)` / `获取金币 (+XX)`；内置王冠之地 `211040001`（如 `6130103` 企鹅王 `EXP=220 → >110`）、雪人谷 `211040101`（含 `7130102` `EXP=0` 合体拆分怪豁免）、巨人之林 `105040306` 及 72 组已核验怪物数据库，对总经验回退并将龙骑光速期间 `CHARACTER_PROGRESS_INTERVAL_SECONDS` 从 `2.0s` 提速至 `0.25s`，杜绝延迟超时与多怪尾刀相加误判。
  - **轻量化状态徽章**：仅在单机版主面板（`dev_modules/theme_branding_hook.py`）与多控顶部摘要栏（`control_panel/panel.html` + `server.py`）新增紧凑型预判状态徽章。
- **`[坠落主义 103010001 箱台导航防卡死与智能上下换台]` 根治下跳掉穿 `y=497`、窄缘起跳失败与空中误切台（`dev_modules/motion_stability_hook.py`、`dev_modules/smooth_motion_hook.py`、`dev_modules/cross_map_travel_hook.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/fallingism_stand_selector.py`）**：
  - 加固 `sg1_platform_motion.drop_launch` 与 `jump_landing` 窄台中心夹紧（`22px` 内缩中段）、`harden_103010001_crate_edges` 路由强制走宽台中心段 `P66 (-1689)` / `P60 (-961)`（避开 `12px/23px` 窄端片），并在 `_density_update_anchor` / `_density_return_choice` 禁止空中切台、为 `103010001` `cross_map_point` 补齐 `segment=76` 解析；
  - 配合安全箱台路由与 `fallingism_stand_selector` 放宽触发条件：健康血量（`hp_pct > 80%`）下开放下层木箱智能切换（`0` 红药且未开魔法盾时仅使用直连 3 号绳的 `(-1312, 172)` ↔ `(-966, 438)` 双安全箱），`0` 红药且 `hp_pct <= 80%` 时提前锁回 `(-1312, 172)` 临近 1 号绳回血；
- **`[103010000 赴坠落主义走廊防折返死循环]` 修复前往 `103010001` 爬绳途中挨打低血/空蓝反向回城问题（`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/multi_potion_router_hook.py`）**：
  - 处于 `103010000`（废都南方工地）且 `cross_map` 正在主动前往 `103010001` 时，屏蔽 `55%` 低血与法师空蓝回城打断（仅在仍贴近 `top00` 入口 `x >= 600` 且危急低血 `hp_pct < 28%` 时才撤回 `103000000`），避免半途下跳倒跑 `3,356px` 穿过怪群死循环，直接继续爬入 `103010001` 顶部安全杆 `(-1180, -35)` 原地回血。

## v3.1.4 (2026-12-31)

### 适配 12-31 客户端 `3.0.1(1d0a9ad1bd)`、修复 `memsight_bridge` 分块读取与默认关闭幻影反宏钩子

- **`[12-31 客户端适配]` 新增 `3.0.1(1d0a9ad1bd)`（`build_id=0ce5cc0284f4dc2ebffcf1d2709811688db72f58c2c46dc41e4ffb6fcb1cfd3e`）已验证偏移、profile 与 seed 数据**：同步更新 `modules/offset_bundle.json`、`modules/offset_profiles.json`、`dev_modules/ext_offsets_bundle.json`、`dev_modules/offset_bundle_seed.json`、`dev_modules/offset_profiles_seed.json` 与 `dev_modules/offset_bundle_builder.py`。
- **`[DMA 读取稳定性]` 修复 `memsight_bridge.py` 分块读取截断问题**：将 `_ADAPTER_CHUNK_BYTES` 由 `4 * 1024 * 1024`（4 MiB）调整为 `512 * 1024`（512 KiB），避免 `kvm_fast` 4 MiB `FLAG_ZERO_PAD` 读取跨越稀疏 `.data` 页空洞时返回截断 `cnt` 并零填充后续有效单例槽位。
- **`[反宏幻影钩子开关]` 新增 `WM_ANTI_MACRO_ILLUSION_ENABLED` 环境变量显式开关（默认关闭）**：`dev_modules/anti_macro_illusion_hook.py` 提供 `is_illusion_hook_enabled()` / `install_anti_macro_illusion_hook_if_enabled()`，`app.py` 改为按需挂载并补充回归测试 `tests/test_anti_macro_illusion.py`。

## v3.1.3 (2026-12-31)

### 接入 `public_catalog_v1` 全量 20 组 Flow Matching 轨迹先验模型选择器

- **`[AI 轨迹与拟人 UI/运行态切换]` 完整接入 20/20 纯标准库轨迹先验模型库（`dev_modules/human_reach/ml_traj_policy.py`、`dev_modules/ai_trajectory_hook.py`、`dev_modules/wenrou_subpage_panels.py`、`dev_modules/wenrou_gi_shell_js_p2.py`）**：
  - 读取 `dev_modules/human_reach/assets/public_catalog_v1/manifest.json` 全部 20 组 Flow Matching 模型（含替代旧 `cvae/mdn` 的 `m19_latepeak_fm` [`RF(slice)=0.9175`] 与 `m20_left_fm` [`RF(slice)=0.8842 / RF(all)=0.9111`]，目录零 `cvae/mdn` 残留）；
  - 默认保留现网基准 `pc_flow_prior_v1.bin`（`m03_crisp_dit`），子页「AI 轨迹与拟人」新增分组选择器（默认保留 1 项 + 主力均衡/低检出推荐 7 项 + 风格特化 13 项），支持 `POST /api/ai-trajectory/prior` 实时校验切换 `load_default_prior()` 运行态先验；
  - 新增 `tests/test_public_catalog_v1_ui_and_switching.py`，并通过 `python -I` 零依赖隔离校验（20/20 全过）及 61 项轨迹/UI 回归全绿。

## v3.1.2 (2026-12-31)

### 幻影数字题渲染掩码只读兜底 + `103010001` 坠落主义闭环续航与定台攻击修复

- **`[反宏幻影数字题兜底]` 新增渲染器字形掩码识别与只读兜底（`dev_modules/illusion_glyph_fallback.py`、`dev_modules/anti_macro_illusion.py`、`dev_modules/anti_macro_illusion_hook.py`）**：
  - 集成从目标内存恢复的 160 组真实 960-bit 模板与 `MASK_DIMENSIONS`（`256×256` / `750×500`）识别算法；
  - 严格仅在主路径 `f0cb` 失效（`matched_index is None` / `not data0_ok` / `text_array_mismatch=True`）且 `Text[]` 恰好为 4 个互异数字 `'0'..'9'` 时惰性触发，**正常 `f0cb` 链路零额外 DMA 读取与零回归**；
  - 支持渲染器类哈希（`b64a6357...`）与 `Byte[]` 类名校验防指针错位误读，内置摘要结果缓存避免 200ms 轮询重复扫描；
  - **严禁绕过阶段门控**：仅在 `flag_116 == 0`、`float_f8 <= 0.0`、`float_f4 <= 0.0`、`flag_115 == 0` 且按钮 `interactable == True`、置信度 `>= 0.90` 且 `margin >= 0.065` 时允许 `clickable=True`，并记录 `answer_source = "glyph_mask_fallback"` 与 `glyph_fallback` 诊断字段；
  - 新增单元测试 `tests/test_anti_macro_illusion_glyph_fallback.py` 覆盖 `256×256` / `750×500` 识别、阶段门控与 Fail-Closed 边界。
- **`[自动冲级与坠落主义续航]` 修复 `103010001` 挂绳回血停滞、下打范围不足与 Lv.21+ 回跑射手村（`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`、`tests/test_v311_fallingism_sustain_and_stands.py`）**：
  - 移除 Lv.21+ 回退射手村逻辑，`103010001` 改走 `rest_in_map` 顶层台面原地回血（`72%` 撤退 / `90%` 恢复），并修复挂绳停滞（要求离绳且站上 `(-1180, -35)` 台面 `x >= rest_x - 100`）；
  - 0 红药锁上层安全箱 `(-1312, 172)` + `0.6s` 快检，并将 `103010001` 远程技能下发 `range_override`（`min_x=0, max_x=265, up_y=85, down_y=85`）解决 `down_y=50 < 59px` 站台不打怪问题；同步独立扫描 Tab-1 药水并补充完整单元测试与实机闭环验证（`rig-3` / `rig-4` 零死亡持续涨经验）。

## v3.1.1 (2026-12-31)

### 反宏幻影/扫描器/日志过滤加固、200ms 空闲轮询恢复、HTTP 线程池与 SSE 防泄漏、`HLM_RUST_DMA` 灰度回退及原生 Rust 组件同步

- **`[反宏检测与自愈]` 对齐偏移扫描器、幻影测谎钩子、日志过滤与发布保护（`dev_modules/anti_macro_offset_scanner.py`、`dev_modules/anti_macro_illusion_hook.py`、`dev_modules/anti_macro_log_filter.py`、`dev_modules/anti_macro_release_guard.py`）**：
  - 偏移扫描器过滤 `raw_u32 == 0` 假阳性候选，消除无效编码索引误命中；
  - 加固幻影测谎钩子端到端链路，新增 `anti_macro_log_filter.py` 并由 `anti_macro_release_guard.py` 统一挂载，过滤高频反宏噪音日志，避免刷屏掩盖关键告警。
- **`[DMA 调度与日志]` 恢复空闲期 200ms 反宏轮询节拍与 5MB UTF-8 日志轮转（`dev_modules/dma_pacing_hook.py`、`memsight_core/applog.py`）**：
  - 将空闲引擎（`is_live_engine_idle()`）反宏采样节拍从 `1.0s` 恢复至 `0.20s`（严格低于 `stale_snapshot_ms=500ms`），并修复失活线程判断分支，避免空闲期间反宏快照过期；
  - `AppLogger` 补充完整年月日时间戳与 `5 MB` UTF-8 单备份轮转（`.1`），防止长跑日志无限膨胀。
- **`[控制面板与前端]` 回迁 HTTP 线程池与 SSE 泄漏修复、更新统一舰队视图与静默脚本（`control_panel/server.py`、`web/`、`scripts/`）**：
  - 合入控制面板有界 HTTP 工作线程池与 SSE 连接清理修复，杜绝慢客户端/断连导致的线程或文件描述符泄漏；
  - 同步 `web/static/fleet_view_unified.js` 及静默启停脚本 `restart_panel_silent.ps1` / `start_wenrou_silent.ps1`，修复无头截图回退。
- **`[DMA 加速与灰度]` `HLM_RUST_DMA` 按机台灰度门禁、批量去重与自动回退加固（`dev_modules/kvm_fast_client.py`、`dev_modules/wenrou_v4_bridge.py`）**：
  - 支持按机台控制 `HLM_RUST_DMA` 灰度与故障自动回退至纯 Python 链路；
  - `WenRouDmaClient.read_batch_compact` 对同批次重复 `(addr, size)` 自动去重并按原序还原，同时移除硬编码旧盘符 `G:\N100_Setup` 资产路径依赖；安装器 `stage` 校验同步断言 `data/wenrou_assets.wrai` 存在。
- **`[原生 Rust 组件与练级/跨图]` 同步 `wenrou_ffi.dll`（`922,624 B`）、`wenrou-server.exe`（`3,620,352 B`）与 `verdict_cards` 资产，并合入练级/跨图修复**：
  - 同步纯标准库 Rust Zlib DEFLATE 压缩与严格偏移校验构建的原生二进制及 KPQ 判定卡片素材（`native/win64/assets/verdict_cards/`）；
  - 同步 `v3.1.0` 以来全部跨图脱困与练级修复（`UIQuestTimer` HUD 过滤、瓶颈边 `route_cooldown` 1.5s 封顶、Lv.21+ 废都 `103010000/103010001` 55% 无红药撤退阈值、VIP 安全绳商店分支与掉落稳定性钩子）。

---

## v3.1.0 (2026-12-30)

### `wenrou-v4` Rust FFI 核心与原生服务端随包集成、实机灰测对账通过与脱困/HUD 修复合入

- **`[通用底层]` 随包内置 `wenrou-v4` Rust FFI 动态库与加载桥（`native/win64/wenrou_ffi.dll`、`dev_modules/wenrou_v4_bridge.py`）**：
  - 随安装包内置 `native/win64/wenrou_ffi.dll`（`526,848 B`，39 导出符号，纯 Release CRT 零外部依赖），通过 `dev_modules/wenrou_v4_bridge.py` 优先加载随包 DLL（无需依赖外部 `G:\N100_Setup`），同时支持 `WENROU_V4_DLL` / `WENROU_V4_ASSETS_WRAI` 环境变量覆盖，缺失或加载失败时自动回退旧路径与纯 Python 实现。
- **`[通用底层]` DMA 批读与跨图资产链路优先切换至 `wenrou-v4` FFI 桥（`dev_modules/kvm_fast_client.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - `kvm_fast_client.py`（`HLM_RUST_DMA=1`）与 `cross_map_travel_hook.py`（`HLM_RUST_ASSETS=1`）优先走 `wenrou-v4` FFI 桥执行高频内存读取与地图/资产检索，保持现有接口与纯 Python 回退语义不变。
- **`[通用底层]` 随包内置原生 `wenrou-server.exe`、零构建链 SSE 前端与静默启动脚本（`native/win64/wenrou-server.exe`、`web/`、`scripts/start_wenrou_silent.ps1`）**：
  - 内置 `native/win64/wenrou-server.exe`（`1,732,096 B`）、`web/` 零构建链模块化 SSE 前端（9 文件：`index.html` 与 `static/` 下 8 个 CSS/JS 模块）以及 `scripts/start_wenrou_silent.ps1`（`ShowWindow=0` 零弹窗静默拉起）。
- **`[通用底层]` `rig-13` 实机灰测对账与验证门禁 100% 一致**：
  - Rust 核心测试 `cargo test 130/130`、`clippy -D warnings` 0 警告、`canary_staging_verify` 29/29 全部通过；单机稳态占用 **WS 8.06 MB / Priv 2.12 MB / CPU 2.52%**；安装包 `stage` 阶段新增 5 项必含文件断言与脱网剥离 `PATH` 的 `wenrou_v4_bridge.ffi_version()` 加载冒烟。
- **`[通用底层与 UI 识别]` 合入 `v3.0.38` 之后的两项关键修复（`01ce631`、`8e6607a`）**：
  - `01ce631`（`dev_modules/ui_layout_dma_reader.py`、`dev_modules/cross_map_travel_hook.py`）：忽略纯数字 Buff/技能 HUD 节点（如 `2001002`），防止被误判为阻挡性弹窗；
  - `8e6607a`（`dev_modules/cross_map_travel_hook.py`、`dev_modules/classic_leveling_runner.py`）：防止平层受击击退误重置脱困停滞计时，并阻断撤退途中配置同步覆盖当前撤退状态。
- **`[普通版专属]` 全量安装包 `Setup.exe` 升级说明（`installer/build_installer.py`、`installer/WenRouMaoXian.iss`）**：
  - `installer/build_patch.py` 严格禁止打包 `.dll` / `.exe`，因此本次 `3.1.0` 仅分发全量无卸载原地升级包 `温柔冒险-3.1.0-Setup.exe`（不发布 `Patch.exe`）；安装包仅收录 `native/win64/`（不打包 Linux C 源码目录），`StopTargetDirProcesses` 已支持升级前自动停掉 `{app}\native\win64\wenrou-server.exe`。

---

## v3.0.38 (2026-12-30)

### 恢复顶栏测谎入口、根治空蓝挥空气/撤退互打/脱困重置与加固 Lv.21–30 废都链路

- **`[多控台界面]` 恢复主顶栏 `🛡 测谎日志` 直显入口并补全铃铛 `anti_macro` 文案映射（`control_panel/panel.html`）**
- **`[通用底层与空蓝战斗]` 彻底修复空蓝 `lctrl` 近战继承 280px 魔法双击覆写导致挥空气的 P0 漏洞（`classic_leveling_runner.py`、`skill_range_hook.py`）**：切近战清除 `key_skill_overrides`、增加漂移自愈与 `skill_range_hook` 远程/近战错配保护；大蓝池法师（`mp_max >= 500`）魔法双击退出门槛提至 `100 MP` 消除 3–6s 抖动。
- **`[撤退与脱困同步]` 根治 `travel_stop` 2.6s 互打、药店中转往返死循环与连续 4 次 `步1/4` 脱困重置（`starter_leveling_1to21.py`、`multi_potion_router_hook.py`、`rig_core_arbiter.py`、`cross_map_travel_hook.py`）**：统一空蓝/脆皮 `52%` 撤退线并禁止 `grind` 取消安全城撤退；补齐 `VICTORIA_SAFE_REST_MAPS` 的射手村集市 `100000100` 与 `traveling_to_shop` 安全相位；脱困后按实时新坐标刷新锚点并加 `2.0s` 冷却防重置。
- **`[Lv.21–30 废都链路加固]`（`multi_potion_router_hook.py`、`starter_leveling_1to21.py`、`classic_leveling_runner.py`）**：新增 `103010001` 快速撤退保护、统一废都卖物补药有效购买力门槛，低蓝药阶段关闭 `103010001` 高台定点以支持地面正常打怪与顺路拾取金币/材料。

---

## v3.0.37 (2026-12-30)

### 顺路拾取金币、彻底打破空蓝贫穷循环与前序版本审计修复

- **`[通用底层]` 顺路拾取金币与拾取优先级重构（`dev_modules/pickup_priority_hook.py`、`dev_modules/multi_potion_router_hook.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - 新增零绕路非阻塞 `maybe_opportunistic_meso_pickup`（通过 `engine._pulse` 触发，不打断移动/跨图方向键、主城禁触、遵循用户开关与框选边界），并接入 `resolve_dynamic_potion_routing` 与原地热更新（`hot_reload_cross_map_in_place` 重载并重装 `pickup_priority_hook`）。
  - 脚下非黑名单金币不再被远处高优先级掉落遮蔽，优化金币拾取半径钳制与黑名单短 TTL（`8s / 6次`）；出枫叶岛自动拾取守卫保持 `selected_loot_include_money=True`。
- **`[经典练级与经济循环]` 消除空蓝死循环、Lv.21–24 锁死 `100010000` 与 `y=-355` 20s+ 脱困（`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - 将微额纯金币补药门槛降至 `1,200m`（有可卖垃圾时优先 `sell_then_restock`，无垃圾时直接 `restock_potions`），消除 `1,200..4,999m` 死区；解除 Lv.21–24 法师 `mesos < 5000 && mp < 10` 数学锁死在 `100010000` 的问题（`>= 6` 瓶蓝药即晋级，有 `>= 1,200m` 先就近补药）。
  - 补全 `sellable_junk_est_mesos` 保守估值，按 `现金 + 估值` 对齐 `_should_poor_sell_restock`、冷却时长（瞬时失败 `180s`、常规 `240–480s`）与退避提前解除门槛。
  - 修复低蓝药/无蓝药误开魔法盾 `2001002` 问题（取消非 `100010000` Lv.21+ 旁路，改为 `>=5` 开启 / `<=2` 关闭滞回 + 高危图低血紧急豁免），并同步二次 `_sync_grind_profile` 参数。
  - 在 `100010000` 低红/低蓝状态将 `combat_region_top` 设为 `-290.0` 直接排除 `y=-355` 两块孤立高台；高台停滞改为 `2.5s` 速降 `down+jump`（孤立高台同层先小幅侧移再下跳，保留实体悬崖 `step 3 -> step 0` 路径）。
- **`[前序版本审计与底层加固]`（`dev_modules/multi_potion_router_hook.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/cross_map_travel_hook.py`、`dev_modules/anti_macro_illusion*.py`、`dev_modules/kvm_rig_screenshot.py`）**：
  - 修复 `multi_potion_router_hook.py` 在 `100010000` 上将空蓝切近战（`lctrl`）强行覆写回 `home/ranged` 导致空挥不打怪的 P0 冲突，并增加 `attack_key/mode` 漂移自愈。
  - 修复 `v3.0.31` 安全城禁喝药写入 300s LKG 缓存导致出城遇 DMA 抖动时禁喝保命药的 P0 漏洞；对齐 `hunt_map_lv16_21 == 100010000` 全城镇 `80%` 恢复线、Lv.21–24 撤退保护、脆皮/空蓝 `52%` 安全余量及怪物图残留 `selling` 状态不屏蔽紧急撤退。
  - 修复 `v3.0.33` `UISkillEffectChange(Clone)` 无按钮弹窗无限冻结挂机循环、`v3.0.26` `target_blue=0` falsy 回归、微额买药 `insufficient_mesos` 误锁 30 分钟、以及热更新重绑 `StarterLevelingConfig` 与 `_nsa`。
  - 修复 `anti_macro_illusion_hook.py` `notice=True` 坐标缩放契约与 `kvm_rig_screenshot.py` Windows 默认桌面句柄泄漏。

---

## v3.0.36 (2026-12-30)

### 抬高城镇顺路补药最低金币/堆叠门槛，消除低收益 720s 冷却锁定

- **`[经典练级与经济循环]` 优化 `_should_poor_sell_restock` 城镇内门槛（`dev_modules/starter_leveling_1to21.py`）**：
  - 将安全城镇（`in_safe_town`）内触发 `sell_then_restock` 的最低门槛从 `mesos >= 600 or cnt >= 5 or qty >= 25` 调整为 `mesos >= 650 or cnt >= 7 or qty >= 25`（未知明细 fallback `slots >= 7`），防止因仅有 `5` 组零碎 1–2 个材料（总计 7–12 件）+ `340–414` 金币便过早进店、仅购得 2 瓶药水并触发 `720s` 冷却锁定。

---

## v3.0.35 (2026-12-30)

### 安全城休整顺路清包补药与小批药水自动绑键

- **`[经典练级与经济循环]` 低金币回城休整期间自动顺路卖垃圾买蓝药并支持小批绑键（`dev_modules/starter_leveling_1to21.py`）**：
  - `_should_poor_sell_restock` 感知当前是否已身处安全城镇（`cur_mid in VICTORIA_SAFE_REST_MAPS`，如回城回血中的射手村 `100000000`）：在安全城中只要金币 `>= 600` 或材料 `>= 25` 件 / `>= 5` 格即触发 `sell_then_restock` 就近赴商店（`100000102`）卖材料购入橙/蓝药水，野外则保持防频繁 6 跳门槛（`>= 1200` 金币或 `>= 950` 金币且材料 `>= 38`）；
  - 新增 `_needs_potion_bind` 助手并在 `Lv.10–21` 与 `Lv.21+` 两条规划路径统一启用：当快捷栏未绑药（`usable <= 0`）且城镇内持有 `>= 1` 瓶（或野外 `>= 3` 瓶）新购药水时即触发 `bind_potions`，修复微额购入 `< 5` 瓶蓝/红药时未触发绑键导致空蓝罚站的问题。

---

## v3.0.34 (2026-12-30)

### 消除 `multi_potion_router_hook` 与 `starter_leveling` 在 45%–50% HP 区间的回城/练级拉锯冲突

- **`[通用底层与经典练级]` 对齐 `_maybe_beginner_fast_retreat` 与 `starter_leveling_1to21` 的 45% 撤退 / 80% 返图阈值（`dev_modules/multi_potion_router_hook.py`、`dev_modules/starter_leveling_1to21.py`）**：
  - 修复 `multi_potion_router_hook._maybe_beginner_fast_retreat` 在 `100010000` 对 Lv.18–20 无药角色硬编码 `50.0%` 回城与 `85.0%` 解除 `low_hp_no_potion` 告警，导致角色在 `45%–50% HP` 时与 `starter_leveling_1to21`（`rest_hp_pct=45%`、`resume_hp=80%`）相互打架、反复发起并取消 `100010000 <-> 100000000` 跨图移动的问题；
  - `starter_leveling_1to21.plan_step` 在已进入安全城镇（`in_safe_10` / `in_safe_21`）且 `usable_hp <= 0`、`hp_pct < max(eff_rest_hp, 55.0)` 时自动锁定 `resting_for_hp=True` 保持 `rest_heal` 直至达标返图，杜绝 `47% HP` 无药直接出城。

---

## v3.0.33 (2026-12-30)

### 自动关闭升级技能解锁提示弹窗 `UISkillEffectChange(Clone)`

- **`[UI 识别与弹窗清理]` 修复升级后 `UISkillEffectChange(Clone)` 弹窗滞留画面中心导致跨图停滞的问题（`dev_modules/ui_layout_dma_reader.py`、`dev_modules/npc_shop_actions.py`）**：
  - `ui_layout_dma_reader._match_shop_layout` 将 `UISkillEffectChange(Clone)` 纳入 `blocking_windows` 文本节点提取与 `text` 拼接，完整读取「祝贺你 升级 ... 等级后 ...」弹窗文案及 `ok_btn` / `close_btn`；
  - `npc_shop_actions._SAFE_NOTICE_MODAL_WINDOWS` 纳入 `UISkillEffectChange(Clone)` 并补充 `"等级后"` 安全关键词，同时保持 `_UNSAFE_NOTICE_KEYWORDS`（断线/测谎/交易等）严格拒点保护，使练级 runner 在升级瞬间即可自动确认关闭提示框，不再拖到跨图卡墙才触发清理。

---

## v3.0.32 (2026-12-30)

### 优化 Lv.18+ 法师安全低血撤退阈值与避免低金币小包频繁往返 1 瓶药买药循环

- **`[经典练级]` 优化 Lv.18+ `100010000` 安全回血阈值并延后小包低收益往返补药（`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`）**：
  - `_effective_no_potion_rest_hp_pct` 与 `_should_mage_oom_retreat` 在 `100010000`（`lv >= 18`）下放宽至尊重 `cfg.rest_hp_pct`（最低 `45%`），`resume_hp` 在 `rest_hp_pct <= 50%` 时从 `92%` 调整为 `80%`，消除每 4-5 分钟 65% HP 撤退坐城 3 分钟导致的经验与路径浪费；并修正在 `100000000` 中转时误用 `85%` 多跳阈值触发 `rest_heal` 的问题；
  - 新增 `_should_poor_sell_restock`：在 `lv >= 18` 且主练级图为 `100010000` 时，除非金币已达 `>= 1,200`（单次可买成组药水）或背包待卖已满（`>= 10` 组或 `>= 50` 个），否则延后 6 跳 `sell_then_restock` 往返，避免每 12 分钟花 ~150s 仅买 1 瓶药水并把金币清零至 `60..100`；
  - `classic_leveling_runner._sync_grind_profile` 将 `100010000` 无红药孤立高台 (`Ribbon Pig` `y=-595`) 避让保护扩展至 `Lv.16..24`，避免缺蓝缺药 Lv.21-24 保底法爬上顶部窄台。

---

## v3.0.31 (2026-12-30)

### 禁止在无怪安全城镇/集市/商店内提前喝光刚买的红蓝药水

- **`[通用底层]` 修复刚在杂货店买完药、走出商店在集市/城镇安全区就被 `potion_monitor` 立即喝光（`dev_modules/multi_potion_router_hook.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - 将 `100000100..100000109`（射手村集市/杂货店）补入 `_TOWN_INDOOR_MAP_RANGES`；
  - 在 `multi_potion_router_hook.resolve_dynamic_potion_routing` 内检测安全城镇/商店地图（`_is_safe_town_no_drink`）：在无怪安全城镇内禁用蓝药自动饮用（城镇免费回蓝），并在 `HP >= 30%` 时禁用非急救红药自动饮用（城镇免费回血），将买到的药水完整保留至练级地图战斗使用；同步纳入 `hot_reload_cross_map_in_place` 热重载清单。

---

## v3.0.30 (2026-12-30)

### 修复控制面板 `/api/hot-reload` 扇出与热重载后 `_ACTIVE_APP_STATE` 丢失

- **`[通用底层]` 修复热重载清空 `starter_leveling_1to21._ACTIVE_APP_STATE` 导致 `/api/starter-leveling/status` 脱钩（`dev_modules/cross_map_travel_hook.py`、`dev_modules/starter_leveling_1to21.py`）**：
  - `hot_reload_cross_map_in_place` 重载 `starter_leveling_1to21` 时保留并回写 `_ACTIVE_APP_STATE`；`_resolve_app` 在 `_ACTIVE_APP_STATE` 为空时兜底读取 `cross_map_travel_hook._ACTIVE_APP_STATE`；`get_or_create_controller` 按类名识别并在必要时就地重绑定 `__class__`，防止新建空配置覆盖在线运行中的控制器与 runner。
- **`[多控一面板]` 修复 `/api/hot-reload` 调用不存在的 `list_instances()` 报错（`control_panel/server.py`）**：
  - 改为优先调用 `self.manager.list_all()` 枚举所有在线实例并扇出 `/api/cross-map/hot-reload`。

---

## v3.0.29 (2026-12-30)

### 零停机热重载覆盖 `starter_leveling_1to21` / `classic_leveling_runner` / `npc_shop_actions`

- **`[通用底层]` 扩展 `hot_reload_cross_map_in_place` 实现全链路零中断在线热更（`dev_modules/cross_map_travel_hook.py`）**：
  - 原 `/api/cross-map/hot-reload` 仅重载 `ui_layout_dma_reader` 与 `cross_map_travel_hook`，未覆盖商店动作、新手/1–80 规划器及执行器线程对象；现补充按序重载 `npc_shop_actions`、`starter_leveling_1to21`（保留 `_INSTALLED` 标志）与 `classic_leveling_runner`，并在原地重绑定 `app._wm_starter_leveling_ctrl.__class__` 与 `sl_ctrl._runner.__class__`，在不中断在线挂机进程的前提下让最新修复立即在实机生效。

---

## v3.0.28 (2026-12-30)

### Lv.30 达标自动停机交接、出租车重连防锁死与购药确认延迟重试

- **`[通用底层]` 修复达成目标等级 `complete_handoff` 不会停止引导并持续刷屏日志（`dev_modules/classic_leveling_runner.py`）**：
  - 达标 `lv >= target_level` 后先确保抵达 `handoff_map_id`（若配置），随后恢复挂机开关、持久化关闭 `starter_leveling.enabled` 并调用 `self._stop_evt.set()` 干净收尾，日志按等级去重。
- **`[通用底层]` 修复跨图 `stop_travel()` / 掉线重连后 `_taxi_worker_busy` 残留导致卡死（`dev_modules/cross_map_travel_hook.py`）**：
  - 为金银岛中巴线程增加代数 `_taxi_worker_gen` 校验，并在 `stop_travel()` 内同步递进代数与重置 `_taxi_worker_busy = False`，防止旧线程挂起或收尾覆盖新流程状态。
- **`[通用底层]` 修复购药包延迟漏绑与微额补药后快捷栏缓存陈旧（`dev_modules/npc_shop_actions.py`、`dev_modules/cross_map_travel_hook.py`、`dev_modules/classic_leveling_runner.py`）**：
  - 商店购买确认在首次 `0.22s` 读包未涨时追加 `0.65s` 重读确认；`potion_restock_done` 日志记录 `pre_buy_info`、`pre_buy_mesos` 与 `bind_res`；`runner` 检测到新一轮微额购药后主动清空 `_kb_cache` 立即刷新绑药键位。

---

## v3.0.27 (2026-12-30)

### 经典法师 Lv.21 低金保底防往返死循环与组队多队长名同步修复

- **`[通用底层]` 修复 Lv.21~24 低金币无蓝药法师从射手村跨全岛步行 11 跳进坠落主义后空蓝往返死循环（`dev_modules/starter_leveling_1to21.py`）**：
  - 在 `lv21_80_hunt` 中，当处于 `21 <= lv <= 24` 的一转及以上法师仍位于 `hunt_map_lv16_21 == 100010000` 安全侧（`cur_town == 100000000`）且 `mesos < 5000`、`usable_mp < 10`、`mp_potion_qty < 10`（未达 20w 大额补给门槛）时，继续留在 `100010000` 保底练级攒金币与蓝药，直到备足蓝药或达到 Lv.25 再前往 `103010001`；已在废都侧（`103000000`）时不回走。
- **`[通用底层]` 修复组队成员侧配置逗号分隔队长名时 `_sync_classic_party_if_needed` 无法触发同队频道同步（`dev_modules/npc_shop_actions.py`、`dev_modules/classic_leveling_runner.py`）**：
  - 新增 `_party_has_any_member(party, names)` 辅助函数并在 `_sync_classic_party_if_needed` 的 `member` 分支调用，避免将整串 `"A,B"` 直接传入精确相等匹配导致永远跳过 `_sync_member_channel_to_partner` 并反复尝试接受邀请。

---

## v3.0.26 (2026-12-30)

### 药店补给目标零值保留与废都药店 NPC ID 键名统一

- **`[通用底层]` 修复 `restock_potions` 将显式 `target_blue=0` 误强转为 `200`（`dev_modules/classic_leveling_runner.py`）**：
  - 修复 `tick_once` 调用 `action_shop_buy_potions_and_refill` 时用 `or 200` 覆写 `0` 的缺陷，改为仅当字段为 `None` 时回退默认值 `200`，确保战士/飞侠/弓箭手等非蓝药职业不会误预留 70% 金币去买蓝药。
- **`[通用底层]` 修复跨图卖物后买药分支仅读取 `npc["npc_id"]` 忽略 `npc["id"]`（`dev_modules/cross_map_travel_hook.py`）**：
  - `npc_id_buy` 统一按 `npc.get("npc_id") or npc.get("id") or 0` 解析，正确传入废都药店实机 NPC `1051002` 等注册表 ID，消除误退回无坐标默认 `1052002` 的问题。

## v3.0.25 (2026-12-30)

### Lv.16–20+ 无药安全与 Lv.21+ 纯智法师防近战猝死加固

- **`[普通版专属]` Lv.16–20 零/低药屏蔽 100010000 顶层锻带猪死区（`dev_modules/classic_leveling_runner.py`）**：
  - `_sync_grind_profile` 新增 `usable_hp_pots` 实参，在 `100010000` 对 `16 <= level <= 20` 且可用红药 `<= 2` 的角色保持 `combat_region_enabled=True, combat_region_top=-420.0`，避免爬升至 `y=-595` 死区平台被击杀。
- **`[普通版专属]` Lv.21+ 坠落主义等外围地图纯智法师禁切 OOM 近战并强制安全撤回（`dev_modules/classic_leveling_runner.py`、`dev_modules/starter_leveling_1to21.py`）**：
  - `_sync_grind_profile` 仅允许 `mid == 100010000` 或 `level < 16` 启用 OOM 近战保底（`lctrl`），在 `103010001` 等 Lv.16+ 外围地图保持 `attack_mode="ranged"` 与 `attack_key="home"`；
  - `_should_mage_oom_retreat` 在 `lv21_plus=True` 且 `mid != 100010000` 时空蓝无蓝药一律触发 `retreat_safe_town`，防止手持 3+ 瓶红药却切近战贴脸三眼章鱼/蓝蘑菇猝死。

## v3.0.24 (2026-12-30)

### 练级续航提速、跨图同层防倒退脱困与快攻低血安全补药联动

- **`[通用底层]` 快攻低血紧急吃药代理配置兼容（`dev_modules/box_fast_attack.py`）**：
  - 修复 `_needs_urgent_heal` 仅检查已废弃的 `auto_potion` 字段而在 `health_potion_enabled` / `health_skill_enabled` 启用时误返回 `False` 的问题，使快攻期间低血立即暂停出手让位吃药/回血。
- **`[通用底层]` 跨图卡墙脱困同层与高台防误触发（`dev_modules/cross_map_travel_hook.py`）**：
  - 高台实际大步横向走位期间将假停滞脱困阈值由 `5.0s` 延至 `8.0s`，避免刚起步即误触 `down+lalt`；
  - 角色与目标传送门已处同一地面 Y 层（`abs(cur_y - hy) <= 35`）时跳过原地 `步3/4 down+jump`，且贴近传送门（`<= 240px`）时跳过反方向倒退 `步4/4`，直接朝传送门二段跳越过阻挡。
- **`[普通版专属]` 法师城镇回补与贫穷微额补药节流提速（`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - 安全城恢复出城血线统一提至 `92%`（消除 `100010000` 仅 7% 缓冲导致的往返乒乓），`lv >= 12` 法师安全城回蓝目标调至 `26%`，`lv >= 18` 在 `100010000` 零药水回撤与 OOM 撤离血线调至 `65%`；
  - 极低收益穷鬼微额补药（购入 `<= 2` 瓶且剩余金币 `< 800`）退避由 `300s` 延长至 `720s`，并在 `_sync_grind_profile` 统一开启 `travel_jump_enabled`。

## v3.0.23 (2026-12-29)

### 商店微额补药闭环、防降级自动换装、组队退避、跨图爬层脱困与重连让路守卫

- **`[通用底层]` 商店微额补药与价格识别修复（`dev_modules/cross_map_travel_hook.py`、`dev_modules/npc_shop_actions.py`、`dev_modules/lifecycle_ui_reader.py`、`dev_modules/starter_leveling_1to21.py`）**：
  - 将卖物后微额补药底线由 `400` 降为 `200` 金币（非魔法药时 `160`），解决贫穷号卖物后持 `200–399` 金币空手折返；同时放宽城镇/低金币贫穷卖药门槛至 `>=4组且>=12件且>=240金币`；
  - 修复 `action_shop_buy_potions_and_refill` 在橙药为蓝药留预算时误置 `insufficient_mesos=True` 导致后续蓝药失败掩盖真实原因、微额补药瞬时 `no_purchase_made` 误锁 30 分钟的问题（改为走 300s 常规冷却）；
  - 修复 `_parse_shop_buy_from_nodes` 商品行价格匹配按最近 Y 坐标优选，避免被相邻行价格覆盖。
- **`[普通版专属]` 自动换装防降级、组队退避、Lv.21 爬层与坠落主义射程修复（`dev_modules/classic_leveling_runner.py`、`dev_modules/npc_shop_actions.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - `action_auto_equip_best_gear` 新增 `min_tier_by_group` 与被顶回高阶装备当轮自动回穿；`_ensure_best_gear_equipped_if_needed` 在升级时绕过 `120s` 节流立即校验；
  - 部分在线组队且缺席重试 `>=2` 次时，打怪图不再中断挂机邀请离线队友，冷却升至 `600s`；
  - 跨图位于目标传送门下方爬层（`cur_y - hy > 35`）时跳过步 3/4 `down+jump`，并在多层图横向推进 `>=60px` 时刷新停滞锚点；`103010001` 坠落主义垂直射程对齐 `85px`。
- **`[通用底层]` 执行器让路守卫加固（`dev_modules/classic_leveling_runner.py`）**：
  - `tick_once()` 新增对 `NetworkDisconnectGuard.active`、`channel_manager_hook.is_switching_active()` 及 `crash_recovery_hook`/`host_lifecycle` 忙碌状态的严格让路，杜绝恢复期间抢回自动化或误点弹窗。

## v3.0.22 (2026-12-29)

### 自主练级闭环修复（拾取/商店卖物/法师续航/组队并发/AP-SP 重试/Lv.21 衔接）

- **`[通用底层]` 拾取半径、分层优先级与抓包距离对齐（`dev_modules/classic_leveling_runner.py`、`dev_modules/pickup_priority_hook.py`、`dev_modules/box_fast_attack.py`）**：
  - 恢复远程模式发现半径 `pickup_radius=220`（近战 `128`），解决法术远程击杀掉落物全部被 `52px` 截断丢弃的问题；
  - 修复全图出现不可达高优卷轴时裁剪低优层导致全图零拾取的缺陷，改为按优先级逐层回退 `orig_refresh`；
  - 卷轴（`204xxxx`）与装备（`100xxxx–199xxxx`）豁免刷怪攻击抢占，并将 `_pickup_if_ready` 抓包半径限幅收紧至 `30×36px`，杜绝站在掉落物旁提前停步空按 `z` 并拉黑 `25s`。
- **`[通用底层]` 商店卖物、装备保护与补给流转修复（`dev_modules/cross_map_travel_hook.py`、`dev_modules/starter_leveling_1to21.py`、`dev_modules/npc_shop_actions.py`）**：
  - 修复 `>5` 件卖物时合成伪 `text_w=0.0` 导致跳过物品行及回退单击复用过期坐标的问题；增加未达等级未来阶法师短杖/长袍防误卖保护；
  - 放宽贫穷卖药垃圾阈值（`>=2组`、`>=12/14件`、`360/400金币`）并按实际堆叠数量提前解除 300s 补给退避；城镇回蓝线调整为 `38%`；
  - 修复 `_read_inv_snapshot` 回退错参 `TypeError` 与 `inv_after` 校验缺陷，补齐城镇休整自动穿装与诊断日志。
- **`[普通版专属]` 法师 OOM 防震荡、绑药与补药恢复、AP/SP 重试、组队非阻塞与 Lv.21 就近补给（`dev_modules/classic_leveling_runner.py`、`dev_modules/auto_ap_sp_hook.py`、`dev_modules/npc_shop_actions.py`、`dev_modules/starter_leveling_1to21.py`、`dev_modules/channel_manager_hook.py`）**：
  - 针对 `Magic Claw (2001005)` 将 OOM 近战退出线提高至 `44 MP`（`2001004` 保持 `24 MP`）并显式关闭 `buff_enabled`，消除 `home <-> lctrl` 高频抖动；
  - 修复 `_ensure_potions_bound_if_needed(force=False)` 异常关闭自动化未恢复、补药后硬编码伪快照误触发 300s `already_bound` 退避，以及 `shop_not_open`/`hid_busy` 等瞬时失败直接锁死 900s 的问题（改为 45s 短重试、3 次失败升级）；
  - 修复 `_sync_ap_sp_if_needed` 在跨图期间强推加点及未核验零加点清零重试状态的问题；修复 `auto_ap_sp_hook` `UISkill` `+` 按钮重扫与 `_apply_beginner_sp_formula`；
  - `action_classic_party_leader_invite` 新增 6 人满队保护并在点击 `BtStart` 后释放 `HidActionGuard` 再轮询（不再阻塞 HID 12s），`_sync_classic_party_if_needed` 补齐 `try/finally` 自动化恢复与队员自动追随队长频道、`sync_party_reconnect_channel` 优先锁定在线队长频道，以及 `action_classic_party_member_accept` 兜底 `enter` 实态验证；
  - Lv.21 切入 `STAGE_LV21_80_HUNT` 未抵达废都区域前优先使用当前区域药店与安全城，避免跨图长途断药。
- **`[多控台与门禁]` UI 锁线标识与测试校准（`control_panel/panel.html`、`tests/`）**：
  - 在 `fmtCharSummary()` 中恢复 `party_reconnect_channel_synced` 锁线图标显示（`🔒`）；更新 `test_v160_lane5_packaging_gates.py` 41 钩子校验并补充全套回归单测。

## v3.0.21 (2026-12-29)

### Apple HIG 双主题工作台重架构（9.3/10 放行）、多控台静默无窗启动、路径诊断加固与 Lv.10–21 起号续航全量合入

- **`[普通版专属]` 多控台与全子页 Apple Graphite / Paper 设计语言深度重构（`control_panel/panel.html`、`dev_modules/wenrou_*`、`device_center/host.py`、`results_ui/__init__.py`）**：
  - 经 4 轮像素级审美评审（4.4 → 8.3 → 8.9 → **9.3/10 正式放行**），外层顶栏收拢为 **单行 48px / 3 组 ≤6 项 / 唯一蓝色实心主按钮**；侧栏收窄至 **232px / 64px / 隐藏三态**，底部操作区从 430px 压至 **44px**，长名中间省略保留 `#6` 尾号；
  - 全部后端底层参数（DMA、`kvmfast://`/`rawtcp://`、`memmap`、KMBox IP/UDP/UUID、端口、鉴权键）迁入独立 **「连接设置」Sheet** 并默认折叠于「高级」区；「删除机器」独立至底部危险区；
  - 内嵌子页由 4 层壳压至 **2 层**（40px 吸顶标签栏 + 右侧常驻真实数值状态条），彻底默认隐藏未使用的「多设备点检」与「归档与节点」底部悬浮胶囊（保留 `WENROU_SHOW_LEGACY_FLOATING_LINKS=1` 应急开关）；
  - 全站业务信息回归与中文化：总览 6 格 Stat Strip 与 10 秒去重人话「最近事件」、起号 `1–80` 动态 5 步纵向进度条与结构化中文规划、打怪大写键名 / `13/600`「攻击方式」/ 摘要行「移动中」状态胶囊、怪物说明解除 2 行截断并补中文地图名、地图页折叠隐藏 `实时地图` 空带并补回「路径诊断」标签、轨迹页「先验方案」与 8 模块全中文化、自动化 5 行 P0–P4 列表替代巨型盾牌图；
  - 日志抽屉默认过滤 HTTP 200 轮询噪音并将 JSON 事件转为中文摘要（保留「显示 HTTP 请求」「显示原始数据」双开关），补齐 `occurred_at` UTC→本地 `HH:MM:SS` 时间戳与无时间戳首次接收缓存，修复空行占位并改为顶部对齐；Graphite + Paper 双主题 **74/74 WCAG AA 对比度全绿（≥4.5:1）**。
- **`[普通版专属]` `18900` 多开控制面板全链路静默无窗启动（`scripts/restart_panel_silent.ps1`、`启动多控一工作台.bat`、`启动多控一工作台_静默.vbs`、`启动中控远控模式_方案B.bat`、`control_panel/server.py`、`dev_modules/update_downloader.py`、`installer/WenRouMaoXian.iss`、`installer/build_installer.py`、`installer/build_patch.py`）**：
  - 新增 `scripts/restart_panel_silent.ps1`（纯 ASCII、零硬编码路径，按 `runtime\pythonw.exe` → `py -3.12` → `PATH pythonw/python 3.12` → 注册表自动解析），统一走 `Win32_ProcessStartup(ShowWindow=0)` + `Win32_Process.Create` 脱离 Job Object 静默拉起，不再弹出 `WenRou 多开控制面板已启动: http://127.0.0.1:18900/` 黑框控制台；
  - 全部 `.bat` / `.vbs` / 热升级面板重启分支接入静默无窗启动并保留 `--console` 调试开关；`server.py` 启动提示在 `pythonw` 下安全写入 `%APPDATA%\温柔冒险\control_panel.log` 并防护 `(OSError, ValueError)`；打包脚本纳入 `scripts/` 目录。
- **`[通用底层]` 路径诊断 `AutomationTrace` Windows 锁冲突/序列化加固与前端假阳性消除（`dev_modules/cross_map_travel_hook.py`、`dev_modules/wenrou_gi_shell_js_p2.py`、`tests/test_path_diagnostics_hardening.py`、`tests/test_v242_path_diagnostics_resilience.py`、`tests/test_v242_shell_diag_sanitizer.py`）**：
  - 修复 `AutomationConfig` 等对象 JSON 序列化兜底，补齐双模块对象（`automation_trace` 与 `modules.automation_trace`）去重补丁，并在 Windows 轮转 `PermissionError` 撞锁时自动重试并切换 `.pid<PID>.jsonl` 旁路写入避免诊断线程停止；
  - 收紧前端 `sanitizeMapDiagnosticErrors()` 正则，彻底消除正常 `路径异常\path-diagnostics-*.jsonl` 路径被误判为「路径诊断写入失败」的假阳性告警，并增加 `_wrLastDiagErrKey` 去重。
- **`[通用底层]` 经济闭环、药水路由、法师续航与自动换装优化（合并 `v3.0.20` 后的全部 27 项提交）**：
  - 新增 `sell_before_restock_when_poor`、`allow_starter_micro_restock`（Lv.10–21 微量补给与 5 组 ETC 出售）、自动换装法师武器/多槽装备与保护 `1372043`、优先拾取卷轴/装备与 Etc 满格跳过、安全关闭升级弹窗；
  - 补货可靠解析金币并停止抢占进行中的药店行程，过滤隐藏任务/引导物品，防回城乒乓循环、自动绑定背包药水、校准瞬时零值 `runtime_state.potions` 与 `UIKeyConfig` 数量同步；
  - 满血带药法师 OOM 时保留近战兜底并将撤退阈值调优至 `40%`，`100010000` Lv.16+ 无药撤退线保持 `78%`，修复 `skill_catalog` 中 `2001002/2001003` 对调；
  - `PartyController→PartyData` 组队快照兜底、解包 `AutomationManager.engine`/`_engine`、`RigCoreArbiter` 读取 `experience_in_level`、无头 Sunshine 单帧截屏回退。
- **`[通用底层]` 重连冷却、跨图脱困、UI 过滤与安全门加固**：
  - 登录 `retry_limit` 指数退避并清理陈旧 `retry_cooldown_remaining_s`，限制 SDO 连续失败次数，新增游戏内 HUD `login_ui` 兜底；
  - 跨图卡在传送门上方 `>=80px` 优先下跳脱困，传送门同步防抖并免疫瞬时采样抖动；
  - `blocking_windows` 排除 `ToolTip_Direction_*` 子节点；同步 `device_center` `center.html` CSP 脚本哈希与测试响应头。

## v3.0.20 (2026-12-29)

### 跨图脱困提速、开机转职竞态根治、SDO 弹窗自愈与 Moonlight `SDL_app` 进程优选

- **`[通用底层]` 跨图卡墙脱困 Step 0 连续两段起跳优化与小范围原地抖动防重置（`dev_modules/cross_map_travel_hook.py`）**：
  - 修复 `_escape_travel_wall_obstacle()` Step 0 先垂直起跳再延迟按方向导致在 `100010000 -> 100000000` 连续台阶卡顿 `36~43s` 的问题，改为先持目标方向再执行两段落地连跳（`0.12s + 0.48s + 0.12s + 0.44s`）；
  - 新增 `small_radius_oscillation` 判定（`dy_anchor <= 28`, `move_dist < 40`, `net_progress < 25`），防止引擎小半径反复微调不停重置 `_travel_stagnant_anchor`，停滞触发耗时从 `~57s` 降至 `~6s`。
- **`[通用底层]` 断线重连 `sdologin.exe` 禁用按钮识别与 Moonlight 多进程 `SDL_app` 优选（`dev_modules/reconnect_click_fix_hook.py`、`dev_modules/kvm_rig_screenshot.py`、`control_panel/kvm_registry.py`）**：
  - `_refine_sdo_overlay_with_visibility()` 新增读取 `QuickLoginOkBtn` 的 `m_bEnabled` 状态（`quick_login_ok_enabled`），当按钮处于禁用态（请求阻塞或被前景弹窗遮挡）时跳过无效点击并直达模态框 `[确定]` 偏移（`+52px`）+ `Enter`；
  - `capture_rig_screenshot_data_url` 跨全部匹配 PID 优先选择已建立视频流的 `SDL_app` 句柄，且 `open_kvm_screen(..., mode="moonlight")` 复用已存活的同目标 `Moonlight.exe` 进程，避免重复拉起「尚未配对」空窗。
- **`[普通版专属]` 开机 `character_progress` `job_id==0` 竞态防误触转职与滞留 `UIInventory(Clone)` 自动关闭（`dev_modules/classic_leveling_runner.py`）**：
  - `_collect_snapshot()` 综合 `ch.level`、`character_progress.level` 与 `out["level"]` 计算有效等级，并在 `pi_ctrl` 异常隔离、`kmbox` 空窗口保护及 `6` tick 连续确认未完成前保留 `_job_id_unverified_boot=True`，根治 `Lv>=8` 开机首秒误飞 `101000003`；
  - 滞留面板自愈列表新增 `uiinventory`（精确匹配 `UIInventory(Clone)`，非 `_wm_party_inventory_active` 时超过 `25s` 自动关闭，优先点 `BtClose`、回退 `i` 键）。

## v3.0.19 (2026-12-29)

### 修复 `UIStatusBar(Clone)` 误触发滞留属性窗关闭与 Moonlight `SDL_app` 截图黑屏锁死

- **`[自动冲级与 UI 自愈]` 紧急修复 `UIStatusBar(Clone)` 子串误匹配导致定时反复切换「角色属性」窗的 BUG（`dev_modules/classic_leveling_runner.py`）**：
  - 修复 `"uistat"` 子串命中常驻底部血条栏 `UIStatusBar(Clone)` 导致每 25 秒误按 `s` 键反复开关角色属性窗的问题；新增 `_matches_stray_panel_name()` 精确窗口名匹配（彻底隔离 `UIStatusBar` / `UIStatusBar_Test`）；
  - 关闭真实滞留的 `UIStat(Clone)` / `UISkill(Clone)` 面板时，优先读取 DMA `BtClose` / `ButtonClose` 节点精准点击关闭（免疫自定义键位与展开详情页干扰），未命中节点时再回退按键。
- **`[多机截屏与录像]` 修复 Moonlight 启动期缓存 `1280×600` Qt 窗导致永久黑屏锁死（`dev_modules/kvm_rig_screenshot.py`）**：
  - 新增 `_is_sdl_app_hwnd()` 类名校验，禁止 `_MOONLIGHT_HWND_CACHE` 缓存非 `SDL_app` 启动窗，确保 `SDL_app` 视频流就绪后首帧即自动切换为 `1366×768` 彩色画面。
- **`[经典 1→30 组队与法师续航]` `UIPartyHP` 队员快速判定与 Lv.12+ 无蓝药续航调优（`dev_modules/npc_shop_actions.py`、`dev_modules/starter_leveling_1to21.py`）**：
  - 队员侧检测到 `UIPartyHP(Clone)` 已活跃时直接返回 `already_in_party=True`，消除入队后无效扫描刷屏；
  - Lv.10–21 无红药法师安全撤退血线下限调优至 `70%`、Lv.12+（`max_mp >= 350`）无蓝药回蓝恢复线调优至 `50%`，实测零阵亡且显著降低短程往返频次。

## v3.0.18 (2026-12-29)

### 彻底根治「另一台电脑点击更新后检测下载正常，但安装失败/无反应」的多重环境根因

- **`[通用底层]` 修复 Inno Setup `InitializeSetup()` 自脱离 Job Object 的 4 重致命缺陷（`installer/WenRouMaoXian_Patch.iss`、`installer/WenRouMaoXian.iss`）**：
  - 修复 `TWinStartupInfo` / `TWinProcessInformation` 未清零导致非静默向导被栈垃圾隐藏（点击没反应）的隐患，显式设定 `SW_SHOWNORMAL` / `SW_HIDE`；
  - 修复 `QuoteArgIfNeeded` 在路径末尾反斜杠 `\` 时造成 `\"` 转义吞参数，导致 `/WENROU_DETACHED=1` 与 `/DIR` 失效的问题；
  - 仅在真正带 `/WENROU_PANEL_PID=` 或检测到存在控台互斥锁处于 Job 中时才脱离重启，正常双击直接放行且在 `WinCreateProcessW` 失败时不自杀中止，静默脱离透传真实退出码；
  - 保留默认 `PrivilegesRequired=lowest`，增加 `PrivilegesRequiredOverridesAllowed=commandline dialog` 与 `SetupLogging=yes`（任意安装自动留存 `%TEMP%` 诊断日志）；放宽 `Patch.iss` `IsValidWenRouInstallDir` 兼容便携/系统 Python 目录；`StopTargetDirProcesses` 扩展支持 `wscript.exe`、`WenRouMaoXian*.exe`、`HLM-Offline*.exe`，增加不依赖 WMI 的 `.NET` + `taskkill` 兜底，并修正 PowerShell `((_isTargetName $p.Name) -and [int]$p.ProcessId -ne $PID -and ...)` 表达式括号防误杀非目标目录 `python.exe`。
- **`[通用底层]` 修复嵌套 Job 秒杀、UAC 提权失败与热升级重启后 CSRF 403 假超时（`app.py`、`control_panel/server.py`、`dev_modules/update_downloader.py`、`dev_modules/update_checker.py`、`control_panel/panel.html`、`dev_modules/wenrou_gi_shell_js_p2.py`）**：
  - `app.py` 与 `control_panel/server.py` 新增 `_release_kill_on_close_job()`，在升级退出 `os._exit(0)` 前主动清除 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`，彻底解决外层终端/启动器禁止 Breakaway 时连带秒杀升级子进程的难题；
  - `server.py` 对 `GET /api/app-update/check` 与 `/download-status` 放行 `allow_stale_cookie=True` 并自动刷新 `wm_session_token` Cookie，根治热升级重启后原浏览器页面轮询被拒 `403` 假报 55 秒超时的缺陷；
  - `update_downloader.py` 定位系统绝对路径 `powershell.exe`，安装失败/非 0 退出码写入 `seamless_upgrade_status.json` 并在前端明确提示（轮询超时放宽至 `120s`）；`launch_ready_installer` 补传 `/DIR`、`/WENROU_DETACHED=1`、`/WENROU_PANEL_PID`、`/LOG` 并在目标不可写或 `WinError 740` 时自动通过 `ShellExecuteW("runas")` 提权启动；
  - 修复 `wenrou_gi_shell_js_p2.py` 三个更新按钮缺失 `try/catch/finally` 导致异常吞掉与按钮永久灰掉、standalone 重启未传 `--port` 及 GitHub API 回落 `patch` SHA-256 缺失问题。

## v3.0.17 (2026-12-29)

### 零人工全自动 1→30 冲级与无人值守自愈加固（冷启动拉起 / 中巴选项识别 / 2–6 人组队）

- **`[崩端与无人值守自愈]` 支持冷启动未见游戏自动拉起启动器（`dev_modules/crash_recovery_hook.py`、`dev_modules/classic_leveling_runner.py`）**：
  - 修复此前 `_seen_game_alive == False` 死门禁导致“VM 冷开机/先开温柔冒险再进桌面”时永远停在 `game_missing` 而不自动拉起游戏的问题；新增 `crash_cold_start_auto_launch`（默认开启），DMA 在线超过宽限期未见游戏即自动触发 `auto_launch_launcher_recovery`（仍受重试上限与冷却保护）；
  - `classic_leveling_runner.py` 开启自动冲级（`auto_run=True`）时自动布防 `crash_recovery_enabled` / `crash_cold_start_auto_launch` / `host_auto_launch_launcher_on_missing`。
- **`[NPC 对话与金银岛中巴]` 修复 `/LayerList/UIButton` 选项列表被误滤与单选确认键缺失（`dev_modules/ui_layout_dma_reader.py`、`dev_modules/npc_shop_actions.py`）**：
  - 修复 `_NPC_DLG_BTN_PARENT_TOKENS` 中的 `"uibutton"` 将 `UIUtilDialogEx(Clone)/.../LayerList/UIButton(...)/UIText` 全部选项文本过滤掉、导致金银岛中巴误点默认首项「明珠港」的 BUG；补齐 `/layerlist/` 非系统按钮例外；
  - 选项高亮后单点未翻页时补全 `next_btn`（`下一步`）确认，NPC 通用按钮词库补全 `下项`；实机验收 8 级新手从射手村坐中巴直达魔法密林完成汉斯一转魔法师。
- **`[自动冲级与 2–6 人经典组队]` 多人组队自适应退避、启动竞态与一转赶路防折返（`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/npc_shop_actions.py`）**：
  - 队长 `party_partner_name` 支持逗号/分号分隔 2–6 人名单（长度放宽至 160 字符），队员未全员到齐时按 `25s→50s→100s→180s` 自适应退避；跳过彩虹岛/Lv.8 以下无效组队弹窗扫描；
  - 修复启动期 `_wm_party_inventory_ctrl` 未挂载前短暂误判已转职角色去跑魔法图书馆的竞态；
  - 滞留超过 25s 的新手教程 `UISkill(Clone)` 窗口自动关闭；一转赶路低血退避线钳位至 `min(rest_hp_pct, 42%)`，消除明珠港 ↔ 明珠港郊外反复折返循环。

## v3.0.16 (2026-12-29)

### 3.0.1 幻象（Illusion）测谎全自动检测点击闭环上线 + 多机「测谎统计」大盘移植

- **`[通用底层]` 接入 `UIAntiMacroIllusion` 全自动检测、精确按钮坐标投影与点击通过闭环（`dev_modules/anti_macro_illusion.py`、`dev_modules/anti_macro_illusion_hook.py`、`app.py`）**：
  - 通过 3.0.1 `GameAssembly.dll` 渲染链分析实证：`UIAntiMacroIllusion` 经 `b64a6357` (`0x35C2CB0` → `0x72F1B0`) 将 `data0`（`+0xE0`）中 `decode_f0cb_byte(key, [0x20])` 解码出的 `0..9` 直接光栅化为屏幕运动数字，并将同一个 `data0` 的 `[0x38]` `int[]` 解码填充至底部 5 个选项按钮文本（`Text[] @ 0xC0`）；
  - 实现 `TransformHierarchy`（`TRS[48B]` 严格 `+0/+16/+32` 合成）从 root 到 leaf 的世界坐标与 ScreenSpace-Overlay / Camera 像素投影，结合 `UnityScreenReader` 缩放偏移算出目标数字按钮的精确屏幕点击中心；
  - 新增双点非侵入 Hook `install_anti_macro_illusion_hook`：倒计时/切轮期间（`float_f4 > 0` / `flag_115 != 0` / `m_Interactable == False`）安全暂停等待，就绪解锁后随机延迟 `0.45–0.85s` 平滑移动并点击匹配选项（含超时重试与多轮幂等防连点），结束后自动恢复挂机；同步兼容 `UIAntiMacroGuideIllusion` 引导说明窗；
  - 补充完整投影、状态机与闭环模拟测试（`tests/test_anti_macro_illusion.py` 8/8 通过，`app.py --selfcheck` 40 hooks 全通过）。
- **`[通用底层]` 新增跨实例多机「测谎统计」大盘与后端聚合接口（`control_panel/anti_macro_analytics.py`、`control_panel/server.py`、`control_panel/panel.html`、`dev_modules/wenrou_gi_shell_js_p2.py`）**：
  - 移植并适配三源融合统计引擎（`anti_macro_ai_records.jsonl` + 全实例 `anti-macro.jsonl` 过滤 `anti_macro_move` 洪水及 `.1` 轮转 + `anti-macro-forensics.jsonl`），支持 `mode 0–5` 与 `illusion` 分类、角色名映射及 `GM_ROOM` 唯一失败胜率口径；
  - 新增 `GET /api/watchdog/anti-macro-analytics` 接口，在多控台顶部工具栏新增「🛡 测谎统计」宽屏大盘弹窗（KPI 卡片、日/时/星期堆叠图、Mode/地图/错误分布、机台汇总、可展开明细与抓拍预览、CSV 导出），并在单机测谎子页面嵌入快捷入口。

## v3.0.15 (2026-12-29)

### 数学关系全量核查：修复 488B 倒计时 `[-149..-71]` 偏移劫持边界漏洞

- **`[通用底层]` 修复 488B 倒计时区间偏移扫描边界与取证阈值（`dev_modules/anti_macro_offset_scanner.py`、`dev_modules/anti_macro_release_guard.py`）**：
  - 数学全量核查发现：3.0.0（488B）倒计时初值为 `raw=0 -> -150`，在 `raw ∈ [1, 79]`（`decoded ∈ [-149, -71]`）期间，原 `-70 <= decoded <= path_count` 判据会跳过真实 `+0x14` 槽位并命中 `+0x10`（`raw=0`），造成 `encoded_index_offset` 误锁为 `0x10`；
  - 将 `anti_macro_offset_scanner.py` 候选范围与 `anti_macro_release_guard.py` `_shifted_challenge` 异常取证阈值统一放宽至 `-155`，并新增 `test_488_countdown_minus149_keeps_slot_14_over_zero_slot_10` 回归验证，同时完成 488B/496B 仿射矩阵 `M` / `b` / `mode 0–5` / `index_state` 机器码反汇编与数值对账。

## v3.0.14 (2026-12-29)

### 3.0.1 测谎 496B 布局深度核查与防误报/诊断字段加固

- **`[通用底层]` 完成 3.0.1 `UIAntiMacroNonFinite` 496B 布局适配全链路核查与加固（`dev_modules/anti_macro_release_guard.py`、`dev_modules/anti_macro_offset_scanner.py`）**：
  - 同步收口 `013a451` 的 496B 三偏移分离（`index_state=0x1B0`、`decoy_array=0x1B8`、`decoded_list=0x1C0`、`flag2=0x1E1`）、`mode 5` 干扰路径复用 `mode 0` 仿射逆映射以及扫描器邻接对象守卫（`_is_list_or_array_obj`）；
  - 将 `_shifted_challenge` 中 `current_index` 异常取证阈值从 `< -5` 放宽至 `< -70`（与 `anti_macro_offset_scanner.py` 一致），消除 3.0.1 倒计时初值 `-65` 期间每 15 秒误触发只读取证快照；
  - 补全 `_attach_496_illusion_array` 异常早退分支的 `mode5_decoy_array_present = False` 诊断字段同步。

## v3.0.13 (2026-12-29)

### 帮我再优化一下打怪逻辑。同时，在掉落与拾取中增加一个拾取的开关选项来控制是否拾取物品。

- **`[普通版专属]` 工单 `T-808e6286` 自动修复并经 7 大门禁核验通过**：
  - **根因**：1. 掉落与拾取面板此前仅有指定掉落筛选开关与框选范围限制，缺少直接控制是否拾取物品的总开关，且当 auto_pickup 关闭时部分指定拾取/扫图入口未统一拦截；2. 同时开启打怪与拾取时，motion_stability_hook._r3_run_selected_pickup 误用 128–160px 搜索半径（pickup_radius）触发原地停步拾取并直接返回 True，导致角色在距掉落物 50–160px 处既停走不靠近捡取、又拦截攻击逻辑；3. box_fast_attack 在远距离掉落激活时无条件让位打断近身攻击，且缺少目标粘性与面向转向帧序超时兜底。
  - **修复**：1. 在掉落与拾取面板新增「开启物品拾取」总开关（auto_pickup）并同步前后端状态，同时在 pickup_region_hook / motion_stability_hook 全拾取入口强制生效；2. 修复打怪与拾取并行时的距离误判死锁（收紧原地拾取判距至 48×36px，未贴近且未触发拾取时放行继续走近）；3. 优化 box_fast_attack 打怪逻辑：增加目标粘性（24px 滞回防左右摇摆）、群怪转向密度优先、远距离掉落（>72px）不打断攻击范围内近身出手，以及面向转向 sample_seq 0.35s 超时防卡死，并补充完整回归测试。
  - **涉及文件**：`dev_modules/box_fast_attack.py`, `dev_modules/motion_stability_hook.py`, `dev_modules/pickup_map_monster_ui.py`, `dev_modules/pickup_region_hook.py`, `dev_modules/theme_branding_hook.py`, `tests/test_pickup_master_toggle_and_combat_opt.py`

## v3.0.12 (2026-12-28)

### 彻底修复「点击左下角无痛一键热升级后仍停留在原版本」的 5 处连锁根因

- **`[通用底层]` 修复 `DETACHED_PROCESS` 导致 PowerShell 静默空跑退出（`dev_modules/update_downloader.py`）**：
  - 根因：旧版 `launch_seamless_upgrade` 同时传入 `DETACHED_PROCESS | CREATE_NO_WINDOW` 启动 `powershell.exe -File`，在 Windows 上 `DETACHED_PROCESS` 会移除控制台宿主导致 `powershell.exe` 瞬间以退出码 `0` 空跑退出，升级脚本一行未执行，9.5 秒后页面原地刷新回旧版本。
  - 修复：控制台助手进程改为 `CREATE_NEW_PROCESS_GROUP | CREATE_NO_WINDOW | CREATE_BREAKAWAY_FROM_JOB`（彻底移除 `DETACHED_PROCESS`），端到端沙箱实测 100% 稳定执行并完成覆盖。
- **`[通用底层]` 修复 Windows Job Object 连带秒杀升级进程（`dev_modules/update_downloader.py`、`installer/WenRouMaoXian_Patch.iss`、`installer/WenRouMaoXian.iss`）**：
  - 根因：主控台 `control_panel/server.py` 启动时绑定了 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE | JOB_OBJECT_LIMIT_BREAKAWAY_OK` 作业对象，旧版拉起升级脚本与安装向导时均未传 `CREATE_BREAKAWAY_FROM_JOB`（`0x01000000`），导致安装程序刚停止旧控台就被系统连带终止。
  - 修复：`update_downloader.py` 统一通过 `_spawn_detached_breakaway` 脱离父作业对象；同时在 `Patch.exe` / `Setup.exe` 的 `InitializeSetup()` 内实现自检测自脱离重启（`WinIsProcessInJob` + `WinCreateProcessW(CREATE_BREAKAWAY_FROM_JOB)`），确保旧版 `3.0.8–3.0.11` 点击「手动打开安装向导」升至 `3.0.12` 时也不会被作业对象连带中止（升至 `3.0.12` 后即可全程使用「⚡ 无痛一键热升级」）。
- **`[通用底层]` 修复静默安装 `PrepareToInstall` 互斥锁竞态与跨目录误拦（`installer/WenRouMaoXian_Patch.iss`、`installer/WenRouMaoXian.iss`、`control_panel/server.py`、`dev_modules/update_checker.py`）**：
  - `StopTargetDirProcesses` 新增显式 `/WENROU_PANEL_PID=` 精准停服与最多 5 秒进程彻底退出等待；`PrepareToInstall` 在静默模式下轮询等待互斥锁释放，并在目标目录已零残留进程时放行外部目录全局互斥锁假阳性；
  - `/api/app-update/seamless-upgrade` 在回复 HTTP 200 后主动优雅退出主控台并显式关闭 `ControlPanelMutex` 句柄，彻底消除文件占用与端口/互斥锁竞态。
- **`[通用底层]` 修复含空格安装路径 `/DIR=` 传参截断、补齐静默升级日志与智能重连（`dev_modules/update_downloader.py`、`control_panel/panel.html`、`dev_modules/wenrou_gi_shell_js_p2.py`）**：
  - 升级助手改用严格加引号参数串（`/DIR="..." /LOG="..."`），将全过程日志写入 `%APPDATA%\温柔冒险\updates\seamless_upgrade_last.log`，按原端口 `--no-open` 重启不弹重复窗口；
  - 前端改为轮询校验版本号切换后再刷新，超时或未升级时给出明确提示与日志路径。
- **`[通用底层]` 修复多控台标题与左上角版本徽章硬编码 `3.0.8` 问题（`control_panel/server.py`、`control_panel/panel.html`）**：
  - 服务端下发 `panel.html` 时按真实 `VERSION.txt` 动态注入 `<title>` 与 `.neon-badge`，授权弹窗标题同步使用实时版本号。

## v3.0.11 (2026-12-28)

### 适配 2026-12-28 新客户端（0.0.0.57）全量偏移与 UIText 读取、修复 V3 更新误点与 1→21 自动升级全链路稳定性

- **`[通用底层]` 2026-12-28 客户端 `0.0.0.57`（`build_id = 3c32d559...`）偏移全量适配 + 增量补丁自动同步（`modules/offset_profiles.json`、`modules/offset_bundle.json`、`dev_modules/ext_offsets_bundle.json`、`dev_modules/memsight_bridge.py`、`dev_modules/offset_profiles_seed.json`、`dev_modules/offset_bundle_seed.json`）**：
  - 完成新客户端世界/UI/角色核心槽位与 `UIStatusBar(+544)`、`MyUser(+560)` 适配及 RIP-相对特征码实机只读验证（17/17 通过），合入 PE 四项元数据唯一匹配晋升兼容启动期 `.text` 改写哈希；
  - 新增 `dev_modules/offset_*_seed.json` 轻量 JSON 种子与启动期 `sync_dev_offset_seeds()` 增量合并机制，使轻量增量包（`Patch.exe`）与全量包（`Setup.exe`）均可无感同步新版本偏移且不覆盖本地自扫档案。
- **`[通用底层]` 修复 `0.0.0.57` IL2CPP 非 8 字节对齐 C 字符串导致 `UnityEngine.UI.Text` 读空（`dev_modules/ui_layout_dma_reader.py`）**：
  - 将 `_is_unity_ui_text_managed_obj` 中 `Il2CppClass.name`/`namespace` 指针校验改为无对齐限制的用户态地址校验 `_valid_user_addr_shared`，全面恢复 `UISkill` 自动加点、技能自动绑快捷栏与 `UIPartySearch` 组队页签文字读取。
- **`[通用底层]` 修复 V3 启动器补丁下载期间被误点「取消更新」（`dev_modules/crash_recovery_hook.py`）**：
  - 首击通过 DMA 精准命中启动器窗口后跳过 12–15 秒盲补点，防止下载更新包时反复点中「取消更新」按钮导致循环重启。
- **`[普通版专属]` 1→21 自动升级与 53 线组队零人工稳定性迭代（`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/cross_map_travel_hook.py`、`dev_modules/npc_shop_actions.py`）**：
  - 自动买药金币门槛统一锁死 **`>= 200,000`（20 万金币）**，彻底消除低金币反复跑商店问题；
  - 新启动游戏后自动探测 `UIKeyConfig` 刷新全部 91 键位，并保留纯智法师远程技能键（`home`）防降级近战；
  - 默认 Lv.10–16 练级图调整为 1 跳直达的射手村东部小山（`100010000`），自动排除顶部 `y < -420` 飘飘猪高危窄台（保留 92%+ 刷怪区），且无药水时自动启用 `>= 65%` 安全血线撤退余量；
  - 增强 53 线组队搜索/邀请弹窗（`UIFadeYesNo`）识别、45s 跨图停滞自愈看门狗与药店关闭/清理鼠标残留图标逻辑。

## v3.0.10 (2026-12-28)

### 我在射手村训练场1框选区域打怪，一段时间后会自动走到隔壁地图射手村，帮我排查下这个问题

- **`[普通版专属]` 工单 `T-1f6bad6d` 自动修复并经 7 大门禁核验通过**：
  - **根因**：dev_modules/multi_potion_router_hook.py 中的 _maybe_beginner_fast_retreat() 未校验 1-21 自动升级或 SOLO_LIFECYCLE 是否激活，导致 Lv<21 角色在射手村训练场1(104040000) 框选打怪时，一旦绑定红药余量为 0 且 HP<50%，即被强制触发跨图导航前往射手村(100000000)并绕过框选区限制。
  - **修复**：在 multi_potion_router_hook.py 中新增 _is_beginner_fast_retreat_authorized() 门控，仅在 1-21 自动升级或 SOLO_LIFECYCLE 激活时允许触发低血自动回城，非激活状态下拦截回城并清理遗留的 low_hp_no_potion 信号，同时在 tests/test_classic_kpq_free_and_starter_1to21.py 补充对应回归用例。
  - **涉及文件**：`dev_modules/multi_potion_router_hook.py`, `tests/test_classic_kpq_free_and_starter_1to21.py`

## v3.0.9 (2026-12-28)

### 我刚刚在测谎小游戏结束后，没有自动点击确认

- **`[普通版专属]` 工单 `T-7bc19d74` 自动修复并经 7 大门禁核验通过**：
  - **根因**：dev_modules/anti_macro_release_guard.py 在测谎结果确认阶段存在四处缺陷：(1) blocked 退避重试状态下 _resilient_poll_once 在 not act_active 时会反复调用 _reset_notice_retry_state 清零 _wm_am_notice_blocked_since，导致重试点击确认永不触发；(2) _resilient_poll_once 异常块引用未定义变量 shifted/saved_first 触发 NameError；(3) ACTIVE_STATES 与 _is_notice_confirm_active 遗漏 confirming/escaping 导致释放守卫可能提前放行取消确认点击；(4) _NOTICE_INCOMPLETE_TOKENS 遗漏「未识别确认按钮」。
  - **修复**：修复 dev_modules/anti_macro_release_guard.py 中 blocked 确认退避状态被重置、_resilient_poll_once NameError、ACTIVE_STATES/确认态遗漏 confirming/escaping 及 _NOTICE_INCOMPLETE_TOKENS 遗漏「未识别确认按钮」的问题，并在 tests/test_v231_anti_macro_release_guard.py 补充回归测试。
  - **涉及文件**：`dev_modules/anti_macro_release_guard.py`, `tests/test_v231_anti_macro_release_guard.py`

## v3.0.8 (2026-12-28)

### 自动版本检测、新特性/修复内容弹窗提示、多路国内加速下载与智能增量/全量双轨升级上线

- **`[通用底层]` 新增自动检测更新版本与结构化更新日志弹窗（`dev_modules/update_checker.py`、`control_panel/panel.html`、`control_panel/server.py`、`dev_modules/wenrou_subpage_panels.py`、`dev_modules/wenrou_gi_shell_js_p2.py`、`dev_modules/ai_trajectory_hook.py`）**：
  - 启动后静默检测最新发行版（支持 30 分钟本地缓存与「暂不提醒此版本」持久化，并在顶栏新增「检查更新」按钮与醒目新版本徽章）；
  - 优先通过 **jsDelivr 国内 CDN (`latest.json`)** 秒级检测，失败自动回退 Fastly jsDelivr、GH Proxy Raw 与官方 GitHub Releases API；
  - 更新弹窗清晰分类展示 **「✨ 新版本特性」** 与 **「🔧 问题修复」**，并支持展开查看完整 Release 说明与 SHA-256 校验值。
- **`[通用底层]` 内置多路国内镜像自动加速下载 + 强制 SHA-256 防篡改校验 + 一键启动原地升级（`dev_modules/update_downloader.py`）**：
  - 支持在更新弹窗内一键流式下载（实时进度条、已下/总大小、当前速度与活跃线路显示），自动按优先级尝试：自定义高速 `mirror_urls`（预留随时挂载阿里云 OSS / 腾讯云 COS / Cloudflare R2）→ 国内 GitHub Release 加速节点（`gh-proxy.com` / `ghfast.top` / `ghproxy.net`）→ GitHub 官方直连；
  - 遇到镜像返回非 EXE 错误页、超时停滞或 SHA-256 不匹配时自动丢弃并无缝切换下一条通道，校验通过后一键启动原地升级向导（启动前再次校验 SHA-256，绝不运行未校验文件）。
- **`[普通版专属]` 智能双轨更新策略 + 无痛一键热升级（不关游戏 · 自动续挂）**：
  - 每次发版同步产出全量原地升级包（`WenRouMaoXian-3.0.8-Setup.exe`）与轻量增量补丁包（`WenRouMaoXian-3.0.8-Patch.exe`，约 `3.8 MB`，仅更新源码与前端资源，不触碰 `runtime/`、`modules/` 与 `%APPDATA%\温柔冒险`）；
  - 客户端自动识别当前版本与内置运行时：同大版本小更自动推荐轻量增量补丁包，跨大版本或缺失内置运行时自动推荐全量包，并支持手动切换；
  - 新增 **⚡ 无痛一键热升级**（`/api/app-update/seamless-upgrade`）：升级前自动记录在线机台与自动打怪开关快照并安全释放按键，**绝不关闭游戏客户端、角色不掉线**；后台约 3–8 秒静默覆盖更新（`/VERYSILENT`），完毕后自动以新版重启多控台/单开并恢复原先所有在线机台及自动打怪状态。

---

## v3.0.7 (2026-12-28)

### 药店死循环与满血满蓝盲喝彻底根治、框选打怪与总开关防冲突、Wave 326 密码重登与 1→80 实机闭环加固

- **`[普通版专属]` 彻底解决「进练级图强跑药店死循环」与「满血满蓝被一次性喝空红蓝药」（`dev_modules/cross_map_travel_hook.py`、`dev_modules/cross_map_ui.py`、`dev_modules/npc_shop_actions.py`、`dev_modules/multi_potion_catalog.py`、`dev_modules/multi_potion_router_hook.py`、`dev_modules/reconnect_survival_hook.py`、`dev_modules/starter_leveling_1to21.py`、`dev_modules/classic_leveling_runner.py`）**：
  - `auto_potion_restock_enabled` 默认改为**关闭**并在背包/商店面板新增可见开关（`启用低药自动回城买药（默认关闭）`），旧配置未显式勾选过的自动安全归零；
  - 买药前要求金币 `>= 10,000` 且足够买过低药阈值，金币不足买入 `0` 瓶时诚实返回 `ok=False, reason="insufficient_mesos"` 并触发 **30 分钟退避**（起号执行器 15 分钟退避），关闭 1–21 起号开关时同步中止进行中的药店行程，彻底根除「射手训练场1 ↔ 药店」死循环；
  - 断线护航在城镇/室内商店（如 `100000102`）无条件静默、血蓝不可读期间**永久禁止盲喝蓝药**，且设备在线且上一帧满血/健康血量（`>= 75%`）过门切图时给予 **4 秒宽限**，不再过门盲喝满血红药；
  - 自动绑药水池改为 `pageup` / `pagedown` 第一优先，并将全部战斗/移动/Buff/宠物/拾取/技能键加入保护列表，严禁覆盖攻击键导致打怪瞬间喝空整组药水。
- **`[通用底层]` 彻底修复「框选打怪按钮打不开 / 总开关也打不开」的 5 处前后端冲突（`dev_modules/cross_map_travel_hook.py`、`dev_modules/wenrou_gi_map_theme.py`、`dev_modules/theme_branding_hook.py`）**：
  - `_cm_combat_region_bounds` 改为仅在引擎执行线程跨图寻路时屏蔽框选，不再干扰配置/安全门校验，彻底消除跨图活跃期间点「框选打怪」或「应用并选择框选打怪」误报 `combat region polygon is not configured`；
  - 自动兼容旧矩形框选 4 顶点补齐；「应用并选择框选打怪」自动启用 `attack_enabled=True`；开启框选失败回滚时恢复原 `attack_enabled` 避免后续 `no local action`；
  - 手动关总开关或开框选打怪时同步中止冲突的跨图任务；开启总开关/框选打怪遇瞬时 `DMA sample stale`、`map session unavailable` 或 `automation executor is still stopping` 自动刷新快照/等待旧线程退出并重试（最多 3 次）；
  - 前端 `showToast` 去重窗口由 `60s` 缩至 `1.2s`（不再吞掉重复点击报错），POST 请求超时由 `0`（永不超时导致按钮永久 `disabled`）改为 `15s`；诚实横幅补齐 `/api/automation/region-toggle` 监听、移至标题栏下方整行不挤压总开关，并将常见英文安全门原因转为直白中文提示。
- **`[通用底层]` 同步 Wave 326 本机 AppData 自动密码重登能力（`dev_modules/account_password_login.py`、`dev_modules/host_lifecycle_helper.py`、`dev_modules/reconnect_click_fix_hook.py`、`control_panel/server.py`）**：
  - 支持从本机 `%APPDATA%\温柔冒险\account_login_credentials.json`（严禁入库）按机台绑定自动切「密码登录」并用纯硬件 USB HID 输入账号与密码（含大小写 `lshift`）；最多尝试 2 次，遇滑块验证码/二次短信校验立即停止并标记 `needs_manual_verification=True`，全程脱敏；新增 `GET /api/account-credentials` 与 `POST /api/account-credentials/bind`。
- **`[通用底层]` 重连选人点击稳定性、看门狗空血蓝识别与 1→80 实机闭环修复（`dev_modules/reconnect_click_fix_hook.py`、`control_panel/power_cycle_scheduler.py`、`dev_modules/classic_leveling_runner.py`、`dev_modules/starter_leveling_1to21.py`）**：
  - 修复选人按钮重试 3 参 `_login_canvas_size` 调用、动画防抖与 L4 重启后拉起启动器重试；
  - 看门狗将重连接管期间空血蓝判为不可读，避免陈旧地图号遮蔽死连接选人页卡死；
  - 修复 1→80 执行器与跨图卖店阶段礼让、林中之城 (`105040300`) 安全回城、法师魔法盾 `buff_key` / 坠落主义 `fixed_point_points` 真实字段映射及离开地图自动清除定点，并同步 Lv.21–80 法师回蓝策略。
- **`[普通版专属]` 发行说明**：
  - 同步全量原地升级安装包 `温柔冒险-3.0.7-Setup.exe` 与 SHA-256 校验清单（**完全免费使用，仅限学习交流，严禁传播、商用或倒卖**）。

---

## v3.0.6 (2026-12-27)

- **起号控制台一键自启（修复拨开开关角色不动）**：前端 `wrStEnabled` 绑定 `change` 事件并随配置下发 `auto_run=True`，后端 `POST /api/starter-leveling/config` 启用时自动拉起后台执行器（关闭同步停机），目标等级放宽至 `2–80` 级。
- **自动识别键位 + 没蓝自动切普攻 + 自动绑技能/药水到快捷栏**：接入只读 DMA `skill_keybind_reader` 自动读取普攻/跳跃/拾取与技能键位；新增蜗牛投掷术（`1000`）与法师技能空蓝带迟滞切回普通攻击；新增 `action_auto_bind_skill_to_quickslot` 与 `action_auto_bind_multi_potions`（自动按 `K`/`I` 拖放魔法弹/魔法双击/魔法盾/瞬移及背包红蓝药到右下角快捷栏并实读 `UIKeyConfig` 验真）。
- **彩虹岛→金银岛→一转全流程实机闭环修复**：
  - 修复 `npc_shop_actions` 复用原生 `cross_map` 同图多平台寻路（南港爬船 33s）、支持悬浮高台 NPC（魔法密林图书馆汉斯 `1032001`）屏幕直击双击、过滤通用词 `"是"` 避免误点金银岛中巴正文导致坐车卡死；
  - 修复 `_extract_snapshot_fields` 中 `character_progress` 遮蔽 `character.job_id/mesos`、`rig_core_arbiter.get_arbiter(app)` 身份解析、冷启动 `job_id` 实读防回退及低金币防无限补药死循环；
  - 修复 `_update_automation_cfg` 仅写 store 未写实时引擎 `app.automation` 以及缺失 `rest_key` 被配置校验静默拒绝的 P0 缺陷；
  - 修复跨图掉线重连后 `auto=False` 寻路死锁、`in_game_hud_ready` L2a 快速重启 worker 自愈、以及固定频道 `character_start` 连续无响应自动切回 `random` 频道。
- **100% 金银岛可达 Lv.21–80 路线**：替换跨大陆不可达地图为坠落主义 (`103010001`) → 蚂蚁广场 → 地铁 1/2 区 → 火独眼/冰龙洞，新增二转/三转冰雷自动加点方案，并通过 `world_map_router` 连通性单测校验。

## v3.0.5 (2026-12-27)

### 普通版 1→80 级后台自动升级执行器上线与 12 项实机高优先级缺陷修复

- **`[普通版专属]` 新增独立 1→80 级后台自动升级执行器与状态持久化（`dev_modules/classic_leveling_runner.py`、`dev_modules/starter_leveling_1to21.py`、`control_panel/server.py`）**：
  - 新增零 KPQ 依赖的 `ClassicLevelingRunner` 后台自动升级执行器，串联彩虹岛新手任务与打怪（Lv.1–8/10）、南港出岛、一转导师导航、金银岛练级及 Lv.21–80 经典渐进路线（含 Lv.21 坠落主义 `103010001` 三点站位自动配置）；
  - 状态持久化至 `<data_dir>/starter_leveling_state.json`，并在 `AppState.__init__` 自动恢复，配合多控台 6h/1h 周期开关机实现重启无缝续跑；修复 `starter_leveling_1to21.py` 原 `_resolve_app()` 误读 `server.app`（恒为 `None`）导致配置在 HTTP 请求后丢失的 P0 缺陷；
  - 多控台暴露 `/api/instances/<id>/starter-leveling/{status,config,start,stop,reset,plan}` 代理接口；修复低血百分比提取逻辑以兼容实机 `health_current` / `health_maximum` 字段并加入安全城镇回血迟滞（45%→85%）；
  - 自动校准国服怀旧服标准键位（`jump=lalt`、`attack=lctrl`、`pickup=z`）、全拾取（`selected_loot_enabled=False` 避免裸开荒漏捡金币药水）、新手近战/法师远程攻击范围（经 `automation_store.configure()` 生效），以及经 `auto_ap_sp_hook.save_plan()` + `run_allocation_cycle(force=True)` 自动同步加点。
- **`[通用底层]` NPC 交互、防测谎守卫与弹窗清理链路修复（`dev_modules/npc_shop_actions.py`、`dev_modules/cross_map_travel_hook.py`）**：
  - 修复 `npc_shop_actions.py` 全部 8 处 `if is_anti_macro_guard_active(app):` 对 `(False, "")` 二元组恒为真导致 NPC 对话与商店买药永远误拒 `anti_macro_guard` 的 P0 缺陷；
  - 接入真实点击链路（`dma_closed_loop_click` → `mouse_home_click` → `_automatic_reconnect_mouse_click`），补充 `action_dismiss_dialog()` 与 `cached_snapshot` 兜底；
  - 修复 `cross_map_travel_hook.py` `_dismiss_blocking_ui_windows()` 弹窗父子死锁，优先关闭顶层模态确认窗（`UIUtilDialog` / `UIUtilDialogEx` / `UINoticeDialog`）再关闭父窗口（如 `UIMessenger`）。
- **`[通用底层]` 1 级出生图 (`map_id == 0`) 与 MemSight 彩虹岛/冷启动偏移兼容（`control_panel/power_cycle_scheduler.py`、`dev_modules/host_lifecycle_helper.py`、`memsight_core/unity_discover.py`、`memsight_core/unity_verify.py`、`dev_modules/memsight_bridge.py`）**：
  - 看门狗与托管登录等待新增 `_is_runtime_state_in_game_map0()` 与 0 号图在线确认，避免 1 级出生图角色被误判离线触发 L3 强杀重拉；
  - 放宽 MemSight 发现/校验器地图号范围至 `0 <= map_id` 完整覆盖彩虹岛全区（`0..2,000,000`），并补充冷启动 `.text` 未完全换页时按唯一 PE 元数据自动提升已验证偏移配置，防止假 `version_mismatch`。
- **`[普通版专属]` 发行说明**：
  - 同步全量原地升级安装包 `温柔冒险-3.0.5-Setup.exe` 与 SHA-256 校验清单（**完全免费使用，仅限学习交流，严禁传播、商用或倒卖**）。

---

## v3.0.4 (2026-12-26)

### 多机看门狗自愈、死宿主退避短路与托管登录卡死诊断闭环（15 项通用底层加固）

- **`[通用底层]` 看门狗 L2 / L3 / L4 故障隔离与防误重启风暴（`control_panel/power_cycle_scheduler.py`）**：
  - **L3 清理重拉与异步证据消歧**：机台曾上线（`_wd_ever_online`）或前序步骤出现 `game_already_running` 时强制 `cleanup_before_launch=True`；`wd_ever_online` 仅在 `STATE_RUNNING` 下持久化至状态文件，重启多控台后首轮 L3 仍正确清理卡死进程；`l3_repeated_relaunch` 补充 `dispatched_cleanup_before_launch`、`async_result_pending`、`steps_source`、`prev_last_error` 与 `evidence_note`；
  - **L2a 误重启防护与诊断缓存**：L3 重试期间跳过 L2a worker 重启，新增 `_wd_last_lc_diag` 缓存保留重启前的错误/步骤/日志，避免内存抹空后告警缺失上下文；
  - **DMA 假加载与人工接管/取消态守卫**：将 `loaded=True` 但血蓝遥测为空识别为不可读 DMA；人工接管与用户取消生命周期自动清零陈旧 `_wd_retries`，阻断解除后误升级 L4 VM 重启；
  - **登录遮挡浮层免 L4 退避**：命中 `login_ui_no_targets`（疑似短信登录/验证浮层遮挡）时跳过 L4 VM 重启死循环，按 `600s → 1200s → 1800s` 指数退避并上报 `login_ui_sms_or_overlay_blocked`；
  - **局部 SSH 重试守卫、死宿主短路与整机失联退避**：新增 `all_vm_names()` 与 `is_partial_retry` 守卫，单台/局部 VM SSH 重试耗尽不再误报全量失败或误切 `OFF_WAIT`；同轮命中宿主传输级失联即刻短路该宿主其余 VM；新增整机宿主失联看门狗退避（`_wd_host_unreachable_until`，前移至 worker/status 探测之前）阻断全机 L3/L4 风暴，任一机台 `mid > 0` 或 SSH 恢复即自动清除；冷开机等待 `all_launchers` 就绪由 `20s` 放宽至 `45s`。
- **`[通用底层]` 托管登录卡死 60s 快败、浮层诊断与单次清理重拉闭环（`dev_modules/host_lifecycle_helper.py`）**：
  - `existing_game_unclicked=True` 复用已有游戏进程停在同登录态且无血蓝达 `60s` 即快败返回 `existing_game_stuck=True`（状态推进即重置计时）；
  - 步骤 5 登录等待新增精简心跳日志（状态切换或每 `60s` 输出 `elapsed/state/click_valid/targets/hud`），超时追加 `last_login_state`、零点击目标粘性追踪（抵抗末轮瞬态抓取报错，同时检查 `diag.state`）与疑似短信/验证浮层提示；
  - `execute_full_chain()` 失败路径完整保留结构化登录元数据（`login_ui_no_targets` / `existing_game_stuck` / `last_login_state` 等），对非遮挡型卡死进程自动执行 1 次 `cleanup_before_launch=True` 清理重拉闭环。
- **`[普通版专属]` 发行说明**：
  - 同步全量原地升级安装包 `温柔冒险-3.0.4-Setup.exe` 与 SHA-256 校验清单（**完全免费使用，仅限学习交流，严禁传播、商用或倒卖**）。

---

## v3.0.3 (2026-12-25)

### 多控台与单开子页视觉统一、实时 DMA 地图重绘、测谎看门狗抗误报与 Opus v2/v3 全页审查收口

- **`[通用底层]` 多控台与单开子页统一（Graphite Instrument · 石墨 / 夜间 / 暖纸三主题）**：
  - `panel.html` 与右侧 `iframe` 子页全量对齐 `graphite` / `dusk` / `paper` 三主题与双向 `postMessage` 联动，更换八角 W 波矢量徽标，移除顶栏「AI 决策（离线）」按钮；
  - 界面可见 `N100 KVM` 统一改为 `KVM`（保留 SSH 默认登录用户名兼容）；
  - 隐藏总览「世界地图」与「定时喊话」卡片，将「采集动态」扩为整宽；
  - 导航重排：**战斗**域首位放「自动打怪与范围」，**安全**域首位放「测谎与防检测」并在总览快捷区保留直达入口；
  - 紧凑重构「怪物过滤与技能策略」（5 张特殊怪卡 3+2 网格、放宽技能键输入框、编号化中文小眉题），统一 `04 操作手感模型` 与 `行为画像` 措辞。
- **`[通用底层]` 实时 DMA 地图主题重绘**：
  - 新增 `wenrou_gi_map_theme.py`：注入 `giMapPalette()` 与实时主题重绘监听，重绘玩家为赭金菱形准星标记，适配石墨/夜间/暖纸三主题平台、绳索、怪、掉落、框选与虚线边线对比度，修复权重条滑块轨道与 `路径诊断` 开关布局。
- **`[通用底层]` Opus 5.5 全页视觉审查（v2 → v3）全部 P0/P1 与主要 P2 收口**：
  - 清除全部运行时旧称谓，修复独立页边轨/窗口按钮与全局表头深蓝残留、暖纸地图读数卡与分段按钮黑边、AI 管道 `01`–`08` 顶部裁切、子页标签激活态冗余小点及内嵌 `iframe` 双弧仪表过小问题；
  - 战斗模式支持按单行 `.gi-mode-row` 实时高亮（3px 赭金左边框 + 右上切角），`showToast()` 增加 60s 同文去重与 5.5s 自动收起。
- **`[通用底层]` 测谎看门狗抗误报加固（`control_panel/anti_macro_ai_watcher.py`）**：
  - 扩展 JSONL tail 至 `1 MB / 4000` 并跳过高频 `anti_macro_move` 光标帧；在 `anti-macro.jsonl` 轮转时自动合并 `.1` 备份尾部；
  - 对瞬时 `live_stale_cache` 放宽结案宽限至 `max(clear_grace_s*6, 24s)` 防止误报 `no_confirm`；保留首个截图 `error` 诊断；
  - 按 `warped_to_gm_room` 区分告警级别（进 GM 房 `critical=True`，未进 GM 房 `critical=False`）。
- **`[普通版专属]` AI 轨迹先验核验与发行说明**：
  - 确认运行态纯标准库零依赖先验 `pc_flow_prior_v1.bin` 为 `v3_crisp_dit_sapimouse_fast_balabit`（`135,820 B` / `720` 原型 / `64` 步），补充干净溯源脚本 `ml_trajectory/train_pc_v3_crisp.py`；
  - 同步全量原地升级安装包 `温柔冒险-3.0.3-Setup.exe` 与 SHA-256 校验清单（**完全免费使用，仅限学习交流，严禁传播、商用或倒卖**）。

---

## v3.0.2 (2026-12-25)

### 单开子页全新设计（Graphite Instrument 石墨仪表）、AI 轨迹工作区、v3 脆快弹道先验与冷启动白屏快速失败

- **全新单开子页设计（Graphite Instrument · 石墨 · 赭金）**：
  - 采用全新 **64px 左域边轨 + 44px 顶部仪器条 + 40px 下划线子页标签行** 架构，配套全新八角取景窗 W 波品牌徽标、50+ 枚 24 栅格双色 SVG 图标与发丝线角标刻度卡片；
  - 消除重复状态条与浮动遮挡按钮（背包/主题停靠至边轨底部，多控台 `iframe` 内嵌态自动切换单行 38px 紧凑模式）；
  - 全套重绘可视化图形：HP/MP 双分段弧形仪表、只读 DMA 单向数据流拓扑图、侧视技能攻击包络预览、1–21 级四职业支线 Metro 路线图、v3 vs v2 轨迹双联对比图、P0–P4 盾牌安全优先级堆叠图、硬件连接矩阵；
  - 统一重做 I/O 拨杆开关、菱形单选、刻度菱形滑块、表格与双编码徽标，并内置 **石墨 / 夜间低亮 / 暖纸日间** 三套护眼主题。
- **一等公民「AI 轨迹与拟人」工作区 + v3 脆快弹道型先验**：
  - 运行态纯标准库零依赖先验为 **`v3_crisp_dit_sapimouse_fast_balabit`**（`135,820 B` / `720` 原型 / `64` 步，实测 `dur_median=502.92ms`、`dwell=80ms`、纯标准库 p50 `0.165ms`、越界/超速/超时/绕路 `0.0%`）；
  - 支持 `human_presence` 微漂移/停顿/UI 点击开关与结构驾驶员卡片联动（离线训练权重不进安装包）。
- **冷启动稳定性加固**：
  - `host_lifecycle_helper.py`：fresh 冷启动在无血蓝且连续尝试 ≥3 次 GPK 弹窗放行后，`UIManager` 持续不可用达 `max(135s, min(180s, timeout*0.6))` 时提前快速失败触发重拉（默认 `240s` 下约 `144s`）；
  - `power_cycle_scheduler.py`：`_collect_lifecycle_diag` 保留 `last_result_steps`（末 12 条）与 `lifecycle_logs`（末 8 条）以辅助异常定位。
- **发行说明**：同步全量原地升级安装包 `温柔冒险-3.0.2-Setup.exe` 与 SHA-256 校验清单（**完全免费使用，仅限学习交流，严禁传播、商用或倒卖**）。

---

## v3.0.1 (2026-12-25)

### 单开子页全新设计（WenRou Studio）、AI 轨迹工作区与 v3 脆快弹道先验升级

- **AI 轨迹先验升级至 v3 脆快弹道型（原位兼容 `WML1` / `wenrou_pc_flow_prior_v1` 纯标准库零依赖）**：
  - 升级 [dev_modules/human_reach/assets/pc_flow_prior_v1.bin](dev_modules/human_reach/assets/pc_flow_prior_v1.bin) 为 v3 蒸馏包（`135,820 B` / `132.64 KiB`，SHA-256 `96C3CFBD8DCED608B9274E5A33A5B589D72B261AE57589547706049DCA55DA4E`，`profile=v3_crisp_dit_sapimouse_fast_balabit`，`720` 原型 / `64` 步，payload SHA-256 `660ad5f352719beb577b9205c2a161617205c280c76002688f4bf2d7aa065620`）；
  - 离线溯源模型 `pc_dit_v3_crisp.pt`（4 层 AdaLN-Zero 1D DiT Flow Matching，`1,177,766` 参数，`best_val_loss=0.26183`，SapiMouse `10,710` + 快速 Balabit `1,734` / `128` 用户零重叠，不进 EXE）与评测报告已同步至本机 `ml_trajectory/checkpoints/`（实测 `dur_median=502.92ms`、`dwell=80ms`、v3 vs v2 RF AUC `0.8337`、越界/超速/超时/绕路 `0.0%`、纯标准库 p50 `0.165ms`）。

- **各子机单开页重构为 WenRou Studio**：
  - 新增 [dev_modules/wenrou_subpage_assets.py](dev_modules/wenrou_subpage_assets.py)、[dev_modules/wenrou_subpage_panels.py](dev_modules/wenrou_subpage_panels.py)、[dev_modules/wenrou_subpage_shell.py](dev_modules/wenrou_subpage_shell.py)，采用 6 大主域顶栏导航（总览 / 战斗与范围 / 地图与起号 / AI 轨迹与拟人 / 安全与恢复 / 设备与诊断）+ 上下文二级胶囊栏 + 全宽 Bento 布局；
  - 统一规范 12 个核心面板标题与眉标、优化地图画布宽度与顶栏状态布局，并新增 **1–21 级起号可视化 5 步控制台**（对接 `/api/starter-leveling/*`，默认关闭）。
- **新增一等公民「AI 轨迹与拟人」工作区与真实状态 API**：
  - 新增 [dev_modules/ai_trajectory_hook.py](dev_modules/ai_trajectory_hook.py)（在 `app.py` 挂载，`selfcheck` `38 -> 39`）：暴露 `GET /api/ai-trajectory/status` 与 `POST /api/ai-trajectory/human-presence`，真实核验 `ml_trajectory/checkpoints/`（`5/5` 权重，含 `pc_dit_v3_crisp.pt` 与运行态 `pc_flow_prior_v1.bin` **profile=`v3_crisp_dit_sapimouse_fast_balabit` / 720 原型 / steps=64**）、`dev_modules/human_reach/`（8/8 纯标准库推理模块）、`human_presence_hook` 微漂移/停顿/UI 点击开关与 `structural_pilot_hook` 卡片集成。
- **统一 WenRou 视觉标识与接口命名（保留内部兼容别名）**：
  - 更新 [control_panel/panel.html](control_panel/panel.html)（顶栏按钮自动换行防裁剪、`wenrouFrame`、`wenrou_selected_id`）、[control_panel/server.py](control_panel/server.py)（CLI 描述与启动提示统一为 `WenRou`）、[device_center/center.html](device_center/center.html) / [device_center/runtime.py](device_center/runtime.py) / [device_center/host.py](device_center/host.py)（`X-WenRou-*` + 同步更新 `CENTER_PIN`）、[results_ui/__init__.py](results_ui/__init__.py) 与 [app.py](app.py)。
- **回归测试**：新增 [tests/test_wenrou_studio_ui_and_ai_traj.py](tests/test_wenrou_studio_ui_and_ai_traj.py)，同步更新 [tests/test_v160_lane4_frontend.py](tests/test_v160_lane4_frontend.py)、[device_center/test_host.py](device_center/test_host.py) 与 [results_ui/test_entry.py](results_ui/test_entry.py)；通过 `py_compile`、`app.py --selfcheck`、`54/54` + `20/20` + `57/57` 单测、Edge Playwright 1440×900 实拍复核与 `build_installer.py --dry-run`。

---

- **常规地图挂机与 75T FT601 DMA 原生能力补齐**：
  - 新增原生只读 UI 与键位扫描 [dev_modules/lifecycle_ui_reader.py](dev_modules/lifecycle_ui_reader.py) 与原生通用 NPC/补药辅助 [dev_modules/npc_shop_actions.py](dev_modules/npc_shop_actions.py)。
- **关键稳定性与通用底层修复（汇总自 3.0.0 发布后至 `de3bfcc`）**：
  - **P0 HUD 血蓝滞后回退活锁根治**：比对 `_last_hud_tlb_retry_at` 并增加 3s 挂钟上限校验，防止血蓝冻结不喝药；
  - **现金装/勋章/Tab 4–5 防误卖**：排除勋章（`114xxxx`）、现金武器（`170xxxx`）、`is_cash`/`cash` 与 `Tab 4/5`；
  - **最高优先级人工接管锁**（单机/整队持久化、worker 100ms 热感知与多控台一键切换按钮）；
  - **切图快速热重绑与 L2 防误杀**：`roots_marked` / `scene_transition` 全阶段快速重绑、L2 前 `2×1.5s` 实时复核及杀进程前 `PAUSE` 松键；
  - **诊断与看门狗加固**：冷开机 `waiting_login` `90s` 宽限与 `launcher_max_wait_s=420s`；worker 退出码/十六进制码落盘 `exit_history.jsonl` + `PYTHONFAULTHANDLER=1`；测试态阻断 `taskkill` `%APPDATA%` 在线进程；`WinError 10061` 连续拒连区分宿主机 RPC 失联与客户机停机/卡死。
- **新增独立 1–21 级起号规划器与本地 API**（默认关闭，零 KPQ 依赖）：
  - 新增 [dev_modules/starter_leveling_1to21.py](dev_modules/starter_leveling_1to21.py)，覆盖彩虹岛 `Lv.1–10`、南港出岛、四大职业一转导师导航、金银岛 `Lv.10–21` 补药/回血/练级与满级交接常规挂机，开放受本地安全校验保护的 `/api/starter-leveling/{status,config,plan,reset}`。
- **打包与文档**：版本号统一升级为 `3.0.1`，输出全量原地升级安装包 `温柔冒险-3.0.1-Setup.exe` 与 SHA-256 校验清单。

---

## v3.0.0 (2026-12-21)

### 2026-12-23 双仓同步加固（合入 `wenrou-kerning-pq` 截至 `9a7b139` 全部有用 `[通用底层]` 更新；拟随下一版发包）

- **`[通用底层]` DMA / MemSight / 核心仲裁 / 预检（13 模块）**：
  - 整文件同步 `kvm_fast_client.py`（总超时 deadline、`reset_pool_and_caches()`、预图形僵尸行过滤）、`dma_read_utils.py`（路由缓存提取、`read_chains` 校验、纳秒级原子写、`invalidate_ext_offsets_bundle_cache`）、`dma_congestion_shield_hook.py`（时钟域修复、重连锁合并、`reset_pool_and_caches`）、`memsight_bridge.py`（跨进程互斥锁、不覆写损坏 JSON、`pe_metadata_only` 自动晋升；**另修复 `DmaStoreBackendAdapter.regions()` 空 `_vads` 回退主模块区间 BUG**）、`rig_core_arbiter.py`（锁外执行副作用防 AB-BA 死锁、`_cmd_gen`、边沿触发键盘释放防取消点击）、`build_preflight_guard.py`、`http_guard.py`（双导入归一化、嵌套 `HidActionGuard`、chunked/负长度拦截）、`kvm_rig_screenshot.py`（8s 负缓存、模块级 Win32 初始化、`SendMessageTimeoutW`、按机台故障隔离）、`ext_config_registry.py`、`vmmdll_backend.py`（`_safe_cstr_at` 防越界 AV 崩溃、零拷贝 `string_at`）。
  - 按块合入 `rawtcp_dma_hook.py`（保留 `rawtcp://` / `vmm_shim.ini`）、`dma_pacing_hook.py`（保留 `priest/turbo/ultra` 与光速模式；修高精度定时器生命周期、`sampling_inflight_ms` 真实耗时提取）、`multi_instance_hook.py`（保留普通版 AppData；清理跨版本 `"温柔冒险-废弃都市专版"` 串写隐患）。
- **`[通用底层]` 拟人轨迹 / 防测谎 / 重连 / 崩溃恢复 / UI 解析（11 模块）**：
  - 整文件同步 `human_reach/ml_traj_policy.py`、`anti_macro_offset_scanner.py`（D6-20 失效布局逐出重扫）、`anti_macro_pilot_pursuit.py`（D6-18 异常手位恢复）、`reconnect_click_fix_hook.py`（D5-20/D5-24 每端点锁 + 测谎守卫 + 安全 Enter）、`reconnect_survival_hook.py`、`network_disconnect_guard.py`（D5-26/D5-40 + 首轮 10s 快重试）、`crash_recovery_hook.py`（含 `3a53d14` 启动器安全点点击偏移与二次归位）、`host_lifecycle_helper.py`（D5-06/D5-16 双采样杀进程确认 + HUD 就绪宽限）。
  - 按块合入 `human_presence_hook.py`（保留普通版注释）、`anti_macro_release_guard.py`（全局 2.0s 宽限、D6-20、临时目录 4MB 日志轮转、旧版 304B 安全默认）、`ui_layout_dma_reader.py`（D3-24 会话作用域缓存键、Unity 6000 GCHandle `+0x18`；跳过 KPQ `/layerlist/` `uibutton` 例外）。
- **`[通用底层]` 运动 / 背包 / 多药水 / AP-SP / 跨图 / 换线（18 模块）**：
  - 整文件同步 `physics_kinematics.py`、`pickup_reliability_hook.py`、`multi_potion_catalog.py`、`auto_ap_sp_planner.py`、`auto_ap_sp_reader.py`、`fast_map_transition_hook.py`、`skill_keybind_reader.py`（D4-32 防切角串号）、`skill_range_hook.py`、`world_map_router.py`、`channel_manager_hook.py`（75s 超时、D5-30 单刷重连频道恢复、180s 黑名单）。
  - 按块合入 `motion_stability_hook.py`（保留 `soak_point_enhancer`、R3 v2.4.8 防死锁与 20 张经典热图，剔除调试日志并修过期 deadline BUG）、`smooth_motion_hook.py`、`stuck_key_recovery_hook.py`（保留 `platform_mode_hook` 与猴沼内瞬）、`party_inventory_hook.py`（保留安全挂点与跨图安装）、`party_inventory_reader.py`、`multi_potion_router_hook.py`（保留 `ImportError` 兜底、F4-P0-02 LKG、D4-12/D4-34；**修复 `mp_total_qty` 读取 BUG**）、`auto_ap_sp_hook.py`（D4-13/D4-30/D4-33/D4-47 梯度退避）、`cross_map_travel_hook.py`（保留多图轮换、`PHASE_VIP_SHOP_SEEKING_SAFE` 与 `(1000,6000)` 默认补药；**修复 `_load_shop_registry()` 未定义 BUG**，合入锁外动作、228/229 技能书与 204 卷轴/矿石保护、隐藏不可售行校验与指数退避）。
- **`[通用底层]` AI Hub / 多控台（10 模块）**：
  - 整文件同步 `ai_hub/providers.py`、`control_panel/anti_macro_ai_watcher.py`。
  - 按块合入 `ai_hub/dsh_feedback.py`（保留普通版会话 ID）、`ai_hub/fleet_supervisor.py`（D6-16 两次软恢复验证再升级、每小时重启熔断）、`control_panel/ai_watchdog_brain.py`（保留普通版会话 ID/提示词）、`control_panel/alert_monitor.py`（3s DNS 超时、启动 180s 宽限）、`control_panel/kvm_registry.py`（保留 `33890/47989` 端口与普通版目录）、`control_panel/earnings_tracker.py`（保留 v2 schema）、`control_panel/power_cycle_scheduler.py`（保留 `18900` 与非 KPQ 默认值；SSH 注入防护、并发锁与 L2/L3/L4 宽限保护）、`control_panel/server.py`（保留 FT601 FPGA、离线 AI 启动、单页 `panel.html` 与本地安全令牌校验；合入配置写序锁、实例级锁、测谎守卫闭环恢复回调与审计日志轮转）。
- **`[普通版专属]` 保持不动 / 跳过项**：
  - 完整保留 `modules/offset_bundle.json`（普通版 12-21 更新）、`license_guard.py`、`theme_branding_hook.py`、`shop_npc_registry.py`、`ai_hub/__init__.py`、`control_panel/panel.html`；跳过 KPQ 专属 `kpq_*`、`banker_*`、`squad_*`、`kvm14500_preset.py`、`fleet_config_sync.py`、`fleet_history.py`、`anti_macro_analytics.py`、`vision_officer.py`（含 KPQ 提示词前缀）。
- **验证**：`52` 个修改模块 `py_compile` 全过；`app.py --selfcheck` OK（`59` 导入 / `37` 钩子 / `65` 开发模块）；Gates 2–7 全过，Gate 1 从基线 `32` 失败（`24 fail / 8 err`）降至 `25` 既有项（零新增回归，含 `test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot` 只读 DMA 红线全过）。

### 2026-12-23 增量同步（`wenrou-kerning-pq` `9a7b139..e850143` 通用修复 + 冰面图识别恢复）

- **`[通用底层]` 按块合入（3 模块，跳过 `server.py` 的 KPQ 专属 `/api/kpq-squads/trade-hold` 与 `power_cycle_scheduler.py` 的 KPQ 出本/清包/trade-hold 逻辑）**：
  - [dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)：`start_travel_to_map` 增加死亡拦截（`error: "player_dead"`）；`auto_revive` 增加 `blocking_windows` 复活窗次级检测、连续 3 次纯 Enter 未复活后的缩放坐标兜底点击（`0.507w, 0.425h`）、状态计数清零与结构化诊断字段；
  - [dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)：`UIRevive` 检测放宽为大小写不敏感子串匹配（`"uirevive"`），覆盖非 `(Clone)` 变体；
  - [control_panel/power_cycle_scheduler.py](control_panel/power_cycle_scheduler.py)：区分 `failed_vms`（`critical=True`）与非 VM 异常（`power_cycle_shutdown_cleanup_warning`, `critical=False`, 摘要放宽至 `640` 字符）；冷启动后若剩余离线机台均为 `host-lifecycle phase='completed'` 且无报错，增加有界 `30s` 稳定宽限轮询（`5s` 间隔）。
- **`[普通版专属]` 恢复冰峰雪域低摩擦冰面图识别**：
  - [dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)：恢复 `_ICE_MAP_ID_RANGES = ((211040000, 211049999),)` 及 `graph`/`live` 的 `ice`/`is_ice`/`slippery` 识别（`test_v191_harsh_physics_simulation` Trial 4 `211040100` 转绿）。
- **验证**：`4/4` 修改文件 `py_compile` 全过；`app.py --selfcheck` OK（`59/37/65`）；`test_v210`、`test_v225`、`test_v244`、`test_v140_full_upgrade`、`test_v160_skill_range_and_keybind_ssot` 全绿；`test_v191` Trial 4 转绿（仅余既有 Trial 3）；`build_installer --dry-run` PASS；`UIRevive` / `is_ice_map` / `maybe_auto_revive` 冒烟全过。

### 2026-12-23 增量同步（`wenrou-kerning-pq` `31f8a40` / `54b4423` / `33e6cd5` `[通用底层]` 修复）

- **`[通用底层]` 按块合入（3 模块 + 1 新增单测）**：
  - [dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)（`31f8a40`）：新增 `auto_sell_ores`（默认 `False`，普通挂机零影响）与 `is_summoning_or_magic_rock_item()`；开启后 `_is_etc_item(..., allow_ores=True)`、`classify_inventory_actions` 与 `_filter_unprotected` 可选清理普通金属/宝石/水晶母矿，严格保留魔法石 `4006000` / 召唤石 `4006001`、PQ/活动凭证、卷轴、技能书与白名单装备；
  - [dev_modules/rig_core_arbiter.py](dev_modules/rig_core_arbiter.py)（`33e6cd5`）：新增 `RigCoreArbiter.clear_stale_travel_goal(expected_target_map_id=None)`，用于在死亡回城/离开跨图目标后安全清除残留 `TRAVEL` 目标回 `LOCAL_GRIND`（不关停自动化，暂停态下不覆写优先级）；
  - [control_panel/power_cycle_scheduler.py](control_panel/power_cycle_scheduler.py)（`31f8a40` + 顺带合入 `54b4423`）：`graceful_run_wait_s` 默认 `480s -> 720s`；L3 重复拉起告警 `evidence` 新增 `cleanup_before_launch`、`async_launch_started` 与 `prev_last_result_steps` 字段（`last_result_steps` 同步保留）。
  - 新增单测：[tests/test_v300_dual_repo_sync_wave71_77.py](tests/test_v300_dual_repo_sync_wave71_77.py)（4 项，覆盖上述全部行为与边界）。
- **`[废弃都市专属]` 明确跳过**：
  - `control_panel/banker_coordinator.py`（普通版不存在金主协调器，`wait_dl` / `hold_timeout_s` / `0 卖店 0 交易` / `sell_ores=True` 跳过）；
  - `control_panel/power_cycle_scheduler.py` 中 `shutdown_cleanup_timeout_s`、出本等待 `180s -> 600s`、`_is_all_rigs_offline_cleanup_noop` / `_is_retryable_dungeon_cleanup_failure`（普通版无 KPQ 关机前金主清包逻辑）；
  - `kpq_*` 专属变更（Wave 69–77 副本地图与技能逻辑）。
- **验证**：`py_compile` `4/4` 通过；`app.py --selfcheck` OK（`59/37/65`）；`test_v300_dual_repo_sync_wave71_77` + `test_v210` + `test_v225` + `test_v140_full_upgrade` + `test_v160_skill_range_and_keybind_ssot`（`32/32 OK`）；`build_installer --dry-run`（普通与 `-I`）PASS；红线扫描 CLEAN。

### 2026-12-23 增量同步（`wenrou-kerning-pq` `ea10073` / Wave 79 `v362` `[通用底层]` 修复）

- **`[通用底层]` 按块合入（2 模块 + 1 回归单测）**：
  - [dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)：补齐 `_ZERO_MONSTER_SAFE_TOWNS`（含金银岛室内商店/药店 `103000002` 等，并按普通版 `shop_npc_registry.CURATED_SHOP_MAPS` 一并补齐彩虹村/南港/天空/雪域/玩具城/地球防御本部/童话村/水下/神木村/武陵/百草堂/阿里安特/玛加提亚/昭和等跨大陆城镇与室内商店）与 `_ZERO_MONSTER_INDOOR_TOWN_RANGES`，新增 `_is_zero_monster_safe_town(map_id)`，解决室内无怪商店因 `player_only_frame=True` 触发 `dma sample stale` 阻断跨图出门；
  - [dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)：新增 `_has_pending_arbiter_travel_goal()` 并在 `_cm_freshness_reason()` 联合放行（仅非 `_paused` 且 `_goal_needs_dispatch=True` 且 `goal.type in ("TRAVEL", "TOWN_SUPPLY")` 且 `_live_basics_valid_for_travel(live)` 成立时放行），彻底打破 `RigCoreArbiter` 待派发 `TRAVEL` 与 `_cm_freshness_reason` 之间的鸡生蛋死锁；
  - 新增单测：[tests/test_v362_safe_town_shop_freshness_and_travel_deadlock.py](tests/test_v362_safe_town_shop_freshness_and_travel_deadlock.py)（3 项通用用例 + 全量 `CURATED_SHOP_MAPS` 覆盖校验；跳过 KPQ 专属 `BankerCoordinator` 第 4 项用例）。
- **`[废弃都市专属]` 明确跳过**：`control_panel/banker_coordinator.py`、`ai_hub/kpq_fleet_director.py`、`dev_modules/kpq_worker_hook.py` 及 `20a0b75`（Wave 78）。
- **验证**：`py_compile` `3/3` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测（`test_v362` + `test_v300_dual_repo_sync_wave71_77` + `test_v210` + `test_v140_full_upgrade` + `test_v160_skill_range_and_keybind_ssot`）`29/29 OK`；`build_installer --dry-run` PASS；红线扫描 CLEAN。

### 2026-12-23 增量同步（`wenrou-kerning-pq` Wave 81 `4664487` / `v365` `[通用底层]` 快速卖店弹窗确认）

- **`[通用底层]` 按块合入 + 无 KPQ 依赖原生落地（2 模块 + 1 回归单测）**：
  - [dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)：新增原生只读 `scan_shop_modal_fast(store)`（与 `_FAST_UI_MGR_CACHE`、`15s` TTL、`mode="network_dialog"` 子树遍历及 `_parse_modal_input_fast()`），补齐 `import time`；普通版无 `kpq_worker_hook` / `kpq_lifecycle_ui_reader`，原生落地后可真正走 `~25ms` 快速弹窗子树扫描（`active_windows` 在 `_should_descend_window` 之前记录，确保 `UIFadeYesNo(Clone)` 等顶层告警窗必现）；
  - [dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)：新增 `CrossMapTravelController._scan_shop_modal_fast()` 与 `_has_shop_blocking_alert()`，在 `_confirm_sell_modal_if_open()` 首步走快速弹窗确认（无告警窗且 `ok=True` 时跳过 3 次全商店 UI 树扫描；若 `_scan_shop_ui_live` 被单测 mock、返回 `ok=False` 或存在顶层告警窗则零副作用回退原完整扫描路径）；
  - 新增单测：[tests/test_v365_wave81_fast_shop_sell_modal_and_fast_trade_mesos.py](tests/test_v365_wave81_fast_shop_sell_modal_and_fast_trade_mesos.py)（5 项：原 3 项 Wave 81 场景 + `ok=False` 回退保护 + 原生 `scan_shop_modal_fast` 解析校验）。
- **`[废弃都市专属]` 明确跳过**：Wave 80（`8e756b0`：`banker_coordinator.py`、`power_cycle_scheduler.py`、`kpq_atomic_actions.py`）与 Wave 81（`4664487`）中 `kpq_atomic_actions.py` 交易金币弹窗快速扫描。
- **验证**：`py_compile` `3/3` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `34/34 OK`；`build_installer --dry-run` PASS；红线扫描 CLEAN（零内存写、零 KPQ 依赖）。

### 2026-12-24 增量同步（`wenrou-kerning-pq` Wave 84 `5f0b43c` + Wave 85 `1fb40a5` `[通用底层]` 最高优先级人工接管锁）

- **`[通用底层]` 全链路合入（7 模块 + 单页 `panel.html` 适配 + 1 回归单测）**：
  - [control_panel/manual_takeover.py](control_panel/manual_takeover.py)（新增）：单机/整队持久化最高优先级人工接管锁存储（原子写 `manual_takeover.json`，并按需镜像至 `instances/<rid>/manual_takeover.json` 确保 worker 重启直入冻结态）；
  - [dev_modules/http_guard.py](dev_modules/http_guard.py)：新增 worker 局部人工接管锁状态与 `100ms` mtime 热感知（`set/get/is_worker_manual_takeover*`），`HidActionGuard.__enter__` 加锁前后双重 fail-closed 拦截（仅放行 `manual_takeover_release*`）；
  - [dev_modules/macro_api_hook.py](dev_modules/macro_api_hook.py)：注册 `GET/POST /api/manual-takeover`（开启时顺带下发 `PAUSE`），接管中对非 `PAUSE`/`STOP` 命令返回 `409 Conflict`（`blocked_by: "MANUAL_TAKEOVER"`）；
  - [dev_modules/rig_core_arbiter.py](dev_modules/rig_core_arbiter.py)：`dispatch_cycle` 在 `P0_ANTI_MACRO` 之前抢占拦截、边沿触发纯键盘释放（保留只读缓存更新）、`allows_maintenance` 返回 `False`、`submit_command` 非 `PAUSE`/`STOP` 返回 `409`、`_solo_worker_loop` 双重跳过、`get_cached_status` 透出 `manual_takeover` 状态；
  - [control_panel/power_cycle_scheduler.py](control_panel/power_cycle_scheduler.py)：新增 `set_manual_takeover_checker` / `_is_rig_manual_locked` / `_is_squad_manual_locked`（回调异常 fail-closed）；`_probe_shutdown_safety_blockers_unlocked` 优先阻断关机（`manual_takeover_active` / `manual_takeover_uncertain`）；看门狗跳过锁定小队与锁定机台；
  - [control_panel/server.py](control_panel/server.py)：新增 `ManualTakeoverStore` 挂载、`GET /api/manual-takeover/status`、`POST /api/manual-takeover/set`、`list_all` 透出 `manual_takeover`、worker 启动注入 `WM_MANUAL_TAKEOVER_FILE`，并在 `start_all_and_automate` / `launch_game_on_rig` / `launch_all_games` / `_call_instance_http` / `_watchdog_recovery_callback` / `_proxy_instance_macro` / `script-profile restart_if_running` 全链路拦截锁定机台；
  - [ai_hub/fleet_supervisor.py](ai_hub/fleet_supervisor.py)：解析 `manual_takeover.locked` 并在 `_evaluate_single_rig` 最高优先级返回 `wait_manual_takeover`（零误重启、零误上报）；
  - [control_panel/panel.html](control_panel/panel.html)（`[普通版专属]` 单页 UI 适配，保留原单页架构未引入 `fleet_*.js`）：顶栏新增 `#btnManualTakeover`（`🔒 人工接管` / `🔓 解除接管`）与 `toggleManualTakeoverSelected()`，左侧机台卡片新增红色高亮边框、红点与 `🔒 接管` 徽标；
  - 新增单测：[tests/test_manual_takeover_priority.py](tests/test_manual_takeover_priority.py)（7 项：持久化与镜像、`HidActionGuard` + Macro API `409`、Arbiter 抢占 `P0` 测谎、`PowerCycleScheduler` fail-closed 与看门狗跳过、`InstanceManager` 全链路拦截、`FleetSupervisor` 跳过及 `panel.html` 标记校验）。
- **`[废弃都市专属]` 明确跳过**：
  - Wave 84 `5f0b43c`：`power_cycle_scheduler.py`（v368）`LOBBY_INTERMISSION_TRADE` `(420s, 600s)` SLA（普通版 line 1807 已整体跳过该阶段且无 `banker_coordinator.py` / `kpq_squads`），及 `kpq_atomic_actions.py` / `kpq_worker_actions.py`；
  - Wave 85 `1fb40a5`：`banker_coordinator.py`（v372 无限续批归集，普通版不存在该模块）、`power_cycle_scheduler.py`（v373 `sqc-*` / 无限 `trade-hold` 分支）、`kpq_fleet_director.py`、`kpq_multi_squad_manager.py`、`kpq_atomic_actions.py`、`kpq_coordinator.py`、`kpq_runner.py`、`kpq_worker_actions.py` 及 `control_panel/static/fleet*`。
- **验证**：`py_compile` `8/8` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `48/48 OK`；`panel.html` `node --check` `0` 错误；`build_installer --dry-run` PASS；红线扫描 CLEAN。

### 2026-12-24 增量同步（`wenrou-kerning-pq` Wave 87 `e2561c7` / `v375` `[通用底层]` `SET_GOAL IDLE explicit=False` 根治）

- **`[通用底层]` 按块合入（1 模块 + 1 回归单测）**：
  - [dev_modules/rig_core_arbiter.py](dev_modules/rig_core_arbiter.py)：`_normalize_goal_spec()` 在 `gtype == "IDLE"` 且显式传入 `explicit=False`（支持 `goal.explicit` 与顶层 `payload.explicit`）时保留 `explicit=False`（其余 goal 与缺省仍为 `explicit=True`），根治外部恢复 `IDLE` 后角色被永久锁死在 `P5_IDLE / goal_idle` 不攻击的问题；
  - 新增单测：[tests/test_v375_wave87_arbiter_non_explicit_idle_and_kpq_combat.py](tests/test_v375_wave87_arbiter_non_explicit_idle_and_kpq_combat.py)（4 项：嵌套/顶层 `explicit=False` 回 `LOCAL_GRIND`、缺省 `IDLE` 维持 `P5_IDLE`、非 `IDLE` goal 维持 `explicit=True`）。
- **`[废弃都市专属]` 明确跳过**：`dispatch_cycle()` 内 `910340100..910340599` 副本自动降级兜底，及 Wave 86（`4bb4484f` `hierarchical_collector.py` / `banker_coordinator.py`）与 `edfd44c`（KPQ 无限 `trade-hold` 单测）。
- **验证**：`py_compile` `2/2` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `32/32 OK`（`0.588s`）；红线扫描 CLEAN（代码零内存写、零 `910340100` 副本兜底）。

### 2026-12-24 增量同步（`wenrou-kerning-pq` Wave 120a `2236662` / `v411` `[通用底层]` 快速切图热重绑与 L2 防误杀复核）

- **`[通用底层]` 合入（2 模块 + 1 回归单测）**：
  - [dev_modules/fast_map_transition_hook.py](dev_modules/fast_map_transition_hook.py)：补全 `_TRANSIENT_FAILURE_STAGES` 中全部 `OffsetPipeline` 真实切图阶段（`roots_marked` / `root_recheck` / `root_unavailable` / `world_*` / `map_*` / `monster_*` / `ui_manager_slot` / `scene_*`），并在 `_is_transient_transition_failure()` 中对 `code == "scene_transition"` 无条件放行快速热重绑（`version_mismatch` 仍严格拦截）；
  - [control_panel/power_cycle_scheduler.py](control_panel/power_cycle_scheduler.py)：新增 `_confirm_dma_still_offline_before_l2()`（触发 `L2_dma_restart_worker` 前执行 `2 × 1.5s` `/transparent/state` 复核，任一次恢复有效 `map_id` 即撤销误杀并清零计数），且 `_restart_single_worker_unlocked()` 在 `/stop` 前尽最大努力发送 `POST /api/macro/command {"command":"PAUSE"}` 释放 KMBox 残留按键；
  - 新增单测：[tests/test_v411_wave120_roots_marked_fast_rebind_and_l2_dma_reprobe.py](tests/test_v411_wave120_roots_marked_fast_rebind_and_l2_dma_reprobe.py)（3 项，适配普通版地图 ID 与 `resume_kpq_after_boot=False`）。
- **验证**：`py_compile` `3/3` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `37/37 OK`（`0.778s`，含 `test_v411` 3/3、`test_manual_takeover_priority`、`test_v225`、`test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot`）；代码红线扫描 CLEAN。

### 2026-12-24 增量同步（`wenrou-kerning-pq` `v433` `[通用底层]` 冷开机 `waiting_login` 90s 宽限 + `launcher_max_wait_s=420s`）

- **`[通用底层]` 合入（2 模块 + 1 回归单测）**：
  - [control_panel/power_cycle_scheduler.py](control_panel/power_cycle_scheduler.py)：`PowerCycleConfig.launcher_max_wait_s` 与运行时兜底默认 `300.0 -> 420.0`（覆盖 `host_lifecycle` 的 `240s + 90s` HUD 宽限）；冷开机收尾宽限新增 `_is_hl_waiting_login_ok()`（`running=True & phase='waiting_login' & last_error=''` 放宽至 `90s` 并每 `5s` 实时重查 `lifecycle_diag`，报错立即早退；`phase='completed'` 维持 `30s`）；`power_cycle_boot_incomplete` 告警补齐 `lifecycle_errors` 与 `lifecycle_waiting_login_rigs`；
  - [dev_modules/host_lifecycle_helper.py](dev_modules/host_lifecycle_helper.py)：`hud_grace_extended` 触发时同步调用 `_set_phase("waiting_login", ...)` 更新阶段提示文案；
  - 新增单测：[tests/test_v433_boot_waiting_login_grace.py](tests/test_v433_boot_waiting_login_grace.py)（5 项，适配普通版地图 ID 与 `resume_kpq_after_boot=False`）。
- **验证**：`py_compile` `3/3` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `42/42 OK`（`0.679s`，含 `test_v433` 5/5、`test_v411`、`test_manual_takeover_priority`、`test_v225`、`test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot`）；代码红线扫描 CLEAN。

### 2026-12-24 P0 紧急同步（`wenrou-kerning-pq` `f9b052f` / `v437` Wave 140 `[通用底层]` HUD 血蓝滞后回退活锁根治）

- **`[通用底层]` P0 合入（1 模块 + 1 回归单测）**：
  - [dev_modules/dma_congestion_shield_hook.py](dev_modules/dma_congestion_shield_hook.py)：`_STATS` 新增 `hud_stale_fallback_busted`；`_stabilized_hud_vitals` 修复 `DmaProcessStore._read_hud_vitals_with_cache_retry` 在读取失败每 `1.0s` 更新 `_last_hud_tlb_retry_at` 并返回滞后 `dict(_last_valid_vitals)` 导致的永久活锁——比对调用前后 `_last_hud_tlb_retry_at` 识别滞后回退（不重置 `_wm_hud_miss_streak` / `_wm_hud_last_ok_at`），增加 epoch ms `sampled_at_ms <= HUD_LAST_VALID_MAX_AGE_S (3.0s)` 挂钟上限校验，并在即时重试与去抖分支同步校验，超限强制返回 `None`（计入 `hud_stale_fallback_busted`）以触发 `_invalidate_hud(retain=True)` + `_queue_hud_refresh(pid)`；
  - 新增单测：[tests/test_v437_wave140_hud_vitals_stale_fallback_livelock.py](tests/test_v437_wave140_hud_vitals_stale_fallback_livelock.py)（3 项：打破 1s TLB 重试活锁并递增 `hud_stale_fallback_busted`、挂钟超 1879.8s 立即拒绝、单次抖动平滑去抖并恢复）。
- **`[废弃都市专属]` 明确跳过**：同 commit 中的 `kpq_coordinator.py`、`kpq_worker_hook.py` 与 `test_v435*`。
- **验证**：`py_compile` `2/2` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `53/53 OK`（`1.166s`，含 `test_v437` 3/3、`test_v433`、`test_v411`、`test_manual_takeover_priority`、`test_v190_dma_link_and_shutdown`、`test_v190_priest_shield_and_platform_mode`、`test_v204_alttab_and_reconnect_oom_guard`、`test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot`）；代码红线扫描 CLEAN。

### 2026-12-24 增量同步（`wenrou-kerning-pq` `[通用底层]` `kvm_fast`/`rawtcp`/`memrpc` `WinError 10061` 连续拒连快进 L4）

- **`[通用底层]` 合入（2 模块 + 1 回归单测）**：
  - [dev_modules/host_lifecycle_helper.py](dev_modules/host_lifecycle_helper.py)：`launch_desktop_launcher` 在 `dma_alive=False` 且错误同时命中 `(winerror 10061 / connection refused / 积极拒绝 / econnrefused)` 与 `(kvm_fast / rawtcp / memrpc)` 时，返回 `dma_conn_refused=True` 与 `steps=["dma_conn_refused_detected"]`；
  - [control_panel/power_cycle_scheduler.py](control_panel/power_cycle_scheduler.py)：看门狗识别 `is_dma_conn_refused`（`lc.dma_conn_refused` 或错误关键字），保留 `retries == 0` 的 1 次冷却窗口防短暂 `memrpc` 重启误伤，`retries >= 1` 仍拒连则直进 L4 单机重启并上报 `l4_vm_reboot_dma_refused`（`reason_tag="dma_refused"`），避免浪费 L3 `#2/#3`；
  - 新增单测：[tests/test_dma_conn_refused_fast_l4.py](tests/test_dma_conn_refused_fast_l4.py)（3 项：覆盖 `kvm_fast`/`rawtcp`/`memrpc` 命中与非拒连/非 DMA 排除、`retries=0` 冷却期拦截 + `retries=1` 直进 L4、无文本 `dma_conn_refused=True` 标志直进 L4）。
- **验证**：`py_compile` `3/3` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `45/45 OK`（`0.678s`，含 `test_dma_conn_refused_fast_l4` 3/3、`test_v433`、`test_v411`、`test_manual_takeover_priority`、`test_v300_dual_repo_sync_wave71_77`、`test_v225`、`test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot`）；代码红线扫描 CLEAN。

### 2026-12-24 增量同步（`wenrou-kerning-pq` `2a2eeef` / `v470` Wave 174 `[通用底层]` worker 退出码记录与 `PYTHONFAULTHANDLER=1`）

- **`[通用底层]` 合入（1 模块 + 1 回归单测）**：
  - [control_panel/server.py](control_panel/server.py)：`InstanceManager.__init__` 新增 `_last_exit_info`；`_snapshot_proc_locked` 在 worker 子进程退出时捕获 `proc.returncode` 与 32 位十六进制错误码（如 `0xC0000005`），输出 `[instance_exit] inst=<id> pid=<pid> rc=<rc> hex=<hex> unexpected=<bool>` 并追加写入 `<instance_data_dir>/exit_history.jsonl`；`_probe_runtime_unlocked` 新增 `last_exit_code` 与 `last_exit_hex` 运行态字段；`start()` 注入 `PYTHONFAULTHANDLER=1` 以在原生 C/DLL 崩溃时自动将 Python 线程调用栈写入 `instance.log`；
  - 新增单测：[tests/test_v470_wave174_worker_exit_code_and_faulthandler.py](tests/test_v470_wave174_worker_exit_code_and_faulthandler.py)（2 项，覆盖 `0xC0000005` 退出码记录、`exit_history.jsonl` 落盘、`runtime` 字段透出与 `PYTHONFAULTHANDLER=1` 注入）。
- **验证**：`py_compile` `2/2` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `37/37 OK`（`1.602s`，含 `test_v470` 2/2、`test_manual_takeover_priority`、`test_v232_panel_and_ai_hub_fixes`、`test_dma_conn_refused_fast_l4`、`test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot`）；代码红线扫描 CLEAN。

### 2026-12-24 增量同步（`wenrou-kerning-pq` `8d1c240` / `v477` Wave 181 `[通用底层]` 测试态禁止 `taskkill` `%APPDATA%` 在线 worker）

- **`[通用底层]` 合入（1 模块 + 1 回归单测）**：
  - [control_panel/server.py](control_panel/server.py)：`InstanceManager.stop()` 在 `HLM_TEST_NO_LIVE_HTTP=1` 且 `not was_running` 时改用 `_instance_data_dir(inst_id, create=False)`，若解析路径落在 `%APPDATA%` 内则禁止读取 `active-instance.json` 并跳过外部 `taskkill`，防止单测漏 mock `_app_root` 误杀在线 worker；
  - 新增单测：[tests/test_v477_wave181_test_mode_never_taskkills_live_appdata_worker.py](tests/test_v477_wave181_test_mode_never_taskkills_live_appdata_worker.py)（2 项：验证 `%APPDATA%` 阻断与隔离临时目录仍正常清理）。
- **不适用/跳过**：`tests/test_hardening_f7_settlement_panel_sync.py` 在普通版中不存在（已核查 `tests/test_v200_ai_offline_integration.py` 中 `stop_all()` 使用空 `_instances = {}` 无误杀风险）。
- **验证**：`py_compile` `2/2` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `40/40 OK`（`2.583s`，含 `test_v477` 2/2、`test_v470` 2/2、`test_v200_ai_offline_integration`、`test_manual_takeover_priority`、`test_v232_panel_and_ai_hub_fixes`、`test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot`）；代码红线扫描 CLEAN；存活 `app.py` 进程 `14 -> 14`。

### 2026-12-24 后续加固（在 `2c4d979` 基础上 `[通用底层]` 区分宿主机 DMA RPC 失联与客户机停机/卡死）

- **`[通用底层]` 合入（1 模块 + 5 新增回归用例）**：
  - [control_panel/power_cycle_scheduler.py](control_panel/power_cycle_scheduler.py)：
    - 新增 `_parse_dma_endpoint_port()` 与 `_default_ssh_dma_service_recover()`（探测 `stealth-vm@` / `stealth-rawtcp@` / `stealth-memrpc@` 状态及目标 TCP 端口，防注入校验）；`PowerCycleScheduler.__init__` 新增可选 `ssh_dma_recover_fn`（仅注入 `ssh_vm_power_fn` 时置 `None` 兼容旧单测）；
    - 新增 `_wd_host_dma_rpc_recover_ts` 并在在线恢复/重置/L4/健康退避路径清理；
    - `is_dma_conn_refused` 升级前先探测宿主机：`vm=active` 且 RPC 异常或端口 `closed` 时仅重启 `rawtcp`/`memrpc` 并上报 `host_dma_rpc_restarted`（冷却后仍拒连才升级 L4）；全 `active` 且端口 `open` 时不重启客户机，按退避重探并上报 `dma_conn_refused_host_healthy`（`critical=True`）；`vm!=active` 时直接 `start`（跳过无意义 `stop`）并在 `evidence` 携带 `vm_was_inactive=True` 与 `rpc_recovery`；
    - L2a 增加 `and not (is_dma_conn_refused and l2_already_tried)`，防止曾在线机台在持续 `10061` 时无限 `L2_dma_restart_worker`。
  - 扩充单测：[tests/test_dma_conn_refused_fast_l4.py](tests/test_dma_conn_refused_fast_l4.py)（3 -> 8 项，覆盖仅重启宿主机 RPC、未运行 VM 直启、宿主机全健康跳过重启、打断 L2a 死循环及端口/SSH 输出解析）。
- **验证**：`py_compile` `2/2` OK；`app.py --selfcheck` OK（`59/37/65`）；定向单测 `50/50 OK`（`0.772s`，含 `test_dma_conn_refused_fast_l4` 8/8、`test_v433`、`test_v411`、`test_manual_takeover_priority`、`test_v300_dual_repo_sync_wave71_77`、`test_v225`、`test_v140_full_upgrade` 与 `test_v160_skill_range_and_keybind_ssot`）；代码红线扫描 CLEAN；存活 `app.py` 进程 `14 -> 14`。

### 2026-12-25 普通版去废弃都市依赖修复 + 现金/勋章防误卖 + 1–21 级起号模块（无 KPQ）

- **`[普通版专属]` 清除全部悬空 `kpq_*` 导入并补齐原生通用实现**：
  - 新增 [dev_modules/lifecycle_ui_reader.py](dev_modules/lifecycle_ui_reader.py)：纯只读 DMA 实现 `read_consumable_keybinds()` 与 `scan_lifecycle_ui()`（含 `UIShopDialog(Clone)` `buy_rows` / `buy_scroll_next` / `buy_btn` 与 `key_config` / `npc_dialog` / `modal_input` 解析，零 `kpq_*` 依赖）；
  - 新增 [dev_modules/npc_shop_actions.py](dev_modules/npc_shop_actions.py)：纯通用实现 `project_live_npc_screen_xy()`、`action_walk_and_talk_npc()`、`action_shop_buy_potions_and_refill()`（自动补橙/蓝药，受 `HidActionGuard` 与防测谎守卫保护）与 `action_auto_bind_multi_potions()`（诚实输出重绑计划并保护法师魔法盾 `end` 键）；
  - 更新 [cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[multi_potion_router_hook.py](dev_modules/multi_potion_router_hook.py)、[skill_keybind_reader.py](dev_modules/skill_keybind_reader.py)、[skill_range_hook.py](dev_modules/skill_range_hook.py)、[human_presence_hook.py](dev_modules/human_presence_hook.py) 与 [reconnect_survival_hook.py](dev_modules/reconnect_survival_hook.py)，实现 `dev_modules/`、`control_panel/`、`ai_hub/` **零 `kpq_*` 模块导入**。
- **`[BUG 修复]` 现金装/勋章/Tab 4–5 防误卖**：
  - [dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)：新增 `_is_cash_or_medal_item()`，排除勋章（`114xxxx`）、现金武器（`170xxxx`）、`is_cash`/`cash` 标记物品及 `Tab 4/5`（设置/装饰/特殊），`test_v248.test_cash_cosmetics_and_medals_excluded_from_to_sell` 转绿。
- **`[新功能]` 独立 1–21 级起号规划器与本地 API（默认关闭，零 KPQ/金主依赖）**：
  - 新增 [dev_modules/starter_leveling_1to21.py](dev_modules/starter_leveling_1to21.py) 并注册至 [app.py](app.py)（自检钩子计数 `37 -> 38`）：覆盖彩虹岛 Lv.1–10 渐进路线/任务 NPC/低血回城与蜗牛投掷术 SP 推荐、南港桑克斯（`22000`）出岛、四大基础职业一转导师导航（法师/飞侠/战士/弓箭手，`Lv.8`/`Lv.10`）、金银岛 Lv.10–21 补药/回血/练级规划及满 `target_level=21` 交接常规挂机；提供受 `verify_local_request` 保护的 `/api/starter-leveling/{status,config,plan,reset}` 接口。
  - 修复 `resolve_maple_island_target()` 在当前地图任务 NPC 全部完成后自动推进到下一未完成目标图的边界问题。
- **验证**：新增 [tests/test_classic_kpq_free_and_starter_1to21.py](tests/test_classic_kpq_free_and_starter_1to21.py)（5 项）；`py_compile` `11/11` OK；`app.py --selfcheck` OK（`59` 导入 / `38` 钩子 / `68` 开发模块）；`installer/build_installer.py --dry-run` `[DRY-RUN OK]`；定向单测 `49/49 OK`（`2.135s`）+ `test_v248` 现金/勋章用例 `1/1 OK`；代码红线扫描 CLEAN。

### 3.0.0 里程碑大版本：全链路核心仲裁、DMA 性能跃升、12-18 防测谎与拟人引擎、多药水智能路由及多控台 AI 智控全面升级
- **正式版本号全面升级为 `3.0.0`**（同步最近一个月持续演进分支的核心升级，兼容 `2.4.x` 全部配置与卡密授权，全量无卸载原地升级无缝覆盖）。
- **① 核心仲裁与启动预检**：
  - 新增 **`rig_core_arbiter`** 统一动作仲裁器，协调多模块动作抢占与优先级，消除并发按键与状态机冲突；
  - 新增 **`build_preflight_guard`** 版本与偏移量启动预检守卫，提前拦截游戏版本/偏移失配；
  - 新增 **`fast_map_transition_hook`** 零延迟过图恢复，切图后瞬时重建状态与恢复挂机。
- **② DMA 与底层性能全面优化**：
  - 集成 **`kvm_fast`** 批读与 **`OP_READ_CHAINS`** 链式聚合读取，显著降低单帧 DMA 往返延迟；
  - 升级全帧率 **`dma_pacing_hook`** 重复帧节能机制，大幅降低空闲与稳态场景 CPU / 总线负载；
  - 优化 **`cross_map_travel_hook`** 实现零深拷贝主循环，优化 **`skill_range_hook`** 消除锁内深拷贝瓶颈；
  - 升级 **`ui_layout_dma_reader`** 为批量 DMA + `deque` BFS 遍历，显著加快复杂游戏 UI 树解析；
  - 为 **`http_guard`** 引入反射缓存，并对 **`rawtcp_dma_hook`** 实施双模加固与松键防卡键保护。
- **③ 拟人化轨迹与 12-18 最新防测谎引擎**：
  - 正式封装零依赖纯标准库 **`ml_traj_policy` + `pc_flow_prior_v1.bin`（126 KiB，SHA-256 校验，`<0.2 ms` 推理）**：基于三库（SapiMouse + Balabit + Boğaziçi）纯净 `PC` 零用户重叠数据重训时长-轨迹联合耦合 Flow Matching 并蒸馏落地，融合每机台 12 维个性（`RigMotorPersona` + AR(1)）与画布边界/`V_MAX` 硬安全护栏，接管日常 UI 点击/拖拽及按压驻留时长采样，缺省无缝回退解析 `Sigma-Lognormal`；
  - 集成 **最新加固防测谎引擎、闭环点击与在线微动作**（`anti_macro_offset_scanner` / `anti_macro_pilot_pursuit` 兼容 `_config` 与 `NaN` 回退 / `anti_macro_release_guard` / `human_presence_hook` 异步非阻塞 `HidActionGuard` 互斥 / `reconnect_click_fix_hook` 8 px 容差收紧与 `dma_closed_loop_drag`）。
- **④ 挂机与生存能力增强**：
  - 新增 **`multi_potion_catalog`** 与 **`multi_potion_router_hook`** 多药水智能路由，支持多档位/多类型补给自动切换；
  - 新增 **`fallingism_stand_selector`** 站位优化选择器、增强 **`auto_ap_sp`** 自动加点链路、新增 **`shop_npc_registry`** 仓库 NPC 注册表支持；
  - 全面加固断线重连链路（`reconnect_click_fix_hook` / `reconnect_survival_hook` / `network_disconnect_guard`）；
  - 持续强化 **`motion_stability_hook`** 绳索物理守卫与 **`stuck_key_recovery_hook`** 快速卡键恢复。
- **⑤ 多控台与 AI 智控体系升级**：
  - **`control_panel`** 新增透明控制 API、一键桌面拉游戏、零 DMA 截屏（**`kvm_rig_screenshot`**）、**`power_cycle_scheduler`** 定时开关机排班、**`ai_watchdog_brain`** 多模型思考深度看门狗，以及 **`kvm_registry`** KVM Desk 防重入单例焦点管理；
  - **`ai_hub`** 新增商城宽限保护与思考模式兼容，全面适配新一代推理模型。
- **⑥ 最新全量游戏偏移量（2026-12-17）**：
  - 同步更新全量 **`offset_bundle.json`** / **`offset_profiles.json`** / **`ext_offsets_bundle.json`**，开箱适配最新游戏客户端构建。
- **⑦ 2026-12-19 ~ 2026-12-21 持续同步加固（已合入 `3.0.0`）**：
  - **偏移量补齐**：`modules/offset_bundle.json` 合入已验证实机条目 `pickup_profiles["43a26e42…"]` 与 `monster_death_profiles["bbd4b974…"]`（剔除测试占位键），与 `offset_bundle_builder.py` / `offset_profiles.json` 保持一致；
  - **控台、RPC 与守护链路**：`/api/macro/status` 零 DMA 快路径与商城（Cash Shop）状态保留；`kvm_fast` 共享 RPC 偏移自发现；陈旧 Cookie 容错与 `HTTPError` 结构化解析；`PowerCycle` 独立看门狗与冷启动一致性加固；`dma_pacing_hook` 平滑恢复；
  - **防测谎与拟人引擎**：适配 `43a26e42+` 构建 488B / mode 0-3 协议结构，配套 `ml_traj_policy` 与 `pc_flow_prior_v1.bin`（SHA-256 校验一致），并合入 `tests/test_ml_trajectory_pipeline.py`；
  - **拾取、移动与瞬移护栏**：R3/R3c 拾取防死锁与脉冲守卫；`jump_duration_ms` 空值保护；瞬移 `0.65s`/`0.50s`/`220px` 过冲护栏；拾取/跳跃按键冲突保护；
  - **跨图与城镇导航**：维多利亚岛各城镇专用回城卷轴匹配；12 周期旅行停滞断路器及悬浮提示/渐变遮罩过滤；
  - **登录弹窗与新手生存**：GPK 启动弹窗关闭与 `Alt+F4` 残留清理；盛趣/SDO 过期自动登录弹窗关闭；新手蜗牛目标锁定与低等级零药水自动撤退；切换角色时重置 NPC 交互键状态。

---

## v2.4.8 (2026-12-09)

### 2.4.8 祭司路径死锁与粘滞根治 + HUD 血蓝防掉偏移加固 + 会员远程商店安全爬绳与极速一次清仓
- **正式版本号统一升级为 `2.4.8`**（完整包含 `2.4.7` 天空之城三色庭院悬空绳链与 100% 移速祭司修复，以及 `2.4.6` / `2.4.4` / `2.4.1` 全部功能与修复）。
- **① 根治祭司框外拾取 47 秒 `release_all` 死锁与治愈后摇/方向键粘滞卡死**（[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)、[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - **彻底消除 R3 拾取负缓存死锁**：修复 `motion_stability_hook._r3_run_selected_pickup` 将同层直走（`_waypoints=[]` 且 `nav_reason=='planned'`、正按住方向键）误判为寻路失败拉黑的问题；同步在 `_refresh_pickup_target` 拦截已拉黑物品并在 `_pickup_objective` 返回 `None` 时立刻清掉陈旧 `_pickup_target`，彻底根除 15 Hz `release_all` 罚站风暴；
  - **祭司群体治愈后摇保护与粘滞恢复加固**：`stuck_key_recovery_hook` 新增 `health_skill` 施法后摇瞬移护栏（`0.52s`，避免 `d` 瞬移撞进群体治愈 600ms 硬直被吞）、治愈结束自动补方向键边沿（`health_skill_reedge`）、Tier-2 定期重武装（`3.2s`），以及检测到反向粘滞漂移（按 `left` 却朝右/右漂）时在清键阶段显式轻点反向键打破客户端/HID 粘滞。
- **② 根治祭司高频 HUD 血蓝掉偏移与 720MB 重扫拥塞**（[dev_modules/dma_congestion_shield_hook.py](dev_modules/dma_congestion_shield_hook.py)）：
  - **HUD 血蓝读取即时重试 + 抖动防抖**：在严格只读前提下，为 `DmaProcessStore._read_hud_vitals_with_cache_retry` 增加最多 2 次轻量即时重试（吸收高频吃伤/群体治愈时 IL2CPP 血蓝字符串重分配撕裂），并对 1–4 帧（`<1.2s`）瞬时读取抖动使用新鲜 `_last_valid_vitals` 平滑防抖，不再因 2 帧瞬时抖动清空 `_live_hud` 导致面板报“掉偏移”和经验统计清零；
  - **重扫风暴退避与过图宽限**：对连续失败的 `_resolve_hud_structure` 全层遍历增加指数退避（`3s→6s→12s`）杜绝 FT601 通道拖堵，并将 `MIN_OFFSET_AUTH_STALE_S` 提升至 `6.0s` 覆盖跨图切图加载峰值。
- **③ 彻底修复会员远程商店反复开关店与无法一次性卖完的问题**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)）：
  - **爬绳真正爬至无怪安全高度再开店**：修复 `PHASE_VIP_SHOP_SEEKING_SAFE` 刚抓到绳底（离地面仅 ~10px）就停爬开店被怪打下绳的问题；新增 `_compute_vip_rope_safe_y` 计算避开地面与上层怪物的安全悬停高度（如天空楼梯Ⅱ至少爬离地面 ≥115px），未到安全高度前持续上爬；
  - **合理化血量判危 + 连续 2 次遇险自动降级回城**：将会员店掉血判危从 `>1 HP` 调整为真正的危险阈值（`<50% MaxHP` 或掉血 `≥ max(300, 12% MaxHP)`），避免 1.3 万血龙骑因微量掉血/龙之魂反复关店；同一地图连续 2 次遇险提前退出时自动降级回城卷轴/城镇杂货店一次清完；
  - **直读商店真实物品名称 + 不可售装备容错 + 排除装扮/勋章误算**：`scan_shop_ui_layout` 直接读取 `UIShopDialog` 可见行真实名称，彻底解决装备栏仅剩少量可卖装与不可售勋章/活动装时因行数不相等导致的「未能核验切换到第 1 栏」卡死；同时将 `Tab 4/5`（特殊/装扮）与 `114xxxx` 勋章排除出待卖装备列表；
  - **极速连续清仓（~0.4s/件）**：对必弹确认框的装备与多数量堆叠（`qty>1`，如 41 组黑色飞狮尾）采用双击后直发 `Enter` + ~15ms DMA 背包回读核验的快路径，大幅替代原先每次 2 次完整 UI 树遍历（~3.0s/件），并将单次卖物超时上限放宽至 `180s`，实现整包一次清完。
- **④ 新增回归测试**（[tests/test_v248_priest_hud_and_vip_shop_fixes.py](tests/test_v248_priest_hud_and_vip_shop_fixes.py)）：全覆盖 R3 拾取同层直走与防死锁、群体治愈后摇与反向粘滞恢复、HUD 重试/防抖/重扫退避、装扮与勋章排除、安全爬绳高度、智能血量判危、2 次遇险回城降级、隐藏不可售行真实文本核验与零模态极速连续清仓。

---

## v2.4.7 (2026-12-08)

### 2.4.7 天空之城「三色庭院的通道 (`200010100`)」悬空绳链与 100% 移速祭祀卡死根治
- **正式版本号统一升级为 `2.4.7`**（完整包含 `2.4.6` / `2.4.4` / `2.4.3` / `2.4.2` / `2.4.1` 全部功能与修复）。
- **① 根治实时 DMA 绳顶虚高导致的悬空绳「幻影顶接力」反复卡死摔落循环**（[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - **现场根因**：实机定位祭祀机台（`rig-3`）每次经由「三色庭院的通道 (`200010100`)」前往天空楼梯Ⅱ均在 3 号绳反复卡死 5–10 分钟；根本原因是实时 DMA 读取的爬绳碰撞箱顶端 `y1` 比静态数据虚高约 `10px`（如 3 号绳 DMA 报 `-383`、实机真实可爬顶仅 `-373`），原生寻路因此误建出一条账面省 `0.5s` 的不可能直跳边 `Rope 3 -> Rope 5 (via_y=-383.0)`，导致角色爬到 `-373` 无法继续上升、死等 `2.5s` 触发侧跳脱困摔回底层，且原 `10s` 黑名单在重爬 `11s` 回到 3 号绳前即过期，陷入无限摔落循环；
  - **新增 `repair_free_hanging_rope_relays` 悬空绳接力加固**：自动识别无顶部平台（无 `rope_top`）的悬空绳，对从真实可爬顶（`rope.top + 14px`）起跳无法触达目标绳底的幻影顶接力（如 `Rope 3 -> Rope 5`）在存在替代路径时自动剔除，恢复稳定链路 **`Rope 2 -> Rope 3 -> Rope 6 -> Rope 5 -> Rope 7 -> Rope 8`**；对仍可达的幻影顶接力（如 `Rope 5 -> Rope 4`）自动将起跳高度夹紧至真实可爬顶以下，杜绝绳顶死等；同时令 `repair_rope_relay_edges_with_kinematics` 不再为悬空绳虚高顶端生成新幻影边；
  - **低裕度中段接力自动抬高**：针对原生仅留 `24px` 底部裕度、在真实游戏重力（`g=1550~1600`）或键鼠延迟下易擦底脱手的空中接力（`Rope 2->3`、`Rope 6->5`、`Rope 5->7`、`Rope 7->8` 等），在源绳上方有充裕可爬空间且抛物线无遮挡时自动上抬起跳点（留足 `25~80px` 实机安全裕度）并保持严格正权爬绳基线。
- **② 补齐 100% 移速无加速（祭祀等职业）起跳抓绳与顶层传送门防失手路径**（[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - **同段高裕度抓绳前移**：`repair_multi_rope_catch_edges` 新增针对 100% 移速（`125 px/s`）大偏移高落差抓绳边的自动修正，将 `200010100` `seg 35 -> Rope 2` 起跳点由 `x=18.4 (dx=50.6px)` 前移至 `x=34.0 (dx=35.0px)`，保证无加速祭祀稳抓 2 号绳；
  - **顶层悬崖安全走下替代超距斜跳**：`repair_deep_drop_and_void_reachability` 新增悬崖走下补全并惩罚同侧 `|dx|>80px` 超距下行斜跳，使前往红色庭院入口（`top00`）由 100% 移速必失手的 `seg 23 -> 121 (dx=-87px)` 改为稳健的 **`seg 23 -> seg 13 (drop_left) -> seg 8 -> 120 (jump_up)`**；
  - **脱困接力黑名单延长至 `45s`**：`RopeStallGuard` 触发 `side_jump_escape` 时将卡死的指定 `relay` 边加入 `_route_edge_exclusions` 至少 `45s`，覆盖从底层重爬的完整耗时，彻底消除长绳链重复踩坑。
- **③ 新增回归测试与全图验收**（[tests/test_v247_orbis_garden_3_colors_rope_chain.py](tests/test_v247_orbis_garden_3_colors_rope_chain.py)）：覆盖实时 DMA `-10px` 虚高、`Rope 3->5` 剔除与 `2->3->6->5->7->8` 完整路由、实机重力安全裕度、`seg 35 -> Rope 2` 100% 移速抓绳、`top00` 悬崖走下路径、`45s` 接力黑名单，以及 `200010100` 全图 `650/650`（含天空之城沿线 6 图与废都工地/坠落主义/鳄鱼潭2）零负权环 100% 可达性验证。

---

## v2.4.6 (2026-12-08)

### 2.4.6 「坠落主义 / 废都南方工地」全图可达性彻底修复 + 全新「回城补标」功能（会员远程安全挂绳 / 回城卷轴杂货店同源闭环）
- **正式版本号统一升级为 `2.4.6`**（完整包含 `2.4.4` / `2.4.3` / `2.4.2` / `2.4.1` 全部功能与修复）。
- **① 根治 N100 前往「坠落主义 (`103010001`)」在「废都南方工地 (`103010000`)」卡死并修复两图全图 100% 可达性**（[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - **根除运动学接力边负权环导致的 Dijkstra 死循环卡死**：实机复现 `103010000` 实时 DMA 绳索（`y1` 高 10px）构建 `Rope 4 -> Rope 13` 接力边时，`repair_rope_relay_edges_with_kinematics` 未将 `laoyou_navigation.shortest_route` 抵扣的起跳/落点爬绳基线计入 `seconds`（仅填 `0.49s`，抵扣后变为 `-2.17s` 负权环），导致寻路陷入百万次迭代死循环；现为 `repair_rope_relay_edges_with_kinematics`、`repair_multi_rope_catch_edges` 及 `reweight_graph_descent_edges` 的绳索 `exit` 边严格保留爬绳基线，彻底杜绝全游戏所有地图的负权环卡死；
  - **新增抛物线穿地拦截校验（`_rope_relay_parabola_hits_floor`）**：沿下降段抛物线逐点检测水平平台遮挡，彻底剔除 `103010000` 穿楼接力 `Rope 3 -> Rope 12`（根除 `rig-4` 实机 `rope_trajectory_blocked` 异常）与 `Rope 10 -> Rope 9`，以及 `103010001` 穿 3 层楼接力 `Rope 1 -> Rope 4`；
  - **全图可达性补全与虚空坑剔除（`repair_deep_drop_and_void_reachability`）**：补齐超过默认 512px 落差的清晰直落路径（修复 `103010000` `F389 -> F85` 540px 孤岛平台，使全部 50 个可玩平台 2,450/2,450 双向 100% 可达），同时剔除地底封闭占位盒 `F347 (y=1926)` 的无效直落边；
  - **「坠落主义 (`103010001`)」高裕度抓绳强化**：为偏移过大（Rope 2 原 `dx=79px` 100% 移速必失手，现优先 `seg 68 dx=49.9px`；Rope 4 原 `dx=60px` 现优先 `seg 42 dx=5.6px`）及窄端（Rope 3 现补齐宽梁 `seg 60`）绳索自动补全同层高裕度抓绳边，实现 `103010001` 全图 14/14 平台 182/182 双向 100% 可达。
- **② 新增「回城补标」全自动闭环功能**（[dev_modules/party_inventory_reader.py](dev_modules/party_inventory_reader.py)、[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/cross_map_ui.py](dev_modules/cross_map_ui.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)）：
  - **精确识别空飞镖/子弹（`qty == 0`）**：修复 `party_inventory_reader._resolve_slot_qty` 与 `CrossMapTravelController._compact_tab_items` 将空飞镖（`207xxxx` / `233xxxx` 数量为 0）误改写为 `1` 的缺陷；仅当角色背包确实携带飞镖/子弹且所有组余量均耗尽（`total_qty == 0`）时立刻触发「回城补标」（非标飞职业零误触，补满后自动清零冷却）；
  - **完全复用回城卖物同源三层杂货店链路**：开启会员远程商店（`prefer_vip_remote_shop`）时先寻找安全绳索/安全平台挂好再开远程杂货店补标（未开会员或遇险未补成自动无感降级）；无会员或降级回城时优先使用回城卷轴回城并前往最近杂货店/药店（强制 `prefer_grocery=True`）；
  - **补标顺带清包与多重白名单防误卖**：进店自动出售所有未设置白名单的装备（装备栏 Tab 0）与未设置白名单的其他栏材料（其他栏 Tab 3），严格遵守 `equip_sell_whitelist_ids` 白名单、全局卷轴锁定（`protect_all_scrolls`）及飞镖/子弹/药水底层防卖护栏；升级商店补镖支持消耗栏（Tab 1）全量上下滚动（突破 5 行可视区限制，逐组核验补充全部空镖/低余量飞镖）；
  - **补标后自动走回原挂机图继续打怪**：会员原地远程补完立即恢复打怪，回城去杂货店补完自动导航返回出发前挂机地图（`return_map_id` 持久化容灾）恢复挂机；前端背包/卖店卡片同步新增「启用回城补标」、「补标顺带卖非白名单装备+其他栏材料」、「自动出售其他栏材料」开关与「立即回城补标」按钮（`POST /api/cross-map/star-refill-now`）。

---

## v2.4.4 (2026-12-08)

### 2.4.4 自动加点（AP/SP）与 N100 KVM 鼠标闭环点击实机彻底修复（已在 N100 `rig-4` 完成全链路实机验证）
- **正式版本号统一升级为 `2.4.4`**（完整包含 `2.4.3` 掉落跨版本自发现与 `2.4.2` / `2.4.1` 全部修复）。
- **① 修复 Unity 6000 `UI.Text` 读取失效与 UI 节点名页边界丢失**（[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)）：
  - **Unity 6000 托管对象二级解引用**：实机验证 `Maplestory_Classic.exe` 原生 `MonoBehaviour` 在 `+0x18` 存放 GCHandle 槽指针而非 `+0x28` 直接指针；现通过 `native+0x18 -> *GCHandle -> managed + 0xE8`（结合 `Il2CppClass` 继承链校验并缓存、跳过 `Image`/`Button` 等非文本组件，同时保留 `+0x28` 旧版回退），实测 `UISkill` 全行技能名与 `Ability Point` / `Skill Point` 读取稳定耗时仅 `~50ms`；
  - **修复 `_walk_ui_hierarchy_children` 跨 4KB 页尾读名退化为 `node_N`**：对 128B 读空的节点名自动执行单页截断（`min(64, 0x1000 - (addr & 0xFFF))`）批量重试，彻底根除 `ButtonNext`、`Up`、`Int Up` 等关键按钮偶发丢失名称的问题。
- **② 修复 `UISkill(Clone)` `+` 按钮、活跃页签与 `UIStat(Clone)` 空间名/按钮识别**（[dev_modules/auto_ap_sp_reader.py](dev_modules/auto_ap_sp_reader.py)、[dev_modules/auto_ap_sp_hook.py](dev_modules/auto_ap_sp_hook.py)）：
  - 匹配实机 `UISkill(Clone)/LayerSkillInfo/Info/Info1..4/Up` 加号按钮、`LayerTab/UITab/<N>/Select` 当前页签检测、`UIStat(Clone)/LayerButton/AutoApUp` 自动分配按钮及 `Ability Point` / `Skill Point` 含空格节点名，并按同行容器路径精确绑定技能名与 `+` 按钮（支持上下双向最多 10 步滚屏查找、同技能连点免重复全扫、`km.pulse` 优先 + 2 次开窗重试与服务端回包分步确认轮询）；
  - 修复 `AutoApSpController._click_xy` 将 `dma_closed_loop_click` 返回的三元组 `(False, False, diag)` 误作 `True` 且未回退 `km.mouse_home_click` 的严重缺陷。
- **③ 修复 N100 KVM 虚拟鼠标（`usb-mouse`）闭环点击在 `-32768` 归零与 Win10 指针加速下失效**（[dev_modules/reconnect_click_fix_hook.py](dev_modules/reconnect_click_fix_hook.py)）：
  - 实机定位 `mouse_home_move(-32768, -32768)` 会向 QEMU QMP `usb-mouse` 注入数百个相对位移包并滞留数秒，拖回后续全部鼠标移动；现 `dma_closed_loop_click` 对画布内任意已知光标（含 `(0, 0)`）全面改走最多 5 步自适应相对闭环移动（增益范围放宽至 `0.18..3.00` 适配 Win10 指针加速，已在 `<=5px` 按钮范围内直接点击不误判冻结），画布外回退也优先采用 `-2600` 有界拉回，大幅提升 N100 KVM 全场景（自动加点/卖物/切线/重连）鼠标点击精度与速度。

---

## v2.4.3 (2026-12-08)

### 2.4.3 掉落拾取跨版本自适应修复：解决新版游戏构建下掉落物品 ID 无法识别导致全部掉落漏捡
- **正式版本号统一升级为 `2.4.3`**（完整包含 `2.4.2` / `2.4.1` 全部功能与修复）。
- **P0 修复新版游戏构建（如 `7739d6e0...`）掉落拾取全部检测不到物品 ID 的问题**（[dev_modules/pickup_reliability_hook.py](dev_modules/pickup_reliability_hook.py)）：
  - **根因**：游戏客户端更新至新构建 `7739d6e03fc744d431b8a426856da09e5f355971bcef05fca6d0d4fd1282e582` 后，核心模块 `modules/pickup_reader.pyc` 内置 `PICKUP_PROFILES` 仅收录旧构建（`068f` / `64e9` / `9bf5` / `853b`），`PickupReader.capture` 直接返回 `reader_state="unsupported_build"`，致使 `DmaProcessStore._read_pickup_transforms` 退化为将场景物体 ID 冒充 `item_id` 且标记 `identity_valid=False`，选择性拾取（`selected_loot_enabled=True`）因此拒绝所有地面掉落；
  - **修复**：新增**严格只读**运行时 IL2CPP `DropManager + DropDTO` 螺旋自发现机制：当遇到未收录构建且地图上出现首个地面掉落时，自动避开重度 DMA 拥塞（`evaluate_dma_pressure < 2`），从 `world_manager_slot` 历史相对偏移附近（`-47KB` 热区）向外逐层扫描 `.data` 段（总预算上限 `1.5s`，空图零扫描），通过 `Il2CppClass -> static_fields`（兼容直连 `aliased_owners` 与 `parent+184` `identity_slot` 及偏移漂移 `manager_ptr_offset/dict_ptr_offset`）定位字典并用实机场景掉落对象 ID 交叉核验 `DropManager`、`DropDTO` 与 `decode_drop_identity`（首帧即可返回真实 `item_id` / 金币 `amount` 且 `identity_valid=True`）；
  - **跨重启动/多机共享持久化**：自发现成功后在后台通过 Schema 2 严格校验并原子写入 `%APPDATA%\温柔冒险\offset_bundle.json`（及当前实例 `MAPLE_APP_DATA_DIR`），后续重启或多控机启动可直接复用，彻底免疫未来游戏客户端热更新导致的拾取失效。

---

## v2.4.2 (2026-12-08)

### 2.4.2 紧急热修：挂绳启动/恢复自动化时自由台子模式 `unhashable type: 'dict'` 导致 `executor fault` 卡死 `potion_monitor`
- **正式版本号统一升级为 `2.4.2`**（完整包含 `2.4.1` 全部功能与修复）。
- **P0 修复自由台子模式在挂绳态崩溃 `TypeError: unhashable type: 'dict'`**（[dev_modules/platform_mode_geometry.py](dev_modules/platform_mode_geometry.py)）：
  - **根因**：开启「自由台子模式（`platform_mode_enabled=True`）」的角色在挂绳/空中启动或恢复自动化时，`find_logical_platform_for_player` 返回 `None`，`resolve_target_logical_platform` 兜底读取 `engine._work_platform`（实为字典 `{"anchor_segment": ..., "center_segment": ..., "component": [...]}`）并直接执行 `wp_seg in lp.segment_ids`，触发 `TypeError: unhashable type: 'dict'`；异常被主循环捕获进入 `state="fault" / reason="executor fault"`，界面长期停留在启动前最后一次动作 `导航: potion_monitor` 且持续刷屏 `release_all`；
  - **修复**：新增 `_is_hashable_seg_id()` 与 `_extract_work_platform_segment_ids()`，从字典/列表/对象安全提取 `anchor_segment`、`center_segment`、`component` 等可哈希段号，并对全模块所有 `in lp.segment_ids` 入口加装类型守卫，彻底根除挂绳态启动崩溃。

---

## v2.4.1 (2026-12-08)

### 2.4.1 会员远程商店防降级、自动加点 UI 识别修复、鞭尸与 DMA 拥塞根治、鳄鱼潭 2 爬绳与防瞬移过头、挂绳停滞脱困，以及方案 B Win11 远控反向代理与方案 D1 `kvm_fast` 高速直读合入
- **正式版本号统一升级为 `2.4.1`**（完整包含 `2.4.0` N100 KVM 子机绑定、`session-ef21f6f5` 方案 B 远控反向代理 + 方案 D1 `kvm_fast` 高速直读、以及全部实机异常根因修复）。
- **① 彻底修复有冒险岛会员仍降级跑回城卖物**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)）：
  - **修复 `_find_vip_safe_spot` 致命 `TypeError: 'int' object is not iterable`**：实机 `live_snap["map"]["footholds"]` 为立足点数量整数（如 `99`）而非列表，旧版直接 `list(99)` 抛错超过 2000 次，导致角色从未爬绳避怪、一直在怪堆原地开店遇险退出；现严格校验 `isinstance(..., (list, tuple))`、同时读取 `eng._graph.rope_nodes` / `eng._navigation.graph.ropes` 并跳过竖墙段，且在 `_cm_plan_hunt_route` 支持 `vip_safe_rope` 直连 `graph.path(..., target_rope=rid)` 主动爬绳避怪；
  - **开店前暂停打怪并加固 UI 轮询重试**：在怪图短暂空窗时若 550px 内有绳子优先先上绳；打开 VIP 商店前强制 `_set_engine_traveling(True)` 并安全释放战斗/移动键；`_try_open_vip_remote_shop` 升级为 2 轮轮询重试（记忆 `SubIconGroup` 会员图标偏移、关闭误触弹窗导致 `UIAlarm` 折叠时自动重新展开、`BtShop` 支持轮询与补点），仅在确认 `maple_pass_has_buy_cover=True`（真非会员）时才立即降级回城。
- **② 修复升级自动加点「未检测到能力值窗口 (UIStat)」与「未定位到技能 '+' 按钮」**（[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)、[dev_modules/auto_ap_sp_reader.py](dev_modules/auto_ap_sp_reader.py)、[dev_modules/auto_ap_sp_hook.py](dev_modules/auto_ap_sp_hook.py)）：
  - **修复 `scan_shop_ui_layout(include_nodes=True)` 丢失窗口名与对象指针**：输出节点补齐 `"w": n.get("window") or _window_name_from_path(n)` 与 `go_ptr`（免额外 DMA 读），并修复 `_read_unity_ui_text_from_go` 丢弃单位数剩余 AP/SP 文本（如 `"3"` / `"5"`）的问题；
  - **Prefab 克隆技能行中文实读 + 自动滚屏定位**：`find_stat_window_layout` 与 `find_skill_window_layout` 支持按 `path` 兜底识别窗口，支持对 `UISkill(Clone)` 内无 ID 的克隆技能行就近只读扫描 `UnityEngine.UI.Text` 匹配技能名（如「群体治愈」→ `2301002`），并在目标技能位于下方视口时自动点击 `scroll_next` 滚屏查找（最多 4 次）。
- **③ 根治新游戏构建下高频鞭尸与无效 DMA 重试卡顿**（[dev_modules/dma_congestion_shield_hook.py](dev_modules/dma_congestion_shield_hook.py)、[dev_modules/monster_skill_routing_hook.py](dev_modules/monster_skill_routing_hook.py)、[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)）：
  - **`MonsterDeathMarks` IL2CPP 结构化自动发现**：实机新版 `7739d6e0...` 更新了 63 位混淆类名导致原生硬编码 `PROFILES` 全部失配（`classes_verified=0`、`death_target_filtered=0` 并反复重试 2200+ 次组件遍历）；现新增严格只读 IL2CPP 字段表结构自发现（校验 `namespace==""`、混淆类名、实例大小与字段表声明类及尾部非静态 `k__BackingField` 的 `TYPE_I4` 血量 / `TYPE_BOOLEAN` 死亡标记偏移），经 `_class_matches` 二次核验后自动注册至 `PROFILES`，跨版本更新持续免鞭尸；
  - **技能路由与台子模式全链路接入死亡标记与真实垂直包络**：`monster_skill_routing_hook`（`_monsters_in_local_reach` / `_build_scoped_live` / `_pick_nearest_scoped_target` / `_routed_fb`）与 `platform_mode_hook`（`_cache_live_monsters` / `_has_live_monster_for_platform`）全面过滤 `_death_marks_for_frame` 尸体，并将写死的 `max_y=160` 替换为技能真实非对称 `(up_y, down_y)` 垂直范围，消除对尸体与打不到下层树枝怪的空放技能。
- **④ 彻底解决鳄鱼潭 2（`107000400`）14 号绳 / 5 号绳卡死、挂绳停滞脱困与防瞬移过头**（[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)、[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)、[ai_hub/fleet_supervisor.py](ai_hub/fleet_supervisor.py)）：
  - **修复 `_connected_walk_span` 单向 DFS 饥饿缺陷**：改为对称 BFS（上限 256 段），10px 微段 `seg 10` 可同时覆盖左侧 `seg 9 -> 882 -> 881` 与右侧连续地板；
  - **两阶段刹车直跳 + 抗 0–300ms USB 延迟保护**：窄微段（`<=42px`）禁用高速斜跳（并修复 `last_vx` 反向时误假定满速的缺陷），改由两阶段刹车直跳先释放方向键刹停再垂直起跳并持续按住 `up`（起跳前宽限延长至 `0.42s`、总窗口 `0.95s`，阻断邻接微段触发 `transition_source_changed` 误取消，并在高延迟重趋近时启用阻尼点按）；
  - **临近抓绳点自动屏蔽瞬移过头**：当后续航点 195px 内存在同层 `catch/climb` 绳索时自动抑制瞬移，杜绝牧师/法师在绳旁 14px 处瞬移 +168px 飞过头；
  - **挂绳无进展停滞修复**：`motion_stability_hook` 绳索停滞守卫不再被怪物目标频繁切换清零并保护脱困操作，`fleet_supervisor` 对 `online_stuck` 支持软恢复后再升级。
- **⑤ 方案 B（7 号中控机 Win11 远控反向代理）+ 方案 D1（`kvm_fast` 宿主机 `vmm.so` 高速批量/指针链直读）正式合入**（[dev_modules/kvm_fast_client.py](dev_modules/kvm_fast_client.py)、[dev_modules/rawtcp_dma_hook.py](dev_modules/rawtcp_dma_hook.py)、[dev_modules/http_guard.py](dev_modules/http_guard.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[control_panel/kvm_registry.py](control_panel/kvm_registry.py)、[启动中控远控模式_方案B.bat](启动中控远控模式_方案B.bat)、[installer/build_installer.py](installer/build_installer.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）：
  - 新增纯标准库 `kvm_fast` 二进制 RPC 客户端与 `rawtcp_dma_hook` 自动识别（支持 `kvmfast://<host>:<port>` 高速批量/指针链直读、免 `memmap.txt`）；`kvm_registry` 支持 `memrpc :8887` 实测探活与 `role="control"` 7 号中控机识别；
  - `http_guard` 新增可选 `allow_non_local=False`（默认严守原本地策略），`control_panel/server.py` 新增 `--allow-ips` CIDR 白名单与同源反向代理 `/inst/<inst_id>/...`、`/ai-hub/...`（含 SSE 流式转发与 HTML 根路径改写），Win11 浏览器单端口即可实时操作 7 号中控机上的全部子机与三层 AI 智控中心；
  - 新增并随安装包一同部署 [启动中控远控模式_方案B.bat](启动中控远控模式_方案B.bat)（优先使用安装包内置 `runtime\python.exe` 与独立开始菜单快捷方式）。

---

## v2.4.0 (2026-12-08)

### 2.4.0 N100 KVM 子机内置直连、左侧控制台一键绑定与多模 DMA 代理层正式合入
- **正式版本号统一升级为 `2.4.0`**（支持物理 FT601 DMA 卡与 N100 KVM 虚拟化子机双模共存、开箱即用）。
- **① 左侧控制台新建后直接选择、绑定并连接 N100 KVM 各子机**（[control_panel/kvm_registry.py](control_panel/kvm_registry.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 新增纯标准库 KVM 注册与探测模块 `control_panel/kvm_registry.py`：自动对接 `G:\N100_Setup\kvm_console\nodes.json`（及可选 `wenrou_nodes_manifest.json`、SSH 宿主机只读子机扫描），严格脱敏不暴露任何远程画面密码；
  - 左侧控制台「+ 新建」后，在左侧配置区顶部直接提供 **「N100 KVM 子机直连绑定」** 下拉列表与 **「绑定子机 / 绑定并连接 / 管理/扫描」** 按钮：选中子机后一键自动写入 `dma_backend=rawtcp`、`rawtcp://<host>:<dma_port>`、按子机内存（4G/6G/8G 等）自动生成的 QEMU q35 纯 ASCII `memmap` 路径、`device_mode=kmbox_net`、`kmbox_ip/port/mac`、防端口冲突的独立 `monitor_port` 与 `hotkey_monitor_enabled=false`；
  - 新增「N100 KVM 子机直连与一键绑定中心」弹窗（`#kvmModal`）：支持并发探测各子机 `DMA / HID / QMP / Sunshine` 在线状态与延迟、防重复绑定校验、单机「新建并连接」、一键「导入全部未绑子机」以及直接拉起 N100 远程客户端画面 / RDP。
- **② 正式合入已联调通过的 MemProcFS v4-ABI 多模 DMA 代理层 6 件套**（[modules/vendor/dma/](modules/vendor/dma/)）：
  - 内置 `vmm.dll`（32 KB 环境变量优先转发层）、`vmm_real.dll`（原版 MemProcFS v4）、`leechcore.dll`（v5.19.5，兼容 FTD3XX 物理卡与 RawTCP）、`leechcore_device_rawtcp.dll`、`vmm_shim.ini`（默认 `enabled=0`，保证既有物理 FT601 DMA 卡零变动透传）；绑定 N100 KVM 子机后无需再手工拷贝任何 DLL 或手写 memmap 文件，点击「绑定并连接」即可直连。

---

## v2.3.4 (2026-12-08)

### 2.3.4 装备计数归真、AI 智控多机台切换查看与 60 线/组队防误换线修复（含 2.3.3 测谎守卫热修）
- **正式版本号统一升级为 `2.3.4`**（包含 `2.3.3` 测谎守卫 `challenge` 字典恒真 P0 修复）。
- **① 修复背包装备数量被误读成多个/几百个**（[dev_modules/party_inventory_reader.py](dev_modules/party_inventory_reader.py)）：
  - 根因：装备页（Tab 0 `GW_ItemSlotEquip`）、装扮装备（`1_000_000 <= item_id < 2_000_000`）与宠物（`5_000_000 <= item_id < 5_010_000`）均属不可堆叠子类，其 `+0x30` 偏移存放的是可升级次数（如 7/10）或防御/属性字段而非堆叠数量；
  - 新增 `_is_non_stackable_slot()` 与 `_resolve_slot_qty()`，批量读与逐槽回退读双路径统一将装备/装扮装备/宠物数量固定为 `1`，同时完整保留消耗/其他/特殊堆叠道具的真实数量。
- **② 修复 AI 智控中心 05 区只能看首台角色、后两台无法切换查看**（[ai_hub/ui/index.html](ai_hub/ui/index.html)、[ai_hub/ui/app.js](ai_hub/ui/app.js)、[ai_hub/ui/style.css](ai_hub/ui/style.css)）：
  - 上方多机摘要卡片（`#fleet-kpi-strip`）现支持直接点击任意机台（如 `法师 (rig-1)`、`血花 (rig-3)`、`被控机 #2 龙骑 (rig-2)`），立即高亮当前查看卡片并将下方 6 张遥测明细卡切换为该机台的地图/频道、职业/等级、主攻技能包络、背包补给与瞬时/累计经验效率；
  - 05 区标题栏新增 `当前查看：机台` 徽章与 `仅看当前机台审计` 筛选开关，审计表动作列新增直观中文释义（如 `维持挂机`、`换线至 53 线`）。
- **③ 根治 05 区审计流持续出现 `channel.switch {"channel": 13}` 的三重叠加缺陷**（[ai_hub/map_stats.py](ai_hub/map_stats.py)、[ai_hub/runtime_bridge.py](ai_hub/runtime_bridge.py)、[ai_hub/orchestrator.py](ai_hub/orchestrator.py)、[ai_hub/macro_features.py](ai_hub/macro_features.py)、[ai_hub/passive_collector.py](ai_hub/passive_collector.py)、[control_panel/server.py](control_panel/server.py)）：
  - **60 线频道适配**：`pick_clean_channel` 原先写死 `max_channels=20`，导致 52 线取模回绕成 `(52 % 20) + 1 = 13` 线；现当前频道或避让频道超过 20 时自动扩展至 60 线（52 线 → 53 线）；
  - **识别同图组队协同（龙骑 + 血花牧师不再被当成多机碰撞）**：多控台零额外 DMA 缓存同步携带队伍成员摘要，被动采集生成脱敏 `party_hash` 与规范化 `job`；`detect_fleet_collisions` 自动将同队成员或牧师+输出双开归类为 `party_co_hunting`（组队协同），不再触发 `same_map_channel_collisions` 强行生成全局 `channel.switch` 偏置，并为碰撞策略刷新增加 60s 最小冷却；
  - **稳态组队防误换线**：`macro_features.py` 将 1~2 名同图队友且经验未跌破 25% 时的 `channel.switch` 基础分降为 `-0.15`，仅在经验真实下跌 ≥ 25% 或 ≥ 3 名外人拥挤时才触发换线。

---

## v2.3.3 (2026-12-08)

### 2.3.3 紧急热修：测谎守卫对实机嵌套 `challenge` 字典恒真误判（解锁自动开窗识别 AP/SP、换线、跨图与卡键恢复）
- **正式版本号统一升级为 `2.3.3`**。
- **P0 修复 `anti_macro_release_guard` 与 `fleet_supervisor` 测谎字典恒真缺陷**（[dev_modules/anti_macro_release_guard.py](dev_modules/anti_macro_release_guard.py)、[ai_hub/fleet_supervisor.py](ai_hub/fleet_supervisor.py)）：
  - 实机 `/api/status["anti_macro"]["challenge"]` 在无测谎时始终返回非空嵌套字典 `{"present": false, "recognized": true, "challenge": false, ...}`；旧版直接写 `bool(am.get("challenge"))` 导致守卫全天候误判为“测谎活跃”，进而拦截自动开窗识别 AP/SP、自动加点、换线、跨图与卡键恢复；
  - 新增 `_am_flag_active()` 严格按布尔值或嵌套字典的 `present / challenge / notice / guide / alarm_active == True` 判定，彻底恢复所有正常模块运行同时保持真测谎期 100% 互斥保护。
- **自动开窗拦截原因可见化**（[dev_modules/auto_ap_sp_hook.py](dev_modules/auto_ap_sp_hook.py)、[dev_modules/auto_ap_sp_ui.py](dev_modules/auto_ap_sp_ui.py)）：
  - `scan_live_ui_windows` 返回 `auto_open_blocked_reason`，若真在测谎/换线/安全暂停期间被拦截，界面日志直接明示拦截原因而不再仅显示“未检测到”。

---

## v2.3.2 (2026-12-07)

### 2.3.2 多控台「一键全启并自动」、重复入口按钮去重、AI 智控中心职业技能错位与零 DMA 假遥测彻底修复
- **正式版本号统一升级为 `2.3.2`**（全仓版本标示、启动脚本、`X-AI-Hub`/`X-Offline-AI` 协议头、`WenRouMaoXian.iss` 与 7 道发布门禁全部同步）。
- **① 多控一工作台新增「一键全启并自动」按钮与接口**（[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 新增 `POST /api/instances/start-all-and-automate` 与顶栏按钮 `一键全启并自动`（`btnStartAllAutomate`）：按 FT601 槽位串行安全拉起所有未运行的被控机子进程（已运行实例自动跳过不重启），随后并行等待各机就绪并自动携桌面鉴权头调用 `/api/automation/toggle {"enabled": true}` 一键开启全部自动化打怪，完成后汇总展示每台成功/未就绪明细。
- **② 修复多控台「三层 AI 智控中心」与「打开 AI 智控中心」按钮重复显示 Bug**（[control_panel/panel.html](control_panel/panel.html)）：
  - 修复 `openAiHub220()` 与 `openOfflineAi201()` 在浏览器弹窗已成功打开的情况下依然无条件执行 `link.hidden = false` 的缺陷；现仅在浏览器拦截弹窗时才显现备用 `<a>` 链接，弹窗成功时保持隐藏不再出现重复按钮。
- **③ 修复 AI 智控中心 05 实时遥测 3 项失真问题**（[ai_hub/runtime_bridge.py](ai_hub/runtime_bridge.py)、[ai_hub/orchestrator.py](ai_hub/orchestrator.py)、[ai_hub/ui/index.html](ai_hub/ui/index.html)、[ai_hub/ui/app.js](ai_hub/ui/app.js)）：
  - **修复牧师/战士一直显示枪手「火焰喷射 (5211004)」**：`RuntimeBridge.observe_from_passive_snapshot()` 在识别到真实职业（如牧师 `cleric`）时新增 `_sync_job_and_default_skill()` 同步更新默认主攻技能包络（牧师显示 `群体治愈 (2301002)` 而非初始化的枪手技能），并区分标注 `[实读]` 与 `[职业默认·零DMA未读技能表]`；
  - **根治零 DMA 被动模式下假「8 / 24 空位」与假「弹药: 85% | 药水: 90%」泄露**：`RuntimeBridge.status()` 在实机模式下不再透出沙盒初始化默认值，并同步输出 `last_observation` 与 `bag_available`/`ammo_available`/`potion_available` 标志，前端无采集时如实显示 `未采集（零DMA被动）`；
  - **明确实机决策引擎标识**：实机模式 KPI 与顶栏直接标明 `实机 4 动作宏观引擎 (live_macro_v1)`，将离线 V6 权重版本降为副注（仅沙盒），避免误以为旧版 V6 权重仍在控制实机。
- **④ 明确区隔 01 区「异常触发 AI 策略」与 03B 区「顶层多机运维守护」**（[ai_hub/ui/index.html](ai_hub/ui/index.html)、[ai_hub/ui/app.js](ai_hub/ui/app.js)）：
  - 将 01 区 `api_periodic_watchdog` 显示文案重命名为 `异常触发 AI 策略`（保持接口枚举名向后兼容），明确 01 区专管在线打怪时的单步宏观策略（换线/卖物/跨图/测谎暂停），03B 区独立专管多机基础设施运维守护（掉线重连/远控拉起游戏/死后跑回/卡死报 Bug）。
- **⑤ 修复龙牧定点挂机 `online_stuck` 误报、日志 `bootstrap` Token 脱敏与被动采集 `map_id=0` 缺陷**（[ai_hub/fleet_supervisor.py](ai_hub/fleet_supervisor.py)、[ai_hub/passive_collector.py](ai_hub/passive_collector.py)）：
  - 修复实例重启/端口切换/经验计数归零（`cur_xp < anchor_xp`）或首帧经验统计 `None -> 正数` 被误判为“零经验卡死”的问题；补齐 `experience_in_level`、`levels_gained`、`mesos_change` 多信号进展校验与定点长按无统计保护；当巡检间隔 `interval_s >= stuck_threshold_s` 时要求连续 2 次无进展再上报，避免单次长间隔误触发；
  - 对上报日志尾部脱敏 `bootstrap=***` 并过滤例行 303/200 刷新噪音，同时在上报现场补齐真实经验统计字段；
  - 修复 `PassiveSnapshotCollector` 漏读 `live.map.map_id` 导致实机快照长期记为 `map_id=0` 的问题。
- **⑥ 彻底修复「升级自动加点（AP/SP）」反复开窗与循环引用崩溃**（[dev_modules/auto_ap_sp_hook.py](dev_modules/auto_ap_sp_hook.py)、[dev_modules/auto_ap_sp_ui.py](dev_modules/auto_ap_sp_ui.py)）：
  - **根治 `ValueError: Circular reference detected`**：修复 `POST /api/auto-ap-sp/scan-ui` 原地将 `ctrl.snapshot()`（内含 `self._last_ui_scan`）塞回 `scan_live_ui_windows()` 同一返回字典对象导致的循环引用崩溃，避免点击一次「自动开窗识别 AP/SP」后连带让所有 `/api/auto-ap-sp/state` 与 `/api/auto-ap-sp/config` 永久报错；
  - **彻底阻断 4 秒死循环反复开窗**：为 `run_allocation_cycle` 补齐连续零分配失败计数与 30s 退避、连续 2 次未成功自动清空本级待分配队列并暂停重试（直至下次升级/保存配置/手动点分配），并在 DMA 确认剩余点数为 0 或关闭总开关时立即清零待分配计数；
  - 修复 `_allocate_ap_phase` 未识别到能力窗提前返回时漏关 `S` 窗，以及 `scan_live_ui_windows` 并发重入和盲目二次按键导致反向把窗口按开的问题；前端按钮补齐忙碌锁定与错误回显。

---

## v2.3.1 (2026-12-07)

### 2.3.1 测谎释放互斥守卫与防串口洪泛加固、顶层总控宿主机重启保护、最新离线 AI / 三层 AI 智控全量合包
- **正式版本号统一升级为 `2.3.1`**（全仓版本标示、启动脚本、`X-AI-Hub`/`X-Offline-AI` 协议头、`WenRouMaoXian.iss` 与 7 道发布门禁全部同步）。
- **① 测谎鼠标轨迹释放互斥守卫与全钩子统一接入**（[dev_modules/anti_macro_release_guard.py](dev_modules/anti_macro_release_guard.py)、[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)、[dev_modules/channel_manager_hook.py](dev_modules/channel_manager_hook.py)、[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/auto_ap_sp_hook.py](dev_modules/auto_ap_sp_hook.py)、[app.py](app.py)）：
  - 新增 `anti_macro_release_guard`（已正式注册至 `app.py` 第 25 个钩子并纳入 `--selfcheck` 校验）：在测谎活跃态及离开后 **2.0s 宽限期**（覆盖 `guide → follow` 约 445ms `present=False` 空窗）内，将 `AutomationEngine._release_all_locked` 替换为仅发键盘 `key_up()`，彻底杜绝全局 `kmbox.release_all()` 打断测谎鼠标序列；
  - 额外加固两项实查隐患：(a) 增加单次释放去重标志 `_wm_am_kb_released`，防止 `_channel_mgr_cycle` 在测谎期间每帧重复向 ESP32-S3 串口灌入多余方向键 `key_up` 包；(b) 补齐 `auto_ap_sp_hook` 的 `_is_safe_to_allocate` / `_is_safe_to_peek_window` 接入同一守卫与 2.0s 宽限期，并统一 `sys.modules` 别名防双实例导入拆分状态。
- **② 顶层多机运维总控防误杀与日志去噪升级**（[ai_hub/fleet_supervisor.py](ai_hub/fleet_supervisor.py)）：
  - 新增 `host_lifecycle` 420s 保护窗与只读内存预检 `GET /api/host-lifecycle/status`，彻底杜绝被控机重启/拉起启动器期间误杀本机控制端实例；
  - 精准识别 `DMA is connected` 但远端无 `Maplestory_Classic.exe`（`dma_connected_no_game`）场景：不再无效重启本机 Python 进程，有启动器配置时自动下发 `/api/host-lifecycle/launch-launcher`，无配置时直接精准上报；自动过滤例行 `GET /api/... 200` 日志噪音。
- **③ 完整打包最新离线 AI（`ai_offline`）+ 三层 AI 智控中心（`ai_hub`，含本机 `agy_cli / Gemini 4 Hydrogen`、零 DMA 被动快照与 75s 滑动瞬时 XP 窗口、DSH 自动 Bug 上报闭环）**。

---

## v2.3.0 (2026-12-07)

### 2.3.0 被控机重启全链路自动拉起启动器、三层 AI 智控多机协同与 Gemini 4 顶层总控、经验检测通用兜底、未分配技能点识别与无打断自动开窗、鳄鱼潭2爬绳与选绳修复、地图权重生效修复
- **正式版本号统一升级为 `2.3.0`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)、[ai_hub/orchestrator.py](ai_hub/orchestrator.py)）。
- **① 被控机远程重启 → 自动拉起 `mxdlauncher` → 进游戏自动登录 → 接续挂机全链路打通**（[dev_modules/host_lifecycle_helper.py](dev_modules/host_lifecycle_helper.py)、[dev_modules/crash_recovery_hook.py](dev_modules/crash_recovery_hook.py)、[dev_modules/crash_recovery_ui.py](dev_modules/crash_recovery_ui.py)）：
  - 新增纯只读 DMA + KMBox/ESP32 HID 全链路重启与启动器拉起状态机（`Win+R` 紧凑纯 ASCII `<=255` 字符命令，优先匹配 `mxd*er.exe` / `lau*er.exe` / `*cher.exe`，不依赖游戏版本或固定绝对路径）；
  - 新增 `_recycle_core_and_kmbox` 在被控机重启回联后自动安全重置 `CoreSupervisor` 与 ESP32-S3 KMBox 串口，根治重启后 `vmm.dll` 异常与串口响应超时；拉起启动器后自动等待 `Launcher.dat` 界面并限时扫描定位，无人工干预直达登录与自动恢复挂机。
- **② 三层 AI 智控中心全面升级：本机 `Gemini 4 Hydrogen` 顶层总控 + 多实例同时勾选 3+ 台协同执行**（[ai_hub/providers.py](ai_hub/providers.py)、[ai_hub/fleet_supervisor.py](ai_hub/fleet_supervisor.py)、[ai_hub/dsh_feedback.py](ai_hub/dsh_feedback.py)、[ai_hub/orchestrator.py](ai_hub/orchestrator.py)、[ai_hub/runtime_bridge.py](ai_hub/runtime_bridge.py)、[ai_hub/server.py](ai_hub/server.py)、[ai_hub/ui/index.html](ai_hub/ui/index.html)、[ai_hub/ui/app.js](ai_hub/ui/app.js)）：
  - 完整合入本机 `agy_cli` Provider（直连官方 `agy -p --model gemini-4-hydrogen`）、DSH Bug 反馈客户端与 `03B / 顶层多机全自动运维总控（FleetSupervisor）`（每 30s 只读零额外 DMA 缓存快照，自动重连、死亡自动跑回原挂机图恢复打怪、卡死自动拉日志并交由 Gemini 初判上报）；
  - 升级支持在 AI 智控中心同时勾选 **3 台及以上多开实例并发执行**，并新增 `_refresh_selected_endpoints_from_panel()` 在实例重启换端口后自动向多控台刷新最新 `open_url` 与 Token。
- **③ 修复游戏更新偏移后经验检测长期停留在 `waiting` 失效问题**（[dev_modules/offset_bundle_builder.py](dev_modules/offset_bundle_builder.py)）：
  - 新增跨构建通用的只读 `CharacterRecord` 回退读取钩子（经 `world["monster"]["manager"] -> +0x10` 双读 96 字节防撕裂校验，直接解析角色 ID、等级、当前经验与金币），即使新客户端更新了混淆 HUD 类名导致原生 `CHARACTER_PROGRESS_LAYOUTS` 失配，每小时经验、升级与金币统计依然持续生效。
- **④ 修复未分配技能点（SP）识别失败 + 识别键位/属性点/技能点前无打断自动开关对应窗口**（[dev_modules/dma_read_utils.py](dev_modules/dma_read_utils.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)、[dev_modules/auto_ap_sp_reader.py](dev_modules/auto_ap_sp_reader.py)、[dev_modules/auto_ap_sp_hook.py](dev_modules/auto_ap_sp_hook.py)、[dev_modules/auto_ap_sp_ui.py](dev_modules/auto_ap_sp_ui.py)、[dev_modules/skill_range_hook.py](dev_modules/skill_range_hook.py)）：
  - 修复 `auto_ap_sp_hook` 未挂接 `AppState.__init__` 导致 HTTP `503 app_not_ready`、`app.direct_store` 误取 `app.dma_store`、缺失 `open_store_read_context` 以及 `ui_layout_dma_reader` 的 `all_nodes` 遗漏 `go_ptr` 等一整条静默断链；
  - 放宽血蓝 Buff 交叉校验容差，并新增 `extract_unassigned_points_from_ui_nodes` 直接只读解析打开态 `UIStat(Clone)` / `UISkill(Clone)` 的 `UnityEngine.UI.Text` 剩余 AP/SP 数值；
  - 识别键位（`\` `UIKeyConfig`）、属性点（`S` `UIStat`）、技能点（`K` `UISkill`）前若检测到对应窗口未开启，自动无打断轻按快捷键短暂开窗读取后立即关闭（全程**不暂停打怪、不松开战斗按键**，测谎/安全暂停期间自动跳过）。
- **⑤ 修复鳄鱼潭 2（`107000400`）爬绳失败与前往猴子沼泽地 1（`107000401`）选错绳问题**（[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)、[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)）：
  - 新增 `_connected_walk_span` 合并 6–14px 连续碎地板微段，并新增窄地板悬空绳直跳保护，彻底根治鳄鱼潭 2 等起伏碎地板在绳底反复 `prehold` 滑出接缝却 0 次起跳的死循环；
  - 明确将鳄鱼潭 2（`107000400`）前往猴子沼泽地 1（`107000401`）传送门 `in00` 绑定至**左上角第二条绳子（5 号绳 `x=-1307`，严格排除最左 4 号绳 `x=-1392`）**，并将绳顶目标点上推至 `rtop - 14px` 与补齐 `motion_state=3` 停滞检测。
- **⑥ 修复地图权重模式（地图涂鸦加权）未生效问题**（[dev_modules/map_weight_hook.py](dev_modules/map_weight_hook.py)、[dev_modules/map_weight_ui.py](dev_modules/map_weight_ui.py)）：
  - 修复前后端仅读取 `live.map.id` 而漏读 `live.map.map_id` 导致涂鸦与打分读不到当前地图 ID 的缺陷；
  - 解除全图打怪 `free_platform` 自由台子模式下被当前未涂鸦台子过滤掉其他台子涂鸦怪的限制，高权重涂鸦区胜出时自动交接自由台子锁定并显著强化涂鸦区跨台牵引权重（框选/定点模式仍 100% 严守原边界不越界）。

---

## v2.2.2 (2026-12-06)

### 2.2.2 背包卖物 GUI 实时刷新修复、地铁一号线 2 区瞬移与底层脱困优化、按怪物指定技能智能路由
- **正式版本号统一升级为 `2.2.2`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）。
- **① 彻底修复背包卖东西 GUI 挂机数小时不更新**（[dev_modules/party_inventory_hook.py](dev_modules/party_inventory_hook.py)、[dev_modules/party_inventory_ui.py](dev_modules/party_inventory_ui.py)、[dev_modules/cross_map_ui.py](dev_modules/cross_map_ui.py)、[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)）：
  - 修复底层 MemProcFS `-norefresh` 模式下背包读取长期传 `fresh=False` 命中陈旧物理页缓存的问题：背包快照统一使用 `fresh=True (VMMDLL_FLAG_NOCACHE)` + `low_priority=True`；
  - 修复 `snapshot()` 对前端主动请求忽略缓存过期时间的死锁（新增 `ACTIVE_INV_CACHE_TTL_SEC = 4.0s` 与 `&fresh=1`/`&force=1` 强刷参数），并修复 DMA 退避复用旧快照时误刷新 `_last_inv_read_ts` 及瞬态读失败清空界面的问题；
  - 背包卖物卡片新增打开态每 8 秒自动同步、卖店完成后自动刷新、时间戳显示（`更新于 HH:MM:SS`）与立即卖垃圾失败错误提示。
- **② 地铁一号线<第2地区>（`103000103`）瞬移与最低台子滞留专项优化**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)、[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)）：
  - 修复全局瞬移自杀 Bug：`tp_unconfirmed_streak` 此前未设最小确认等待下限，导致每次瞬移后在 2 帧（~40ms）内误判未生效并强制封锁瞬移 2 秒；现加入 `TELEPORT_CONFIRM_MIN_WAIT_S = 0.22s` 与新脉冲追踪，彻底释放瞬移流畅度；
  - 为 `103000103` 及地铁 1/2 号线同系列地图补齐原生仅对 `103000105` 开放的垂直上下瞬移（基于合并 `LogicalPlatform` 消除 45–90px 拼缝死区，支持从最低铁轨 `y=323` 任意位置直接向上 125px 瞬移至主站台 `y=198`，并在车厢层 `y=73/13/-47/-107` 间自由上下瞬移）与安全下跳对齐，水平瞬移门槛放宽至 `110px`；
  - 打破最低台子 `y=323` 重力井：瞬移开启时将头顶主站台 `y=198`（`|dx|<=560px`）怪物纳入同级选怪，自由台子模式下底层超远单怪（`>560px`）不再锁死全图底层。
- **③ 怪物设置页新增「按怪物指定技能（群攻/单体智能路由）」开关与规则配置**（[dev_modules/monster_skill_routing_hook.py](dev_modules/monster_skill_routing_hook.py)、[dev_modules/monster_skill_routing_ui.py](dev_modules/monster_skill_routing_ui.py)、[dev_modules/skill_range_hook.py](dev_modules/skill_range_hook.py)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)）：
  - 在「怪物设置」页新增独立卡片与总开关，支持对每种怪物指定 `默认 / 优先群攻 / 仅用单体 / 指定专属键`，内置「牧师·猴子沼泽3预设（僵尸猴群攻 / 青蛇·猴子单体）」与「牧师·地铁1号线2区预设（小/大幽灵群攻 / 蝙蝠单体）」一键套用；
  - 混合怪群动态决策：非不死/单体怪绝不计入群攻人数阈值；当单体怪数量占优或落单时自动临时屏蔽群攻模式、切单体键并精准锁定单体怪清场，不死系占优或达标时优先群攻，彻底解决牧师屏蔽青蛇/蝙蝠后卡刷怪或误放治愈术打不死的问题；已通过猴子沼泽地 3（`107000403`）与地铁一号线第 2 地区（`103000103`）真实地图算例验证；
  - 爬绳防误放与全图优先群攻跨层选怪修复：在 `motion_state=14..17`/挂绳/爬绳期间全面拦截前后群攻/主攻施法，彻底消除爬绳中途误按治愈术松开上键卡绳问题；重构全图 `densest_cluster` 选怪权重，消除底层同层硬优先（`off_home_floor` 压倒怪堆人数）导致的底层滞留，优先直奔上层密集不死系怪堆（同时防止单体怪堆积卡刷）。
- **④ 猴子沼泽地 1/2/3（`107000401 / 107000402 / 107000403`）台子模式专项防掉落与上台瞬移回心优化**（[dev_modules/platform_mode_geometry.py](dev_modules/platform_mode_geometry.py)、[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)、[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - 针对悬空树枝台子绳顶贴边（距悬崖仅 11–64px）与击退易跌落底层的问题，收紧自由/框选台子模式活动边界距双侧悬崖至 `88px`（窄台按 28% 宽度自适应），落台危险区放宽至 `115px` 并直指台子中心；
  - 爬绳上台、跨台切换或被怪击退至悬崖 `58px` 边缘时立即暂停边缘出手、进入回心状态，并在 `_teleport_transfer` 最高优先级触发**向台子中心方向瞬移**（严格校验落点距两侧悬崖 `>=42px` 且更靠近中心，绝不瞬过头掉台）。
- **⑤ 地图标记权重（地图涂鸦深浅加权热力图，仅全图/框选打怪生效）**（[dev_modules/map_weight_hook.py](dev_modules/map_weight_hook.py)、[dev_modules/map_weight_ui.py](dev_modules/map_weight_ui.py)、[dev_modules/skill_range_hook.py](dev_modules/skill_range_hook.py)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)）：
  - 在「地图」页顶部新增地图标记权重工具栏（启用开关、涂鸦加权、橡皮擦、完成涂鸦、笔刷大小、权重强度、清空本图涂鸦），并在地图底图下方叠加独立热力图画布 `#wmMapWeightCanvas`（`z-index: 0`，不遮挡平台/绳索/角色/怪物/框选框）；按住左键拖动或停留涂鸦，停留越久/反复涂抹区域底色由金黄渐深至橙红/深酒红，按地图 ID 稀疏网格持久化保存；
  - **严格作用域隔离**：仅在**全图打怪**与**框选打怪**的选怪寻路打分中生效，且仅对当前有活怪的涂鸦区加权（无怪的空涂鸦区绝不拉人）；严格不改动框选模式的边界判定/回框/速攻等底层逻辑（框外涂满最高权重也绝不越界），并在定点、龙牧、跟随、扫图、录路、路灯、跨图切图等模式下 100% 透传跳过。
- **⑥ 跨图爬绳传送门打通（鳄鱼潭2 `107000400` → 猴子沼泽地1 `107000401` 等全图 18 处绳顶/绳底 `pt=3` 传送门）**（[dev_modules/world_map_router.py](dev_modules/world_map_router.py)、[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)）：
  - 在 `world_map_router` 透传 `portal_type (pt)` 并在 `cross_map_travel_hook` 新增 `detect_rope_portal_target` 与 `_plan_hunt_route` 绳梯传送门路由：针对位于绳索顶部/底部且 96px 内无立足点的传送门（如鳄鱼潭 2 左上第二根 5 号绳顶部 `in00 (-1305,-1004) pt=3`），直接调用 `graph.path(..., target_rope=5)` 完整规划上台→抓绳→持续按上爬入传送门判定区；
  - 跨图期间自动放行残留的传送门防误触拦截（`_portal_blocked_up_key`），且爬绳途中不再提前发送裸 `up` 点按或左右停滞探针导致掉绳。
- **⑦ 升级自动加属性点（AP）与自动加技能点（SP）（按当前角色独立配置）**（[dev_modules/auto_ap_sp_reader.py](dev_modules/auto_ap_sp_reader.py)、[dev_modules/auto_ap_sp_planner.py](dev_modules/auto_ap_sp_planner.py)、[dev_modules/auto_ap_sp_hook.py](dev_modules/auto_ap_sp_hook.py)、[dev_modules/auto_ap_sp_ui.py](dev_modules/auto_ap_sp_ui.py)、[dev_modules/skill_range_hook.py](dev_modules/skill_range_hook.py)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)）：
  - 在「设备与键位」页新增按当前角色独立保存的「升级自动加点」卡片，100% 只读 DMA 读取角色等级/职业/已学技能（`CharacterData+0x50`）与 `CharacterRecord` 属性/AP/SP（实时与血蓝条交叉校验）+ KMBox 闭环点击；
  - **属性点（AP）全等级持续自动加**：支持单属性全加、固定比例（如 `4智1运`）、副属性加到上限转主属性与官方自动分配及各职业一键预设，不受技能是否满级限制；
  - **技能点（SP）满级自动留点**：按当前角色指定技能顺序与目标等级自动分配并逐点 DMA 确认升级，指定技能全部满级后剩余技能点严格保留不乱加，且避开测谎/低血量/掉线重连/跨图/切线并保留喝药保护。
- **⑧ 切频道可靠性全面修复与家用 Wi-Fi 断网「网络连接中断」弹窗每 2 分钟自动点确认守护**（[dev_modules/channel_manager_hook.py](dev_modules/channel_manager_hook.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)、[dev_modules/network_disconnect_guard.py](dev_modules/network_disconnect_guard.py)、[dev_modules/reconnect_click_fix_hook.py](dev_modules/reconnect_click_fix_hook.py)、[dev_modules/crash_recovery_ui.py](dev_modules/crash_recovery_ui.py)）：
  - **切频道全面加固**：实机点击全面切换为 `dma_closed_loop_click` 实时光标准闭环（含失焦自动唤醒与指针增益自学习），彻底解决开环盲点错过 `68×22px` 频道格子与 `BtChange` 的问题；新增已开 `UIChannelShift(Clone)` 复用、多弹窗二次 `ESC` 兜底、`ButtonChannel` 重试、高频道（如 52 线）`ScrollView` 视口裁剪检测与自动滚屏定位、切线核验延长至 15s + 中途卡框双击重试 + 阻断弹窗识别与 `BtCancel` 干净收尾，并修复有怪时 OOC 撤退仅设标志却冻结引擎的死锁（改为自动寻路爬绳脱战）；
  - **Wi-Fi 断网弹窗每 2 分钟点确认守护**：同时覆盖登录页 `network_error`（`UILoginUtilDialog(Clone)` / `UILoginNotice(Clone)`）与游戏内未被原生重连器识别的 `UIUtilDialog(Clone)` / `UILoginUtilDialog(Clone)` 断网提示框（只读 DMA 扫描 + `UnityEngine.UI.Text` 文本识别 + 角色/怪物冻结交叉验证防误点）；首次弹窗即时确认，若断网未恢复则严格每隔 **120 秒（2 分钟，可在「掉线重连」页调整 30–600s）** 点击一次确认并无限持续重试（彻底避免原生 1.2s 狂点 30 次后卡死 `login_stalled`），网络恢复并重新进图后自动复位。
- **⑨ 彻底修复 MemSight 扫描偏移重启/升级后丢失问题**（[modules/offset_profiles.json](modules/offset_profiles.json)、[dev_modules/offset_bundle_builder.py](dev_modules/offset_bundle_builder.py)、[dev_modules/memsight_bridge.py](dev_modules/memsight_bridge.py)、[memsight_core/profiles.py](memsight_core/profiles.py)、[dev_modules/multi_instance_hook.py](dev_modules/multi_instance_hook.py)、[control_panel/server.py](control_panel/server.py)、[dev_modules/party_inventory_hook.py](dev_modules/party_inventory_hook.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)、[dev_modules/shop_npc_registry.py](dev_modules/shop_npc_registry.py)）：
  - 根治 `bundled_builds_only: true` 静默丢弃用户新扫描构建（如新游戏构建 `7739d6e03fc7...`）：内置 `modules/offset_profiles.json`、`memsight_bridge.upsert_profile_document`、`memsight_core/profiles.py` 与多开同步全面解除 `bundled_builds_only` 限制，并为 `OffsetProfileStore.find_bundled` 增加对 AppData 用户实扫档案的回退查找；
  - 修复控制台 MemSight 子进程未注册 `FeatureImporter` 导致 `offset_bundle.json` 静默写盘失败的缺陷，扫描完成后同步写入安装目录 `modules/offset_bundle.json` 与持久化 `%APPDATA%\温柔冒险\offset_bundle.json`，并在返回结果中明确汇报 `bundle_synced` / `bundle_error` 与全部写盘路径；
  - 启动合并与跨升级持久化：`ensure_runtime_bundle_activated` 与多开 `_sync_bundled_offset_profiles` 启动时自动合并 `%APPDATA%\温柔冒险` 与内置偏移（优先保留更新的 `memsight_verified` 档案），确保后续重启、多开新建实例与覆盖安装 `Setup.exe` 升级均永久保留已扫偏移；同时补齐新构建下 `party_inventory_hook` / `ui_layout_dma_reader` / `shop_npc_registry` 对动态 `ui_manager_slot_rva` 的透传。
- **⑩ 修复全屏 1:1 校准机 `window_origin_hook_unavailable` 重连永久死锁，并补齐跨图/复活落盘日志、死亡复活自动回图与商店数量框防卡死**（[dev_modules/reconnect_click_fix_hook.py](dev_modules/reconnect_click_fix_hook.py)、[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)）：
  - **解除 `window_origin_hook_unavailable` + `identity_mapping` 永久死锁 `waiting_login_ui`**：在 `ReconnectDetector._execute_login_action` 增加窗口原点兜底，当全屏 1:1 校准机（`calibration_enabled=True` 且 `scale=1.0, offset=0.0, origin=(0,0)`）遇到 `SdoLogin.dll + 0x40A0` 未挂接导致 `window_origin_hook_unavailable` 等永久错误时立即以校准原点 `(0,0)` 放行点击（未校准机持续不可用满 5s 后亦自动兜底放行，不再永久卡死在「等待 DMA 识别游戏窗口原点」）；
  - **跨图/复活/卖物落盘日志与回图持久化**：关键跨图/复活/卖物事件实时写入实例目录 `cross_map.jsonl`（2 MiB 自动轮转），`return_map_id` 与死亡复活来源持久化至 `cross_map_state.json`（4 小时有效），重启后在城内/药店不再丢失回原挂机图目标；死亡触发自动复活回城后即使未开多图轮换（`rotation_enabled=false`）亦在落地 2s 后自动导航返回死亡前挂机图（新增 `revive_return_to_hunt_enabled` 默认开启）；
  - **根治药店卖物卡 `UIUtilDialogInput(Clone)` 数量确认框**：`ui_layout_dma_reader` 补全 `ButtonOk`/`ButtonCancel`/`ButtonNo` 等按钮名与弹窗矩形识别；`_confirm_sell_modal_if_open`、`_dismiss_blocking_ui_windows` 与 `_close_shop_dialog_with_retry` 改为**优先关闭盖在顶层的 `UIUtilDialog(Clone)`/`UIFadeYesNo(Clone)` 再处理 `UIUtilDialogInput(Clone)`**，若数量框连续 2 次确认仍不关闭则主动点击取消/ESC 防止整店卡死。

---

## v2.2.1 (2026-12-06)

### 2.2.1 测谎系统深度升级：Hess 结构驾驶员 + 比例导引法连续追踪、只读结构偏移自扫、多控台远程告警与 DMA 零让步
- **正式版本号统一升级为 `2.2.1`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）。
- **① 测谎远程告警接入多控一工作台（微信 / QQ / 邮件）**（[control_panel/alert_monitor.py](control_panel/alert_monitor.py)）：
  - 新增 `anti_macro_enabled`（默认开启）与 `anti_macro_cooldown_seconds`（默认 60s），实时解析 `/api/live` 中的 `anti_macro` 状态；
  - 检测到测谎挑战即时发送「测谎提醒」，若进入 `blocked`/`fault` 紧急态则立刻突破冷却发送「测谎急报」，结束后自动重置状态。
- **② 解除 DMA 拥塞护盾对测谎线程的 20ms 强制让步**（[dev_modules/dma_congestion_shield_hook.py](dev_modules/dma_congestion_shield_hook.py)）：
  - 将 `ANTI_MACRO_EXTREME_YIELD_S` 置为 `0.0`，测谎线程在任意 DMA 拥塞等级下均免除人为休眠让步，保障高频连续追随稳定。
- **③ 测谎追踪算法升级为 Hess 结构驾驶员模型 + 比例导引法（PN）+ 中心周围范围分布目标 + 连续微切片流**（[dev_modules/anti_macro_pilot_pursuit.py](dev_modules/anti_macro_pilot_pursuit.py)、[dev_modules/structural_pilot_hook.py](dev_modules/structural_pilot_hook.py)）：
  - 目标点改为图标安全判定环带内的二维 Ornstein-Uhlenbeck 平滑分布（不死锁圆心且软限幅防出圈）；
  - 采用比例导引法（`a_PN = N * V_c * lambda_dot * e_perp`）结合本机 6 参数 Hess 结构驾驶员动力学（中枢视觉延迟、超前均衡、本体感觉内部反馈环、神经肌肉执行器与低频有色残余噪声），以 12–17 ms（~60–83 Hz）重叠微切片连续驱动 KMBox 消除顿挫，并禁止在 `following` 追随中途热覆写 persona。
- **④ 测谎偏移只读结构自动扫描兜底**（[dev_modules/anti_macro_offset_scanner.py](dev_modules/anti_macro_offset_scanner.py)）：
  - 当客户端更新导致 `UIAntiMacroNonFinite(Clone)` 的硬编码字段偏移（`0xA0`/`0xE8`/`0x100`/`0x108`/`0x129`）失效时，自动只读扫描活跃控制器对象，按 `RectTransform` 几何、`List<Vector2>` 平滑轨迹与邻近 `index_state` 结构特征重新定位全部偏移并按 `(pid, class_ptr)` 缓存兜底。
- **⑤ 会员远程商店避怪保护与全流程卖货 4~6 倍提速**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/reconnect_click_fix_hook.py](dev_modules/reconnect_click_fix_hook.py)、[ai_hub/local_rules.py](ai_hub/local_rules.py)）：
  - 会员远程商店卖物前先检测站位安全（`on_rope` / 无怪安全平台）：若附近有怪，自动切入 `vip_shop_seeking_safe` 状态，优先寻路爬上最近安全绳子/梯子或离怪最远的无怪高台再开店（无安全点或 15s 超时自动降级回城卖），卖货中途若掉血或刷怪贴脸立刻关店保命；
  - `dma_closed_loop_click` 新增同屏相对直移快路径（免除每次点击甩回左上角 `mouse_home_move` + 长等待）；商店卖物复用背包快照、无弹窗快路径免扫全屏 UI 树、顶部静态行免冗余重扫与批量快速滚页，单件耗时由 ~2.5–4.5s 压缩至 ~0.35–0.75s。

---

## v2.2.0 (2026-12-06)

### 2.2.0 全套三层 AI 智控中心合入（顶层外部多厂商 API + 中层本地硬规则引擎与可实机增量训练 5 职业 V6 模型 + 底层温柔冒险实机闭环）
- **正式版本号统一升级为 `2.2.0`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；全量无卸载原地升级包 `温柔冒险-2.2.0-Setup.exe` 支持从 `2.1.1` 及任意旧版无缝升级，完整保留 `%APPDATA%\温柔冒险` 下的账号配置与激活状态。
- **① 顶层外部高智能 API 接入与本地持久化硬规则四模式**（[ai_hub/providers.py](ai_hub/providers.py)、[ai_hub/local_rules.py](ai_hub/local_rules.py)）：
  - 内置 OpenAI、DeepSeek、OpenRouter、硅基流动、通义千问、智谱、Moonshot、Gemini OpenAI 兼容、本地 Ollama/vLLM 与自定义共 10 种 OpenAI 兼容接口预设，API Key 脱敏落盘于 `%LOCALAPPDATA%\温柔冒险AI\v220\providers.json`（不进安装包与轨迹日志），支持一键连通性测试与超时/异常自动降级；
  - 所有外部 API 决策与策略指令必须受本地落盘规则（`rules.json` + `active_strategy_rules.json`）强约束，支持 **`local_only`（纯本地）**、**`api_full_takeover`（API 全接管）**、**`api_assist_strategy`（API 辅助策略）**、**`api_periodic_watchdog`（API 定期维护看门狗）** 四种模式；严禁跨大陆寻路、严禁误卖装备白名单、冷却门控及跨图/卖物忙碌态保护均在本地硬拦截，外部 API 无法绕过。
- **② 中层 5 职业 V6 纯标准库本地离线模型（含枪手）+ 实机数据持续微调闭环**（[ai_hub/v6_codec.py](ai_hub/v6_codec.py)、[ai_hub/local_model.py](ai_hub/local_model.py)、[ai_hub/trajectory_store.py](ai_hub/trajectory_store.py)、[ai_hub/local_trainer.py](ai_hub/local_trainer.py)、[ai_hub/model_registry.py](ai_hub/model_registry.py)）：
  - 内置经盲测验证的 5 职业 V6 权重（战士、弓箭手、冰雷、牧师、**新增枪手 `500/520/521/522`**，合计 `28,557 B`，纯 Python 标准库零 NumPy/PyTorch 依赖，单次推理 `< 1 ms`），直接消费实机读取的主攻技能包络（射程/方向/目标数/施法毫秒）并覆盖跨图升级 `map.travel` 与回城卖物 `town.sell`；
  - 新增**实机脱敏轨迹采集与延迟奖励回填**（自动剔除角色名/PID/API Key、按真实经验增量 ΔXP 与背包释放/卡点状态自动回填步进奖励，同时支持导出 `yg.export/1` 脱敏 JSONL）；
  - 新增**纯标准库本地增量训练器 + 评估门禁 + SHA-256 模型版本仓**：可直接基于本地实机轨迹在 CPU 上对任意职业（或全部 5 职业）做 Advantage-Weighted Listwise 策略微调（带父权重 L2 锚定防遗忘），经 float16 打包验证、体积门禁（单职 `<= 10 KB` / 5 职 `<= 50 KB`）、延迟与验证集非劣化门禁后原子热切生效，支持一键回滚任意历史版本或基线权重。
- **③ 底层温柔冒险实机运行时深度对齐与多控台懒加载集成**（[ai_hub/runtime_bridge.py](ai_hub/runtime_bridge.py)、[ai_hub/orchestrator.py](ai_hub/orchestrator.py)、[ai_hub/server.py](ai_hub/server.py)、[ai_hub/launcher.py](ai_hub/launcher.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 支持自动扫描多控台运行中实例与 `active-instance.json`，自动提取 `?bootstrap=<token>` 注入 `X-Authorization-Desktop`，完整对接 `/api/live`、`/api/skill-ranges`（正确解包 `.envelope`）、`/api/party-inventory/state?inv=1&passive=1`、`/api/cross-map/state`、`/api/cross-map/route-preview`、`/api/cross-map/travel`、`/api/cross-map/sell-now`、`/api/channel-manager/switch-now` 与 `/api/automation/toggle`；
  - 支持 `sandbox`（5 职业离线沙盒与故障注入）、`live_shadow`（实机只读观测+录制）与 `live_active`（实机受控执行）三态切换；多控台顶栏新增「三层 AI 智控中心」懒启动入口（`/api/ai-hub/launch`），退出多控台或点击「关闭全部程序」时自动优雅回收 sidecar 进程，同时 100% 保留原有 `ai_offline` 离线隔离工作台兼容性。

---

## v2.1.1 (2026-12-05)

### 2.1.1 P0 负权环 OOM 根治 + 全图库通用建图/瞬移/抓绳优化 + 死亡自动复活 + 回城卷轴秒传 + 会员远程商店/补镖 + 杂货店精准多 NPC 卖装
- **正式版本号统一升级为 `2.1.1`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；全量无卸载原地升级包 `温柔冒险-2.1.1-Setup.exe` 支持从任意旧版无缝升级，完整保留 `%APPDATA%\温柔冒险` 下的账号配置与激活状态，安装完成后自动弹出 `本次升级日志.txt`。
- **① P0 根治 `laoyou_navigation.shortest_route` 负权环 OOM 崩溃**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)）：
  - 为所有寻路入口统一替换安全最短路实现 `_wm_safe_shortest_route`，强制严格正边权（`step_seconds >= 1e-3` 与 `RopeKey` 最小爬绳下界）、队列弹出硬上限与无环回溯；彻底根除悬空绳索负权环导致的百 GiB 内存爆炸（实测天空之城 `y1-10` 峰值内存压降至 `1.1 MB / 123 ms`）。
- **② 全图库通用建图、抓绳与瞬移稳定性根治**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - 通用修复悬空绳索抛物线抓绳高度（修复蚂蚁洞 `105040302` 全部 12/12 传送门连通）、悬崖边/斜坡楼梯抓绳回退策略、`catch` 节点空 `landing_y` 崩溃、高台远距侧跳惩罚优先走 `rope_top`；
  - 修复主动水平瞬移在多层地图的反向拉扯（严格沿同层航点与所需方向瞬移，禁止跨层水平瞬移）；
  - 多实例路径诊断日志按 `HLM_INSTANCE_ID` 独立隔离（`path-diagnostics-<id>.jsonl`），消除多开 Windows 文件轮转锁冲突；
  - 修复旧版矩形战斗区配置导致“本图怪物一键勾选装备”返回 HTTP 400 的前端与后端兼容问题。
- **③ 跨图/满包实机全闭环增强与新功能**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)、[dev_modules/shop_npc_registry.py](dev_modules/shop_npc_registry.py)、[dev_modules/reconnect_click_fix_hook.py](dev_modules/reconnect_click_fix_hook.py)、[dev_modules/cross_map_ui.py](dev_modules/cross_map_ui.py)）：
  - **偏离路线即时重规划 + 死亡自动点击确定复活**：实机匹配 `UIRevive(Clone)/LayerButton/UIButtonYes2`，角色死亡复活回城或传送偏离原路线后自动重规划新路线直达目标，并将跨图离线自动治疗阈值由 `35%` 提升至 `50%`；
  - **回城卷轴优先秒传 + 展开背包通用定位 + 紧凑双击**：通用支持折叠/展开 4 页 96 格背包并优先按 Unity `item_id` 节点直定坐标；`dma_closed_loop_click` 紧凑双击改为直调 `_mouse_press(32ms)` + `35ms` 间隔，实机验证双击消耗 1 张 `2030000` 回城卷轴秒传城镇并自动关闭背包（切图重绑定等待窗最长 18s，杜绝误报降级）；
  - **冒险岛会员远程商店（可选优先、非会员自动关闭降级）+ 安全补镖检测**：通过只读 DMA 识别左侧 `UIAlarm` → `UIMaplePassDialog(Clone)` → `BtShop` 与 `Pass/Cover/BtBuy` 遮罩，非会员自动关闭弹窗并平滑降级为回城卷轴/跑图；商店内仅在真实检测到补镖按钮时执行补镖，杜绝误卖飞镖；
  - **杂货店精准多 NPC 寻路与防死循环**：严禁 `x=None` 静态 NPC 在门口盲按空格，严格校验 `map.map_id` 防止跨图串读旧 `scene_field`，按 `npc_id + 坐标桶` 精准排除非商店 NPC 并设置 60s 失败冷却；`snapshot()` 改为非阻塞轻锁缓存，消除长耗时 HID 动作期间 Web 轮询 15s 超时；同时将世界喇叭 `UIAvatarMegaphone(Clone)` 纳入非阻塞 HUD 白名单。
- **④ UI 架构归位整合、即时持久化落盘修复、中文物品搜索与卷轴全局锁定**（[dev_modules/cross_map_ui.py](dev_modules/cross_map_ui.py)、[dev_modules/party_inventory_ui.py](dev_modules/party_inventory_ui.py)、[dev_modules/party_inventory_reader.py](dev_modules/party_inventory_reader.py)、[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)）：
  - **修复物品移除刷新回弹 Bug**：所有添加、点击 `×` 移除、一键加白名单/卖出/丢弃、卷轴锁定与开关改动均通过串行保存队列立即 `POST /api/cross-map/config` 持久化落盘并以服务端回包同步前端（后端 `save_config` 同步刷新快照缓存、空列表 `[]` 精确清空落盘，刷新绝不回弹）；`party_inventory_ui` 同步加入轮询版本号防回滚守卫；
  - **右下角背包模块整合 + 3 套高易用筛选与卷轴保护**：将卖店/丢弃/白名单/卷轴锁定/回城卷轴/会员远程商店/补飞镖全部整合进右下角【队伍与背包 -> 背包管理】面板；新增「当前背包实时分页+关键字筛选一键配置」、「全物品库中文名/ID/分类检索接口 `GET /api/cross-map/item-search`」、以及最高优先级后端 `protect_all_scrolls`（默认 `True`，全面保护强化卷轴 `2040000..2049999`、回城卷轴 `2030000..2039999` 及名称含“卷轴”的物品）+ 一键锁定当前背包全部卷轴/装备按钮；
  - **地图模块深度联动整合**：将跨图自动前往、预览路线、多图轮换、当前地图 NPC 与商店、死亡自动复活归位到【地图】模块并直接联动世界地图选中项（点击大地图或目录即可一键跨图前往/预览/加入轮换），移除原臃肿混杂卡片。
- **⑤ 通用路径诊断与台子模式全链路根治（8 项高频通用 Bug 实机清零）**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)、[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)、[dev_modules/platform_mode_geometry.py](dev_modules/platform_mode_geometry.py)、[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)）：
  - **相邻绳索防乒乓死循环**：严禁 `exit` 下绳动作在空中按 `up` 误吸相邻绳索、`relay` 仅在目标绳窄 X 窗口内触发抓绳、触发 `connector_wrong_rope` 即刻排除失败边（2 次连败自动绕行绳顶/绳底）、修正短距 `rope_bottom` 权重使直接落地优于回弹 `relay`；
  - **空中误判在绳与自由下落重规划风暴根治**：`motion_state in (6, 7)` 强制返回 `on_rope=False` 杜绝空中触发假绳边坠落；无活动转换的空中自由下落态平稳暂停重规划，彻底清零 `aligned_x_wrong_layer` / `route_unavailable` / `route_cooldown`；
  - **台子模式绳子上下拉锯根治 + 垂直堆叠阶梯防误合并**：台子模式严格优先选取当前锁定台子上的怪物，自由台子切台前原子切换 `phase=switching_platform`（杜绝刚上绳就被 `climb-back` 拉回的上下拉锯）；禁止水平重叠加垂直错层的阶梯台座（如 `seg 98/99/100`）误合并进主地面并强制 `point_at_x` 吸附真实主地面精确 `y`；
  - **跨阶 `walk_off` 不可达剪枝 + 受击击退防误判卡死 + 传送门守护不打断水平行走**：合成与后处理双层校验 `drop_clear` 剔除穿阶 `walk_off` 边（清零 `platform_fall_unreachable`）；识别受击反推击退脉冲清零历史并抑制盲目 `c` 跳，空中/转换期禁止误触发水平瞬移；`portal_guard` 仅屏蔽 `up` 键，绝不打断 `left`/`right` 正常水平行走；
  - **台子模式打空气/小碎步、跨层拾取爬绳拉锯与前端误报根治**：严格解耦即时攻击 `_select_target`（仅返回射程包络内怪物）与追击 `_select_primary_target`（杜绝超射程打空气 + 小碎步）；跨层指定物品拾取（`selected item priority`）爬绳前原子移交 `switching_platform`、`centering` 期间屏蔽 `_run_selected_pickup` 杜绝每 100ms 刷屏 `release_all`；修复 `dynamic_mount` 空值减法异常；修复台子模式/龙骑光速/技能热键/顺序巡检保存时被旧 `report.json` 提示误报失败。
- **⑥ N100 KVM 虚拟化多开原生后端适配（`RawTCP + KMBox.NET UDP` 双模共存）**（[dev_modules/rawtcp_dma_hook.py](dev_modules/rawtcp_dma_hook.py)、[dev_modules/memsight_bridge.py](dev_modules/memsight_bridge.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 支持 `HLM_DMA_*` 环境变量隔离多开、仅针对 `dma.initialize` 线程放宽 IPC 超时至 45s、RawTCP 预检跳过物理 FT601、`monitor_port` 防御性兜底与多控台批量建点 `POST /api/instances/batch-rawtcp`（16 线程探测）。
- **⑦ 新增 32 项 v2.1.1 专项回归测试**（[tests/test_v211_live_fixes_and_shop_sell.py](tests/test_v211_live_fixes_and_shop_sell.py)、[tests/test_v211_ui_integration_and_scroll_lock.py](tests/test_v211_ui_integration_and_scroll_lock.py)、[tests/test_v211_nav_diagnostics_and_platform_mode.py](tests/test_v211_nav_diagnostics_and_platform_mode.py)、[tests/test_v211_rawtcp_kvm_support.py](tests/test_v211_rawtcp_kvm_support.py)），实机 `rig-1` 台子模式多次复测 0 打空气 / 0 绳子拉锯 / 0 导航事故，全量 7 道发布门禁（Gate 1: `346/346`）与 100% 只读 DMA 审计全部通过。

---

## v2.1.0 (2026-12-05)

### 2.1.0 彻底根治防掉台居中“小碎步” + 跨图自动寻路/多图轮换打怪 + 商店/杂货店 NPC 识别与回城卖垃圾 + 本图怪物一键勾选装备拾取
- **正式版本号统一升级为 `2.1.0`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；支持从 `1.9.0` ~ `2.0.5` 任意版本无卸载原地覆盖升级。
- **① 字节码级彻底根治 `platform-mode-center` 防掉台居中“小碎步”**（[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)）：
  - **终极根因定位**：通过反编译实机诊断与原生 `AutomationEngine._navigation_tick` 第 19004–19034 行发现：当 `return_kind == 'combat_region_return'` 且角色已在战斗区域内时，原生 `_navigation_tick` 第 19016 行**仅在目标字典带有 `"dragon_priest_return": True` 时才会调用 `_objective_arrived`**；否则会直接跳过 `_objective_arrived`，每 50ms 执行 `_clear_route() + _active_objective = None + _set_movement(set())`，导致 `key_down right` 按下 20ms 后立即被松开重规划，形成持续小碎步。
  - **根治修复**：为防掉台回台（`climb_back_target`）、防掉台居中（`center_target`）与登台防击退护盾（`landing-edge-guard`）目标统一设置 `"dragon_priest_return": True`，强制走入居中容差门控，方向键持续按住平滑直达台子中央，彻底消除小碎步。
- **② 地图商店 / 杂货店 NPC 识别注册表**（[dev_modules/shop_npc_registry.py](dev_modules/shop_npc_registry.py)）：
  - 基于内置完整地图数据（`world-map-data.json`、`client-map-data.json`）与实时只读 DMA 实体列表，自动识别并归类各城镇与野外地图中的杂货店、武器/防具商店及药水商人 NPC（内置全大陆 25+ 商店/杂货店地图索引与关键词分类），提供 `/api/cross_map/shops` 查询接口。
- **③ 同大陆自动传送门寻路前往指定地图 + 跨大陆明确阻断报错**（[dev_modules/world_map_router.py](dev_modules/world_map_router.py)）：
  - 基于 6,464 张地图、18 大陆/图集与完整传送门拓扑构建最短跳数 BFS 寻路器（例：`遗迹发掘地Ⅲ (101030103)` → `东部岩山Ⅴ (101030404)` 自动规划 10 跳精确传送门坐标；最近杂货店自动规划 7 跳直达 `勇士部落杂货店 (102000002)`）；
  - 若起点与终点属于不同大陆（如 `勇士部落 (金银岛)` → `天空之城 (神秘岛)`），立即拒绝并返回明确的中文跨大陆不可达提示（`跨大陆无法自动前往（金银岛 -> 神秘岛）`），绝不盲走。
- **④ 掉落物拾取怪物搜索接入“当前地图怪物”快选与一键勾选全装备**（[dev_modules/pickup_map_monster_ui.py](dev_modules/pickup_map_monster_ui.py)）：
  - 在指定拾取的怪物搜索区域自动同步当前地图怪物列表（与屏蔽攻击怪物同源识别），支持点击单个怪物直接检索其掉落，并新增**「一键勾选本图全部怪物掉落装备」**按钮（自动筛选 `category == '装备'` 与装备 ID 段，去重后一键勾选并保留已有勾选）。
- **⑤ 多地图轮换打怪 + 满包“丢弃 / 回城卖店”分流 + 装备栏卖店白名单保护**（[dev_modules/cross_map_travel_hook.py](dev_modules/cross_map_travel_hook.py)、[dev_modules/cross_map_ui.py](dev_modules/cross_map_ui.py)）：
  - 新增跨图轮换状态机与配置界面：支持添加多个目标练级地图并设定各图停留时长（如先在遗迹发掘地Ⅲ打一段时间，再自动跑图前往东部岩山Ⅴ继续打怪，循环轮换）；
  - 背包触发满包阈值时自动区分：**指定丢弃物品**（安全脱战原地丢弃）与**指定商店出售物品**（自动寻路回最近城镇杂货店/商店 NPC 处出售，卖完自动跑回练级点）；
  - 支持**装备栏不卖白名单（`sell_equip_keep_ids`）**，即使开启“出售未保护装备”或误加入出售列表，白名单内的装备也绝对不会被卖出或丢弃。
- **⑥ 新增 3 套 v2.1.0 专项自动化测试**（[tests/test_v210_world_router_and_npc.py](tests/test_v210_world_router_and_npc.py)、[tests/test_v210_cross_map_rotation_and_sell.py](tests/test_v210_cross_map_rotation_and_sell.py)、[tests/test_v210_map_monster_loot_and_ui.py](tests/test_v210_map_monster_loot_and_ui.py)）并更新 [tests/test_v203_platform_smooth_centering.py](tests/test_v203_platform_smooth_centering.py)，全部通过 7 项发布门禁与 `--selfcheck`。

---

## v2.0.5 (2026-12-05)

### 2.0.5 路径回归紧急修复（根治每 90ms 狂松重按小碎步）+ 积极平地瞬移 + 防掉台护盾互斥
- **正式版本号统一升级为 `2.0.5`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；支持从 `1.9.0` ~ `2.0.4` 任意版本无卸载原地覆盖升级。
- **① 根治正常走路每 90ms 反复松键再按的恶性回归（2.0.2~2.0.4 引入）**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - **根因**：`AutomationEngine._send_stuck_recovery` 会在**每一个导航 Tick** 被无条件调用（原生内部依赖 `_stuck_jump_pending` 门控），而 2.0.2 包装函数漏判 `_stuck_jump_pending`，导致正常走路每移动 14px（约 90ms）就被强制 `key_up + sleep + key_down`，实机诊断 `200010130` 从 `x=1000` 走到 `x=249` 竟连续抽搐 45 次。
  - **修复**：仅当 `_stuck_jump_pending` 为 `True` 时才进入卡键脱困逻辑，正常走路全程丝滑连贯、零多余松键。
- **② 开启瞬移后更积极使用瞬移（全图多段平层走路距离满足即瞬移）**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - 原生 `_teleport_transfer` 在跨多段拼接平层（如 `200010130` 底层 `seg 75→82`）或走向绳索/跳台路点时过于保守，实机走 750px 全程 0 瞬移。
  - 现接入合并后的 `LogicalPlatform` 连续平层边界，只要已开启瞬移、目标水平距离 `≥ 135px` 且瞬移落点（`px ± 130px`）安全落在当前台面内侧（距台边 `≥ 28px` 防坠落），即主动触发瞬移大幅提速。
- **③ 消除防掉台居中与登台边缘护盾互相抢目标**（[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)）：
  - 防掉台模式处于回台/居中阶段时优先由防掉台接管，避免 `landing_edge_guard` 抢占目标导致路点抖动清空；同时将 `landing_edge_guard` 接入 `_combat_region_return_required` 防止中途被导航清空。
- **④ 新增专项回归测试**（[tests/test_v205_smooth_walk_and_aggressive_teleport.py](tests/test_v205_smooth_walk_and_aggressive_teleport.py)），并通过全量 7 项发布门禁与 `--selfcheck`。

---

## v2.0.4 (2026-12-05)

### 2.0.4 紧急恶性 Bug 修复：根治反复误按 `Alt+Tab` 与断线反复重连吃满内存（OOM）
- **正式版本号统一升级为 `2.0.4`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；支持从 `1.9.0` ~ `2.0.3` 任意版本无卸载原地覆盖升级。
- **① 根治反复误按 `Alt+Tab`（消除卡墙/受击/战斗/掉线时的误触发）**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - **彻底移除“原地停滞触发 `Alt+Tab`”逻辑**：遇卡墙、技能硬直、受击或掉线停滞时仅执行无害的方向键重按（Tier 1）与键位刷新（Tier 2），绝不再触发 `Alt+Tab`；
  - **严格门控真实失控卡键**：仅在非战斗（距上次攻击 ≥ 3.0s）、非受击弹跳（`|Δy| ≤ 6px`）、非掉线/测谎/换线状态下，角色持续单向匀速飘移 ≥ 4 帧（≥ 95px）且经 Tier 2 `release_all + key_up` 释放后仍继续失控飘移 ≥ 1.2s（≥ 100px）时，才允许触发**单次** `Alt+Tab` 回切，并施加 **120 秒冷却与单轮上限 1 次** 锁死，彻底杜绝反复狂按。
- **② 根治网关/DMA 掉线反复重连导致内存暴涨吃满（OOM）**（[dev_modules/dma_congestion_shield_hook.py](dev_modules/dma_congestion_shield_hook.py)）：
  - **根因**：网关/DMA 抖动掉线时，`DmaProcessStore._prepare_auto_reconnect` 在 `dma_initialize` 瞬态成功后会将重试退避归零，导致短时间内高频重复调用 `dma.initialize`（实机日志可见单次会话高达 32 次），而同一个长驻 `maple_core.exe` 内反复 `VMMDLL_Close` / `VMMDLL_Initialize` 会持续累积泄露 MemProcFS/LeechCore 原生内存，且 Python 侧 8MB 级登录 UI 层级缓存与读取缓存未及时回收。
  - **修复**：
    1. 重连/强重初始化或频繁重连时，**硬回收并重启 `CoreSupervisor`（`maple_core.exe`）**，由操作系统彻底归还 100% 原生 MemProcFS/FT601 内存；
    2. 重连前**全量清空 Python 侧读取与层级缓存并触发 `gc.collect()`**；
    3. 新增**抖动重连指数退避**（`3s → 6s → 12s → 24s → 48s → 60s`，持续健康 90s 后自动清零），彻底终结断线重连风暴与内存吃满。
- **③ 新增专项回归测试**（[tests/test_v204_alttab_and_reconnect_oom_guard.py](tests/test_v204_alttab_and_reconnect_oom_guard.py) 与更新后的 [tests/test_v202_stuck_key_and_path_hardening.py](tests/test_v202_stuck_key_and_path_hardening.py)），并通过全量 7 项发布门禁与 `--selfcheck`。

---

## v2.0.3 (2026-12-05)

### 2.0.3 防掉台/登台回中心平滑连续跑动修复（彻底消除前往台子中央时的小碎步）
- **正式版本号统一升级为 `2.0.3`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；支持从 `1.9.0` ~ `2.0.2` 任意版本无卸载原地覆盖升级。
- **根治防掉台模式与登台防击退护盾前往台子中央时的“小碎步”停顿**（[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)）：
  - **根因**：防掉台居中目标（`platform-mode-center`）与登台边缘护盾目标（`landing-edge-guard`）复用 `kind="combat_region_return"`，而原生 `AutomationEngine._objective_arrived` 只要角色处于框内（或全图自由台子模式下无框限制）就立即返回 `True` 并松开方向键清空路径，导致每帧反复“按下→立刻判到达松键→下一帧重新下发目标再按”，产生明显小碎步。
  - **修复**：在 `platform_mode_hook.py` 中接入 `_objective_arrived` 专属到达判定，要求角色真正水平抵达台子安全中心点（`≤ 18px`）或登台内收安全点（`≤ 16px`）才返回到达，确保全程**一次连贯顺滑跑动直达台子中央**，零小碎步。
- **新增专项回归测试**（[tests/test_v203_platform_smooth_centering.py](tests/test_v203_platform_smooth_centering.py)），并通过全量 7 项发布门禁与 `--selfcheck`。

---

## v2.0.2 (2026-12-05)

### 2.0.2 全图路径诊断全面治理：三级卡键脱困（含安全 `Alt+Tab` 切窗回切）、防盲跳上绳、空中下落容错与瞬移防空按
- **正式版本号统一升级为 `2.0.2`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；内置 Ed25519 授权公钥与机器码验签逻辑 100% 向下兼容，可直接从 `1.9.0` / `1.9.x` / `2.0.0` / `2.0.1` 原地无卸载覆盖升级。
- **① 通用三级卡键检测与自动脱困（含安全 `Alt+Tab` 切窗回切，全图全职业通用）**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - 基于实机 `path-diagnostics.jsonl` 中 23 次长按方向键却原地停滞（2.0~2.84 秒位移不足 35px）及反向/无意图飘移特征，建立三级渐进脱困：
    - **Tier 1（0.70 秒无进展）**：自动短松并重按当前方向键（35ms key-up + key-down），让客户端在技能后摇或受击硬直结束后立刻吃到新的按键上升沿，不再干等报错；
    - **Tier 2（1.55 秒持续卡滞，或无意图/反向持续飘移 ≥ 0.55 秒）**：执行 `release_all` + 显式释放四方向键后重新下发方向键；
    - **Tier 3（2.65 秒持续卡死，或幽灵卡键飘移 ≥ 1.15 秒）**：自动触发**安全 `Alt+Tab` 切窗回切脱困**（`release_all` → `lalt+tab` 切出 180ms → `lalt+tab` 切回原窗口 140ms 稳定，严格 15 秒限流冷却，防测谎/换线/丢垃圾/休眠期间自动禁用），彻底解决游戏客户端/DirectInput 偶发卡死按键问题。
- **② 绳索感知防盲跳（消除 `path_anomaly` 盲跳撞上旁边绳子）**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - 原生 `_send_stuck_recovery` 遇异常直接盲跳，在 `200010300` 等带绳平层地图会直接把角色跳到旁边绳子上触发 `route_failed (player on rope)`。
  - 修复为首次停滞优先重按方向键，且当角色前方 55px 内存在绳索/梯子时禁止盲跳，改用全键刷新脱困。
- **③ 空中下落 `endpoint_missing` 宽限期（消除全图空中坠落狂报 `route_unavailable` / 误拉黑掉落物）**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - 针对角色被击退或下落处于空中（`segment=None` 且非在绳且垂直位移活跃）时连续报 `endpoint_missing` 的问题，增加 1.4 秒空中下落宽限期，不误计入 `PickupNegativeCache` 黑名单，落地后无缝续接路由。
- **④ 技能后摇瞬移保护与连续 `teleport_unconfirmed` 防空按冷却**（[dev_modules/stuck_key_recovery_hook.py](dev_modules/stuck_key_recovery_hook.py)）：
  - 技能释放后 `< 160ms` 后摇窗口内自动延后非紧急瞬移；同一位置连续 2 次瞬移未位移（`< 18px`）自动施加 2.0 秒本地瞬移冷却并平滑切回常规走跳路径。
- **⑤ 完整继承 2.0.1 掉落物识别 4 项根治修复与 2.0.0 离线 AI 整合**，并新增 [tests/test_v202_stuck_key_and_path_hardening.py](tests/test_v202_stuck_key_and_path_hardening.py) 专项回归测试。

---

## v2.0.1 (2026-12-05)

### 2.0.1 掉落物识别专项修复（根治频繁识别不到掉落物 / 换图卡死 drop_root / 刷怪密集整帧丢空）
- **正式版本号统一升级为 `2.0.1`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；内置 Ed25519 授权公钥与机器码验签逻辑 100% 向下兼容，可直接从 `1.9.0` / `1.9.x` / `2.0.0` 原地无卸载覆盖升级。
- **① 根治换图/重载后 `drop_root` 永久卡死导致掉落物为 0**（[dev_modules/pickup_reliability_hook.py](dev_modules/pickup_reliability_hook.py)）：
  - 原 `DmaProcessStore._capture_pickup_frame` 在 `_drop_root_cache` 未命中时调用 `_managed_game_object_identity` 与 `_game_object_components` 未传 `fresh=True`，易命中 `_exact_read_cache` 旧缓存字节导致整张地图持续停留在 `stage='drop_root'`、`pickup_root_ready=False`、`pickup_entities=[]`。
  - 修复为缓存未命中时强制 `fresh=True` 直读并兼容 `Drop` / `Drop(Clone)` 名称校验，彻底消除换图后掉落物根节点失联。
- **② 根治刷怪密集时单条瞬态 DTO 导致整帧掉落物全军覆没**（[dev_modules/pickup_reliability_hook.py](dev_modules/pickup_reliability_hook.py)）：
  - 原 `PickupReader._capture_068` 遍历 `DropManager` 字典时，只要任意 1 条正在生成/消失/GC 回收的掉落物 DTO 校验未过即直接 `return None` 丢弃全图所有掉落物。
  - 修复为按单条粒度跳过瞬态无效条目，保留其余全部通过类校验 + `decode_drop_identity` + `survivors` + 字节守卫四重验证的合法掉落物。
- **③ 补齐掉落物 Transform 采集重试与 1.2s 有界瞬态帧复用**（[dev_modules/pickup_reliability_hook.py](dev_modules/pickup_reliability_hook.py)）：
  - 针对原生 `_read_monster_transforms(..., minimum_id=1)` 对掉落物关闭 `member_recovery` 与重试的缺陷，补充最多 3 次短重试（间隔 2ms）与 `final_entries` 短重试；
  - 接通 `pickup_frame_reuses` 指标，同一会话与过滤代次下发生单帧瞬态读取抖动时最多复用 1.2 秒内的最近有效帧，防止拾取目标频繁闪烁清空，同时超时或换图绝不复用过期数据。
- **④ 专项回归测试与全量门禁验证**（[tests/test_v201_pickup_recognition.py](tests/test_v201_pickup_recognition.py)）：
  - 新增 2.0.1 掉落物识别专项单元测试，完整覆盖单条 DTO 容错、Transform 重试、`fresh=True` 根节点解析与 1.2s 有界复用，并通过全量 7 项发布门禁与 `--selfcheck`。

---

## v2.0.0 (2026-12-05)

### 2.0.0 正式大版本发布：离线 AI 伴侣与回放实验室、全量无卸载原地升级包、升级日志自动弹出与全链路稳定性升级
- **正式版本号统一升级为 `2.0.0`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）；内置 Ed25519 授权公钥与机器码验签逻辑保持 100% 向下兼容，既有卡密与激活状态升级后直接生效，无需重新激活。
- **① 离线 AI 模块（`ai_offline/`）与多控一工作台 2.0 深度集成**：
  - 全量安装包正式内置 `ai_offline` 离线 AI 工作台与回放分析实验室（完整打包运行所需 Python 模块、Web 前端界面与模型包说明，自动剔除测试与开发辅助脚本）；
  - 多控一工作台原生打通离线 AI 伴侣入口、模型检测与本地推理/回放诊断链路，开箱即用。
- **② 全量无卸载自动原地升级包（告别增量补丁与手动卸载）**（[installer/build_installer.py](installer/build_installer.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)）：
  - 每次发版均提供独立完整安装包 `温柔冒险-2.0.0-Setup.exe`（内置精简 Python 3.12 运行环境与离线 AI 模块，零外部依赖）；
  - **自动检测当前电脑版本与安装目录**：优先读取 Windows 卸载注册表（`HKCU`/`HKLM` 的 `InstallLocation`、`DisplayVersion`），未命中时自动探测 `D:\WenRouMaoXian`、`%LOCALAPPDATA%\WenRouMaoXian`、`C:\Program Files\WenRouMaoXian` 等常见路径并读取 `VERSION.txt`，在欢迎页与目录页清晰展示检测到的旧版本与原地升级提示；
  - **升级前自动优雅关闭旧版进程**：开始安装时自动向目标目录运行中的 `pythonw.exe` / `python.exe` / `maple_core.exe` 发送优雅退出并在必要时清理残留句柄，无需用户手动卸载软件或手动打开任务管理器结束进程；
  - **配置与卡密零丢失保护**：升级前自动将 `%APPDATA%\温柔冒险` 下的个人配置、策略与授权文件备份至 `%APPDATA%\温柔冒险_升级备份_<时间戳>`，原地覆盖安装后所有配置与卡密自动延续；
  - **升级完成自动弹出升级日志**：安装完成后默认由 Windows 记事本自动打开 `{app}\本次升级日志.txt`（UTF-8 BOM 编码，无乱码），清晰呈现本次大版本更新亮点与使用指引。
- **③ 背包清理、组队协同与换线链路专项加固**：
  - 进一步优化跨角色背包识别、自动清理与安全点门控逻辑，增强多实例并发下的换线稳定性与状态同步一致性；
  - 持续继承 1.9.x 实机验证过的三色庭院绳顶防卡死、实机重力校准（`1380 px/s²`）、全图自由台子模式、通用登台边缘防击退护盾与安全窗口拟人化起跳偏移。
- **④ 全量打包门禁与自动校验清单**：
  - 打包构建完成后自动刷新 `温柔冒险-2.0.0-SHA256SUMS.txt` 校验清单，并全量通过离线隔离运行自检、前端脚本语法检查与 2.0.0 原地升级专项自动化测试。

---

## v1.9.2 (2026-12-05)

### 1.9.2 三色庭院实机路径诊断修复、实机重力校准、全图自由台子与通用登台边缘护盾
- **正式版本号统一升级为 `1.9.2`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)、[installer/WenRouMaoXian_Patch.iss](installer/WenRouMaoXian_Patch.iss)）；内置 Ed25519 授权公钥与机器码验签逻辑保持 100% 向下兼容，支持生成轻量双击增量补丁 `温柔冒险-1.9.2-Patch.exe`。
- **① 三色庭院通道实机路径诊断修复（`Rope 3→5` 绳顶卡死误踹根治）**（[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - 基于三色庭院通道实机录播与路径日志定位 `Rope 3→5` 绳顶登台阶段因高度/端点判定误差触发的停滞卡死与错误踢脱问题，修正绳顶脱附与上台交接阈值，消除反复爬绳回落。
- **② 实机重力参数校准（`1380` / `769~1392 px/s²`）**（[dev_modules/physics_kinematics.py](dev_modules/physics_kinematics.py)）：
  - 结合实机采样轨迹校准解析动力学重力先验至 `1380 px/s²` 并拓宽在线辨识物理合法区间至 `769~1392 px/s²`，显著提升跨台跳跃抛物线预测、起跳提前量与落点估算精度。
- **③ 助跑抓绳空中持 `up` 鲁棒性增强**（[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - 优化助跑跳抓绳全过程的方向键与空中持续按住 `up` 键时序保持策略，避免空中短暂松键或帧抖动导致的漏抓绳索与下坠重试。
- **④ 台子模式解除框选/定点限制，支持全图自由台子**（[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)、[dev_modules/platform_mode_geometry.py](dev_modules/platform_mode_geometry.py)）：
  - 解除台子模式对框选区域与固定点位的硬绑定限制，支持在全图任意识别台子间自由切换、挂机与巡航，适配更多多层练级地图布局。
- **⑤ 新增通用登台边缘防击退护盾**（[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - 在角色刚完成绳梯/跳跃登台后的脆弱边缘窗口自动启用通用边缘防击退与内收站位保护，防止受击后仰跌落台下引发重复爬梯循环。
- **⑥ 安全窗口拟人化起跳偏移**（[dev_modules/physics_kinematics.py](dev_modules/physics_kinematics.py)、[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)）：
  - 在物理计算出的安全起跳窗口内合入有界拟人化起跳位置/时机微偏移，在严格保证抓绳与落台成功率的前提下消除固定像素机械起跳特征。

---

## v1.9.1 (2026-12-04)

### 1.9.1 综合稳定性、物理动力学引擎、台子模式修复与增量补丁发布
- **正式版本号统一升级为 `1.9.1`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)、[installer/WenRouMaoXian_Patch.iss](installer/WenRouMaoXian_Patch.iss)）；内置 Ed25519 授权公钥与机器码验签逻辑保持 100% 向下兼容。
- **① DMA 后台减负与多卡槽位校准**（[dev_modules/dma_congestion_shield_hook.py](dev_modules/dma_congestion_shield_hook.py)、[control_panel/server.py](control_panel/server.py)）：
  - 引入自适应 DMA 拥堵保护与后台静默降频机制（无自动化与背包观测时自动拉长空载轮询间隔至 30s），显著降低多开并发 DMA 总线压力与掉链概率；
  - 加固多卡 FT601 槽位识别与重映射校准逻辑，避免拔插、热重启或槽位顺序变化引发的实例与硬件板卡错位。
- **② 多控台「关闭全部程序」一键退出**（[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 多控一工作台新增「关闭全部程序」按钮与安全关闭链路，一键有序停止全部运行中实例并安全退出多控台主进程，避免残留后台进程占用端口与句柄。
- **③ 台子模式（Platform Mode）7 项核心修复**（[dev_modules/platform_mode_hook.py](dev_modules/platform_mode_hook.py)、[dev_modules/platform_mode_geometry.py](dev_modules/platform_mode_geometry.py)）：
  - 全面修复台子模式下逻辑平台合并、安全中心偏移计算、边缘防坠落边界守卫、上下台切换与目标判定等 7 项稳定性问题，显著提升多层台子挂机与定点站位精度。
- **④ 掉线提醒板子归属修复与陈旧角色缓存隔离**（[control_panel/alert_monitor.py](control_panel/alert_monitor.py)、[control_panel/server.py](control_panel/server.py)）：
  - 修复掉线/异常告警中偶发的板卡与实例归属错配问题，并在实例重启、切换绑定或掉线重置时严格隔离清理陈旧角色缓存，确保告警通知准确指向对应板子与角色。
- **⑤ 三色庭院等多绳子热门地图与助跑抓绳/卡绳脱困升级**（[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - 完善三色庭院等典型多绳子热门地图的绳梯几何与路径适配；
  - 优化平滑助跑跳抓绳判定与隐式卡绳停滞脱困策略，降低高落差/密集绳索场景下的漏抓、反复试探与卡死现象。
- **⑥ 079 解析物理动力学与在线参数辨识引擎**（[dev_modules/physics_kinematics.py](dev_modules/physics_kinematics.py)）：
  - 新增基于 079 物理模型的解析动力学计算与在线参数辨识引擎，结合实时移速/跳跃/重力观测动态校准落地轨迹与起跳提前量，提升跨平台跳跃、抓绳与落点控制的一致性。
- **⑦ 轻量双击增量补丁包支持**（[installer/build_patch.py](installer/build_patch.py)、[installer/WenRouMaoXian_Patch.iss](installer/WenRouMaoXian_Patch.iss)）：
  - 新增双击增量补丁构建流水线与 Inno Setup 补丁脚本，仅封装 Python 源码与轻量资源（跳过 `runtime\` 与 `modules\`，约 0.5–2 MiB），自动识别既有安装目录、数秒内原地覆盖更新，且绝不触碰 `%APPDATA%\温柔冒险` 下的用户配置与激活状态，并自动生成 `SHA256SUMS.txt` 校验清单。

---

## v1.8 (2026-12-04)

### 1.8 正式公发版（基于 1.6-neon 全量六角色深度审计止血整改与 18.4 MiB 极致瘦身）
- **正式版本号统一升级为 `1.8`**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[dev_modules/theme_branding_hook.py](dev_modules/theme_branding_hook.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)），发行产物统一命名为 `温柔冒险-1.8-Setup.exe`、`温柔冒险1.8.zip` 与 `温柔冒险-1.8-SHA256SUMS.txt`；内置 Ed25519 授权公钥保持与既有版本 100% 兼容。
- **全量安全、运动、DMA、前端与打包工程闭环**：完整纳入 1.6-neon 六角色审查全部 P0（12 项）、P1（18 项）及 `G-01`–`G-11` 修复（全路由同源/令牌/CSRF/SSRF/XSS/凭据脱敏防线、`vmmdll_backend` 内存边界与锁、多控台端口独占与进程身份版本守卫、周期动作临界区清理、天空楼梯 2 防坠崖退避与龙牧拉锯治理、换线退避与背包解码率校验、纯标准库去 NumPy/MKL 瘦身、全量 7 大发布门禁全绿）。

---

## v1.6.0-neon (2026-12-04)

### 1.6 (neon) 四大核心升级、天空楼梯 2 碎步陷阱治理与打包流水线修复
- **① 版本标识统一、Neon 视觉升级与授权 100% 向下兼容**（[VERSION.txt](VERSION.txt)、[update_manager.py](update_manager.py)、[app.py](app.py)、[dev_modules/license_guard.py](dev_modules/license_guard.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 统一 `VERSION.txt` 与 `update_manager.APP_VERSION` 为 `1.6.0-neon`，主程序与授权弹窗默认标题升级为 `温柔冒险 1.6 (neon)`，同时严格保持 Ed25519 机器码与卡密签名验真逻辑零改动（与现有激活态及独立发卡器 100% 兼容）；
  - 多控一工作台标题与侧栏主标题升级为 `温柔冒险 1.6 (neon)` 并新增青紫 Neon 徽章样式，兼容原有 5 套护眼主题。
- **② 多控台轮询降频节流与只读 DMA 链路减负**（[control_panel/panel.html](control_panel/panel.html)、[dev_modules/dma_read_utils.py](dev_modules/dma_read_utils.py)、[dev_modules/party_inventory_reader.py](dev_modules/party_inventory_reader.py)、[dev_modules/skill_keybind_reader.py](dev_modules/skill_keybind_reader.py)）：
  - 多控台前端 `refreshAll()` 升级为可见性/聚焦三级自适应轮询（前台聚焦 4s、失焦 8s、标签页隐藏 15s；启动期可见 0.8s / 隐藏 3s），并将 `/api/devices` 与 `/api/script-profiles` 独立节流至 15s/30s，配合请求重入守卫消除多控台常驻打开时持续放大各实例 `/api/party-inventory/state` 与硬件枚举负载的问题；
  - 只读 DMA 工具层新增 `make_safe_batch_read_fn` 批量合读封装，背包/组队/键位链路接入批量合读与变更缓存版本号机制，进一步降低无效 DMA 读事务频率。
- **③ 战斗框选所有权隔离与天空楼梯 2 碎步/梯绳陷阱专项治理**（[dev_modules/box_fast_attack.py](dev_modules/box_fast_attack.py)、[dev_modules/smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)、[dev_modules/motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - 严格隔离龙牧定点模式与通用框选极速出手链路，防止龙牧模式下误消耗 tick 或干扰原有回框、转身与施法节奏；
  - 针对天空楼梯 2（`200010300`）等高频碎步微调与梯绳交界陷阱持续加固寻路平滑、梯子几何识别与卡绳脱困守卫，减少无意义小碎步与边缘停滞。
- **④ 打包瘦身（纯标准库移除 NumPy/MKL）、安装升级安全与全量门禁闭环**（[memsight_core/unity_discover.py](memsight_core/unity_discover.py)、[installer/build_installer.py](installer/build_installer.py)、[installer/WenRouMaoXian.iss](installer/WenRouMaoXian.iss)、[requirements.txt](requirements.txt)、[run_all_tests.py](run_all_tests.py)、[app.py](app.py)）：
  - **纯标准库重写 `unity_discover.py`（彻底移除 `numpy` 与 505+ MiB Intel MKL）**：全部 15 处向量/扫描操作改由 `memoryview`、`bytes.find`、`struct.iter_unpack`、`bisect`、`re` 等价实现，同时消除 `REQUIRED_LIB_BIN_DLLS` 双份拷贝浪费，安装暂存体积由 `618 MiB` 压回 `~90 MiB`（`Setup.exe` 压回 `~22–28 MiB`）；
  - **打包流水线与校验闭环加固**：强制断言 CPython 3.12、`parse_version_info()` 对脏 `VERSION.txt` 严格抛 `ValueError`、隔离模式（`python -I`）自动探测 `serial`、白名单剔除 `CONTEXT_HANDOFF.md`/测试/`qa`、`verify_staged_runtime()` 改用临时隔离 `APPDATA`、编译完成自动刷新 `温柔冒险-1.6-neon-SHA256SUMS.txt`；
  - **安装器升级保护与中文向导完善**：`WenRouMaoXian.iss` 新增 `AppMutex` 运行实例检测与重试提示、`[InstallDelete]` 清理旧单文件 EXE（`WenRouMaoXian-*.exe` / `HLM-Offline-*.exe`）与旧 MKL/测试残余、`[Code]` 覆盖升级前自动备份 `%APPDATA%\温柔冒险` 配置文件至 `%APPDATA%\温柔冒险_升级备份_<时间戳>`（跳过大日志），优先加载 `ChineseSimplified.isl` 并补齐完整简体中文 `[Messages]`/`[CustomMessages]` 兜底；
  - **便携启动脚本与文档补齐**：清理 `.bat`/`.vbs` 私人路径与旧代号，仅命中内置 `runtime\` 时设置 `PYTHONNOUSERSITE=1`，缺失 Python 3.12 或 `cryptography`/`pyserial` 时弹出中文提示与安装命令；新增 `requirements.txt` 与 7 大门禁脚本 `run_all_tests.py`；`app.py --selfcheck` 改为实测全部生产钩子与真实导入模块计数；
  - **1.6 UI 变更与排障说明**：设备与键位页隐藏旧 10 格技能键框（统一归口新版技能范围与键位卡片）、战斗页开启自动范围时收起主攻范围滑块；`README.md` 补全双包差异、升级自动备份/回滚步骤与网卡/VPN 变动授权排查指引。

---

## v1.5.2 (2026-12-04)

### 全流程实机验证加固与 Windows 正式安装包发布
- **桌面启动器实时 DMA 定位与防最小化唤醒**（[dev_modules/crash_recovery_hook.py](dev_modules/crash_recovery_hook.py)）：
  - 新增 `read_launcher_window_rect_dma()` 严格只读三层定位机制（Tier 0 `quad_addr` 毫秒级缓存 → Tier 1 VAD 扫描 → Tier 2 32 位 WOW64 堆区 `0x00100000..0x20000000` 跳过零页快速扫描），并修复 `zero_pad=True` 模式下 `buf[:cnt]` 误截断稀疏页的问题；
  - 支持启动器窗口被任意拖动后按相对偏移 `(+1060, +549)` 精准命中「启动游戏」按钮，并在最小化/遮挡时自动 `Alt+Tab` 唤醒重扫补点；新增只读诊断端点 `GET /api/crash-recovery/probe-launcher`。
- **自动重连登录点击精准度加固**（[dev_modules/reconnect_click_fix_hook.py](dev_modules/reconnect_click_fix_hook.py)）：
  - 新增 `reconnect_click_fix_hook`：修复重试/切场景时 KMBox 缓存旧光标导致原地 `(dx=0,dy=0)` 空点死循环；新增滑入动画期间坐标跳变（`>6px / 1.5s`）延迟点击保护；`canvas` 尺寸缺失时优先回退至校准显示码（如 `MC1-1920-1080`）而非写死 `2560×1440`；第 3 次角色进图重试补发安全 `Enter`。
- **Unity 6000 UI 投影与 `LayerModal` 多层 DMA 扫描修复**（[dev_modules/ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)）：
  - 修复 camera-centered 模式下使用物理 `1920×1080` 除逻辑 `1366×768` 偏移导致的坐标整体向中心收缩 `0.711x` 问题；
  - 修复仅扫描 `UIManager+0x28 (LayerWindow)` 后立即 `break` 而遗漏 `UIManager+0x30 (LayerModal)` 的问题（实机证实 `UIGameMenu(Clone)` 与 `UIChannelShift(Clone)` 打开后挂载于 `LayerModal`），并对非激活辅助层严格跳过防幽灵节点；
  - 接入 `ext_offsets_bundle.json` 的精确控件路径签名，修复 `UIChannelShiftItem` 重名/克隆编号偏移。
- **游戏内切频道与安全点背包清理全闭环**（[dev_modules/channel_manager_hook.py](dev_modules/channel_manager_hook.py)、[dev_modules/party_inventory_hook.py](dev_modules/party_inventory_hook.py)）：
  - 换线流程新增已处目标频道快速跳过、ESC 失败时通过实时 DMA 点击 HUD `ButtonMenu` 兜底、UI 动画 3× 重试、8 秒 `WorldManager+0x6C` 实机 DMA 核验，以及切线成功后立即同步 `PartyInventoryController` 频道缓存；
  - 清理垃圾流程升级为全自动实时 DMA 定位 `UIInventory(Clone)`（无需预先手标坐标、支持 HUD `ButtonInven` 兜底），新增爬绳/安全点（`soak_point_enhancer`）门控、超出可见格位（`>24`）防误点拦截，以及丢弃前后实时 DMA 背包数量对比核验。
- **Windows 安装向导打包（Inno Setup 6）**：
  - 全新 `installer/build_installer.py` + `installer/WenRouMaoXian.iss`，内置独立精简 Python 3.12 运行时（零外部 Python 依赖），支持自定义安装路径、桌面与开始菜单快捷方式、保留 `%APPDATA%\温柔冒险` 用户配置与激活状态、控制面板标准卸载。

---

## v1.5.0 (2026-12-03)

### 全链路审计修复、稳定性加固与版本升级
- **入口、打包与模块加载加固**（[app.py](app.py)、[build_exe.py](build_exe.py)、[feature_importer.py](feature_importer.py)、[modules/window_controls.js](modules/window_controls.js)）：
  - `app.py` 显式补全 PyInstaller 打包所需的标准库导入（`abc`、`csv`、`enum`、`hmac`、`statistics`、`urllib.request`、`urllib.error`、`weakref`），Windows Job Object 增设 `JOB_OBJECT_LIMIT_BREAKAWAY_OK (0x800)`；
  - `build_exe.py` 补齐 `cryptography`、`tkinter`、`statistics`、`hmac`、`urllib`、`csv`、`enum`、`weakref` 及可选 `numpy` 的 `--hidden-import`，打包前自动清理待打包目录下的 `__pycache__`，版本号兜底升级至 `1.5.0`；
  - `feature_importer.py` 加载 `.pyc` 时校验前 4 字节 `importlib.util.MAGIC_NUMBER`（Python 版本不匹配给出清晰报错）并通过 `ModuleSpec(..., origin=src)` 正确设置 `origin`；补充缺失的 `modules/window_controls.js` 独立壳桩文件；
  - 清理 4 个已证实 0 引用的历史冗余文件（`AUDIT_REPORT_v134.md` 及 3 个历史 QA 快照 JSON）。
- **多控台后端并发、硬件映射与原子落盘加固**（[control_panel/server.py](control_panel/server.py)）：
  - 串口热切与抢占逻辑同时比对 `km_live.active_port` 与 `serial_port`，抢占命中后除断开连接外同步 `POST /api/kmbox/config` 置为 `serial_port="auto"`，彻底防止被抢占实例自动重连抢回串口；
  - FT601 枚举改按端口自然数排序；`_query_ftd3xx_slots()` 导出 `serial_number` / `loc_id` 并优先按 `ft601_instance_id` 精确映射，pending 等待上限提升至 6–8 秒；
  - 将 `apply_script_profile`、`update`+热切串口、`auto_align_by_character`、`lock_instance_binding`、`delete` 的阻塞 HTTP、`sleep` 与 USB 探测移出全局 `self._lock`；
  - 所有 JSON 持久化统一改用同目录临时文件 + `os.replace` 原子写入（`_atomic_write_json`）；`PanelHandler` 四大 HTTP 方法增加统一异常兜底（`ValueError`→400、`TimeoutExpired`→504、其余→500 JSON）；Job Object 补充 `BREAKAWAY_OK` 并记录失败日志。
- **告警巡检降频与并发防阻塞**（[control_panel/alert_monitor.py](control_panel/alert_monitor.py)）：
  - 背包满巡检独立降频（≥30s 查询一次 `inv=1`），冷却改为严格 `and` 门控防止边缘抖动重复刷屏；
  - 掉线检测白名单新增 `"waiting"` 状态；关闭收益播报时重置 `_last_earnings_ts`，并仅在派发成功或无需派发时推进时间戳；复用单轮 `/api/live` 数据，后台巡检异步派发通知；`starttls()` 异常记录日志不静默降级；配置落盘改原子写入。
- **多控台前端交互与稳定性修复**（[control_panel/panel.html](control_panel/panel.html)）：
  - `renderCfg()` 在侧栏编辑聚焦或数据签名未变化时跳过重建，不再每 2.5s 打断输入；
  - `refreshAll()` 包裹 `try/catch/finally` 确保异常不中断轮询，`api()` 校验 `r.ok`；
  - 修复未定义 CSS 变量 `--line`/`--panel-2`、`selectMachine` 参数转义、非 HTTPS 剪贴板复制降级，以及卡密激活后自动清空输入框。

---

## v1.4.0 打包后增量开发（2026-12-03 20:31–20:32，尚未重打 zip）

> 注：`温柔冒险1.4.0.zip` 构建于 `2026-12-03 20:16:48`；以下 6 个文件为打包后在 `温柔冒险1.4.0` 目录内进行的增量修改，交接给下一会话继续收尾：

- **新增扩展配置清单**（[dev_modules/ext_offsets_bundle.json](dev_modules/ext_offsets_bundle.json)）：汇总 `world_offsets`、`keybind_offsets`、`unity_6000_offsets` 及 `ui_window_signatures`（`esc_menu` / `channel_select` / `inventory` / `party_search`）。
- **崩溃重启启动器匹配扩展**（[dev_modules/crash_recovery_hook.py](dev_modules/crash_recovery_hook.py)、[dev_modules/crash_recovery_ui.py](dev_modules/crash_recovery_ui.py)）：
  - 默认 `crash_launcher_process_name` 由 `"launcher3.0"` 更新为 `"Launcher.dat,launcher3.0"`；
  - `_match_process_name` 支持逗号/分号分隔的多关键词匹配。
  - **待同步项**：[tests/test_crash_recovery_v140.py](tests/test_crash_recovery_v140.py) 第 182 行仍断言旧默认值 `"launcher3.0"`，导致当前全量单测 `66/67`（1 项 FAIL）。
- **频道读取与只读适配器补充**（[dev_modules/party_inventory_reader.py](dev_modules/party_inventory_reader.py)、[dev_modules/party_inventory_hook.py](dev_modules/party_inventory_hook.py)、[memsight_core/unity_discover.py](memsight_core/unity_discover.py)）：
  - `party_inventory_reader.py` 新增 `load_ext_offsets_bundle()` 与 `read_world_channel()`，并将只读频道解析接入 `read_current_channel()`；
  - `party_inventory_hook.py` 将 `read_fn` / `wm_ptr` 透传至 `_resolve_channel_and_sync()`，并预留了每 4 秒节流调用 `skill_keybind_reader.refresh_live_keybinds_from_dma(...)` 的入口；
  - `memsight_core/unity_discover.py` 为 `_ReadOnlyAdapter` 补齐 `read_u64` / `read_u32` 方法。
  - **未完待续项**：`dev_modules/skill_keybind_reader.py` 尚未实现 `refresh_live_keybinds_from_dma`，`dev_modules/ui_layout_dma_reader.py` 亦尚未接入 `ext_offsets_bundle.json` 中的窗口签名。

---

## v1.4.0（2026-12-03）

### Phase 1：天空楼梯 2 卡绳死锁根治与自研钩子 P0 修复
- **绳上/空中禁止重建导航图（R1）**（[motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：包装 `AutomationEngine._ensure_navigation`，当角色位于绳索/梯子或空中态 `{6, 7, 14, 15, 16, 17}` 时延后 `motion_graph_updated` 重建与 `_clear_route()`，杜绝爬绳中途清空路线导致悬停死锁。
- **绳上脱困覆盖 `route_unavailable` + 挂绳泡脚豁免（R2/R4/R5）**（[motion_stability_hook.py](dev_modules/motion_stability_hook.py)、[smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)）：
  - 绳上停滞脱困前移至 `_navigation_tick`，即便 `_waypoints == []`（`route_unavailable`）也能触发 1.5s 垂直爬升恢复与 2.5s 安全侧跳脱困，并严格豁免合法挂绳泡脚状态；
  - 修正 `_patch_p1_rope_exit_prepress` 属性名 `_route -> _waypoints`，`_AIRBORNE_OR_ROPE_STATES` 补齐梯子态 `15`，删除重复定义的 `_patch_player_on_rope_ladder_detection`。
- **不可达掉落物负缓存冷却（R3）**（[motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：同一 `objective_key` 连续 3 次 `route_unavailable` 后自动拉黑 10 秒，根除 30ms 重规划风暴。
- **全量 P0/P1/P2 审计缺陷修复**：
  - 修复 `box_fast_attack.py` `_player_on_rope(live)` 传参错误、`_live_targets` 布尔调用崩溃、全图/框选空打死亡残骸与强行插队抢键（新增 `_transition_is_committed` 守卫）；
  - 修复 `soak_patrol_hook.py` 调用不存在导航入口的缺陷，改为真实 `_plan_hunt_route` + `_navigation_tick` 驱动；并补全 `_set_movement(set(), config)`；
  - 修复 `structural_pilot_hook.py` 错误访问 `self.server.app_state` 导致接口 500、写错人格目录及原生实例不生效问题；
  - 修复 `party_inventory_hook.py` `_active_offset_profile -> _selected_offset_profile` 及前端双定时器泄漏；
  - 修复 `control_panel/alert_monitor.py` 收益汇总键名不匹配与 `server.py` 锁内阻塞 HTTP 轮询、补全 Windows Job Object 子进程随退；
  - 统一抽取 `dev_modules/ext_config_registry.py` 单层原子写盘注册器（`tmp -> os.replace`），消除多层包装写盘放大与无关字段覆盖丢失；清除死模块 `party_auto_manage.py` 等冗余代码。

### Phase 2：运动学物理拟合、低帧率（10–20Hz）与卡死检测升级
- **抛物线最小二乘拟合与锁存滞回（M1/M2/M3/M4）**（[motion_stability_hook.py](dev_modules/motion_stability_hook.py)）：
  - 采集空中连续 `(t, y)` 帧（≥5 帧）做二次最小二乘拟合并维护近 5 跳中位数，消除 15Hz 端点量化导致的重力 `g` ±40% 抖动；
  - `_current_motion_model` 引入滞回阈值（`|Δw|>8%, |Δh|>6%, |Δg|>12%`）与 20 秒重建节流；`_observe_motion` 按角色缓存 30 分钟实测物理参数，重连/切图不再退回 `policy(120)`；仅移速变动 `>15%` 时才清跳跃统计。
- **低帧率自适应前瞻与防误判（P1–P5/C3）**：
  - 全链路以自适应 `horizon = clamp(ema(dt) + 0.035, 0.017, 0.15)` 替代写死的 `0.017s`；
  - 跳台建边增加保守安全余量与同边落错层 30s 排除冷却；`_track_walk_stuck` 在攻击态 `{8, 9}` / 空中暂停计时防止误触发 15s 冷却，并增加 `air_stuck` 检测；低帧瞬移阈值自适应 + 600ms 僵死自清；
  - `dma_pacing_hook.py` 在存在待抬起按键脉冲或 committed transition 时跳过阻塞等待，避免拖长短按键。

### Phase 3：职业自动识别 + 键位技能识别 + 按键独立攻击范围自动加载
- **新增技能目录、探测引擎与按键独立包络**（[skill_catalog.json](dev_modules/skill_catalog.json)、[skill_keybind_reader.py](dev_modules/skill_keybind_reader.py)、[skill_range_hook.py](dev_modules/skill_range_hook.py)、[skill_range_ui.py](dev_modules/skill_range_ui.py)、[memsight_core/unity_discover.py](memsight_core/unity_discover.py)）：
  - 实时接入 `job_id/job_name/level` 至 `/api/status` 与前端战斗卡片，支持「手动锁定 > DMA/UI 自动识别 > 职业默认预设 > 原版兜底」优先级；
  - 主攻、群攻、前后群攻、近身、治疗与 `box_fast_attack` 统一共用 `resolve_skill_envelope(key)`，支持非对称上下范围 `up_y / down_y`、对称免转身（如牧师 `2301002` 群体治愈 / 圣光 / 龙咆哮）与单向近身死区 `min_x`（如龙骑 `1311001` 枪连击），且牧师治疗与攻击键共用无缝兼容。

- **游戏崩溃进程监测 + 桌面启动器自动重启 + 重新附着接管挂机**（[crash_recovery_hook.py](dev_modules/crash_recovery_hook.py)、[crash_recovery_ui.py](dev_modules/crash_recovery_ui.py)、[control_panel/alert_monitor.py](control_panel/alert_monitor.py)）：
  - 经只读 DMA（`DmaProcessStore._all_pid_rows()`）实时监测游戏进程（`maplestory`）、桌面启动器进程（默认 `launcher3.0`）及 Windows 崩溃报错进程（`WerFault.exe`），严格区分「游戏崩溃退场」与「DMA 硬件离线」；
  - 确认游戏进程彻底消失超宽限时间且启动器在线时，自动清理报错弹窗、经原生桌面坐标校准点击启动器「启动游戏」按钮、轮询等待新游戏 PID 拉起后自动 `set_pid` 重新附着并移交自动重连与组队频道锁定接管；
  - 内置重启冷却（默认 90s）、10 分钟最大重启次数防死循环上限（默认 3 次）、**「一键测试点击启动按钮」**、以及多控台告警联动（达上限/启动器未开/重启失败自动触发告警推送）。

- **下跳/侧跳优先于慢速爬绳下楼 + 龙骑框选严格从最近边界回框**（[motion_stability_hook.py](dev_modules/motion_stability_hook.py)、[box_fast_attack.py](dev_modules/box_fast_attack.py)）：
  - 在 `laoyou_navigation.build_graph` / `build_map_graph` 后按真实游戏耗时重权下层边：大幅降低 `drop`（↓+跳）、`drop_left/drop_right`（走下台沿）、向下侧跳与绳上侧跳离绳（`exit`/`rope_jump_*`）代价，提高 `rope_down`/`climb_down`/`rope_bottom` 慢爬代价（不删边，无安全落点时仍 100% 兜底走绳子）；同时修正 `_safe_platform_transfers` 不丢弃合法下跳边；
  - 包装 `_combat_region_return_objective` 与 `_dragon_priest_return_objective`，显式按 `clamp(player.x, safe_left, safe_right)` 生成最近入框点并以「路由耗时 + 欧氏距离」排序，彻底消除矩形框选/龙牧定点出框后跑到最远边界回框的绕路问题。

### 组队自动锁定重连频道、左侧频道显示与人多效率下降自动换线
- **组队模式自动定位重连频道 + 左侧控制台频道显示**（[party_inventory_reader.py](dev_modules/party_inventory_reader.py)、[party_inventory_hook.py](dev_modules/party_inventory_hook.py)、[party_inventory_ui.py](dev_modules/party_inventory_ui.py)、[channel_manager_hook.py](dev_modules/channel_manager_hook.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 实时读取当前角色所在频道（1-based），在**单机页左侧角色卡片**与**多控台左侧机器列表**同步展示当前频道及重连锁定状态；
  - 处于组队模式且开启联动（默认开启）时，自动将原生自动重连配置同步为 `channel_mode="fixed"` + `preferred_channel=当前频道`，断线重连后直接回到队伍所在频道。
- **当前频道人多导致刷怪效率明显下降自动换频道**（[channel_manager_hook.py](dev_modules/channel_manager_hook.py)、[channel_manager_ui.py](dev_modules/channel_manager_ui.py)、[ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)）：
  - 实时统计同图非队友人数（自动排除本队队友与自身）及 60 秒滑动窗口经验效率对比无人基线，满足「持续拥挤 + 效率下降阈值 + 安全地面态」时自动避开当前与近期拥挤频道切换新线；
  - 换线动作全程经只读 DMA UI 链路（`UIManager(Clone)` + `RectTransform` + `UnityScreenReader`）动态定位按钮：按 `ESC` 呼出菜单 → 链路读取并点击「切换频道」→ 链路读取并点击目标频道按钮与确认键（任一步未检出则按 `ESC` 安全退出，绝不盲点）。

### UI 分类重构、泡脚点合并与只读 DMA 背包/组队坐标读取
- **只读 DMA UI 坐标读取**（[ui_layout_dma_reader.py](dev_modules/ui_layout_dma_reader.py)、[party_inventory_hook.py](dev_modules/party_inventory_hook.py)、[party_inventory_ui.py](dev_modules/party_inventory_ui.py)）：新增「背包键（`inv_open_key`）」与「寻找组队键（`party_open_key`）」设置；打开背包或组队窗口后可一键经只读 DMA 链路（`UnityScreenReader` + `UIManager(Clone)` + `RectTransform`）读取页签、格子坐标与组队搜索按钮坐标。
- **多泡脚点巡检与「自动泡脚点」真正合一**（[soak_patrol_ui.py](dev_modules/soak_patrol_ui.py)）：在同一卡片内通过「单点定时休息 | 多点顺序巡检」切换，彻底消除界面割裂。
- **全站标签与控件归位整理**（[theme_branding_hook.py](dev_modules/theme_branding_hook.py)）：
  - 「GM报警 / 防GM」归入「安全与防GM」；「功能人格」独立于测谎小游戏；「龙骑光速」归入「自动打怪与范围」；「DMA 采样帧率挡位」与底层平滑运动折叠选项归入「后台状况」；去除龙牧定点重复勾选框；精简「强制跳跃攻击」杂项并隐藏失效离线「授权管理」卡片。

---

## v1.3.4（2026-12-03）

### 偏移表同步（合入 5.0.1 最新客户端）
- **新增 2026-11-30 客户端全套 5 表偏移**（`build_id = 853bafefeab4ba0e...`）：通过 [offset_bundle_501_delta.json](dev_modules/offset_bundle_501_delta.json) 与 [theme_branding_hook.py](dev_modules/theme_branding_hook.py) 在运行期无损合并进 `offset_bundle.json`，补齐 `world_profiles (3→4)`、`character_progress_layouts (7→8)`、`holy_symbol_profiles (4→5)`、`monster_death_profiles (3→4)`、`pickup_profiles (8→9)`。
- 保留完整 `5.0.0` `laoyou_*` 寻路引擎与「行走途中跳跃」，避免整体回滚丢失平滑运动增强。

### 寻路、梯子与战斗 Bug 精准修复
- **彻底修复天空楼梯2（`200010300`）左右梯子爬到一半必定卡住**（[smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)）：
  - 根因：原生 `laoyou_rope.player_on_rope` 对梯子态 `motion_state ∈ {14, 15}` 的硬编码白名单包含 `200010301/200010302` 却遗漏了 `200010300`，导致半途 `following_rope` 清空后误判为不在梯子上。
  - 修复：新增 `_patch_player_on_rope_ladder_detection()` 按实际梯子几何坐标实时判定，同时覆盖全游戏所有梯子地图；并新增两段式卡绳脱困看门狗（`_patch_rope_stall_escape`，含 `200010300` 左右梯安全侧跳方向）。
- **修复怪物死亡后原地空打几下**（[box_fast_attack.py](dev_modules/box_fast_attack.py)）：
  - 在 `_pick_fastest_box_target` 中接入原生 `_death_marks_for_frame(live)` / `_death_address(m)` 与 `hp <= 0` 过滤，怪物进入死亡动画第一帧即停止出枪。

### 新增挂机策略功能
- **多泡脚点定时顺序巡检（宠物自动拾取）**（[soak_patrol_hook.py](dev_modules/soak_patrol_hook.py)、[soak_patrol_ui.py](dev_modules/soak_patrol_ui.py)）：
  - 内嵌于单机页「自动泡脚点」卡片下方，支持一键录入当前坐标、顺序列表管理、间隔/停留/容差设置与立即触发。
  - 采用**严格到达确认**（连续 2 帧坐标落入容差内 + 停留计时完成才推进下一点），杜绝路过误判。
- **仅在框选范围内拾取所选垃圾**（[pickup_region_hook.py](dev_modules/pickup_region_hook.py)）：
  - 新增 `pickup_in_combat_region_only` 开关（同时展示在「掉落拾取」与「龙牧定点」卡片），开启后龙牧定点/框选模式不再离开框选区全图跑去捡物。

### DMA 采样限频修复与新挡位
- **修复 `dma_pacing_hook.py` 限频未生效与 `dma_actual_hz` 双倍计数**（[dma_pacing_hook.py](dev_modules/dma_pacing_hook.py)）：
  - 改为仅在 `dma-live-reader` 主采样线程的 `_publish_snapshot` 后主动按 `effective_interval - elapsed` 等待补足周期，并过滤辅助线程重复计数。
- **新增第 6 档 `standby`（站桩超节能 10Hz）**，供纯站桩牧师进一步降低 CPU 与 PCIe 负载。

---

## v1.3.3（2026-12-03）

### 卡密授权系统与独立发卡器
- **离线非对称 Ed25519 卡密系统（一主控机一卡密）**（[license_guard.py](dev_modules/license_guard.py)、[app.py](app.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)）：
  - 基于主控机硬件特征生成 `WM-XXXX-XXXX-XXXX-XXXX` 机器码（同主控机所有子实例共享）；客户端仅内置公钥，无私钥。
  - 启动多控台与单机入口前强制弹出卡密激活门禁，支持时长控制、过期拦截与系统时钟回拨检测（容差 5 分钟）；多控台顶栏新增「卡密授权」状态与在线续期弹窗。
- **独立发卡系统 `.exe` 小程序**（`温柔冒险发卡系统/温柔冒险发卡系统.exe`）：
  - 独立 GUI 可执行程序（PyInstaller 打包，不打入客户包），支持 1/3/7/30/90/365 天/永久及自定义天数+小时数签发、卡密离线验真与 `issued_keys.csv` 历史台账。

---

## v1.3.2（2026-12-03）

### 结构驾驶员人格模型与机器码自动差异化
- **Hess 结构驾驶员 6 维动力学人格引擎**（[structural_pilot_model.py](dev_modules/structural_pilot_model.py)、[structural_pilot_hook.py](dev_modules/structural_pilot_hook.py)、[structural_pilot_ui.py](dev_modules/structural_pilot_ui.py)）：
  - 引入飞行品质 6 维参数（中枢延迟 $\tau_e$、神经肌肉频率 $\omega_n$、阻尼比 $\zeta_n$、超前均衡 $T_L$、残余噪声 $\sigma$、慢漂移幅度），耦合映射原生 `humanize_persona.json`（22 项）与 `anti_macro_persona.json`（21 项），提供 `auto / agile / steady / relaxed / precise / custom` 模式。
  - 默认按机器码 `HMAC-SHA256` 自动差异化，附带 45–90 分钟正弦慢漂移；内嵌于子窗口「功能人格」卡片内部，与原生开关上下游协同无冲突。
  - 从多控台 `SCRIPT_PROFILE_FILES` 移出人格文件，杜绝切换方案时跨机克隆人格。

### 消息提醒通道扩展（3 项独立开关）
- **新增掉线提醒 / 角色背包满提醒 / 定时多角色收益汇总提醒**（[control_panel/alert_monitor.py](control_panel/alert_monitor.py)、[control_panel/server.py](control_panel/server.py)、[control_panel/panel.html](control_panel/panel.html)、[party_inventory_reader.py](dev_modules/party_inventory_reader.py)）：
  - 精确读取 0-based 6 页签背包容量（`0=装备 / 1=消耗 / 2=设置 / 3=其他 / 4=特殊 / 5=装扮`），支持自定义监控页签、剩余格数阈值与冷却。
  - 支持定时汇总所有运行中角色经验速率、金币、时长与地图，并提供「立即推送一次多角色收益」按钮。

### 龙骑框选优化与 DMA 采样帧率框架
- **框选龙骑防跑远端与防小碎步**（[box_fast_attack.py](dev_modules/box_fast_attack.py)）：回框后若框内已有可打怪立刻就地开打，不再硬跑到长方形框远端；目标已在攻击包络内时原地站定不再追 `0.72` 理想站位挪碎步。
- **DMA 采样帧率多挡位 + 龙骑光速自动满速联动**（[dma_pacing_hook.py](dev_modules/dma_pacing_hook.py)）：开启龙骑光速且自动攻击时自动切至 60Hz 上限满速，关闭后自动回落用户原选挡位。

---

## v1.3.1（2026-12-03）
- 新增 3 项可独立开关的 **P0 / P1 丝滑运动增强**（[smooth_motion_hook.py](dev_modules/smooth_motion_hook.py)）：
  - **平台跑跳前瞻**（跳过普通平台起跳前强制刹停对齐，自动排除 8 张特殊精对齐地图）
  - **同向按键零间隙衔接**（起跳保留已按住的同向方向键）
  - **绳顶预压方向键**（脱离绳顶瞬间提前衔接下一路点方向键）

---

## v1.3.0（2026-12-03）
- 底层导航引擎升级至 **5.0.0**（引入 `laoyou_*` 寻路引擎与「行走途中跳跃」）。
- 落地 3 项底层防抖修复：`MotionModel.physical_values` 分桶量化、`135 px/s` 施密特迟滞防横跳、`travel_jump` 终点 55px 与传送门保护区抑制。
