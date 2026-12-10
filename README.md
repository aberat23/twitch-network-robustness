# Structural Analysis and Robustness of Twitch Social Networks

**Eötvös Loránd University (ELTE) | MSc Data Science | Network Science | Fall 2026**  
**Authors:** Abdullah Berat Göktaş, Krász Márton  
**Research question:** *How do degree heterogeneity, community organization and the targeting rule shape the structural vulnerability of English- and German-language Twitch friendship networks?*

## Overview

A reproducible graph-analysis project exploring how hubs, communities and node-removal strategies affect connectivity in real-world social networks.

**Technologies:** Python, NetworkX, NumPy, pandas, matplotlib, Jupyter Notebook.

[Project report (PDF)](report/Twitch_Network_Science_Report.pdf) · [Full report (Markdown)](report/Twitch_Network_Science_Report.md) · [Demo notebook](notebooks/Twitch_Project_Demo.ipynb) · [Reproduction guide](RUN_STEPS.md)

## Project Presentation

Presented and defended on 10 December 2026 at Eötvös Loránd University (ELTE).

- [View Presentation (PDF)](presentation/Twitch_Network_Science_Presentation.pdf)
- [Download PowerPoint](presentation/Twitch_Network_Science_Presentation.pptx)


## Project at a glance

The project uses the **Twitch Social Networks / MUSAE** archive from Stanford SNAP (May 2018 snapshot) to investigate two real undirected, unweighted mutual-friendship networks: **ENGB** (7,126 users, 35,324 edges) and **DE** (9,498 users, 153,138 edges). The other four language networks are described as context only. Node IDs are archive-local integers (`new_id`) and must not be confused with the separate `id` field.

The analysis covers five areas:

- **A — Construction:** archive inspection, node/edge semantics, duplicate checks, no self-loops, optional user attributes, representative community-colored ego views.
- **B — Structure:** degree distribution and mean, density, clustering, assortativity, centrality, sampled shortest-path length and a diameter **lower bound**, connected components, Louvain communities and modularity.
- **C — Theory:** three independent matched-**N/M** ER `G(n,m)` and matched-approximate-average-degree BA simulations for *each* empirical graph, with degree-preserving rewiring as a supplementary null model.
- **D — Focused phenomenon:** exact LCC curves under random, static-degree, **adaptive-degree**, approximate-betweenness, and inter-community-degree removal. Robustness is expressed as the integrated LCC curve (AUC). An edge-thinning sensitivity test checks the consequence of matching mean degrees.
- **E — Reflection:** static-data assumptions, no observed temporal link formation, missing edges, uncertainty, sampling issues, connection-density confounding, simulation-versus-real-service failure.

## Key findings

- Targeted removal fragments both networks faster than random removal at matched removal fractions.
- Adaptive degree removal has the lowest AUC among the five tested strategies for both graphs.
- The German graph retains more connectivity in the original comparison, but its mean degree is substantially higher.
- Neither ER nor BA reproduces the observed mean local clustering of the real networks.

### Reported results (recompute to verify)

| Statistic | ENGB | DE |
|---|---:|---:|
| Nodes | 7,126 | 9,498 |
| Edges | 35,324 | 153,138 |
| Mean degree | 9.914 | 32.246 |
| Mean local clustering | 0.131 | 0.201 |
| Assortativity | -0.122 | -0.115 |
| Louvain modularity | 0.451 | 0.295 |
| LCC after static top-degree 20% removal, / original N | 0.429 | 0.671 |
| AUC: random removal (24 replicates) | 0.441 | 0.479 |
| AUC: static degree attack | 0.162 | 0.290 |
| AUC: adaptive degree attack | 0.132 | 0.229 |

**Do not infer causality from cross-language comparisons:** DE is much denser. A transparent random edge-thinning sensitivity experiment changes the comparison and starts DE with about 90% of users in its LCC. Null rewiring preserves degree but changes clustering and connectedness. Neither represents real Twitch behavior.

## Visual results

![Robustness under five node-removal strategies](figures/figure_2_robustness_strategies.png)

*Largest connected component relative to the original network size. Higher AUC indicates greater retention of connectivity under the specified removal strategy.*

![Empirical degree distributions](figures/figure_1_degree_distributions.png)

*Degree distributions and CCDFs show strong heterogeneity; they do not establish a power law.*

![ER and BA model comparison](figures/figure_4_model_comparisons.png)

## Dataset and how to obtain it

Original dataset: https://snap.stanford.edu/data/twitch-social-networks.html  
Download `twitch.zip` from this page and place the unmodified file in `data/twitch.zip`. Consult the original attribution and data-use conditions before redistributing the archive. Files inside the archive are accessed without extraction.

- User records: `twitch/<LANG>/musae_<LANG>_target.csv` (`new_id`, `days`, `views`, `mature`, `partner`, etc.)
- Edge list: `twitch/<LANG>/musae_<LANG>_edges.csv` (`from`, `to`)
- Additional feature JSON files are not required for the present research question.
- The French user table contains **two duplicate `new_id` rows** (detected during the descriptive check), handled with `drop_duplicates`. ENGB and DE had no repeated user IDs. Other duplicate/self-loop validations are recorded in `data_quality.csv`.

