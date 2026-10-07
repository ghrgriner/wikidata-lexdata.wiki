[under construction]

The purpose of this repository is to provide updated translation counts in Wikidata stratified by both source language and target language. Note that here by 'translation' we refer to not just the 'translation' property ([P5972](https://www.wikidata.org/wiki/Property:P5972)) but other properties indicating senses that have the same or similar meeting, such as 'item for this sense' ([P5137](https://www.wikidata.org/wiki/Property:P5137)), 'predicate for' ([P9970](https://www.wikidata.org/wiki/Property:P9970)), and 'demonym of' ([P6271](https://www.wikidata.org/wiki/Property:P6271)).

Some of the above counts and others have been previously published by Nielsen [1] when lexical data on Wikidata was in its nascency. Since then, [Wikidata has grown extensively](https://www.wikidata.org/w/index.php?title=User:ASarabadani_(WMF)/Growth_of_databases_of_Wikidata&oldid=2442907526). Statistics on lexical data in Wikidata are regularly updated [on its website](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Statistics) and are available on-demand via the [Ordia](https://ordia.toolforge.org/) tool [2]. While counts are available [stratified by source language](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Statistics/sense_relation_counts) on the Wikidata website, counts stratified also by target language are not available. We [recently compared](https://github.com/ghrgriner/dbnary-utils/wiki/DBnary-(Wiktionary)-vs-Wikidata-Counts) published counts of lexemes and senses in Wikidata and Wiktionary (as processed in the DBnary dataset [3-4]) and found that for most languages, the counts in Wikidata were only a small fraction of those in Wiktionary. However, Wikidata did have more senses than Wiktionary for Norwegian, Danish, and Portuguese among the languages we compared.

For these reasons, we set out to provide updated translation counts stratified by target language in Wikidata (TBD: and compare to Wiktionary / DBnary?). Because we anticipated that we would not be able to calculate the desired counts for all desired language combinations through the [Wikidata Query Service](query.wikidata.org), we decided to perform the analysis by downloading the lexicographical data and uploading the data to our own database. We present the results in this repository.

[TBD: in the above, should probably make clear or reword that 'translation counts' refers not just to 'translation' property, but also 'item for this sense', 'demonym', etc. TBD: link to Wikidata user instructions that note that 'translation' is only to be used when the others aren't applicable.]

### References

[1] Nielsen, FÅ. [Lexemes in Wikidata: 2020 status](https://aclanthology.org/2020.ldl-1.12/). _Proceedings of the 7th Workshop on Linked Data in Linguistics (LDL-2020)_, 82-86.

[2] Nielsen, FÅ. [Ordia: a web application for Wikidata lexemes](https://link.springer.com/chapter/10.1007/978-3-030-32327-1_28). _The Semantic Web: ESWC 2019 Satellite Events_, 141-146.

[3] Sérasset G (2015), “DBnary: Wiktionary as a Lemon-Based Multilingual Lexical Resource in RDF”. _Semantic Web - Interoperability, Usability, Applicability_, 6(4):355-361. https://doi.org/10.3233/SW-140147

[4] DBnary (2026). DBnary - Wiktionary as Linguistic Linked Open Data. https://kaiko.getalp.org/about-dbnary/. Retrieved September 14, 2026.