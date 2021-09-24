This function is a read-only function. So you don't have to commit this tx to the blockchain (if you have too much GAS, don't waste it like this, considering donate us 🙂)

This function will return the purchased amount of the given buyer in a given project. Since sometimes the consensus node will not package all tx in one block, you can check your purchase amount through this function.

All you need is the string identifier of a project and the ScriptHash of the buyer. No signature is required since your purchase record is open to everyone on the blockchain.

Return 0 if the purchase record is not found.