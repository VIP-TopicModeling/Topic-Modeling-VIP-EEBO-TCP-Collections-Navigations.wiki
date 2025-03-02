# Word Count Vectors and TF-IDF
Generate word count vectors necessary for topic modelling from a corpus (e.g., texts under `Navigations_headed_xml/Parsed_texts/`).

```sh
python -m preprocess make_vectors -o out/vectors --vector_dim_limit 5000
```
Run `python -m preprocess make_vectors --help` to explore more options.

This will produce the following files in `out/vectors`:
Document-Word matrices where each row contains a vector for a document where the columns are unique words.
- `count_vectors.csv`: Number of word occurrences in each document
- `tfidf.csv`: TF-IDF
- `tfidf_reweighted_count_vectors.csv`: These are count vectors that have been reweighted to follow the TF-IDF distribution.