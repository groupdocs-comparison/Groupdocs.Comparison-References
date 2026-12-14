---
title: ApplyChangeOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Allows to update the list of changes before applying them to the resulting document."
type: docs
url: /python-net/groupdocs.comparison.options/applychangeoptions/
is_root: false
weight: 10
---


## ApplyChangeOptions class

Allows to update the list of changes before applying them to the resulting document.

The ApplyChangeOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/applychangeoptions/__init__/) |  |

### Properties
| Property | Description |
| :- | :- |
| [changes](/comparison/python-net/groupdocs.comparison.options/applychangeoptions/changes/) | The list of changes that must be applied to the resulting document. |
| [save_original_state](/comparison/python-net/groupdocs.comparison.options/applychangeoptions/save_original_state/) | The flag indicates whether to keep the original state of the compared result after applying changes. |

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import ApplyChangeOptions
from groupdocs.comparison.result import ComparisonAction

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    comparer.compare()
    changes = comparer.get_changes()
    # Reject the first detected change
    changes[0].comparison_action = ComparisonAction.REJECT
    apply_opts = ApplyChangeOptions()
    apply_opts.changes = changes
    comparer.apply_changes("result.docx", apply_opts)
```

### Guides
Task guides that use `ApplyChangeOptions`:

* [Accept or Reject Detected Changes](/comparison/python-net/guides/accept-or-reject-detected-changes/)

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
