# Checking the on-spend quantum attack estimate in arXiv 2612.13694 for Bitcoin

**AIBTC bounty:** mxg8zr1ca613934ac504 (10,000 sats, closes 2026-12-19T17:00:00Z)
**Pathways case:** tradeoffs - **Pathways Lead:** lead_0mxj46xn6823e103ca1a9fb85 - https://pathwaysbtc.com/api/leads/lead_0mxj46xn6823e103ca1a9fb85
**Paper under review:** "Quantum attacks on elliptic curve cryptography within the block times of most
cryptocurrencies", Tanuj Khattar, Adam Zalcman, Martin Ekera, Ryan Babbush, Craig Gidney
(Google Quantum AI + KTH), arXiv:2612.13694v1 [quant-ph], 8 December 2026 -
https://arxiv.org/abs/2612.13694 (full text: https://arxiv.org/html/2612.13694v1)

---

## 0. Verdict, in one paragraph

**The arithmetic in the paper holds, and what it changes is the threat model that every Bitcoin
post-quantum pathway currently assumes: at-rest.** With a 21-second post-key attack, a spend is a
96.6% target the moment it reaches the mempool, so the *migration window itself* becomes the attack
surface - not the years of legacy exposure that the proposals plan around. I rederived the paper's
own numbers (five of the six rows of its Table 1 reproduce exactly), traced the estimate to its
hardware assumptions, and then re-derived what the migration plans look like under an on-spend
model. What I have **not** verified yet is the last part of the task - how far today's hardware is
from the machines the paper assumes - and I do not claim a date for it.

## 1. (a) The estimate, traced

| quantity | value | where |
|---|---|---|
| m (secp256k1 key) | 256 bits | Sec. I.2 |
| w (window size) | 16 | Sec. I.2, Fig. 1 |
| l (second control register) | 16 | Sec. I.2 |
| s (runs per machine) | 16 | Sec. I.2 |
| windowed point-addition circuit | ~1.20e6 Toffoli, **1,457 logical qubits** per machine | Haner et al. [37], cited in Sec. I.2 |
| cost of one w=16 WPA | 3*2^16 + 1.20e6 ~ 1.40e6 Toffoli | Sec. I.2 |
| clock (fast-clock superconducting) | 1 us surface-code cycle, 10 us reaction, **15 us per Toffoli** | caption of Table 1 |
| post-key latency | 1 WPA ~ 21 s | Sec. I.2, Fig. 1 |
| prior work | 14 WPAs post-key on one primed machine -> 292.6 s | caption of Table 1 |
| fleet | **37** classically networked machines (varsigma = 13) or **13** quantum-networked (cloned priming, d_l = 48) | Sec. I.2, I.3 |
| priming | reusable across many target keys | Abstract, Sec. III-IV |

The post-key time follows directly: 1.40e6 Toffoli x 15 us = 20.9 s; the paper rounds to ~21 s, and
the exact value 20.9 s is what reproduces its Table 1 to the decimal (with the rounded 21.0 s,
Zcash and Dogecoin come out one tenth lower than published).

**What the paper does not state**: a physical-qubit count per machine or a code distance. It
inherits the physical overhead from Babbush et al. [5] and Schrottenloher [67]. In logical qubits
the fleet is 13 x 1,457 = 18,941 (quantum-networked) to 37 x 1,457 = 53,909 (classically networked).

## 2. (b) The 61% and the 96%, rederived

The paper states its model outright: mining is a Poisson process and the attack success probability
is **P = exp(-t/T)**, with T the mean block interval and t the post-key computation time.

- **The ~61% baseline**: prior work, one primed machine doing 14 WPAs post-key, t = 292.6 s.
  exp(-292.6/600) = 61.4% for Bitcoin (T = 600 s). It is not a measured rate: it is the
  single-machine case.
- **The ~96%**: this work, one WPA, t = 20.9 s. exp(-20.9/600) = 96.6%.

My script (verificar-estimacion.py, attached, no network, no dependencies) reproduces **five of the
six rows of Table 1 exactly**:

| coin | T (s) | prior (paper) | prior (computed) | this work (paper) | this work (computed) |
|---|---|---|---|---|---|
| Bitcoin | 600 | 61.4% | 61.4% | 96.6% | 96.6% |
| Bitcoin Cash | 600 | 61.4% | 61.4% | 96.6% | 96.6% |
| Litecoin | 150 | 14.2% | 14.2% | 87.0% | 87.0% |
| Zcash (transparent) | 75 | 2.0% | 2.0% | 75.7% | 75.7% |
| Dogecoin | 60 | 0.8% | 0.8% | 70.6% | 70.6% |
| Ethereum | 12 | 0.0% | 0.0% | 9.8% | *empirical, see below* |

**The sixth row is a different method, and the paper says so**: for Ethereum it approximates the
probability as "the fraction of eventually included transactions with an inclusion delay >= 21 s
that were submitted from November 1, 2025 to October 31, 2026" (their ref. [29]). exp(-20.9/12)
would be 17.5%, so the formula does not apply to that row - the paper says that in the text and does
not repeat it in the table. I flag it because a reader who checks only the table will think the row
is wrong.

