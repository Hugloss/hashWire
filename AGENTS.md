# AGENTS.md — hashWire

> Repository-wide instructions for coding agents. **This is a public, PyPI-published cryptographic commitment library.** Treat mathematical correctness, deterministic verification and published API compatibility as higher priority than refactoring style. Use [README.md](README.md) and [pyproject.toml](pyproject.toml) for the affected interface. Check [LICENSE](LICENSE) when licensing, third-party materials or distribution change.

## Mission and one-owner architecture

Provide small, inspectable Python implementations of **hash-chain / digit-position multichain commitments and related proofs**. The canonical code lives in `src/hashwire/hash.py`; `src/hashwire/__init__.py` owns the advertised public imports. Other repositories may have mathematical demonstrations, but must not become an alternative package implementation.

| Owner/path | Responsible for | Never assume |
| --- | --- | --- |
| `src/hashwire/hash.py` | Seed generation, hash chains, digit-position multichains, MDP decomposition, commitments and proof checking | A demonstration is a formally verified secure protocol |
| `src/hashwire/__init__.py` | Public Python symbols and import behavior | An internal helper rename does not affect users |
| `pyproject.toml` | Version, packaging, metadata and the currently dependency-free library | Editing metadata is harmless to downstream imports or PyPI users |
| `README.md` | Public examples, supported construction and usage claims | One example proves collision resistance or safety for every possible input |
| `.github/workflows/python-publish.yml` | **Release-triggered** package publication | Routine PRs should publish or access PyPI secrets |
| [CryptoDetails teaching notebooks](https://github.com/Hugloss/CryptoDetails) | Educational explanation / toy examples of Hashwire and cryptographic math | Authoritative implementation, security audit or dependency runtime |

## Mathematical and cryptographic invariants

1. Use **exact integer arithmetic** for input digits, hash counts, base decomposition and comparisons. The existing implementation contains floating-point digit computations; treat values near powers of 10, very large integers, zero and sign boundaries as high-risk test cases before changing behavior.
2. Seed generation is a cryptographic security boundary. Never substitute `random`, a fixed seed or accidental shared initialization in production code; use a suitable cryptographic source and clearly distinguish intentionally deterministic test fixtures.
3. Commitment generation and verification must be bound to a declared hash function, digest encoding, base, digit position, proof direction and chain length. A digest hash alone is not self-identifying source authority.
4. Invalid input (negative values, zero/empty values outside the documented domain, malformed digest length, wrong encoding, unsupported base, repeated/missing seed, or a proof for a different claim) must **reject or fail clearly**, not silently produce a commitment that looks valid.
5. The verifier must not crash on well-formed-looking *invalid* proofs. In particular, test the **zero-hop / n=0 case** and malformed proof lengths as ordinary negative paths, not only happy-path equality.
6. One hash chain per digit position means positions are **not interchangeable**. Any optimization that reuses work across partitions must preserve digit position and original commitment/proof semantics exactly.
7. Be explicit about the threat model. Hashwire commitments are not automatically digital signatures, an authenticated credential, an encryption scheme, a constant-time side-channel-resistant protocol or a general-purpose zero-knowledge proof.
8. Do not claim performance from a rough SHA operation count; record exact input class, number of digits/positions, hash count, target CPU/runtime and separate generation versus verification costs.
9. If improving MDP, hash-chain construction, or proof direction, first preserve a representative fixed-seed baseline and cross-check the new implementation against an **independent exact oracle** over many small inputs and selected large/boundary cases.
10. Preserve the original public API semantics unless an explicit versioned breaking release and compatibility guidance are approved. Cryptographic silently changed representations can invalidate already published commitments.

## Lightweight dependencies and packaging

The current `pyproject.toml` advertises version `0.0.2` and no runtime dependencies. Keep the core stdlib-only where possible. Do not add PyTorch, pandas, crypto web frameworks, network access, GPU runtimes or a database merely to improve a small hash calculation. Research benchmarking or plotting tools belong in optional dev-only environments, not the published core.

The public PyPI release workflow triggers on **release publication**, not ordinary docs PRs. Never tag a new release, publish to PyPI or change its token secret without explicit user approval and a verified build/release plan. Existing release tags must not be force-updated to conceal a compatibility break.

## Security, sensitive data and public communication

- This is a **public repository**: never include actual private keys, secret seeds from a deployed system, credentials, private identity documents, patient/student data, real provider claims or production proof transcripts.
- Document any real security bug privately when a disclosure path exists. Do not make universal safety or formal-proof claims from a toy notebook or a finite test suite.
- Imported user input must not be evaluated as Python, passed to a shell, written into shared public fixtures or used to select unsafe hash algorithms.
- Security-critical comparisons and branch behavior may carry timing side channels. If an application requires high-grade side-channel resistance, it needs a separately reviewed implementation and threat model; do not assert one from pure Python code.
- Hashes verify particular bytes under an identified algorithm. They do not prove a publisher's rights, a device's authenticity or an unrelated claim.

## Tests and reproducibility

There is currently **no committed full test suite**, so adding correctness tests to accompany an algorithm change is higher priority than a speed optimization. Minimum regression categories:

- Fixed-seed hash chain versus independent SHA-256 oracle for 0, 1, 9, 10 and larger hops.
- Boundary digit counts and bases (powers of ten, values just below/above and very large integers), including rejected invalid domains.
- MDP/commitment reconstruction, digit-position isolation, proof verification and deliberate mutation of a digest/claim.
- Malformed strings, length mismatch, zero-hop behavior and missing/duplicate seeds.
- Public import and example compatibility.

Run new tests locally under an isolated supported Python version; do not require any network or release token to execute them. Label a test result for the exact source revision rather than claiming general cryptographic certification. Keep generated benchmarks small and out of the package source.

For **strictly documentation-only** changes, verify links and the existing public API locally; `[skip ci]` may be used when no executable source, test, packaging, metadata or publish-workflow behavior changed. A skipped job is not a passing test.

## Pull request completion

- Are any proof-meaning, hash, digit/base or encoding changes explicitly versioned and independently validated?
- Were boundary/negative cases tested, including no crashes on invalid proofs?
- Did the public Python API, package metadata, generated commitments and README examples remain consistent?
- Is the change free of confidential artifacts, new unreviewed dependencies and unauthorized publishing actions?
- Were test evidence, exact version and all unverified properties stated plainly?
