# Contract Specifications

This document captures the expected Soroban smart contract architecture for EventPass.

## Event Contract

Responsibilities:
- Create event records
- Update and cancel events
- Manage event capacity, ticket tiers, and invite-only settings

## Ticket Contract

Responsibilities:
- Mint non-transferable NFT tickets
- Verify ticket ownership and validity
- Mark tickets as checked-in
- Revoke fraudulent or invalid tickets

## Payment Contract

Responsibilities:
- Process ticket payments in XLM or USDC
- Link payments to event ticket issuance
- Support refund operations when an event is cancelled or a ticket is revoked

## Suggested Repository Structure

```
contracts/
  event_contract/
  ticket_contract/
  payment_contract/
docs/
  contract-specs.md
```
