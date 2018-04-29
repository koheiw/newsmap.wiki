Users of the the package helped me to translate them into the English master into [other languages](https://github.com/koheiw/newsmap/tree/master/dict), but we are missing many important ones like French, Chinese, Arabic... So, I welcome your contribution to translate the master into your language. If you are interested in continuing, please post your comment in the ["Add more seed dictionaries"](https://github.com/koheiw/newsmap/issues/6) page so that we will not duplicate the effort.

## How to translating seed dictionary

The principle is translating city and country names in the English master without adding or removing anything to make sure that all the language versions are comparable. 

### Missing place names

Cities in the English master are restricted to official or de facto capitals or largest cities to keep the list in manageable size. If you think there are missing cities, please [open a separate issue](https://github.com/koheiw/newsmap/issues) so that we can discuss and update all the languages in coordinated manner.

### Ambiguous place names

However, if there is any inherently ambiguous place names (e.g. different places have the same name) in your language, you should either remove them all or include only the most frequent one. For example, there is a city called London in Ontario, Canada, but we do not include this because "London" usually refers to the capital of the United Kingdom.

### Wildcard patterns

In the master dictionary, wildcard "*" is used at the end of keywords because English proper nouns or adjectives have only a few inflected forms, but other languages have more complex grammes. In that case, "\*" (multiple characters) or "?" (single character) can be used in any positions. However, please be careful not to make the stems too short, because short wildcard patterns tend to produce many false positive matches. In other words, stems of wildcard patterns can be shorter only if they do not match unrelated words.

If you want to test your wildcard pattens, you can run a short R code using [**quanteda**](https://github.com/quanteda/quanteda):
```r
require(quanteda)
toks <- tokens("Austria Australia")
tokens_select(toks, "Austra*") # maches "Australia"
tokens_select(toks, "Austr*") # maches "Austria" and "Australia"
```

 

