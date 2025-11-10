# HealthCred
HealthCred — Privacy-First Health Credentials on Polkadot. HealthCred empowers patients to own and selectively share their medical data — securely, privately, and verifiably — using the Polkadot SDK, Substrate framework, and zero-knowledge proofs. Clinics issue verifiable credentials (like vaccination, lab results, or fitness data). Users store encrypted proofs in their wallets and disclose them only when necessary — e.g., to insurers or employers — without revealing sensitive data.

https://gemini.google.com/share/3f5c6ecfff45

Project Overview and Objectives
Overview:
HealthCred is a Web3 application that enables users to receive, store, and selectively share verifiable health credentials in a privacy-preserving manner. Leveraging Polkadot’s Substrate blockchain and zero-knowledge proofs (zk-SNARKs), HealthCred ensures sensitive health data remains private while still allowing verifiable proof of health status (e.g., vaccinations, test results).
Objectives:
User-Centric Privacy: Allow users to control and share health credentials without exposing sensitive data.
Blockchain Verification: Anchor credentials on a Substrate blockchain for trustless verification.
Zero-Knowledge Proofs: Enable users to generate proofs that verify their credentials without revealing underlying data.
Seamless UX: Provide an intuitive, interactive, and visually guided interface for both patients and issuers.
Interoperability: Support Polkadot-compatible wallets and future integration with other Parachain services.
Instructions for Setup and Usage
1. Backend (Rust)
cd backend
cargo build --release
./target/release/healthcred-backend
Runs a REST API for credential issuance and proof handling.
Exposes endpoints:
/issue – Issue a new credential.
/generate_proof – Returns a zk proof (demo).
2. Frontend (React + snarkjs)
cd frontend
npm install
npm run run-proof-demo   # Generate JS zk proof demo
npm run start            # Launch frontend interface
Dashboard shows credentials, statuses, and proof generation.
Allows users to click “Generate Proof” to simulate privacy-preserving verification.
3. Substrate Node (Credential Registry)
./scripts/build_substrate_node.sh
docker run -p 9944:9944 healthcred-substrate-node:latest
Runs the blockchain node for anchoring and tracking credential lifecycle.
Supports issuing, verifying, and revoking credentials via the pallet.
4. GitHub Automation
./scripts/git_push.sh origin main
Automates staging, committing, and pushing code to the remote repository.
Integrated CI/CD builds backend, frontend, and Substrate node Docker images.
Dependencies and Technologies Used
Backend:
Rust (latest stable version)
Actix-web (HTTP server)
serde / serde_json (JSON serialization)
Docker (containerization)
Frontend:
React.js
snarkjs (zero-knowledge proof generation)
Node.js + npm
CSS / Tailwind (or modern styling framework)
Blockchain:
Substrate Node Template
Custom pallet: credential_registry
Dockerized Substrate node
Other Tools:
IPFS (for encrypted storage of credential metadata)
GitHub Actions (CI/CD)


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
