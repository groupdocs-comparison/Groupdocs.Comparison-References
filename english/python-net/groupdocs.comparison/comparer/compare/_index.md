---
title: compare method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Compares documents without saving result with default options."
type: docs
url: /python-net/groupdocs.comparison/comparer/compare/
is_root: false
weight: 1030
---


## compare

Compares documents without saving result with default options.

Learn more

- More about how to compare documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/

```python
def compare(self):
    ...
```

## compare {#file_path}

Compares documents and saves result to file path.

- More about how to compare documents: How to compare documents (https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)

```python
def compare(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Result document path. |

**Returns:** None.

### Example

```python
from groupdocs.comparison import Comparer

def compare_documents():
    # Initialize Comparer with the source file path
    with Comparer("./source.docx") as comparer:
        # Add the target file and run the comparison
        comparer.add("./target.docx")
        comparer.compare("./result.docx")

if __name__ == "__main__":
    compare_documents()
```

## compare {#stream}

Compares documents and saves result to a file stream.

- More about how to compare documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/

```python
def compare(self, stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| stream | `io.RawIOBase` | Result document stream. |

### Example

```python
from groupdocs.comparison import Comparer

def compare_and_save_to_stream():
    with Comparer("./source.docx") as comparer:
        comparer.add("./target.docx")
        # Save result to a file stream
        with open("./result.docx", "wb") as out_stream:
            comparer.compare(out_stream)

if __name__ == "__main__":
    compare_and_save_to_stream()
```

## compare {#file_path-compare_options}

Compares documents and saves result to file path.

- More about how to compare documents: <https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/>
- More about advanced comparison options - accepting and rejecting detected changes, adjusting comparison sensitivity etc.: <https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/>

```python
def compare(self, file_path, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Result document file path. |
| compare_options | `CompareOptions` | Compare options. |

## compare {#document-compare_options}

Compares documents and saves result to a file stream.

Learn more
- More about how to compare documents: [How to compare documents in C#](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)
- More about advanced comparsion options - accepting and rejecting detected changes, adjusting comparison sensitivity etc.: [Advanced comparison options guide](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)

```python
def compare(self, document, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Result document stream. |
| compare_options | `CompareOptions` | Compare options. |

**Returns:** None.

## compare {#save_options-compare_options}

Compares documents without saving the result.

Learn more:

- More about how to compare documents: [How to compare documents in C#](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)
- More about advanced comparison options - accepting and rejecting detected changes, adjusting comparison sensitivity etc.: [Advanced comparison options guide](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)

```python
def compare(self, save_options, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| save_options | `SaveOptions` | Save options. |
| compare_options | `CompareOptions` | Compare options. |

## compare {#file_path-save_options}

Compares documents and saves the result to the specified file path.

Learn more:
- More about how to compare documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/

```python
def compare(self, file_path, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Result document file path. |
| save_options | `SaveOptions` | Save options. |

## compare {#document-save_options}

Compares documents and saves the result to a file stream.

Learn more

- More about how to compare documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/

```python
def compare(self, document, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Result document stream. |
| save_options | `SaveOptions` | Save options. |

**Returns:** None.

### Example

```python
from groupdocs.comparison import Comparer
from groupdocs.comparison.options import SaveOptions

with Comparer("./source.docx") as comparer:
    comparer.add("./target.docx")
    with open("./result.docx", "wb") as out_stream:
        comparer.compare(out_stream, SaveOptions())
```

## compare {#compare_options}

Compares documents without saving the result.

Learn more

- More about how to compare documents: [How to compare documents in C#](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)

```python
def compare(self, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| compare_options | `CompareOptions` | Compare options. |

### Example

```python
from groupdocs.comparison import Comparer

with Comparer("./source.docx") as comparer:
    comparer.add("./target.docx")
    comparer.compare("./result.docx")
```

## compare {#stream-save_options-compare_options}

Compares documents and saves result to a stream.

Learn more

- More about how to compare documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/
- More about advanced comparison options - accepting and rejecting detected changes, adjusting comparison sensitivity etc.: https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/

```python
def compare(self, stream, save_options, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| stream | `io.RawIOBase` | Result document stream. |
| save_options | `SaveOptions` | Save options. |
| compare_options | `CompareOptions` | Compare options. |

**Returns:** None.

## compare {#file_path-save_options-compare_options}

Compares documents and saves the result to the specified file path.

Learn more

- More about how to compare documents: [How to compare documents in C#](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)
- More about advanced comparison options - accepting and rejecting detected changes, adjusting comparison sensitivity etc.: [Advanced comparison options guide](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/compare-documents/)

```python
def compare(self, file_path, save_options, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Result document file path. |
| save_options | `SaveOptions` | Save options. |
| compare_options | `CompareOptions` | Compare options. |

### Aliases

These names call `compare` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `compare_stream` | `compare_stream(stream, save_options, compare_options)`<br>`compare_stream(document, compare_options)`<br>`compare_stream(document, save_options)`<br>`compare_stream(stream)` |
| `compare_streams` | `compare_streams(stream, save_options, compare_options)`<br>`compare_streams(document, compare_options)`<br>`compare_streams(document, save_options)`<br>`compare_streams(stream)` |
| `compare_file` | `compare_file(file_path, save_options, compare_options)`<br>`compare_file(file_path, compare_options)`<br>`compare_file(file_path, save_options)`<br>`compare_file(file_path)` |
| `compare_string` | `compare_string(file_path, save_options, compare_options)`<br>`compare_string(file_path, compare_options)`<br>`compare_string(file_path, save_options)`<br>`compare_string(file_path)` |
| `compare_save_options` | `compare_save_options(save_options, compare_options)` |
| `compare_compare_options` | `compare_compare_options(compare_options)` |

### See Also
* class [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/)