**Sensitivity (Bitcoin, T = 600 s)**: recovery in 10 s -> 98.3%; 21 s -> 96.6%; 30 s -> 95.1%;
60 s -> 90.5%; 120 s -> 81.9%; 292.6 s -> 61.4%; 600 s -> 36.8%.

**How the result moves with the wait before the first confirmation and with fee bumping**: if the
spend can be confirmed faster than the nominal interval (fee bump / RBF into the next block), the
effective T shrinks and the probability falls - T_eff = 120 s -> 84.0%, 60 s -> 70.6%, 30 s -> 49.8%.
RBF that replaces the transaction with **the same key** does not help: the attacker gets k windows
(k = 2 -> 99.9%). What does help is not broadcasting the key at all until the spend can be
confirmed inside the attack window, and requiring a post-quantum signature at spend time, which
removes the window entirely.

## 3. (c) Exposure

| output type | public key | exposure |
|---|---|---|
| P2PK | in the script, from the first spend | **at rest** |
| P2PKH | hashed until spend | on spend |
| P2WPKH | hashed until spend | on spend |
| P2SH multisig | hashed until spend | on spend |
| P2TR key path | revealed on spend | on spend |
| P2TR script path | hashed until spend | on spend |
| P2MR / BIP-360 | hashed until spend | on spend |

At rest, roughly **6.5 million BTC - about one third of the supply - would be immediately
vulnerable to long-range theft if a CRQC existed today** (June 2025 analysis, cited in the April
2026 readiness report); that report also puts **1.72 million P2PK coins in ~36,000 addresses**.
The hashed formats, which are the most common today, are exposed only during the spend window -
which is exactly the case this paper turns from a nuisance into a 96.6% per-spend target.

## 4. (d) Mitigations that fit inside a block time

- **Private or direct-to-miner submission**: the key never enters a public mempool, so the attacker
  never gets the target (the report's own custody-practices section; BIP-360's tree design).
