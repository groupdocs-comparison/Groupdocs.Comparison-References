---
title: language property
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The language of the text to recognize."
type: docs
url: /python-net/groupdocs.comparison.options/ocroptions/language/
is_root: false
weight: 2040
---


## language property

The language of the text to recognize. The language or script the documents are written in. Default is `OcrLanguage.latin`.

Languages other than `OcrLanguage.latin` require a recognition model that is not included in the package. See [`OcrOptions.disable_resource_downloads`](/comparison/python-net/groupdocs.comparison.options/ocroptions/disable_resource_downloads/) and [`OcrOptions.resources_path`](/comparison/python-net/groupdocs.comparison.options/ocroptions/resources_path/).

### Definition:
```python
@property
def language(self):
    ...
@language.setter
def language(self, value):
    ...
```

### See Also
* class [`OcrOptions`](/comparison/python-net/groupdocs.comparison.options/ocroptions/)
