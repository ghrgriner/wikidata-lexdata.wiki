The analysis file used was the `latest-lexemes.ttl.bz2` Wikidata dump file available at https://dumps.wikimedia.org/wikidatawiki/entities/. The file was retrieved 21 September 2026.

We selected the fifty languages most frequently used on senses. We used each language as the source language and target language for translations so that we evaluated translation counts for 50*49 = 2450 source to target language combinations.

Note that below we use the term _translation_ to refer to target senses that meet one of several properties include the 'translation' (P????) property. We use the term _'translation' property_ when only the latter is meant.

### Main analysis

We considered a translation to be any sense in the target language meeting any one of the following five criteria.

* the source sense and the target sense share an:
  * 'item for this sense' (P????)
  * 'demonym' (P????)
  * 'predicate for' (P????)
* there is a directed path of length 1 from the source sense to the target sense using the 'translation' property (P????)
* there is a directed path of length 1 or 2 from the source sense to the target sense using the 'translation' property

For each property, we count the number of source language senses that have at least one matching sense in the target language. We also count the number of source language senses where any property was met.

### Sensitivity analysis: count matches using reverse translation path

As a sensitivity analysis we also considered as translations:
* target senses where there is a directed path of length 1 from the target sense to the source sense using the 'translation' property (P????)

We counted senses where the previous bullet is met (target to source path) and the corresponding bullet (source to target path) was not met. Note that neither of these sensitivity counts is reported in the 'any property matches' counts.

### Sensitivity analysis: count matches from synonyms of source sense

As a second sensitivity analysis, we considered a source sense as having a translation if the target language match could be found either from the source sense (as in the main analysis) or on a synonym of the source sense. That is, we extended the paths from the main analysis to allow a path of length 0 or 1 using the 'synonym' property (P????). 

### Sensitivity analysis: count sense glosses as translations

As a third sensitivity analysis, we extended the main analysis by also considering a translation to be present when the source sense that had a gloss in the target language. To determine this we extracted the language tags from the multilingual text label (`rdfs:label`) for the sense. The matching tag for each target language was identified using the 'IETF language tag' property (P????) on the language item.

### Results presentation

Results are presented as heat maps. In each heat map, counts over 10,000 are truncated at 10,000 for presentation. For counts where truncation occurs, untruncated counts are presented in a table rounded to the nearest thousand.