---
title: Rectangle class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents a rectangle model."
type: docs
url: /python-net/groupdocs.comparison.result/rectangle/
is_root: false
weight: 60
---


## Rectangle class

Represents a rectangle model.

The Rectangle type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.result/rectangle/__init__/#x-y-width-height) | Initializes a new instance of Rectangle. |

### Properties
| Property | Description |
| :- | :- |
| [height](/comparison/python-net/groupdocs.comparison.result/rectangle/height/) | The height of the rectangle. |
| [width](/comparison/python-net/groupdocs.comparison.result/rectangle/width/) | The width of the rectangle. |
| [x](/comparison/python-net/groupdocs.comparison.result/rectangle/x/) | The X coordinate. |
| [y](/comparison/python-net/groupdocs.comparison.result/rectangle/y/) | The Y coordinate. |

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import CompareOptions

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    options = CompareOptions()
    options.calculate_coordinates = True
    comparer.compare("result.docx", options)
    for change in comparer.get_changes():
        rect = change.box
        print(f"({rect.x:.0f}, {rect.y:.0f}) {rect.width:.0f}x{rect.height:.0f} — {change.text!r}")
```

### See Also
* module [`groupdocs.comparison.result`](/comparison/python-net/groupdocs.comparison.result/)
