---
title: SaveOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents additional options (such as password) that can be applied when saving a document."
type: docs
url: /python-net/groupdocs.comparison.options/saveoptions/
is_root: false
weight: 260
---


## SaveOptions class

Represents additional options (such as password) that can be applied when saving a document.

The SaveOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/saveoptions/__init__/) | Initializes a new instance of the [`SaveOptions`](/comparison/python-net/groupdocs.comparison.options/saveoptions/) class. |

### Properties
| Property | Description |
| :- | :- |
| [clone_metadata_type](/comparison/python-net/groupdocs.comparison.options/saveoptions/clone_metadata_type/) | The value indicating whether metadata should be cloned to the target document. |
| [file_author_metadata](/comparison/python-net/groupdocs.comparison.options/saveoptions/file_author_metadata/) | The file author metadata used when `MetadataType` is set to `MetadataType.FILE_AUTHOR`. |
| [folder_path](/comparison/python-net/groupdocs.comparison.options/saveoptions/folder_path/) | The folder path where result images are saved (for imaging comparison only). |
| [password](/comparison/python-net/groupdocs.comparison.options/saveoptions/password/) | The password for the result document. |

### Example

```python
from groupdocs.comparison.options import SaveOptions

save_opts = SaveOptions()
save_opts.password = "out-secret"
```

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
