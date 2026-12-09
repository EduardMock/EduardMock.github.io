---
title: "Can a graph neural network tell cis from trans?"
date: 2026-06-26
summary: "A project in graph representation learning. Which graph representation of a transition metal complex lets a neural network see its geometry, and does that help it predict the dipole moment?"
math: true
---

<figure class="wide">
  <img src="cis-trans.png" alt="The same platinum complex drawn without geometry, as trans isomer and as cis isomer" width="1020" height="300">
  <figcaption>One ligand set, three readings. Left: the plain molecular graph, which says nothing about geometry. Middle and right: the trans and the cis isomer. Dotted lines mark the ligands that sit opposite each other.</figcaption>
</figure>

## In plain words

Graph neural networks (GNNs) learn chemistry from molecular graphs: atoms are nodes, bonds are edges, and the network passes messages along the bonds until every atom knows something about its surroundings. For organic molecules this works well. For transition metal complexes it has a blind spot. A metal sits in the middle and its ligands are arranged around it in space, and two complexes can have exactly the same atoms and bonds but a different arrangement. In the cis isomer two ligands sit next to each other, in the trans isomer they sit opposite. The molecular graph is the same, so the network sees one molecule where there are two.

This matters because many properties depend on the arrangement. The dipole moment is the clearest case: in a trans complex opposite ligands can cancel each other, in a cis complex they add up.

I did this project for a course on graph representation learning. It builds on T-REX, a string notation for transition metal complexes written by Ilia Kevlishvili, to which I contribute. T-REX stores which ligand atoms sit trans to each other, so the geometry is in the string, and the question was how to hand it to a GNN. My PhD is about designing catalysts, which are mostly transition metal complexes, so I care about this blind spot.

## T-REX, explained with cisplatin

The best known example of why the arrangement matters is cisplatin. It is a platinum atom with two chloride and two ammonia ligands in a square, and it is one of the most widely used cancer drugs. Its isomer transplatin has exactly the same atoms and bonds, only the two chlorides sit opposite each other instead of side by side, and it does not work as a drug. A molecular graph, and the usual SMILES string, cannot tell the two apart.

<figure>
  <img src="trex-platin.svg" alt="Cisplatin and transplatin drawn as square planar complexes with their T-REX strings" width="900" height="430" loading="lazy">
  <figcaption>Cisplatin and transplatin in T-REX (the <code>SMILES:</code> prefix of each ligand is left out). The first part of both strings is identical. Only the MAP block differs, and it says which ligands sit opposite each other.</figcaption>
</figure>

A T-REX string is read in blocks, from left to right:

1. **The metal.** `Pt{+2}` is platinum in the oxidation state +2.
2. **The ligands.** `L=[ ... ]` lists every ligand as a SMILES string and numbers them in order: the two chlorides are ligands 1 and 2, the two ammonia molecules are ligands 3 and 4.
3. **The trans pairs.** `MAP:{ ... }` lists which donor atoms sit opposite each other, each written as ligand:atom. In cisplatin `(1:1, 3:1)` means the first atom of ligand 1 (a chloride) sits opposite the first atom of ligand 3 (an ammonia), and `(2:1, 4:1)` pairs the other chloride with the other ammonia. In transplatin the pairs are `(1:1, 2:1)` and `(3:1, 4:1)`: chloride opposite chloride, ammonia opposite ammonia.

For a square planar or octahedral complex, knowing which ligands sit opposite each other fixes the arrangement up to its mirror image. Further optional blocks give the geometry (`G:O` for octahedral) and, for chiral complexes, which of the two mirror images it is (`X:Δ` or `X:Λ`). So the geometry is written into the string as plain pairs, and those pairs can be turned into extra edges of a graph. The rest of this project is about how best to do that.

## A bit of theory

A message passing GNN updates the vector $h_v$ of every atom $v$ from the vectors of its neighbours $N(v)$ and the bonds $e_{uv}$ between them:

$$h_v^{(k+1)} = \phi\left(h_v^{(k)},\ \sum_{u \in N(v)} \psi\left(h_u^{(k)}, e_{uv}\right)\right)$$

After a few rounds the atom vectors are pooled into one vector for the whole molecule, the learned representation, and a small network predicts the property from it.

How much such a network can tell apart is known exactly. It is at most as powerful as the Weisfeiler–Leman test (1-WL), an old algorithm that colours the atoms of a graph and refines the colours round by round:

$$c_v^{(k+1)} = \text{hash}\left(c_v^{(k)},\ \{\!\{\, c_u^{(k)} : u \in N(v) \,\}\!\}\right)$$

If two graphs end with the same colours, every message passing GNN gives them the same representation, whatever its weights (Xu et al. and Morris et al., 2019). A cis and a trans isomer have the same graph, so they get the same colours, and the network cannot separate them. The only way out is to change the graph itself.

## The approach

