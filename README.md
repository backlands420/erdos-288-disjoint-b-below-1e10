# Erdős #288: no new disjoint solution with b < 10^10

Erdős–Graham problem #288 asks whether only finitely many pairs of intervals I1, I2 have
Σ_{n∈I1} 1/n + Σ_{n∈I2} 1/n ∈ ℕ.

This repository settles a finite range of the **disjoint** case. Write the lower interval as
[x+1, b] and the upper one as [c, d], with 0 ≤ x < b < c ≤ d and h = d−c+1. There is
**no bound on c or d**.

**Result (computer-assisted).** For every b < 10^10 the only solutions are

| lower | upper | m |
|---|---|---|
| [1,3] | [6,6] | 2 |
| [2,3] | [6,6] | 1 |
| [3,6] | [20,20] | 1 |

Yuan and Gao proved the same for b < 65,536 ([Zenodo 25552148](https://doi.org/10.5281/zenodo.25552148),
`manuscript/sixteenth-to-44.md`, §1 and §5). This extends their bound by a factor of about 150,000.

**Consequence.** Any further disjoint solution has b ≥ 10^10. By their §3 bound
d > b³/(10 log b), valid for b ≥ 2^22, it then also has d > 4·10^27.

Overlapping or coinciding intervals only give the four pairs supported on {1,2} (Davis, itsdavis.com
solved-conjectures, "erdos-288-harmonic-intervals"). So the complete list of pairs with every
endpoint ≤ 4·10^27 is the 7 pairs that Balsa found with endpoints ≤ 10^4
([submission c4f1yq](https://erdosproblemaday.com/submission/c4f1yq)). Note that Yuan–Gao's own
bound already gives this up to about 3·10^12.

Finiteness in general is **not** claimed.

## Lemmas used (Yuan–Gao §1, re-checked by an independent reviewer)

Let M_b = lcm(1..b), let N_b be the number of primes in (b/2, b], and let δ = H_d − H_{c−1}.

* **L1 (all b).** h < b, and every element of [c,d] divides M_b. If h ≥ c, a Bertrand prime in
  (d/2, d] occurs exactly once. If b ≤ h < c, Sylvester–Schur gives a prime greater than h that
  divides exactly one term. In both cases that prime is missing on the left, a contradiction.
  Similarly, a prime power greater than b dividing a right term would carry the maximal
  valuation only once.
* **L2 (b ≥ 30).** By Nagura, the right interval has no prime, so h < (c−1)/5 and δ < 1/5. This
  gives x < b/2. Comparing binom(d,h) | M_b with log M_b < 1.04 b gives h < b/2.
* **L3 (b ≥ 30).** Take a prime p ∈ (b/2, b]. It occurs on the left only as p itself. The right
  interval contains exactly one multiple y_p = p·u_p of it, with p ∤ u_p. Reducing mod p gives
  u_p ≡ −1, so y_p = p(k_p p − 1).
* **L4 (b ≥ 30).** If p < q and k_q ≥ k_p, then y_q − y_p ≥ (q−p)(p+q−1) > b > h. Hence k_p
  strictly decreases, and d ≥ N_b(⌊b/2⌋+1)² − b. Therefore c ≥ C_b := max(b+1,
  N_b(⌊b/2⌋+1)² − b − H_b + 1) and δ ≤ h/c ≤ H_b/C_b, where H_b := ⌊(b−1)/2⌋.

## Search

For 30 ≤ b < 10^10 the search has two steps.

**Step A (near-integers).** Collect every (b, x, m) with 0 < m − (H_b − H_x) ≤ H_b/C_b. The
harmonic numbers are held in fixed point with rigorous error bands: Σ⌊2^120/j⌋ in program A and
Σ⌈2^160/j⌉ in program B. A two-pointer sweep runs over b for each m, and a candidate is
discarded only when the whole error band lies outside the window.

**Step B (prime alignment).** From δ ≥ δ_lo we get c ≤ H_b/δ_lo, which bounds k for one prime.
For each such k, every y_p with p ∈ (b/2, b] must fit inside one window of length h ≤ H_b.
Because p² > 2H_b, each prime has at most one admissible y_p, and a pair (b, x, m) survives only
if every prime aligns. Both programs test the 64 largest primes of (b/2, b] (all of them when
there are fewer). This is only a necessary condition, so a rejection is always valid.

| | Program A (`src/e288s.cpp`) | Program B (`src/e288b.cpp`) |
|---|---|---|
| Arithmetic | floor, 2^120, 128-bit | ceil, 2^160, 192-bit |
| Primes | primesieve | own segmented sieve |
| Step B anchored at | largest prime of (b/2, b] | smallest prime of (b/2, b] |

`src/e288a.cpp` is a table-based version of A, used for b ≤ 10^8. For b < 30, `src/check_small.py`
enumerates exactly every run of consecutive divisors of lcm(1..29), using L1 only.

## Results

| b range | candidates (b,x,m) | survivors after Step B |
|---|---:|---:|
| 30 ≤ b < 65,536 | 126 | 0 |
| 30 ≤ b < 10^7 | 284 | 0 |
| 30 ≤ b < 10^9 | 473 | 0 |
| 30 ≤ b < 10^10 | 590 | 0 |

No candidate was ambiguous, i.e. none had δ within rounding error of 0.

**Checks.**
* Programs A and B produce identical candidate lists up to 10^10: 590 entries in
  `results/candidates_b_lt_1e10.txt`, SHA-256
  d40207542ce4f41bfc7acfb4489042b124b6ba77f814ab7cb699116b9372aed8. Their full outputs are
  `results/cS_1e10.txt` (A, 18 min on 4 cores) and `results/cB_1e10.txt` (B, 12 min).
* Exact `Fraction` enumeration reproduces the candidate list for b ≤ 3000.
* For b < 30 the exhaustive check returns exactly the three solutions above.
* Self-test: a fake candidate built from an aligned window for b = 34 (`results/fake*.txt`) is
  reported as a survivor by both programs. Step B therefore really detects alignments.

**Blind review.** A separate Claude instance received only the problem, the preprint and the
lemma statements, not this code or these numbers. It checked L1–L4 and found no gap. It then wrote
its own 2^96 fixed-point scan and a big-integer decider (not included in this repository). It obtained the same 473
candidates for b < 10^9, identical as a list, eliminated all of them, and found the same three
solutions for b < 30.

## Credits
Lemmas L1–L4 and the strategy of bounding b are Yuan and Gao's. The enumeration up to 10^4 is
Balsa's. The overlapping case is Davis's.

## Second session (independent recheck, 25 Dec 2026)

Another Claude session checked, with its own short script, that the candidate lists of programs A and B and
`results/candidates_b_lt_1e10.txt` are the same 590 triples; that for 70 sampled candidates with b > 10^6
(including the 10 largest) m − (H_b − H_x), computed independently to 60 digits from the asymptotic expansion
of H_n, is positive and agrees with program B's delta_lo to within 4·10^-7 relative; and that the three listed
solutions are exact. It did not rerun Step B or re-prove the lemmas.
