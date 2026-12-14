---
title: Compare Word Documents
linkTitle: "Compare Word documents"
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Compare Microsoft Word (.doc, .docx) documents and detect text, formatting, and style differences using GroupDocs.Comparison for Python via .NET."
type: docs
url: /python-net/guides/compare-word-documents/
is_root: false
weight: 60
---


[GroupDocs.Comparison for Python via .NET](https://products.groupdocs.com/comparison/python-net) compares Word documents and highlights differences in text, formatting, styles, and structure. Typical use cases include legal contracts, business reports, and any collaborative editing workflow where accurate change tracking matters.

The API:

- Compares **DOC and DOCX** files (and Word-compatible formats such as RTF, ODT, DOT, DOTX).
- Highlights insertions, deletions, and formatting changes.
- Exports the result as a Word document or any other supported format.

## Steps to compare Word documents

1. Create a [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/) instance and load the source Word document.
2. Add one or more target Word documents via `add()`.
3. Call `compare()` to generate the result file.

## Example: Compare Word documents

{{< tabs "compare-word">}}
{{< tab "compare_word_documents.py" >}}
```python
from groupdocs.comparison import Comparer

def compare_word_documents():
    with Comparer("./source.docx") as comparer:
        comparer.add("./target.docx")
        comparer.compare("./result.docx")

if __name__ == "__main__":
    compare_word_documents()
```
{{< /tab >}}
{{< tab "source.docx" >}}

`source.docx` is the source file used in this example. Click [here](https://docs.groupdocs.com/comparison/python-net/_sample_files/developer-guide/comparing-documents/compare-word-documents/source.docx) to download it.

{{< /tab >}}
{{< tab "target.docx" >}}

`target.docx` is the target file used in this example. Click [here](https://docs.groupdocs.com/comparison/python-net/_sample_files/developer-guide/comparing-documents/compare-word-documents/target.docx) to download it.

{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 11 KB)
```
[Download full output](https://docs.groupdocs.com/comparison/python-net/_output_files/developer-guide/comparing-documents/compare-word-documents/compare_word_documents/result.docx)
{{< /tab >}}
{{< /tabs >}}

## Word-specific options

The base flow above works for any Word format. [`WordCompareOptions`](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/), a [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/) for Word documents, adds the options that apply to them; [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/) still has most of them, but .NET marks them obsolete there. [`WordCompareOptions`](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/) writes the changes as Word revisions unless `display_mode` is `HIGHLIGHT`:

| Option | Purpose | Topic |
|---|---|---|
| `display_mode` | Write the changes as Word revisions (`REVISIONS`, the default) or highlight them (`HIGHLIGHT`) | [Word track changes](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/word-track-changes/) |
| `compare_bookmarks` | Report the bookmarks added or removed | [Compare bookmarks in Word documents](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-bookmarks-in-word/) |
| `revision_author_name` | Name the author of the result's revisions | [Setting author of changes](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/setting-author-of-changes/) |
| `show_revisions` | Keep or leave out the revisions the documents already carry | [Show revisions](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/show-revisions/) |
| `compare_variable_property` / `compare_document_property` | Compare document variables and properties | [Compare variables and document properties](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-of-variables-and-document-properties/) |

[Word document comparison options](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/word-compare-options/) compares the two display modes and lists what changes when an option moves from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/) to [`WordCompareOptions`](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/).

## Related topics

- [Accept or reject detected changes](/comparison/python-net/guides/accept-or-reject-detected-changes/) — apply only the changes you want.
- [Accept or reject revisions](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/accept-or-reject-revisions/) — process Word Track Changes revisions independently of comparison.
- [Customize changes styles](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/customize-changes-styles/) — change colours and decorations for inserted/deleted/changed items.
