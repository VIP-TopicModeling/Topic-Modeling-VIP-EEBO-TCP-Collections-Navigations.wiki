- [TEXT CREATION PARTNERSHIP - Production Files](https://textcreationpartnership.org/about-the-tcp/historical-documentation/tcp-production-files/)

The full text transcription dataset provided by EEBO-TCP are structured in XML/SGML, as specified in <https://textcreationpartnership.org/docs/dox/instruct3.html>. While the full documents contain rich metadata that could be useful for faithful reproduction of the original documents, for our topic modelling purposes we preprocess them to a plain text representation.

Currently, the dataset of interest are original files provided in <https://github.com/Text-Creation-Partnership/EEBO-TCP-Collections-Navigations> (our forked repository contains the same data), and we only work on XML files in `Navigations_headed_xml/` because they seem identical to the SGML counterparts in `Navigations_SGML/`.

At the beginning of our project we had preprocessing scripts which operated only on [A0-A5](https://github.com/VIP-TopicModeling/Topic-Modeling-VIP-EEBO-TCP-Collections-Navigations/tree/master/Navigations_headed_xml/A0-A5) which are in [Parsed_texts](https://github.com/VIP-TopicModeling/Topic-Modeling-VIP-EEBO-TCP-Collections-Navigations/tree/master/Navigations_headed_xml/Parsed_texts), where only `*_parsed_text.txt` files are suitable for topic modelling.

However, to preprocess the entire collection using a slightly better algorithm execute the following:
```sh
OUTPUT_DIR="out/PreprocessedTexts"
METADATA_OUTPUT_DIR="out/PreprocessedMeta"
python -m preprocess decode_xml_texts -i Navigations_headed_xml/A0-A5/ -o "${OUTPUT_DIR}" --metadata_output_dir "${METADATA_OUTPUT_DIR}"
python -m preprocess decode_xml_texts -i Navigations_headed_xml/A6-9/ -o "${OUTPUT_DIR}" --metadata_output_dir "${METADATA_OUTPUT_DIR}"
python -m preprocess decode_xml_texts -i Navigations_headed_xml/B/ -o "${OUTPUT_DIR}" --metadata_output_dir "${METADATA_OUTPUT_DIR}"
```
and make sure to read the texts from `OUTPUT_DIR`.

As of April 8th 2025, the texts are preprocessed using the `Spring2025` algorithm (`--method Spring2025` or default; use `--method Fall2024` if you want the old algorithm), which removes metadata tags according to [Keying/Coding Specifications](https://textcreationpartnership.org/docs/dox/instruct3.html).
It however does not separate headings, body, contents, lists, tables etc. and flattens the tree undiscriminately.
In the future one could generate texts with appropriate formatting for each type to improve the (machine-)legibility of the text and preserve more structure in the text.
