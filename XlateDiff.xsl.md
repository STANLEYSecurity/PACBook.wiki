Checks an XML document against an existing translation in the specified language and generates a new `.xliff` file containing the strings which are new or changed.

## Parameters

* **Language** (string) — ISO language code, or:
* **Xliff** (URI) — The URI of the `.xliff` file you want to compare

## Prerequisites

To use this stylesheet, you must mark up the source document with:

1. The `xlf:id` attributes which uniquely identify each translation string.
2. Optionally, translation metadata, showing the location of the `.xliff` files which contain the translations of the document — this is only required if you are not specifying the `Xliff` parameter explicitly.

## Description

The stylesheet examines the source file for translatable elements. (A translatable element is one which has an `xlf:id` attribute and does not have the `its:translate="no"` attribute.)

For each translatable element, the stylesheet looks for the specified `.xliff` file, or if not specified, the `.xliff` file that corresponds to the specified output language, according to the translation metadata.

If the `.xliff` file is found, the stylesheet searches for the translation unit with the same `xlf:id`, and compares its source with the translatable element in the source document.

If the corresponding translation unit does not exist in the `.xliff` file, a new translation unit is written to the output document which contains this translatable element as its source.

If the corresponding translation unit exists in the `.xliff` file, but its source is different from the translatable element in the source document, a translation unit is written to the output document which contains this translatable element as its source and the target text from the original `.xliff` file as its target.

If the corresponding translation unit exists in the `.xliff` file, and its source is the same as the translatable element in the source document, there is no output.

If the `.xliff` file is not found, there is no output.