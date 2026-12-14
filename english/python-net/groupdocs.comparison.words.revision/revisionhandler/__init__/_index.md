---
title: __init__ constructor
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Initializes a new RevisionHandler with the path to the file containing revisions."
type: docs
url: /python-net/groupdocs.comparison.words.revision/revisionhandler/__init__/
is_root: false
weight: 10
---


## __init__ {#file_path}

Initializes a new RevisionHandler with the path to the file containing revisions.

```python
def __init__(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |

### Example

```python
from groupdocs.comparison.words.revision import RevisionHandler, RevisionAction, ApplyRevisionOptions

def accept_all_revisions():
    with RevisionHandler("./Document_with_revision.docx") as revision_handler:
        options = ApplyRevisionOptions()
        options.common_handler = RevisionAction.ACCEPT
        revision_handler.apply_revision_changes("./result.docx", options)
```

## __init__ {#file}

Initializes a new RevisionHandler instance with a source document stream containing revisions.

```python
def __init__(self, file):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file | `io.RawIOBase` | Source document stream. |

### Example

```python
from groupdocs.comparison.words.revision import RevisionHandler

def process_revisions():
    with open("./Document_with_revision.docx", "rb") as src:
        with RevisionHandler(src) as handler:
            revisions = handler.get_revisions()
            print(f"Found {len(revisions)} revisions")

if __name__ == "__main__":
    process_revisions()
```

## __init__ {#file-leave_open}

Initializes a new [`RevisionHandler`](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/) instance with a document stream containing revisions and explicit stream‑ownership control.

When `leave_open` is `True`, the caller retains ownership of `file` and must dispose it. When `False` (default), [`RevisionHandler.dispose`](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/dispose/) closes the stream.

```python
def __init__(self, file, leave_open):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file | `io.RawIOBase` | Source document stream. |
| leave_open | `bool` | When `True`, the caller retains ownership of `file` and is responsible for disposing it. When `False` (default), `RevisionHandler.dispose` closes the stream. |

### Example

```python
from groupdocs.comparison.words.revision import RevisionHandler

def process_revisions():
    with open("./Document_with_revision.docx", "rb") as source_stream:
        with RevisionHandler(source_stream, leave_open=False) as revision_handler:
            revisions = revision_handler.get_revisions()
            print(f"Found {len(revisions)} revisions")

if __name__ == "__main__":
    process_revisions()
```

### See Also
* class [`RevisionHandler`](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/)
