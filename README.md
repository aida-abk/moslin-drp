# moslin DRP notes

Notes for the Fall 2026 APMA Directed Reading Program at Brown, project 05: **Dynamical Systems and Computational Biology**.

Mentor: Stanley Nicholson (fourth-year graduate student, Applied Mathematics)

## What the DRP is about

Single-cell transcriptomics reads out the gene expression of individual cells, and gives very fine resolution of how cells change. Because the data are high-dimensional snapshots, many ideas from dynamical systems are used to reason about them. The DRP explores methods from mathematics, statistics and biophysical modeling that answer, from data, questions about fate determination, cell state transitions and gene knockout. Tools: stochastic dynamical systems, optimal transport, generative modeling.

## Paper we are presenting

Lange, Piran, Klein, Spanjaard et al. **Mapping lineage-traced cells across time points with moslin.** *Genome Biology* 25:277 (2024). <https://doi.org/10.1186/s13059-024-03422-4>

Plan for the presentation: the principles behind the paper, and how to modify its parameters.

## Notes

| File | Contents |
| --- | --- |
| [notes/01-scrna-seq-basics.md](notes/01-scrna-seq-basics.md) | Where the data come from: bursty transcription, count matrices, normalization, PCA and embeddings |
| [notes/02-optimal-transport.md](notes/02-optimal-transport.md) | The snapshot problem, optimal transport, entropic regularization and Sinkhorn, Wasserstein vs Gromov-Wasserstein |
| [notes/03-moslin-paper.md](notes/03-moslin-paper.md) | The moslin paper: lineage data, the objective, the parameters, results and caveats |
| [notes/04-open-questions.md](notes/04-open-questions.md) | Questions still open, and points to raise with the mentor |

Math in these files uses GitHub's `$...$` syntax, so it renders on github.com.

## Reading list

- Lavenant, Zhang, Kim, Schiebinger. *Towards a mathematical theory of trajectory inference* (Global Waddington-OT, gWOT). <https://arxiv.org/abs/2102.09204>
- Application to biological data, from the DRP description: <https://pubmed.ncbi.nlm.nih.gov/35108499/>
- moslin code and tutorials: <https://github.com/theislab/moslin>
- To read: <https://arxiv.org/html/2610.40447v1>

## Resources

- Open Problems in Single-Cell Analysis (benchmarks): openproblems.com
- SCimilarity: <https://genentech.github.io/scimilarity/index.html>
- CellTypist (cell type annotation): <https://www.celltypist.org/>
- Jonathan S. Weissman's lab, for lineage tracing work
