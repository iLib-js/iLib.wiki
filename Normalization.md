iLib support character normalization.
But there is a bug about Hangul normalization, but it is not detected before using test case of UCD 9.0.
iLib was fixed to pass normalization test using UCD 9.0. This article is about it.

# Conjoining JamoBehavior
In Unicode standard chapter 3, there is Definition #131.
* LVT_Syllable: A character with Hangul_Syllable_Typeproperty value LVT_Syllable. Abbreviated as LVT.
    * An LVT_Syllablehas a canonical decomposition to a sequence of the form <LV, T>
This 