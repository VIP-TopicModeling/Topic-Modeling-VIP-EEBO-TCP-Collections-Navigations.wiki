# Word Count Vectors and TF-IDF
Generate word count vectors necessary for topic modelling from a corpus (e.g., texts under `Navigations_headed_xml/Parsed_texts/`).

```sh
python -m preprocess make_vectors -o out/vectors --vector_dim_limit 5000
```
Run `python -m preprocess make_vectors --help` to explore more options.