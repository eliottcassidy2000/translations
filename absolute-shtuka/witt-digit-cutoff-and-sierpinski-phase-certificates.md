# Visible Witt digits ↔ preserving a named phase witness

[Exact atom proof, verified Lean crosswalk, and Sierpiński example](https://github.com/eliottcassidy2000/absolute-shtuka/blob/211f1f6eeabddbe5ccc1afdf86116ca6a6946578/notes/heraclitus-witt-transfer-sharp-digit-cutoff-and-sierpinski-phase-20261215.md).

**Witt side.** Keep an ambient strict polynomial weight cap and the point-test's active slots. In a nontrivial test, two centers are indistinguishable iff they have the same prefix of active Witt digits whose coordinate weights lie strictly below the cap. A marked monomial detects the first missing digit if it can fit under the weight cap. That minimum prefix may be shorter than the full-slot congruence used in the released sufficient condition.

**Sierpiński side.** Keep the base-two exponent class and its named prime. A divisor can certify an entire coarser class iff its order divides the coarse period and its test passes on one representative. The 271129 period-24 cover has no single divisor valid on 10 mod 12, while the two finer lifts have two distinct witnesses. So preserving the unmarked truth does not preserve the marked certificate.

**Not transferred.** The exact atomic precision need not be minimal after sums and intersections. A prime cover with changed witnesses does not provide a coherent Witt transition or an absolute-shtuka construction.
