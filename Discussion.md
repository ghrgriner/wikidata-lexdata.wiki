[under construction]

* In this repository we have provided counts of translations from source languages to specific target languages.

* We also have reported counts on the language of glosses. While these may not be translations, it still may be useful interlingual information for the user. For some languages, the gloss in a second language (usually English) is often present, even when the other properties we use to count translations are absent.

* 'Synonym' is a common property on senses. It is currently the [fifth most common property](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Ideas_of_queries/list_of_sense_properties). However, finding translations from the synonyms of a sense in addition to from the sense itself does not appreciably increase the number of translations found.

* Considering translations as paths using the 'translation' property from the target language to the source language does not appreciably increase the number of translations found. This is not unexpected, since there are constraint warnings generated when a translation is only in one direction.

* Despite large increases in the amount of data in Wikidata, the number of translations in Wikidata is low. Using the more restrictive criteria from the main analysis found only six source language by target language pairs with translation counts over 10,000. (TBD: compare to Wiktionary.) The number of pairs with translation counts over this threshold was only expanded by also couting sense glosses as translations which gives 21 pairs with counts over 10,000.

* There are at least a small number of language pairs with more interlingual data in Wikidata than in Wiktionary. For example, when considering gloss senses with more than 10,000 translations on Wikidata, we found more translations on Wikidata for Bokmål, Nynorsk, Egyptian, Sumerian, Akkadian and Northern Sami. However, there are far more languages (69 others) with more than 10,000 translations to English on English Wiktionary and less than 10,000 translations on Wikidata. We have not compared counts for languages with less than 10,000 translations on both platforms.

* Comments on setting up Apache Jena as our local RDF store are [in our repository discussing DBnary](https://github.com/ghrgriner/dbnary-utils/wiki/Setting-up-own-SPARQL-endpoint).