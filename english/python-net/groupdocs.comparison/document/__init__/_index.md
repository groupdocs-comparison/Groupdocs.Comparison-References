---
title: __init__ constructor
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Initializes a new instance of Document."
type: docs
url: /python-net/groupdocs.comparison/document/__init__/
is_root: false
weight: 10
---


## __init__ {#stream}

Initializes a new instance of [`Document`](/comparison/python-net/groupdocs.comparison/document/).

```python
def __init__(self, stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| stream | `io.RawIOBase` | Document stream. |

## __init__ {#file_path}

Initializes a new instance of [`Document`](/comparison/python-net/groupdocs.comparison/document/).

```python
def __init__(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Document path. |

## __init__ {#file_path-password}

Initializes a new [`Document`](/comparison/python-net/groupdocs.comparison/document/) instance.

```python
def __init__(self, file_path, password):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Document path. |
| password | `str` | Document password. |

### Example

```python
from groupdocs.comparison import Document

# Load a document from a file path
doc = Document("./source.docx")

# Load a password-protected document
protected_doc = Document("./protected.docx", password="myPassword")
```

## __init__ {#stream-password}

Initializes a new instance of [`Document`](/comparison/python-net/groupdocs.comparison/document/).

```python
def __init__(self, stream, password):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| stream | `io.RawIOBase` | Document stream. |
| password | `str` | Document password. |

### See Also
* class [`Document`](/comparison/python-net/groupdocs.comparison/document/)
