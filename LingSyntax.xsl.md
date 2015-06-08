Uses a syntactic dictionary to inflect dependent words, e.g. determiners, adjectives, and relative pronouns, in an XML document.

## Parameters

`[Verbose][Dictionary]`

* **Verbose** (boolean) — Whether full error messages should be displayed.
* **Dictionary** (URI) — the location of the syntactic dictionary. Default `'data/DataSyntax.xml'`.

## Input

An XML document.

## Output

An XML document, identical to the input except that dependent words are inflected by phonological environment, case, gender and number.

## Description

The stylesheet recurses through the document and copies each element. If any element has the attribute `ling:class='dep'`, the stylesheet changes the text nodes in this element to match the linguistic environment.

This is useful for transclusion. If you transclude a term at the start of a sentence, you may want to set its case to sentence case. If you transclude a term into a title, you may want to set its case to title case.

This stylesheet is only relevant to languages which use orthographic case. At the moment, only languages using the Latin alphabet are supported.

The namespace URI for the linguistic attributes is `http://stanleysecurity.github.io/PACBook/ns/linguistics`.

The `ling:orth` attribute may have any of the following values:

* upper
* lower
* sentence
* title

### Upper

Changes the case of text nodes to upper case. This is applied to text in the current element and all descendent elements, unless any descendent elements have a different `ling:orth` attribute.

### Lower

Changes the case of text nodes to lower case. This is applied to text in the current element and all descendent elements, unless any descendent elements have a different `ling:orth` attribute.

### Sentence

Finds the first text node child of the current element and changes the first character of the word to upper case. The rest of the text nodes in this element and all descendent elements are left unchanged, unless any descendent elements have a different `ling:orth` attribute.

### Title

Splits the text into words (at spaces). If a word is _not_ listed in the `ShortWords` parameter, changes the first character of the word to upper case. This is applied to text nodes in the current element and all descendent elements, unless any descendent elements have a different `ling:orth` attribute.

Title case only supports English. For other languages, use sentence case. The default value of the `ShortWords` parameter is hard coded into the stylesheet.