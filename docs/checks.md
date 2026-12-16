# Checks

## Signing algorithms not inventoried

Key `signing_algorithms_inventoried`, severity critical, weight 20. Unknown classical signatures cannot be migrated. Fix: Inventory every signing key, algorithm and consumer.

## HSM lacks post-quantum support

Key `hsm_pqc_support`, severity critical, weight 16. Keys that cannot move block the whole pipeline. Fix: Confirm HSM firmware supports ML-DSA or hybrid signing.

## Dual signing not supported

Key `dual_signing_supported`, severity high, weight 14. Transition needs classical plus post-quantum signatures together. Fix: Support dual signing during the migration window.

## Signatures not timestamped

Key `timestamping_applied`, severity high, weight 12. Without trusted time, old signatures age into doubt. Fix: Apply RFC 3161 timestamping to every release.

## Verifier readiness not tested

Key `verifier_readiness_tested`, severity high, weight 12. Customers on old verifiers reject new signatures. Fix: Test verification across supported platform versions.

## Key ceremony not documented

Key `key_ceremony_documented`, severity medium, weight 10. Undocumented ceremonies weaken trust in new roots. Fix: Document and witness the post-quantum key ceremony.

## Revocation path not tested

Key `revocation_path_tested`, severity medium, weight 10. Compromised signing keys need a rehearsed kill path. Fix: Test revocation and re-signing of shipped artifacts.

## Migration timeline not documented

Key `migration_timeline_documented`, severity low, weight 6. Undated signing migration slips past platform deadlines. Fix: Document phases, owners and dates.
