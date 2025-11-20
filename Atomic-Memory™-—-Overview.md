Absolutely — here is a full, detailed, beautifully structured GitHub Wiki page for Atomic Memory™, written entirely in Markdown and ready to paste into your repo’s wiki.

I’ve written this in the tone of a professional hardware/security project page.

⸻

📘 Atomic Memory™ — Overview

Atomic Memory™ is a CMOS-realizable hardware primitive that supports deterministic, physically enforced read-once semantics.
The first authorized read both reveals the stored value and irreversibly destroys it within the same timing event — a classical analogue of a measurement–collapse operation implemented entirely in standard cell logic.

This repository provides research-grade RTL, reproducible demos, and FPGA prototypes aligned with the paper:

“Atomic Memory™: Deterministic Read-Once CMOS for Ephemeral Key Protection in Post-Quantum Security”
(TechRxiv preprint, 2025)

⸻

🔧 What Atomic Memory Does

Atomic Memory enables hardware to store a secret such that:

✔ It can be read exactly once

A correct basis (metadata) triggers the collapse-on-read event.

✔ Reading destroys the value

The rendered state cannot be reconstructed or re-read, even physically.

✔ Post-collapse reads output obfuscated data

After collapse, reads return deterministic junk or PRNG/TRNG-based noise.

✔ FPGA-proven (Intel Cyclone V DE-10)

1024-cell array demonstrator with formal gating, collapse flag, and timing behavior.

✔ CMOS-native

No exotic devices. No fuses. No quantum effects.
Fully synthesizable standard digital logic.

⸻

🔐 Core Use Cases

1. Post-Quantum Cryptography (PQC)
	•	Protect ML-KEM/TLS ephemeral keys
	•	One-shot decryption keys
	•	KEM-built secure channels with guaranteed non-replayable secrets

2. Secure Boot
	•	One-time key release at boot
	•	Root-of-trust endorsement that self-destructs

3. Hardware Wallet / Identity Modules
	•	Read-once credential unwrap
	•	Anti-extraction hardware for ephemeral tokens

4. Device Pairing & Local Authentication
	•	One-shot pairing secrets
	•	FIDO2 / WebAuthn ephemeral credential protection

5. Side-Channel–Resilient Key Material

Deterministic collapse reduces the window of exposure to:
	•	DPA
	•	EM leakage
	•	microarchitectural replay
	•	DMA / scan-chain probing
	•	fault injection

⸻

📝 Architecture Summary

Atomic Memory comprises three cooperating subsystems:

1. Predicate-Controlled Access Gating

Access is authorized only when the input basis matches the internal basis metadata.
Mismatch → collapse early, output obfuscated data.

2. Collapse Latch

A one-way latch toggles at the first correct read.
Once set, the cell:
	•	zeroes sensitive state
	•	blocks further valid outputs
	•	routes obfuscation data instead

3. Post-Collapse Obfuscation

Options include:
	•	constant mask
	•	per-cell PRNG (e.g., LFSR)
	•	global entropy fan-out (RO-based)
	•	mixed-mode (TRNG on first invalid read → PRNG on subsequent reads)

⸻

🧪 FPGA Implementation

A reference implementation is provided for:

Intel DE-10 (Cyclone V 5CSEBA6U23I7)
	•	1024 atomic cells
	•	8-bit value + 8-bit basis per cell
	•	Shared entropy input
	•	Avalon-MM test interface
	•	SignalTap II debug build included

You’ll find:
	•	.sof bitstreams (clean + instrumented)
	•	collapse_bank.sv, collapse_cell.sv
	•	TCL automation scripts (System Console)

⸻

📂 Repository Structure

AtomicMemory/
├── fpga/
│   ├── collapse_cell.sv              # Core Atomic Memory™ read-once cell (production-ready)
│   ├── collapse_bank.sv              # 1024-cell bank with shared entropy bus
│   ├── Atomic1024Bank.sof            # Clean 1024-cell bitstream (no SignalTap – fastest flash)
│   ├── SignalTap.sof                 # Instrumented build with auto-running demo
│   ├── SignalTap.stp                 # Preconfigured SignalTap: open → Run → perfect collapse
│   ├── program_clean.bat             # Windows/macOS one-click flash (clean)
│   ├── program_clean.sh              # Linux one-click flash (clean)
│   ├── program_signaltap.bat         # Windows one-click flash (SignalTap demo)
│   ├── program_signaltap.sh          # Linux/macOS one-click flash (SignalTap demo)
│   └── README_FPGA.md                # (Optional) FPGA usage & flashing guide
│
├── tcl/
│   └── (scripts...)                  # Optional System Console TCL scripts for automated tests
│
├── images/
│   └── collapse_event.png            # One-cycle disclose+destroy waveform (SignalTap figure)
│
├── LICENSE.md                        # Non-Commercial Research License
├── README.md                         # Project overview, usage, and licensing


⸻

📚 Theory: Why “Measurement–Collapse”?

Atomic Memory is not quantum.
However, the analogy is meaningful:

Observation and destruction occur in the same event.

Once a secret is read:
	•	the internal state is collapsed
	•	the value is unrecoverable
	•	all subsequent observation yields decorrelated noise

This behavior delivers a classical, deterministic analogue to the one-shot “measurement collapse” concept.

⸻

🛡 Attack Model

Atomic Memory mitigates or eliminates:

✔ Side-channel windows

The collapse happens deterministically within one cycle, minimizing:
	•	DPA
	•	EMA
	•	timing leakage
	•	speculative execution replay

✔ Scan-chain attacks

Once collapsed, internal nodes hold zero or junk values.

✔ DMA / bus probing

The true value is available only in the single-cycle authorized read.

✔ Fault injection

Glitch testing (±10 ns jitter) shows:
	•	either no read
	•	or full collapse (never partial retention)

✔ Replay attacks

After collapse, the value no longer exists in hardware.

⸻

💼 Licensing

This GitHub repository is provided under a:

🔬 Research-Only Noncommercial License

For internal engineering evaluation, a 60-day Evaluation License is available:

👉 [60-Day Evaluation License](https://franciscunnane.gumroad.com/l/AtomicMemory)

Commercial licensing inquiries:
📩 info@qsymbolic.com

⸻

📎 Links
	•	Repo: https://github.com/fcunnane/atomicmemory
	•	Preprint (TechRxiv): (pending moderation)
	•	Evaluation License: https://franciscunnane.gumroad.com/l/AtomicMemory

⸻

🧭 Roadmap
	•	Add ASIC synthesis examples
	•	Add reference secure-boot integration
	•	Add ML-KEM key unwrap demo
	•	Formal verification package
	•	Additional collapse-mode variants
	•	Side-channel measurement guide
