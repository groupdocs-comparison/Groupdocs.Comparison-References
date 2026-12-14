---
title: ConsoleLogger class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents logger implementation which sends all messages to console."
type: docs
url: /python-net/groupdocs.comparison.logging/consolelogger/
is_root: false
weight: 10
---


## ConsoleLogger class

Represents logger implementation which sends all messages to console.

The ConsoleLogger type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.logging/consolelogger/__init__/) |  |

### Methods
| Method | Description |
| :- | :- |
| [error](/comparison/python-net/groupdocs.comparison.logging/consolelogger/error/#message-ex) | Logs error message. |
| [trace](/comparison/python-net/groupdocs.comparison.logging/consolelogger/trace/#message) | Logs the process of comparison. |
| [warning](/comparison/python-net/groupdocs.comparison.logging/consolelogger/warning/#message) | Logs warning message. |

### Example

```python
from groupdocs.comparison import Comparer, ComparerSettings
from groupdocs.comparison.logging import ConsoleLogger

settings = ComparerSettings()
settings.logger = ConsoleLogger()

with Comparer("./source.docx", settings=settings) as comparer:
    comparer.add("./target.docx")
    comparer.compare("./result.docx")
```

### See Also
* module [`groupdocs.comparison.logging`](/comparison/python-net/groupdocs.comparison.logging/)
