# Use restrictions

**MUST** · Principle: [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) · Assess: Per policy/release change

## Requirement

Uses that are allowed, not allowed or allowed under conditions must be documented, and readable by software where automated use depends on them.

## How to assess

Compare the machine-readable codes with the policy they come from and with actual access decisions. Test typical records.

## Applies to

[Dataset](../objects/dataset.md), [Record](../objects/record.md)

If there are no restrictions beyond the licence, say so explicitly.

## Evidence

- Restriction codes
- table linking codes to policy
- access conditions
- report checking they match

## Examples

!!! success "Good"

    EGA datasets carry machine-readable data use conditions as GA4GH DUO codes (e.g. "general research use").

!!! failure "Poor"

    Use conditions exist only in a PDF agreement that software cannot read.

