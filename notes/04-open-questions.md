# 4. Open questions

Questions to work through or bring to the mentor. Ones that are already answered link to where.

## Data and preprocessing

1. **Sparsity vs true zeros.** Dropout is above 80%. How do PCA or OT tell a technical dropout (gene expressed but missed) from a biological zero (gene off)?
2. **Log-normalization.** How sensitive are the principal components to the pseudo-count $+1$ in $\log(y_{ig} + 1)$ on sparse UMI data?
3. **What PCA throws away.** Going from 20,000+ genes to $L \approx 20$ to $100$ components, how do we know whether the discarded components hold subtle biology or only technical noise?
4. **Validating snapshots.** Since sequencing destroys the cell, how can we check that an inferred vector field reflects real movement of cells over time and not an artifact of static density differences?

## moslin and FGW

5. **Incompatible barcodes in ICE.** Why does standard Wasserstein transport fail on lineage, and how does the GW term get around it?
   *Answered in [03-moslin-paper.md](03-moslin-paper.md), "The objective".*
6. **Choosing $\alpha$ without ground truth.** What heuristics or cross-validation should we use?
   *Partly answered: the paper uses the cell type persistence test. Open: is there anything better, and does it bias toward low $\alpha$?*
7. **Barcode dropout and silencing.** How does moslin compensate for noisy $C^X$, $C^Y$ using $C$, and where does it break?
   *Partly answered: TedSim results show the best $\alpha$ falling as silencing rises. Open: the breaking point.*
8. **Interfacing with CellRank 2.** How do the couplings become fate probabilities, driver genes and terminal states?
   *Outlined in [03-moslin-paper.md](03-moslin-paper.md), "Downstream". Open: the details of the Markov chain construction.*

## Still to write up

- **Microstates vs macrostates.** Heading only so far. Microstates are individual cells; macrostates are the coarse-grained groups CellRank finds from the transition matrix.
- **"There are two families of methods."** Unfinished note. Probably clonal resampling vs independent clonal evolution, or expression-only vs lineage-aware. Check.

## For the mentor

- Trajectory inference from marginals relies on gradient drift ($-\nabla\Psi$). Rotational dynamics such as the cell cycle have a curl component that marginals cannot see. Does this set up the contrast with dynamo?
- Is a negative binomial the right model for transcription counts, and how does it follow from bursting?
