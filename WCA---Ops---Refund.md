As a supporter, you can refund almost anytime. But we have to make sure the project creator is also being protected, so we came up with this refund mechanism.

Depends on the status and stage of a project, you might be able to do a full refund or a partial refund.

You need the following parameters to request a refund:
+ `String identifier`: The identifier of the project.
+ `Hash160 buyer`: Buyer's ScriptHash.

And the minimum requirements are:
+ Buyer must sign the tx, or the buyer is the caller contract.
+ The project must be `ONGOING`. You cannot refund on a `PENDING` or `FINISHED` one.
+ The stage must not be `Ready-To-Finish`, you shouldn't refund at the last time, it's not good. 

To make a full refund:
+ The stage must be `Open`, aka the threshold milestone is not met or expired.
A full refund will give back all your tokens. You only need to pay the GAS fee for one transfer.

To make a partial refund:
+ The stage must be `Active`, the threshold milestone is met or expired, but the last milestone is neither finished nor expired.
A partial refund will pay all milestones the creator has finished and return the rest of the tokens to you. Thus you have to pay GAS for 2 transfers.