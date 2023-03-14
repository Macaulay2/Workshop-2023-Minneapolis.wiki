Here is a list of proposed projects for this workshop.

### A1-Brouwer Degrees.
This project will be led by Thomas Brazelton (U. Penn). Given a function $\mathbb C^n \to \mathbb C^n$ with an isolated root at the origin, a basic question to ask is how it transforms space around the origin. Classically, this is detected by a topological invariant called the Brouwer degree, which is valued in the integers. Given an endomorphism of affine space over an arbitrary field k, we can similarly study how the endomorphism “transforms space” around a closed point. We may do this, for instance, by producing a symmetric bilinear form on the local k-algebra of germs of functions around the point. This type of construction has appeared in many forms in the literature: Eisenbud-Levine and Khimshiashvili developed such a bilinear form to compute local degrees of maps of real oriented manifolds in the case where the Jacobian vanishes in local coordinates, Scheja and Storch produced a bilinear form in order to study trace forms on local complete intersections, and recently Kass and Wickelgren showed that these bilinear forms agree with the A1-Brouwer degree at rational points. The A1-Brouwer degree, first defined by Morel, is the algebrao-geometric incarnation of the classical Brouwer degree from topology, and is one of the first tools used in studying motivic homotopy theory.

A recent collaboration between the project leader, McKean, and Pauli demonstrates that all of these forms agree at an arbitrary closed point, and develops a straightforward commutative algebraic approach to computing these A1-Brouwer degrees, together with some rough preliminary code implementing it (see https://github.com/shmckean/A1-degree/). The goal for this project is to refine this code into a Macaulay2 package, together with the following features:
- Implement the Grothendieck-Witt ring of symmetric bilinear forms (quadratic forms) into Macaulay2, in terms of generators and relations.
- Implement algorithms that diagonalize forms, and check when forms are isomorphic.
- Write a suite of algorithms to compute A1-Brouwer degrees, given the input of a collection of polynomials and an isolated closed point in their zero locus.
- Time pending, implement algorithms to encode how symmetric bilinear forms are traced down along finite separable field extensions.
 
### Alternating Sign Matrix Varieties.
This project will be led by Ayah Almousa (Minnesota) and Patricia Klein (Texas A&M). Alternating Sign Matrix (ASM) varieties, introduced by Weigandt in 2018 [6], are affine varieties indexed by alternating sign matrices which generalize matrix Schubert varieties. Although some aspects of matrix Schubert varieties are well-understood and are known by work of Weigandt to generalize to ASM varieties, there are many more questions surrounding these varieties than there are answers. The primary goals of this project are to write functions that output the Fulton generators for an ASM ideal given a permutation or ASM. From there, it would also be useful to implement code to compute the antidiagonal initial ideal (à la Knutson--Miller [3], Weigandt [6]), and to compute the regularity of a matrix Schubert variety via the permutation statistics introduced in recent work of Pechenik, Speyer, and Weigandt [4]. With these tools in hand, it will be significantly easier for researchers in algebra and combinatorics to study the depth, free resolutions, and Hilbert series of ASM varieties, which in turn provides information about Grothendieck polynomials that remains elusive to those in algebraic combinatorics.

### Brackets and projective geometry.
This project will be led by Tim Duff (Washington). The goal of this project is to develop code that can be used for computing with classical invariants of the special linear group. The main functionality will be implementations of the classical straightening algorithm and shuffle product in the Grassmann Cayley algebra, which can be applied to automatic proving of theorems in projective geometry. This will likely build on existing functionality in the SubalgebraBases and InvariantRing packages.

### Calculations in prime characteristic.
This project will be led by Mordechai Katzman (Sheffield). The goal of this project is to implement new and not-so-new algorithms in prime characteristic, e.g., calculations with $F$-finite $F$-modules, the calculation of Lyubeznik numbers, etc. The implementation of these modules would involve the extension of methods in the current package TestIdeals to perform calculations with submodules of free modules rather than ideals (e.g., the calculation of $(1/p)$-powers.)

### Category of Matrix Factorizations and Dold-Puppe extensions.
This project will be led by Keller VandeBogert (Notre Dame). The goal of this project is to implement several categorical tools that are of use and interest to commutative algebraists and algebraic geometers. This includes:
- implementing a new type MatrixFactorization and operations on them including shifts, cones, Homs, tensor products, and direct sums; 
- implementing certain K-theoretic operations on $ZZ$/2-graded complexes, such as Euler characteristics and Adams operations;
- and implementing Dold-Puppe extensions of functors to complexes as described in [5].

### Differential modules and toric BGG.
This project will be led by Michael Brown (Auburn). The classical Bernstein--Gelfand--Gelfand correspondence is implemented in the Macaulay2 package BGG. The goal of this project is to implement a ``toric version" of the BGG correspondence: that is, a version of BGG involving multigraded polynomial and exterior algebras. Since the role of complexes of exterior modules is played by differential modules in this setting, an auxiliary goal will be to implement differential modules and their resolutions in Macaulay2.

### InvariantRing 2+.
This project will be led by Francesca Gandini (St. Olaf College) and Federico Galetto (Cleveland State). The package InvariantRing facilitates computations of invariants of linearly reductive groups in Macaulay2. The goal of this project is to continue to build on the functionality of this package by reviewing the package for possible performance improvements and implementing new functionality such as group actions for skew polynomial rings, Reynolds operators (via Lie algebras or Cayley's $\Omega $-process), and additional methods and strategies that work in positive characteristic (since many of the current methods require characteristic zero).

### Structure of infinite resolutions
This project will be led by David Eisenbud (UC Berkeley), whose recent work with Hailong Dao (see [1, 2]) studies interesting new phenomena related to the structure of the matrices in infinite free resolutions. The goal of this project is to improve the tools needed to study these phenomena and investigate some of them more systematically.
 
### Valuations.
This project will be led by Michael Burr (Clemson). Several existing M2 development groups (SubalgebraBases, Tropical) are interested in adding support for valuations to their packages. The goal of this group is to design and begin implementation of a M2 package for valuations that would be flexible enough for use in other packages.

## References

[1] Dao, H., and Eisenbud, D. (2022). Linearity of free resolutions of monomial ideals.
Research in the Mathematical Sciences, 9(2), 1–15.

[2] Dao, H., and Eisenbud, D. (2022). Burch index, summands of syzygies and linearity
in resolutions. Preprint, 8 pages. https://arxiv.org/abs/2208.05427

[3] Knutson, A., and Miller, E. (2005). Gröbner geometry of Schubert polynomials.
Annals of Mathematics, 1245-1318.

[4] Pechenik, O., Speyer, D. E., and Weigandt, A. (2021). Castelnuovo-Mumford regu-
larity of matrix Schubert varieties. Preprint, 36 pages. https://arxiv.org/abs/2111.10681

[5] Satkurunath, Ramesh, and Berhnard Kock. "An algorithmic approach to Dold-Puppe complexes." Homology, Homotopy and Applications 12.1 (2010): 301-326.

[6] Weigandt, A. (2018). Prism tableaux and alternating sign matrices. Doctoral
dissertation, University of Illinois at Urbana-Champaign.