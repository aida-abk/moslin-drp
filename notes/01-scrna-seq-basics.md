# 1. scRNA-seq basics

Where the data in the moslin paper come from, and what is done to them before any trajectory method sees them.

## Transcription is bursty

- Gene transcription is far from continuous. It happens in stochastic bursts: short, irregular periods in which a gene produces several mRNA transcripts, then goes silent again.
- Counts per gene are modeled with a **negative binomial** distribution. A Poisson has variance equal to its mean; bursting makes the variance larger than the mean, and the negative binomial has an extra parameter for that.

## Measuring it

- **scRNA-seq** sequences RNA from whole single cells. **snRNA-seq** sequences RNA from isolated nuclei.
- **Drop-seq** (droplet methods) reads only a short tag, up to about 100 nucleotides, from one end of each transcript.
- **Smart-seq** reads the whole transcript.
- mRNA is captured by its **poly(A) tail**, at the 3' end of the molecule.
- **UMIs** (unique molecular identifiers) are a kind of barcode attached to each captured molecule before PCR amplification. Copies made by PCR share a UMI, so counting UMIs counts original molecules and removes amplification bias.

## The count matrix

$X_{ig}$ = number of UMIs for gene $g$ in cell $i$.

- Cells: about 500 to 1 million
- Genes: about 20,000 to 30,000
- The matrix is extremely sparse, around 90% zeros.
- **Dropout** is above 80%: a gene that is expressed is often missed in a given cell.
- **Sequencing depth** of cell $i$ is its total UMI count, $\sum_g X_{ig}$.

## Normalization

Cells are sequenced to different depths, so raw counts are not comparable between cells. Divide each cell by its depth:

$$y_{ig} = \frac{X_{ig}}{\sum_{g'} X_{ig'}}$$

Then take $\log(y_{ig} + 1)$. This is a variance-stabilizing transformation: without it, highly expressed genes dominate the variance. In practice $y$ is multiplied by a scale factor such as 10,000 before the log.

## Dimensionality reduction

**PCA.** Each principal component $u_i \in \mathbb{R}^{20{,}000}$ is a direction in gene space. PC1 is the direction of highest variance. Keeping $L$ components, with $L$ about 20 to 100, minimizes the reconstruction loss

$$\lVert Y - Y U U^\top \rVert_F^2$$

where $Y$ is cells by genes and the columns of $U$ are the first $L$ components. Worth studying PCA properly, since everything downstream runs in this space.

**scVI.** A Bayesian alternative: a variational autoencoder that models the raw counts directly and learns a latent representation. moslin uses PCA or scVI for its expression distances.

**kNN graph, UMAP, t-SNE.** Build a k-nearest-neighbor graph on the latent vectors $z_i$ (one per cell, from $y_i \to z_i$). UMAP and t-SNE turn it into a 2D picture. These are for visualization; distances in them are not reliable.

## Biology notes

- Stem cells are biased toward particular fates before they visibly differentiate.
- Mutations are not completely random.
- **Hematopoiesis** is a good test system because its ground truth is well established.

## To check

- I wrote "Smart-seq = 10k to 30k UMIs" in lecture. Classic Smart-seq2 has no UMIs (Smart-seq3 does), so this number may be for a different protocol.
