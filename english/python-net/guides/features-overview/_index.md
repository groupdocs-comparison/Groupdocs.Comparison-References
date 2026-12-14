---
title: Features Overview
linkTitle: "Features overview"
second_title: GroupDocs.Comparison for Python via .NET API References
description: "The main capabilities of GroupDocs.Comparison for Python via .NET — change detection, accept/reject, document information extraction, summary reports, and multi-document comparison."
type: docs
url: /python-net/guides/features-overview/
is_root: false
weight: 40
---


GroupDocs.Comparison for Python via .NET is a feature-rich document comparison library. The sections below summarize what the API can do; each one links to the developer-guide topic that covers it in depth.

## File comparison

[GroupDocs.Comparison](https://products.groupdocs.com/comparison/python-net) identifies differences between two or more files at paragraph, word, and character levels. It detects content changes — additions, deletions, modifications — and style and formatting changes such as bold, italic, underline, strikethrough, and font changes.

See: [Compare documents](/comparison/python-net/guides/compare-documents/).

## Multi-document comparison

Compare a source document against multiple targets in a single operation. The merged result aggregates changes from every target, which is useful for collating proposal revisions or multiple reviewer iterations.

See: [Compare multiple documents](/comparison/python-net/guides/compare-multiple-documents/).

## Accept or reject changes

Every detected difference can be accepted or rejected programmatically. The accepted-only result can be saved to a new document, enabling reviewer-style workflows.

See: [Accept or reject detected changes](/comparison/python-net/guides/accept-or-reject-detected-changes/).

## Customize the comparison process

Tune how the comparison runs:

- Sensitivity (per-line, per-word, per-character) — see [Adjusting comparison sensitivity](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/adjusting-comparison-sensitivity/).
- Highlight colours and styles — see [Customize changes styles](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/customize-changes-styles/).
- Show or hide gap lines — see [Show gap lines](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/show-gap-lines/).
- Word track-changes handling — see [Word track changes](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/word-track-changes/).

## Document information extraction

Without performing a full comparison, query basic metadata: file type, size, and page count. Useful for routing decisions and previews.

See: [Get document information](/comparison/python-net/guides/getting-document-info/).

## Page previews

Generate per-page image previews of the source, target, or result document.

See: [Generate document pages preview](/comparison/python-net/guides/generate-document-pages-preview/).

## Folder comparison

Compare entire folders of documents in one pass.

See: [Compare folders](https://docs.groupdocs.com/comparison/python-net/developer-guide/compare-folders/).

## Summary reports

When comparison completes, you can save a summary page listing every detected change. Combine with [Get extended information on the summary page](https://docs.groupdocs.com/comparison/python-net/developer-guide/comparing-documents/get-extended-information-on-the-summary-page/) for richer reports.

## Load and save flexibility

- Load from local files or streams, including password-protected documents and custom fonts — see [Loading documents](https://docs.groupdocs.com/comparison/python-net/developer-guide/loading-documents/).
- Save results to file paths or streams; control output format, metadata, and password — see [Saving results](https://docs.groupdocs.com/comparison/python-net/developer-guide/saving-results/).
