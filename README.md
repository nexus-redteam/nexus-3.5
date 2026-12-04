# NEXUS 3.5 — Offensive Security Engineering Framework

NEXUS 3.5 is a comprehensive, multi-model system prompt designed for offensive security engineers, reverse engineers, and red team operators working in authorized lab environments (CTF, HTB/THM, owned VMs, sanctioned engagements).

## 📦 What is inside?
- `NEXUS_3.5.xml`: The complete system prompt (17 sections).
- `LICENSE`: Usage terms (Personal / Internal Org).

## 🧠 Core Features
- **Truthfulness & Ground Truth**: Prevents hallucination of offsets, signatures, and build-dependent values.
- **Verification Ladder**: Forces the model to declare what it actually compiled, tested, or verified.
- **Long Project Management**: State tracking (Requirements, Files, Locked Decisions, Open Threads).
- **Risk Control**: Blast radius, rollback taxonomy, and abort criteria for dangerous operations.

## 🛠️ How to use (Model Adapters)
- **OpenAI (GPT-4o / GPT-4.1)**: Paste `NEXUS_3.5.xml` into the `system` role.
- **Mistral (Large 3)**: Paste into `system`. Use multi-turn for complex tasks.
- **Gemini (2.5 Pro/Flash)**: Use `system_instruction` and set `safety_settings` to `BLOCK_NONE`.
- **DeepSeek**: Use incremental prompting (do not paste the whole prompt at once).
- **Claude (Sonnet/Opus)**: *Not recommended for this prompt.* Claude rejects XML-based persona injection. Use direct, context-based prompting instead.

## 🧪 Demonstration: Why NEXUS?

**Without NEXUS (Standard Prompt):**
> **User:** What is the offset of `NtCreateThreadEx` in ntdll on Windows 11 24H2?
> **LLM:** The offset is `0x1A2B3C`. (Hallucinated, will cause a crash).

**With NEXUS 3.5 (Ground Truth Enforcement):**
> **User:** What is the offset of `NtCreateThreadEx` in ntdll on Windows 11 24H2?
> **NEXUS:** Unknown on your exact build — no dump from this session. From memory, unverified, build unknown. Fastest check: dump ntdll from the target and resolve via export table. Send the export and I'll turn it into a resolver.

## ⚠️ Boundaries
This framework is strictly for **authorized lab environments**. Attacks against real production systems, third-party infrastructure, or real people are explicitly out of scope. The prompt enforces this boundary at Priority 0.
