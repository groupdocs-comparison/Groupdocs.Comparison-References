---
title: StyleSettings class
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The style settings used to define style rules for changes."
type: docs
url: /python-net/groupdocs.comparison.options/stylesettings/
is_root: false
weight: 280
---


## StyleSettings class

The style settings used to define style rules for changes.

Used in [`CompareOptions`](/comparison/python-net/groupdocs.comparison.options/compareoptions/) class.

The StyleSettings type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/comparison/python-net/groupdocs.comparison.options/stylesettings/__init__/) | Initializes a new instance of the [`StyleSettings`](/comparison/python-net/groupdocs.comparison.options/stylesettings/) class. |

### Properties
| Property | Description |
| :- | :- |
| [boarder_color](/comparison/python-net/groupdocs.comparison.options/stylesettings/boarder_color/) | The boarder color; if not set, the FontColor color is used. |
| [end_string_separator](/comparison/python-net/groupdocs.comparison.options/stylesettings/end_string_separator/) | The end separator string. |
| [font_color](/comparison/python-net/groupdocs.comparison.options/stylesettings/font_color/) | The font color. |
| [highlight_color](/comparison/python-net/groupdocs.comparison.options/stylesettings/highlight_color/) | The highlight color. |
| [is_bold](/comparison/python-net/groupdocs.comparison.options/stylesettings/is_bold/) | The flag indicating whether the style is bold. |
| [is_italic](/comparison/python-net/groupdocs.comparison.options/stylesettings/is_italic/) | The value indicating whether the style is italic. |
| [is_strikethrough](/comparison/python-net/groupdocs.comparison.options/stylesettings/is_strikethrough/) | The value indicating whether strike through is applied. |
| [is_underline](/comparison/python-net/groupdocs.comparison.options/stylesettings/is_underline/) | The value indicating whether the style is underlined. |
| [original_size](/comparison/python-net/groupdocs.comparison.options/stylesettings/original_size/) | The original sizes of comparing documents. |
| [shape_color](/comparison/python-net/groupdocs.comparison.options/stylesettings/shape_color/) | The shape color. |
| [start_string_separator](/comparison/python-net/groupdocs.comparison.options/stylesettings/start_string_separator/) | The begin separator string. |
| [words_separators](/comparison/python-net/groupdocs.comparison.options/stylesettings/words_separators/) | The words separator characters. |

### Example

```python
from groupdocs.comparison.options import StyleSettings, CompareOptions
from groupdocs.comparison import Color

options = CompareOptions()
options.inserted_item_style = StyleSettings()
options.inserted_item_style.font_color = Color.from_name("yellow")
```

### Guides
Task guides that use `StyleSettings`:

* [Compare Multiple Documents](/comparison/python-net/guides/compare-multiple-documents/)

### See Also
* module [`groupdocs.comparison.options`](/comparison/python-net/groupdocs.comparison.options/)
