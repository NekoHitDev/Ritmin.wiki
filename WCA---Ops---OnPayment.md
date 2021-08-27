After creating your project, you want to stake it then advertise it, so your supporters can purchase your project to sponsor you.
For now, the CatToken is the only token we accepted, but in the future, we will try to bind the CatToken with some stable coin, so you don't need to worry about the value fluctuations. By using our own NEP-17 assets, we intend to introduce features like regular payment, just like how Patreon makes bills to your credit card monthly.

To stake tokens or make purchases, we don't transfer for you. You have to transfer tokens to the WCA contract.

Invoke the `transfer` method on the NEP-17 contract with the following parameters:
+ `Hash160 from`: Your account ScriptHash.
+ `Hash160 to`: The contract ScriptHash.
+ `int amount`: How much you transfer.
+ `String identifier`: The identifier of the wca/project.

Then the NEP-17 contract will notice the `to` address is a contract, and it will call the `onNep17Payment` method to our contract. In that method, the wca contract will find the wca/project by your identifier. If the from address is the project owner, then invoke the staking process, otherwise invoke the purchase process. Before those processes, there are some basic checks:
+ The caller address must be CatToken address.
+ The amount must be a positive number.
+ The identifier must exist.

When staking:
+ Your wca/project must be `PENDING`, which is waiting for staking.
+ You must pay the stake in one shot with the correct amount of tokens.

After staking, your wca/project will become `ONGOING`, which is ready to go.

When purchasing:
+ The wca/project must be `ONGOING`, and the stage must not be `Ready-To-Finish`.
+ The wca/project has sufficient remained amount for your purchase.

You can make multiple purchases, and the contract will add them together as one single record.
 