<figure>
  <img src="representations.svg" alt="Three graph representations of a square planar complex: atom graph, line graph with angle edges, and atom graph with trans hyperedges" width="900" height="330" loading="lazy">
  <figcaption>Three ways to draw the same square planar complex. In the line graph every metal–ligand bond becomes a node, and the bonds are linked by edges that carry the angle between them. In the hypergraph each trans pair becomes one edge that joins three atoms.</figcaption>
</figure>

I built a ladder of seven representations, each adding one piece of information about the metal centre:

| rung | graph | what it adds |
|---|---|---|
| node | atom graph | nothing, a standard GNN (GINE) as the baseline |
| L(G) | line graph of the first coordination sphere | metal–ligand bonds as nodes |
| L(G)+distance | line graph | ideal metal–ligand distance |
| L(G)+angle | line graph | cosine of the ideal L–M–L angle on the edges between bonds |
| L(G)+concat | line graph | the identity of both atoms of each bond |
| L(G)+edgetype | line graph | a learned label for cis or trans edges |
| hyper | atom graph with hyperedges | each trans pair as a three-body hyperedge |

All models got about the same number of parameters, so a better result cannot come from a bigger network. The data were about 63,000 complexes written as T-REX strings, with the dipole moment as the geometry-dependent target and the HOMO–LUMO gap as a control that depends mostly on the ligands. Three questions:

1. **Expressivity.** Can a model tell the two isomers apart at all, even before training?
2. **Inductive bias.** Does the geometry help the trained model predict the dipole, and does it need fewer examples?
3. **Depth.** Do the new edges change how information spreads when the network gets deeper?

<figure>
  <img src="isomer-set.png" alt="Three cobalt complexes with the same ligands and the same 2D graph but different trans pairs" width="1119" height="379" loading="lazy">
  <figcaption>A set of coordination isomers from the data: same metal, same ligands, same molecular graph. Only the trans pairs (the MAP block of the T-REX string) differ.</figcaption>
</figure>

## What came out

<figure>
  <img src="separability.png" alt="Share of cis/trans pairs separated and embedding distance per representation" width="1640" height="580" loading="lazy">
  <figcaption>Left: share of the 479 cis/trans pairs whose representations differ, with untrained models. Right: how far apart the two representations are. The first three rungs sit at numerical noise.</figcaption>
</figure>

- **The blind spot is real and total.** The atom graph, the plain line graph and the line graph with distances gave identical representations for all 479 isomer pairs, exactly as 1-WL predicts. As soon as the angle enters, in any form, 97 to 99.6 % of the pairs are separated. The hypergraph separates the most.

<figure>
  <img src="ladder.png" alt="Test R squared for dipole and gap per representation, and parity plot of the hypergraph model" width="1780" height="620" loading="lazy">
  <figcaption>Left: test R² for the dipole moment (blue) and for the gap control (orange). Right: predicted against computed dipole moments for the hypergraph model.</figcaption>
</figure>

- **Geometry lifts the dipole, not the gap.** Trained on 50,700 complexes, the geometry-blind models reach R² ≈ 0.65 for the dipole and the geometry-aware ones about 0.80, with the hypergraph best at 0.81. The gap stays at about 0.85 for every rung. So the improvement comes from the geometry, not from a generally better model.

<figure>
  <img src="sample-efficiency.png" alt="Test R squared for the dipole against training set size for four representations" width="960" height="630" loading="lazy">
  <figcaption>Dipole R² against the number of training complexes (short training runs, three seeds each).</figcaption>
</figure>

- **The hypergraph learns from fewer examples.** With 3,000 training complexes it already reaches R² = 0.43, while the other models stay near 0.2. The line graph with angles catches up only at about 10,000 complexes, and the blind models stay behind at every size.
- **Depth showed no clear effect.** In a small run with up to five layers, accuracy stayed low for both representations and the embeddings did not collapse with depth. This part needs a larger run before it says anything.

The overall message: a GNN can only learn what its graph can express. Writing the trans pairs into the graph, best as hyperedges, removes the cis/trans blind spot, improves the dipole prediction and makes the model need fewer data. This is cheap to do when the notation already knows the geometry, as T-REX does.

## Code and references

- Code and notebooks: [github.com/EduardMock/grl-trex-gnn](https://github.com/EduardMock/grl-trex-gnn)
- T-REX notation: I. Kevlishvili, [github.com/iliak14/trex](https://github.com/iliak14/trex)
- K. Xu, W. Hu, J. Leskovec, S. Jegelka, How powerful are graph neural networks?, *ICLR* (2019).
- C. Morris, M. Ritzert, M. Fey, W. L. Hamilton, J. E. Lenssen, G. Rattan, M. Grohe, Weisfeiler and Leman go neural: higher-order graph neural networks, *AAAI* (2019).
- W. Hu, B. Liu, J. Gomes, M. Zitnik, P. Liang, V. Pande, J. Leskovec, Strategies for pre-training graph neural networks, *ICLR* (2020).
