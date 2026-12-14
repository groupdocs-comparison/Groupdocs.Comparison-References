---
title: PreviewOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents document preview options."
type: docs
url: /python-net/groupdocs.comparison.options/previewoptions/
is_root: false
weight: 240
---


## PreviewOptions class

Represents document preview options.

The PreviewOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/previewoptions/__init__/#create_page_stream) | Initializes a new instance of [`PreviewOptions`](/comparison/python-net/groupdocs.comparison.options/previewoptions/). |
| [__init__](/comparison/python-net/groupdocs.comparison.options/previewoptions/__init__/#create_page_stream-release_page_stream) | Initializes a new PreviewOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [create_page_stream](/comparison/python-net/groupdocs.comparison.options/previewoptions/create_page_stream/) | The delegate that defines the method to create an output page preview stream. |
| [height](/comparison/python-net/groupdocs.comparison.options/previewoptions/height/) | The preview height. |
| [page_numbers](/comparison/python-net/groupdocs.comparison.options/previewoptions/page_numbers/) | The page numbers that will be previewed. |
| [preview_format](/comparison/python-net/groupdocs.comparison.options/previewoptions/preview_format/) | The preview image format. |
| [release_page_stream](/comparison/python-net/groupdocs.comparison.options/previewoptions/release_page_stream/) | The delegate that defines the method to remove the output page preview stream. |
| [resolution](/comparison/python-net/groupdocs.comparison.options/previewoptions/resolution/) | The resolution settings for preview generation. |
| [width](/comparison/python-net/groupdocs.comparison.options/previewoptions/width/) | The preview width. |

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import PreviewOptions, PreviewFormats

def create_page_stream(page_number: int):
    # Return a writable stream; GroupDocs writes the rendered page into it.
    return open(f"./page-{page_number}.png", "wb")

def release_page_stream(page_number: int):
    # Called after .NET finishes with the stream; the stream is already flushed/closed.
    pass

with Comparer("./source.docx") as comparer:
    preview = PreviewOptions(create_page_stream, release_page_stream)
    preview.preview_format = PreviewFormats.PNG
    preview.page_numbers = [1, 2, 3]
    comparer.source.generate_preview(preview)
```

### Guides
Task guides that use `PreviewOptions`:

* [Generate Document Pages Preview](/comparison/python-net/guides/generate-document-pages-preview/)

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
