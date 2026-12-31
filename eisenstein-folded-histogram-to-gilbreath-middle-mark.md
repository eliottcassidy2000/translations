# Eisenstein first-coordinate histograms ↔ unordered prime gaps: the missing middle mark

Sources: [single-orbit tomography](https://github.com/eliottcassidy2000/each-problem/commit/1e3e8d43fd4b824f7f0516edbd808fa0c0823b6a), [driven three-append strip](https://github.com/eliottcassidy2000/math/commit/f6435da8b6382c30bb5558a775721aa678965078), [actual prime-window seam](https://github.com/eliottcassidy2000/each-problem/commit/c06909249cc2fb79a0ee7ed7034cdac887dbd22f).

For a strictly increasing integer triple subtract its first entry and write it as (0,x,y). The absolute increments when closed into a cycle have histogram {x,y−x,y}. This is exactly the folded first-coordinate histogram of the uniform Eisenstein D₆ orbit of (x,y), with each of three slots equally weighted. The inverse is elementary: the largest value is the span, and the smaller two are the successive gaps up to reversal. The ordinary (open) two-step absolute-difference apex is therefore determined. The same read works mod M if the span is <M/2 and representatives in the shorter direction are used.

For a strictly increasing quadruple with gaps a,b,c, split the four-step closed histogram at its largest entry a+b+c. The three remaining marks determine the gaps only as a multiset. A single three-valued mark, the rank of the **middle gap**, restores the open triangle up to reversal and recovers its apex ||a−b|−|b−c||. With ties choose the lowest matching rank. Three symbols are sharp, even for literal consecutive primes:

| primes | successive gaps | next row | apex |
|---|---|---|---:|
| 613,617,619,631 | 4,2,12 | 2,10 | 8 |
| 461,463,467,479 | 2,4,12 | 2,8 | 6 |
| 659,661,673,677 | 2,12,4 | 10,8 | 2 |

The three closed histograms are all {2,4,12,18}. Even the first-difference parity row and every later parity agree. No binary extra mark can distinguish the three apex values. This is a statement about interior prime windows, not the left boundary starting at 2 and not a counterexample to Gilbreath.

```python
from math import isqrt
for V in [[613,617,619,631],[461,463,467,479],[659,661,673,677]]:
    assert [n for n in range(V[0],V[-1]+1)
            if all(n%d for d in range(2,isqrt(n)+1))]==V
    a,b,c=[y-x for x,y in zip(V,V[1:])]
    assert sorted([a,b,c])==[2,4,12]
    print(abs(abs(a-b)-abs(b-c)))
```
