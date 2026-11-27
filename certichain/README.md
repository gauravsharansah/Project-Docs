**Overview** · [Architecture](ARCHITECTURE.md)

# CertiChain

Tamper-evident certificate issuance and verification on Ethereum. A certificate's SHA-256 fingerprint is recorded on-chain and the file is stored on IPFS, so anyone holding a certificate can check that it was issued and has not been changed.

**Event:** KU HackFest 2025 (team project)<br>
**Team:** CipherSquad<br>
**Source:** private<br>
**Live demo:** not deployed publicly<br>
**Slides:** [View presentation (PDF)](CertiChain-Presentation.pdf)

## Features

| Feature | Description |
|---|---|
| Issuance | The issuer registers a certificate's SHA-256 hash on-chain |
| Decentralized storage | Certificate files are stored on IPFS through Pinata |
| Verification by upload | Upload the PDF to check it against the on-chain record |
| Verification by QR | Scan the certificate's QR code for an immediate check |
| Revocation | Only the issuer can revoke a certificate |

## Screenshots

| Issue | Verify |
|---|---|
| ![Issue a certificate from a PDF](assets/issue-screen.png) | ![Verify a certificate by uploading the PDF or scanning its QR code](assets/verify-screen.png) |
| **Revoke** | |
| ![Revoke a certificate](assets/revoke-screen.png) | |

## Technology

| Layer | Components |
|---|---|
| Smart contract | Solidity |
| Chain access | Ethers.js |
| Development chain | Ganache |
| Storage | IPFS (Pinata) |
| Application | React, Node.js |

## My contribution

- Wrote the **Solidity smart contract**
- Built the **QR code verification pipeline**

## Team

**CipherSquad**, KU HackFest 2025

- Manu Sharan Kumar
- **Gaurav Sharan Kumar**
- Pratik Shrestha
- Sunil Rai