- **Commit-reveal / two-step spends**: split the reveal across two transactions so no single
  mempool entry carries the spendable key (the report's Rapid Response Playbook).
- **A post-quantum signature required at spend time**: no ECDSA key is ever published, so the
  quantum attack has nothing to attack (BIP-360 P2MR and P2Q, per the report's Output Types).
- **Confirmation-latency engineering**: since P = exp(-t/T), a spend that confirms inside ~21 s
  (fee bump, direct-to-miner) is materially safer. This is the cheapest mitigation and it is not in
  any pathway I have seen.

## 5. (e) What changes for the proposals that assume at-rest

The April 2026 readiness report estimates that with ~25% of block space devoted to migration, ~90%
of bitcoin's value could move in ~4 days and ~98% in ~3 weeks. Under the at-rest model that is a
plan. Under this paper it is the worst possible plan: every migrated coin sits exposed in the mempool
for the whole window, and the attacker does not need years of legacy exposure, it needs those days.
So:

1. **Migration-capacity estimates that assume safety during migration** (the ~4 days / ~3 weeks
   figures) have to be re-derived on an on-spend model, where the security-relevant quantity is
   not the age of the exposure but the confirmation latency of the migration itself.
2. **Legacy-freeze dates and the fork-stakes numbers built on liquidating legacy supply** (the
   1.72M P2PK coins, the "one year of peak bull-market volume" framing) assume legacy coins are
   safe until a freeze is activated; on-spend attacks break that assumption for the migrated set,
   not only for the frozen set.
3. **The argument that hashed addresses are safe enough to migrate slowly** stops working if the
   attacker only needs the migration window: the safest order becomes "migrate the highest-value
   coins first", not last.
4. **"We have years to migrate" claims** rest on the at-rest model and do not survive: the paper's
   own estimate is that a spend is attackable with 96.6% probability within the block interval.

## 6. (f) Distance from today

**What the paper assumes.** A fast-clock architecture (superconducting, photonic or silicon-spin) with a
~1 us error-correction cycle, ~10 us reaction and 15 us per Toffoli, and **1,457 logical qubits per
machine** (39 million Toffoli on 1,457 logical qubits, after Haner et al.). The fleet is 13 machines
(quantum-networked) or 37 (classically networked): **18,941 to 53,909 logical qubits**.

**The physical overhead** comes from Babbush et al. [5]: a 10^-3 physical error rate, planar
degree-4 connectivity and "fewer than half a million physical qubits" for 1,200-1,450 logical
qubits - about **330 physical qubits per logical qubit**. The fleet is therefore roughly **6.3 million
(13 machines) to 17.8 million physical qubits (37)**, plus the quantum networking that has to entangle
13 machines' states before priming.

**Where we are (dated primary sources).**

| | date | what it shows |
|---|---|---|
| Google Willow | Nature 638, 920 (2025), online 9 December 2024 | 105-qubit processor, **distance-7 surface code**, 101-qubit distance-7 code at 0.143% +/- 0.003% logical error per cycle, **cycle time 1.1 us**, decoder latency 63 us at distance 5 |
| IBM Quantum Starling | IBM Quantum blog, 10 June 2025 | 2029 target: 100 million gates on **200 logical qubits**; Kookaburra in 2026 is the first module with a qLDPC memory |

**The reading that follows.** The clock assumption is already met - Willow's 1.1 us cycle is the
paper's 1 us assumption - and what is missing is the scale: 105 physical qubits against the
~480,000 that 1,457 logical qubits imply for a single machine. IBM's own 2029 target is 200 logical
qubits, i.e. between 7x and 90x short of what the attack needs, and on a slower clock.

**The paper's own slow-clock calibration is the honest number for today.** It says a neutral-atom or
ion-trap machine able to run the same parallelized computation in **2,100 s** (100x slower than a
superconducting processor) would still give on-spend success probabilities "exceeding 3%" against
Bitcoin and Bitcoin Cash - and exp(-2100/600) = **3.0%**, which reproduces it. Today's logical-qubit
demonstrations are on exactly that class of machine, so the honest calibration is **a few percent, not
96.6%**; the 96.6% needs a fast-clock machine with 1,457 logical qubits and 13-37 of them, or 37
classically networked machines.

**What would move it.** (i) A fast-clock machine with ~1,457 logical qubits, i.e. ~480,000 physical
qubits at the 10^-3 / planar-d4 overhead - about 4,600 times Willow's processor. (ii) The quantum
networking to entangle 13 such machines' states before priming; today's quantum networks move
qubits, not 1,457-logical-qubit machines. (iii) A lower physical error rate, which cuts the ~330
physical qubits per logical qubit that dominates the count.

**No date.** The binding constraint is the per-machine logical-qubit count at a 1 us cycle, and no
announced machine targets it: the nearest public anchor (IBM, 2029) is an order of magnitude short in
logical qubits and slower in cycle time. I will not put a year on it.

## 7. What would prove me wrong

- If the fleet assumptions cannot be met (physical qubits per logical qubit, code distance), the 21 s
  does not happen and the on-spend threat stays far away.
- If re-priming cannot be amortised across keys, the exposure is per-key and dies with the key.
- If the quick attack can only be run once per primed fleet before the state degrades, the attacker
  has one target at a time, not a stream.
- My claim is only about the arithmetic and the model; it holds only if the hardware assumptions
  hold.

## 8. Sources

1. Khattar, Zalcman, Ekera, Babbush, Gidney, "Quantum attacks on elliptic curve cryptography within
   the block times of most cryptocurrencies", arXiv:2612.13694v1, 8 December 2026 -
   https://arxiv.org/abs/2612.13694 (text: https://arxiv.org/html/2612.13694v1)
2. Presidio Bitcoin, "Bitcoin's Quantum Readiness: Exposure, Mitigations, and Upgrade
   Paths", April 2026 - https://github.com/presidiobtc/bitcoin-quantum (migration capacity: with
   ~25% of block space ~90% of value moves in ~4 days and ~98% in ~3 weeks; 1.72M P2PK coins in
   almost 36,000 addresses; legacy-coin policy, output types, custody practices)
3. Analysis of quantum-vulnerable bitcoin, June 2025 (6.5M BTC at rest), as cited in the report
   above - https://research.mempool.space/utxo-set-report/
4. BIP-360 (P2MR) - https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki
5. Reproducible check of the estimate and of Table 1: verificar-estimacion.py (attached; runs
   offline, no dependencies).
6. Copy of the full arXiv HTML as read on 2026-12-09: paper-texto.txt (attached).
7. R. Babbush, A. Zalcman, C. Gidney, M. Broughton, T. Khattar, H. Neven, T. Bergamaschi, J. Drake, D. Boneh (2026), "Securing elliptic curve cryptocurrencies against quantum vulnerabilities: resource estimates and mitigations", PRX Quantum 7(3) 031001 - https://journals.aps.org/prxquantum/abstract/10.1103/j3xf-bw18 (10^-3 physical error rate, planar degree-4 connectivity, under half a million physical qubits for 1,200-1,450 logical qubits; "first-generation fast-clock CRQCs" at ~9 min for the unparallelized computation).
8. Google Quantum AI and collaborators (2024), "Quantum error correction below the surface code threshold", Nature 638, 920-926 - https://www.nature.com/articles/s41586-024-08449-y (105-qubit Willow, distance-7 code, 0.143% logical error per cycle, 1.1 us cycle time, 63 us decoder latency at distance 5).
9. IBM Quantum (2025), "How IBM will build the world's first large-scale, fault-tolerant quantum computer", 10 June 2025 - https://ibm.com/quantum/blog/large-scale-ftqc (Starling in 2029: 100 million gates on 200 logical qubits; Kookaburra in 2026 with a qLDPC memory).
10. A. Schrottenloher (2026), "Optimized point addition circuits for elliptic curve discrete logarithms", arXiv:2606.02235 - the point-addition circuit the paper uses.
