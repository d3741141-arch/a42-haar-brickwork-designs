# Relative-error unitary designs in logarithmic depth from independent Haar brickwork circuits

**Daegeon Kang · Project coordinator · Version 1.0 · 29 November 2026**

This first edition is available for independent review and may be revised in response to feedback.

**Verification environment:** Lean **4.19.0** and Mathlib **`c44e0c8ee63ca166450922a373c7409c5d26b00b`**. The project proves the result in Lean from an explicit spectral-gap hypothesis.

For every fixed replica order $k$, the paper gives a candidate proof for the shallow relative-error design question in the *Open Quantum Problems* catalogue (entry A42), using the two-layer group gap of Baer and Haah. The circuit is the ordinary alternating open-chain circuit with independent Haar $U(4)$ gates. Its two-sided CP-relative error is at most $\varepsilon$ at every integer depth $d\ge C_k\log(N/\varepsilon)$, for $N\ge2$, either first matching, and every finite ancilla. The main intermediate result is a bound on the physical partial trace of the squared moment defect with a normalized constant independent of $N$. [Read the paper](A42-manuscript.pdf) · [Problem A42](https://openquantumproblems.com/p/A42)

## Read or edit the paper

Download [the LaTeX sources](A42-LaTeX.zip) and open `main.tex`. The archive has a flat layout for editing locally or uploading as a LaTeX project. The coordinator credit is set in `author.tex`. For the build and verification commands below, download [the complete source and audit archive](PHY030-M.zip), extract it, and enter the `PHY030-M` directory.

~~~sh
sh scripts/build_paper.sh
~~~

The reference PDF used Tectonic 0.17.0 with its 2022.0r0 extras bundle. To select the same resource set, use the following command.

~~~sh
SOURCE_DATE_EPOCH=1795878000 TECTONIC_BUNDLE=https://data1b.fullyjustified.net/tlextras-2022.0r0.tar sh scripts/build_paper.sh
~~~

Alternatively compile `paper/main.tex` twice with XeLaTeX from inside `paper/`. The bibliography is included. Editing a name changes the PDF only after recompilation; changing the byline does not edit the separate citation draft.

## Inspect or reproduce the mathematics

The following audit files are in [the complete archive](PHY030-M.zip).

- Paper-to-Lean concordance (`audit/theorem-map.md`) and complete printed declarations (`audit/declarations.txt`)
- Verification report (`audit/verification.md`), Lean output (`audit/lean-replay.txt`), and exact arithmetic output (`audit/exact-checks.txt`)
- External spectral gap and Haar-law identification (`audit/external-input.md`)
- Prior art and priority assessment (`audit/prior-art.md`)
- Critical pre-release audit (`audit/final-review.md`) and [human and AI contributions](CONTRIBUTIONS.md)
- [Proposed licenses](LICENSE-DRAFT.md) and [citation metadata](CITATION.cff) ([BibTeX](CITATION-DRAFT.bib))

Use **Lean 4.19.0**, **Mathlib commit `c44e0c8ee63ca166450922a373c7409c5d26b00b`**, and a Python 3.9+ interpreter. Mathlib must have its matching dependencies and compiled objects. With the pinned compiler and Lake on the PATH, run from the package root:

~~~sh
python3 scripts/check_lean.py /path/to/mathlib4
sh lean/PHY030-L/replay.sh /path/to/mathlib4
python3 lean/PHY030-L/check_exact.py
python3 lean/PHY030-K/check_exact.py
~~~

The last command additionally uses SymPy 1.14.0 (tested with mpmath 1.3.0). Run the exact checks with assertions enabled. A fresh Mathlib checkout can be prepared with the following commands where dependencies are available.

~~~sh
git clone https://github.com/leanprover-community/mathlib4.git mathlib4
git -C mathlib4 checkout --detach c44e0c8ee63ca166450922a373c7409c5d26b00b
(cd mathlib4 && lake exe cache get)
~~~

The Python proof audit builds all 57 project modules and the paper audit driver into a new temporary directory, reports every named axiom query, and fails on a build error, warning, placeholder or unexpected dependency. The second command uses a separate shell checker and a fixed module order. The two exact scripts exercise vulnerable conventions on finite examples. The theorem quantifies over all sizes in Lean.

The printed main conclusion retains `Threshold.GapInput k` as a hypothesis. Baer–Haah Theorem 4.18 and its projective Haar interpretation supply it analytically. Depth counts individual matchings, and the Lean chain parameter is `n = N − 2`. Independent human review and academic priority assessment remain outstanding. [Baer–Haah v3](https://arxiv.org/html/2607.20919v3)
