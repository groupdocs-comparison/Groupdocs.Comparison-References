---
title: FileAuthorMetadata class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The author metadata of a document."
type: docs
url: /python-net/groupdocs.comparison.options/fileauthormetadata/
is_root: false
weight: 80
---


## FileAuthorMetadata class

The author metadata of a document.

The FileAuthorMetadata type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/fileauthormetadata/__init__/) | Initializes a new instance of the [`FileAuthorMetadata`](/comparison/python-net/groupdocs.comparison.options/fileauthormetadata/) class. |

### Properties
| Property | Description |
| :- | :- |
| [author](/comparison/python-net/groupdocs.comparison.options/fileauthormetadata/author/) | The author of the document. |
| [company](/comparison/python-net/groupdocs.comparison.options/fileauthormetadata/company/) | The company. |
| [last_save_by](/comparison/python-net/groupdocs.comparison.options/fileauthormetadata/last_save_by/) | The identifier of the user who performed the last save. |

### Example

```python
from groupdocs.comparison.options import FileAuthorMetadata

author_metadata = FileAuthorMetadata()
author_metadata.author = "Tom"
author_metadata.company = "GroupDocs"
author_metadata.last_save_by = "Jack"
```

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
