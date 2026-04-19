# SecureVault Smart Contract

## Overview
This is a beginner-level Solidity project focused on access control and secure fund management.

## What I Practiced
- Owner-based authorization
- Using constructor to assign owner
- Writing modifiers (onlyOwner)
- Restricting access to sensitive functions

## Features
- Deposit Ether into the contract
- Only owner can withdraw funds
- Basic access control implementation

## Security Notes
During this project, I analyzed:

### 1. Access Control Risk
- Hazard: Missing ownership restriction
- Risk: Unauthorized users can withdraw funds
- Impact: Loss of contract balance
- Mitigation: Use onlyOwner modifier and require check

## Purpose
The goal of this project is to understand access control mechanisms in smart contracts and identify related security risks.
