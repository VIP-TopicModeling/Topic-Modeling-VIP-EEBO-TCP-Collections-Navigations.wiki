# Word Count Vectors and TF-IDF
Generate word count vectors necessary for topic modelling from a corpus (e.g., texts under `Navigations_headed_xml/Parsed_texts/`).

```sh
PARSED_TEXTS_DIR="out/PreprocessedTexts"
python -m preprocess make_vectors -o out/vectors -i "${PARSED_TEXTS_DIR}" --vector_dim_limit 100000 --filter txt
```

`PARSED_TEXTS_DIR` should be output directory of decoded XMLs from dataset preparation step ([01 ‐ Dataset](https://github.com/VIP-TopicModeling/Topic-Modeling-VIP-EEBO-TCP-Collections-Navigations/wiki/01-%E2%80%90-Dataset)).
If you don't specify it using the `-i` option it will use [Parsed_texts/](https://github.com/VIP-TopicModeling/Topic-Modeling-VIP-EEBO-TCP-Collections-Navigations/tree/master/Navigations_headed_xml/Parsed_texts).
You can also specify `--filter parsed_text` to only use files ending with "parsed_text.txt", which is useful if you are using the old dataset preprocessing pipeline, but otherwise omit it.

Run `python -m preprocess make_vectors --help` to explore more options.

This will produce the following files in `out/vectors`:
Document-Word matrices where each row contains a vector for a document where the columns are unique words.
- `count_vectors.csv`: Number of word occurrences in each document
- `tfidf.csv`: TF-IDF
- `tfidf_reweighted_count_vectors.csv`: These are count vectors that have been reweighted to follow the TF-IDF distribution.