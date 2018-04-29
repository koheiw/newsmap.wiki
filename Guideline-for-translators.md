Users of this package helped me to translate the English master into [other languages](https://github.com/koheiw/newsmap/tree/master/dict). I appreciate their contribution, because seed dictionaries are the essence of this package, and dictionaries in multiple languages allow other users to perform multi-lingual analysis of texts.

However, we are still missing many important languages like French, Chinese, Arabic... So, I want you to translate the English master into your language. Usually it takes only 3-4 hours to translation the master into another language. Once your translation is accepted, I will add your name to the dictionary header and list of contributors in the package's descriptions file (I am also planing publish this package on CRAN in the future).

Before starting your translation, please express your intension in the ["Add more seed dictionaries"](https://github.com/koheiw/newsmap/issues/6) page so that we will not duplicate the effort.

## How to translating seed dictionary

The principle is translating city and country names in the English master *without adding or removing anything* to make sure that all the language versions are equivalent.

### Finding spelling in your language

There are cities or countries in the English master that you have never hear of, but you can still find how to spell them in a general dictionary of on [Wikipedia](https://en.wikipedia.org/wiki/Main_Page) in your language. On Wikipedia, the easiest way to find the spelling in your language is finding pages for countries in English and switch to your language using the "Languages" menu on the side bar.

### Name variants
If a countries are called by different names like "Ivory Coast" and "Côte d'Ivoire", you should include all of them as far as they are commonly used. The same apply to spieling variants.

### Missing place names

Cities in the English master are restricted to official or de facto capitals or largest cities to keep the list in manageable size. If you think there are missing cities, please [open a separate issue](https://github.com/koheiw/newsmap/issues) so that we can discuss and update all the language versions in coordinated manner.

### Ambiguous place names

If there are inherently ambiguous place names (e.g. different places have the same name) in your language, you should either exclude all of them or include only the most frequent one. For example, there is a city called London in Ontario, Canada, but we do not include this because "London" usually refers to the capital of the United Kingdom.

### Wildcard patterns

In the master dictionary, wildcard "*" is used at the end of keywords because English proper nouns or adjectives have only a few inflected forms, but other languages have more complex grammes. In that case, "\*" (multiple characters) or "?" (single character) can be used in any positions. However, please be careful not to make the stems too short, because short wildcard patterns tend to produce many false positive matches. In other words, stems of wildcard patterns can be shorter only if they do not match unrelated words.

If you want to test your wildcard pattens, you can run a short R code using [**quanteda**](https://github.com/quanteda/quanteda):
```r
require(quanteda)
toks <- tokens("I like Austria and Australia")
tokens_select(toks, "Austra*") # matches "Australia"
tokens_select(toks, "Austr*") # matches "Austria" and "Australia"
```
### File format

The seed dictionaries are all in **quanteda**'s dictionary format, which is basically a YAML format. They should have hierarchical structure (region > sub-region > country), and countries are sorted by country code in alphabetical order within sub-regions. Keywords for a country should be in the same order as the English master (country, country demonym, city, city demonym). Words should be separated by a comma followed by a whitespace; quotation is not necessary; *file encoding must be UTF-8*.

If you want to check the file format is correct, you can load and print it using **quanteda**:
```r
require(quanteda)
dictionary(file = "your-dictionary.yml")
```

