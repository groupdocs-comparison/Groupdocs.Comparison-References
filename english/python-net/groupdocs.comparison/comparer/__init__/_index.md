---
title: __init__ constructor
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Initializes a new Comparer with the source file path."
type: docs
url: /python-net/groupdocs.comparison/comparer/__init__/
is_root: false
weight: 10
---


## __init__ {#file_path}

Initializes a new Comparer with the source file path.

Learn more

- More about file types supported by GroupDocs.Comparison: Document formats supported by GroupDocs.Comparison (https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/)

```python
def __init__(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path. |

### Example

```python
from groupdocs.comparison import Comparer

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    comparer.compare("result.docx")
```

## __init__ {#folder_path-compare_options}

Initializes a new Comparer with a source folder path and compare options.

- More about file types supported by GroupDocs.Comparison: [Document formats supported by GroupDocs.Comparison](https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/)

```python
def __init__(self, folder_path, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| folder_path | `str` | Folder path. |
| compare_options | `CompareOptions` | Compare options. |

## __init__ {#file_path-load_options}

Initializes a new Comparer with the source file path and optional load options.

- More about file types supported by GroupDocs.Comparison: Document formats supported by GroupDocs.Comparison (https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/)
- More about how to open and compare password-protected documents: Open and compare password-protected documents (https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/load-password-protected-documents/)
- More about how to open and compare documents from URL, FTP, Amazon S3, Azure Blob Storage and others: Open and compare documents from third-party storages (https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/)

```python
def __init__(self, file_path, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path. |
| load_options | `LoadOptions` | Load options. |

## __init__ {#file_path-settings}

Initializes a new [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/) instance with the source file path and optional comparison settings.

Learn more:

- More about file types supported by GroupDocs.Comparison: Document formats supported by GroupDocs.Comparison (https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/)

```python
def __init__(self, file_path, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path. |
| settings | `ComparerSettings` | Settings for comparison. |

## __init__ {#file_path-load_options-settings}

Initializes a new Comparer with the source file path, optional load options, and comparison settings.

Learn more:
- More about file types supported by GroupDocs.Comparison: Document formats supported by GroupDocs.Comparison (https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/)
- More about how to open and compare password-protected documents: Open and compare password-protected documents (https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/load-password-protected-documents/)
- More about how to open and compare document from URL, FTP, Amazon S3, Azure Blob Storage and others: Open and compare documents from third-party storages (https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/)

```python
def __init__(self, file_path, load_options, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path. |
| load_options | `LoadOptions` | Load options. |
| settings | `ComparerSettings` | Settings for comparison. |

## __init__ {#document}

Initializes a new [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/) with a source document stream.

- More about file types supported by GroupDocs.Comparison: [Document formats supported by GroupDocs.Comparison](https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/)

```python
def __init__(self, document):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Source document stream (`io.RawIOBase`). |

### Example

```python
from groupdocs.comparison import Comparer

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    comparer.compare("result.docx")
```

## __init__ {#document-load_options}

Initializes a new Comparer with a source document stream and optional load options.

Learn more

- More about file types supported by GroupDocs.Comparison: [Document formats supported by GroupDocs.Comparison](https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/)
- More about how to open and compare password-protected documents: [Open and compare password-protected documents](https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/load-password-protected-documents/)
- More about how to open and compare document from URL, FTP, Amazon S3, Azure Blob Storage and others: [Open and compare documents from third-party storages](https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/)

```python
def __init__(self, document, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Source document stream. |
| load_options | `LoadOptions` | Load options. |

## __init__ {#document-settings}

Initializes a new Comparer with a source document stream and optional comparison settings.

- More about file types supported by GroupDocs.Comparison: https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/

```python
def __init__(self, document, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Source document stream. |
| settings | `ComparerSettings` | Settings for comparison. |

## __init__ {#document-load_options-settings}

Initializes a new Comparer with a document stream, load options, and comparison settings.

Learn more

- More about file types supported by GroupDocs.Comparison: Document formats supported by GroupDocs.Comparison (<https://docs.groupdocs.com/comparison/python-net/getting-started/supported-document-formats/>)
- More about how to open and compare password-protected documents: Open and compare password-protected documents (<https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/load-password-protected-documents/>)
- More about how to open and compare document from URL, FTP, Amazon S3, Azure Blob Storage and others: Open and compare documents from third-party storages (<https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/>)

```python
def __init__(self, document, load_options, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Source document stream. |
| load_options | `LoadOptions` | Load options. |
| settings | `ComparerSettings` | Settings for comparison. |

### See Also
* class [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/)
