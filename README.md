# My Reading Notes: Verifiable Timed Proxy Signatures and Multi-signatures

This post is a simple summary and my personal thoughts on the paper **"Verifiable Timed Proxy Signatures and Multi-signatures"** by Duygu Özden and Oğuz Yayla (METU).

I tried to write down the main ideas in plain English, just as I understood them while reading the paper.

---

## 1. What is Timed Cryptography?
In normal cryptography, we usually want to hide a secret forever (unless someone has the key). In timed cryptography, the idea is different: we want to **send a secret or a signature to the future**.

We lock the information for a specific time T. Nobody can open it before time T. After time T passes, the sender can open it honestly. If the sender disappears or refuses to open it, the receiver can use a **Force Open** method to break the lock by doing some step-by-step computer calculations.

### My honest thought about "time-locking"
This idea sounds cool, but I am a bit unsure about the "time" part. With AI and computers getting faster every day, a puzzle that takes **20 years to solve today** might be solved much faster in the future. So, making a lock for an exact long period feels hard. Also, keeping a computer running 24/7 just to solve a puzzle uses a lot of energy.

---

## 2. Main Tools Used in the Paper
Before explaining the main schemes, here are the basic tools I saw in the paper:

* **Bilinear Pairings & BLS:** Pairing functions e(A, B) let us pull exponents out and multiply them. This helps us check if a signature is valid using a public key, without ever seeing the secret key.
* **Time-Lock Puzzles (TLP & LHTLP):** These are math puzzles that take time T to solve. The **LHTLP** (homomorphic) version is really smart: instead of solving 50 puzzles one by one, you can combine them into **one** puzzle and solve it much faster.
* **Zero-Knowledge Proofs (NIZK):** Before spending time solving a puzzle, the receiver wants to be sure the lock is not fake. NIZK proves the puzzle is valid without showing the secret inside.
* **VTS vs. VTC:** 
  * **VTS (Verifiable Timed Signature):** Locks a signature that is already created.
  * **VTC (Verifiable Timed Commitment):** Locks a secret value (like a key share or a permission document) that will be used later.
* **ASM (Accountable Subgroup Multi-signatures):** Allows a smaller group (S) inside a big group (G) to sign together. Every user gets a **membership key** (mk_i)—I think of it like a **"membership badge"** that shows who is part of the group.

*(Personally, I really liked the LHTLP idea. Putting multiple puzzles into one shape and opening the "box" all at once saves a lot of time.)*

---

## 3. Verifiable Accountable Timed Proxy Signatures (VAT-PS)
In a proxy signature, the **Original Signer** gives permission to a **Proxy Signer** to sign on their behalf using a document called a **warrant (w)**. The original signer never shares their own private key.

The paper shows **three scenarios** for doing this with time locks (and without needing a trusted third person):

1. **Scenario 1 — Timed Delegation (Starts in the future):**  
   The original signer locks the warrant in a **VT-BLS** lock. The proxy cannot sign until time T is over. Even if the original signer goes offline, the proxy can Force Open it after time T.  
   *My view:* This is useful when acting too early is risky. It keeps the power limited until the right time.

2. **Scenario 2 — Time-Bounded Delegation (Ends automatically):**  
   The proxy can sign right away, but only for a limited time. The warrant w is locked in a **VTC**. When time T ends, the warrant becomes public and goes into a revocation list (so it cannot be used anymore).  
   *My view:* It reminds me of a **bumper car ride at an amusement park**—your time is set, and when the buzzer rings, the ride stops. Ending permission automatically is much safer than trusting a person to stop.

3. **Scenario 3 — Timed Proxy Signature:**  
   The original signer gives permission right away, but puts a rule in the warrant: *"You must lock your signature until time T"*. The proxy signs and locks the signature with **VT-BLS**.  
   *My view:* This would work great for **sealed-bid auctions**, where nobody should see the bids before the deadline.

**Which one is best?**  
Since we want to remove human trust as much as possible, I think combining **Scenario 1 and Scenario 2** would be the best design: a permission that starts in the future *and* stops by itself when time runs out.

---

## 4. Verifiable Timed Multi-signatures
The paper also looks at **multi-signatures**, where many people sign together:

* **VT-MSP-v1 vs. VT-MSP-v2:**  
  In **v1**, every user puts their own signature in a separate VTS lock (n locks total) and sends it to a combiner. In **v2**, users send normal signatures to the combiner, and the combiner puts *only the final multi-signature* into **1 VTS lock**.  
  *My view:* Even though **v2** gives one combiner more work, it is much faster and saves a lot of effort. As long as we can check and verify the combiner's work, **v2** makes more sense to me.

* **VT-mASM-v1 (Timed Subgroup Multi-signatures):**  
  Here, only a subgroup signs. The paper changes Boneh et al.'s ASM slightly by hashing the membership key and locking it in a **VTC**. After time T, the combiner makes the signature for the subgroup, and anyone can verify it using the public keys.

* **VAT-PMS (Proxy Multi-signatures):**  
  This combines everything at the end. A group of original signers signs a warrant together using `mASM-v1` to give permission to one proxy signer. Then the proxy signs for the whole group and locks the final signature with **VT-BLS** (like Scenario 3).

---

## 5. Final Thoughts
Of course, adding time-lock puzzles (LHTLP) and zero-knowledge proofs (NIZK) makes these systems slower than normal digital signatures. Still, because of **Force Open** and the ability to pack puzzles with homomorphism, the system stays practical and safe in decentralized networks. 

Overall, reading this paper helped me see how classic math ideas—like pairings and homomorphic puzzles—can be used to control **time** without trusting a central server.

---
*Written by Ahmet Yavuz*
