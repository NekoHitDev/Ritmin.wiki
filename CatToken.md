The CatToken is our governance token in the project. It is a normal NEP-17 standard token with no additional features.

The total supply amount is one billion tokens, with a decimal of 2, to mimic the real-world currency. But to really eliminate the fluctuation of the cryptocurrency market, we need some kind of stable coin. If there is something like USDT or BUSD on the Neo N3 blockchain, we will be glad to use them since the fluctuation from the market will really prevent users from using this project. Nobody wants to get some sponsorship with dynamic value.

The implementation of CatToken should be nothing special. The only function that doesn't belong to NEP-17 is the `update` function. This function enabled us to change this contract if we want to update this contract, if we need more features like voting, or fix some bugs in the future.

For now, it is the only token accepted by WcaContract.