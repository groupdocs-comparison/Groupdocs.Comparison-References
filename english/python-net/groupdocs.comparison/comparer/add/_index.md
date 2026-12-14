---
title: add method
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Adds file to comparison."
type: docs
url: /python-net/groupdocs.comparison/comparer/add/
is_root: false
weight: 1010
---


## add {#file_path}

Adds file to comparison.

```python
def add(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Compared file path. |

### Example

```python
    from groupdocs.comparison import Comparer

    with Comparer("source.docx") as comparer:
        comparer.add("target.docx")
        comparer.compare("result.docx")
    ```

## add {#file_path-compare_options}

Adds a folder to the comparison.

```python
def add(self, file_path, compare_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |
| compare_options | `CompareOptions` |  |

## add {#file_path-load_options}

Adds file to comparison with loading options specified.

- More about how to open and compare password-protected documents: https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/load-password-protected-documents/

```python
def add(self, file_path, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Compared file path. |
| load_options | `LoadOptions` | Load options. |

## add {#document}

Adds document stream to comparison.

- More about how to open and compare password-protected documents using GroupDocs.Comparison for Python via .NET: https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/load-password-protected-documents/

```python
def add(self, document):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Compared document stream. |

### Example

```python
from groupdocs.comparison import Comparer

with Comparer("source.docx") as comparer:
    comparer.add("target.docx")
    comparer.compare("result.docx")
```

## add {#document-load_options}

Adds a document stream to the comparison with the specified loading options.

- Learn more about how to open and compare password‑protected documents using GroupDocs.Comparison for Python via .NET: <https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/load-password-protected-documents/>

```python
def add(self, document, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Compared document stream. |
| load_options | `LoadOptions` | Load options. |

### Aliases

These names call `add` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `add_file` | `add_file(file_path, compare_options)`<br>`add_file(file_path, load_options)`<br>`add_file(file_path)` |
| `add_string` | `add_string(file_path, compare_options)`<br>`add_string(file_path, load_options)`<br>`add_string(file_path)` |
| `add_stream` | `add_stream(document, load_options)`<br>`add_stream(document)` |
| `add_streams` | `add_streams(document, load_options)`<br>`add_streams(document)` |

### See Also
* class [`Comparer`](/comparison/python-net/groupdocs.comparison/comparer/)
