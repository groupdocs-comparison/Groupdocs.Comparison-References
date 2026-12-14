---
title: Metered class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Provides methods for applying Metered license."
type: docs
url: /python-net/groupdocs.comparison/metered/
is_root: false
weight: 60
---


## Metered class

Provides methods for applying Metered license.

- More about Metered licensing: https://purchase.groupdocs.com/faqs/licensing/metered
- More about GroupDocs.Comparison licensing: https://docs.groupdocs.com/comparison/python-net/getting-started/licensing-and-subscription/

The Metered type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison/metered/__init__/) | Initializes a new instance of [`Metered`](/comparison/python-net/groupdocs.comparison/metered/). |

### Methods
| Method | Description |
| :- | :- |
| [get_consumption_credit](/comparison/python-net/groupdocs.comparison/metered/get_consumption_credit/) | Retrieves the amount of used credits. |
| [get_consumption_quantity](/comparison/python-net/groupdocs.comparison/metered/get_consumption_quantity/) | Gets the consumption quantity. |
| [set_metered_key](/comparison/python-net/groupdocs.comparison/metered/set_metered_key/#public_key-private_key) | Sets metered public and private key. |

### Example

```python
from groupdocs.comparison import Metered

PLACEHOLDER = "*****"

def set_metered_license():
    public_key = PLACEHOLDER
    private_key = PLACEHOLDER

    if public_key == PLACEHOLDER or private_key == PLACEHOLDER:
        print("Metered keys must be set before running this example.")
        print("Edit public_key and private_key with the credentials from")
        print("https://purchase.groupdocs.com/ to enable metered licensing.")
        return

    metered = Metered()
    metered.set_metered_key(public_key, private_key)

    mb_processed = metered.get_consumption_quantity()
    credits_used = metered.get_consumption_credit()
    print(f"MB processed: {mb_processed}")
    print(f"Credits used: {credits_used}")

if __name__ == "__main__":
    set_metered_license()
```

### See Also
* module [`groupdocs.comparison`](/comparison/python-net/groupdocs.comparison/)
