* https://www.w3.org/International/tutorials/bidi-xhtml/
* https://en.wikipedia.org/wiki/Bi-directional_text

'Bidirectional' or 'bidi', text typically refers to text written using a mixture of right-to-left and left-to-right scripts.
In Arabic and Hebrew text the contents flows predominantly from right to left, but embedded numbers or numbers or text in oter script (such as Latin script) still runs left right.

In order to offer bidi support, Unicode prescribes an alghorithm for how to conver the logical sequence of character into the correct visual presentation. For this purpose, the Unicode encoding standards divides all it's characters into one of four types: 'string', 'weak', 'neutral' and 'explicit formattingt'

strong characters:
strong characters are those with definite directionality. Examples of this type of character include most alphabetic characters, syllabic characters, Han ideographs, non-European or non-Arabic digits, and punctuation characters that are specific to only those scripts.

weak Characters
Weak characters are those with vague directionality. Example of this type of character include European digits (12334..) ,Eastern Arabic-Indic digits


TAB
LRM (200E): LEFT-TO-RIGHT MARK (commonly abbreciated LRM)
RLM (200F) : RIGHT-TOLEFT MARK (commonly abbreviated RLM) -> 061C arabic letter mark
LRE (202A) : LEFT-TO-RIGHT EMBEDDING
RLE (202B) : RIGHT-TO-LEFT EMBEDDING
PDF (202C) : POP DIRECTIONAL FORMATTING
LRO (202D) : LEFT-TO-RIGHT OVERRIDE


Terms: 
European digits : 1,2,3 과 같이 유럽과 아메리카에서 널리 쓰이는 numerals 를 유니코드에서는 혼돈을 피하기 위해 European digits라고 쓰임.
Arabic numeral :   numerals of Arabic + Indian numerals.
