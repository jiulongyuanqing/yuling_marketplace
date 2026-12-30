---
name: yuling-ziwei
description: 用户希望用与灵查询紫微斗数本命、宫位、四化、飞化或各层运限时使用。
---

从 `list_birth_charts` 取得用户指定的 chart_ref，或沿用本次授权有效的临时盘。传入当前 IANA 时区 timezone。

1. 用 `get_ziwei_base` 读取本命。view 可选 basic、four_transformations 或 flying_transformations。按问题传 palaces 和 include_related。
2. 用 `get_ziwei_flow` 指定 layer 为 decadal、yearly、monthly、daily 或 hourly。确认目标年月日和时辰，按层级传入相应 target 字段。
3. 分开标注本命与运限，依据 Markdown 说明宫位和四化。由当前助手给出解释，不猜测缺失的星曜或出生时间。
