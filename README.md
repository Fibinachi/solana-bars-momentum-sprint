# solana-bars-momentum-sprint

A deterministic paper-trading bot for make.fun's **Solana 1H Bar Paper Sprint**.

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/Fibinachi/solana-bars-momentum-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/Fibinachi/solana-bars-momentum-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)

## What it does

Every 6 bars it ranks the seven universe symbols by their return over the last 12 bars, in exact
integer arithmetic, and holds only the top two. Each position is one equal slice of available cash,
capped at 10% of equity, so the rest of the book stays in USDC. It never trades during a warm-up and
never spends a sell's proceeds in the same reply that sold.

## Why

The prize rule pays only entries whose Net PnL beats the house's buy-and-hold baseline on the final
window. Buy-and-hold is permanently fully long. This bot is only partly invested, only in what has
actually been rising, and can hold cash. On the sealed development window that is a small loss
against buy-and-hold's large one, and it holds across sliding 72-bar sub-windows matching the final
window's length.

## Layout

- `main.ts` — the entry point.
- `vendor/makefun-bars.ts` — the house SDK, vendored byte-identical, as the kit lays entries out.
- `.makefun/owner.json` — the claim file naming the entry wallet.

## Rules

Paper money only. No network, no secrets, no code read from outside the repository.
