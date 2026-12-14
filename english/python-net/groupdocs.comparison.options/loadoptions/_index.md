---
title: LoadOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Allows to specify additional options when loading a document."
type: docs
url: /python-net/groupdocs.comparison.options/loadoptions/
is_root: false
weight: 130
---


## LoadOptions class

Allows to specify additional options when loading a document.

The LoadOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/loadoptions/__init__/) |  |

### Properties
| Property | Description |
| :- | :- |
| [file_type](/comparison/python-net/groupdocs.comparison.options/loadoptions/file_type/) | The file type to use for comparison, overriding automatic file type detection. |
| [font_directories](/comparison/python-net/groupdocs.comparison.options/loadoptions/font_directories/) | The list of font directories to load. |
| [load_text](/comparison/python-net/groupdocs.comparison.options/loadoptions/load_text/) | The property indicates that the strings passed are comparison text, not file paths (for text comparison only). |
| [password](/comparison/python-net/groupdocs.comparison.options/loadoptions/password/) | The password of the document. |
| [skip_external_resources](/comparison/python-net/groupdocs.comparison.options/loadoptions/skip_external_resources/) | The property disables loading of all external resources (e.g., images referenced by a remote URL) except [`LoadOptions.whitelisted_resources`](/comparison/python-net/groupdocs.comparison.options/loadoptions/whitelisted_resources/). |
| [whitelisted_resources](/comparison/python-net/groupdocs.comparison.options/loadoptions/whitelisted_resources/) | The list of URL fragments corresponding to external resources that should be loaded when [`LoadOptions.skip_external_resources`](/comparison/python-net/groupdocs.comparison.options/loadoptions/skip_external_resources/) is set to `True`. |

### Example

```python
from groupdocs.comparison.options import LoadOptions

load_opts = LoadOptions()
load_opts.password = "1234"
load_opts.font_directories.append("./fonts/")
```

### Guides
Task guides that use `LoadOptions`:

* [Compare Multiple Documents](/comparison/python-net/guides/compare-multiple-documents/)

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
