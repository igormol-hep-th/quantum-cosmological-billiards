# Can a Hamiltonian describe the quantum dynamics of a cosmological singularity?

**Problem II · Quantum cosmology and the Langlands programme**

[Read the project pages](https://igormol-hep-th.github.io/quantum-cosmological-billiards/) · [Problem statement (PDF)](Problem-II.pdf) · [LaTeX source](Problem-II.tex)

**[Solutions](https://igormol-hep-th.github.io/quantum-cosmological-billiards/solutions.html)** · [Full proofs (PDF, 17 pages)](Solutions.pdf) · [LaTeX source](Solutions.tex)

In the four-dimensional Einstein–Maxwell–axion–dilaton cosmological billiard, the eigenvalue $1+ε^2$ of the positive Dirichlet Laplacian fixes the gravitational frequency $ε>0$. Can the scale dependence of a **single** Wheeler–DeWitt mode encode a second spectrum?

On the arithmetic quotient, reflection commutes with the Laplacian and exchanges the Hecke operators associated with conjugate Gaussian prime ideals. The Dirichlet projection therefore preserves each Laplace eigenspace but need not preserve a given system of Hecke eigenvalues. The question is whether the zeros of the completed Mellin amplitude of the projected mode, counted with multiplicity, can be precisely the eigenvalues of one self-adjoint Hamiltonian.

## Chapters

1. [The gravitational billiard](https://igormol-hep-th.github.io/quantum-cosmological-billiards/billiard.html) — the classical constraint, the Dirichlet chamber and the two frequencies.
2. [Which wave does the wall select?](https://igormol-hep-th.github.io/quantum-cosmological-billiards/wave.html) — the odd projection of a Hecke–Maass eigenform and its scale transform.
3. [The arithmetic dictionary](https://igormol-hep-th.github.io/quantum-cosmological-billiards/arithmetic.html) — Gaussian integers, angular characters and the first harmonic, $n=4$.
4. [The spectral problem](https://igormol-hep-th.github.io/quantum-cosmological-billiards/problem.html) — the determinant identity, a possible use of [Ramanujan–Selberg and automorphic induction](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Results/Main.lean#L127-L144), and the alternative question concerning a unitary transition amplitude.

The physical starting point is [De Clerck, Hartnoll and Yang](https://arxiv.org/abs/2507.08788), especially Sections 2.3, 4.2, 5.1 and 6. The [solutions](https://igormol-hep-th.github.io/quantum-cosmological-billiards/solutions.html) address the determinant proposal for one nonzero odd projection at a time. Theorem 3 gives the obstruction and Proposition 5 characterises the unitary transition amplitude.

## Reading offline

Both PDFs are self-contained. To rebuild them, run pdfLaTeX twice on `Problem-II.tex` and three times on `Solutions.tex`. The web pages use native MathML and can also be read locally by opening `index.html` in a browser.

Igor Mol
