---
name: yuling-almanac
description: 用户希望用与灵查黄历、农历、干支、节气、宜忌、时辰或整月日历时使用。
---

直接调用 `get_almanac` 并传查询地点的 IANA 时区 timezone。无需读取命盘或收集出生信息。

- 当地今天省略 date，指定日期用 YYYY-MM-DD。需要时辰时附加 include_hours。
- 整月只传 month（YYYY-MM）和 timezone。选出候选日后再按日查询细节。

核对返回的日期再解释 Markdown。说明黄历宜忌仅供传统文化参考。

收到限流提示时，向用户说明恢复时间，停止自动重试，不切换账号、助手或参数绕过限制。若仅新增生辰达到上限，可按用户要求继续查询已有命盘、有效临时盘或黄历。
