---
name: yuling-bazi
description: 用户要用与灵查询八字四柱、喜用、格局、大运、流年流月或流日，或按给出的出生信息临时排盘时使用。
---

每次查询带当前 IANA 时区 `timezone`。已有命盘从 `list_birth_charts` 选择 `chart_ref`。多盘时先确认对象。

临时排盘用 `calculate_bazi`。确认年月日、性别、阳历或农历、是否闰月、出生钟表时分或时辰、出生地时区或固定时差、是否用真太阳时。真太阳时还需经度。不要推测缺失的出生时间或擅自更改子时口径。只在本次授权中使用返回的临时引用，15 分钟后需重新排盘。

- `get_bazi_base` 读取本命。
- `get_bazi_dayun` 查当前大运或指定 target_year。
- `get_bazi_liunian` 按 year_start 和 year_end 读取流年。需要流月时传 include_liuyue，区分公历 target_month 和节气月序。
- `get_bazi_liuri` 使用 target_date 或 start_date 与 end_date，单次最多 31 天。

先取所需范围，必要时再取详细资料。依据返回的 Markdown 自行解释，说明时间范围和不确定性，避免复述出生隐私。
