# 更新日志（CHANGELOG）

> **完全免费使用，仅限学习交流，禁止传播、商用或倒卖！**

## v3.0.1 (2026-12-25)

- **普通版全面去废弃都市依赖（纯净常规图 / 75T FT601 DMA 友好）**：
  - 移除全部悬空 `kpq_*` 模块导入；
  - 新增原生只读 `lifecycle_ui_reader`（消费品键位与商店购买界面扫描）与通用 `npc_shop_actions`（NPC 屏幕投影、对话、自动补橙/蓝药与防误拖重绑计划）。
- **稳定性与防误操作修复**：
  - **P0 修复** `UIStatusBar` HUD 血蓝滞后回退活锁，彻底避免血蓝冻结不喝药；
  - **修复** 现金装（`170xxxx` / `is_cash`）、勋章（`114xxxx`）与 `Tab 4/5`（设置/装饰/特殊）误进待卖列表；
  - **新增** 最高优先级「人工接管」锁（顶栏一键切换、红色状态高亮、高于防测谎与自动调度）；
  - **加固** 切图全阶段快速热重绑、L2 看门狗防误杀 `2×1.5s` 复核与杀进程前 `PAUSE` 松键；
  - **加固** 冷开机 `waiting_login` `90s` 宽限、`launcher_max_wait_s=420s`、`WinError 10061` 宿主机 RPC 与客户机停机区分、worker 退出码落盘 `exit_history.jsonl` + `PYTHONFAULTHANDLER=1`、测试态阻断误杀 `%APPDATA%` 在线进程。
- **新功能（可选，默认关闭）**：
  - 新增独立 1–21 级起号规划器与本地受鉴权 API（`/api/starter-leveling/{status,config,plan,reset}`），覆盖彩虹岛 Lv.1–10、南港出岛、四大职业一转导航、金银岛 Lv.10–21 练级与满级交接。
- **发行说明**：
  - 首次公开发布独立安装包仓库与详细使用手册；本仓库仅包含文档与 GitHub Release 安装包，不包含源码。
  - 安装包与 SHA-256 校验值见 [Releases · v3.0.1](https://github.com/DannyMesser/wenrou-classic-release/releases/tag/v3.0.1)。
