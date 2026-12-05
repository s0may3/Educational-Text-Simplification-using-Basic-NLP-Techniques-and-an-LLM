# Educational Text Simplification using Basic NLP Techniques and an LLM

A course project (NLP, University of Genoa) that simplifies short academic paragraphs for students.
The goal is to make a **real, measurable part of the simplification happen in my own code**,
and to use a Large Language Model (Gemini) only afterward to refine fluency.

The pipeline is evaluated by comparing three configurations on ten paragraphs from
*Speech and Language Processing* (Jurafsky & Martin, 3rd ed. draft):

| Configuration | What happens |
| --- | --- |
| **LLM-Only** | The original text goes straight to Gemini (baseline). |
| **Rule-Based-Only** | My Rule-Based Pre-Simplification Engine, no LLM. |
| **Hybrid** | Rule-Based Engine first, then Gemini refines the result. |

## Pipeline

```
Original text
  → NLP analysis (spaCy, textstat)
  → Rule-Based Pre-Simplification (Modules 1 + 2)
  → Re-analysis of the rule-based text
  → Automatic prompt generation
  → LLM refinement (Gemini 2.5 Flash)
  → Evaluation
```

**NLP analysis**: tokenization, sentence segmentation, word/sentence counts, average sentence
length, Flesch Reading Ease (FRE), Flesch–Kincaid Grade Level (FKGL), lexical diversity,
stop-word ratio, and detection of potentially complex sentences (longer than the document's
average sentence length).

**Rule-Based Pre-Simplification Engine**

1. **Sentence Structure Simplification**: two dependency-based splitting rules (coordinate
   clauses via `conj` + `cc`, and relative clauses via `relcl`, with the antecedent noun phrase
   rebuilt as the new subject).
2. **Lexical Simplification**: content words with a Zipf frequency below 4.0 (`wordfreq`) are
   replaced by a more frequent synonym from the first WordNet sense. A whitelist of 65 NLP terms
   and a light-verb blocklist restrict the replacements.
3. **Automatic Glossary Generation**: spaCy `PhraseMatcher` finds which terms from a manually
   curated NLP glossary occur in the text and returns their definitions. It does not change the text.

**Prompt generation**: the prompt includes the readability scores, the average sentence length,
the detected complex sentences, the target audience (first-year university students) and the
text to refine.

An exploratory TF-IDF keyword extraction (scikit-learn) and a `pcomp` dependency analysis were
also tested during development but are not part of the final pipeline.

## Results

Mean values over the ten documents:

| Condition | Flesch Reading Ease ↑ | Flesch–Kincaid Grade ↓ | Avg. sentence length ↓ |
| --- | --- | --- | --- |
| Original | 38.54 | 14.28 | 26.43 |
| LLM-Only | 49.98 | 10.28 | 15.94 |
| Rule-Based-Only | 45.91 | 11.44 | 18.93 |
| Hybrid | 49.09 | 10.54 | 16.97 |

- Without any LLM, the Rule-Based Engine reaches about **64%** of the FRE improvement
  obtained by LLM-Only: (45.91 − 38.54) / (49.98 − 38.54) ≈ 0.64.
- Hybrid stays close to LLM-Only on average but does not outperform it.
- A small peer evaluation (6 responses, 3 documents, LLM-Only outputs) found that respondents
  preferred the simplified texts, with a mean clarity score of 3.5 / 5.

![Three-way comparison](EducationalTextSimplifier-v7/report/three_way_comparison_chart.png)

## Known limitations

- The readability formulas only measure surface features. Part of the Rule-Based gain comes
  from splits that produced incomplete sentence fragments (e.g. in T01, T06, T07, T08, T10).
- Module 2 changed some technical terms: `skip-gram` → `skip-g` (the whitelist is checked token
  by token), `generative` → `productive`, `discrete` → `distinct`. Some of these errors remain in
  the Hybrid output. Replacements are inserted in base form, so inflection can be lost.
- LLM outputs are not deterministic; repeated runs give different document-level scores.
- Ten paragraphs from a single textbook and a single LLM: results should not be generalized.

The full discussion is in the [project report](overleaf_nlp_report_final.pdf).

## Repository structure

```
overleaf_nlp_report_final.pdf          # final project report
requirements.txt
EducationalTextSimplifier-v7/
  data/
    dataset.csv                        # 10 paragraphs: id, chapter, topic, source, original_text
  notebooks/
    EducationalTextSimplifier (12).ipynb   # the full final pipeline and evaluation
    EducationalTextSimplifier_beforemeet.ipynb  # earlier LLM-Only version
  output/                              # outputs of the early LLM-Only runs (original, prompt, simplified, metrics.json)
  output_llm_only/                     # final LLM-Only results (one JSON per document, also used as a cache)
  output_hybrid/                       # final Hybrid results, incl. the rule-based text and all metrics
  output_final/                        # per-document summary: original, rule-based, hybrid, glossary, metrics
  report/
    three_way_comparison_chart.png     # chart produced by the notebook
```

## How to run

1. Install the dependencies (Python 3.10+):

   ```bash
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```

   The notebook downloads the NLTK `wordnet` and `omw-1.4` data on first run.

2. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/) and put it in a
   `.env` file inside the `EducationalTextSimplifier-v7/` folder (never commit this file):

   ```
   GOOGLE_API_KEY=your_key_here
   ```

3. Start Jupyter from the `EducationalTextSimplifier-v7/notebooks/` folder (paths such as `../data/dataset.csv` and
   `../.env` are relative to it) and run the cells in order.

Gemini results are cached in `EducationalTextSimplifier-v7/output_llm_only/` and `EducationalTextSimplifier-v7/output_hybrid/`. Delete a document's JSON
file to request it again. The free tier is rate-limited, so the notebook waits 15 seconds
between calls and retries up to five times on 429/503 errors.

## References

- D. Jurafsky and J. H. Martin, *Speech and Language Processing*, 3rd ed. draft, 2026. https://web.stanford.edu/~jurafsky/slp3/
- R. Flesch, "A new readability yardstick," *Journal of Applied Psychology*, 32(3), 1948.
- J. P. Kincaid et al., *Derivation of New Readability Formulas for Navy Enlisted Personnel*, 1975.
- P. M. McCarthy and S. Jarvis, "MTLD, vocd-D, and HD-D," *Behavior Research Methods*, 42(2), 2010.
- [textstat](https://pypi.org/project/textstat/), [spaCy](https://spacy.io/), [NLTK WordNet](https://www.nltk.org/), [wordfreq](https://pypi.org/project/wordfreq/)

## Author

Somayyeh Eslami, University of Genoa
