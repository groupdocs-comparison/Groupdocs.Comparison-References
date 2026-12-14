---
title: set_license method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Licenses the component using a license stream."
type: docs
url: /python-net/groupdocs.comparison/license/set_license/
is_root: false
weight: 1010
---


## set_license {#license_stream}

Licenses the component using a license stream.

```python
def set_license(self, license_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| license_stream | `io.RawIOBase` | The license stream. |

### Example

```python
import os
from groupdocs.comparison import License

license_path = os.path.abspath("./GroupDocs.Comparison.Python.lic")
if os.path.exists(license_path):
    with open(license_path, "rb") as stream:
        License().set_license(stream)
```

## set_license {#license_path}

Licenses the component using the specified license path.

```python
def set_license(self, license_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| license_path | `str` | The license path. |

### Example

```python
import os
from groupdocs.comparison import License

def apply_license():
    license_path = os.path.abspath("./GroupDocs.Comparison.Python.lic")
    if not os.path.exists(license_path):
        print(f"License file not found: {license_path}")
        return

    license = License()
    license.set_license(license_path)
    print(f"License applied from: {license_path}")

if __name__ == "__main__":
    apply_license()
```

### Aliases

These names call `set_license` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_license_stream` | `set_license_stream(license_stream)` |
| `set_license_streams` | `set_license_streams(license_stream)` |
| `set_license_file` | `set_license_file(license_path)` |
| `set_license_string` | `set_license_string(license_path)` |

### See Also
* class [`License`](/comparison/python-net/groupdocs.comparison/license/)
