# PraeX Project

## Overview

This project implements a tiered NFT presale system backed by a custom ERC‑20 utility token. Buyers can purchase NFTs in three tiers—**BRONZE**, **SILVER** and **GOLD**—paying in ether. Later, they can redeem their NFT for a discounted amount of the project’s ERC‑20 token (symbol **PXT**) during a token sale window. The goal is to provide a fair, limited presale with incentives for early supporters.

## Smart Contracts

### PraeX Token (PXT)

- **ERC‑20 utility token** used for NFT redemption.
- **Mintable & burnable** by the contract owner.
- Deploy with an initial supply; additional tokens can be minted as needed.
- Follows OpenZeppelin’s `ERC20` implementation.

### TieredPresale NFT

- **ERC‑721 contract** with enumerable extension.
- Supports **three tiers** with configurable price, supply cap, discount and minting window.
- Allows **one NFT per wallet** (adjustable if needed).
- Tracks tier for each token ID and redemption status.
- Includes functions to **mint NFTs**, **redeem NFTs for PXT tokens**, **start/stop the token sale**, **deposit redemption tokens**, and **withdraw collected ether**.

## How It Works

1. **Deployment**
   - Deploy the `PraeXToken` contract (or any ERC‑20 token you choose).
   - Deploy `TieredPresale`, passing the NFT name, symbol, base URI for the BRONZE tier, and the token address.

2. **Configure the Tiers**
   - For each tier (BRONZE, SILVER, GOLD), set:
     - Price in ether to mint.
     - Maximum supply.
     - Discount percentage for token redemption.
     - Start and end time for minting.
   - Optionally, set distinct base URIs for SILVER and GOLD NFTs.

3. **Fund the Token Sale**
   - Approve the `TieredPresale` contract to spend your PXT tokens.
   - Call `depositTokens(amount)` to deposit the tokens that will be distributed when users redeem their NFTs.

4. **Start the Token Sale**
   - Call `startTokenSale(tokenPrice, saleDuration, claimDeadline)`.
   - `tokenPrice` is the price in ether per PXT token before discounts.
   - `saleDuration` defines how long users can redeem their NFTs.
   - `claimDeadline` sets a final deadline to claim tokens (usually after the sale ends).

5. **User Flow**
   - Users mint a NFT of the desired tier during its sale window by paying the specified ether price.
   - Once the token sale is active, users redeem their NFT to receive PXT tokens at a discounted rate. The NFT is burned upon redemption.

6. **Withdrawal**
   - The owner can withdraw the ether collected from NFT sales at any time.
   - Any remaining PXT tokens can also be withdrawn after the sale ends.

## 🚀 Usage

To compile and run the tests with Foundry:
```shell
forge build
forge test
```

