# Uniswap V2 Interaction Scripts

This project contains TypeScript scripts for interacting with Uniswap V2 router on Ethereum mainnet using Hardhat.

## Overview

The project demonstrates three core DeFi operations:
- **Token Swapping**: Exchange tokens at market rates
- **Liquidity Provision**: Add tokens to liquidity pools

## Scripts

### 1. `swapExactTokensForTokens.ts`
Swaps a fixed amount of input tokens for output tokens.
- Swaps 1,000 USDC for DAI
- Uses minimum output amount of 1 DAI (slippage protection)

### 2. `swapTokensForExactTokens.ts`  
Swaps tokens to receive an exact amount of output tokens.
- Receives exactly 2,000 USDC for DAI
- Maximum input of 2,100 DAI (slippage protection)

### 3. `addLiquidity.ts`
Adds liquidity to the USDC/DAI pool.
- Provides 471,000 USDC and 471,000 DAI
- Receives LP tokens in return

## Token Addresses (Mainnet)
- **USDC**: `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`
- **DAI**: `0x6B175474E89094C44Da98b954EedeAC495271d0F`
- **Uniswap V2 Router**: `0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D`

## Technical Details

- Uses account impersonation for testing with a whale address
- All scripts include balance checking before/after operations
- 10-minute deadline for all transactions
- Proper token approvals before operations