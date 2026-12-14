---
title: get_result_string method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Gets the result string after comparison (text comparison only)."
type: docs
url: /python-net/groupdocs.comparison/comparer/get_result_string/
is_root: false
weight: 1080
---


## get_result_string

Gets the result string after comparison (text comparison only).

```python
def get_result_string(self):
    ...
```

**Returns:** str: The comparison result as a string.

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import LoadOptions

load_options = LoadOptions()
load_options.load_text = True

with Comparer("source text", load_options) as comparer:
    comparer.add("target text", load_options)
    comparer.compare("./result.docx")
    result = comparer.get_result_string()
    print(result)
```

### See Also
* class [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/)
