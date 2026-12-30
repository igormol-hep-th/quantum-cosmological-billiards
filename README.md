# Can a Hamiltonian describe the quantum dynamics of a cosmological singularity?

**Problem II · Quantum cosmology and the Langlands programme**

[Read the project pages](https://igormol-hep-th.github.io/quantum-cosmological-billiards/) · [Problem statement (PDF, 7 pages)](Problem-II.pdf) · [LaTeX source](Problem-II.tex)

**[Solutions](https://igormol-hep-th.github.io/quantum-cosmological-billiards/solutions.html)** · [Full proofs (PDF, 20 pages)](Solutions.pdf) · [LaTeX source](Solutions.tex)

[A second spectrum for a single gravitational mode?](https://igormol-hep-th.github.io/quantum-cosmological-billiards/#motivation) In the four-dimensional Einstein–Maxwell–axion–dilaton billiard, reflection in a wall interchanges two spatial scale factors. The reflected amplitudes at reciprocal scales cancel in pairs. What happens if we give greater weight to one side of the wall than to the other?

Keep one gravitational mode and its angular harmonic $n$ fixed. Let $r$ denote the scale in configuration space and $t$ the frequency conjugate to $\log r$. Write $D_n(t)$ for the unweighted amplitude. Weighting the profile by $r^\lambda$ gives $\mathcal A_n(t,\lambda)=D_n(t-i\lambda)$. If the zeros of $D_n$ were precisely the energy levels of a self-adjoint Hamiltonian, this amplitude could never vanish for real $t$ and real $\lambda\ne0$.

[The result of the experiment](https://igormol-hep-th.github.io/quantum-cosmological-billiards/solutions.html#weighted-amplitude) and [the proof of Theorem 3](https://igormol-hep-th.github.io/quantum-cosmological-billiards/Solutions.pdf#page=10).

## Chapters

1. [The gravitational billiard](https://igormol-hep-th.github.io/quantum-cosmological-billiards/billiard.html) — the classical constraint, the Dirichlet chamber and the two frequencies.
2. [Which wave does the wall select?](https://igormol-hep-th.github.io/quantum-cosmological-billiards/wave.html) — the odd projection of a Hecke–Maass eigenform and its scale transform.
3. [The arithmetic dictionary](https://igormol-hep-th.github.io/quantum-cosmological-billiards/arithmetic.html) — Gaussian integers, angular characters and the first harmonic, $n=4$.
4. [The spectral problem](https://igormol-hep-th.github.io/quantum-cosmological-billiards/problem.html) — the determinant identity, a possible use of [Ramanujan–Selberg and automorphic induction](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Results/Main.lean#L127-L144), and the alternative question concerning a unitary transition amplitude.

The physical starting point is [De Clerck, Hartnoll and Yang](https://arxiv.org/abs/2507.08788), especially Sections 2.3, 4.2, 5.1 and 6. The [solutions](https://igormol-hep-th.github.io/quantum-cosmological-billiards/solutions.html) address the determinant proposal for one nonzero odd projection at a time. Theorem 3 gives the obstruction and Proposition 5 characterises the unitary transition amplitude.

## Reading offline

Both PDFs are self-contained. To rebuild them, run pdfLaTeX twice on `Problem-II.tex` and three times on `Solutions.tex`. The web pages use native MathML and can also be read locally by opening `index.html` in a browser.

Igor Mol
