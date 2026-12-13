# A203069: a 210-wheel certificate with repeated-sum memory

[OEIS A203069](https://oeis.org/A203069) starts with 1 and repeatedly chooses the least unused positive integer whose sum with its predecessor is odd and composite. Here is an independent finite certificate of the reported sharp displacement 8 and jump 11. It does not test primality at arbitrarily large arguments. After the initial prefix it admits *any* fixed gate on odd sums, provided every multiple of 3, 5 or 7 in the tested range is accepted. Other sums may be accepted or rejected arbitrarily, but repeated sums must receive the same answer.

## Reversible frontier chart, up to the discarded past

After n terms store a(n)−n and the used mask on [n−7,n+8]. All positive labels at or below n−8 are already used and none above n+8 have been used. Therefore this chart recovers the current value and full used set once n is given. In addition store n mod 105 and the known good/bad bits on the 17 odd sums 2n+1+2k, −8≤k≤8. An old gate at index k automatically shifts to k−1 on advancing n; only the lowest gate expires. The modulus 105 is for the clock n, i.e. the odd-sum wheel has period 210.

For each next offset j in −8,−6,…,8, skip used candidates. Its sum with the current value tests bit (i+j)/2+8, where i=a(n)−n. For a nonforced unknown gate, branch once using the candidate and once rejecting it. A forced candidate blocks every later candidate. All reachable states have a forced candidate by the end. On each accepted branch the retiring label n−7 is already used or is the candidate, and the actual jump |1+j−i| is at most 11. Those are precisely the inductive conditions needed to continue, since the candidate is in the next width-eight band. The replay checks 4,818 distinct states after the exact prefix of 100. It checks the prefix bounds as well. The step from 2 to 13 at index 5 realizes both sharp bounds, and bounded displacement plus distinctness gives surjectivity. The ordinary OEIS parity rail follows from a(1)=1 and the odd-sum rule.

```js
// Node or browser console. No inputs or prime tables.
function prime(s) {
  if (s < 2) return false;
  for (let p = 2; p*p <= s; p++) if (s % p === 0) return false;
  return true;
}
function check(q) { if (!q) throw new Error("certificate failed"); }
const a = [1], used = new Set(a);
while (a.length < 100) {
  const x = a.at(-1);
  let y = 1;
  while (used.has(y) || (x+y)%2 === 0 || prime(x+y)) y++;
  a.push(y); used.add(y);
  check(Math.abs(y-a.length) <= 8 && Math.abs(y-x) <= 11);
}
check(a[3] === 2 && a[4] === 13);
let mask = 0;
for (let x=1; x<=92; x++) check(used.has(x));
for (const x of used) check(x <= 108);
for (let j=0; j<16; j++) if (used.has(93+j)) mask |= 1<<j;
check(mask === 975 && a.at(-1) === 96);
const q = [[100,mask,-4,0,0]], seen = new Set();
for (let k=0; k<q.length; k++) {
  let [r,m,i,P,C] = q[k];
  const key = [r,m,i,P,C].join(",");
  if (seen.has(key)) continue;
  seen.add(key);
  let stop = false;
  for (let j=-8; j<=8; j+=2) {
    const label = 1<<(j+8);
    if (m & label) continue;
    const g = 1<<((i+j)/2+8);
    const must = (C & g) || [3,5,7].some(p => (2*r+i+j+1)%p === 0);
    check(!(P & g) || !must);
    if (!(P & g)) {
      check(Math.abs(1+j-i) <= 11 && ((m|label)&1));
      q.push([(r+1)%105,(m|label)>>1,j,P>>1,(C|g)>>1]);
    }
    if (must) { stop = true; break; }
    P |= g;
  }
  check(stop);
}
check(seen.size === 4818);
```

## What transfers to the matrix/tournament seam

Do not identify numerical position with affine address. Transfer the *proof rule* instead: repeated observations of a marked object must agree under an exact map, while unobserved bits are kept arbitrary. The arithmetic map is the shift on the 17 sum labels. The seam map is translation by a transverse direction e: if e and e+d are empty, parity in an affine two-plane identifies the two d-edge bits. This yields a coset divisibility condition on **actual** failing edges, not just hyperplane totals. The [64-row theorem](https://github.com/eliottcassidy2000/math/blob/e729d6a0dd6f135fdc69d14a5148b1c7b52b54f5/research/additive_seam_exact_64_empty_direction_closure.md) independently proves 224 optimum failures this way. It does not use the arithmetic bounds as a hypothesis.

Archive inputs: the [2026-10-07 Collatz reset experiments](https://github.com/eliottcassidy2000/math/blob/17a99bf5d42723f38de55739fc870a97f92c06bf/04-computation/experiments/collatz_reset2_rules_20261007.py) suggest testing a finite recurrence without a terminal periodicity hypothesis; the [2026-10-11 arithmetic context laws](https://github.com/eliottcassidy2000/math/blob/17a99bf5d42723f38de55739fc870a97f92c06bf/04-computation/experiments/arithmetic_context_laws_20261011d.py) suggest keeping a separate arithmetic label instead of identifying equal readiness bits; and the [Rule 30 frontier port decoder](https://github.com/eliottcassidy2000/math/blob/17a99bf5d42723f38de55739fc870a97f92c06bf/04-computation/rule30_frontier_ports_thm3459.py) suggests preserving the overlap needed to replay the next step. The proof above is independent of those computational models.
