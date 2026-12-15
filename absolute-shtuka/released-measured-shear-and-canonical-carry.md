# Released measured shear ↔ finite carry under composition

[Verified source trace](https://github.com/eliottcassidy2000/absolute-shtuka/blob/7df571a25ce0aebe0975572b27dec61275aea891/notes/heraclitus_released_identity_branch_shear_carry_and_depth_charge_20261215.md). The proof's local cap lemma fixes a fresh label e mod Γ and translates the selected q-coordinate by its canonical basis vector. This is a genuine permutation of the old alphabet for each fixed e; it does not identify digits at different stages.

**Forward map.** Retain the measured address, original modulus q, auxiliary modulus Γ, and canonical lift. Composing two such permutations gives addition of the integer shifts, reduced mod q.

**Failed inverse.** Adding only the auxiliary labels mod Γ can drop a vector of carries of size Γ in the integer shift. When q>Γ every nonzero carry changes the full finite-coordinate permutation. Example Γ=3 and q=7: two shifts by 2 translate by 4, whereas the canonical lift of 2+2 mod 3 translates by 1. Keeping the common additive register mod lcm(q,Γ) supplies both projections and is minimal with a fixed unit generator.

**Scope.** This is the actual source operation considered as a finite label map, not a claim that the source asserts it as an action of the W-label group. It neither moves a digit into another radix nor supplies an arithmetic absolute Frobenius law.
