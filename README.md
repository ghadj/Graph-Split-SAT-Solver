# Graph Split SAT Solver

Splits a signed graph into exactly three sets by encoding the constraints as a Boolean satisfiability (SAT) problem in CNF and solving it with the Lingeling SAT solver, in Java.

**Course project** · 2019 · Java · SAT · MIT · Archived

## Overview

Each edge of the graph is positive or negative. The task is to split the nodes into exactly three non-empty sets so that:

- nodes joined by a **positive** edge are in the **same** set;
- nodes joined by a **negative** edge are in **different** sets.

The program reduces this problem to Boolean satisfiability [1], writes it in conjunctive normal form (CNF), passes it to a SAT solver [2], and reads back a split if one exists.

## Method

### Encoding

Each node gets three Boolean variables, one per set. The clauses state that:

1. every node is in exactly one set;
2. nodes joined by a positive edge are in the same set;
3. nodes joined by a negative edge are not both in the same set;
4. every set contains at least one node.

The clauses are written to `output.cnf` in the standard DIMACS CNF format; for example, a 15-node graph gives 45 variables.

### Solving

The program runs Lingeling on the CNF file and turns the satisfying assignment, if there is one, back into the three sets.

## Getting started

### Requirements

- A Java JDK
- The [Lingeling](https://fmv.jku.at/lingeling/) SAT solver, built so that its binary is at `../lingeling_solver/lingeling`, next to this repository (set in `PATH_SAT_SOLVER` in `GraphSplit.java`)

### Run

From the repository root:

```bash
javac -d ./bin ./src/io/github/ghadj/graphsplit/*.java
java -cp ./bin io.github.ghadj.graphsplit.GraphSplit 0   # read a graph from a file
java -cp ./bin io.github.ghadj.graphsplit.GraphSplit 1   # generate a random graph
```

With `0`, the program asks for the path to a graph file. With `1`, it asks for the number of nodes, the graph density and the percentages of positive and negative edges, and saves the generated graph to `graph_out.txt`.

### Graph file format

Each item on its own line, in this order:

1. number of nodes
2. percentage of negative edges
3. percentage of positive edges
4. graph density
5. adjacency matrix
6. adjacency matrix with the sign of each edge

Example graphs are in `examples/`.

## Repository structure

```
src/io/github/ghadj/graphsplit/
  GraphSplit.java    graph input, CNF encoding, solver call, output
examples/            example graphs, a generated graph and its CNF file
```

## Context

Developed in 2019 as a course project.

## References

1. S. A. Cook. The complexity of theorem-proving procedures. *Proceedings of the Third Annual ACM Symposium on Theory of Computing (STOC '71)*, pp. 151–158, 1971. [doi:10.1145/800157.805047](https://doi.org/10.1145/800157.805047)
2. A. Biere. Lingeling, Plingeling and Treengeling. *fmv.jku.at*. [fmv.jku.at/lingeling](https://fmv.jku.at/lingeling/)

## License

[MIT](LICENSE) © 2019 Georgios Hadjiantonis
