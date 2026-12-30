## 17-datetime

**功能**：`datetime` 提供基本的日期和时间处理

`datetime.now()` 获取本地当前时间

`strftime()` 对象 → 字符串

`strptime()` 字符串 → 对象

`timedelta` 做时间加减

```python
from datetime import datetime, date, time, timedelta

# 1. 获取当前时间
now = datetime.now()
print("当前时间:", now, now.year, now.month, now.day, now.hour, now.minute, now.second)

# 2. 手动构造一个时间对象
dt = datetime(2026, 8, 21, 10, 30, 0)

# 3. datetime 转字符串 strftime
dt_str = dt.strftime("%Y-%m-%d %H:%M:%S")

# 4. 字符串转 datetime strptime
s = "2026-08-21 15:20:00"
dt2 = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")

# 5. 时间加减 timedelta
later = now + timedelta(days=3, hours=2)  # 往后3天2小时
before = now - timedelta(days=1)           # 昨天
print("3天2小时后:", later)
print("昨天此时:", before)

# 6. 时间戳
ts = now.timestamp()
dt_from_ts = datetime.fromtimestamp(ts)
print("时间戳:", ts)
print("时间戳转回时间:", dt_from_ts)
```

​
