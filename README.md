# 工作日高峰限流（astrbot_plugin_workhour_guard）

工作日高峰时段直接回一句话，不调用大模型，帮你省 token。节假日走中国大陆法定节假日日历，周末和调休都算得清；时段、提示语、紧急额度都能在 WebUI 里改。

## 功能

- **工作日高峰拦截**：命中所配置时段的对话，直接回复提示语，**不请求模型**。
- **节假日日历**：数据来自 [timor.tech](https://timor.tech/api/holiday/)（按年缓存 7 天），法定节假日放行、调休补班按真实工作日算。
- **时段预设**：内置 4 套预设，一键套用：
  | 预设 | 说明 |
  | --- | --- |
  | `deepseek` DeepSeek 官方高峰 | 工作日 09:00–12:00、14:00–18:00 |
  | `deepseek_offpeak` DeepSeek 优惠时段之外 | 工作日 08:30–24:00 与 00:00–00:30 |
  | `office` 全天办公时段 | 工作日 09:00–18:00 |
  | `evening` 晚间高峰 | 每天 19:00–23:00（不看节假日） |
- **逐段提示语**：每个时段可以单独写一句回复；留空就用全局提示语。
- **紧急对话（v1.1.0 新增）**：限流时段内用指令临时解锁，默认上限 100 万 token，从解锁那一刻开始计，用满自动恢复限流。
- **可视化设置页**：AstrBot「插件页」里的「工作日高峰限流」视图，能改时段、套预设、改提示语、改紧急额度和话术。
- **管理指令**：`/workhour` 查看状态，`/workhour reload` 强制刷新节假日缓存。

## 安装

1. 把插件目录放到 `AstrBot/data/plugins/astrbot_plugin_workhour_guard`。
2. 装依赖（`aiohttp`、`sqlalchemy` 已随 AstrBot 自带，无需额外安装）。
3. 在 AstrBot WebUI「插件管理」里启用，或重启 AstrBot。
4. 打开「插件页 → 工作日高峰限流」调整设置。

## 快速开始

默认配置就是 DeepSeek 高峰预设：工作日 09:00–12:00、14:00–18:00 拦截，回复“现在是工作日高峰时段，Token昂贵，建议在本日0:00-9:00或18:00-24:00使用哦”。

想改成别的时间：打开设置页 → 点预设，或直接编辑时段表 → 保存。

## 配置项

| 键 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | 是否启用限流 |
| `message` | string | 见上 | 全局提示语（时段没单独写时用） |
| `windows` | list | 工作日 09:00–12:00、14:00–18:00 | 拦截时段列表，见下 |
| `preset` | string | `deepseek` | 当前预设名，`custom` 表示自定义 |
| `timezone` | string | `Asia/Shanghai` | 判断工作日与时段用的时区 |
| `allow_admins` | bool | `true` | 管理员不受限流影响 |
| `makeup_weekends_count_as_workday` | bool | `false` | 调休补班的周末是否也算工作日 |
| `test_force_block` | bool | `false` | 调试用：无视时间一律拦截，**测完记得关** |
| `emergency.enabled` | bool | `true` | 允许紧急对话 |
| `emergency.command` | string | `紧急对话` | 解锁指令名 |
| `emergency.token_cap` | int | `200000` | 解锁后 token 上限 |
| `emergency.admin_only` | bool | `true` | 只有管理员能解锁 |
| `emergency.message_unlocked` | string | 见下 | 解锁成功提示，`{cap}` 替换为额度 |
| `emergency.message_exhausted` | string | 见下 | 额度用尽提示，`{cap}` 替换为额度 |
| `emergency.message_already` | string | 见下 | 重复解锁提示，`{remain}` 替换为剩余额度 |
| `emergency.message_denied` | string | 见下 | 无权限提示 |

`windows` 每一项：

```json
{ "start": "09:00", "end": "12:00", "days": "workday", "message": "" }
```

- `start` / `end`：24 小时制 `HH:MM`，左闭右开（`09:00` 开始拦，`12:00` 起放行）。
- `days`：`workday` 仅工作日生效（节假日不算），`everyday` 每天生效。
- `message`：该时段的提示语，留空用全局 `message`。
- 老配置里的 `"09:00-12:00"` 字符串写法仍然兼容，会按 `workday` 处理。

## 紧急对话

限流时段内，管理员发送：

```
/紧急对话
```

机器人回复“好，给你开了临时紧急通道，这次额度 1,000,000 tokens”，随后该会话的对话正常走模型。额度按**该会话从解锁时刻起**的 token 用量累计（输入未命中缓存 + 输入命中缓存 + 输出，取自 AstrBot 的 `chat_usage` 表），每 20 秒巡检一次，用满后自动收回并通知会话。

其他用法：

```
/紧急对话 状态     # 看已用 / 上限
/紧急对话 关闭     # 手动收回
```

- 解锁状态按会话（`unified_msg_origin`）隔离，群聊和私聊互不影响。
- 不在限流时段发指令时只提示“现在不在限流时段，不用开紧急通道”，不会开启。
- 管理员在群里发指令，解锁的是**这个群**的会话；WebUI 内置对话按管理员处理，方便在后台直接测。
- 配置了 `admin_only: false` 时任何用户都能解锁，慎用。
- 状态存在插件目录 `emergency_state.json`，重启 AstrBot 不丢；额度按绝对时间结算，重启后继续累计。

## 指令

| 指令 | 权限 | 说明 |
| --- | --- | --- |
| `/workhour` | 管理员 | 查看当前时间、今天类型、时段、是否拦截 |
| `/workhour reload` | 管理员 | 清掉本年度缓存并从 timor.tech 重新拉取 |
| `/紧急对话` | 见配置 | 限流时段内解锁临时通道 |
| `/紧急对话 状态` | 见配置 | 查看剩余额度 |
| `/紧急对话 关闭` | 见配置 | 手动恢复限流 |

## 设置页

插件页「工作日高峰限流」提供：

- 当前状态：现在时间、今天是否工作日、是否拦截、命中的时段；
- 预设：4 套内置预设一键套用；
- 时段表：增删时段、改起止时间、选生效日、写该时段提示语；
- 全局提示语；
- 紧急对话：开关、指令名、token 上限、四条话术；
- 正在生效的紧急通道列表（带进度条，可单条清掉）；
- 其他：启用开关、管理员豁免、补班判定、调试强制拦截、时区。

设置页调用的是插件自己注册的接口：`/api/plug/astrbot_plugin_workhour_guard/{state|save|preset|emergency/reset}`，只有登录 WebUI 的人能访问。

## 工作原理

1. 插件以 `priority=1` 注册 `EventMessageType.ALL` 消息钩子。
2. 每个事件先判断：管理员豁免 → 是否处于拦截时段（工作日 / 每天）→ 是否在紧急通道中。
3. 命中拦截：`event.stop_event()` 并 `yield plain_result(提示语)`，AstrBot 不会进入模型调用。
4. 命中紧急通道：直接放行，由 AstrBot 正常记账；后台任务定期核对额度。
5. 判断工作日：先看 timor.tech 当年日历（节假日返回 `false`、补班返回 `true`），查不到就按周一至周五。

## 节假日数据

- 接口：`https://timor.tech/api/holiday/year/{year}`，每年一份。
- 缓存：`holiday_cache/holiday_{year}.json`，7 天后自动重拉；启动时会预加载今年和明年。
- 接口失败时**放行**（宁可不拦也不能把机器人弄哑），并在日志里留 warning。
- 跨年时新一年的日历没发布前，1 月 1 日会先按“工作日若无数据按周一~周五”处理。

## 常见问题

**Q：为什么节假日照样拦？**
A：先确认 `timezone` 对不对；再看 `/workhour` 输出里“今天”的类型，以及日志里是否加载了对应年份的节假日数据。数据没拉到时会退回“周一到周五”判断。

**Q：为什么管理员还能聊？**
A：`allow_admins` 默认 `true`，管理员（含 AstrBot 配置里的 `admins_id`，以及平台角色为 `admin` 的用户）不受限流。要连管理员一起拦就关掉它。

**Q：紧急对话用的是什么 token 数？**
A：AstrBot `chat_usage` 表里该会话从解锁时刻起的 `token_input_other + token_input_cached + token_output`。不同 provider 记账略有差异，但和“token 消耗”口径一致。

**Q：改完设置要重启吗？**
A：不用，设置页保存后立即生效；只有改插件代码才需要重载插件。

## 更新日志

- **1.1.0**：新增可视化设置页、时段预设、逐段提示语、紧急对话（token 额度 + 自动恢复）、补班周末开关、`/workhour` 状态指令。
- **1.0.0**：工作日高峰拦截、节假日日历缓存、固定提示语、管理员豁免。

## 许可

MIT

# 工作日高峰限流（astrbot_plugin_workhour_guard）

工作日高峰时段直接回一句话，不调用大模型，帮你省 token。节假日走中国大陆法定节假日日历，周末和调休都算得清；时段、提示语、紧急额度都能在 WebUI 里改。

## 功能

- **工作日高峰拦截**：命中所配置时段的对话，直接回复提示语，**不请求模型**。
- **节假日日历**：数据来自 [timor.tech](https://timor.tech/api/holiday/)（按年缓存 7 天），法定节假日放行、调休补班按真实工作日算。
- **时段预设**：内置 4 套预设，一键套用：
  | 预设 | 说明 |
  | --- | --- |
  | `deepseek` DeepSeek 官方高峰 | 工作日 09:00–12:00、14:00–18:00 |
  | `deepseek_offpeak` DeepSeek 优惠时段之外 | 工作日 08:30–24:00 与 00:00–00:30 |
  | `office` 全天办公时段 | 工作日 09:00–18:00 |
  | `evening` 晚间高峰 | 每天 19:00–23:00（不看节假日） |
- **逐段提示语**：每个时段可以单独写一句回复；留空就用全局提示语。
- **紧急对话（v1.1.0 新增）**：限流时段内用指令临时解锁，默认上限 100 万 token，从解锁那一刻开始计，用满自动恢复限流。
- **可视化设置页**：AstrBot「插件页」里的「工作日高峰限流」视图，能改时段、套预设、改提示语、改紧急额度和话术。
- **管理指令**：`/workhour` 查看状态，`/workhour reload` 强制刷新节假日缓存。

## 安装

1. 把插件目录放到 `AstrBot/data/plugins/astrbot_plugin_workhour_guard`。
2. 装依赖（`aiohttp`、`sqlalchemy` 已随 AstrBot 自带，无需额外安装）。
3. 在 AstrBot WebUI「插件管理」里启用，或重启 AstrBot。
4. 打开「插件页 → 工作日高峰限流」调整设置。

## 快速开始

默认配置就是 DeepSeek 高峰预设：工作日 09:00–12:00、14:00–18:00 拦截，回复“现在是工作日高峰时段，Token昂贵，建议在本日0:00-9:00或18:00-24:00使用哦”。

想改成别的时间：打开设置页 → 点预设，或直接编辑时段表 → 保存。

## 配置项

| 键 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | 是否启用限流 |
| `message` | string | 见上 | 全局提示语（时段没单独写时用） |
| `windows` | list | 工作日 09:00–12:00、14:00–18:00 | 拦截时段列表，见下 |
| `preset` | string | `deepseek` | 当前预设名，`custom` 表示自定义 |
| `timezone` | string | `Asia/Shanghai` | 判断工作日与时段用的时区 |
| `allow_admins` | bool | `true` | 管理员不受限流影响 |
| `makeup_weekends_count_as_workday` | bool | `false` | 调休补班的周末是否也算工作日 |
| `test_force_block` | bool | `false` | 调试用：无视时间一律拦截，**测完记得关** |
| `emergency.enabled` | bool | `true` | 允许紧急对话 |
| `emergency.command` | string | `紧急对话` | 解锁指令名 |
| `emergency.token_cap` | int | `200000` | 解锁后 token 上限 |
| `emergency.admin_only` | bool | `true` | 只有管理员能解锁 |
| `emergency.message_unlocked` | string | 见下 | 解锁成功提示，`{cap}` 替换为额度 |
| `emergency.message_exhausted` | string | 见下 | 额度用尽提示，`{cap}` 替换为额度 |
| `emergency.message_already` | string | 见下 | 重复解锁提示，`{remain}` 替换为剩余额度 |
| `emergency.message_denied` | string | 见下 | 无权限提示 |

`windows` 每一项：

```json
{ "start": "09:00", "end": "12:00", "days": "workday", "message": "" }
```

- `start` / `end`：24 小时制 `HH:MM`，左闭右开（`09:00` 开始拦，`12:00` 起放行）。
- `days`：`workday` 仅工作日生效（节假日不算），`everyday` 每天生效。
- `message`：该时段的提示语，留空用全局 `message`。
- 老配置里的 `"09:00-12:00"` 字符串写法仍然兼容，会按 `workday` 处理。

## 紧急对话

限流时段内，管理员发送：

```
/紧急对话
```

机器人回复“好，给你开了临时紧急通道，这次额度 1,000,000 tokens”，随后该会话的对话正常走模型。额度按**该会话从解锁时刻起**的 token 用量累计（输入未命中缓存 + 输入命中缓存 + 输出，取自 AstrBot 的 `chat_usage` 表），每 20 秒巡检一次，用满后自动收回并通知会话。

其他用法：

```
/紧急对话 状态     # 看已用 / 上限
/紧急对话 关闭     # 手动收回
```

- 解锁状态按会话（`unified_msg_origin`）隔离，群聊和私聊互不影响。
- 不在限流时段发指令时只提示“现在不在限流时段，不用开紧急通道”，不会开启。
- 管理员在群里发指令，解锁的是**这个群**的会话；WebUI 内置对话按管理员处理，方便在后台直接测。
- 配置了 `admin_only: false` 时任何用户都能解锁，慎用。
- 状态存在插件目录 `emergency_state.json`，重启 AstrBot 不丢；额度按绝对时间结算，重启后继续累计。

## 指令

| 指令 | 权限 | 说明 |
| --- | --- | --- |
| `/workhour` | 管理员 | 查看当前时间、今天类型、时段、是否拦截 |
| `/workhour reload` | 管理员 | 清掉本年度缓存并从 timor.tech 重新拉取 |
| `/紧急对话` | 见配置 | 限流时段内解锁临时通道 |
| `/紧急对话 状态` | 见配置 | 查看剩余额度 |
| `/紧急对话 关闭` | 见配置 | 手动恢复限流 |

## 设置页

插件页「工作日高峰限流」提供：

- 当前状态：现在时间、今天是否工作日、是否拦截、命中的时段；
- 预设：4 套内置预设一键套用；
- 时段表：增删时段、改起止时间、选生效日、写该时段提示语；
- 全局提示语；
- 紧急对话：开关、指令名、token 上限、四条话术；
- 正在生效的紧急通道列表（带进度条，可单条清掉）；
- 其他：启用开关、管理员豁免、补班判定、调试强制拦截、时区。

设置页调用的是插件自己注册的接口：`/api/plug/astrbot_plugin_workhour_guard/{state|save|preset|emergency/reset}`，只有登录 WebUI 的人能访问。

## 工作原理

1. 插件以 `priority=1` 注册 `EventMessageType.ALL` 消息钩子。
2. 每个事件先判断：管理员豁免 → 是否处于拦截时段（工作日 / 每天）→ 是否在紧急通道中。
3. 命中拦截：`event.stop_event()` 并 `yield plain_result(提示语)`，AstrBot 不会进入模型调用。
4. 命中紧急通道：直接放行，由 AstrBot 正常记账；后台任务定期核对额度。
5. 判断工作日：先看 timor.tech 当年日历（节假日返回 `false`、补班返回 `true`），查不到就按周一至周五。

## 节假日数据

- 接口：`https://timor.tech/api/holiday/year/{year}`，每年一份。
- 缓存：`holiday_cache/holiday_{year}.json`，7 天后自动重拉；启动时会预加载今年和明年。
- 接口失败时**放行**（宁可不拦也不能把机器人弄哑），并在日志里留 warning。
- 跨年时新一年的日历没发布前，1 月 1 日会先按“工作日若无数据按周一~周五”处理。

## 常见问题

**Q：为什么节假日照样拦？**
A：先确认 `timezone` 对不对；再看 `/workhour` 输出里“今天”的类型，以及日志里是否加载了对应年份的节假日数据。数据没拉到时会退回“周一到周五”判断。

**Q：为什么管理员还能聊？**
A：`allow_admins` 默认 `true`，管理员（含 AstrBot 配置里的 `admins_id`，以及平台角色为 `admin` 的用户）不受限流。要连管理员一起拦就关掉它。

**Q：紧急对话用的是什么 token 数？**
A：AstrBot `chat_usage` 表里该会话从解锁时刻起的 `token_input_other + token_input_cached + token_output`。不同 provider 记账略有差异，但和“token 消耗”口径一致。

**Q：改完设置要重启吗？**
A：不用，设置页保存后立即生效；只有改插件代码才需要重载插件。

## 更新日志

- **1.1.0**：新增可视化设置页、时段预设、逐段提示语、紧急对话（token 额度 + 自动恢复）、补班周末开关、`/workhour` 状态指令。
- **1.0.0**：工作日高峰拦截、节假日日历缓存、固定提示语、管理员豁免。

## 许可

MIT

# 工作日高峰限流（astrbot_plugin_workhour_guard）

工作日高峰时段直接回一句话，不调用大模型，帮你省 token。节假日走中国大陆法定节假日日历，周末和调休都算得清；时段、提示语、紧急额度都能在 WebUI 里改。

## 功能

- **工作日高峰拦截**：命中所配置时段的对话，直接回复提示语，**不请求模型**。
- **节假日日历**：数据来自 [timor.tech](https://timor.tech/api/holiday/)（按年缓存 7 天），法定节假日放行、调休补班按真实工作日算。
- **时段预设**：内置 4 套预设，一键套用：
  | 预设 | 说明 |
  | --- | --- |
  | `deepseek` DeepSeek 官方高峰 | 工作日 09:00–12:00、14:00–18:00 |
  | `deepseek_offpeak` DeepSeek 优惠时段之外 | 工作日 08:30–24:00 与 00:00–00:30 |
  | `office` 全天办公时段 | 工作日 09:00–18:00 |
  | `evening` 晚间高峰 | 每天 19:00–23:00（不看节假日） |
- **逐段提示语**：每个时段可以单独写一句回复；留空就用全局提示语。
- **紧急对话（v1.1.0 新增）**：限流时段内用指令临时解锁，默认上限 100 万 token，从解锁那一刻开始计，用满自动恢复限流。
- **可视化设置页**：AstrBot「插件页」里的「工作日高峰限流」视图，能改时段、套预设、改提示语、改紧急额度和话术。
- **管理指令**：`/workhour` 查看状态，`/workhour reload` 强制刷新节假日缓存。

## 安装

1. 把插件目录放到 `AstrBot/data/plugins/astrbot_plugin_workhour_guard`。
2. 装依赖（`aiohttp`、`sqlalchemy` 已随 AstrBot 自带，无需额外安装）。
3. 在 AstrBot WebUI「插件管理」里启用，或重启 AstrBot。
4. 打开「插件页 → 工作日高峰限流」调整设置。

## 快速开始

默认配置就是 DeepSeek 高峰预设：工作日 09:00–12:00、14:00–18:00 拦截，回复“现在是工作日高峰时段，Token昂贵，建议在本日0:00-9:00或18:00-24:00使用哦”。

想改成别的时间：打开设置页 → 点预设，或直接编辑时段表 → 保存。

## 配置项

| 键 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | 是否启用限流 |
| `message` | string | 见上 | 全局提示语（时段没单独写时用） |
| `windows` | list | 工作日 09:00–12:00、14:00–18:00 | 拦截时段列表，见下 |
| `preset` | string | `deepseek` | 当前预设名，`custom` 表示自定义 |
| `timezone` | string | `Asia/Shanghai` | 判断工作日与时段用的时区 |
| `allow_admins` | bool | `true` | 管理员不受限流影响 |
| `makeup_weekends_count_as_workday` | bool | `false` | 调休补班的周末是否也算工作日 |
| `test_force_block` | bool | `false` | 调试用：无视时间一律拦截，**测完记得关** |
| `emergency.enabled` | bool | `true` | 允许紧急对话 |
| `emergency.command` | string | `紧急对话` | 解锁指令名 |
| `emergency.token_cap` | int | `200000` | 解锁后 token 上限 |
| `emergency.admin_only` | bool | `true` | 只有管理员能解锁 |
| `emergency.message_unlocked` | string | 见下 | 解锁成功提示，`{cap}` 替换为额度 |
| `emergency.message_exhausted` | string | 见下 | 额度用尽提示，`{cap}` 替换为额度 |
| `emergency.message_already` | string | 见下 | 重复解锁提示，`{remain}` 替换为剩余额度 |
| `emergency.message_denied` | string | 见下 | 无权限提示 |

`windows` 每一项：

```json
{ "start": "09:00", "end": "12:00", "days": "workday", "message": "" }
```

- `start` / `end`：24 小时制 `HH:MM`，左闭右开（`09:00` 开始拦，`12:00` 起放行）。
- `days`：`workday` 仅工作日生效（节假日不算），`everyday` 每天生效。
- `message`：该时段的提示语，留空用全局 `message`。
- 老配置里的 `"09:00-12:00"` 字符串写法仍然兼容，会按 `workday` 处理。

## 紧急对话

限流时段内，管理员发送：

```
/紧急对话
```

机器人回复“好，给你开了临时紧急通道，这次额度 1,000,000 tokens”，随后该会话的对话正常走模型。额度按**该会话从解锁时刻起**的 token 用量累计（输入未命中缓存 + 输入命中缓存 + 输出，取自 AstrBot 的 `chat_usage` 表），每 20 秒巡检一次，用满后自动收回并通知会话。

其他用法：

```
/紧急对话 状态     # 看已用 / 上限
/紧急对话 关闭     # 手动收回
```

- 解锁状态按会话（`unified_msg_origin`）隔离，群聊和私聊互不影响。
- 不在限流时段发指令时只提示“现在不在限流时段，不用开紧急通道”，不会开启。
- 管理员在群里发指令，解锁的是**这个群**的会话；WebUI 内置对话按管理员处理，方便在后台直接测。
- 配置了 `admin_only: false` 时任何用户都能解锁，慎用。
- 状态存在插件目录 `emergency_state.json`，重启 AstrBot 不丢；额度按绝对时间结算，重启后继续累计。

## 指令

| 指令 | 权限 | 说明 |
| --- | --- | --- |
| `/workhour` | 管理员 | 查看当前时间、今天类型、时段、是否拦截 |
| `/workhour reload` | 管理员 | 清掉本年度缓存并从 timor.tech 重新拉取 |
| `/紧急对话` | 见配置 | 限流时段内解锁临时通道 |
| `/紧急对话 状态` | 见配置 | 查看剩余额度 |
| `/紧急对话 关闭` | 见配置 | 手动恢复限流 |

## 设置页

插件页「工作日高峰限流」提供：

- 当前状态：现在时间、今天是否工作日、是否拦截、命中的时段；
- 预设：4 套内置预设一键套用；
- 时段表：增删时段、改起止时间、选生效日、写该时段提示语；
- 全局提示语；
- 紧急对话：开关、指令名、token 上限、四条话术；
- 正在生效的紧急通道列表（带进度条，可单条清掉）；
- 其他：启用开关、管理员豁免、补班判定、调试强制拦截、时区。

设置页调用的是插件自己注册的接口：`/api/plug/astrbot_plugin_workhour_guard/{state|save|preset|emergency/reset}`，只有登录 WebUI 的人能访问。

## 工作原理

1. 插件以 `priority=1` 注册 `EventMessageType.ALL` 消息钩子。
2. 每个事件先判断：管理员豁免 → 是否处于拦截时段（工作日 / 每天）→ 是否在紧急通道中。
3. 命中拦截：`event.stop_event()` 并 `yield plain_result(提示语)`，AstrBot 不会进入模型调用。
4. 命中紧急通道：直接放行，由 AstrBot 正常记账；后台任务定期核对额度。
5. 判断工作日：先看 timor.tech 当年日历（节假日返回 `false`、补班返回 `true`），查不到就按周一至周五。

## 节假日数据

- 接口：`https://timor.tech/api/holiday/year/{year}`，每年一份。
- 缓存：`holiday_cache/holiday_{year}.json`，7 天后自动重拉；启动时会预加载今年和明年。
- 接口失败时**放行**（宁可不拦也不能把机器人弄哑），并在日志里留 warning。
- 跨年时新一年的日历没发布前，1 月 1 日会先按“工作日若无数据按周一~周五”处理。

## 常见问题

**Q：为什么节假日照样拦？**
A：先确认 `timezone` 对不对；再看 `/workhour` 输出里“今天”的类型，以及日志里是否加载了对应年份的节假日数据。数据没拉到时会退回“周一到周五”判断。

**Q：为什么管理员还能聊？**
A：`allow_admins` 默认 `true`，管理员（含 AstrBot 配置里的 `admins_id`，以及平台角色为 `admin` 的用户）不受限流。要连管理员一起拦就关掉它。

**Q：紧急对话用的是什么 token 数？**
A：AstrBot `chat_usage` 表里该会话从解锁时刻起的 `token_input_other + token_input_cached + token_output`。不同 provider 记账略有差异，但和“token 消耗”口径一致。

**Q：改完设置要重启吗？**
A：不用，设置页保存后立即生效；只有改插件代码才需要重载插件。

## 更新日志

- **1.1.0**：新增可视化设置页、时段预设、逐段提示语、紧急对话（token 额度 + 自动恢复）、补班周末开关、`/workhour` 状态指令。
- **1.0.0**：工作日高峰拦截、节假日日历缓存、固定提示语、管理员豁免。

## 许可

MIT

# 工作日高峰限流（astrbot_plugin_workhour_guard）

工作日高峰时段直接回一句话，不调用大模型，帮你省 token。节假日走中国大陆法定节假日日历，周末和调休都算得清；时段、提示语、紧急额度都能在 WebUI 里改。

## 功能

- **工作日高峰拦截**：命中所配置时段的对话，直接回复提示语，**不请求模型**。
- **节假日日历**：数据来自 [timor.tech](https://timor.tech/api/holiday/)（按年缓存 7 天），法定节假日放行、调休补班按真实工作日算。
- **时段预设**：内置 4 套预设，一键套用：
  | 预设 | 说明 |
  | --- | --- |
  | `deepseek` DeepSeek 官方高峰 | 工作日 09:00–12:00、14:00–18:00 |
  | `deepseek_offpeak` DeepSeek 优惠时段之外 | 工作日 08:30–24:00 与 00:00–00:30 |
  | `office` 全天办公时段 | 工作日 09:00–18:00 |
  | `evening` 晚间高峰 | 每天 19:00–23:00（不看节假日） |
- **逐段提示语**：每个时段可以单独写一句回复；留空就用全局提示语。
- **紧急对话（v1.1.0 新增）**：限流时段内用指令临时解锁，默认上限 100 万 token，从解锁那一刻开始计，用满自动恢复限流。
- **可视化设置页**：AstrBot「插件页」里的「工作日高峰限流」视图，能改时段、套预设、改提示语、改紧急额度和话术。
- **管理指令**：`/workhour` 查看状态，`/workhour reload` 强制刷新节假日缓存。

## 安装

1. 把插件目录放到 `AstrBot/data/plugins/astrbot_plugin_workhour_guard`。
2. 装依赖（`aiohttp`、`sqlalchemy` 已随 AstrBot 自带，无需额外安装）。
3. 在 AstrBot WebUI「插件管理」里启用，或重启 AstrBot。
4. 打开「插件页 → 工作日高峰限流」调整设置。

## 快速开始

默认配置就是 DeepSeek 高峰预设：工作日 09:00–12:00、14:00–18:00 拦截，回复“现在是工作日高峰时段，Token昂贵，建议在本日0:00-9:00或18:00-24:00使用哦”。

想改成别的时间：打开设置页 → 点预设，或直接编辑时段表 → 保存。

## 配置项

| 键 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | 是否启用限流 |
| `message` | string | 见上 | 全局提示语（时段没单独写时用） |
| `windows` | list | 工作日 09:00–12:00、14:00–18:00 | 拦截时段列表，见下 |
| `preset` | string | `deepseek` | 当前预设名，`custom` 表示自定义 |
| `timezone` | string | `Asia/Shanghai` | 判断工作日与时段用的时区 |
| `allow_admins` | bool | `true` | 管理员不受限流影响 |
| `makeup_weekends_count_as_workday` | bool | `false` | 调休补班的周末是否也算工作日 |
| `test_force_block` | bool | `false` | 调试用：无视时间一律拦截，**测完记得关** |
| `emergency.enabled` | bool | `true` | 允许紧急对话 |
| `emergency.command` | string | `紧急对话` | 解锁指令名 |
| `emergency.token_cap` | int | `200000` | 解锁后 token 上限 |
| `emergency.admin_only` | bool | `true` | 只有管理员能解锁 |
| `emergency.message_unlocked` | string | 见下 | 解锁成功提示，`{cap}` 替换为额度 |
| `emergency.message_exhausted` | string | 见下 | 额度用尽提示，`{cap}` 替换为额度 |
| `emergency.message_already` | string | 见下 | 重复解锁提示，`{remain}` 替换为剩余额度 |
| `emergency.message_denied` | string | 见下 | 无权限提示 |

`windows` 每一项：

```json
{ "start": "09:00", "end": "12:00", "days": "workday", "message": "" }
```

- `start` / `end`：24 小时制 `HH:MM`，左闭右开（`09:00` 开始拦，`12:00` 起放行）。
- `days`：`workday` 仅工作日生效（节假日不算），`everyday` 每天生效。
- `message`：该时段的提示语，留空用全局 `message`。
- 老配置里的 `"09:00-12:00"` 字符串写法仍然兼容，会按 `workday` 处理。

## 紧急对话

限流时段内，管理员发送：

```
/紧急对话
```

机器人回复“好，给你开了临时紧急通道，这次额度 1,000,000 tokens”，随后该会话的对话正常走模型。额度按**该会话从解锁时刻起**的 token 用量累计（输入未命中缓存 + 输入命中缓存 + 输出，取自 AstrBot 的 `chat_usage` 表），每 20 秒巡检一次，用满后自动收回并通知会话。

其他用法：

```
/紧急对话 状态     # 看已用 / 上限
/紧急对话 关闭     # 手动收回
```

- 解锁状态按会话（`unified_msg_origin`）隔离，群聊和私聊互不影响。
- 不在限流时段发指令时只提示“现在不在限流时段，不用开紧急通道”，不会开启。
- 管理员在群里发指令，解锁的是**这个群**的会话；WebUI 内置对话按管理员处理，方便在后台直接测。
- 配置了 `admin_only: false` 时任何用户都能解锁，慎用。
- 状态存在插件目录 `emergency_state.json`，重启 AstrBot 不丢；额度按绝对时间结算，重启后继续累计。

## 指令

| 指令 | 权限 | 说明 |
| --- | --- | --- |
| `/workhour` | 管理员 | 查看当前时间、今天类型、时段、是否拦截 |
| `/workhour reload` | 管理员 | 清掉本年度缓存并从 timor.tech 重新拉取 |
| `/紧急对话` | 见配置 | 限流时段内解锁临时通道 |
| `/紧急对话 状态` | 见配置 | 查看剩余额度 |
| `/紧急对话 关闭` | 见配置 | 手动恢复限流 |

## 设置页

插件页「工作日高峰限流」提供：

- 当前状态：现在时间、今天是否工作日、是否拦截、命中的时段；
- 预设：4 套内置预设一键套用；
- 时段表：增删时段、改起止时间、选生效日、写该时段提示语；
- 全局提示语；
- 紧急对话：开关、指令名、token 上限、四条话术；
- 正在生效的紧急通道列表（带进度条，可单条清掉）；
- 其他：启用开关、管理员豁免、补班判定、调试强制拦截、时区。

设置页调用的是插件自己注册的接口：`/api/plug/astrbot_plugin_workhour_guard/{state|save|preset|emergency/reset}`，只有登录 WebUI 的人能访问。

## 工作原理

1. 插件以 `priority=1` 注册 `EventMessageType.ALL` 消息钩子。
2. 每个事件先判断：管理员豁免 → 是否处于拦截时段（工作日 / 每天）→ 是否在紧急通道中。
3. 命中拦截：`event.stop_event()` 并 `yield plain_result(提示语)`，AstrBot 不会进入模型调用。
4. 命中紧急通道：直接放行，由 AstrBot 正常记账；后台任务定期核对额度。
5. 判断工作日：先看 timor.tech 当年日历（节假日返回 `false`、补班返回 `true`），查不到就按周一至周五。

## 节假日数据

- 接口：`https://timor.tech/api/holiday/year/{year}`，每年一份。
- 缓存：`holiday_cache/holiday_{year}.json`，7 天后自动重拉；启动时会预加载今年和明年。
- 接口失败时**放行**（宁可不拦也不能把机器人弄哑），并在日志里留 warning。
- 跨年时新一年的日历没发布前，1 月 1 日会先按“工作日若无数据按周一~周五”处理。

## 常见问题

**Q：为什么节假日照样拦？**
A：先确认 `timezone` 对不对；再看 `/workhour` 输出里“今天”的类型，以及日志里是否加载了对应年份的节假日数据。数据没拉到时会退回“周一到周五”判断。

**Q：为什么管理员还能聊？**
A：`allow_admins` 默认 `true`，管理员（含 AstrBot 配置里的 `admins_id`，以及平台角色为 `admin` 的用户）不受限流。要连管理员一起拦就关掉它。

**Q：紧急对话用的是什么 token 数？**
A：AstrBot `chat_usage` 表里该会话从解锁时刻起的 `token_input_other + token_input_cached + token_output`。不同 provider 记账略有差异，但和“token 消耗”口径一致。

**Q：改完设置要重启吗？**
A：不用，设置页保存后立即生效；只有改插件代码才需要重载插件。

## 更新日志

- **1.1.0**：新增可视化设置页、时段预设、逐段提示语、紧急对话（token 额度 + 自动恢复）、补班周末开关、`/workhour` 状态指令。
- **1.0.0**：工作日高峰拦截、节假日日历缓存、固定提示语、管理员豁免。

## 许可

MIT

## 作者声明
本插件完全开源，由作者本人，DeepSeek V4.1 Flash，Xing4.1-Preview共同编写。
