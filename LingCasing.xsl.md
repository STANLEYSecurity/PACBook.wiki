Sets the orthographic case of specified text in an XML document.

## Parameters

None.

## Input

An XML document.

## Output

An XML document, identical to the input except that marked text is set to the required case. 

## Description

The stylesheet Recurses through the document and copies each element. If any element has the `ling:case` attribute, the stylesheet changes the case of the text nodes in this element and all descendent elements. 

The `ling:case` attribute can have any of the following values:

* upper
* lower
* sentence
* title

### Upper

Changes the case of text nodes to upper case. This is applied to text in the current element and all descendent elements, unless any descendent elements have a different `ling:case` attribute.

### Lower

Changes the case of text nodes to lower case. This is applied to text in the current element and all descendent elements, unless any descendent elements have a different `ling:case` attribute.

### Sentence

Finds the first text node child of the current element and changes the first character of the word to upper case. The rest of the text nodes in this element and all descendent elements are left unchanged, unless any descendent elements have a different `ling:case` attribute.

### Title

Splits the text into words (at spaces). If a word is _not_ in the $ShortWords list, changes the first character of the word to upper case. This is applied to text nodes in the current element and all descendent elements, unless any descendent elements have a different `ling:case` attribute.