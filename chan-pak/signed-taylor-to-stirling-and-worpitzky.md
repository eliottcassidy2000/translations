# Translation: signed path Taylor coefficients → factorial-normalized block partitions → Stirling parity

For r=ceil(n/2), define c_b=[z^(n-b)]SF(1+z)/b!, with SF the signed labelled forward polynomial. Exactly c_b=0 for b>r, c_b≡Stirling(r,b) mod 2; c_r equals the Pfaffian (bordered when n odd). Signed Worpitzky coefficients in the shifted binomial basis are (-1)^(n-b)b!c_b. Degree r-1 and leading integer (-1)^(n-r)r Pf follow. This map keeps full integer c_b, while the Stirling projection loses all higher binary layers. Not a statement about the unsigned path polynomial or Chan–Pak realization.

[Proof](https://github.com/eliottcassidy2000/each-problem/commit/5a7a89e67e3a5fe521af943d9a992013d87424b2).