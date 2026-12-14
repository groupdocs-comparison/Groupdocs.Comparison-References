---
title: generate_preview method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Generates document pages preview."
type: docs
url: /python-net/groupdocs.comparison/document/generate_preview/
is_root: false
weight: 1010
---


## generate_preview {#preview_options}

Generates document pages preview.

Learn more about how to generate previews for document pages:
- How to generate document pages preview using GroupDocs.Comparison (https://docs.groupdocs.com/comparison/python-net/developer-guide/generate-document-pages-preview/)

```python
def generate_preview(self, preview_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| preview_options | `PreviewOptions` | The document preview options. |

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import PreviewOptions, PreviewFormats

def create_page_stream(page_number):
    return open(f"./page-{page_number}.png", "wb")

def release_page_stream(page_number):
    pass

with Comparer("./source.docx") as comparer:
    preview_options = PreviewOptions(create_page_stream, release_page_stream)
    preview_options.preview_format = PreviewFormats.PNG
    preview_options.page_numbers = [1, 2, 3]
    comparer.source.generate_preview(preview_options)
```

### Aliases

These names call `generate_preview` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `generate_preview_preview_options` | `generate_preview_preview_options(preview_options)` |

### See Also
* class [`Document`](/comparison/python-net/groupdocs.comparison/document/)
