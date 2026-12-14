---
title: ComparerSettings class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents settings for customizing Comparer behaviour."
type: docs
url: /python-net/groupdocs.comparison/comparersettings/
is_root: false
weight: 20
---


## ComparerSettings class

Represents settings for customizing [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/) behaviour.

The ComparerSettings type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison/comparersettings/__init__/) |  |

### Properties
| Property | Description |
| :- | :- |
| [logger](/comparison/python-net/groupdocs.comparison/comparersettings/logger/) | The logger implementation. |

### Example

```python
from groupdocs.comparison import ComparerSettings
from groupdocs.comparison.logging import ConsoleLogger

settings = ComparerSettings()
settings.logger = ConsoleLogger()
```

### See Also
* module [`groupdocs.comparison`](/comparison/python-net/groupdocs.comparison/)
