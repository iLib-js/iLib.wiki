iLib support character normalization.
But there was a bug about Hangul normalization and it was not found until UCD 9.0.is used for normalization unit test case. That bug was fixed to pass normalization unit test using UCD 9.0(refer [glyphString.js](https://github.com/iLib-js/iLib/pull/5/commits/dbf7fefaa20fd95774f07cc04aa21c8b942eefb5#diff-0492a848b42aff4c7126162dd133208b)) and this article is about it.

# Conjoining JamoBehavior
The Unicode Standard contains both a large set of precomposed modern Hangul syllables and a set of conjoining Hangul jamo and precomposed Hangul syllables are able to be decomposed to a set of conjoining Hangul jamo.

In Unicode standard _chapter 3_, there is _Definition #131_.
* `LVT_Syllable`: A character with `Hangul_Syllable_Type` property value `LVT_Syllable`.
Abbreviated as `LVT`.
    * An `LVT_Syllable` has a canonical decomposition to a sequence of the form <`LV`, `T`>

For example, `Hangul Syllable` '각' has a canonical decomposition to a `Hangul Jamo` sequence of the form <가, ᆨ>.

Likewise, `Hangul Syllable` '가' has a canonical decomposition to a `Hangul Jamo` sequence of the form <ᄀ,ᅡ>.

Here is _Definition #130_.
* `LV_Syllable`: A character with `Hangul_Syllable_Type` property value `LV_Syllable`.
Abbreviated as `LV`.
    * An `LV_Syllable` has a canonical decomposition to a sequence of the form <`L`, `V`>.

# Compose method of iLib
The way above is how to decompose Hangul and how to compose Hangul is the reverse order of decomposition. 
But iLib(has been fixed, https://github.com/enyojs/iLib/pull/85/files#diff-0492a848b42aff4c7126162dd133208b) tried to compose sequence of the form of <`LVT`, `T`>. 
It can't be `LVT_Syllable`, because `LVT_Syllable` consists of `LV` and `T`, not `LVT` and `T`. 
That's why unit test using UCD 9.0 is failed.
Here is failed test case.

    Failed test case for NFC : <ᄀ각ᆨ>    
    Expected: <ᄀ각ᆨ>    
    iLib tried to compose `LVT` and `T`, so actual result was <ᄀ갂>    


For more information, see Unicode Standard 9.0 _Section 12 of Chapter 3_.