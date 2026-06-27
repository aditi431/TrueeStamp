# TrueStamp - Web3 Document Verification Platform

TrueStamp is an enterprise-grade, Web3-native document issuance and verification platform built on the **Polygon Amoy** blockchain network and **Lighthouse** decentralized storage (IPFS). It allows authorized institutions to issue cryptographic, tamper-proof credentials and empowers users/verifiers to securely share, verify, and recover digital documents with absolute cryptographic certainty.

## Key Features

- **Decentralized Cryptographic Proofs**: Leverage Ethereum-standard `keccak256` hashing and permanent blockchain anchors to verify document integrity.
- **Fine-Grained Privacy & Access Control**: Document owners can grant or revoke specific verifiers' viewing permissions directly via smart contracts.
- **Deconstructible Credentials (IPFS)**: Documents and metadata are uploaded securely using the **Lighthouse SDK** to guarantee immutable decentralized storage.
- **Institutional Role-Based Security**: Access-control-restricted issuance prevents unauthorized actors from issuing forged credentials.
- **Social Account Recovery (Nominee System)**: In case of wallet key loss, users can pre-configure a nominee who can safely recover and transfer document ownership.
- **Stunning Immersive Visuals**: Crafted with a premium Glassmorphic, dark-themed dashboard using Three.js/React Three Fiber 3D simulations and Framer Motion micro-animations.

---

## Tech Stack

