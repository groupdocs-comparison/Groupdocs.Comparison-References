---
title: WordCompareOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents Word document specific compare options."
type: docs
url: /python-net/groupdocs.comparison.options/wordcompareoptions/
is_root: false
weight: 290
---


## WordCompareOptions class

Represents Word document specific compare options.

Inherits common options from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/).

The WordCompareOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/__init__/) | Initializes a new instance of the [`WordCompareOptions`](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/) class. |

### Properties
| Property | Description |
| :- | :- |
| [compare_bookmarks](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/compare_bookmarks/) | The property indicates whether bookmarks in the source and target documents are compared and differences are included in the result. |
| [compare_document_property](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/compare_document_property/) | The flag indicating whether built-in and custom document properties are compared and differences are included in the result (e.g., on the properties summary page). |
| [compare_variable_property](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/compare_variable_property/) | The property determines whether document variable properties (e.g., DOCVARIABLE fields) are compared and differences are included in the result. |
| [display_mode](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/display_mode/) | The display mode for comparison results, either as Word revisions in Track Changes mode (`WordCompareOptions.comparison_display_mode.revisions`) or as highlighted changes rendered directly into the document (`WordCompareOptions.comparison_display_mode.highlight`). |
| [leave_gaps](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/leave_gaps/) | The property determines whether empty lines are left in place of inserted or deleted content to preserve layout and line count; it is used together with [`CompareOptions.ShowInsertedContent`](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_inserted_content/) and [`CompareOptions.ShowDeletedContent`](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_deleted_content/). |
| [mark_line_breaks](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/mark_line_breaks/) | The property indicates whether paragraph (line) breaks that differ between documents are visually marked in the result. |
| [revision_author_name](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/revision_author_name/) | The author name used for revisions when `WordTrackChanges` is enabled. If set, this name is applied to revision markup in the result document. |
| [show_revisions](/comparison/python-net/groupdocs.comparison.options/wordcompareoptions/show_revisions/) | The result document keeps revision markup visible when set to True; when False, all revisions are accepted and the result appears as final text. |
| [calculate_coordinates](/comparison/python-net/groupdocs.comparison.options/compareoptions/calculate_coordinates/) | The property indicates whether to calculate coordinates for changed components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [calculate_coordinates_mode](/comparison/python-net/groupdocs.comparison.options/compareoptions/calculate_coordinates_mode/) | The coordinate calculation mode for changed components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [changed_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/changed_item_style/) | The style for changed components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [compare_images_pdf](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_images_pdf/) | The control to turn on comparison of images in PDF format. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [deleted_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/deleted_item_style/) | The style for deleted components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [detalisation_level](/comparison/python-net/groupdocs.comparison.options/compareoptions/detalisation_level/) | The comparison detail level. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [detect_style_changes](/comparison/python-net/groupdocs.comparison.options/compareoptions/detect_style_changes/) | The property indicates whether to detect style changes. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [diagram_master_setting](/comparison/python-net/groupdocs.comparison.options/compareoptions/diagram_master_setting/) | The master option for Diagram. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [directory_compare](/comparison/python-net/groupdocs.comparison.options/compareoptions/directory_compare/) | The control to turn on comparison of folders. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [extended_summary_page](/comparison/python-net/groupdocs.comparison.options/compareoptions/extended_summary_page/) | The extended summary page flag indicates whether to add extended file comparison information to the summary page. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [folder_comparison_extension](/comparison/python-net/groupdocs.comparison.options/compareoptions/folder_comparison_extension/) | The format of the resulting folder comparison file. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [generate_summary_page](/comparison/python-net/groupdocs.comparison.options/compareoptions/generate_summary_page/) | The property indicates whether to add a summary page with detected changes statistics to the resultant document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [header_footers_comparison](/comparison/python-net/groupdocs.comparison.options/compareoptions/header_footers_comparison/) | The control to turn on comparison of header/footer contents. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [ignore_change_settings](/comparison/python-net/groupdocs.comparison.options/compareoptions/ignore_change_settings/) | The settings to ignore changes based on similarity. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [images_inheritance_mode](/comparison/python-net/groupdocs.comparison.options/compareoptions/images_inheritance_mode/) | The source of images inheritance when image comparison is disabled. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [inserted_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/inserted_item_style/) | The style for inserted components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [mark_changed_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_changed_content/) | The property indicates whether to use frames for shapes in Word Processing and for rectangles in Image documents. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [mark_nested_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_nested_content/) | The flag indicating whether to mark the children of a deleted or inserted element as deleted or inserted. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [ocr](/comparison/python-net/groupdocs.comparison.options/compareoptions/ocr/) | The OCR recognition settings used for comparing documents by their recognised text, or None. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [original_size](/comparison/python-net/groupdocs.comparison.options/compareoptions/original_size/) | The original sizes of compared documents. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [paper_size](/comparison/python-net/groupdocs.comparison.options/compareoptions/paper_size/) | The result document paper size. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [password_save_option](/comparison/python-net/groupdocs.comparison.options/compareoptions/password_save_option/) | The password save option. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [sensitivity_of_comparison](/comparison/python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison/) | The sensitivity of comparison as a percentage. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [sensitivity_of_comparison_for_tables](/comparison/python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison_for_tables/) | The sensitivity of comparison for tables. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_deleted_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_deleted_content/) | The property indicates whether deleted components are shown in the resultant document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_inserted_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_inserted_content/) | The property indicates whether to show inserted components in the resultant document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_only_changed](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_only_changed/) | The property controls the display of only changed items. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_only_summary_page](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_only_summary_page/) | The property indicates whether only a summary page with statistics of detected changes is left in the resulting document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [user_master_path](/comparison/python-net/groupdocs.comparison.options/compareoptions/user_master_path/) | The path to the user master's template for diagrams. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [word_track_changes](/comparison/python-net/groupdocs.comparison.options/compareoptions/word_track_changes/) | The control to enable comparison of Word track revisions. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [words_separator_chars](/comparison/python-net/groupdocs.comparison.options/compareoptions/words_separator_chars/) | The words separator characters used to split text into words. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
