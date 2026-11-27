[Overview](README.md) · **Architecture**

# CertiChain: Architecture

## System overview

```mermaid
flowchart LR
    I["Issuer"]
    V["Verifier"]
    APP["React and Node.js application"]
    IPFS[("IPFS via Pinata<br/>certificate files")]
    SC["Solidity smart contract<br/>hashes and revocation status"]

    I --> APP
    V --> APP
    APP -->|store file| IPFS
    APP <-->|Ethers.js| SC
```

## Issuing a certificate

```mermaid
flowchart LR
    F["Certificate file"] --> H["SHA-256 hash"]
    F --> P["Store file on IPFS"]
    H --> C["Record hash on-chain"]
    C --> Q["QR code for verification"]
```

## Verifying a certificate

```mermaid
flowchart TD
    A["Upload the PDF or scan its QR code"] --> B["Identify the certificate"]
    B --> C{"Recorded on-chain?"}
    C -- No --> X["Not verified"]
    C -- Yes --> D{"Revoked by the issuer?"}
    D -- Yes --> R["Revoked"]
    D -- No --> OK["Verified"]
```
