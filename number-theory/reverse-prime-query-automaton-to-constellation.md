# Reverse query automata read prime constellations

Run the greedy query machine forward with finite window data and retain both statuses. Mark states with the observational event of interest. Then run predecessor sets backward; if every incoming edge at depth d had the queried-prime flag on its forgotten stamp, that flag is necessary for the event. This detects an arithmetic pattern without inferring primality from an unread bit.

For A203069 a double blind event yields a specific eleven-prime constellation, giving a sieve reduction for actual primes and an eleventh-order Poisson threshold in a separately defined Bernoulli wheel model. The [proof and executable finite certificate](https://github.com/eliottcassidy2000/math/tree/ace9c00f3bf1a547878c930ae00ec1b4d670e61f/research/a203069_double_blind_prime_constellation_20261213) give both directions, the reverse-depth flags, and what each claim does not assume.
