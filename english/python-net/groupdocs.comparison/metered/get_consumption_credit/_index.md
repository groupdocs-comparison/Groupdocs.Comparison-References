---
title: get_consumption_credit method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Retrieves the amount of used credits."
type: docs
url: /python-net/groupdocs.comparison/metered/get_consumption_credit/
is_root: false
weight: 1010
---


## get_consumption_credit

Retrieves the amount of used credits.

```python
def get_consumption_credit(cls):
    ...
```

**Returns:** Number of already used credits.

### Example

```python
from groupdocs.comparison import Metered

metered = Metered()
metered.set_metered_key("public_key", "private_key")
credits_used = metered.get_consumption_credit()
print(f"Credits used: {credits_used}")
```

### See Also
* class [`Metered`](/comparison/python-net/groupdocs.comparison/metered/)