- **Framework**: [Next.js 15 (App Router)](https://nextjs.org/) & [React 19](https://react.dev/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) (Vanilla CSS Variables configuration with sleek futuristic radial gradients and glassmorphism)
- **Decentralized Storage**: [Lighthouse SDK](https://www.lighthouse.storage/) (IPFS pinning with persistent deal IDs)
- **Blockchain Connectivity**: [Wagmi v2](https://wagmi.sh/), [Viem](https://viem.sh/), & [RainbowKit v2](https://www.rainbowkit.com/)
- **Smart Contract Toolkit**: [Hardhat](https://hardhat.org/) (TypeScript configuration)
- **Smart Contracts**: [Solidity 0.8.20](https://soliditylang.org/) with [OpenZeppelin AccessControl](https://openzeppelin.com/contracts/)
- **Indexed Queries**: [The Graph](https://thegraph.com/) (Custom Subgraph configuration for fast historic event queries)
- **Animations**: [Three.js](https://threejs.org/) ([React Three Fiber](https://r3f.docs.pmnd.rs/)), [Framer Motion](https://www.framer.com/motion/), & [Lucide React](https://lucide.dev/)

---

## Prerequisites

Before setting up TrueStamp, ensure you have the following installed:

- **Node.js** 20.x or higher
- **pnpm** (recommended), **npm**, or **yarn**
- **MetaMask** or any ERC-20 compatible Web3 wallet extension loaded with **Polygon Amoy Testnet POL**
- A **Lighthouse API Key** for uploading documents to decentralized storage.

---

## Getting Started

Follow these step-by-step instructions to get your local development environment up and running.

### 1. Clone the Repository

```bash
git clone https://github.com/ElonCoding/TrueStamp.git
cd TrueStamp
```

### 2. Install Project Dependencies

Install the frontend and local tooling dependencies:

```bash
npm install
```

*(Optional)* Install the Subgraph environment dependencies if you plan to run a local graph node or deploy the subgraph:

```bash
cd subgraph
npm install
cd ..
```

### 3. Environment Setup

Copy the example environment template to create a local `.env` configuration file:

```bash
cp .env.example .env
```

Configure your `.env` with the following variables:

```env
NEXT_PUBLIC_CONTRACT_ADDRESS=0x9092c1ebaDfb7e81cfc8911E1FbBFEb672e8444e
NEXT_PUBLIC_LIGHTHOUSE_API_KEY=your_lighthouse_api_key_here
NEXT_PUBLIC_POLYGON_AMOY_RPC_URL=https://rpc-amoy.polygon.technology/
PRIVATE_KEY=your_private_wallet_signing_key_here
```

### 4. Compile and Deploy Smart Contracts

TrueStamp uses Hardhat for local smart contract compilation and deployment.

**Compile contracts:**
```bash
npx hardhat compile
```

**Deploy contracts to Polygon Amoy Testnet:**
```bash
npx hardhat run scripts/deploy.ts --network amoy
```
Make sure your deployer account has enough testnet POL! Once deployed, update the `NEXT_PUBLIC_CONTRACT_ADDRESS` variable in your `.env` file with the newly generated contract address.

### 5. Start the Development Server

Start the Next.js development server:

```bash
npm run dev
```

Open [http://localhost:3001](http://localhost:3001) in your browser to view the application.

---

## Architecture Overview

### Project Directory Structure

```
├── contracts/               # Solidity Smart Contracts (TrueStamp.sol & TrueStampAmoy.sol)
├── scripts/                 # Hardhat deployment & administration scripts (deploy.ts, grantRole.ts)
├── subgraph/                # Graph Node mapping config & schema definitions for indexing
├── public/                  # Public static assets, textures & fallback icons
├── src/
│   ├── app/                 # Next.js 15 App Router pages & styles
│   │   ├── dashboard/       # Main user & role portal landing
│   │   ├── organiser/       # Institution control panel (Document Issuance)
│   │   ├── user/            # Client credentials view & recovery settings
│   │   ├── globals.css      # Core Design System, glassmorphism, grid mask & glow effects
│   │   └── page.tsx         # Welcome page loading Hero, Stats, Workflow, and Features
│   ├── blockchain/          # Web3 decentralized services (LighthouseService.ts)
│   ├── components/          # Reusable React components (BlockchainCube, ConnectWalletButton, ProtectedRoute, etc.)
│   ├── contracts/           # Deployed ABI and contract configs for ethers.js interface
│   ├── hooks/               # Custom Wagmi hooks for smart contracts (useContract.ts, useSubgraph.ts)
│   └── lib/                 # Core helper functions and local types
├── hardhat.config.ts        # Hardhat networks and solidity compiler parameters
└── next.config.ts           # Next.js compilation rules and React 19 support
```

### Core Cryptographic Workflows

#### 1. Document Issuance
```
[Issuer Portal (Organiser)] ──> [Upload Document to IPFS (Lighthouse SDK)] ──> [Returns CID]
                                                                                  │
[Writes Transaction to Polygon Amoy] <── [Computes SHA256 of Document & Metadata] <┘
```

1. **Upload**: The issuing institution uploads a document file to IPFS through Lighthouse.
2. **Metadata Generation**: The system builds a standard metadata payload (e.g., student name, grade, date) and uploads it as a second JSON payload on IPFS.
3. **Smart Contract Call**: The issuer triggers the `issueDocument` (or `bulkUpload`) method on `TrueStampAmoy` contract specifying the recipient's wallet address, the file's IPFS CID, and the document hash.
4. **On-Chain Anchor**: A unique `docId` is generated using a cryptographically secure hash (`keccak256`) of the parameters and persists on-chain.

#### 2. Access Control & Verification
```
[Verifier Portal] ──> [Query Smart Contract: verifyDocument(docId)]
                             │
                             ├─> [Access Granted?] ──> [Decrypt/Display metadata from IPFS CID]
                             └─> [Access Denied?]  ──> [Display Minimal Details (Issuer, Timestamp)]
```

- If a document is queryable, the verification portal reads the smart contract state.
- **Privacy Check**: `verifyDocument` checks if the calling address matches the owner, issuer, or has been explicitly authorized via `grantAccess(docId, verifierAddress)`.
- If allowed, the verifier gets full metadata access; otherwise, the portal returns only secure minimal parameters (such as the stamp timestamp and issuer validity).

---

## Environment Variables Reference

| Variable | Description | Requirement | How to Get |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_CONTRACT_ADDRESS` | Address of the deployed `TrueStampAmoy` contract | **Required** | Generated during contract deployment. |
| `NEXT_PUBLIC_LIGHTHOUSE_API_KEY` | Authentication key to interact with Lighthouse storage | **Required** | Sign up and generate one at [Lighthouse Files](https://files.lighthouse.storage/). |
| `NEXT_PUBLIC_POLYGON_AMOY_RPC_URL` | Public RPC gateway URL for Polygon Amoy network | Optional | Defaults to standard Polygon Amoy RPC url. |
| `PRIVATE_KEY` | Raw hex string of your deployer wallet private key | **Required for Deploying** | Export private key from MetaMask or other Web3 wallets. |

---

## Available Scripts

The following package manager scripts are defined in the workspace:

| Script | Command | Description |
| :--- | :--- | :--- |
| `npm run dev` | `next dev -p 3001` | Runs the Next.js development server on port 3001. |
| `npm run build` | `next build` | Compiles the Next.js application for production build. |
| `npm run start` | `next start` | Runs the production-built application. |
| `npm run lint` | `eslint` | Invokes ESLint to analyze static codebase health. |
| `npx hardhat compile` | `hardhat compile` | Compiles the Solidity smart contracts inside `/contracts`. |
| `npx hardhat run [path]` | `hardhat run [path]` | Executes custom scripts (e.g. scripts/deploy.ts). |

---

## Troubleshooting

### 1. Metamask/Wallet RPC Provider Connection Error
* **Error**: `No ethereum provider found` or failure to trigger wallet popups.
* **Solution**: Ensure your wallet extension is unlocked and configured to target the **Polygon Amoy Testnet** (Chain ID: `80002`). If you are running out of test tokens, visit the [Polygon Faucet](https://faucet.polygon.technology/) to claim POL.

### 2. Lighthouse File Upload Fails
* **Error**: `Lighthouse API Key is missing. Please add NEXT_PUBLIC_LIGHTHOUSE_API_KEY to your .env file.`
* **Solution**: Check that your `.env` file exists in the root of the project (not inside `src/`) and that your key is correctly copied without quotation marks.

### 3. Smart Contract "AccessControlUnauthorizedAccount" Exception
* **Error**: Issuance or bulk upload fails when clicking "Issue Document".
* **Solution**: Only accounts holding the `INSTITUTION_ROLE` can issue credentials. Ensure the wallet connected to the dApp has been granted the role via `addInstitution(address)` by the contract administrator.

### 4. Hardhat Compilation Failing Due to Dependency Imports
* **Error**: `ParserError: Source "@openzeppelin/contracts/access/AccessControl.sol" not found.`
* **Solution**: Re-run `npm install` in the root folder to ensure your local `node_modules` holds the required `@openzeppelin/contracts` package.

---

## License

This project is licensed under the ISC License. See the [LICENSE](file:///d:/Truestamp/LICENSE) file for details.
#   T r u e e S t a m p  
 