---
title: set_metered_key method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Sets metered public and private key."
type: docs
url: /python-net/groupdocs.comparison/metered/set_metered_key/
is_root: false
weight: 1030
---


## set_metered_key {#public_key-private_key}

Sets metered public and private key.

```python
def set_metered_key(self, public_key, private_key):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| public_key | `str` | public key. |
| private_key | `str` | private key. |

**Returns:** None.

### Example

```python
from groupdocs.comparison import Metered

# Replace with your actual metered keys
public_key = "YOUR_PUBLIC_KEY"
private_key = "YOUR_PRIVATE_KEY"

metered = Metered()
metered.set_metered_key(public_key, private_key)

# Optionally, check consumption after setting the keys
print("Processed MB:", metered.get_consumption_quantity())
print("Credits used:", metered.get_consumption_credit())
```

### Aliases

These names call `set_metered_key` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_metered_key_file` | `set_metered_key_file(public_key, private_key)` |
| `set_metered_key_string` | `set_metered_key_string(public_key, private_key)` |

### See Also
* class [`Metered`](/comparison/python-net/groupdocs.comparison/metered/)
