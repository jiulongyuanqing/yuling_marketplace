---
name: yuling-qimen
description: 用户要求用奇门遁甲按当前或指定时刻起局、查询时家拆补盘、九宫和门星神时使用。
---

用 `calculate_qimen_hour_chart`，传起局地点的 IANA 时区 timezone。当地现在省略 local_time，指定时间用 YYYY-MM-DDTHH:mm。时间含义不明时先确认。需要真太阳时时传 use_true_solar_time 和 longitude，缺失时请用户提供经度。

只在用户要求时传 question_type、年命天干 nian_ming。无需读取档案。核对返回的时区和实际排盘时间，依据九宫 Markdown 自行解读。追问同一局时沿用已有盘面，避免因时间变化重复起局。此工具不保存问事记录。

收到限流提示时，向用户说明恢复时间，停止自动重试，不切换账号、助手或参数绕过限制。若仅新增生辰达到上限，可按用户要求继续查询已有命盘、有效临时盘或黄历。
