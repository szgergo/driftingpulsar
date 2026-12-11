# 05 — Signal and cryptography from zero (the background you need for the AlphaProof Code report)

> **Reader assumed:** Java architect, no cryptography theory, no Rust, mid-level maths.
> **Label legend:** **[Report]** = AlphaProof Code report's own statement · **[Spec]** = Signal's published specification/blog (official documentation by the protocol's authors) · **[Standard]** = NIST/other standards body · **[Background]** = primary paper we verified exists (title/venue via Crossref; content not read unless stated) · **[Run]** = we executed it on this machine (2026-11-28) · **[Inference]** = our reasoning · **[Projection]** = forecast.
> **Sources opened for this file:** report [google-deepmind.github.io/code-verification](https://google-deepmind.github.io/code-verification/) (dated 2026-11-10; sections 1–7, 9 and parts of 5.2 re-read today); Signal [PQXDH specification](https://signal.org/docs/specifications/pqxdh/) (Revision 3, 2023-05-24, last updated 2024-01-23; Kret & Schmidt); Signal blog [Signal Protocol and Post-Quantum Ratchets](https://signal.org/blog/spqr/) (2025-10-02; Connell & Schmidt); NIST [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final); Linux manual page [elf(5)](https://man7.org/linux/man-pages/man5/elf.5.html); JEPs [452](https://openjdk.org/jeps/452) and [496](https://openjdk.org/jeps/496).
> **Not opened:** the Double Ratchet specification text (URL [returns 200](https://signal.org/docs/specifications/doubleratchet/) but we did not read it), Arm architecture manuals (the Arm developer site returned HTTP 403 to our client), and the report's Appendices A–C in full.

---

## 1. What problem is being solved?

Two phones want to exchange messages so that **nobody in between** — not the network, not Signal's own server — can read or alter them. The report says Signal is "the de facto global standard for end-to-end encrypted messaging" and "variants of the protocol are deployed in WhatsApp, Meta's Messenger app, and Google Messages" (**[Report]**, §1). The report's server model: "A server stores and relays messages but is not trusted for either confidentiality or authenticity" (**[Report]**, §3).

**Java analogy:** think of TLS between two services, but (a) there is no always-online peer (one party may be offline when the other starts), and (b) security must *survive partial compromise* — e.g., one device's keys leak next week.

---

## 2. Cryptographic building blocks, mapped to the JDK

| Concept (plain definition) | Java analogy (JDK class) | In Signal (per the report/spec) |
|---|---|---|
| **Key** (secret bytes) and **key pair** (a public key you may publish plus a private key you keep) | `java.security.KeyPair` | Identity key, signed prekey, one-time prekey, Kyber prekey (**[Report]** §3) |
| **Random bytes** | `SecureRandom` | The report's model feeds *all* randomness from a file called `coins` so that runs are reproducible (**[Report]** §4) |
| **Hash** (fixed-size fingerprint of data; infeasible to invert or find two inputs with the same fingerprint) | `MessageDigest` (SHA-256) | SHA-256/SHA-512 (**[Report]** §4 lists them) |
| **MAC** (message authentication code: a keyed fingerprint proving the message was not altered and was made by someone who has the key) | `javax.crypto.Mac` (HmacSHA256) | HMAC-SHA256; Signal truncates the tag to **8 bytes** (the report's §5.2.5: "The 8-byte MAC ... 2^-64") |
| **KDF** (key-derivation function: turns one secret into several independent keys) | no single class; you chain `Mac` calls | HKDF (**[Report]** §5.2.3 calls it "the standard hash-based key-derivation function") |
| **Symmetric cipher** (same key encrypts and decrypts) | `Cipher` ("AES/CBC/PKCS5Padding") | AES-256-CBC (**[Report]** §4 lists FIPS 197 AES-256-CBC) |
| **Digital signature** (prove who published a key) | `java.security.Signature` | XEdDSA, a signature scheme that reuses an X25519 key (**[Spec]** PQXDH §2.1: "A Montgomery curve for which XEdDSA is specified") |
| **Key agreement** (two parties derive the same secret over a public channel) | `KeyAgreement` ("X25519") | X25519 Diffie–Hellman |
| **KEM** (key encapsulation mechanism: see §4) | `javax.crypto.KEM` (since JDK 21, [JEP 452](https://openjdk.org/jeps/452)) | Kyber1024 and ML-KEM-768 |

Why the 8-byte MAC matters later: a forger who guesses the tag succeeds with probability 2⁻⁶⁴ ≈ 5.4×10⁻²⁰ (1 in 18,446,744,073,709,551,616; **[Run]** Python arithmetic). The report's final bound carries this as an explicit term (§8 below).

---

## 3. Key exchange (Diffie–Hellman) — from zero, with numbers

**The problem:** Alice and Bob need a shared secret, but every message between them is visible to an eavesdropper ("Mallory"). **Diffie–Hellman (DH)** solves this using a one-way operation. Primary source: W. Diffie & M. Hellman, "New directions in cryptography", *IEEE Trans. Information Theory* 22(6):644–654 (1976) (**[Background]**; title/venue verified via [Crossref](https://api.crossref.org/works/10.1109/TIT.1976.1055638); the article text was not read).

**Toy example (clock arithmetic; our own illustration, **[Run]** Python):** everyone knows the public numbers p = 23 and g = 5.

| Step | Alice | Bob | Eavesdropper sees |
|---|---|---|---|
| 1. Pick private numbers | a = 6 | b = 15 | nothing |
| 2. Publish g^private mod p | A = 5⁶ mod 23 = **8** | B = 5¹⁵ mod 23 = **19** | 8 and 19 |
| 3. Combine the other's public value with own private | 19⁶ mod 23 = **2** | 8¹⁵ mod 23 = **2** | cannot compute 2 without a or b |

Both get 2 because (5¹⁵)⁶ = (5⁶)¹⁵ = 5⁹⁰ (mod 23). At real sizes the eavesdropper would have to compute a discrete logarithm (find *a* given 5ᵃ mod p), which is believed to be infeasible for *classical* computers. **Real Signal does not use mod-23 arithmetic; it uses elliptic-curve DH on curve X25519.** We ran the real thing in the JDK: two X25519 key pairs produce a 32-byte secret that matches on both sides (**[Run]**, JDK 25.0.3 Temurin, `KeyAgreement.getInstance("X25519")`, output "X25519 secret length=32 equal=true").

The report summarises DH in the same way: "Alice combines her private key with Bob's public key, Bob does the reverse, and both get the same value, which an eavesdropper cannot compute from the public keys alone" (**[Report]**, §3).

**Prekeys:** Bob may be offline, "he leaves public keys, called prekeys, on the server for senders to use" (**[Report]**, §3). Alice downloads a "prekey bundle" and completes the handshake alone.

---

## 4. Post-quantum cryptography and KEMs

* **Quantum threat.** Shor's 1997 algorithm solves discrete logarithms (and factoring) in polynomial time on a quantum computer (P. Shor, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer", *SIAM J. Comput.* 26(5):1484–1509, 1997; **[Background]**, title/venue verified via [Crossref](https://api.crossref.org/works/10.1137/S0097539795293172), not read). A large enough quantum computer would break the DH above. **Post-quantum** (PQ) cryptography means algorithms believed to resist both classical and quantum attackers.
* **Harvest now, decrypt later (HNDL).** Mallory records today's encrypted traffic and decrypts it years later when a quantum computer exists. Signal's PQXDH upgrade aims "to protect against harvest-now-decrypt-later attacks that could allow current chat sessions to become compromised if a sufficiently powerful quantum computer is developed in the future" (**[Spec]**, SPQR blog).
* **KEM (key encapsulation mechanism).** NIST's definition: "algorithms that ... can be used by two parties to establish a shared secret key over a public channel" (**[Standard]**, [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) abstract, as read earlier in this task). Operation in three calls: `generateKeyPair()` → `encapsulate(publicKey)` returns *(secret, ciphertext)* → `decapsulate(privateKey, ciphertext)` returns the same *secret*. **Java:** `javax.crypto.KEM`.
* **ML-KEM** is NIST's standardised lattice-based KEM in three sizes (ML-KEM-512/768/1024) "believed to be secure, even against adversaries who possess a quantum computer" (**[Standard]**, FIPS 203). **Kyber** is its pre-standard predecessor; the report notes "Kyber1024 is the round-3 predecessor of ML-KEM-1024 (FIPS 203); libsignal's PQXDH still uses it" (**[Report]**, §3, footnote 1).
* **We ran one in the JDK:** `KEM.getInstance("ML-KEM")` with an ML-KEM-768 key pair: encapsulation produced a 1,088-byte ciphertext and a 32-byte secret, and decapsulation returned the same secret (**[Run]**, JDK 25.0.3; output "ML-KEM-768 ciphertext bytes=1088 secret bytes=32 equal=true"). Java ships ML-KEM since JDK 24 ([JEP 496](https://openjdk.org/jeps/496), status "Closed / Delivered", Release 24). Takeaway for an architect: the primitives are already in your standard library; what AlphaProof Code verifies is the *protocol that composes them*, in a *different library* (Rust `libsignal`).

---

## 5. Forward secrecy, post-compromise security and ratchets

Definitions from Signal's own blog (**[Spec]**, SPQR blog): "FS protects past messages against future compromise, while PCS protects future messages from past compromise." The same text explains a *ratchet*: "In the physical world, a ratchet is a mechanism that allows a gear to rotate forward, but disallows rotation backwards." In the protocol, "When Alice and Bob 'ratchet' their session, they replace the set of keys they were using prior with a new set based on both the older secrets and a new one they agree upon," and because this step is one-way it provides forward secrecy.

**Java analogy:** a rolling secret like key rotation where each rotation derives the next key through a one-way function and then *deletes* the old key. If someone steals today's key, they cannot compute yesterday's (forward secrecy). If every message also mixes in a fresh DH exchange, an attacker who stole state last week gets locked out once the parties exchange fresh DH values, assuming the attacker stays passive during that exchange (post-compromise security; **[Report]**, §3).

**Signal's layers (per the sources above):**

| Layer | Job | Primitive(s) | Source |
|---|---|---|---|
| **PQXDH** ("Post-Quantum Extended Diffie-Hellman") | The *handshake*: establishes the first shared secret between two parties who "mutually authenticate each other based on public keys". It "provides post-quantum forward secrecy and a form of cryptographic deniability but still relies on the hardness of the discrete log problem for mutual authentication in this revision of the protocol" | X25519 DH plus a post-quantum KEM (Kyber1024 in libsignal); XEdDSA signatures | **[Spec]** PQXDH §1; **[Report]** §3 |
| **Double Ratchet** | Derives a fresh key for each message; classical FS and PCS | Hash chain for FS; elliptic-curve DH for PCS (SPQR blog: "The hash functions are quantum safe, but elliptic-curve cryptography is not") | **[Spec]** SPQR blog |
| **SPQR** (Sparse Post-Quantum Ratchet) | An *additional* PQ ratchet "regularly advancing" | ML-KEM-768 exchange (report §3) | **[Spec]** SPQR blog; **[Report]** §3 |
| **Triple Ratchet** | Double Ratchet *plus* SPQR: "We mix the output of this new ratcheting protocol with Signal's existing Double Ratchet, in a combination we refer to as the Triple Ratchet" | | **[Spec]** SPQR blog |

The version verified: "libsignal v0.105.4, restricted to one-to-one sessions" with `spqr` v1.6.0 (**[Report]**, §3 and §4). Group messaging is explicitly left "as future work".

---

## 6. Two kinds of security proof: symbolic vs computational

Both are used in the report. Think of them as two different test strategies with different strengths.

| | **Symbolic ("Dolev–Yao") model** | **Computational model** |
|---|---|---|
| **Primary source** | D. Dolev & A. Yao, "On the security of public key protocols", *IEEE Trans. Information Theory* 29(2):198–208 (1983) (**[Background]**; Crossref-verified via [link](https://api.crossref.org/works/10.1109/TIT.1983.1056650), not read). The report names this model: "the symbolic model (aka the Dolev–Yao model)" (§1) | The report's description: "which bounds an efficient attacker's success probability by the hardness of the underlying primitives" (§1) |
| **How cryptography is treated** | As idealised "black boxes": "no hash collisions, encrypted values are meaningless to attackers without the key" (**[Report]**, §5.1) | As real bit strings; the adversary is "a probabilistic algorithm that interacts with the protocol through a bounded number of oracle queries" (**[Report]**, §5) |
| **What is proved** | "in every possible execution, secret values (e.g., messages) remain secret and parties agree on whom they are talking to" (**[Report]**, §5) | "breaking the protocol is at least as hard as breaking the cryptographic primitives it is built from: any adversary's advantage in attacking the protocol is bounded by a function of the advantages of efficient reductions" (**[Report]**, §5) |
| **Java analogy** | A type-checker/model-checker over an abstract protocol: assume `Cipher` is perfect, check the *logic* of who learns what | A security SLA with numbers: "attacker success ≤ ε assuming AES/DH/hashes hold up" |
| **Strength** | Handles rich compromise scenarios (the report: "ten properties under a richer set of compromises"); covers an attacker who breaks DH later (a future quantum computer) | Gives a *concrete numeric bound*; accounts for collisions the symbolic proof abstracts away |
| **Weakness** | Ideal crypto assumption: no probabilities | The report's computational proof "only covers classical adversaries" (§5) |

**Advantage and reductions (the vocabulary of the computational proof):**
* **Advantage** = how much better than a coin flip an attacker does. Advantage 0 means useless; 1 means total break.
* **Reduction** = a proof technique: "if an attacker could break the protocol, here is a program that uses it to break the underlying hard problem". Hence if the hard problem is truly hard, the attacker cannot exist. **Java analogy:** a unit test that shows "if component X were broken, then component Y's guarantee fails" — it doesn't prove X is unbreakable, only that the protocol adds no *new* weakness.
* **Random oracle model (ROM).** A proof idealisation: pretend a hash function is "an ideal, truly random function that every party, including the adversary, can query" (**[Report]**, §5.2.3). The original source: M. Bellare & P. Rogaway, "Random oracles are practical: a paradigm for designing efficient protocols", ACM CCS '93, pp. 62–73 (**[Background]**; Crossref-verified via [link](https://api.crossref.org/works/10.1145/168588.168596), not read). **Caveat:** it is a modelling assumption, not a fact about real hashes. The report uses it for one clause: "Clause 2 expands the handshake term when the handshake's HKDF is modeled as a random oracle" and it says the gap hypothesis "remains an unproved hypothesis in the standard model" (**[Report]**, §5.2.3, §9).

### 6.1 Reading Theorem 2 (the computational headline) in plain English

The report's "Theorem 2 (Binary security, simplified)" bounds the attacker's advantage as a *sum of risks* (**[Report]**, §5.2.3):

`Adv_bin(A) ≤ 2·ε_KI + Σ_k Sess_k + 2·N_send·N_spk·δ_kem + 2·ε_mlkem(A) + 2·ε_ntt(A)`

| Term | Plain meaning (report's own definitions) |
|---|---|
| ε_KI | Advantage of "a reduction against the key indistinguishability of the handshake" — the handshake keys look random |
| Σ_k Sess_k | Sum over promoted sessions k of the attacker's advantage in the k-th ratchet session |
| δ_kem = ε + 2⁻¹¹² | Bounds the probability that concrete Kyber1024 decapsulation fails |
| ε_mlkem(A) | Probability an ML-KEM-768 decryption failure occurs in the game |
| ε_ntt(A) | Probability that a run "enters a non-terminating SampleNTT rejection loop" |

"if every assumption holds, every term is small and no efficient adversary breaks the executable" (**[Report]**, §5.2.3). **Why a *sum*?** Each term is the chance of one independent kind of failure; the chance that *some* failure happens is at most the sum (the union bound; **[Inference]** — standard probability, not quoted from the report).

**The MAC term, with numbers** (**[Report]**, §5.2.5): the 8-byte MAC and companion tag-test statistical term "scales as (92 q_ep + 96) q_k 2⁻⁶⁴ per session"; for a single session with q_ep = q_k = q "it reaches 1 at q_k = 447,781,295"; across 2²⁰ promoted sessions with q_k = q_ep = 1,024 "it is about 2⁻¹⁷·⁴⁷", "reaching 1 at about 2³⁷·⁵ promoted sessions". Our check (**[Run]**, Python, earlier in this task): solving 92 q² · 2⁻⁶⁴ = 1 gives q = 2³² / √92 ≈ 447,781,294.6 ✓; 2⁻¹⁷·⁴⁷ ≈ 5.5×10⁻⁶ ✓ (**[Inference]** that it is read as a probability bound, as in the report: a bound of 1 is vacuous, i.e., "no guarantee"). Reading: the guarantee is "meaningful" for realistic workloads and *vacuous* for absurdly large ones — which the report states honestly ("extreme scale where the concrete bound reaches 1", Table 1 "Not covered").

---

## 7. What does "verified at the machine-code level" mean?

### 7.1 Vocabulary

* **Source code → binary.** `libsignal` is written in **Rust** (a systems language, similar in role to C++; compiled ahead of time). The compiler `rustc` produces a **binary**. **Java analogy:** `.java` → `javac` → `.class` → JIT → machine code. The report goes all the way to the last step: it verifies the *final executable* rather than the source.
* **ELF** = Executable and Linking Format, the standard binary file format on Linux. The Linux manual: "The header file <elf.h> defines the format of ELF executable binary files" (**[Background]**, [elf(5)](https://man7.org/linux/man-pages/man5/elf.5.html)). **Java analogy:** a `.jar`/`.class` container, but for native code: headers describing segments to load into memory, plus code bytes. The ELF also carries a **symbol table** (`.symtab`) — names mapped to addresses (the report resolves 23 addresses from it, §4.1).
* **AArch64** = the 64-bit execution state of the Arm processor architecture (used in iPhones and nearly all Android phones; the report: "Nearly all Android phones and all iPhones use AArch64", §4). We could not fetch Arm's own manual (HTTP 403), so we rely on the report for this description.
* **Machine-code semantics.** A formal (mathematical) description, written in Lean, of what each processor instruction does to registers, memory and flags. "The semantics covers 467 instructions and 32 system calls in 7,801 lines of Lean" (**[Report]**, §2.2). **Java analogy:** a JVM specification for bytecodes, but executable and written in a prover language.
* **ElfRunsTo bin pre post.** The report's central statement: "every run of bin from inputs satisfying pre ends in an outcome satisfying post, and that no run faults, for instance by reading unmapped memory" (**[Report]**, §2.2). A Java-flavoured reading: `∀ inputs. pre(inputs) ⇒ program(inputs) terminates normally ∧ post(inputs, outcome)` — a Hoare triple (*precondition, program, postcondition*) over the whole executable.
* **Trusted computing base (TCB).** What you must trust for the conclusion to hold: "the code that must be audited in order to have confidence that the theorems provide the security guarantees that we claim" (**[Report]**, §5.3). Java analogy: the part of your system that your security argument assumes correct — JVM + bytecode verifier + `java.security` providers. A smaller TCB is better.

### 7.2 What is in the TCB (report §5.3 and Figure 1)

| Trusted (must be audited) | **Not** trusted (checked or irrelevant) |
|---|---|
| The *statements*, definitions and security games (the "specification") | The Rust source and the Rust compiler ("Notably, however, the Rust compiler is not trusted") |
| The AArch64 semantics and the Lean model of how Linux runs a process | The proofs themselves (millions of lines, checked by Lean) |
| Closed Lean specifications of low-level cryptographic primitives and the hardness properties assumed | The proof agents (AI) |
| 23 ELF symbol-table addresses (18 Rust panic entry points; 5 `SampleNTT` entry points) | |
| Reproducible build scripts | |
| **Lean's kernel** | |

"An error in any of the untrusted components that compromises the security properties that we formalize, including a bug in the compiler, or a bug in the Rust code, would cause the theorems to become false, so that the proof would fail" (**[Report]**, §5.3). Meaning: the compiler need not be trusted because the proof is about *its output*; if the compiler introduced a bug, the proof simply would not go through (**[Inference]** paraphrase of that sentence).

### 7.3 Hooks and overrides

A **hook/override** replaces a function by a trusted rule inside the semantics (as if you mocked a method). The report's claim: "no cryptographic or library routines are hooked: every executed routine runs as linked AArch64 machine code ... and overrides are used only to terminate the 18 Rust panic entry points with SIGABRT" (**[Report]**, §2.2). **Java analogy:** treating `Runtime.halt()` as "stop the process" instead of examining JVM internals. **Why it matters:** each override is extra trust. The report says plainly that "executing the linked Rust panic-unwinding chain is deferred" (§4) and lists "the linked panic-unwinding code behind the 18 SIGABRT overrides" among things the guarantees "say nothing about" (§4.1).

### 7.4 What exactly was compiled and verified

Not the Signal app: "We wrap the unmodified crates in a small command-line harness, `libsignal-cli`, and state our theorems about whole runs of its compiled AArch64 executable" (**[Report]**, §4). Each run "performs one operation for one party": `keygen`, `init`, `send` or `recv`. "Our theorems cover init, send and recv; keygen is not verified, and the theorems instead take the parties' keys as part of their setup." The executable: Rust 1.98.1, musl static link, 1,024,984 bytes. The authors argue the results transfer ("the Signal apps for Android and iOS run the same Rust code for libsignal ... The theorems we prove carry over to these other execution environments as long as we trust that they preserve the behavior of the protocol code as exercised by the libsignal-cli binary", §4) — **[Inference]**: this is the authors' *argument*, not a theorem; we cannot judge it independently.

---

## 8. Self-check

1. In the toy DH, what would Mallory need to compute to find the secret 2 from (8, 19)? (a or b — a discrete logarithm; trivial at p = 23, infeasible at real sizes classically.)
2. What is the difference between forward secrecy and post-compromise security? (Past messages protected from a future leak vs future messages protected from a past leak.)
3. Why can the report prove "the compiler is not trusted" yet still need a trusted semantics of AArch64? (The proof is about the binary; to say what the binary *does* you must define what instructions do.)
4. If the MAC term reaches 1, what does that say? (The bound gives no guarantee at that scale — not that an attack exists.)

Next: [06 — AlphaProof Code walk-through](06-code-report-walkthrough.md).
