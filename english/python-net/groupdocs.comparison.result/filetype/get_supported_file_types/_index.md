---
title: get_supported_file_types method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Retrieves the enumeration of supported file types."
type: docs
url: /python-net/groupdocs.comparison.result/filetype/get_supported_file_types/
is_root: false
weight: 1040
---


## get_supported_file_types

Retrieves the enumeration of supported file types.

```python
def get_supported_file_types(cls):
    ...
```

**Returns:** Iterable[FileType]: Enumeration of supported file types.

### Example

```python
from groupdocs.comparison.result import FileType

def get_supported_file_formats():
    supported_file_types = FileType.get_supported_file_types()
    for file_type in sorted(supported_file_types, key=lambda x: x.extension):
        print(file_type)
    print("\nSupported file types retrieved successfully.")

if __name__ == "__main__":
    get_supported_file_formats()
```

### See Also
* class [`FileType`](/comparison/python-net/groupdocs.comparison.result/filetype/)
