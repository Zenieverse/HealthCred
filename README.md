# HealthCred
HealthCred — Privacy-First Health Credentials on Polkadot. HealthCred empowers patients to own and selectively share their medical data — securely, privately, and verifiably — using the Polkadot SDK, Substrate framework, and zero-knowledge proofs. Clinics issue verifiable credentials (like vaccination, lab results, or fitness data). Users store encrypted proofs in their wallets and disclose them only when necessary — e.g., to insurers or employers — without revealing sensitive data.

Vision statement:
“Return control of health data to the user — not the servers.”

⚙️ 2. Core Features

Feature	Description	Tech Stack
🩺 Verifiable Health Credentials	Clinics issue digitally signed credentials stored as on-chain hashes.	Substrate Pallet (custom module for credential registry)
🔒 Zero-Knowledge Disclosure	Users prove credential validity (e.g., “I’m vaccinated”) without showing data.	zk-SNARKs (via arkworks-rs), Polkadot.js frontend
🧩 Secure Storage	Encrypted credential data stored off-chain (IPFS)	IPFS API, Rust IPFS client
🌐 Cross-Chain Proof Interop	Credential proofs portable across Polkadot parachains	XCM integration demo
👤 User-Friendly Wallet	Simple health wallet app with one-click verification UX	Polkadot.js + React + TypeScript
🧪 Clinic Dashboard	Issue, revoke, and verify credentials from an easy web panel	Rust backend (Actix) + Wasm UI

🛠️ 3. Tech Stack Overview

Layer	Tools
Chain Layer	Polkadot SDK / Substrate node template, custom pallet for credential anchors
Off-chain Storage	IPFS (encrypted data blobs)
Proofs	arkworks-rs (Rust zk-SNARKs lib)
Frontend	React + Polkadot.js API
Backend	Rust (Actix Web) for API + proof generation
Deployment	Polkadot Cloud (demo network), optional Docker container for local testing

🧩 4. How It Works (Flow)

Clinic Registration: clinic signs up → gets verified issuer key.
Issue Credential: clinic submits credential_type, hash(data) to on-chain pallet → stored as a verifiable anchor.
User Receives Encrypted Credential: stored in IPFS + wallet metadata.
Selective Disclosure: when verification is needed (e.g., employer requests proof), user’s wallet generates a zk-proof → sends proof only (not data).
Verifier Validates: proof verified on-chain → confirms authenticity without viewing health details.
