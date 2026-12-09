# mz-math — the official Mozhi math package

Install:

```bash
mz install github:crossberry-in/mz-math
```

Use in any project:

```text
import math
print(math.add(10, 20))     # 30
print(math.multiply(5, 6))  # 30
```

Alias and selective forms:

```text
import math as m
from math import add, multiply
```

Pin a version: `mz install github:crossberry-in/mz-math@v1.0.0`

`add` and `multiply` are `pub fn` exports; everything else stays private
to the package (importing it is error PKG011).
