# How coarse can a centered tournament observer be and still recover the principal mode?

**Folders:** [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) ↔ [tournament-palette-banks](https://github.com/eliottcassidy2000/each-problem/tree/main/tournament-palette-banks). Extend the [chronological inverse](./chronological-inverse-and-principal-mode.md) from one event per read to windows, with sharp robustness for integer counts. This concerns recovery of data, not the size of prime-count errors.

Fix q with h=φ(q)≥2. Decode the centered residue rows from the marked permutation bank, or take centered residue coordinates after applying the Paley inverse. The difference of endpoint rows of a window is z=Pu, where P=I−J/h and u is its nonnegative residue-increment vector.

## Exact window recovery

Every u with a known zero minimum satisfies

    u = z−min(z)1,    Σu = −h min(z).

The condition is guaranteed either by a total cap k<h on the number of unit pulses or by any independently known absent residue class. If both guarantees are dropped, exact centered data can lose a whole round: the zero vector and the all-ones vector give the same reading and have different totals. In an arbitrary nonnegative integer window the fractional part of any coordinate of z still identifies the total modulo h. For arbitrary positive real weights the same minimum inverse works when a missing class is guaranteed, but the congruence statement concerns integers only.

Suppose the allowed pulse times are the integers in a consecutive window, each at most one pulse in its prescribed residue mod q, and the actual pulse locations are otherwise arbitrary. An exact centered endpoint difference determines the principal increment for every admissible stream iff the window omits at least one reduced class. If it contains all classes, pick either no times or one time in each class. Let G be the largest gap between consecutive reduced residues on the cyclic q-grid (the Jacobsthal gap convention). The shortest window permitting ambiguity has length q−G+1: omit the longest run of G−1 consecutive positions with no reduced residue. Thus the recovery interval is not generally just h−1 integer steps. This sharpness is for arbitrary supported pulse patterns, not a claim that actual primes realize either adversarial pattern.

## Exact noise threshold with a pulse cap

Take 1≤k<h, allow any residue, and observe z with uniform coordinate error ε. The exact minimum sup-norm distance between two allowed readings is

    Δ = max(ceil(h/2)/h, 1−k/h).

Indeed an integer difference w=u−u′ of range at least two has ||Pw||_∞≥1. A nonzero constant difference is impossible under the cap. An integer difference of range one has the form t1+1_A. The two nonnegative input totals are each at most k, so either |A|≤k (t=0) or h−|A|≤k (t=−1); other t cannot occur. The centered length is max(|A|,h−|A|)/h. Minimize by taking the allowed size nearest h/2, and realize this difference by comparing no pulses to a pulse in each of those coordinates.

Consequently one noisy window reading is uniformly invertible iff 2ε<Δ when the adversary may choose any error of norm at most ε. At the threshold a midpoint is compatible with both witnesses and even their totals differ. If the only input is two independent noisy endpoint rows each with coordinate noise ≤η and the method reads their difference, that difference has noise at most 2η, and the sufficient sharp threshold for this differenced observer is 4η<Δ. None of these inverse facts supplies the ζ error bound from a size bound on centered rows; exact or sufficiently precise information over time is essential.
