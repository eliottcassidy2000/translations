# Bilateral Chan–Pak carry ↔ two binary shore words with a marked split

Left/right moves commute across shores; within each shore chronological order matters. After supplying the initial marked state and the two shore lengths, reduce the incoming and outgoing counts modulo the corresponding powers of two, divide by the odd deletion count, and reverse the recovered digits. This is an exact inverse for the two words modulo interleaving. The final doubled register gives only their total length.

At length ten three different splits give one continuation carry with path counts 6689, 6695, 6701. With the paired seed six values survive; all future gains are multiples of 3 in this bank, so no three consecutive odd counts can result. A general count selector needs different seeds or a move that changes the residue.

[Proof and examples](https://github.com/eliottcassidy2000/math/blob/a189682ad0c04aa0c3ed2915dad05676d05b995b/research/heraclitus-chan-pak-bilateral-carry-collision-and-reversible-length.md).
