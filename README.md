# Q-BitX PQ Witness Technical Reference

This repository is a curated technical reference snapshot for the Q-BitX PQ Witness / PQ Sigops / LWMA upgrade.

It is not the full Q-BitX Core source tree and is not intended to be built directly.

It contains only selected files changed by the network upgrade merge:

- native PQ witness support for Dilithium transactions
- K=16 PQ witness weight accounting
- PQ sigops activation and accounting
- LWMA difficulty adjustment context
- wallet/RPC legacy + witness PQ integration
- preliminary legacy PQ UTXO consolidation tooling
- selected unit and functional tests

## Activation heights

Public networks:

- LWMA: block 200,001
- PQ sigops: block 230,000
- PQ witness: block 230,000

Regtest:

- PQ sigops: block 1
- PQ witness: block 10

Coinbase maturity:

- COINBASE_MATURITY = 100

## Compatibility

Legacy PQ addresses remain valid.
Existing coins remain spendable.
Existing deposit addresses continue to work.
There is no forced migration, no swap, and no coin freeze.

PQ Witness is added as an additional transaction path.

## Note on pqconsolidatelegacy

pqconsolidatelegacy is preliminary pre-activation tooling.
It is included for review and preparation, but the final large-scale migration UX may be refined before block 230,000.

Use dry-run first, run gradually, and wait for confirmations.
