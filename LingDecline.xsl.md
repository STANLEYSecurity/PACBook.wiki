Selects the required declension of head nouns in an XML document.

## Parameters

None.

## Input

An XML document.

## Output

An XML document, identical to the input except that head nouns are declined for syntactic case and definiteness. 

## Description

This stylesheet selects the correct declension of a noun based on the syntactic case and definiteness specified by the nearest ancestor element.

This is useful for transclusion. When specifying a term for transclusion, in a language in which head nouns and their dependent adjectives can take different forms for case and  or definiteness, you should specify all the different forms of the word together and specify (among any other linguistic information) the case and / or definiteness of each term.

When marking up the text into which the term will be transcluded, you should use the `ling:case` and `ling:infl` attributes to specify the required case and / or definiteness of the transcluded term.

If the transcluded term does not have any dependent words in the completed document, you need only specify the case and / or definiteness on the transcluded term itself.

If the transcluded term does have preceding or following dependent words, e.g. articles or adjectives, you must wrap the transcluded term and its dependent phrase in a suitable spanning element, e.g. `<phrase>` in DocBook, `<ph>` in DITA or `<span>` in HTML. You should then mark up the case and / or definiteness on the spanning element.

The namespace URI for the linguistic attributes is `http://stanleysecurity.github.io/PACBook/ns/linguistics`.

The `ling:case` attribute may have any string value, as long as it matches a value used to mark case in the PACBook syntactic dictionary for the current language. In the PACBook syntactic dictionaries, the values used are `nom` for nominative, `acc` for accusative, `gen` for genitive and `dat` for dative. The `gen` case is used to mark the possessive in English. If the stylesheet cannot determine the required case for a transcluded term, it assumes the nominative form is required.

The `ling:infl` attribute may have any string value, as long as it matches a value used to mark definiteness in the PACBook syntactic dictionary for the current language. In the PACBook syntactic dictionaries, the values used in German are `strong`, `weak` and `mixed`; the values used in Dutch, Swedish and Norwegian  are `ind` for indefinite, `def` for definite. If the stylesheet cannot determine the required definiteness for a transcluded term, it assumes the indefinite form is required.
