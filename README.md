# The Pea and the Cow

**One plant, one animal, and what a billion years did to their proteins.**

Four browser-based activities for undergraduate biochemistry. Every comparison uses the same two
organisms — garden pea (*Pisum sativum*) and cow (*Bos taurus*) — so the only variable between
chapters is the protein. Each chapter presents a numbered procedure beside the working view, and the
step number turns green as each step is completed. There is nothing to install and no account to
create.

**Run it:** https://neogio73.github.io/pea-and-cow/

| | Chapter | What students do |
|---|---|---|
| 1 | Counting the differences | Align eleven pea–cow pairs and watch identity fall from 98.1% to 22.0%, then shuffle the same sequences to establish the noise floor at ~23% |
| 2 | One globin, two kingdoms | Search the cow proteome with pea leghemoglobin, get nothing convincing, then superpose the structures and find the heme irons 2.2 Å apart |
| 3 | One cation, four products | Push curly arrows through the oxidosqualene cyclase cascade; four protons give four products, and two residue swaps move a plant enzyme to 99% lanosterol |
| 4 | Iron or magnesium | Search both proteomes for the tetrapyrrole pathway; read the E values before the protein names |

## How the numbers were produced

All sequences and structures are public. Pairwise identities use global alignment with BLOSUM62,
gap open −11, gap extend −1 (Biopython `PairwiseAligner`). Shuffled controls are twenty shuffles per
pair, same length and composition. Proteome searches use BLAST+ against UniProt reference proteomes
UP001058974 (pea, Zhongwan 6) and UP000009136 (cow, Hereford). Structural superpositions use
TM-align, with predicted models trimmed to pLDDT ≥ 70 before alignment.

Structures used: 1BIN (soybean leghemoglobin), 1A6M (sperm whale myoglobin), 1W6K (human lanosterol
synthase with lanosterol bound), and AlphaFold DB models where no experimental structure exists.
Where a structure stands in for an organism that has none, the page says so on screen.

## Data

- `data/pea_vs_cow_identity.csv` — identity, shuffled control and z-score for every pair, including
  the unrelated-pair controls
- `data/alignment_ladder.json` — the aligned sequences behind chapter 1
- `data/tetrapyrrole_enzyme_search.json` — chapter 4's proteome searches, with the best hit and its
  E value in each organism
- `figures/figure1-sequence-vs-structure.png` — sequence identity against structural similarity

## A caution worth repeating

Numbers drift. Every figure here comes from public databases that are revised continuously, and
reannotation occasionally moves a value further than the third significant figure. Searching UniProt
by protein name is not an identification: a search for "ferrochelatase" in *Arabidopsis* returns
sirohydrochlorin ferrochelatase, a different enzyme, which makes the cow appear to lack ferrochelatase
altogether. Chapter 4 teaches this deliberately.

## Licence

Code MIT (see `LICENSE`). Text, figures and data CC BY 4.0.

## Citation

A manuscript describing these activities is in preparation. Until it appears, please cite this
repository and its archived release.
