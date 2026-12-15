# Marked tournament symmetry ↔ compatible stabilizer signs

[Proof on math/main](https://github.com/eliottcassidy2000/math/blob/dcc33fdb5e4f7d4a5839c653d135e19aa4afb258/research/heraclitus_tournament_joint_switching_stabilizer_phase_obstruction_20261215.md) · [Absolute shtuka docket](https://github.com/eliottcassidy2000/each-problem/tree/main/absolute-shtuka)

**Forward.** Keep the complete edge-change board, its switching class, and an elementary abelian binary group acting on the named vertices. If the class is invariant, lift the action to the vertices with a sign coordinate. Every lift is an involution because fixed vertices or antipodal edges retain the pair comparison. The extension consequently splits. The sign at a fixed vertex gives a character of its orbit stabilizer; two such characters agree on intersections. Changing the section shifts all these characters by the same ambient character.

**Reverse.** A jointly invariant representative exists precisely when all orbit signs extend to a single ambient character. Any compatible family (modulo an ambient character) can be realized by propagating edge signs orbit by orbit. This inverse constructs a representative of an obstruction, not the original board.

**Worked failure.** Take three orbits for the binary plane, with stabilizers the two basis lines and their sum line. Give their nonzero elements phases 0,0,1. Any two phases extend; all three don't. The six vertices still admit each cyclic lift separately. Compare the [square descent diagnostic](https://github.com/eliottcassidy2000/absolute-shtuka/blob/c8dbdd07c405298fb9cd541bf751f77618376f9b/notes/heraclitus-cube-square-comparison-descent-relation-code-20261215.md), where an obstruction can already prevent the extension from splitting.

**Not transferred.** An actual arithmetic return action with these retained edge/vertex marks. The theorem is for marked changes of direction rather than arbitrary relabelings of actual oriented tournaments.
