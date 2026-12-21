# Changes

## 1.0.0

* First release: Monero pool derived from sal-nodejs-pool (itself via arqma-nodejs-pool, qwc-nodejs-pool, veil-nodejs-pool and epic-nodejs-pool).
  Stratum for `rx/0`, share checking with the RandomX helper `hasher/rxhash` built against the node's own RandomX library (stock, unmodified
  RandomX -- the same hasher already used for Salvium/SafexCash, which mine the identical algorithm), `get_block_template` / `submit_block`,
  plain Monero addresses (standard `4...` or subaddress `8...`, 95 base58 characters) for login and for the pool's own block-reward address --
  Monero has no "Carrot"/multi-asset address scheme at all, unlike the Salvium template this was built from; that logic (address prefixes,
  `asset_type` filtering in the payment processor) was removed, not just renamed.
* The variable difficulty of a worker is remembered across reconnects (`poolServer.diffMemoryMinutes`, default 15).
* Real end-to-end tested against the live, fully-synced node and this pool: a real miner connected, got a real `rx/0` job, and had real shares
  accepted. No real block has been found or paid out yet -- `payments.dryRun` stays `true` until that happens and is verified correctly end to end.
* No reward vesting: Monero's coinbase pays the pool wallet directly with no locked portion, so `blockUnlocker.vesting` stays disabled.
