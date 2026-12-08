# Real Estate Tokenize

**Fractional real estate ownership on TRON — TRC-1155 property shares, an on-chain TRX escrow marketplace, a zero-config SQLite + SSE backend, and a TronLink React dApp.**

[![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636?style=flat-square&logo=solidity)](contracts/contracts/PropertyToken.sol)
[![TRON](https://img.shields.io/badge/TRON-TRC--1155-FF060A?style=flat-square)](contracts/tronbox.js)
[![Node.js](https://img.shields.io/badge/Backend-Express%20%2B%20node%3Asqlite-339933?style=flat-square&logo=node.js)](backend/package.json)
[![React](https://img.shields.io/badge/Frontend-React%2018%20%2B%20TronWeb-61DAFB?style=flat-square&logo=react)](frontend/package.json)
[![GitHub stars](https://img.shields.io/github/stars/Osaka-Research/real-estate-tokenize?style=flat-square)](https://github.com/Osaka-Research/real-estate-tokenize/stargazers)

[Quick Start](#quick-start) · [How It Works](#how-it-works) · [Features](#features) · [Configuration & API](#configuration--api-reference) · [Production Gaps](#production-readiness)

```mermaid
flowchart LR
    Custodian["SPV / Custodian Wallet"] -->|1. issueProperty| PT["PropertyToken.sol (TRC-1155)"]
    Custodian -->|2. setApprovalForAll + listShares| MP["Marketplace.sol (TRX Escrow)"]
    Admin["Admin / Importer"] -->|POST /api/properties + PATCH activate| API["Express API + SQLite (:4000)"]
    PT -.->|"uri() -> /{id}/metadata.json"| API
    Buyer["Investor (TronLink)"] -->|Browse & Live SSE Feed| UI["React + Vite dApp (:5173)"]
    UI -->|GET /api/properties + /api/feed/stream| API
    Buyer -->|3. buyShares + exact TRX| MP
    MP -->|Transfers TRC-1155 shares| Buyer
    MP -->|Forwards TRX payout| Custodian
```

---

## Why This Exists

Tokenizing multiple properties usually means deploying a separate token contract per building, maintaining external database infrastructure, and polling RPC nodes for UI updates. **Real Estate Tokenize** keeps the entire stack minimal and self-contained:

| Aspect | Real Estate Tokenize | Typical Tokenization Stack |
| --- | --- | --- |
| **Token Standard** | Single `PropertyToken` (TRC-1155) — one `propertyId` per deed | Separate TRC-20/ERC-20 contract deployed per property |
| **Settlement** | `Marketplace.sol` holds shares in escrow; `buyShares` pays seller directly in TRX | Custodial off-chain order book or multi-hop router |
| **Metadata & Storage** | Built-in `node:sqlite` + Express (`:4000`), zero external DB server | Postgres/MongoDB + separate IPFS pinning service |
| **Live Activity** | Server-Sent Events (`/api/feed/stream` + `/api/feed/recent`) | Client-side interval polling |
| **Wallet Integration** | Direct TronLink injection via `tronweb` (`v6.0.0`) | Multi-adapter wallet SDK boilerplate |

---

## Features

- **Multi-property TRC-1155 issuance (`PropertyToken.sol`)**: Mints each property's full `totalShares` supply to an SPV `custodian` address under an incrementing `propertyId`, storing `metadataURI`, `pricePerShare` (in SUN), and `active` state on-chain.
- **Non-custodial TRX escrow (`Marketplace.sol`)**: Uses `ERC1155Holder` and `ReentrancyGuard` so sellers escrow shares with `listShares`, cancel anytime via `unlistShares`, and receive exact `amount * pricePerShare` TRX directly when buyers call `buyShares`.
- **Zero-dependency SQLite + SSE backend (`backend/`)**: Serves TRC-1155 metadata JSON (`GET /api/properties/:id/metadata.json`), manages draft-to-active property state, stores SHA-256 hashed document IDs (`POST /api/kyc`), and streams real-time buy/listing events over SSE.
- **TronLink investor UI (`frontend/`)**: React 18 + Vite app (`:5173`) with TronLink wallet connect, live activity ticker, property cards with fill progress, and an interactive `BuyModal` calculating exact SUN/TRX totals.
- **Optional Zillow listing ingestion (`scraper/`)**: Uses non-headless `puppeteer-core` on Xvfb with randomized delays, stops cleanly if a bot wall is detected (no CAPTCHA bypass), and feeds `backend/src/import-scraped.js` (`npm run import:scraped`) to stage pending drafts in SQLite.

---

## Quick Start

**Prerequisites:** Node.js `>= 22.5` (required for the built-in `node:sqlite` module), npm, and the [TronLink](https://www.tronlink.org/) browser extension or mobile in-app browser for signing transactions.

### 1. Compile & Deploy Smart Contracts (Shasta or Nile Testnet)

```bash
git clone https://github.com/Osaka-Research/real-estate-tokenize.git
cd real-estate-tokenize/contracts
npm install
npm run compile
PRIVATE_KEY_SHASTA=<your_shasta_private_key> npm run migrate:shasta
```

> Use `PRIVATE_KEY_NILE=<key> npm run migrate:nile` to deploy to Nile testnet instead. Copy the deployed `PropertyToken` and `Marketplace` contract addresses from the TronBox output.

### 2. Start the Backend API

```bash
cd ../backend
npm install
node src/seed.js   # optional: populate 4 sample properties into SQLite
npm run dev        # starts Express on http://localhost:4000
```

Verify the server is running:

```bash
curl http://localhost:4000/api/health
# Expected output: {"ok":true}
```

### 3. Configure & Launch the Frontend

```bash
cd ../frontend
npm install
cp .env.example .env
# Edit .env and set VITE_PROPERTY_TOKEN_ADDRESS and VITE_MARKETPLACE_ADDRESS
npm run dev        # starts Vite on http://localhost:5173
```

Open `http://localhost:5173` in a browser with TronLink unlocked on the matching TRON network (Shasta/Nile).

---

## How It Works

### End-to-End Tokenization Flow

1. **Create a property draft**: Admin submits off-chain details (`title`, `address`, `valuation_usd`, `total_shares`, `price_per_share_sun`, `custodian_address`) via `POST /api/properties` (`status` starts as `pending`).
2. **Issue shares on-chain**: Contract owner calls `PropertyToken.issueProperty(metadataURI, totalShares, pricePerShare, custodian)`, minting the entire fractional supply to `custodian`.
3. **Activate off-chain listing**: Admin links the emitted on-chain ID back to the backend via `PATCH /api/properties/:id/activate` with `{ "chain_property_id": <id> }`, setting `status` to `active`.
4. **Escrow shares for sale**: Custodian approves the marketplace with `PropertyToken.setApprovalForAll(marketplaceAddress, true)` and calls `Marketplace.listShares(propertyId, amount, pricePerShare)`.
5. **Buy fractional shares**: Buyers connect TronLink in the frontend, choose a share amount in `BuyModal`, and execute `Marketplace.buyShares(propertyId, seller, amount)` with `callValue = amount * pricePerShare` (in SUN). Shares transfer to the buyer and TRX pays the seller in the same transaction.
6. **Submit KYC (stub)**: Investors can submit wallet KYC data to `POST /api/kyc` (which hashes `doc_id` with SHA-256 before storing). See [Production Readiness](#production-readiness) regarding enforcement.

### Repository Layout

```text
real-estate-tokenize/
├── contracts/
│   ├── contracts/
│   │   ├── PropertyToken.sol      # TRC-1155 property registry & share minting
│   │   └── Marketplace.sol        # Escrow listings & direct TRX settlement
│   ├── migrations/1_deploy.js     # Deploys PropertyToken then Marketplace
│   └── tronbox.js                 # Shasta, Nile, and Mainnet configs (solc 0.8.20)
├── backend/
│   └── src/
│       ├── index.js               # Express server (:4000) & route mounting
│       ├── db/db.js               # node:sqlite schema (properties, activity, kyc_submissions)
│       ├── routes/                # properties.js, kyc.js, feed.js
│       ├── seed.js                # Seeds 4 sample properties
│       ├── import-scraped.js      # Imports scraper/output/*-latest.json as pending drafts
│       └── simulator.js           # Activity/listing tick generator (available for demo feeds)
├── frontend/
│   └── src/
│       ├── App.jsx                # Property grid, SSE feed listener, TronLink connect
│       ├── tron.js                # TronLink + TronWeb contract helpers
│       └── components/            # PropertyCard, BuyModal, LiveTicker, ActivityFeed
└── scraper/
    ├── zillow.js                  # Chromium + Xvfb Zillow listing extractor (bot-wall aware)
    ├── run-cycle.sh               # Iterates locations.txt with randomized delays
    └── run-loop.sh                # Periodic scheduler wrapper
```

---

## Configuration & API Reference

### Environment Variables

| Variable | Component | Default | Description |
| --- | --- | --- | --- |
| `PRIVATE_KEY_SHASTA` | `contracts` | `—` | Private key for `npm run migrate:shasta` |
| `PRIVATE_KEY_NILE` | `contracts` | `—` | Private key for `npm run migrate:nile` |
| `PRIVATE_KEY_MAINNET` | `contracts` | `—` | Private key for TronBox `mainnet` migrations |
| `PORT` | `backend` | `4000` | Express HTTP + SSE listening port |
| `VITE_API_BASE` | `frontend` | `http://localhost:4000/api` | Backend base URL used by React `fetch` and `EventSource` |
| `VITE_PROPERTY_TOKEN_ADDRESS` | `frontend` | `""` | Deployed `PropertyToken` TRON contract address |
| `VITE_MARKETPLACE_ADDRESS` | `frontend` | `""` | Deployed `Marketplace` TRON contract address |
| `CHROMIUM_PATH` | `scraper` | `/data/data/com.termux/files/usr/bin/chromium-browser` | Chromium binary path for `puppeteer-core` |
| `DISPLAY` | `scraper` | `:99` | X11/Xvfb display used by `zillow.js` |
| `MIN_DELAY_SECONDS` / `MAX_DELAY_SECONDS` | `scraper` | `45` / `150` | Delay range between locations in `run-cycle.sh` |
| `CYCLE_HOURS` | `scraper` | `6` | Sleep interval between full scraper cycles in `run-loop.sh` |

### Backend Endpoints

| Method & Path | Description |
| --- | --- |
| `GET /api/health` | Health check returning `{"ok":true}` |
| `GET /api/properties` | Lists all properties ordered by `created_at DESC` with `percent_filled` |
| `GET /api/properties/:id` | Fetches a property by internal SQLite `id` or `chain_property_id` |
| `POST /api/properties` | Creates a `pending` property draft (Zod-validated JSON body) |
| `PATCH /api/properties/:id/activate` | Links `chain_property_id` and marks status as `active` |
| `GET /api/properties/:id/metadata.json` | Serves TRC-1155 metadata JSON (`name`, `description`, `image`, `properties`) |
| `POST /api/kyc` | Upserts a `pending` KYC submission (`doc_id` is SHA-256 hashed) |
| `GET /api/kyc/:wallet` | Returns KYC status (`pending`, `approved`, `rejected`, or `none`) |
| `PATCH /api/kyc/:wallet/review` | Updates KYC status to `approved` or `rejected` |
| `GET /api/feed/recent?limit=40` | Returns recent activity rows (max `200`) joined with property titles |
| `GET /api/feed/stream` | Server-Sent Events stream broadcasting `buy`, `sold_out`, and `new_listing` events |

### Smart Contract Interface

- **`PropertyToken.sol`** (`contracts/contracts/PropertyToken.sol`)
  - `issueProperty(metadataURI, totalShares, pricePerShare, custodian)` (`onlyOwner`) — mints `totalShares` to `custodian` and emits `PropertyListed`.
  - `deactivateProperty(propertyId)` (`onlyOwner`) — sets `active = false` and emits `PropertyDeactivated`.
  - `uri(propertyId)` / `isActive(propertyId)` / `totalProperties()` — view helpers.
- **`Marketplace.sol`** (`contracts/contracts/Marketplace.sol`)
  - `listShares(propertyId, amount, pricePerShare)` — transfers `amount` shares into escrow (requires prior `setApprovalForAll`).
  - `unlistShares(propertyId)` — cancels listing and returns escrowed shares to `msg.sender`.
  - `buyShares(propertyId, seller, amount)` (`payable`) — verifies `msg.value == amount * pricePerShare`, transfers shares to buyer, and sends TRX to `seller`.
  - `getListing(propertyId, seller)` — returns `(amount, pricePerShare)`.

---

## Production Readiness

This repository is an MVP / reference implementation and is **not production-ready** for real funds without the following additions:

- **Enforce KYC on-chain or in middleware**: `POST /api/kyc` is currently a stub and does not gate `Marketplace.buyShares`. Add an on-chain allowlist or signed permit check before mainnet.
- **Protect admin endpoints**: `POST /api/properties`, `PATCH /api/properties/:id/activate`, and `PATCH /api/kyc/:wallet/review` currently have no authentication middleware.
- **Add contract tests**: Populate `contracts/test/` and run `npm test` (`tronbox test`) before deploying to mainnet.
- **Legal SPV structure**: Smart contracts alone do not transfer legal deed ownership; a licensed SPV/custodian agreement is required off-chain.

---

If you found this architecture useful for building on TRON, consider giving the repo a star so others can discover it.
