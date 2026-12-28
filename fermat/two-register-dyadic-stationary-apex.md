# Translation: named path runs → modular stationary chain

[Source proof](https://github.com/eliottcassidy2000/each-problem/commit/de013002c52c1a0a959c804f70b0e47125616f4c). Split an apex Hamilton path into increasing pre/post runs. States A,B count nonempty legal assignments by last pre bit; E,l are endpoint bits. Transfer 0: (2A+B+E,B,0); 1: (A+1−l,A+2B+E+l,1). H=E+1−l+A. On the physical parity subspace, stationarity, strong connectivity and one self-loop give uniform odd H modulo 2^k conditional on E=1,l=0. Congruence covering is not actual absolute H covering.
