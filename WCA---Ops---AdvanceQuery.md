This function is read-only. So you don't have to commit this tx to the blockchain (if you have too much GAS, don't waste it like this, considering donate us 🙂)

This function provides a way to list all public projects registered to the WCA contract. Anyone can read the storage area, so we offered this feature as a part of the WCA contract.

This is a read-only function, so you can do a invoke and get the result without sign and broadcast to the network (so you don't need to pay the GAS). Thus we can have complicate filters and loops.

There are four parameters:
+ `Hash160 creator`: The creator hash of a project, this field is ignored when set to `null` or `0x00`.
+ `Hash160 buyer`: The buyer hash will select all projects for which this buyer has a purchase amount > 0. this field is ignored when set to `null` or `0x00`.
+ `int page`: The paging feature. The NeoVM will throw an exception if you select too many projects at once.
+ `int size`: The paging feature.