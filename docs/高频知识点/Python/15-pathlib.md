## 15-pathlib

**库**：`pathlib`（Python 3.4+ 内置）

**功能**：`pathlib` 提供面向对象的文件系统路径操作，简洁直观；

**推荐使用**：`pathlib` 推荐

**案例**

```python
from pathlib import Path

p = Path('.')

# 列出当前目录下所有 .py 文件
print(list(p.glob('*.py'))) 
```

​