No user names, profiles or account-level IDs are published in the results folder; only aggregate findings and anonymous node topology are used.

## Reproduce the project

Requires Python 3.10+.

```bash
python -m pip install -r requirements.txt
# Run the independent stages in RUN_STEPS.md (recommended).
# Optional single-command orchestrator on machines with sufficient resources:
python src/run_project.py --zip data/twitch.zip --output .
python src/run_sensitivity.py --zip data/twitch.zip --output . --reps 8
python -m unittest discover -s tests -v
```

The independent commands in [RUN_STEPS.md](RUN_STEPS.md) are the **verified reproduction path**. The `run_project.py` convenience orchestrator combines them but may exceed memory or uninterrupted compute budgets in restricted environments. Default seeds are fixed (42 plus transparent offsets); the results directory records the experimental parameters. A notebook with explanatory live code and compact demonstrations is in `notebooks/Twitch_Project_Demo.ipynb`.

If computational resources are limited, run the scripts with `--trials 8 --model-reps 1 --null-reps 1` first; reported results use **24 random attack replicates, 3 ER and BA instances per language, 3 degree-preserving surrogates, and 8 thinning replicates**. `nx.betweenness_centrality` uses 96 source nodes and is *approximate*, whereas each LCC curve for a specified order is computed exactly by reverse-addition union-find.

## Structure

```
README.md
RUN_STEPS.md
AI_DISCLOSURE.md
requirements.txt
data/README.md                  # dataset download instructions
src/analyze_twitch.py          # reusable NetworkX methods
src/run_core.py                # structural analysis in isolated process
src/run_attacks.py             # targeted and random failure curves
src/run_models.py              # ER and BA reference ensembles
src/run_null.py                # degree-preserving rewired surrogate ensembles
src/run_sensitivity.py         # DE edge-thinning sensitivity test
src/run_project.py             # optional convenience workflow driver
src/aggregate.py               # results merge and visualizations
tests/test_robustness.py        # unit tests for exact LCC curves and adaptive deletion
notebooks/Twitch_Project_Demo.ipynb
results/*.csv, results/manifest.json
figures/*.png
report/Twitch_Network_Science_Report.md
report/Twitch_Network_Science_Report.pdf
report/Twitch_Network_Science_Report.html
report/report.css
```

## Scientific notes / limitations

1. All language-specific friendship graphs are **static, undirected, unweighted snapshots**. An absent edge does not prove two accounts do not interact elsewhere. A node removed from a graph is a *thought experiment*, not an actual suspended account or a service outage.
2. Betweenness uses source sampling (`k=96`), so its ranking is approximate and sensitive to the seed/sample size. For very large graphs exact path lengths are expensive; average shortest path is estimated using 64 uniformly sampled sources (all reachable targets), and the largest observed sampled eccentricity is a **lower bound** on graph diameter, **not an exact diameter**.
3. The ER baseline fixes N and edge count exactly. BA generates each new node with an integer `m`, so it is only approximately degree matched. The BA networks are generated cross-sectionally and do **not** prove preferential attachment occurred on Twitch.
4. Real-network clustering is calculated exactly. To keep ensembles feasible, model and degree-preserving-null **mean local clustering is estimated from 30,000 uniformly sampled node-wedges**, and reported as approximate.
5. Adaptive degree recomputes current degree after every deletion; the other targeted strategies use **initial** rankings. Louvain communities are algorithmic estimates without external labels.
6. Rewiring preserves the node-by-node degree sequence but may disconnect the graph; it is used as an explanatory comparison, not a claim about what would happen if Twitch connections were randomized.
7. The simulated density matching by random edge deletion is a deliberately aggressive perturbation; it creates isolated nodes and cannot isolate a unique causal influence of density.

## Academic context and contributors

- **Institution:** Eötvös Loránd University (ELTE), Faculty of Informatics
- **Programme:** MSc Data Science
- **Course:** Network Science, Fall 2026
- **Authors:** Abdullah Berat Göktaş and Krász Márton
- **Presentation and oral examination:** 10 December 2026
- **Academic outcome:** Abdullah Berat Göktaş completed the course with grade 5/5 (Excellent).
- **Original team repository:** [NetworkScience_Project1126](https://github.com/MxrziKay/NetworkScience_Project1126)

This repository is a portfolio fork of the original collaborative project.

## References

- Benedek Rozemberczki, Carl Allen and Rik Sarkar (2019), *Multi-scale Attributed Node Embedding*, arXiv:1909.13021. Attribution supplied by the Twitch archive.
- Stanford Network Analysis Project (SNAP), *Twitch Social Networks*: https://snap.stanford.edu/data/twitch-social-networks.html.
- Albert-László Barabási, *Network Science*, textbook sections on ER, BA, degree correlations and robustness (course readings).
- Network Science Project Work, 2026 Fall, supplied instructor handout.

## AI-use disclosure

See [AI_DISCLOSURE.md](AI_DISCLOSURE.md). AI assistance was used; independent review and accountability remain with the project team.
