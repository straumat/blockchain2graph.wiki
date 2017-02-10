# Integration process
_integrateBitcoinBlock(final long blockHeight)_

For each block number :

## Retrieve the block hash.
We retrievie the block hash by calling [getblockhash](https://chainquery.com/bitcoin-api/getblockhash/427707) with the block number.

## Retrieve transaction 


* Retrieving the block data by calling [getblock](https://chainquery.com/bitcoin-api/getblock/000000000000000003536b07a8663ea1f10c891ccdb06e3a57c825041551df6a/true) with the block hash. The block data contains all the transactions ids contained in the block.
* 