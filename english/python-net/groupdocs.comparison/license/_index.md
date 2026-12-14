---
title: License class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Provides methods to license the component."
type: docs
url: /python-net/groupdocs.comparison/license/
is_root: false
weight: 50
---


## License class

Provides methods to license the component.

Learn more

- More about licensing: https://purchase.groupdocs.com/faqs/licensing
- More about GroupDocs.Comparison licensing: https://docs.groupdocs.com/comparison/python-net/getting-started/licensing-and-subscription/

The License type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison/license/__init__/) |  |

### Methods
| Method | Description |
| :- | :- |
| [set_license](/comparison/python-net/groupdocs.comparison/license/set_license/#license_stream) | Licenses the component using a license stream. |
| [set_license](/comparison/python-net/groupdocs.comparison/license/set_license/#license_path) | Licenses the component using the specified license path. |

### Example

```python
import os
from groupdocs.comparison import License

license_path = os.path.abspath("./GroupDocs.Comparison.Python.lic")
if os.path.exists(license_path):
    License().set_license(license_path)
    print(f"License applied from: {license_path}")
```

### See Also
* module [`groupdocs.comparison`](/comparison/python-net/groupdocs.comparison/)
