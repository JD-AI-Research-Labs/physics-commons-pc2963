# Infinitely many ergodic equilibrium states with finitely many spin values

Proposed partial solution of [Physics Commons PC-2963](https://openrsi.foundation/openrsi-physics/#commons/p/PC-2963), the two questions of [Peled and Spinka, §11.4](https://arxiv.org/pdf/2010.03177#page=89). Both concern isotropic nearest-neighbor spin systems on $\mathbb Z^d$ with a finite alphabet, positive activities and a symmetric nonnegative interaction matrix. Pressure means entropy density plus mean log weight per site, and maximality means equality with the free-boundary thermodynamic pressure.

## The finiteness assertion is false

There are **uncountably many translation-invariant, translation-ergodic Gibbs states of maximal pressure** in the following single model. Set $d=120$, use $242$ spins of activity one, indexed by $0\le i<242$, and put
$$
 w_{ij}=1+\frac13\cos\left(\frac{2\pi(i-j)}{242}\right).
$$
All entries lie in $[2/3,4/3]$.

[Proof](angles.md). Equally spaced angles give exact quadrature for this interaction, even with one first harmonic inserted per site. This makes the distribution of the limiting mean spin rotationally invariant, despite the finite alphabet. We prove that it puts positive mass away from the origin. The decisive estimate uses a rotation of three-dimensional Gram vectors and a separate comparison between a weighted current and the spin difference. The resulting order bound uses only elementary integrals. The dimension and alphabet size are convenient values, with no claim of optimality.

## Translation symmetry holds for strictly positive invertible interactions

In **every** dimension, if every entry of $W=(w_{ij})$ is positive and $\det W\ne0$, every periodic Gibbs state of maximal pressure is invariant under every translation with even coordinate sum. Positive definiteness is unnecessary. The activities may be any positive numbers.

[Proof](layers.md). Reflecting slabs and conditioning at their shared layers preserves maximal pressure. The Gibbs ratios of a reflected law recover the entire next layer by a linear system. The reconstruction gives period two in each coordinate. Reflection of wide diagonal slabs then supplies the other parity-preserving translations.

The unrestricted translation question remains open here for singular matrices or forbidden pairs. In particular the matrix of the counterexample to finiteness has rank three. The two arguments are independent.

See [the research record](log.md) for prior work, development and checks. Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their own licenses.
