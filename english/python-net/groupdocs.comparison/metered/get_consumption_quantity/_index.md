---
title: get_consumption_quantity method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Gets the consumption quantity."
type: docs
url: /python-net/groupdocs.comparison/metered/get_consumption_quantity/
is_root: false
weight: 1020
---


## get_consumption_quantity

Gets the consumption quantity.

```python
def get_consumption_quantity(cls):
    ...
```

**Returns:** consumption quantity

### Example

```python
from groupdocs.comparison import Metered

def show_consumption():
    metered = Metered()
    # Assume metered keys have been set elsewhere
    mb_processed = metered.get_consumption_quantity()
    print(f"MB processed: {mb_processed}")

if __name__ == "__main__":
    show_consumption()
```

### See Also
* class [`Metered`](/comparison/python-net/groupdocs.comparison/metered/)
