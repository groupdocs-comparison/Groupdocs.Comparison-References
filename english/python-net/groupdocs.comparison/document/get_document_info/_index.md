---
title: get_document_info method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Retrieves information about the document, such as document type, page count, and page sizes."
type: docs
url: /python-net/groupdocs.comparison/document/get_document_info/
is_root: false
weight: 1020
---


## get_document_info

Retrieves information about the document, such as document type, page count, and page sizes.

Learn more about document file type, pages count, size and many other format‑specific properties:
- How to get document info using GroupDocs.Comparison (https://docs.groupdocs.com/comparison/python-net/developer-guide/getting-document-info/)

```python
def get_document_info(self):
    ...
```

### Example

```python
from groupdocs.comparison import Comparer

def get_document_info():
    with Comparer("./source.docx") as comparer:
        info = comparer.source.get_document_info()
        print(f"File type: {info.file_type.file_format}")
        print(f"Number of pages: {info.page_count}")
        print(f"Document size: {info.size} bytes")
```

### See Also
* class [`Document`](/comparison/python-net/groupdocs.comparison/document/)
