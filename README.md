# Chronos Pledge Protocol

A decentralized smart contract built on Stacks (Clarity) for managing time-bound service commitments with stake-backed guarantees. The protocol ensures accountability between service providers (Oracles) and clients (Petitioners) through financial stakes.

## Overview

Chronos Pledge Protocol enables trustless scheduling agreements where petitioners lock STX tokens as collateral when booking time with oracles. This mechanism incentivizes both parties to honor their commitments—petitioners show up, and oracles deliver their services.

## Key Features

- **Stake-Backed Commitments**: Petitioners deposit STX when creating commitments, ensuring skin in the game
- **Configurable Tribute System**: Protocol collects a percentage fee (default 5%) on fulfilled commitments
- **Flexible Cancellation**: Full refunds available if cancelled before the revocation threshold (default 24 hours)
- **Default Protection**: Oracles can claim stakes when petitioners fail to appear
- **On-Chain Statistics**: Track engagement history for both oracles and petitioners

## Commitment Lifecycle

| Phase | Description |
|-------|-------------|
| `AWAITING` | Commitment created, pending oracle ratification |
| `RATIFIED` | Oracle has confirmed the commitment |
| `FULFILLED` | Service completed successfully |
| `VOIDED` | Cancelled by petitioner within allowed window |
| `DEFAULTED` | Petitioner no-show; oracle claims the stake |

## Core Functions

### For Petitioners

**`forge-commitment`** — Create a new commitment with an oracle
```clarity
(forge-commitment (oracle principal) (stake-magnitude uint) (designated-epoch uint) (inscription (string-ascii 256)))
```
- `oracle`: Service provider's address
- `stake-magnitude`: Amount of STX to stake (must meet minimum)
- `designated-epoch`: Block height for scheduled service
- `inscription`: Notes or description (max 256 chars)

**`void-commitment`** — Cancel and reclaim your stake
```clarity
(void-commitment (commitment-id uint))
```
Must be called before the revocation threshold window.

### For Oracles

**`ratify-commitment`** — Confirm a pending commitment
```clarity
(ratify-commitment (commitment-id uint))
```

**`fulfill-commitment`** — Mark service as completed and receive payment
```clarity
(fulfill-commitment (commitment-id uint))
```
Oracle receives stake minus protocol tribute.

**`declare-default`** — Claim stake when petitioner fails to appear
```clarity
(declare-default (commitment-id uint))
```
Can only be called after the designated epoch has passed.

### Read-Only Functions

| Function | Returns |
|----------|---------|
| `get-commitment` | Full commitment details by ID |
| `get-participant-ledger` | List of commitment IDs for a user |
| `get-oracle-chronicle` | Oracle's engagement statistics |
| `get-petitioner-chronicle` | Petitioner's engagement statistics |
| `get-minimum-stake` | Current minimum stake requirement |
| `get-tribute-rate` | Current protocol fee percentage |
| `calculate-tribute` | Compute fee for a given amount |

## Configuration (Sovereign Only)

The Realm Sovereign (contract deployer) can adjust:

| Parameter | Default | Function |
|-----------|---------|----------|
| Minimum Stake | 1 STX | `set-minimum-stake` |
| Tribute Rate | 5% | `set-tribute-rate` |
| Revocation Threshold | 86400 blocks | `set-revocation-threshold` |

## Error Codes

| Code | Constant | Meaning |
|------|----------|---------|
| u100 | `ERR_FORBIDDEN` | Caller not authorized |
| u101 | `ERR_COMMITMENT_EXISTS` | Duplicate commitment |
| u102 | `ERR_COMMITMENT_NOT_FOUND` | Invalid commitment ID |
| u103 | `ERR_INVALID_STAKE` | Stake below minimum |
| u104 | `ERR_COMMITMENT_FULFILLED` | Already completed |
| u105 | `ERR_COMMITMENT_VOIDED` | Already cancelled |
| u106 | `ERR_INVALID_PHASE` | Wrong status for action |
| u107 | `ERR_RELAY_FAILED` | STX transfer failed |
| u108 | `ERR_SCARCE_RESERVES` | Insufficient funds |
| u109 | `ERR_INVALID_EPOCH` | Invalid scheduled time |
| u110 | `ERR_REVOCATION_WINDOW_CLOSED` | Too late to cancel |

## Payment Flow

```
Petitioner stakes 100 STX
         │
         ▼
┌─────────────────────┐
│  Contract Escrow    │
└─────────────────────┘
         │
    On Fulfillment
         │
    ┌────┴────┐
    ▼         ▼
 Oracle    Sovereign
 95 STX     5 STX
(stake -   (tribute)
 tribute)
```

## Security Considerations

- Only the designated oracle can fulfill or declare default on a commitment
- Only the petitioner can void their own commitment
- Voiding is time-locked to protect oracles from last-minute cancellations
- All STX transfers use Clarity's native `stx-transfer?` with proper error handling
- Sovereign functions are restricted to the contract deployer
