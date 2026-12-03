# nlp-wikipedia-film-corpus-project
Lab project for the Neural Language Processing course at ENSAI, done with Marta Mandato. Python notebook that goes from data collection to clustering of documents.

## Pipeline
1. **Data gathering**: Wikipedia API queries to list the pages of a category
   (for example "1980 films"), retrieve the plain text and the page categories, and
   save the corpus as JSON. Film genres are extracted by proxy from the category names.
2. **Descriptive analysis**: document length, number of categories and genres, part-of-speech
   counts, average sentence length and vocabulary richness (type-token ratio) with spaCy.
3. **Named entity recognition**: entity extraction with spaCy, most frequent entities and
   co-occurrence of entities of different types.
4. **Document representations**: semantic embeddings with Sentence-BERT, and a
   Jaccard distance between documents based on shared named entities.
5. **Clustering**: spectral clustering on both representations, t-SNE visualisation, and
   evaluation against the genre labels with ARI and NMI.

## Requirements
Python with `requests`, `spacy` (model `en_core_web_md`), `sentence-transformers`,
`scikit-learn`, `pandas`, `numpy`, `seaborn`, `matplotlib` and `tqdm`.

## Data
The corpus is collected directly from the Wikipedia API by the notebook. The experiments
use a small sample (10 pages), so the results are illustrative.

## Notes
This is a learning project. I wrote the code with AI and teaching material support and then studied each part to understand it.
