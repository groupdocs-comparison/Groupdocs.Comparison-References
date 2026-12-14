---
title: get_revisions method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Gets list of all revisions."
type: docs
url: /python-net/groupdocs.comparison.words.revision/revisionhandler/get_revisions/
is_root: false
weight: 1030
---


## get_revisions

Gets list of all revisions.

```python
def get_revisions(self):
    ...
```

### Example

```python
from groupdocs.comparison.words.revision import RevisionHandler, RevisionAction, RevisionType, ApplyRevisionOptions

with RevisionHandler("./Document_with_revision.docx") as revision_handler:
    revisions = revision_handler.get_revisions()
    for revision in revisions:
        if revision.type == RevisionType.INSERTION:
            revision.action = RevisionAction.ACCEPT
        else:
            revision.action = RevisionAction.REJECT

    options = ApplyRevisionOptions()
    options.changes = revisions
    revision_handler.apply_revision_changes("./result.docx", options)
```

### See Also
* class [`RevisionHandler`](/comparison/python-net/groupdocs.comparison.words.revision/revisionhandler/)
