---
title: __init__ constructor
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Initializes a new instance of PreviewOptions."
type: docs
url: /python-net/groupdocs.comparison.options/previewoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#create_page_stream}

Initializes a new instance of [`PreviewOptions`](/comparison/python-net/groupdocs.comparison.options/previewoptions/).

```python
def __init__(self, create_page_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | Delegate which defines method to create output page preview stream. |

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import PreviewOptions, PreviewFormats

def create_page_stream(page_number: int):
    # Return a writable stream — GroupDocs.Comparison writes the rendered page into it.
    return open(f"./page-{page_number}.png", "wb")

with Comparer("./source.docx") as comparer:
    preview_options = PreviewOptions(create_page_stream)
    preview_options.preview_format = PreviewFormats.PNG
    preview_options.page_numbers = [1, 2, 3]
    comparer.source.generate_preview(preview_options)
```

## __init__ {#create_page_stream-release_page_stream}

Initializes a new PreviewOptions instance.

```python
def __init__(self, create_page_stream, release_page_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | Delegate that creates a writable stream for a rendered page preview. |
| release_page_stream | `ReleasePageStream` | Delegate that releases the stream after .NET has finished writing to it. |

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import PreviewOptions, PreviewFormats

def create_page_stream(page_number: int):
    return open(f"./page-{page_number}.png", "wb")

def release_page_stream(page_number: int):
    # Stream is already flushed and closed by the .NET runtime.
    pass

with Comparer("./source.docx") as comparer:
    preview_opts = PreviewOptions(create_page_stream, release_page_stream)
    preview_opts.preview_format = PreviewFormats.PNG
    preview_opts.page_numbers = [1, 2, 3]
    comparer.source.generate_preview(preview_opts)
```

### See Also
* class [`PreviewOptions`](/comparison/python-net/groupdocs.comparison.options/previewoptions/)
