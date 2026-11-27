# 3. The moslin paper

Lange et al., *Mapping lineage-traced cells across time points with moslin*, Genome Biology 2024.

**moslin** = **m**ulti-**o**mic **s**ingle-cell optimal transport for **lin**eage data.

## The one-paragraph version

Expression similarity is only an assumption about ancestry. Lineage is the one piece of actual evidence about it. Because sequencing destroys the cell, you never observe an ancestor and its descendant together, so every method has to guess the coupling between time points. moslin makes that guess using expression and lineage from both time points.

## Vocabulary

- **Fate decision**: the point where a progenitor commits to one of several possible terminal cell types.
- **Lineage data**: a record of which cells share ancestors. In single-cell lineage tracing (scLT), cells carry heritable DNA barcodes that accumulate CRISPR/Cas9 edits over divisions, so cells with more shared edits are closer relatives.
- **How lineage is represented in moslin**: as a matrix of pairwise lineage distances within one time point. Either Hamming distance between raw barcodes, or shortest-path distance on a reconstructed lineage tree.
- **Clonal resampling**: the same barcoded population is sampled at several times, so barcodes match across time points. Mostly in vitro.
- **Independent clonal evolution (ICE)**: each time point is a different animal. Barcodes are generated independently in each, so they cannot be compared across time points. This is the setting moslin is built for.

## Why transcription alone is not enough

Expression-only methods assume a cell's descendants are the later cells that look most like it. That fails when:

1. **Lineages converge.** Two different lineages reach the same state, and the transcriptome no longer says where each came from.
2. **Cells move far between samples.** A descendant can end up closer to another cell's ancestor.
3. **State is partly hidden.** Chromatin, inherited factors and position also shape fate. Relatives share them, so lineage is a proxy for what expression misses.

## The two assumptions

- **A1**: cells change state gradually.
- **A2**: lineage is concordant across time. Cells that are close relatives at $t_1$ map to cells that are close relatives at $t_2$.

Neither is enforced exactly. A cell can violate either one and pay a penalty.

## The objective

Inputs: expression cost $C$ between early and late cells, and lineage distance matrices $C^X$ (early) and $C^Y$ (late).

$$P^* = \arg\min_P \; \alpha \sum_{ijkl} L\big(C^X_{ij}, C^Y_{kl}\big)\, P_{ik} P_{jl} \;+\; (1-\alpha) \sum_{ik} C_{ik} P_{ik} \;-\; \epsilon H(P)$$

- First term (GW): early pair $(i,j)$ is sent to late pair $(k,l)$. Penalized when their lineage distances disagree.
- Second term (W): penalizes moving far in expression space.
- Third term: entropy, as in [02-optimal-transport.md](02-optimal-transport.md).

This is how moslin gets around incomparable barcodes: it never compares a barcode in one animal with a barcode in another, only distances within each animal.

The problem is non-convex, so the solver finds a local minimum.

## Parameters

| Parameter | Controls | Guidance from the paper |
| --- | --- | --- |
| $\alpha \in (0,1)$ | weight of lineage vs expression. $\alpha = 0$ is expression only (W), $\alpha = 1$ is lineage only (GW) | high when lineage resolution is high, lower when barcodes are noisy |
| $\epsilon$ | entropic regularization, how diffuse the coupling is | as small as convergence allows |
| $\tau_a$ | how strictly early cells must send out exactly their assigned mass (unbalanced OT). $\tau_b$ is the same for late cells | little effect in the one dataset where it was used |

Choices that behave like parameters:

- lineage distance: Hamming on barcodes, or tree shortest-path
- expression space: PCA or scVI
- marginals: uniform, or weighted by growth and death rates from marker genes

**How they are set.** Grid search. With ground truth (simulations, *C. elegans*), score against the true coupling. Without it (zebrafish), use the **cell type persistence test**: a persistent cell type should mostly be its own ancestor, so pick the parameters that best recover that.

$\alpha$ is not learned from the data. You decide how much to trust lineage using an outside criterion.

## Results

**Simulations, 2D.** Four trajectory shapes of increasing difficulty:

| Shape | Description |
| --- | --- |
| Bifurcation (B) | one progenitor type splits into two |
| Partial convergent (PC) | two clusters each split, then two of the four merge, giving three |
| Convergent (C) | two clusters converge to one |
| Mismatched clusters (MC) | two clusters each split in two, and some late clusters sit closer in expression to early cells that are not their ancestors |

moslin has the lowest error in all four. Lineage-only (GW) does well with the true tree and is the worst method with a reconstructed tree. Expression compensates for noisy lineage.

**Simulations, TedSim.** As barcode dropout (stochastic silencing rate) rises, the best $\alpha$ falls and moslin's advantage shrinks.

***C. elegans* embryo.** The true lineage tree is known. moslin has the lowest error at every pair of time points, with high $\alpha$. Example: RIM parent cells at 330 to 390 min. Expression-only and LineageOT send them to ASH (ciliated) neurons; moslin sends them to RIM, which is correct. With CellRank 2, the couplings give terminal states, fate probabilities and candidate driver genes.

**Zebrafish heart regeneration.** No ground truth. moslin suggests that col12a1a fibroblasts mostly arise from constitutive fibroblasts by passing through a col11a1a state.

## Caveats

- *C. elegans* is the best case: invariant lineage, and the input is the ground-truth tree.
- In zebrafish, moslin and expression-only tie on the persistence test (0.79 each), and moslin gains 1.2% on nppc fibroblast origins. The authors attribute this to low lineage resolution. The fibroblast result is not shown to depend on lineage.
- In the ground-truth settings, parameters were tuned on the same metric used for evaluation.
- One replicate per time point. Multiple animals are handled by pairwise couplings that are then aggregated.

## Downstream: CellRank 2

Couplings between adjacent time points are chained by matrix multiplication to link distant time points. CellRank 2 combines them with within-time-point similarity into one Markov transition matrix, then computes terminal states (macrostates), fate probabilities as absorption probabilities, and driver genes by correlating expression with fate probability.
