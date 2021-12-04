The CatToken is our native token in the project. It is a normal NEP-17 standard token with no additional features yet (we will extend it in the future to achieve more advanced features).

The total supply amount is not fixed, with a decimal of 2, to mimic the real-world currency. The value of the cat token has been bound to the stable coin since nobody wants to get some sponsorship with an unpredictable value. Now the cat token has been backed up by fUSDT, which is flamingo's USDT wrapper, and everyone can mint and destroy cat tokens.

To mint tokens, just transfer some fUSDT to the cat contract, this will invoke the `onPayment` method. First, we have some basic checks, like the caller must be fUSDT contract, the amount must not be a negative number, the sender must be valid, etc. Then we have a special flag to accept donations,aka accept the fUSDT but don't mint cat tokens: sender is contract owner and data is boolean `true`. Otherwise, we have to check the amount: The amount must be perfectly exchanged to CAT. If you send 1.000001 fUSDT, for sure you will get 2 CAT, but we can't accept the remained 0.000001 fUSDT, and we will reject this transaction. You have to send exactly the correct amount.

To destroy tokens, you have to invoke the `destroyToken` with the following parameters:

+ `Hash160 from`: Source account, in most cases, is your account script hash.
+ `int catAmount`: How much you want to destroy, represented in fraction, aka 1 CAT is `100`, since `1` is 0.01 CAT.

You have to attach a valid signature which is signed by `from` account, or the caller is the `from` contract.

All exchanges will be applied right in the same transaction. If the exchange failed, your transaction will be canceled, you won't lose anything. If the transaction is succeeded, then your cat or fUSDT will be transferred to your account in the same tx. There won't be a hunging situation that you make the transfer but didn't receive the token (unless you made a typo in the address or invoked the wrong contract).