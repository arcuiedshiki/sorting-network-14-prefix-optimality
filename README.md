# Fixed-prefix optimality for 14-input sorting networks

For each of 335 specified four-layer prefixes, the minimum size of a 14-input sorting network extending that prefix is 51 comparators. The proofs allow arbitrary suffix depth, and a verified 51-comparator construction witnesses each bound. The global size-50 question ranges over all possible prefixes.

The result covers 872 of the 1,246 verified constructions in the bundled corpus. The reductions use extreme-value paths, zero-slack binary merge trees, and explicit state-set equivalences under wire permutations and bit complementation.

## Reproduce the proof

[Download the complete reproducibility package](https://github.com/arcuiedshiki/sorting-network-14-prefix-optimality/raw/dc4c0f103122abd49eee1406492880bf8e983763/prefix-optimality-335.zip). Extract the ZIP into a new directory. The reference replay uses Python 3.13 and GCC. From the extracted directory, run

```sh
python -m pip install -r requirements.txt
python -B reproduce_all.py
```

The replay checks 13 DRAT certificates, 22 residual instances, explicit state-set transfers, and positive controls over all 16,384 binary inputs. The archive also includes the proof notes, source code, corpus, and SHA-256 manifest.

Archive SHA-256

```text
385455e6e2f7743a70cdb3ff29248b600e3e36489de1935b6e4f06fbf5dbf826
```

## Where to start inside the archive

- `PROOF.md` gives the Green-prefix proof.
- `p156-research/PROOF.md` and `p156-research/P153-PROOF.md` give the p156 and p153 reductions.
- `iteration-audit/PROOF.md` records the iterated reductions for p106 and p162.
- `prefix-scan.json` and `remaining-classes.json` give the four-layer prefix inventory and unresolved completion classes.

This AI-assisted research package uses the [MIT license](LICENSE). Bundled third-party materials retain their own notices.
