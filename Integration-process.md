# Integration process for each block number.

## Retrieve the block hash.
We retrieve the block hash by calling [getblockhash](https://chainquery.com/bitcoin-api/getblockhash/427707) with the block number as parameter.

## Save the block and retrieve the transaction list in the block.
We retrieve the block informations including the transaction list by calling [getblock](https://chainquery.com/bitcoin-api/getblock/000000000000000003536b07a8663ea1f10c891ccdb06e3a57c825041551df6a/true) with the block hash as parameter.

The block is saved in the database if it's not already existing.

## Iterating through all transactions to save them.
For each transaction, we retrieve the transaction information by calling [getrawtransaction](https://chainquery.com/bitcoin-api/getrawtransaction/5481ccb8fd867ae90ae33793fff2b6bcd93f8881f1c883035f955c59d4fa8322/1) with the transaction hash as parameter.



