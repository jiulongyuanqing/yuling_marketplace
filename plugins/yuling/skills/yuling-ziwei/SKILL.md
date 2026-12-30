---
name: yuling-ziwei
description: 用户希望用与灵查询紫微斗数本命、宫位、四化、飞化或各层运限时使用。
---

用户给出生资料时，即使只问紫微，也先按 `yuling-bazi` 用 `calculate_bazi` 和 `birth_place` 临时排盘。已有同一人的有效临时盘就直接复用。每次查询都传该人的 `chart_ref` 和本次查询地点的 IANA 时区 `timezone`。临时盘 15 分钟后失效，确认后重新排盘，不改用默认档案。仅在用户要查已有档案时调用 `list_birth_charts`。

1. 用 `get_ziwei_base` 读取本命。view 可选 basic、four_transformations 或 flying_transformations。按问题传 palaces 和 include_related。
2. 用 `get_ziwei_flow` 指定 layer 为 decadal、yearly、monthly、daily 或 hourly。确认目标年月日和时辰，按层级传入相应 target 字段。
3. 分开标注本命与运限，依据 Markdown 说明宫位和四化。由当前助手给出解释，不猜测缺失的星曜或出生时间。

收到限流提示时，向用户说明恢复时间，停止自动重试，不切换账号、助手或参数绕过限制。若仅新增生辰达到上限，可按用户要求继续查询已有命盘、有效临时盘或黄历。
