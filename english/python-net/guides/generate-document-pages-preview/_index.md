---
title: Generate Document Pages Preview
linkTitle: "Generate page previews"
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Render lightweight thumbnail images for selected document pages using PreviewOptions and Document.generate_preview() from GroupDocs.Comparison for Python via .NET."
type: docs
url: /python-net/guides/generate-document-pages-preview/
is_root: false
weight: 110
---


GroupDocs.Comparison can render thumbnail images of selected pages — useful for review dashboards, file browsers, and any UI that needs a quick visual reference without downloading the full document.

## Example: Render PNG previews of selected pages

{{< tabs "generate-page-previews">}}
{{< tab "generate_document_pages_preview.py" >}}
```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import PreviewOptions, PreviewFormats

def create_page_stream(page_number):
    # Return a writable stream — GroupDocs.Comparison writes the rendered page into it.
    return open(f"./page-{page_number}.png", "wb")

def release_page_stream(page_number):
    # The stream returned from create_page_stream has already been flushed and
    # closed by .NET. This hook is for any per-page bookkeeping you want to do.
    pass

def generate_document_pages_preview():
    with Comparer("./source.docx") as comparer:
        preview_options = PreviewOptions(create_page_stream, release_page_stream)
        preview_options.preview_format = PreviewFormats.PNG
        preview_options.page_numbers = [1, 2, 3]
        comparer.source.generate_preview(preview_options)

if __name__ == "__main__":
    generate_document_pages_preview()
```
{{< /tab >}}
{{< tab "source.docx" >}}

`source.docx` is the document used in this example. Click [here](https://docs.groupdocs.com/comparison/python-net/_sample_files/developer-guide/generate-document-pages-preview/source.docx) to download it.

{{< /tab >}}
{{< tab "generate-document-pages-preview-outputs.zip" >}}  
```text
page-1.png (67 KB)
page-2.png (71 KB)
page-3.png (23 KB)
```
[Download full output](https://docs.groupdocs.com/comparison/python-net/_output_files/developer-guide/generate-document-pages-preview/generate_document_pages_preview/generate-document-pages-preview-outputs.zip)
{{< /tab >}}
{{< /tabs >}}

You can choose the output format (PNG / JPEG), control resolution, and render only selected pages.

Use case: generate thumbnails for a review dashboard without downloading full documents.
