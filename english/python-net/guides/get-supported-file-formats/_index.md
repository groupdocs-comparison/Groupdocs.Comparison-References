---
title: Get Supported File Formats Programmatically
linkTitle: "Get supported formats (API)"
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Programmatically enumerate the list of file formats supported by GroupDocs.Comparison for Python via .NET via FileType.get_supported_file_types()."
type: docs
url: /python-net/guides/get-supported-file-formats/
is_root: false
weight: 130
---


If you need the [full list of formats](https://docs.groupdocs.com/comparison/python-net/supported-document-formats/) at runtime — for example, to validate user input — use the static `FileType.get_supported_file_types()` method.

## Example: List all supported file formats

{{< tabs "get-supported-formats">}}
{{< tab "get_supported_file_formats.py" >}}
```python
from groupdocs.comparison.result import FileType

def get_supported_file_formats():
    supported_file_types = FileType.get_supported_file_types()
    for file_type in sorted(supported_file_types, key=lambda x: x.extension):
        print(file_type)
    print("\nSupported file types retrieved successfully.")

if __name__ == "__main__":
    get_supported_file_formats()
```
{{< /tab >}}
{{< tab "get-supported-file-formats.txt" >}}  
```text
ActionScript Programming Language format (.as)
ActionScript Programming Language format (.as3)
Assembler Programming Language format (.asm)
Type of interpreter that processes shell commands (.bash)
File determines the behavior of interactive shells (.bashrc)
Script file in DOS, OS/2 and Microsoft Windows (.bat)
Configuration file for package control on the server-side (.bowerrc)
C-Based Programming Language format (.c)
CAD file format (.cad)
[TRUNCATED]
```
[Download full output](https://docs.groupdocs.com/comparison/python-net/_output_files/developer-guide/get-supported-file-formats/get_supported_file_formats/get-supported-file-formats.txt)
{{< /tab >}}
{{< /tabs >}}
