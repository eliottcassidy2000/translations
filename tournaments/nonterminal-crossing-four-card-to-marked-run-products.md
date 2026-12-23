# Nonterminal crossing four-card switch → run products

For 0<a<j<b<M in the forward tournament with M→0, flip 0j and ab separately. Contract the two marked adjacent pairs in each Hamilton path. The mixed difference only counts words containing both pairs. The four intervening gaps l=a−1,x=j−a−1,y=b−j−1,z=M−b−1 give simultaneous-use counts
T00=[x=0]2^z; T10=[y=0]2^l; T01=2^(x+z+1)3^y+[l=0]2^y; T11=2^(l+y+1)3^x−[z=0]2^x.
The alternating sum vanishes exactly when (l,x,y,z)=(l,x,x,l), l≥1, or (1,0,0,0), or (0,2,0,1). This translates the marked switch into actual ascending-run multiplicities. The induced order-four isomorphism square alone forgets all four gaps. [Proof and 1,320 exact corners](https://github.com/eliottcassidy2000/each-problem/commit/deabbf9390ae613f7fd841f2da4f22aeeff98910).