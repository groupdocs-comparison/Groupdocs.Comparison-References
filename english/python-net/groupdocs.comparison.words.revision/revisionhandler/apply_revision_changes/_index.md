---
title: apply_revision_changes method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Processes changes in revisions and applies them to the same file from which the revisions were taken."
type: docs
url: /python-net/groupdocs.comparison.words.revision/revisionhandler/apply_revision_changes/
is_root: false
weight: 1010
---


## apply_revision_changes {#changes}

Processes changes in revisions and applies them to the same file from which the revisions were taken.

```python
def apply_revision_changes(self, changes):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| changes | `ApplyRevisionOptions` | List of changed revisions. |

**Returns:** None.

## apply_revision_changes {#file_path-changes}

Processes changes in revisions and writes the result to the specified file path.

```python
def apply_revision_changes(self, file_path, changes):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Result file path. |
| changes | `ApplyRevisionOptions` | List of changed revisions. |

### Example

```python
from groupdocs.comparison.words.revision import RevisionHandler, RevisionAction, ApplyRevisionOptions

def accept_all_revisions():
    with RevisionHandler("./Document_with_revision.docx") as revision_handler:
        options = ApplyRevisionOptions()
        options.common_handler = RevisionAction.ACCEPT
        revision_handler.apply_revision_changes("./result.docx", options)

if __name__ == "__main__":
    accept_all_revisions()
```

## apply_revision_changes {#document-changes}

Processes changes in revisions and writes the result to the document stream.

```python
def apply_revision_changes(self, document, changes):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Path to the result document. |
| changes | `ApplyRevisionOptions` | List of changed revisions. |

### Example

```python
from groupdocs.comparison.words.revision import RevisionHandler, RevisionAction, ApplyRevisionOptions

def accept_all_revisions():
    with RevisionHandler("./Document_with_revision.docx") as revision_handler:
        options = ApplyRevisionOptions()
        options.common_handler = RevisionAction.ACCEPT
        revision_handler.apply_revision_changes("./result.docx", options)

if __name__ == "__main__":
    accept_all_revisions()
```

### Aliases

These names call `apply_revision_changes` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `apply_revision_changes_file` | `apply_revision_changes_file(file_path, changes)` |
| `apply_revision_changes_string` | `apply_revision_changes_string(file_path, changes)` |
| `apply_revision_changes_stream` | `apply_revision_changes_stream(document, changes)` |
| `apply_revision_changes_streams` | `apply_revision_changes_streams(document, changes)` |
| `apply_revision_changes_apply_revision_options` | `apply_revision_changes_apply_revision_options(changes)` |

### See Also
* class [`RevisionHandler`](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/)
