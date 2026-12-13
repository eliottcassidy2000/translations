# A203069: coverage by sparse vetoes, chronology by bounded windows

[OEIS A203069](https://oeis.org/A203069) starts at 1 and always chooses the least unused positive integer of opposite parity for which the adjacent sum is composite. Take the supplied sharp displacement 8 and jump 11 results as input; the following argument is separate and does not reverify the computer certificates.

## A general mechanism behind coverage

On step n the current value selects from a single parity rail. Among that rail, a residue class modulo 3 makes every sum divisible by 3 (except possibly the sum 3). These candidates are spaced by 6 as integers. Fewer than n/2+1 members of the required rail are used, so this gives a uniform O(n) bound on the selected value, regardless of the current value.

More generally a greedy alternating selector with O(n) output cannot omit any label forever if its set of forbidden neighbors up to X has size o(X) for each fixed label. Indeed suppose m is forever missing. At all sufficiently late times each new selected label exceeds m, because there are only m smaller labels. Every time the greedy rule is on m's rail it therefore rejects m. The preceding labels are distinct and lie in [1,O(n)] through time n. This would give n/2−O(1) forbidden neighbors of m there, a contradiction. For A203069 the forbidden neighbors on the other rail are translates of primes, whose counting function is o(X). Thus coverage is a sparse-veto conclusion, not a consequence of a finite-state guess. The same argument works for any finite wheel certificate supplying a linear ceiling and any fixed-label veto family of sublinear size.

## Two different distance registers

The supplied bound |a(n)−n|≤8 implies that its inversion tournament differs from natural chronology only on pairs of positions at distance at most 15: if i<j and a(i)>a(j), then j−i<16. So a walk in numerical order transformed by this permutation has a bounded-width inversion register, in the spirit of the [fixed-lag tournament chronology](https://github.com/eliottcassidy2000/math/blob/7b6f5a5d7ec18eecdcd3409c78257d2ee67e3bb2/research/tournament_chronology_four_lag_20261213/README.md). The jump bound also gives a different carrier: the graph of consecutive output values has only edge lengths 1,3,5,7,9,11 by parity. Coverage, bounded inversions, and that path carrier are different properties.

For the additive seam this distinction matters operationally. Merely reordering the 64 rows by a bounded-displacement permutation, and transporting their binary addresses and covectors with them, preserves every defect and cannot tighten the 216–224 bracket. A useful transfer must establish an independent restriction on how defect supports move relative to the affine hyperplanes, just as the modulus-three wheel supplies an independent existence guarantee before the sparse-veto counting begins. This is a translation and a general coverage lemma, not an improved seam error bound.


## Explicit numerical ceiling and a stronger chronology read

At step n the required rail has at most (n−1)/2 previously used entries (round down). Among the first k+2 elements of the admissible residue class modulo six, where k is the number used on that rail, at most k were previously used and at most one can give the noncomposite sum 3. Hence a(n) ≤6(k+2)≤3n+9, a uniform bound independent of prime gaps. The same proof works if the sieve is asked to avoid a fixed finite extra list of sums: reserve one extra slot for each exception and use the same sparse-veto argument for coverage. This is constructive stability of surjectivity, not stability of the sharp 8 and 11 constants.

Because the parity rails alternate, a(n)−n is even. An inversion across a gap of 15 can only come from simultaneous displacements +8 and −8 (every other difference is at most 14). Thus a widest inversion is an extremal two-port event, much stricter than simply allowing all 15 short lags to vary independently. This is the relevant link to seam search: local states should record the endpoint debts that create a widest crossing, not just reserve 15 unconstrained comparison slots.


## How often is the bounded permutation actually displaced?

The nonzero offsets have density zero, but their count through N is **of order N/log N**, conditional only on the supplied uniform displacement bound. This proves more than aperiodicity. It comes from exact recovery of natural order after a bounded prime-free interval.

Call a step n clean if no prime lies in [2n−17,2n+7] (take n sufficiently large). The least unused value b on the required parity rail satisfies n−8≤b≤n: the upper bound is pigeonhole on that rail; for the lower bound, any value below n−8 has already appeared by time n−1, by surjectivity and the displacement bound on its inverse. The previous value lies between n−9 and n+7. Thus the sum with b is inside the clean interval, is odd and bigger than 1, and is composite. The step therefore takes the bare minimum b, irrespective of the preceding local state.

At the start of step j, no used value exceeds j+7. There are exactly eight missing values in [1,j+7], and exactly four on each rail, because each occupied position has the parity of its value. Eight consecutive clean steps j through j+7 fill exactly those holes by choosing each rail minimum four times. One further clean step j+8 outputs j+8. Consequently a nonzero displacement at n requires a prime in [2n−33,2n+7]. A single prime belongs to these windows for at most 21 values of n, giving O(N/log N) by the prime number theorem.

Conversely, every sufficiently large odd prime p=2n−1≤2N−1 makes at least one of offsets at n−1,n nonzero: identity on both positions would produce a prime sum. One displaced position can cover at most two such primes. Hence the number of nonzero offsets is at least (π(2N−1)−O(1))/2, also of order N/log N. Infinitely many sparse offsets cannot be eventually periodic. This argument uses the prime/composite rule for A203069 and the supplied displacement bound, not a recheck of that bound or a claim about the density of a specific nonzero offset.


## An isolated prime gives a transitive reversal on a triangle of comparisons

The [isolated-prime theorem](https://github.com/eliottcassidy2000/math/commit/fa5382b396c59d51eaf17483fe2dca88d25759d0) refines the displaced count to 2π(2N)+O(N/log²N), using the fixed-gap upper-bound sieve and the supplied displacement bound. The local permutation (n n+2) at P=2n−1 has a different edge and vertex inventory: the three values on positions n,n+1,n+2 are in reverse order. Thus its inversion graph is a full K₃, including the middle position whose displacement is zero. As a move between the natural-order and greedy-order tournaments it reverses all three comparisons but creates no directed triangle; both tournaments are transitive. This is a clean example of why an odd circuit of changed comparisons is not the same as intransitivity.

Distinct isolated-prime packets are disjoint and have no inversion edges to any other positions: before this local window the used prefix is synchronized, and its three outputs are precisely its three natural values. By the lag-15 bound, every remaining inversion edge not in these isolated packets has at least one endpoint in a bounded enlargement of a prime-cluster neighborhood. The fixed-gap sieve bounds their total by O(N/log²N) (the number of edges per exceptional endpoint is uniformly bounded). Therefore the inversion count on the first N positions is
```
3π(2N)+O(N/log²N).
```
Likewise there are π(2N)+O(N/log²N) triangular components of the inversion graph, and all components outside isolated vertices and these prime packets occupy only O(N/log²N) positions. Truncation at N costs only O(1), since the pulse length and comparison lag are bounded.

In particular the mean number of changed comparisons per displaced position tends to 3/2. The middle zero-offset vertex explains the extra comparison information. This translates the prime-pulse theorem into an asymptotic graph decomposition, not into a proof of a 64-row seam bound.


## The next local dictionary: two isolated-together primes

Suppose two odd prime sums P and P+g occur in a cluster, with no other prime within 64 of either, and g≤64. The supplied displacement bound gives a synchronized state before the cluster by the clean reset argument. With n=(P+1)/2, the following are all the nonzero offsets (positions measured from n):
```
gap g     position:displacement                     inversions
2         0:+4, 4:−4                                     7
4         0:+2, 1:+2, 2:+2, 3:−2, 4:−4                 7
6         0:+2, 2:−2                                     3
g≥8       0:+2, 2:−2, g/2:+2, g/2+2:−2                  6
```
This is a conditional local description of what happens at such clusters, not an assertion that either gap occurs infinitely often.

For a direct replay, translate P to −1 and n to 0. Mark every negative label as used; the previous value is −1. At each step j≥0 try unused numbers of parity j in increasing order, rejecting exactly sums −1 and −1+g. For g=2 the first five outputs are 4,1,2,3,0; for g=4 they are 2,3,4,1,0. At g=6 the single-prime pulse emits 2,1,0,3: its consecutive sums are 1,3,1,3, thereby bypassing the second veto sum 5. For g≥8 the first pulse synchronizes before the second natural veto step and its modified sums are 1 and 3, below the second veto. Applying the same one-prime rule again gives disjoint reversals. The bounded guard ensures all inspected sums in these short samples have exactly the assumed prime/composite status.

The surprise is the gap-six case: the second arithmetic obstruction costs no additional comparisons, because the first pulse already re-routes the step that would have met it. Gap two instead grows the lag of one reversal; gap four changes five displacements but has the same seven inversions as gap two. Thus even the next-order exceptional term has distinct count and arrangement axes. This suggests testing the interaction of two named seam defects before counting them as additive, rather than assuming every nearby prime or affine-half defect spends its budget independently.


## Second-order inversion and displacement counts read different prime-pair combinations

Let N_g(Y) count prime pairs p,p+g with p≤Y (using p+g≤Y instead changes only O(1)). Write I(X) for the inversion count among the first X positions and D(X) for the number of displaced positions there. The exact two-prime table gives
```
I(X) = 3π(2X) + N₂(2X) + N₄(2X) − 3N₆(2X) + O(X/log³ X),
D(X) = 2π(2X) − 2N₂(2X) + N₄(2X) − 2N₆(2X) + O(X/log³ X).
```
Here the finite-width reset, and the supplied bounded-displacement result used to get it, remain the inputs; no prime-pair asymptotic is assumed.

For the proof, cluster primes by consecutive gaps at most 64 and guard each cluster by the clean reset. Clusters of one or two primes have the local inventories above. Each larger cluster has as many as its size minus two consecutive prime triples fitting in width 128; summing sizes over these clusters costs at most three times the number of such triples. The same fixed-tuple upper-bound sieve gives O(X/log³X) for all the finitely many patterns of this bounded width (inadmissible patterns have at most finitely many hits). Since the displacement and inversion lags are bounded, only O(1) positions and inversion edges per prime in these exceptional clusters need be discarded; any pair statistic at gaps 2, 4 or 6 excluded from the calculations also lies in such a cluster. End effects have the same bounded-width guard, so only O(1) terms are lost at a finite cutoff. The corrections above are the differences from two isolated pulses: seven versus six inversions at gaps 2 and 4, three versus six at gap 6; two, five and two displaced positions respectively versus four.

In particular I(X)−D(X)−π(2X) = 3N₂(2X)−N₆(2X)+O(X/log³X). The gap-four signal disappears when these two registers are subtracted, while the gap-six cancellation survives with the opposite sign. These are statements about count translations, not statements about which prime-pair counts themselves admit asymptotics.


## Third order: just five oriented prime triples are visible

Let T_(a,b)(Y) count primes P≤Y for which P+a and P+a+b are prime. At third order the isolated triple contributes the following correction to (I,D), **after** subtracting its three individual pulses and all of its pair corrections:
```
consecutive gaps (a,b)      correction (I,D)
(2,4)                                  (5,4)
(4,2)                                  (6,3)
(6,2)                                 (−1,2)
(6,4)                                (−1,−1)
(6,6)                                  (3,2)
```
Thus adding the five displayed multiples of T_(a,b)(2X) to the second-order formulas reduces their remainder to O(X/log⁴ X). The asymmetric (2,4) and (4,2) rows are a direct signature of the direction of greedy transport: reflecting the same three-point pattern changes the output. In particular no unsigned gap multiset can predict both counters.

For verification, normalize the first veto to −1 and note that any span pattern occupying all three residues modulo 3 forces a bounded exceptional occurrence for genuine primes. If either consecutive gap exceeds 32, that gap separates the pulses. Indeed the one- and two-prime output table returns to identity no later than five positions after the last nominal veto step; before that, the largest inspected candidate is no more than four above its index (from the table), so no future forbidden sum at distance >32 can have been inspected before the reset. In the identity region an unperturbed natural step does not inspect a later sum. If the first gap is large, the remaining two-prime word is then read from its own synchronized state. The only nonzero pair contrasts have gaps 2,4,6, so the third correction across any separated gap is zero. For the finitely many other cases the following complete integer replay computes the table:
```js
const pair={2:[1,-2],4:[1,1],6:[-3,-2]}, result=[];
for(let a=2;a<=32;a+=2)for(let b=2;b<=32;b+=2){
 const veto=[-1,a-1,a+b-1];
 if(new Set(veto.map(x=>(x%3+3)%3)).size===3)continue;
 let used=new Set(),last=-1,I=0,D=0,word=[];
 for(let n=0;n<=a+b+16;n++){
  let x=n%2;
  while(used.has(x)||veto.includes(x+last))x+=2;
  I+=word.filter(y=>y>x).length;D+=Number(x!==n);
  used.add(x);word.push(x);last=x;
 }
 for(const g of [a,b,a+b]){I-=pair[g]?.[0]??0;D-=pair[g]?.[1]??0;}
 I-=9;D-=6;
 if(I||D)result.push([a,b,I,D]);
}
if(JSON.stringify(result)!=="[[2,4,5,4],[4,2,6,3],[6,2,-1,2],[6,4,-1,-1],[6,6,3,2]]")throw Error("pulse table");
```
For the global remainder, cluster by fixed consecutive gap 64. The fixed-tuple upper-bound sieve bounds the total size of clusters of at least four primes by O(X/log⁴ X): every such cluster contains its size minus three consecutive quadruples of bounded diameter, and each affected index or comparison lies within a bounded enlargement of a cluster. Counts of any of the displayed triples contaminated by a fourth prime are likewise absorbed. This uses the same [fixed-order pulse principle](https://github.com/eliottcassidy2000/math/commit/71bab4f14282e13f96e37b68770b8a67b18dfa0d) but makes the third-order coefficients explicit.


## What the greedy word identifies, and a one-symbol triplet detector

In the synthetic veto model, fix a synchronized initial prefix and an output word. Let A be the set of adjacent sums actually chosen; let B be the sums with the same predecessor and a smaller, unused, opposite-parity candidate. The output word is produced by exactly the veto sets containing B and disjoint from A. Necessity follows from the rule; conversely induction on position gives the identical choice under any such veto set. In particular every subset of the never-tested sums can be changed without altering the word. This works for infinite words as well, and distinguishes an intrinsic ambiguity from merely losing a count.

For example the gap-(6,6) three-prime cluster is observationally identical to its two outer vetoes. The middle prospective prime is never tested. On the other hand the occurrence of a signed displacement −6 is a directly observable triplet statistic:
```
#{n≤X : a(n)−n=−6} = T_(4,2)(2X) + O(X/log^4 X).
```
No subtraction of singleton or pair counts is required. The replay in the third-order section, augmented to count −6 offsets before taking inclusion–exclusion, gives one at (4,2) and zero at each other admissible triple; the isolated pairs never produce −6. The same separated-gap and bounded four-tuple sieve arguments give the stated remainder. The reflected (2,4) triple does not generate the same offset. This reveals a directed arithmetic signature in the *word*, even though some other triple vetoes are invisible to the entire word.

The quadratic displacement sum also has a directed signature. Write Q(X)=½ Σ_(n≤X)(a(n)−n)², which equals the summed [frontier debt](https://github.com/eliottcassidy2000/math/commit/98dc31b4ec8613693769c7c3ea9bbbb637e802e6) up to bounded cutoff terms. It has singleton coefficient 4, pair corrections 8,8,−4 on gaps 2,4,6, and third-order coefficients (8,16,−8,−8,4) in the order of the preceding table, by tallying (x−n)²/2 in the same replay and subtracting the lower orders. All other third-order corrections vanish in that replay. These coefficients and the one-symbol detector were also found independently in background work for this thread. No claim is made that prime triples themselves occur with their conjectural asymptotic.
