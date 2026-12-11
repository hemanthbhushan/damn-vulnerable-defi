# Unstoppable

**Spoiler warning:** this note is about the Unstoppable challenge solution.

## Goal

Pause the vault and transfer ownership to the deployer.

## What I checked

- Paused the vault
- Transferred ownership to the deployer

## Wrong turns

- First the `execute` function caught my attention. I was checking whether `delegatecall` was used to execute the function.
- Next I checked each validation in the flash loan function.
- The amount validation was failing because the amount was 0.
- The asset validation was failing because the asset was not the same as the token.

## What broke the check

`balanceBefore` was not the same as `totalSupply`.

I thought that since `totalAssets` uses the balance check, sending the asset to the contract would create an imbalance between `totalAssets` and `totalSupply`.

On the first deposit, equal shares are minted to the user, so sending the asset straight to the contract is what creates that imbalance between `totalAssets` and `totalSupply`.
