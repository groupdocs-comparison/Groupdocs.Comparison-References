---
title: enabled property
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The property indicates whether to compare the recognized text."
type: docs
url: /python-net/groupdocs.comparison.options/ocroptions/enabled/
is_root: false
weight: 2030
---


## enabled property

The property indicates whether to compare the recognized text.

Set to `True` to compare the recognized text; set to `False` to compare images by their pixels. The default is `False`.

Disable image comparison when you only care about text edits, such as legal redlines, contract markup, and editorial review workflows, which treat embedded figures as visual context rather than diff content.

### Definition:
```python
@property
def enabled(self):
    ...
@enabled.setter
def enabled(self, value):
    ...
```

### See Also
* class [`OcrOptions`](/comparison/python-net/groupdocs.comparison.options/ocroptions/)
