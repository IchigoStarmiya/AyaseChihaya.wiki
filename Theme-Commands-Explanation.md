# Theme Commands Explanation

I designed the theme commands with dynamic user input in mind. There is one small caveat with all the searching here and it's that all show names must be provided in Romaji and while short forms like `Kareshi Kanojo` will work, acronyms, abbreviated names and english names of shows like `KareKano` or `His and Her Circumstances` won't. However, you can mix and match capitalization all you want and everything should still work. Here's all the different ways you can use it:

## ;theme showName OR themeName OR showName + themeName

The simplest and likely most common use case is when you want to search a theme which you know the name of. You can plug in the show name only but the theme returned might be completely random. Putting in the show and theme name will yield the best results.

**Example:** `;theme ping pong tada hitori` OR `;theme tada hitori`.

## ;theme showName OR themeName OR showName + themeName OP1/ED3

This will return the first OP of the show you provide. Same rules as above apply. It will never return the 2nd OP of a show.

**Example:** `;theme shigatsu wa kimi op1` OR `;theme hikaru nara op1`

## ;theme showName OR themeName OR showName + themeName OP2v2/EDv3

This is a more granular version of search. If you want to specify the version of the theme you want, you can do that too. All other functionality is the same however you must be careful with getting the correct versions down.

## ;themes showName OR themeName OR showName + themeName

Returns top 10 results for your search query.

**Example:** `;themes nichijou` OR `;themes hikaru`