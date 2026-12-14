---
title: sensitivity_of_comparison_for_tables property
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The sensitivity of comparison for tables."
type: docs
url: /python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison_for_tables/
is_root: false
weight: 2300
---


## sensitivity_of_comparison_for_tables property

The sensitivity of comparison for tables.

If the value is `None`, `SensitivityOfComparison` is used instead. The value represents the percentage of deleted and inserted elements of two compared objects relative to all elements of these objects. If this percentage is exceeded, the object is not compared element‑by‑element but is considered completely inserted or deleted.

- Minimum value: 0% – The comparison does not occur for any length of the common subsequence of the two compared objects.
- Default value: 75% – Comparison occurs if the percentage of deleted and inserted elements of the two compared objects with respect to all elements of these objects isn’t more than 75.
- Maximum value: 100% – The comparison occurs at any length of the common subsequence of the two compared objects.

### Definition:
```python
@property
def sensitivity_of_comparison_for_tables(self):
    ...
@sensitivity_of_comparison_for_tables.setter
def sensitivity_of_comparison_for_tables(self, value):
    ...
```

### See Also
* class [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)
