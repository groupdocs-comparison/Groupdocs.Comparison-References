---
title: Get List of Changes
linkTitle: "Get list of changes"
second_title: GroupDocs.Comparison for Python via .NET API References
description: "Retrieve the collection of detected changes after a comparison and iterate over them programmatically using GroupDocs.Comparison for Python via .NET."
type: docs
url: /python-net/guides/get-list-of-changes/
is_root: false
weight: 90
---


[GroupDocs.Comparison for Python via .NET](https://products.groupdocs.com/comparison/python-net) populates an internal change list during the comparison. After calling `compare()`, retrieve the changes via `get_changes()`.

## Example 1: Get the list of changes from file paths

{{< tabs "get-changes-path">}}
{{< tab "get_list_of_changes.py" >}}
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
{{< /tab >}}
{{< tab "source.docx" >}}

`source.docx` is the source file used in this example. Click [here](https://docs.groupdocs.com/comparison/python-net/_sample_files/developer-guide/comparing-documents/get-list-of-changes/source.docx) to download it.

{{< /tab >}}
{{< tab "target.docx" >}}

`target.docx` is the target file used in this example. Click [here](https://docs.groupdocs.com/comparison/python-net/_sample_files/developer-guide/comparing-documents/get-list-of-changes/target.docx) to download it.

{{< /tab >}}
{{< tab "get-list-of-changes.txt" >}}  
```text
Type: INSERTED, Page: 1, Id: 0, Text: Returned by Northwind, 11 December
Type: DELETED, Page: 1, Id: 1, Text: Draft for Northwind review
Type: DELETED, Page: 2, Id: 2, Text: 40
Type: INSERTED, Page: 2, Id: 3, Text: 85
Type: INSERTED, Page: 2, Id: 4, Text:  Deliveries arrive between 06:00 and 08:00; a delivery that misses the window is made by 12:00 the same day.
Type: DELETED, Page: 2, Id: 5, Text: 30
Type: INSERTED, Page: 2, Id: 6, Text: 45
[TRUNCATED]
```
[Download full output](https://docs.groupdocs.com/comparison/python-net/_output_files/developer-guide/comparing-documents/get-list-of-changes/get_list_of_changes/get-list-of-changes.txt)
{{< /tab >}}
{{< /tabs >}}

Use case: build a custom report UI listing every difference with pagination info.

## Example 2: Get the list of changes from streams

{{< tabs "get-changes-stream">}}
{{< tab "get_list_of_changes_stream.py" >}}
```python
from groupdocs.comparison import Comparer

def get_list_of_changes_stream():
    with open("./source.docx", "rb") as source_stream, \
         open("./target.docx", "rb") as target_stream:
        with Comparer(source_stream) as comparer:
            comparer.add(target_stream)
            comparer.compare()
            for change in comparer.get_changes():
                print(f"Type: {change.type.name}, Page: {change.page_info.page_number}, Id: {change.id}, Text: {change.text}")

if __name__ == "__main__":
    get_list_of_changes_stream()
```
{{< /tab >}}
{{< tab "source.docx" >}}

`source.docx` is the source file used in this example. Click [here](https://docs.groupdocs.com/comparison/python-net/_sample_files/developer-guide/comparing-documents/get-list-of-changes/source.docx) to download it.

{{< /tab >}}
{{< tab "get-list-of-changes-stream.txt" >}}  
```text
Type: INSERTED, Page: 1, Id: 0, Text: Returned by Northwind, 11 December
Type: DELETED, Page: 1, Id: 1, Text: Draft for Northwind review
Type: DELETED, Page: 2, Id: 2, Text: 40
Type: INSERTED, Page: 2, Id: 3, Text: 85
Type: INSERTED, Page: 2, Id: 4, Text:  Deliveries arrive between 06:00 and 08:00; a delivery that misses the window is made by 12:00 the same day.
Type: DELETED, Page: 2, Id: 5, Text: 30
Type: INSERTED, Page: 2, Id: 6, Text: 45
[TRUNCATED]
```
[Download full output](https://docs.groupdocs.com/comparison/python-net/_output_files/developer-guide/comparing-documents/get-list-of-changes/get_list_of_changes_stream/get-list-of-changes-stream.txt)
{{< /tab >}}
{{< /tabs >}}

Use case: integrate diff extraction into services that operate on file streams.
