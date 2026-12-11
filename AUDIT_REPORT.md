# ValueRegistry – Smart Contract Security Audit Report

## 1. Project Information

- Project: ValueRegistry
- Contract: src/ValueRegistry.sol
- Solidity Version: ^0.8.34
- Audit Type: Manual Security Review

## 2. Executive Summary

One potential access-control and governance continuity issue was identified.

## 3. Security Finding

### VR-01: Permanent Administrative Lockout Through Self-Revocation

- Severity: Medium (conditional)
- Category: Access Control / Governance
- Location: src/ValueRegistry.sol, lines 105–107

### Description

The deny(address usr) function removes administrative authorization without checking whether the target is the last remaining administrator.

If the only administrator calls deny() with their own address, no authorized administrator remains.

Since rely() also requires administrative authorization, a new administrator cannot be assigned through the normal contract interface.

No alternative recovery mechanism was identified in the reviewed contract and deployment script.

### Impact

- Administrative functions become permanently inaccessible.
- New administrators cannot be authorized.
- Operator permissions cannot be managed.
- Existing bud operators can still perform data operations because their permissions are independent of wards.

### Recommendation

- Track the number of active administrators.
- Prevent removal of the last active administrator.
- Consider multisignature administration or an emergency recovery mechanism.

## 4. Test Results

- Build: Successful
- Total tests: 35
- Passed: 35
- Failed: 0
- Source modifications: None
- Full test suite: 36 passed, 0 failed, 0 skipped.
- PoC test: `testLastAdminCanRevokeOwnAuthorization()` passed.
- Test modifications: Added the PoC test to `test/ValueRegistry.t.sol`.
- The self-revocation scenario is directly covered by the added test.

## 5. Repository Changes

- Dependency: lib/dss-test
- Revision: 61cf29fc0cf0c177a3b4072b433c43a7326ccd7b

- Contract source modifications: None.
- Test modifications: Added `testLastAdminCanRevokeOwnAuthorization()` to `test/ValueRegistry.t.sol`.
- Audit report: Documents VR-01 and its proof-of-concept test.

## 6. Conclusion

One potential governance continuity issue was identified.

The severity is Medium if continuous administrative availability is a protocol requirement. Final severity depends on the intended governance model.

This report covers only the reviewed scope and does not guarantee the absence of all vulnerabilities.
