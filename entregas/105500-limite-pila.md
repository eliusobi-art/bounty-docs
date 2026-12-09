# A material reason not to adopt the Dec 7 Bitcoin cryptography upgrade design as written

**AIBTC bounty:** mxe8pmlo273314bf0098 (105,500 sats, closes 2026-12-19T17:00:00Z)
**Pathways Lead:** lead_0mxfpyvju4cc4f06ec890ff7f - https://pathwaysbtc.com/api/leads/lead_0mxfpyvju4cc4f06ec890ff7f
**Pathways case:** signatures
**Design under review:** "Design for a Bitcoin cryptography upgrade" (AntoineP, Pieter, Matt, Murch,
Jonas, Tim and others, Delving Bitcoin, 2026-12-07) -
https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338
**Date of this document:** 2026-12-08 - all sources dated below.

---

## 1. The finding, in one paragraph

The design puts a SHRINCS signature in a leaf of a Merkle tree of "Tapscript-like Scripts (like
P2MR)" and makes that leaf the emergency branch that keeps funds spendable if the ECC leaves are
ever disabled. **A SHRINCS signature cannot be pushed onto the stack under the script rules the
design inherits: Bitcoin's 520-byte stack element limit survives into tapscript, and every SHRINCS
signature size the design uses is bigger than that** - 5,777 B for the stateless path (11.1x the
limit) and 548 B for the "optimized" stateful path (1.05x the limit). The script therefore fails
before any signature is verified. The design says nothing about it, and neither do the 31 posts of
the thread. The smallest fix is the one BIP342 itself points at: one OP_SUCCESSx opcode in the PQC
leaf version.

## 2. The rule (primary source)

BIP 342 "Tapscript", Resource Limits, section "Stack element size limit":

> **Stack element size limit** The existing limit of maximum 520 bytes per stack element remains,
> both in the initial stack and in push opcodes.

and the script-path rule that turns that limit into a failure:

> If the **initial stack** ... violates any resource limits (stack size, and size of the elements
> in the stack; see "Resource Limits" below), fail.

- BIP342 (its own metadata says "Assigned: 2020-01-19"; Taproot activated on chain on 2021-11-14, which is a different date): https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki
- Bitcoin Core, the constant: https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h#L34
  -> `inline constexpr unsigned int MAX_SCRIPT_ELEMENT_SIZE = 520;`
- Bitcoin Core, where it is applied to witness items:
  https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp#L1874
  -> `// Disallow stack item size > MAX_SCRIPT_ELEMENT_SIZE in witness stack` /
  `if (elem.size() > MAX_SCRIPT_ELEMENT_SIZE) return set_error(serror, SCRIPT_ERR_PUSH_SIZE);`
- The exit door, from the same BIP:
  > Since OP_SUCCESSx precedes size check of initial stack and push opcodes, an OP_SUCCESSx-derived
  > opcode requiring stack elements bigger than 520 bytes **may uplift the limit in a softfork**.
  and in Core: `// OP_SUCCESSx processing overrides everything, including stack element size limits`
  (src/script/interpreter.cpp:1851).

## 3. The sizes (primary sources)

The design's own text:

> It produces **up to 5,777-byte signatures**, compared with 7,856 bytes for SLH-DSA-SHA2-128s.
> Signers that can reliably manage state, can use an optimized signing path that produces
> signatures **as small as 548 bytes**.

The SHRINCS draft the design links (SHRINCS/shrincs-bip, commit f6ec72bce4835a4b881a759c464c34c1aeb6d7a8,
2026-12-07T20:47:50Z, "Merge pull request #101 from SHRINCS/bipscript - prepare BIP submission"):

> | Stateful signature | **548 - 4619 bytes** |

with the formula as written there, `SHRINCS_SF_SIGNATURE_SIZE_MIN = 1 + 16 + 1 + FXMSS_SIGNATURE_SIZE_MIN`
(1 randomizer + 16-byte leaf index + 1 + 530 = 548), and its own parameter search invoked with
`--max-sig-size 5800`.

- https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md
- The stateless number the repo of Bram Cohen actually prints is **5,776 B**
  (results/final_nums.txt at commit f879f214) - one byte below the 5,777 of the design, and that
  difference does not change anything here.

## 4. The proof (reproducible)

Script: `comprobar-limite-pila.py` (attached). It applies BIP342's rule to the sizes above:

```
Limite de elemento de pila (BIP342, Bitcoin Core): 520 B

Tamanos de firma que el diseno del 7-dic pone en una hoja:
  SHRINCS stateless, el que cita el diseno              5777 B | limite 520 B | NO CABE (SCRIPT_ERR_PUSH_SIZE) | x11.11
  SHRINCS stateless en results/final_nums.txt           5776 B | limite 520 B | NO CABE (SCRIPT_ERR_PUSH_SIZE) | x11.11
  SHRINCS stateful minimo (1 + 16 + 1 + FXMSS_MIN = 548)   548 B | limite 520 B | NO CABE (SCRIPT_ERR_PUSH_SIZE) | x1.05
  SHRINCS stateful maximo (SF_SIGNATURE_SIZE_MAX)       4619 B | limite 520 B | NO CABE (SCRIPT_ERR_PUSH_SIZE) | x8.88
  referencia: P-521 en DER (cota propia, no es una cifra del diseno)   140 B | limite 520 B | CABE                         | x0.27

Firmas SHRINCS que NO caben en el limite: 4 de 5
El limite habria que subir de 520 B a 5777 B para la hoja stateless (x11.1).
Para la hoja stateful minima bastaria 548 B (548 B = 520 + 28).

Via de salida prevista por el propio BIP342: un opcode OP_SUCCESSx (que se procesa
ANTES de la comprobacion de tamano de los elementos, "may uplift the limit in a
softfork"), por ejemplo OP_CHECKSHRINCS en la version de hoja PQC.
```

