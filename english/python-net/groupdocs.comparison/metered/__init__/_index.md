---
title: __init__ constructor
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Initializes a new instance of Metered."
type: docs
url: /python-net/groupdocs.comparison/metered/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a new instance of [`Metered`](/comparison/python-net/groupdocs.comparison/metered/).

```python
def __init__(self):
    ...
```

### Example

```python
from groupdocs.comparison import Metered

PLACEHOLDER = "*****"

def set_metered_license():
    # Set your public and private metered keys
    public_key = PLACEHOLDER
    private_key = PLACEHOLDER

    if public_key == PLACEHOLDER or private_key == PLACEHOLDER:
        print("Metered keys must be set before running this example.")
        print("Edit public_key and private_key with the credentials from")
        print("https://purchase.groupdocs.com/ to enable metered licensing.")
        return

    # Instantiate Metered and apply the keys
    metered = Metered()
    metered.set_metered_key(public_key, private_key)

    # Inspect usage so far
    mb_processed = metered.get_consumption_quantity()
    credits_used = metered.get_consumption_credit()
    print(f"MB processed: {mb_processed}")
    print(f"Credits used: {credits_used}")

if __name__ == "__main__":
    set_metered_license()
```

### See Also
* class [`Metered`](/comparison/python-net/groupdocs.comparison/metered/)
