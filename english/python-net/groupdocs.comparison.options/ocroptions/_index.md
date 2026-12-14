---
title: OcrOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Options for comparing images by the text recognized in them instead of by their pixels."
type: docs
url: /python-net/groupdocs.comparison.options/ocroptions/
is_root: false
weight: 170
---


## OcrOptions class

Options for comparing images by the text recognized in them instead of by their pixels.

The OcrOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/ocroptions/__init__/) | Initializes a new instance of OcrOptions. |

### Properties
| Property | Description |
| :- | :- |
| [disable_resource_downloads](/comparison/python-net/groupdocs.comparison.options/ocroptions/disable_resource_downloads/) | The property indicates whether to prevent downloading recognition models. |
| [display_mode](/comparison/python-net/groupdocs.comparison.options/ocroptions/display_mode/) | The layout of the comparison result. |
| [enabled](/comparison/python-net/groupdocs.comparison.options/ocroptions/enabled/) | The property indicates whether to compare the recognized text. |
| [language](/comparison/python-net/groupdocs.comparison.options/ocroptions/language/) | The language of the text to recognize. The language or script the documents are written in. Default is `OcrLanguage.latin`. |
| [resources_path](/comparison/python-net/groupdocs.comparison.options/ocroptions/resources_path/) | The folder that contains the recognition models. The path to the folder, or None to use the default location. |

### Example

```python
from groupdocs.comparison.options import CompareOptions, OcrOptions

options = CompareOptions()
options.ocr = OcrOptions(enabled=True)
```

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
