# ROSTER

**R**ank within entity, **O**ffset out, **S**election omitted, **T**wo sides,
**E**ntity-level, **R**efusal allowed.

ROSTER is a decision procedure for phage-host range prediction. It is not an
architecture: the six choices it names are taken before any model is fitted, and
each one changes what the endpoint measures.

## What the method does

**Input.** Two sets of protein sequences: a set of bacterial strains and a set of
phages. Each strain carries a capsular type.

**Output.** For a queried entity (a strain asking which phages infect it, or a
phage asking which strains it infects), a ranking over its candidate set, plus a
group-level confidence that says whether the entity should be answered at all.

The unit of judgment is the entity, not the pair. Scores are compared inside an
entity's candidate set, so an entity's overall offset cannot be scored; a change
confined to that offset is invisible to the endpoint whatever its size. The
representation carries information about both sides, because a one-sided input
makes every candidate of an entity identical and the statistic exactly one half.
A label-free confidence layer decides which entities to answer.

## Status

This repository currently holds the license and this description only.

The test-version implementation of the main method, the minimal configuration,
and two or three small examples are added within three days of acceptance. The
examples are sized to be run end to end on a laptop CPU.

## What will and will not be released

| Released | Not released |
| --- | --- |
| Test-version code of the main method, able to load weights and score a given input | Training scripts and weights |
| The minimal configuration needed to run the example | Code and configuration of the compared methods |
| Two or three small example inputs and their expected outputs | Ablation code, evaluation scripts, statistical analysis, plotting and table code |
| This description | Full data, fold assignments, masks, per-unit predictions |

The reason for the boundary is stated plainly: a repository that can recompute
every number in the paper is a repository that can pre-empt the paper.

## Data

Both cohorts are public and are used as distributed. The splits are those
released with GenoPHI, and the interaction matrix is the one released with
PhageHostLearn (Zenodo record 11061100). Capsular types come from a public
sequence-based typing scheme. No new sequence was generated.

## Citation

```bibtex
@article{roster2026,
  title   = {Entity-Level Boundary Characterization for Phage-Host Range
             Prediction: Evaluation Protocol, Feature Parsimony, and
             Selective Abstention},
  author  = {Liu, Bingrui and Shi, Wen and Xi, Jianing},
  journal = {IEEE/ACM Transactions on Computational Biology and Bioinformatics},
  year    = {2026},
  note    = {Manuscript submitted}
}
```

The entry is updated with volume, pages and DOI upon publication.

## License

Code is released under the MIT License; see `LICENSE`. The documentation in this
repository is released under CC BY 4.0.

## Contact

Correspondence: Jianing Xi.
