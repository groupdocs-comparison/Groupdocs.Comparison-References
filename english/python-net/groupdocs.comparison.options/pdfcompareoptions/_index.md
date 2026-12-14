---
title: PdfCompareOptions class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The PDF document specific compare options, inheriting common options from CompareOptions."
type: docs
url: /python-net/groupdocs.comparison.options/pdfcompareoptions/
is_root: false
weight: 220
---


## PdfCompareOptions class

The PDF document specific compare options, inheriting common options from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/).

The PdfCompareOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/__init__/) | Initializes a new instance of the PdfCompareOptions class. |

### Properties
| Property | Description |
| :- | :- |
| [annotation_author_name](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/annotation_author_name/) | The author name used for annotations when [`PdfCompareOptions.DisplayMode`](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/display_mode/) is set to `PdfCompareOptions.ComparisonDisplayMode.Interleaved`. |
| [compare_images_pdf](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/compare_images_pdf/) | The value indicating whether to compare images in PDF documents. |
| [display_mode](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/display_mode/) | The layout mode for the comparison result document. |
| [images_inheritance_mode](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/images_inheritance_mode/) | The source of images inheritance when image comparison is disabled. |
| [pages_setup](/comparison/python-net/groupdocs.comparison.options/pdfcompareoptions/pages_setup/) | The page range to compare; when None, all pages are compared. |
| [calculate_coordinates](/comparison/python-net/groupdocs.comparison.options/compareoptions/calculate_coordinates/) | The property indicates whether to calculate coordinates for changed components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [calculate_coordinates_mode](/comparison/python-net/groupdocs.comparison.options/compareoptions/calculate_coordinates_mode/) | The coordinate calculation mode for changed components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [changed_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/changed_item_style/) | The style for changed components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [compare_bookmarks](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_bookmarks/) | The control to turn on comparison of bookmarks in Word format. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [compare_document_property](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_document_property/) | The control to turn on comparison of built and custom properties in Word format. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [compare_variable_property](/comparison/python-net/groupdocs.comparison.options/compareoptions/compare_variable_property/) | The control to enable comparison of variable properties in Word format. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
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
| [inserted_item_style](/comparison/python-net/groupdocs.comparison.options/compareoptions/inserted_item_style/) | The style for inserted components. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [leave_gaps](/comparison/python-net/groupdocs.comparison.options/compareoptions/leave_gaps/) | The property indicates whether empty lines are displayed instead of inserted or deleted components in the final document (used with `show_inserted_content` or `show_deleted_content`). (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [mark_changed_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_changed_content/) | The property indicates whether to use frames for shapes in Word Processing and for rectangles in Image documents. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [mark_line_breaks](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_line_breaks/) | The property indicating whether to mark line breaks. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [mark_nested_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/mark_nested_content/) | The flag indicating whether to mark the children of a deleted or inserted element as deleted or inserted. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [ocr](/comparison/python-net/groupdocs.comparison.options/compareoptions/ocr/) | The OCR recognition settings used for comparing documents by their recognised text, or None. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [original_size](/comparison/python-net/groupdocs.comparison.options/compareoptions/original_size/) | The original sizes of compared documents. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [paper_size](/comparison/python-net/groupdocs.comparison.options/compareoptions/paper_size/) | The result document paper size. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [password_save_option](/comparison/python-net/groupdocs.comparison.options/compareoptions/password_save_option/) | The password save option. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [revision_author_name](/comparison/python-net/groupdocs.comparison.options/compareoptions/revision_author_name/) | The revision author name. Enabled if not null. Used when `word_track_changes` is True. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [sensitivity_of_comparison](/comparison/python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison/) | The sensitivity of comparison as a percentage. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [sensitivity_of_comparison_for_tables](/comparison/python-net/groupdocs.comparison.options/compareoptions/sensitivity_of_comparison_for_tables/) | The sensitivity of comparison for tables. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_deleted_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_deleted_content/) | The property indicates whether deleted components are shown in the resultant document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_inserted_content](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_inserted_content/) | The property indicates whether to show inserted components in the resultant document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_only_changed](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_only_changed/) | The property controls the display of only changed items. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_only_summary_page](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_only_summary_page/) | The property indicates whether only a summary page with statistics of detected changes is left in the resulting document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [show_revisions](/comparison/python-net/groupdocs.comparison.options/compareoptions/show_revisions/) | The property indicates whether to display other revisions in the resulting document. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [user_master_path](/comparison/python-net/groupdocs.comparison.options/compareoptions/user_master_path/) | The path to the user master's template for diagrams. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [word_track_changes](/comparison/python-net/groupdocs.comparison.options/compareoptions/word_track_changes/) | The control to enable comparison of Word track revisions. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |
| [words_separator_chars](/comparison/python-net/groupdocs.comparison.options/compareoptions/words_separator_chars/) | The words separator characters used to split text into words. (inherited from [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/)) |

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
