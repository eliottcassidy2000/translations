# Witt residual forward shift ↔ the first missing prime-power order

[Proof and integer replay](https://github.com/eliottcassidy2000/absolute-shtuka/blob/9bc1a393c851cba6ac3f0b1e9e16f78bc78290f8/research/heraclitus-project11-first-witt-forward-shift-defect-mod-p2.md) · [original Project 11 coefficient interface](https://github.com/Deicyde/alpoge-dec14/blob/97456339ecfa53d170bb67810b5134415d4f9598/Arithmetic/project-11/src/P/M44118.lean#L208-L275).

**Carrier and operation.** A named pure translation of order n=p^s in digit j can be composed p times. Modulo p this shifts to the same order in digit j+1. Subtract that shift integrally and divide the resulting p-divisible operator by p. Modulo the already read algebra, its residue is minus the next prime-power probe (order pn) in the *old* digit.

**Exact provenance.** The Witt coordinates of p times a Teichmüller digit are pu, (1−p^(p−1))u^p, and only coordinates divisible by p² above that. Comparing the common-parameter shift with p individually marked slots gives one multinomial term at order pn with unit deflated coefficient. Artin–Hasse eliminates every remaining lower order.

**Preserves and forgets.** The first mixed-characteristic digit distinguishes banks with the same residual shift closure. Over p=2 and n=1 the residue is D_(j,2)+D_(j+1,1). There is no claim that having an integrally divisible difference gives a free read of the quotient, that all higher Smith exponents are known, or that these local translations construct an absolute shtuka.
