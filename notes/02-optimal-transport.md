# 2. Optimal transport for cell trajectories

## The snapshot problem

How does gene expression change over time? Every time we take a snapshot of a developing system, we kill the cells we measure. So we have a population at $t_1$ and a different population at $t_2$, both living in gene space, and no record of which cell became which.

Optimal transport (OT) fills the gap with an assumption: cells move as little as possible. Define a cost of moving between any two states, then find the matching between the two populations with the lowest total cost.

## Setup

- $\mu$: distribution of cells at $t_1$ ($N$ cells). $\nu$: distribution at $t_2$ ($M$ cells).
- $C_{ij}$: cost of moving early cell $i$ to late cell $j$, usually squared Euclidean distance in PCA or scVI space.
- $P$: the **coupling**, an $N \times M$ matrix. $P_{ij}$ is the mass sent from $i$ to $j$. Rows must sum to $\mu$ and columns to $\nu$.

Standard OT solves

$$\min_P \sum_{ij} C_{ij} P_{ij}$$

Row $i$ of $P$ gives the predicted descendants of cell $i$. Column $j$ gives the predicted ancestors of cell $j$.

## Entropic regularization

Add an entropy penalty to the cost:

$$\min_P \sum_{ij} C_{ij} P_{ij} + \epsilon \sum_{ij} P_{ij} \log P_{ij}$$

**Why mathematically.** Standard OT is a linear program, costing roughly $O(N^3 \log N)$, and its solution is sparse and nearly one-to-one. The entropy term makes the problem smooth and strictly convex, and Sinkhorn's algorithm solves it with matrix multiplications costing about $O(N^2)$ per iteration, which run well on a GPU.

**Why biologically.** Differentiation is stochastic. A single progenitor state can disperse into several lineages, so a rigid one-to-one map is the wrong model. The sparse solutions of standard OT also overfit noisy single-cell data. Entropy spreads each cell's mass over several plausible descendants.

Larger $\epsilon$ means a more diffuse coupling.

## Sinkhorn's algorithm

- $K = e^{-C/\epsilon}$ is the unnormalized affinity between cells at $t_1$ and $t_2$.
- The solution has the form $P = \mathrm{diag}(u)\, K\, \mathrm{diag}(v)$.
- $u$ and $v$ are rescaling vectors that make the row sums match $\mu$ and the column sums match $\nu$.

Instead of solving the optimization directly, alternate until convergence:

$$u \leftarrow \mu \oslash (K v), \qquad v \leftarrow \nu \oslash (K^\top u)$$

where $\oslash$ is elementwise division.

## Wasserstein vs Gromov-Wasserstein

**W = Wasserstein. GW = Gromov-Wasserstein.**

| | Wasserstein (W) | Gromov-Wasserstein (GW) |
| --- | --- | --- |
| Compares | one early cell with one late cell | a pair of early cells with a pair of late cells |
| Needs | both populations in the same space | only distances within each population |
| In moslin | gene expression | lineage |

GW asks: if early cells $i$ and $j$ are close, are the cells they map to also close? It never compares an early cell to a late cell directly, so it works when the two populations cannot be put in a common space.

**Fused Gromov-Wasserstein (FGW)** is a weighted sum of the two, with weight $\alpha$ on the GW term. This is what moslin solves. See [03-moslin-paper.md](03-moslin-paper.md).

## The family of methods

| Method | Uses expression | Uses lineage | Setting |
| --- | --- | --- | --- |
| Waddington-OT | yes | no | any time series |
| Global Waddington-OT (gWOT) | yes | no | all time points solved jointly |
| CoSpar | yes | yes, matching clones across time | same population resampled (mostly in vitro) |
| LineageOT | yes | late time point only | different animal per time point |
| moslin | yes | both time points | different animal per time point |

CoSpar is not strictly OT. It learns a transition matrix by sparse optimization, but it answers the same question.

## ODEs and SDEs

An ODE gives a deterministic path: $dx/dt = b(x)$. An SDE adds noise:

$$dX_t = b(X_t)\,dt + \sigma\, dW_t$$

where $b$ is the drift and $W_t$ is Brownian motion. Two cells that start in the same state can end up in different places, which is the model behind probabilistic fate decisions. Entropic OT is closely tied to this picture: the regularization plays the role of the diffusion.

## Gradient drift and what marginals cannot see

Recovering trajectories from snapshots works in the gWOT theory because the drift is assumed to be a gradient, $b = -\nabla \Psi$ (cells roll downhill on a landscape). Rotational dynamics, such as the cell cycle, have a curl component, and that part is invisible from the marginals alone: a population circulating around a loop looks the same in every snapshot. This sets up the contrast with dynamo, which uses RNA velocity to estimate the full vector field. Point to raise with the mentor.
