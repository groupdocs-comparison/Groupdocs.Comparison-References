---
title: OcrChangeInfo class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents information about a change found by comparing recognized text."
type: docs
url: /python-net/groupdocs.comparison.result/ocrchangeinfo/
is_root: false
weight: 40
---


## OcrChangeInfo class

Represents information about a change found by comparing recognized text.

The OcrChangeInfo type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.result/ocrchangeinfo/__init__/) |  |

### Properties
| Property | Description |
| :- | :- |
| [confidence](/comparison/python-net/groupdocs.comparison.result/ocrchangeinfo/confidence/) | The confidence of the text recognition for this change. |
| [source_boxes](/comparison/python-net/groupdocs.comparison.result/ocrchangeinfo/source_boxes/) | The coordinates of the removed text on the source image, one rectangle per line of text. |
| [target_boxes](/comparison/python-net/groupdocs.comparison.result/ocrchangeinfo/target_boxes/) | The coordinates of the added text on the target image, one rectangle per line of text. |
| [authors](/comparison/python-net/groupdocs.comparison.result/changeinfo/authors/) | The list of authors. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [box](/comparison/python-net/groupdocs.comparison.result/changeinfo/box/) | The coordinates of the changed element. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [column](/comparison/python-net/groupdocs.comparison.result/changeinfo/column/) | The zero-based column index of the changed cell. Populated for Cells comparer (XLSX, CSV, ODS, etc.), None otherwise. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [column_header](/comparison/python-net/groupdocs.comparison.result/changeinfo/column_header/) | The column header text taken from the first row of the worksheet for the corresponding column. Populated for Cells comparer when the first row contains header values, otherwise None. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [comparison_action](/comparison/python-net/groupdocs.comparison.result/changeinfo/comparison_action/) | The action (accept or reject) for this change, indicating what the comparison should do with the change. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [component_type](/comparison/python-net/groupdocs.comparison.result/changeinfo/component_type/) | The type of changed component. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [id](/comparison/python-net/groupdocs.comparison.result/changeinfo/id/) | The identifier of the change. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [page_info](/comparison/python-net/groupdocs.comparison.result/changeinfo/page_info/) | The page where the current change is placed. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [row](/comparison/python-net/groupdocs.comparison.result/changeinfo/row/) | The zero-based row index of the changed cell. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [source_text](/comparison/python-net/groupdocs.comparison.result/changeinfo/source_text/) | The changed text of the source document. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [style_changes](/comparison/python-net/groupdocs.comparison.result/changeinfo/style_changes/) | The array of style changes. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [target_text](/comparison/python-net/groupdocs.comparison.result/changeinfo/target_text/) | The changed text of the target document. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [text](/comparison/python-net/groupdocs.comparison.result/changeinfo/text/) | The text value of the change. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |
| [type](/comparison/python-net/groupdocs.comparison.result/changeinfo/type/) | The type of change. (inherited from [`ChangeInfo`](/comparison/python-net/groupdocs.comparison.result/changeinfo/)) |

### See Also
* module [`groupdocs.comparison.result`](/comparison/python-net/groupdocs.comparison.result/)
