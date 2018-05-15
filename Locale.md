### Number type Locale
#### Question:
> In CLDR, I found some locale with digits such as en-150, es-418. and it looks like it covers wider area. Such as 001 stands for World. and 150 stands for Europe. I want to know the reason why CLDR maintains those locale. and iLib also has those directory because it based on the cldr https://en.wikipedia.org/wiki/UN_M.49

#### Answer: 
> Those are greater regions wich iLib doesn't support yet. For some applications, they may want to be non-specific as to the region and use setting for all of Europe. Also, the numbered region can be used as the parent of more specific areas. For example France inherits from Europe, which inherits from World, which inherits from the root. (For the most part world=root thoug.) The reason you see those things in iLib is because the conversion tools are not excluding them like they should. Mostly they should be ignored/removed 