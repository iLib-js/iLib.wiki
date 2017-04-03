iLib support character normalization.
But there was a bug about Hangul normalization and it was not found until UCD 9.0.is used for normalization unit test case. That bug was fixed to pass normalization unit test using UCD 9.0 and this article is about it.

# Conjoining JamoBehavior
The Unicode Standard contains both a large set of precomposed modern Hangul syllables and a set of conjoining Hangul jamo and precomposed Hangul syllables are able to be decomposed to a set of conjoining Hangul jamo.

In Unicode standard chapter 3, there is Definition #131.
* LVT_Syllable: A character with Hangul_Syllable_Typeproperty value LVT_Syllable.
Abbreviated as LVT.
    * An LVT_Syllable has a canonical decomposition to a sequence of the form <LV, T>

For example, Hangul Syllable '각' has a canonical decomposition to a Hangul Jamo sequence of the form <가, ᆨ>.
Likewise, Hangul Syllable '가' has a canonical decomposition to a Hangul Jamo sequence of the form <ᄀ,ᅡ>.

Here is Definition #130.
* LV_Syllable: A character with Hangul_Syllable_Type property value LV_Syllable.
Abbreviated as LV.
    * An LV_Syllable has a canonical decomposition to a sequence of the form <L, V>.




For more information, see Unicode Standard section 12 of chapter 3.