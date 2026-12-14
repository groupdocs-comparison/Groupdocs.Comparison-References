---
title: sensitivity_of_comparison property
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The sensitivity of comparison as a percentage."
type: docs
url: /python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison/
is_root: false
weight: 2290
---


## sensitivity_of_comparison property

The sensitivity of comparison as a percentage.

The percentage of deleted and inserted elements of two compared objects in relation to all elements of these objects. If this percentage is exceeded, the objects are considered completely inserted and deleted and are not compared.

Minimum value is 0% – the comparison does not occur for any length of the common subsequence of the two compared objects.

Default value is 75% – comparison occurs if the percentage of deleted and inserted elements with respect to all elements is not more than 75%.

Maximum value is 100% – the comparison occurs at any length of the common subsequence of the two compared objects.

### Definition:
```python
@property
def sensitivity_of_comparison(self):
    ...
@sensitivity_of_comparison.setter
def sensitivity_of_comparison(self, value):
    ...
```

### See Also
* class [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)
