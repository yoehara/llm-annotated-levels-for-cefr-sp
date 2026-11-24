# LLM-assigned CEFR levels for CEFR-SP sentences (GPT-OSS-120B and Qwen3-235B-A22B)

This repository provides CEFR levels (A1–C2) that two large language models assigned to English sentences in [CEFR-SP](https://github.com/yukiar/CEFR-SP), a corpus of sentences annotated with CEFR levels by English-education professionals.

It contains **only sentence IDs and LLM labels**. The sentences and the human labels of CEFR-SP are not included; obtain them from the official CEFR-SP repository and join them by ID as described below.

**If you use this data in a paper, please cite the EDM 2026 paper listed under [Citation](#citation).** A BibTeX entry is provided there.

## File format

All data is in one file, `cefr_sp_llm_labels.tsv`. Each row gives the levels that the two models assigned to one sentence.

### Overview

| Item | Value |
|---|---|
| Format | Tab-separated values (TSV): fields are separated by a single tab character (U+0009) |
| Character encoding | UTF-8 without a byte order mark (the file contains only ASCII characters) |
| Line endings | LF (`\n`) as stored in this repository. The last line also ends with LF |
| Header | The first line holds the column names |
| Data rows | 10,004 (10,005 lines including the header), one row per sentence |
| Columns | 3 in every row |
| Quoting | None. No field contains a tab, a quotation mark, or leading or trailing spaces |
| Missing values | None. Every row has a level from both models |
| Other lines | None. There are no comment lines and no blank lines |
| File size | 250,258 bytes (with LF line endings) |
| SHA-256 | `be985cc0cebdbffd57d1ebdfe5e20e187c59899b6bb3343c6ae010dd22dba112` (with LF line endings) |

Git on Windows may convert the line endings to CRLF at checkout, depending on its settings. The file size and the SHA-256 value then differ from the ones above, but the content is the same.

### Columns

| No. | Name | Type | Content |
|---|---|---|---|
| 1 | `id` | string | Sentence ID, unique within the file. See "Sentence IDs" below |
| 2 | `gpt_oss_120b` | string | CEFR level assigned by GPT-OSS-120B. One of `A1`, `A2`, `B1`, `B2`, `C1`, `C2` |
| 3 | `qwen3_235b_a22b` | string | CEFR level assigned by Qwen3-235B-A22B. One of `A1`, `A2`, `B1`, `B2`, `C1`, `C2` |

The first four lines of the file (the columns are separated by tabs):

```
id	gpt_oss_120b	qwen3_235b_a22b
SCoRE_dev_0	A1	A1
SCoRE_dev_1	A1	A1
SCoRE_dev_2	A1	A1
```

### Sentence IDs

An ID has the form `<source>_<split>_<n>`.

| Part | Values | Meaning |
|---|---|---|
| `<source>` | `SCoRE`, `Wiki-Auto` | The part of CEFR-SP that the sentence belongs to |
| `<split>` | `dev`, `test`, `train` | The split of CEFR-SP that the sentence belongs to |
| `<n>` | `0`, `1`, `2`, … | Line number of the sentence in the corresponding CEFR-SP file, counted from 0 and written without leading zeros |

Every ID matches the regular expression `^(SCoRE|Wiki-Auto)_(dev|test|train)_(0|[1-9][0-9]*)$`. The three parts are joined by underscores and none of them contains an underscore, so splitting an ID at `_` always gives exactly the three parts.

### Levels

The levels are the six CEFR levels, from the lowest to the highest: `A1`, `A2`, `B1`, `B2`, `C1`, `C2`. Each cell holds exactly one level, written in upper case. There are no intermediate values such as `A2+` or `B1/B2`.

CEFR-SP writes the same levels as the numbers 1 to 6.

| This file | `A1` | `A2` | `B1` | `B2` | `C1` | `C2` |
|---|---|---|---|---|---|---|
| CEFR-SP | 1 | 2 | 3 | 4 | 5 | 6 |

Number of sentences per assigned level:

| Model (column) | A1 | A2 | B1 | B2 | C1 | C2 |
|---|---|---|---|---|---|---|
| GPT-OSS-120B (`gpt_oss_120b`) | 500 | 3,345 | 2,899 | 3,230 | 29 | 1 |
| Qwen3-235B-A22B (`qwen3_235b_a22b`) | 635 | 1,626 | 4,014 | 3,293 | 436 | 0 |

Qwen3-235B-A22B did not assign `C2` to any sentence, so `C2` does not occur in the third column.

### Order and number of rows

Rows are grouped by the ID prefix `<source>_<split>` in the order shown below. Within a group, rows are in ascending order of `<n>`, which runs from 0 without gaps.

| Order | ID prefix | Rows | Range of `<n>` | Corresponding CEFR-SP file |
|---|---|---|---|---|
| 1 | `SCoRE_dev` | 665 | 0–664 | `CEFR-SP/SCoRE/CEFR-SP_SCoRE_dev.txt` |
| 2 | `SCoRE_test` | 698 | 0–697 | `CEFR-SP/SCoRE/CEFR-SP_SCoRE_test.txt` |
| 3 | `SCoRE_train` | 1,188 | 0–1187 | `CEFR-SP/SCoRE/CEFR-SP_SCoRE_train.txt` |
| 4 | `Wiki-Auto_dev` | 701 | 0–700 | `CEFR-SP/Wiki-Auto/CEFR-SP_Wikiauto_dev.txt` |
| 5 | `Wiki-Auto_test` | 762 | 0–761 | `CEFR-SP/Wiki-Auto/CEFR-SP_Wikiauto_test.txt` |
| 6 | `Wiki-Auto_train` | 5,990 | 0–5989 | `CEFR-SP/Wiki-Auto/CEFR-SP_Wikiauto_train.txt` |
| | Total | 10,004 | | |

By source, there are 2,551 SCoRE sentences and 7,453 Wiki-Auto sentences. By split, there are 1,366 dev, 1,460 test, and 7,178 train sentences. These are all the sentences in the SCoRE and Wiki-Auto parts of CEFR-SP. The Newsela-Auto part of CEFR-SP is not covered.

### Reading the file

```python
import pandas as pd

labels = pd.read_csv("cefr_sp_llm_labels.tsv", sep="\t")
print(labels.shape)  # (10004, 3)
```

## How to join with CEFR-SP

Each line of a CEFR-SP file holds a sentence, the level given by annotator A, and the level given by annotator B, separated by tabs. The ID `<source>_<split>_<n>` points to line `<n>`, counted from 0, of the CEFR-SP file listed for its prefix in the table above. For example, `SCoRE_dev_0` is the first line of `CEFR-SP_SCoRE_dev.txt`.

The correspondence was checked against the CEFR-SP repository as of 24 November 2026: all 10,004 IDs matched a line.

The following code joins the labels with the sentences and the human labels. Run it in the top directory of a copy of the CEFR-SP repository, with `cefr_sp_llm_labels.tsv` placed in the same directory.

```python
import csv

LEVELS = {"1": "A1", "2": "A2", "3": "B1", "4": "B2", "5": "C1", "6": "C2"}
FILES = {
    "SCoRE_dev": "CEFR-SP/SCoRE/CEFR-SP_SCoRE_dev.txt",
    "SCoRE_test": "CEFR-SP/SCoRE/CEFR-SP_SCoRE_test.txt",
    "SCoRE_train": "CEFR-SP/SCoRE/CEFR-SP_SCoRE_train.txt",
    "Wiki-Auto_dev": "CEFR-SP/Wiki-Auto/CEFR-SP_Wikiauto_dev.txt",
    "Wiki-Auto_test": "CEFR-SP/Wiki-Auto/CEFR-SP_Wikiauto_test.txt",
    "Wiki-Auto_train": "CEFR-SP/Wiki-Auto/CEFR-SP_Wikiauto_train.txt",
}

sentences = {}
for prefix, path in FILES.items():
    with open(path, encoding="utf-8") as f:
        lines = [line.rstrip("\n") for line in f if line.strip()]
    for n, line in enumerate(lines):
        text, a, b = line.split("\t")
        sentences[f"{prefix}_{n}"] = (text, LEVELS[a.strip()], LEVELS[b.strip()])

rows = []
with open("cefr_sp_llm_labels.tsv", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f, delimiter="\t"):
        text, human_a, human_b = sentences[row["id"]]
        rows.append((row["id"], text, human_a, human_b, row["gpt_oss_120b"], row["qwen3_235b_a22b"]))
```

To check that the join is correct: the share of sentences whose LLM label equals the label of CEFR-SP's annotator A should be 48.5% for GPT-OSS-120B and 51.5% for Qwen3-235B-A22B.

## How the labels were produced

Each model was asked to assign one CEFR level to each sentence (LLM-as-a-Judge). The labels were collected for the EDM 2026 paper listed under [Citation](#citation); see the paper for the setup.

The labels are model outputs. They have not been checked or corrected by humans.

## License

The labels in this repository are released under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). See `LICENSE`.

CEFR-SP itself is not part of this repository. When you obtain and use it, follow its own licenses: CC BY-SA 3.0 for the Wiki-Auto part and CC BY-NC-SA 4.0 for the SCoRE part.

## Citation

If you use this data in a paper, please cite the following paper, which was published in the proceedings of EDM 2026 (Poster/Demo Track).

> Yo Ehara. Predicting Disagreement with Human Raters in LLM-as-a-Judge Difficulty Assessment without Using Generation-Time Probability Signals. In *Proceedings of the 19th International Conference on Educational Data Mining (EDM 2026)*, pp. 748–753, 2026. https://doi.org/10.5281/zenodo.21039851

BibTeX:

```bibtex
@inproceedings{ehara2026predicting,
  author    = {Ehara, Yo},
  title     = {Predicting Disagreement with Human Raters in {LLM-as-a-Judge} Difficulty Assessment without Using Generation-Time Probability Signals},
  booktitle = {Proceedings of the 19th International Conference on Educational Data Mining},
  editor    = {Botelho, Anthony and Rodrigo, Maria Mercedes T. and Singla, Adish and Ogata, Hiroaki and So, Hyojeong and Cho, Young Hoan},
  pages     = {748--753},
  address   = {Seoul, Republic of Korea},
  month     = jun,
  year      = {2026},
  publisher = {International Educational Data Mining Society},
  doi       = {10.5281/zenodo.21039851},
  url       = {https://doi.org/10.5281/zenodo.21039851}
}
```

Please also cite CEFR-SP:

> Yuki Arase, Satoru Uchida, and Tomoyuki Kajiwara. CEFR-Based Sentence Difficulty Annotation and Assessment. In *Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing (EMNLP 2022)*, 2022.

## Author

Yo Ehara

---

## 日本語の概要

英語の文の難度データセット CEFR-SP のうち、自由に配布されている10,004文(SCoRE 2,551文、Wiki-Auto 7,453文)について、2つの大規模言語モデル(GPT-OSS-120B、Qwen3-235B-A22B)が付けたCEFRレベル(A1〜C2)をまとめたものです。収録しているのは文のIDとLLMのラベルだけで、元の文と人の評価者のラベルは含みません。

ファイルはタブ区切りのテキスト(UTF-8、1行目が見出し、データは10,004行)で、列は `id`、`gpt_oss_120b`、`qwen3_235b_a22b` の3つです。IDは「出どころ_分割_行番号(0始まり)」の形で、公式のCEFR-SPのファイルの行に対応します。ラベルはモデルの出力であり、人による確認は受けていません。ライセンスはCC BY-SA 4.0です。

このデータを論文で使う場合は、上の Citation にあるEDM 2026の論文を引用してください。BibTeXもそこにあります。
