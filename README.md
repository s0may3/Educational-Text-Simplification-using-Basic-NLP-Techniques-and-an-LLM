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

1. **Sentence Structure Simplification**: two dependency-based splitting rules: coordinated full
   clauses (`conj` + `cc`) and non-restrictive relative clauses (`, which` / `, who`, via `relcl`),
   where the relative pronoun is replaced by the antecedent noun phrase. A split is accepted only
   when both resulting sentences are grammatically complete (own subject + finite verb).
2. **Lexical Simplification**: content words with a Zipf frequency below 4.0 (`wordfreq`) are
   replaced by a more frequent synonym from the first WordNet sense. A whitelist of 87 NLP terms,
   a light-verb blocklist and a hyphenated-term check restrict the replacements, and the synonym
   is re-inflected to the original word form with `lemminflect`.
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
| Rule-Based-Only | 40.56 | 13.49 | 24.27 |
| Hybrid | 49.15 | 10.63 | 17.36 |

- Without any LLM, the Rule-Based Engine reaches about **18%** of the FRE improvement
  obtained by LLM-Only: (40.56 − 38.54) / (49.98 − 38.54) ≈ 0.18. The rules are deliberately
  conservative: 4 sentence splits and 4 word replacements across the ten documents, all
  grammatically correct.
- Hybrid stays close to LLM-Only on average (higher in 6 of 10 documents) but does not
  outperform it on the mean.
- A small peer evaluation (6 responses, 3 documents, LLM-Only outputs) found that respondents
  preferred the simplified texts, with a mean clarity score of 3.5 / 5.

![Three-way comparison](EducationalTextSimplifier-v7/report/three_way_comparison_chart.png)

## Known limitations

- The readability formulas only measure surface features. An earlier, less restrictive version
  of the rules scored higher (FRE 45.91) but produced incomplete sentence fragments and changed
  some technical terms (e.g. `skip-gram` → `skip-g`); the final version removes these errors at
  the cost of lower coverage.
- Module 2 uses the first WordNet sense without word-sense disambiguation, and the whitelist only
  protects the terms listed in it.
- LLM outputs are not deterministic; repeated runs give different document-level scores. Five
  documents are not changed by the rules, so their LLM-Only vs. Hybrid differences come from
  this variability alone.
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
    EducationalTextSimplifier_final.ipynb  # the full final pipeline and evaluation
    EducationalTextSimplifier (12).ipynb   # previous version (before the rule-based fixes)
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
