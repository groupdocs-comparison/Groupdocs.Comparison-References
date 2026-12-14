---
title: show_revisions property
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The result document keeps revision markup visible when set to True; when False, all revisions are accepted and the result appears as final text."
type: docs
url: /python-net/groupdocs.comparison.options/wordcompareoptions/show_revisions/
is_root: false
weight: 2080
---


## show_revisions property

The result document keeps revision markup visible when set to True; when False, all revisions are accepted and the result appears as final text.

This setting is meaningful only when [`WordCompareOptions.DisplayMode`](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/display_mode/) is set to `WordCompareOptions.ComparisonDisplayMode.Highlight`. The default value is True.

### Definition:
```python
@property
def show_revisions(self):
    ...
@show_revisions.setter
def show_revisions(self, value):
    ...
```

### See Also
* class [`WordCompareOptions`](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/)
