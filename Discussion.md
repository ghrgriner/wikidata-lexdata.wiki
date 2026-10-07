[under construction]

* In this repository we have provided counts of translations from source languages to specific target languages.

* We also have reported counts on the language of glosses. While these may not be translations, it still may be useful interlingual information for the user. For some languages, the gloss in a second language (usually English) is often present, even when the other properties we use to count translations are absent.

* 'Synonym' is a common property on senses. It is currently the [fifth most common property](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Ideas_of_queries/list_of_sense_properties). However, finding translations from the synonyms of a sense in addition to from the sense itself does not appreciably increase the number of translations found.

* Considering translations as paths using the 'translation' property from the target language to the source language does not appreciably increase the number of translations found. This is not unexpected, since there are constraint warnings generated when a translation is only in one direction.

* Despite large increases in the amount of data in Wikidata, the number of translations in Wikidata is low. Using the more restrictive criteria from the main analysis found only six source language by target language pairs with translation counts over 10,000. (TBD: compare to Wiktionary.) The number of pairs with translation counts over this threshold was only expanded by also couting sense glosses as translations which gives 21 pairs with counts over 10,000.

* We cast a broad net when counting translations. In our main analysis, in addition to the 'translation' property we considered the 'item for this sense', 'predicate for', and 'demonym of' properties. We observe that the Wikidata documentation does not officially consider all of these as replacements for the 'translation' property. On the [Wikidata lexicographical data 'Best practices' page](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Best_practices), the current instructions in the 'Translation' section include the following with no mention of 'demonym of' or 'predicate for': 
  * "It is generally good practice to avoid adding [translation (P5972)](https://www.wikidata.org/wiki/Property:P5972) statements between every pair of possible translations."
    * "If there is a path of [translation (P5972)](https://www.wikidata.org/wiki/Property:P5972) statements between two senses, that is enough to establish a link between them."
    * "If every such word is connected to the same item via [item for this sense (P5137)](https://www.wikidata.org/wiki/Property:P5137) statements, these connections are also enough to establish links between them."

* We have not considered various qualifiers of the properties we used or other properties of the senses linked that might influence whether the translation defined by the link is qualified. For example, the German sense 'Berlinerin' (female resident of Berlin) has the property 'semantic gender' with value 'female'. The English sense 'Berliner' has no such property, as it refers to both male and female residents. Nevertheless, 'Berlinerin' (German) is counted as a translation of 'Berliner' (English) and vice-versa.

* There are at least a small number of language pairs with more interlingual data in Wikidata than in Wiktionary. For example, when considering gloss senses with more than 10,000 translations on Wikidata, we found more translations on Wikidata for Bokmål, Nynorsk, Egyptian, Sumerian, Akkadian and Northern Sami. However, there are far more languages (69 others) with more than 10,000 translations to English on English Wiktionary and less than 10,000 translations on Wikidata. We have not compared counts for languages with less than 10,000 translations on both platforms, nor have we compared translation counts for Wiktionaries other than the English Wiktionary (TBD?).

* Comments on setting up Apache Jena as our local RDF store are [in our repository discussing DBnary](https://github.com/ghrgriner/dbnary-utils/wiki/Setting-up-own-SPARQL-endpoint).