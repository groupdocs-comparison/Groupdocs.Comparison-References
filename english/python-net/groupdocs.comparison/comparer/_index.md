---
title: Comparer class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Represents the main class that controls the documents comparison process."
type: docs
url: /python-net/groupdocs.comparison/comparer/
is_root: false
weight: 10
---


## Comparer class

Represents the main class that controls the documents comparison process.

The Comparer type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#file_path) | Initializes a new Comparer with the source file path. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#folder_path-compare_options) | Initializes a new Comparer with a source folder path and compare options. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#file_path-load_options) | Initializes a new Comparer with the source file path and optional load options. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#file_path-settings) | Initializes a new [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/) instance with the source file path and optional comparison settings. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#file_path-load_options-settings) | Initializes a new Comparer with the source file path, optional load options, and comparison settings. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#document) | Initializes a new [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/) with a source document stream. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#document-load_options) | Initializes a new Comparer with a source document stream and optional load options. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#document-settings) | Initializes a new Comparer with a source document stream and optional comparison settings. |
| [__init__](/comparison/python-net/groupdocs.comparison/comparer/__init__/#document-load_options-settings) | Initializes a new Comparer with a document stream, load options, and comparison settings. |

### Methods
| Method | Description |
| :- | :- |
| [add](/comparison/python-net/groupdocs.comparison/comparer/add/#file_path) | Adds file to comparison. |
| [add](/comparison/python-net/groupdocs.comparison/comparer/add/#file_path-compare_options) | Adds a folder to the comparison. |
| [add](/comparison/python-net/groupdocs.comparison/comparer/add/#file_path-load_options) | Adds file to comparison with loading options specified. |
| [add](/comparison/python-net/groupdocs.comparison/comparer/add/#document) | Adds document stream to comparison. |
| [add](/comparison/python-net/groupdocs.comparison/comparer/add/#document-load_options) | Adds a document stream to the comparison with the specified loading options. |
| [apply_changes](/comparison/python-net/groupdocs.comparison/comparer/apply_changes/#file_path-apply_change_options) | Accepts or rejects changes and applies them to the resultant document. |
| [apply_changes](/comparison/python-net/groupdocs.comparison/comparer/apply_changes/#stream-apply_change_options) | Accepts or rejects changes and applies them to the resultant document. |
| [apply_changes](/comparison/python-net/groupdocs.comparison/comparer/apply_changes/#file_path-save_options-apply_change_options) | Accepts or rejects changes and applies them to the resultant document. |
| [apply_changes](/comparison/python-net/groupdocs.comparison/comparer/apply_changes/#stream-save_options-apply_change_options) | Accepts or rejects changes and applies them to the resultant document. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/) | Compares documents without saving result with default options. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#file_path) | Compares documents and saves result to file path. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#stream) | Compares documents and saves result to a file stream. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#file_path-compare_options) | Compares documents and saves result to file path. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#document-compare_options) | Compares documents and saves result to a file stream. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#save_options-compare_options) | Compares documents without saving the result. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#file_path-save_options) | Compares documents and saves the result to the specified file path. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#document-save_options) | Compares documents and saves the result to a file stream. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#compare_options) | Compares documents without saving the result. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#stream-save_options-compare_options) | Compares documents and saves result to a stream. |
| [compare](/comparison/python-net/groupdocs.comparison/comparer/compare/#file_path-save_options-compare_options) | Compares documents and saves the result to the specified file path. |
| [compare_directory](/comparison/python-net/groupdocs.comparison/comparer/compare_directory/#file_path-compare_options) | Compares a directory and saves the result to the specified file path. |
| [dispose](/comparison/python-net/groupdocs.comparison/comparer/dispose/) | Releases resources. |
| [get_changes](/comparison/python-net/groupdocs.comparison/comparer/get_changes/) | Gets list of changes between source and target file(s). |
| [get_changes](/comparison/python-net/groupdocs.comparison/comparer/get_changes/#get_change_options) | Gets list of changes between source and target file(s). |
| [get_changes](/comparison/python-net/groupdocs.comparison/comparer/get_changes/#filter) | Gets list of changes between source and target file(s). |
| [get_result_document_stream](/comparison/python-net/groupdocs.comparison/comparer/get_result_document_stream/) | Returns the stream of the result document, or None if the stream does not exist. |
| [get_result_string](/comparison/python-net/groupdocs.comparison/comparer/get_result_string/) | Gets the result string after comparison (text comparison only). |

### Properties
| Property | Description |
| :- | :- |
| [result](/comparison/python-net/groupdocs.comparison/comparer/result/) | The result document. |
| [source](/comparison/python-net/groupdocs.comparison/comparer/source/) | The source file that is being compared. |
| [source_folder](/comparison/python-net/groupdocs.comparison/comparer/source_folder/) | The source folder that is being compared. |
| [target_folder](/comparison/python-net/groupdocs.comparison/comparer/target_folder/) | The target folder that is being compared. |
| [targets](/comparison/python-net/groupdocs.comparison/comparer/targets/) | The list of target files to compare with source file. |

### Example

```python
from groupdocs.comparison import Comparer

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    comparer.compare("result.docx")
```

### Guides
Task guides that use `Comparer`:

* [Quick Start Guide](/comparison/python-net/guides/quick-start-guide/)
* [Compare Documents](/comparison/python-net/guides/compare-documents/)
* [Compare Word Documents](/comparison/python-net/guides/compare-word-documents/)
* [Compare PDF Documents](/comparison/python-net/guides/compare-pdf-documents/)
* [Compare Multiple Documents](/comparison/python-net/guides/compare-multiple-documents/)
* [Get List of Changes](/comparison/python-net/guides/get-list-of-changes/)
* [Accept or Reject Detected Changes](/comparison/python-net/guides/accept-or-reject-detected-changes/)
* [Generate Document Pages Preview](/comparison/python-net/guides/generate-document-pages-preview/)
* [Get Document Information](/comparison/python-net/guides/getting-document-info/)

### See Also
* module [`groupdocs.comparison`](/comparison/python-net/groupdocs.comparison/)
