# IDENTITY-DEC-001: PIN Storage Strategy

Status: Proposed

## Context

Users authenticate using a unique numeric PIN.

The system must identify users by their submitted PIN
without storing plaintext credentials.

## Question

How should PINs be stored and verified?

## Options

### Option A: Password hashing

Store a password hash and use a separate lookup
mechanism to identify the user.

### Option B: HMAC-based lookup

Store a keyed HMAC fingerprint for PIN lookup
and a separate password hash for verification.

## Recommendation

Option B.

## Consequences

- Requires secure pepper management.
- Supports efficient user lookup.
- Database compromise alone does not reveal
  the original PINs.

## Approval

Pending