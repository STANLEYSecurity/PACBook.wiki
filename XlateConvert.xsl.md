# XlateConvert.xsl

## Parameters

**Language** (string) — ISO language code

Translates a document into the specified language.

## Prerequisites

To use this stylesheet, you must mark up the source document with (i) a translations section, showing the location of the .xliff files which contain the translations of the document, and (ii) xlf:id attributes which uniquely identify each translation string.

## Description

The stylesheet reconstructs the structure of the source file. For each translatable string, it looks for the .xliff file that corresponds to the specified language. If the .xliff file is found, it searches for the translated string and includes it in the output document. If the .xliff file or the translated string are not found, or if the translatable string is marked with the its:translate="no" attribute, the source string is copied to the output document.