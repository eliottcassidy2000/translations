# Gilbreath ↔ a marked triangular path budget

[Full implication map, proof and prior-session links](https://github.com/eliottcassidy2000/math/blob/4f3b766a997a5d346c430da11b4d8938fe50a489/research/gilbreath-translation-map-sierpinski-carries.md).

**Exact translation.** Use the nonnegative normalized half-gap triangle.
Along a backward path starting at the anchored apex, each step pays the height
of the sibling not chosen. The apex height is the maximum, over paths, of the
terminal input height minus its sibling tolls. Replace a toll by any certified
lower bound to obtain an upper bound on the apex. Thus binary drainage is
equivalent to every path paying its input height minus one, using exact tolls.

**Sparse reading.** The parity reduction is sheared Rule 90. Above parity
keep the ordered positive-part source and propagate it with the signed Pascal
kernel. At dyadic depth 2^r the mod-4 carry support has 3^r sites; at mod 8
it has 3^r+(r−1)3^(r−2) for r≥2. The support says where exact queries suffice,
not how to get prime-arithmetic bounds for the query values. This is reversible
for the target height given its upper bound and enough bits, not a bijection of
the unmarked automata with the prime tape.

**Hypothesis combinations worth testing.** (1) Cramér and the two genuinely
nonlinear exclusions in the Chase–Hunter–Tao inverse theorem. (2) Ordered
fold completeness and a mass lower bound above the next gap. (3) A theorem
that every late surviving cone leaves a sublinear-period scar in a fixed
logarithmic rank band; an actual-prime mismatch result already excludes that
scar. (4) Adaptive lower tolls that pay all paths. (5) Effective sieve transfer
strong enough to give fewer than one bad anchored cone per large block.
Most packages establish eventual binary behavior; a usable bound on the
starting depth plus a finite check must cover earlier rows.

**Distinct uses of Sierpiński.** Pascal support supplies sparse probes, while
Selfridge's 78,557 example supplies the template of a *named* arithmetic cover.
An unmarked Rule 90 clock does not reproduce that cover. Quadratic reciprocity's
rank-one sign correction overlays two XOR probes; it does not supply the
unsigned integer height. No implication from standard RH/GRH, fixed-order
Hardy–Littlewood or the Sierpiński-number conjecture is claimed.
