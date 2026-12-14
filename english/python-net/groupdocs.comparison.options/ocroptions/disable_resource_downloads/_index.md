---
title: disable_resource_downloads property
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The property indicates whether to prevent downloading recognition models."
type: docs
url: /python-net/groupdocs.comparison.options/ocroptions/disable_resource_downloads/
is_root: false
weight: 2010
---


## disable_resource_downloads property

The property indicates whether to prevent downloading recognition models.

True to fail when a required recognition model is not available locally; False to download it. Default is False.

Models are downloaded from the Aspose.OCR resource repository and stored in [`OcrOptions.resources_path`](/comparison/python-net/groupdocs.comparison.options/ocroptions/resources_path/). The setting applies to the entire process.

### Definition:
```python
@property
def disable_resource_downloads(self):
    ...
@disable_resource_downloads.setter
def disable_resource_downloads(self, value):
    ...
```

### See Also
* class [`OcrOptions`](/comparison/python-net/groupdocs.comparison.options/ocroptions/)
