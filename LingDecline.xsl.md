Selects the required declension of head nouns in an XML document.

## Parameters

None.

## Input

An XML document. You must mark up the source document with linguistic attributes identifying the head nouns in the document and describing the syntactic case and / or definiteness of the required declension.

## Output

An XML document, identical to the input except that head nouns are declined for syntactic case and / or definiteness. 

## Description

This stylesheet selects the correct declension of a noun based on the syntactic case and definiteness specified by the nearest ancestor element.

This is useful when you need to transclude a term into a sentence and want to select the correct form of the term, depending on the case and / or definiteness required in the target sentence.

When you define a noun for transclusion, you must include in the transcluded text all the possible forms of the head noun in the current language. Each form must be wrapped in a suitable spanning element, e.g. `<phrase>` in DocBook, `<ph>` in DITA or `<span>` in HTML. Each form should have the `ling:type` attribute set to `"head"` to indicate that it is a head noun, and should also have `ling:case` and `ling:infl` attributes to specify the case and / or definiteness of each form, depending on the language.

Then, at each location where the term is to be transcluded, you must wrap the transcluded term and any preceding or following dependent words, e.g. articles or adjectives, in another spanning element. This spanning element should be marked up with the case and / or definiteness you require for this instance of the term, depending on the current language.

The `ling:case` attribute may have any string value, as long as it matches a value used to mark case in the PACBook syntactic dictionary for the current language. In the PACBook syntactic dictionaries, the values used are `nom` for nominative, `acc` for accusative, `gen` for genitive and `dat` for dative. The `gen` case is used to mark the possessive in English. If the stylesheet cannot determine the required case for a transcluded term, it assumes the nominative form is required.

The `ling:infl` attribute may have any string value, as long as it matches a value used to mark definiteness in the PACBook syntactic dictionary for the current language. In the PACBook syntactic dictionaries, the values used in German are `strong`, `weak` and `mixed`; the values used in Dutch, Swedish and Norwegian  are `ind` for indefinite, `def` for definite. If the stylesheet cannot determine the required definiteness for a transcluded term, it assumes the indefinite form is required.

The namespace URI for the linguistic attributes is `http://stanleysecurity.github.io/PACBook/ns/linguistics`.
