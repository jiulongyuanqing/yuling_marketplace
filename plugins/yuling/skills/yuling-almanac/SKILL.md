---
name: yuling-almanac
description: 用户希望用与灵查黄历、农历、干支、节气、宜忌、时辰或整月日历时使用。
---

直接调用 `get_almanac` 并传查询地点的 IANA 时区 timezone。无需读取命盘或收集出生信息。

- 当地今天省略 date，指定日期用 YYYY-MM-DD。需要时辰时附加 include_hours。
- 整月只传 month（YYYY-MM）和 timezone。选出候选日后再按日查询细节。

核对返回的日期再解释 Markdown。说明黄历宜忌仅供传统文化参考。
