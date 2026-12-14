---
title: get_changes method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Gets list of changes between source and target file(s)."
type: docs
url: /python-net/groupdocs.comparison/comparer/get_changes/
is_root: false
weight: 1060
---


## get_changes

Gets list of changes between source and target file(s).

- More about how to obtain collection of detected differences between compared documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/get-list-of-changes/
- More about how to get changes coordinates at pages image preview when comparing documents using GroupDocs.Comparison for Python via .NET: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/get-changes-coordinates/

```python
def get_changes(self):
    ...
```

**Returns:** Iterable[GroupDocs.Comparison.Change]: Collection of detected changes.

### Example

```python
from groupdocs.comparison import Comparer

def get_list_of_changes():
    with Comparer("./source.docx") as comparer:
        comparer.add("./target.docx")
        comparer.compare()
        for change in comparer.get_changes():
            print(f"Type: {change.type.name}, Page: {change.page_info.page_number}, Id: {change.id}, Text: {change.text}")

if __name__ == "__main__":
    get_list_of_changes()
```

## get_changes {#get_change_options}

Gets list of changes between source and target file(s).

Learn more

- More about how to obtain collection of detected differences between compared documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/get-list-of-changes/
- More about how to get changes coordinates at pages image preview when comparing documents using GroupDocs.Comparison for Python via .NET: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/get-changes-coordinates/

```python
def get_changes(self, get_change_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| get_change_options | `GetChangeOptions` | Get change options |

## get_changes {#filter}

Gets list of changes between source and target file(s).

```python
def get_changes(self, filter):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| filter | `ChangeType` | Specifies change type. |

### Aliases

These names call `get_changes` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `get_changes_get_change_options` | `get_changes_get_change_options(get_change_options)` |
| `get_changes_change_type` | `get_changes_change_type(filter)` |

### See Also
* class [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/)
