# Translation counts

## Main analysis

The heat map below presents the number of senses with at least one translation to each target language. The post-processed query output used to create the heatmap is available at [output/count_tr_sense_top_langs_pp.tsv](https://github.com/ghrgriner/wikidata-lexdata/blob/main/output/count_tr_sense_top_langs_pp.tsv).

![Heat map of number of senses with at least one translation to target language. The vertical axis is the fifty languages with the most senses in Wikidata. Portuguese has the most senses and is the first row. The horizontal axis are the same fifty target languages. Most of the 'heat' (counts) is concentrated in the upper left corner of the figure and falls off after the first 20 languages. However, there are also languages in the first twenty that have little to no translations (Aragonese, Persian, Egyptian). The footnote indicates counts above 10,000 were truncated. The highest counts were between Bokmål and Nynorsk ~32-33k in each direction. The next highest truncated counts were between Italian and English in both directions (~12k).](https://github.com/ghrgriner/wikidata-lexdata/blob/main/output/tr_sense_heatmap.png)

### Truncated counts
The table below provides the untruncated values for the counts truncated in the above heatmap.

| Language | Target Language | Count (thousands) [a] |
| :----    | :-----          | -----------------------------: |
| Bokmål | Nynorsk | 33 |
| Nynorsk | Bokmål | 32 |
| English | Italian | 12 |
| Italian | English | 12 |
| English | French | 11 |
| Bokmål | English | 11 |

[a] N senses with >= 1 translation

## Sensitivity analysis: count matches using reverse translation path
TBD

## Sensitivity analysis: count matches from synonyms of source sense
TBD

## Sensitivity analysis: count sense glosses as translations
TBD

### Truncated counts
The table below provides the untruncated values for the counts truncated in the above heatmap.

| Language | Target Language | Count (thousands) [a] |
| :----    | :-----          | -----------------------------: |
| Bokmål | English | 50 |
| Bokmål | Nynorsk | 33 |
| Nynorsk | English | 33 |
| Aragonese | Spanish | 33 |
| Nynorsk | Bokmål | 32 |
| French | English | 30 |
| Egyptian | English | 18 |
| Sumerian | English | 17 |
| Akkadian | English | 16 |
| Danish | English | 15 |
| German | English | 15 |
| Japanese | English | 14 |
| English | Italian | 12 |
| Italian | English | 12 |
| Malayalam | English | 12 |
| Dagbanli | English | 11 |
| English | French | 11 |
| Persian | English | 11 |
| Northern Sami | Bokmål | 10 |
| Northern Sami | Nynorsk | 10 |
| Northern Sami | English | 10 |

[a] N senses with >= 1 translation

# Resource use

| Analysis | Run time | Memory use |
| :----    | :----    | :----      |
| Main analysis and sensitivity analysis using reverse translation path |       |       |
| Sensitivity analysis counting matches from synonyms of source sense   |       |       |
| Sensitivity analysis counting sense glosses as translations           |       |       |
