# 《小小海贼王》本地离线服务端修复日志 (Fix Log)

- 日期：2026-11-28 ~ 2026-12-02
- 参考依据：Piratestory Wiki / Pockie Pirate Wiki / 百度百科、`onepiece.db` 配置库及客户端 `libOnePiece.so` 协议反汇编
- 涉及核心文件：
  - [`config_loader.py`](file:///D:/AI/work/xiaoxiaohaizei-offline-src/offline-server/config_loader.py)
  - [`server.py`](file:///D:/AI/work/xiaoxiaohaizei-offline-src/offline-server/server.py)

---

## 2026-11-28 ~ 2026-12-02 更新简略总结（v0.14 ~ v0.16）

| 阶段/版本 | 时间 | 核心更新内容 | 验证状态 |
| :--- | :--- | :--- | :--- |
| **v0.14** | 11-28 | 修复白胡子 `4001` 浮点崩溃与结算；重构 All Blue 16 格事件与字段序；拆离首充/礼包码；补齐幽灵岛 `2014` 地图瓦片 `data.tpd.64` 与后续任务链 | `verify_v014.py` 通过 |
| **v0.15** | 11-28 | 清除 `libOnePiece.so` 与 `strings.xml` 中 91 品牌链接/提示；公告加入 QQ 群 `62877905` | `verify_v015.py` 通过 |
| **14 项核心修复** | 11-28~12-02 | 首充 6 件套、通用天赋「冲击」、威望悬赏、贸易/掠夺/刷新、捕鱼限次、决斗场、副本 40%/100% 抽奖与扫荡、贝壳 2 合 1 合成/镶嵌、宝藏 1/10/50 次、守护兽乐园、白胡子首进与轮询降噪 | `verify_14bugs.py` **14/14** |
| **10 项 Wiki 对齐** | 12-02 | 被动栏过滤与船员按级给点、套装/贝壳属性实装、副本双宝箱与自动扫荡重置、训练倍率与多级升级、天赋扣威望、普通/精英战役怪属性还原、试炼真校验、日常 #21/#26、守护兽与征税 | `verify_10bugs_wiki.py` **10/10** |
| **v0.16（7 项联修）** | 12-02 | 职业严格匹配被动、客户端 Patch 保留船员技能页签、训练 `training_exp * 192 * rate`、熔炼发放星石、背包装备显示强化+星级 Hook、七武海擂台防崩、酒馆 `FATE.fate` 刷屏崩溃根治 | `verify_7bugs_round2.py` **7/7** |

---

## 本次修复明细（10 项全量回归对齐）

### 1. 主角被动技能栏与船员按等级分配技能点
- 修复 `_pick_skill_for_slot`、`_build_passive_candidates` 与主角/船员 `skills_list` 序列化：严格过滤 `need_cast = 0 AND is_open = 1 AND COALESCE(is_pet, 0) = 0`，剔除误写入被动栏的主动技能与宠物技能，新领悟限制为一阶被动 (`rank = 1`)。
- 实现 `_calc_companion_skill_points(role, gid, level)`：同伴技能点严格按 `1 + level // 5 - 已花费点数` 计算（每 5 级 +1），并在 `_make_companion_general_amf3`、`_build_skill_awaken_response` 返回。
- 修复 `GENERAL.skillAwaken`、`GENERAL.skillClean`、`GENERAL.skillUp`：通过主角当前 `figure` / `cfg_general_id` 精确区分主角与同名编号伙伴（如 `1002` 佐罗），防止船员领悟/升级误扣或错退主角 `skill_point`；支持字符/整型槽位键解析与升级校验。

### 2. 套装属性实装、贝壳镶嵌加成与 2 合 1 合成规则
- 在 `config_loader.py` 预加载 `cfg_suit` 与 `cfg_VIP`，并扩展 `calc_equip_soul_bonuses()` 与 `apply_pct_shell_bonuses()`：
  - 遍历已穿戴装备 `hole1..hole6` 贝壳（`cfg_item.type = 4`）：百分比属性贝（HP/物攻/魔攻/物防/魔防/速度）按 `effect_value / 10000` 叠加至战斗总属性；暴击/命中/闪避 (`/10`)、格挡/破击/抗暴 (`/100`) 与怒气贝（`effect_type = 17` -> `marole += round(effect_value / 100)`）累加至面板与战斗初始士气，并产出真实 `gem_score`。
  - 统计同 `cfg_suit_id` 穿戴件数，按 `3 / 4 / 5 / 6` 件门槛激活 `add_type1..4 / add_value1..4`，累加面板属性并产出真实 `suit_score`。
- `_build_generals_list`、`_make_companion_general_amf3` 与 `_build_battle_result_response` 全量接入上述装备/贝壳/套装/天赋/守护兽属性与开局士气。
- `ITEM.gemCompose` 与 `ITEM.gemAllCompose` 由错误的 `4 合 1` 改为官方 **2 合 1** 规则。

### 3. 副本宝箱数量（2 个 40%/100%）、可合成全套卷轴及扫荡挂机自动结算重置
- `_build_camp_info_response` 严格只下发 2 个通关宝箱进度状态（40% 与 100%，`get_reward_3 = False`）。
- 清理 `RAID_SCROLL_POOLS` 与 `RAID_SCROLL_ONLY`：补全各等级 7 件套卷轴（含戒指卷轴 `300219..300223` 及能量石 `300224`），移除无法合成的失效物品（`300042..300046`）。
- `_handle_raid_sweep_request._settle_sweep` 在扫荡到期或秒 CD 结算时自动领取未领的 40% & 100% 宝箱并写入背包，随后清零该副本关卡星级与领取标记以重置副本进度。

### 4. 船员训练 2 倍 / 3 倍与连续多级提升
- `MANOR.trainingStart` 对照客户端 `CDlgBMTrainBegin` 协议与 `cfg_VIP.training_ratio_max`，将 `ratioType` 修正为 `0 = 100%`（免费）、`1 = 200%`（20 金币）、`2 = 300%`（50 金币）。
- 新增 `_grant_companion_exp` 按 `cfg_level_experience` 循环计算多级升级（上限为主角等级），替换 `_build_training_response`、`MANOR.trainingStop` 与 `MANOR.jump`（叠加 `cfg_VIP.jump_ratio`）原先每次最多升 1 级的错误限制。

### 5. 主角天赋升级消耗威望
- 修复 `_handle_talent_request` 的主角天赋分支（`is_role_talent`）：由错误的校验与扣除 `copper` 改为校验与扣除 `prestige`（威望，数值读取 `cfg_talent_level.cost_value`），并在回包中返回最新 `prestige`。

### 6. 全量普通战役与精英战役敌人属性还原
- 在 `_build_battle_result_response` 查询 `cfg_army` 获取真实 `cfg_army_id` 后，优先检索 `cfg_army_monster (position, cfg_monster_id)` -> 按主键精确查询 `cfg_monster.cfg_monster_id`（覆盖全部 1,723+ 普通/精英及试炼军团），并在 `_execute_unit_turn` 中纳入物攻/魔攻与 `phy_def` / `spe_def`、速度、暴击、初始士气，战场星级按己方阵亡人数真实评定并记录 `passed_camps`。

### 7. 试炼挑战真实条件校验与配置表奖励发放
- 在 `_eval_trial_condition` & `_handle_trail_request` 中真实校验 `cfg_trail` 全部 23 条试炼的等级要求、前置解锁、`type 2`（通关战役）、`type 3`（持有指定等级品质装备）、`type 4`（装备强化等级）、`type 5`（天赋总点数）、`type 6`（招募船员数）、`type 7`（船员成长系数评级）、`type 8`（击败试炼 Boss 获得 3 星）。
- 未达标调用 `TASK.trailReward` 返回 `error_code = 0` 拒绝发奖；达标后按 `cfg_trail.reward_item_1..4` 与 `item_amount_1..4` 发放真实道具。

### 8. 日常任务：购买活力 (#21) 与守护兽培养 (#26)
- `_handle_action_point_charge` 接入 `cfg_VIP.ap_charge` 每日限购上限，修复毫秒级 `server_time` 并记录 `_record_daily_action(21)`；移除 `_handle_reward_action_point` 中误写 `_record_daily_action(18)` 的冲突。
- 守护兽喂养（`petFeed`）与洗髓培养（`petPolish`）均记录 `_record_daily_action(26)`，互动骰子（`petTrain`）记录 `_record_daily_action(22)`。

### 9. 守护兽系统机制对齐 Wiki / DB
- `_add_pet_exp` 修复 `cfg_pet_level` 列名错误（`need_experience` -> `need_exp`）。
- 拆分 `PETBIRTH`（孵化兽蛋：置 `is_birth = 1` 且保留原等级，不重置 1 级）与 `PETREBIRTH`（60 级/80 级一二转进化：重置 1 级、提升品质与成长上限）。
- `PETUSE` 按 `cfg_item.effect_type / effect_value` 解析技能书（写入真实 `cfgSkillId = 60001..60012` 并检查 `skill_slot` 上限）与经验卡数值。
- `PETTRAIN` 还原 3 格互动掷骰（#22），`PETFEED` 同步提升经验与五围成长（#26），`PETSKILLSLOT` 解锁技能格至 5 格，`ADVENTURE` 修复 `cfg_adventure_combine.combine` SQL 查询并扣除对应等级银币手续费（#27）。

### 10. 民居征税银币数值与 VIP 次数上限
- `_handle_manor_request` 中 `MANOR.tax` 与默认面板信息对齐 `OPDataManager::onTax`：接入 `cfg_VIP.tax_max` 每日次数上限，银币收益按 `1500 + level * 450` 计算（强征模式 2 倍收益并递增消耗金币 `2 * (tax_count_today + 1)`），返回完整 `tax_money`、`tax_max_count`、`tax_left_count`、`tax_count_today` 与 `server_time`。

---

## 自动化协议回归验证结果
- 语法编译检查：`D:\AI\work\xxhz\runtime\python.exe -m py_compile` (`config_loader.py`, `server.py`) 通过。
- 专项 10 项全链路 HTTP AMF3 测试 [`verify_10bugs_wiki.py`](file:///D:/AI/work/x/verify_10bugs_wiki.py)：**10 / 10 PASS**。
- 原 14 项兼容性回归测试 [`verify_14bugs.py`](file:///D:/AI/work/x/verify_14bugs.py)：**14 / 14 PASS**。

---

## 本次修复明细（第 2 轮 7 项端到端修复 & APK v0.16）

- 涉及客户端构建与补丁：
  - [`libOnePiece.so`](file:///D:/AI/work/xiaoxiaohaizei-offline-repack/lib/armeabi/libOnePiece.so)（补丁工具 [`patch_so_v016.py`](file:///D:/AI/work/x/patch_so_v016.py)）
  - [`gui.ini`](file:///D:/AI/work/xiaoxiaohaizei-offline-repack/assets/Env/ini/gui.ini) / [`gui_hd.ini`](file:///D:/AI/work/xiaoxiaohaizei-offline-repack/assets/Env/ini/gui_hd.ini)
  - 输出发布包：`xiaoxiaohaizei-offline-v0.16.apk`（`versionCode 1026`，`versionName 0.16`）

### 1. 主角与全体船员按职业严格匹配被动技能
- 在 `server.py` 新增 `JOB_SKILL_PREFIX`、` _normalize_job_id`、`_resolve_general_job_and_starter` 与 `_get_valid_job_passives`：剑豪 `10001 -> 11xxx`、狙击手 `10002 -> 12xxx`、航海士 `10003 -> 13xxx`、船医 `10004 -> 14xxx`，过滤非本职业前缀及主动/宠物技能。
- 更新 `_pick_skill_for_slot`、`_build_passive_candidates`（同步覆盖 `PROTAGONIST_CONFIG` 键值与模板 `cfg_id` 如 `10034020` 及已招募船员）、`_build_generals_list`、`_make_companion_general_amf3` 与 `SKILLAWAKEN`，自动清洗错配历史技能槽位。

### 2. 船员领悟/升级被动技能保持停留在当前船员页签（客户端 + 服务端）
- 服务端 `SKILLAWAKEN` 与 `SKILLUP` 回包统一补充 `error_code = -1` 及当前操作的 `general_id`。
- 客户端反汇编确认 `CDlgBoatmanList::OnNetPackage` (`0x00475f64`) 触发刷新时错误调用 `initBMList` (`0x476614`) 导致 `SetCurSel(0)` 跳回主角；已将 `0x00475f64` 原地改写为 `bl #0x477728`（`RefreshBMlist`），保留当前选中船员索引。

### 3. 船员训练基础经验与倍率、消耗修正
- 在 `config_loader.py` 新增 `PRESTIGE_CFG` 与 `get_prestige_cfg(officium)`，预加载 `cfg_level_prestige`（含 `training_exp`、`general_amount` 等字段）。
- `MANOR.trainingStart`、`MANOR.trainingStop`、`MANOR.jump` 统一按 `get_prestige_cfg(officium)["training_exp"] * 192 * rate` 计算 1x/2x/3x 训练经验，对应金币消耗 `0 / 50 / 100`，突飞银币按 `30 * officium^2 + 1000 * officium + 4000` 结算。

### 4. 熔炼装备未获得实际星石 Bug 修复
- 拆分 `ITEM.rise` 与 `ITEM.forge` 分支：`ITEM.rise` 独立递增装备升星 `rise` 字段（`+0x14`）并返回 `rise_success = True`。
- 修复 `ITEM.melt`：按装备品质发放对应星石道具 `300092..300095`（兼容 `rise >= 11` 或 `level >= 50` 高阶规则）及银币并写入 `rewards` 展示列表。

### 5. 背包界面角色身上显示装备强化等级与套装星级（客户端）
- 启用 `gui.ini` / `gui_hd.ini` 中 `[1016-1032..1037]`（`kbbtn..kbbtn6`）文本样式属性。
- 利用死代码段 `DownLoadFileProcess::StartFileProcessEv` (`0x0043cbd8`) 编写 8 字节栈对齐 ARM Hook，拦截 `CDlgPGeneralInfo::initEquipment` (`0x005985c4`) 与清理循环 (`0x0059743c`)，读取 `USER_ITEM` 强化 `level (+0x08)` 与星级 `rise (+0x14)` 格式化为 `"+%d %d星"` / `"+%d"` 并调用 `CCtrlButton::SetWindowText` (`0x881b0d`) 实时显示于装备格上。

### 6. 七武海擂台战斗崩溃修复
- 修复 `ROLE.challenge` 返回完整 7 席七武海擂主清单。
- 修复 `ROLE.challengeBattle`：由原先错误传入不存在的 `camp_id = 10101`（导致客户端 `FindCfg_Camp(10101) == NULL` 崩溃）改为 `arena_mode = True` 走安全 `WARLORD_OPPONENTS` 竞技场对阵包（`camp_id = 1`、`arena_battle = 1`、`is_npc = False`）。

### 7. 打开酒馆招募界面 `FATE.fate` / `SCENE` 无限刷屏至崩溃修复
- 根因定位：`_build_fate_response` 缺失 `error_code = -1` 导致客户端 `OPDataManager::onFate` 判定失败并高速重发 `FATE.fate`、`SCENE.scene` 与 `SCENE.allCooldown` 死循环。
- 补全 `_build_fate_response` 的 `error_code = -1` 及完整 `opFateData` 字段；在 `dispatch_amf` 规范化 `COM.ARTHUR.SERVER.NET.SERVICES.IMPL.` 前缀，将 `FATE.FATE`、`SCENE.SCENE`、`SCENE.ALLCOOLDOWN` 纳入 `_POLL_THROTTLE_OPS` 节流并用 `_is_poll_quiet()` 静默高频日志输出。

---

## 本轮自动化验证结果（v0.16）
- 语法编译检查 (`py -3 -m py_compile server.py config_loader.py`)：**通过**。
- 本轮专项 7 项 HTTP AMF3 测试 [`verify_7bugs_round2.py`](file:///D:/AI/work/x/verify_7bugs_round2.py)：**7 / 7 PASS**。
- 专项 10 项全链路 HTTP AMF3 测试 [`verify_10bugs_wiki.py`](file:///D:/AI/work/x/verify_10bugs_wiki.py)：**10 / 10 PASS**。
- 原 14 项兼容性回归测试 [`verify_14bugs.py`](file:///D:/AI/work/x/verify_14bugs.py)：**14 / 14 PASS**。
