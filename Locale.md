### Number type Locale
#### Question:
> In CLDR, I found some locale with digits such as en-150, es-418. and it looks like it covers a wider area. Such as 001 stands for World. and 150 stands for Europe. I want to know the reason why CLDR maintains those locales. and iLib also has those directories because it based on the CLDR. https://en.wikipedia.org/wiki/UN_M.49

#### Answer: 
> Those are greater regions wich iLib doesn't support yet. For some applications, they may want to be non-specific as to the region and use a setting for all of Europe. Also, the numbered region can be used as the parent of more specific areas. For example, France inherits from Europe, which inherits from World, which inherits from the root. (For the most part world=root though.) The reason you see those things in iLib is that the conversion tools are not excluding them like they should. Mostly they should be ignored/removed 

### Confusion Locale  no-NO, nb-NO and nn-NO
#### Question:
> In iLib test case, Norwegian Local is mixed up with nb-NO, nn-NO for Norwegian Locale. I want to clarify those locales.

> Unittest with nb-NO in iLib : address, collation, datefmt, datefmtrange, name, and number.  
> Unittest with no-NO in iLib : collation, datefmt

#### Answer: 
> nb (Norwegian Bokmal) and nn  (Norwegian Nynorsk) are the actual [ISO Language Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) we should be using. Now the two flavours of Norwegian are close enough together that