---
title: Document class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents compared document."
type: docs
url: /python-net/groupdocs.comparison/document/
is_root: false
weight: 30
---


## Document class

Represents compared document.

The Document type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison/document/__init__/#stream) | Initializes a new instance of [`Document`](/comparison/python-net/groupdocs.comparison/document/). |
| [__init__](/comparison/python-net/groupdocs.comparison/document/__init__/#file_path) | Initializes a new instance of [`Document`](/comparison/python-net/groupdocs.comparison/document/). |
| [__init__](/comparison/python-net/groupdocs.comparison/document/__init__/#file_path-password) | Initializes a new [`Document`](/comparison/python-net/groupdocs.comparison/document/) instance. |
| [__init__](/comparison/python-net/groupdocs.comparison/document/__init__/#stream-password) | Initializes a new instance of [`Document`](/comparison/python-net/groupdocs.comparison/document/). |

### Methods
| Method | Description |
| :- | :- |
| [generate_preview](/comparison/python-net/groupdocs.comparison/document/generate_preview/#preview_options) | Generates document pages preview. |
| [get_document_info](/comparison/python-net/groupdocs.comparison/document/get_document_info/) | Retrieves information about the document, such as document type, page count, and page sizes. |

### Properties
| Property | Description |
| :- | :- |
| [changes](/comparison/python-net/groupdocs.comparison/document/changes/) | The list of changes. Contains extensive description about change type, position, content, etc. |
| [file_type](/comparison/python-net/groupdocs.comparison/document/file_type/) | The document file type. |
| [name](/comparison/python-net/groupdocs.comparison/document/name/) | The document name. |
| [password](/comparison/python-net/groupdocs.comparison/document/password/) | The document password. |
| [stream](/comparison/python-net/groupdocs.comparison/document/stream/) | The document stream. |

### Example

```python
from groupdocs.comparison import Comparer

def get_document_info():
    with Comparer("./source.docx") as comparer:
        info = comparer.source.get_document_info()
        print(f"File type: {info.file_type.file_format}")
        print(f"Number of pages: {info.page_count}")
        print(f"Document size: {info.size} bytes")

if __name__ == "__main__":
    get_document_info()
```

### Guides
Task guides that use `Document`:

* [Get Document Information](/comparison/python-net/guides/getting-document-info/)

### See Also
* module [`groupdocs.comparison`](/comparison/python-net/groupdocs.comparison/)
