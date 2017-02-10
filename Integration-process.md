# Integration process
* Starting with a block number (_integrateBitcoinBlock(final long blockHeight)_).
* Retrieving the block hash by calling [getblockhash](https://chainquery.com/bitcoin-api/getblockhash/427707) with the block number.
* Retrieving the block data by calling [getblock](https://chainquery.com/bitcoin-api/getblock/000000000000000003536b07a8663ea1f10c891ccdb06e3a57c825041551df6a/true) with the block hash. The block data contains all the transaction ids contained in the block.