---
title: ApplyRevisionOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Allows you to update the state of revisions before they are applied to the final document."
type: docs
url: /python-net/groupdocs.comparison.words.revision/applyrevisionoptions/
is_root: false
weight: 10
---


## ApplyRevisionOptions class

Allows you to update the state of revisions before they are applied to the final document.

The ApplyRevisionOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.words.revision/applyrevisionoptions/__init__/) |  |

### Properties
| Property | Description |
| :- | :- |
| [changes](/comparison/python-net/groupdocs.comparison.words.revision/applyrevisionoptions/changes/) | The list of revisions processed, which will be applied to the resulting document. |
| [common_handler](/comparison/python-net/groupdocs.comparison.words.revision/applyrevisionoptions/common_handler/) | The property indicates whether to apply one action for all revisions. |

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

### See Also
* module [`groupdocs.comparison.words.revision`](/comparison/python-net/groupdocs.comparison.words.revision/)