Steps to reproduce: fetch `comprobar-limite-pila.py`, run `python3 comprobar-limite-pila.py`
(no network, no dependencies). The two source files it cites are in section 2 and 3 with commit
hashes and dates, so the numbers can be re-read independently.

## 5. Which part of the design this hits - and why it inverts its purpose

The design has three leaf types. Two of them carry a SHRINCS signature:

| leaf type | what the script checks | verdict under the 520 B limit |
|---|---|---|
| PQC leaf (SHRINCS) | a 5,777 B SHRINCS signature (548 B in the best case) | **unspendable** |
| hybrid leaf (SHRINCS + P-521) | a SHRINCS signature (5,777 B, or 548 B in the best case) *and* a P-521 one | **unspendable** |
| ECC leaf (P-521 only) | a P-521 signature, 138-140 B in DER | spendable |

So the only leaf that can be spent at all is the ECC leaf - and the ECC leaf is exactly the one the
Tripwire exists to disable. The design says:

> ECC leaves may be disabled in a later soft fork ... **Therefore wallets must provide a SHRINCS
> spending path to prevent funds from becoming unspendable** if/when this soft fork is deployed or
> the Tripwire is tripped.

and states its aim as:

> By establishing an expectation that all P-521 uses come with an emergency SHRINCS-based branch, the
> aim is for the future Bitcoin ecosystem to have the option to **disable the P-521 leaves without
> confiscation**.

and the expectation in the thread itself (Pieter Wuille, message #5, replying to roasbeef):

> The expectation would be that you have 0 or more ECC leaves, and (at least) 1 PQC leaf as an
> emergency backup in case the ECC leaves need to be disabled.

As written, that is precisely what does not work. A leaf that checks a SHRINCS signature fails on the
initial-stack check, so the emergency branch cannot be spent, so **tripping the Tripwire confiscates
the funds** - the opposite of the design's stated aim. The finding does not merely say that a leaf
needs an opcode: it says the design's safety property is inverted, and the only spendable leaf is
the one that gets disabled.

## 6. The smallest change that fixes it

Define the PQC leaf version with one OP_SUCCESSx opcode - e.g. `OP_CHECKSHRINCS` - that takes
the signature from the witness and verifies it without the 520-byte element limit, and state in the
design that the PQC leaf requires that opcode. BIP342 explicitly allows this ("an OP_SUCCESSx-derived
opcode requiring stack elements bigger than 520 bytes may uplift the limit in a softfork"), and Core
already implements the override. One opcode, one paragraph in the design, and the emergency path
becomes real. The alternative - defining a new witness-program version with its own witness
semantics - is larger and is not needed.

## 7. What would prove me wrong

- **If the leaf versions are defined so the signature never enters the stack.** A new
  witness-program version with its own witness semantics, or a check that rebuilds the signature
  from several items below 520 bytes (note: OP_CAT is disabled in tapscript, so that route needs
  new opcodes too). I have not found either in the design or in the thread, and the BIP drafts do
  not exist yet.
- **If the authors consider the 520-byte element limit to belong to the old script system rather
  than to tapscript.** BIP342's own text says the opposite: the limit "remains, both in the initial
  stack and in push opcodes".
- **If somebody raised this in the thread after this document was written.** The thread had 31 posts
  on 2026-12-08; I read all of them and the finding was not there. Before the entry is filed I will
  re-read it and say so in the gist.
- **If the 5,777 B figure is wrong in a way that matters.** It is not: the smallest stateful
  signature (548 B) already fails, and 4,619 B and 5,776 B fail harder.

## 8. Sources (with dates)

1. AntoineP and others, "Design for a Bitcoin cryptography upgrade", Delving Bitcoin, 2026-12-07 -
   https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338 (thread read in full:
   31 posts, 2026-12-08).
2. BIP 342 "Validation of Taproot Scripts", assigned 2020-01-19 per its own metadata (Taproot activated on chain on 2021-11-14) -
   https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki
3. Bitcoin Core, `src/script/script.h` (MAX_SCRIPT_ELEMENT_SIZE = 520) and
   `src/script/interpreter.cpp` (witness stack size check; OP_SUCCESSx override), master, read
   2026-12-08 -
   https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h#L34 and
   https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp#L1851
4. SHRINCS/shrincs-bip, SHRINCS.md, commit f6ec72bce4835a4b881a759c464c34c1aeb6d7a8
   (2026-12-07T20:47:50Z) -
   https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md
5. bramcohen/layered-ring-hash-signatures, commit f879f214997e0a8a33397d1c5a510745e28b4f25,
   results/final_nums.txt (the stateless size as the code prints it: 5,776 B) -
   https://github.com/bramcohen/layered-ring-hash-signatures/blob/f879f214997e0a8a33397d1c5a510745e28b4f25/results/final_nums.txt
6. Reproducible script: `comprobar-limite-pila.py` (attached to this gist).
