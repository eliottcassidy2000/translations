# Growing seam edits → local evaluation code and degree decoding

**Exact measurement.** Query every pair in the selected Cayley directions. Each edited row supplies a local linear evaluation word, and an edge returns the sum of the evaluations at its endpoints. If the local minimum distance is D and at most t rows are edited, then D≥2t makes the global sparse readout have exact minimum distance D. A boundary-edge count proves the lower bound; a single minimum-weight row edit attains equality.

**Inverse with noise.** If D≥2(t+e), at most e wrong answers are permitted. A degree threshold t+e recovers the support before any covector decoding. Unedited neighbors then give each local word with at most t−1 erasures and e errors. Neither a high-girth probe graph nor a search over subsets is required. See the [construction and replay](https://github.com/eliottcassidy2000/math/blob/a819dd7190127a57d8bcceb6000f92bb73a14b72/research/ramanujan_additive_seam_logarithmic_window_coded_edge_recovery_20261213.md).

**Scope.** The baseline must be known and the edges named. The code's local distance grows with the edit window; this is not a sharp probe count.
