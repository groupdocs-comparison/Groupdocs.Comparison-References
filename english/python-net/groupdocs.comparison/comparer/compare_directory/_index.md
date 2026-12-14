---
title: compare_directory method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Compares a directory and saves the result to the specified file path."
type: docs
url: /python-net/groupdocs.comparison/comparer/compare_directory/
is_root: false
weight: 1040
---


## compare_directory {#file_path-compare_options}

Compares a directory and saves the result to the specified file path.

```python
def compare_directory(self, file_path, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |
| compare_options | `CompareOptions` |  |

### Example

```python
import os
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import CompareOptions, FolderComparisonExtension

compare_options = CompareOptions()
compare_options.directory_compare = True
compare_options.folder_comparison_extension = FolderComparisonExtension.HTML
compare_options.show_only_changed = True

os.makedirs("result", exist_ok=True)
with Comparer("SourceFolder", compare_options) as comparer:
    comparer.add("TargetFolder", compare_options)
    comparer.compare_directory(os.path.join("result", ""), compare_options)
```

### Aliases

These names call `compare_directory` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `compare_directory_file` | `compare_directory_file(file_path, compare_options)` |
| `compare_directory_string` | `compare_directory_string(file_path, compare_options)` |

### See Also
* class [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/)
