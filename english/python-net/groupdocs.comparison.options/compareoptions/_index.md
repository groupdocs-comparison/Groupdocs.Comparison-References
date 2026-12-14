---
title: CompareOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Allows setting different compare options."
type: docs
url: /python-net/groupdocs.comparison.options/compareoptions/
is_root: false
weight: 40
---


## CompareOptions class

Allows setting different compare options.

The CompareOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/compareoptions/__init__/) | Initializes a new instance of the [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/) class. |

### Properties
| Property | Description |
| :- | :- |
| [calculate_coordinates](/comparison/python-net/groupdocs.comparison.options/compareoptions/calculate_coordinates/) | The property indicates whether to calculate coordinates for changed components. |
| [calculate_coordinates_mode](/comparison/python-net/groupdocs.comparison.options/compareoptions/calculate_coordinates_mode/) | The coordinate calculation mode for changed components. |
| [changed_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/changed_item_style/) | The style for changed components. |
| [compare_bookmarks](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_bookmarks/) | The control to turn on comparison of bookmarks in Word format. |
| [compare_document_property](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_document_property/) | The control to turn on comparison of built and custom properties in Word format. |
| [compare_images_pdf](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_images_pdf/) | The control to turn on comparison of images in PDF format. |
| [compare_variable_property](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_variable_property/) | The control to enable comparison of variable properties in Word format. |
| [deleted_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/deleted_item_style/) | The style for deleted components. |
| [detalisation_level](/comparison/python-net/groupdocs.comparison.options/compareoptions/detalisation_level/) | The comparison detail level. |
| [detect_style_changes](/comparison/python-net/groupdocs.comparison.options/compareoptions/detect_style_changes/) | The property indicates whether to detect style changes. |
| [diagram_master_setting](/comparison/python-net/groupdocs.comparison.options/compareoptions/diagram_master_setting/) | The master option for Diagram. |
| [directory_compare](/comparison/python-net/groupdocs.comparison.options/compareoptions/directory_compare/) | The control to turn on comparison of folders. |
| [extended_summary_page](/comparison/python-net/groupdocs.comparison.options/compareoptions/extended_summary_page/) | The extended summary page flag indicates whether to add extended file comparison information to the summary page. |
| [folder_comparison_extension](/comparison/python-net/groupdocs.comparison.options/compareoptions/folder_comparison_extension/) | The format of the resulting folder comparison file. |
| [generate_summary_page](/comparison/python-net/groupdocs.comparison.options/compareoptions/generate_summary_page/) | The property indicates whether to add a summary page with detected changes statistics to the resultant document. |
| [header_footers_comparison](/comparison/python-net/groupdocs.comparison.options/compareoptions/header_footers_comparison/) | The control to turn on comparison of header/footer contents. |
| [ignore_change_settings](/comparison/python-net/groupdocs.comparison.options/compareoptions/ignore_change_settings/) | The settings to ignore changes based on similarity. |
| [images_inheritance_mode](/comparison/python-net/groupdocs.comparison.options/compareoptions/images_inheritance_mode/) | The source of images inheritance when image comparison is disabled. |
| [inserted_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/inserted_item_style/) | The style for inserted components. |
| [leave_gaps](/comparison/python-net/groupdocs.comparison.options/compareoptions/leave_gaps/) | The property indicates whether empty lines are displayed instead of inserted or deleted components in the final document (used with `show_inserted_content` or `show_deleted_content`). |
| [mark_changed_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_changed_content/) | The property indicates whether to use frames for shapes in Word Processing and for rectangles in Image documents. |
| [mark_line_breaks](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_line_breaks/) | The property indicating whether to mark line breaks. |
| [mark_nested_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_nested_content/) | The flag indicating whether to mark the children of a deleted or inserted element as deleted or inserted. |
| [ocr](/comparison/python-net/groupdocs.comparison.options/compareoptions/ocr/) | The OCR recognition settings used for comparing documents by their recognised text, or None. |
| [original_size](/comparison/python-net/groupdocs.comparison.options/compareoptions/original_size/) | The original sizes of compared documents. |
| [paper_size](/comparison/python-net/groupdocs.comparison.options/compareoptions/paper_size/) | The result document paper size. |
| [password_save_option](/comparison/python-net/groupdocs.comparison.options/compareoptions/password_save_option/) | The password save option. |
| [revision_author_name](/comparison/python-net/groupdocs.comparison.options/compareoptions/revision_author_name/) | The revision author name. Enabled if not null. Used when `word_track_changes` is True. |
| [sensitivity_of_comparison](/comparison/python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison/) | The sensitivity of comparison as a percentage. |
| [sensitivity_of_comparison_for_tables](/comparison/python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison_for_tables/) | The sensitivity of comparison for tables. |
| [show_deleted_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_deleted_content/) | The property indicates whether deleted components are shown in the resultant document. |
| [show_inserted_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_inserted_content/) | The property indicates whether to show inserted components in the resultant document. |
| [show_only_changed](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_only_changed/) | The property controls the display of only changed items. |
| [show_only_summary_page](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_only_summary_page/) | The property indicates whether only a summary page with statistics of detected changes is left in the resulting document. |
| [show_revisions](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_revisions/) | The property indicates whether to display other revisions in the resulting document. |
| [user_master_path](/comparison/python-net/groupdocs.comparison.options/compareoptions/user_master_path/) | The path to the user master's template for diagrams. |
| [word_track_changes](/comparison/python-net/groupdocs.comparison.options/compareoptions/word_track_changes/) | The control to enable comparison of Word track revisions. |
| [words_separator_chars](/comparison/python-net/groupdocs.comparison.options/compareoptions/words_separator_chars/) | The words separator characters used to split text into words. |

### Example

```python
from groupdocs.comparison.options import CompareOptions

options = CompareOptions()
options.sensitivity_of_comparison = 75
options.detect_style_changes = True
options.generate_summary_page = True
```

### Guides
Task guides that use `CompareOptions`:

* [Compare Multiple Documents](/comparison/python-net/guides/compare-multiple-documents/)
* [Accept or Reject Detected Changes](/comparison/python-net/guides/accept-or-reject-detected-changes/)

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
