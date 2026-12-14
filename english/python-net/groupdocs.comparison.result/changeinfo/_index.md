---
title: ChangeInfo class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents information about change."
type: docs
url: /python-net/groupdocs.comparison.result/changeinfo/
is_root: false
weight: 10
---


## ChangeInfo class

Represents information about change.

The ChangeInfo type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.result/changeinfo/__init__/) |  |

### Properties
| Property | Description |
| :- | :- |
| [authors](/comparison/python-net/groupdocs.comparison.result/changeinfo/authors/) | The list of authors. |
| [box](/comparison/python-net/groupdocs.comparison.result/changeinfo/box/) | The coordinates of the changed element. |
| [column](/comparison/python-net/groupdocs.comparison.result/changeinfo/column/) | The zero-based column index of the changed cell. Populated for Cells comparer (XLSX, CSV, ODS, etc.), None otherwise. |
| [column_header](/comparison/python-net/groupdocs.comparison.result/changeinfo/column_header/) | The column header text taken from the first row of the worksheet for the corresponding column. Populated for Cells comparer when the first row contains header values, otherwise None. |
| [comparison_action](/comparison/python-net/groupdocs.comparison.result/changeinfo/comparison_action/) | The action (accept or reject) for this change, indicating what the comparison should do with the change. |
| [component_type](/comparison/python-net/groupdocs.comparison.result/changeinfo/component_type/) | The type of changed component. |
| [id](/comparison/python-net/groupdocs.comparison.result/changeinfo/id/) | The identifier of the change. |
| [page_info](/comparison/python-net/groupdocs.comparison.result/changeinfo/page_info/) | The page where the current change is placed. |
| [row](/comparison/python-net/groupdocs.comparison.result/changeinfo/row/) | The zero-based row index of the changed cell. |
| [source_text](/comparison/python-net/groupdocs.comparison.result/changeinfo/source_text/) | The changed text of the source document. |
| [style_changes](/comparison/python-net/groupdocs.comparison.result/changeinfo/style_changes/) | The array of style changes. |
| [target_text](/comparison/python-net/groupdocs.comparison.result/changeinfo/target_text/) | The changed text of the target document. |
| [text](/comparison/python-net/groupdocs.comparison.result/changeinfo/text/) | The text value of the change. |
| [type](/comparison/python-net/groupdocs.comparison.result/changeinfo/type/) | The type of change. |

### See Also
* module [`groupdocs.comparison.result`](/comparison/python-net/groupdocs.comparison.result/)
