---
title: RevisionHandler class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents the main class that controls revision handling."
type: docs
url: /python-net/groupdocs.comparison.words.revision/revisionhandler/
is_root: false
weight: 30
---


## RevisionHandler class

Represents the main class that controls revision handling.

The RevisionHandler type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/__init__/#file_path) | Initializes a new RevisionHandler with the path to the file containing revisions. |
| [__init__](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/__init__/#file) | Initializes a new RevisionHandler instance with a source document stream containing revisions. |
| [__init__](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/__init__/#file-leave_open) | Initializes a new [`RevisionHandler`](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/) instance with a document stream containing revisions and explicit stream‑ownership control. |

### Methods
| Method | Description |
| :- | :- |
| [apply_revision_changes](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/apply_revision_changes/#changes) | Processes changes in revisions and applies them to the same file from which the revisions were taken. |
| [apply_revision_changes](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/apply_revision_changes/#file_path-changes) | Processes changes in revisions and writes the result to the specified file path. |
| [apply_revision_changes](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/apply_revision_changes/#document-changes) | Processes changes in revisions and writes the result to the document stream. |
| [dispose](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/dispose/) | Releases resources. |
| [get_revisions](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/get_revisions/) | Gets list of all revisions. |

### Example

```python
from groupdocs.comparison.words.revision import RevisionHandler, RevisionAction, ApplyRevisionOptions

with RevisionHandler("./Document_with_revision.docx") as revision_handler:
    options = ApplyRevisionOptions()
    options.common_handler = RevisionAction.ACCEPT
    revision_handler.apply_revision_changes("./result.docx", options)
```

### See Also
* module [`groupdocs.comparison.words.revision`](/comparison/python-net/groupdocs.comparison.words.revision/)
