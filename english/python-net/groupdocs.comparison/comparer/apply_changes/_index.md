---
title: apply_changes method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Accepts or rejects changes and applies them to the resultant document."
type: docs
url: /python-net/groupdocs.comparison/comparer/apply_changes/
is_root: false
weight: 1020
---


## apply_changes {#file_path-apply_change_options}

Accepts or rejects changes and applies them to the resultant document.

Learn more:
- More about how apply or reject detected differences between compared documents in a resultant document: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/accept-or-reject-detected-changes/

```python
def apply_changes(self, file_path, apply_change_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Result file path. |
| apply_change_options | `ApplyChangeOptions` | Options that specify which changes to apply and how. |

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import ApplyChangeOptions
from groupdocs.comparison.result import ComparisonAction

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    comparer.compare()
    changes = comparer.get_changes()
    # Reject the first detected change
    changes[0].comparison_action = ComparisonAction.REJECT
    apply_opts = ApplyChangeOptions()
    apply_opts.changes = changes
    comparer.apply_changes("result.docx", apply_opts)
```

## apply_changes {#stream-apply_change_options}

Accepts or rejects changes and applies them to the resultant document.

Learn more
- More about how apply or reject detected differences between compared documents in a resultant document: [How to apply or reject changes detected during document comparison in C#](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/accept-or-reject-detected-changes/)

```python
def apply_changes(self, stream, apply_change_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| stream | `io.RawIOBase` | Result document. |
| apply_change_options | `ApplyChangeOptions` | Apply change options. |

**Returns:** None.

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import ApplyChangeOptions
from groupdocs.comparison.result import ComparisonAction

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    comparer.compare()
    changes = comparer.get_changes()
    # Reject the first detected change
    changes[0].comparison_action = ComparisonAction.REJECT
    apply_opts = ApplyChangeOptions()
    apply_opts.changes = changes
    comparer.apply_changes("result.docx", apply_opts)
```

## apply_changes {#file_path-save_options-apply_change_options}

Accepts or rejects changes and applies them to the resultant document.

- More about how apply or reject detected differences between compared documents in a resultant document: How to apply or reject changes detected during document comparisonin C# (https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/accept-or-reject-detected-changes/)

```python
def apply_changes(self, file_path, save_options, apply_change_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Result file path. |
| save_options | `SaveOptions` | Save options. |
| apply_change_options | `ApplyChangeOptions` | Options that specify which changes to apply and how. |

## apply_changes {#stream-save_options-apply_change_options}

Accepts or rejects changes and applies them to the resultant document.

More about how to apply or reject detected differences between compared documents in a resultant document: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/accept-or-reject-detected-changes/

```python
def apply_changes(self, stream, save_options, apply_change_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| stream | `io.RawIOBase` | Result document. |
| save_options | `SaveOptions` | Save options. |
| apply_change_options | `ApplyChangeOptions` | Apply change options. |

### Aliases

These names call `apply_changes` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `apply_changes_file` | `apply_changes_file(file_path, save_options, apply_change_options)`<br>`apply_changes_file(file_path, apply_change_options)` |
| `apply_changes_string` | `apply_changes_string(file_path, save_options, apply_change_options)`<br>`apply_changes_string(file_path, apply_change_options)` |
| `apply_changes_stream` | `apply_changes_stream(stream, save_options, apply_change_options)`<br>`apply_changes_stream(stream, apply_change_options)` |
| `apply_changes_streams` | `apply_changes_streams(stream, save_options, apply_change_options)`<br>`apply_changes_streams(stream, apply_change_options)` |

### See Also
* class [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/)
