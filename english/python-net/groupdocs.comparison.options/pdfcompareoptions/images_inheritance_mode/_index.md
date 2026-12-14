---
title: images_inheritance_mode property
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The source of images inheritance when image comparison is disabled."
type: docs
url: /python-net/groupdocs.comparison.options/pdfcompareoptions/images_inheritance_mode/
is_root: false
weight: 2040
---


## images_inheritance_mode property

The source of images inheritance when image comparison is disabled.

When image comparison is turned off, this property controls which document's images appear in the result PDF.

- `ImagesInheritance.SOURCE` – The result PDF inherits images from the source document.
- `ImagesInheritance.TARGET` – The result PDF inherits images from the target document.

### Definition:
```python
@property
def images_inheritance_mode(self):
    ...
@images_inheritance_mode.setter
def images_inheritance_mode(self, value):
    ...
```

### See Also
* class [`PdfCompareOptions`](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/)
