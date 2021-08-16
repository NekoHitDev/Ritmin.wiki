## Static fields

Here is the list of static fields used in the WCA contract.

| Name | Type | Note |
|:----:|:----:|:---- |
| OWNER | `Hash160` | The owner's script hash, used for verifying ownership, like the `update` method. |
| CAT_TOKEN_HASH | `Hash160` | Script hash of CatToken, used to invoke tokens `transfer` method. |
| CTX | `StorageContext` | The storage context used to access the storage area of this contract. |
| wcaBasicInfoMap | `StorageMap` | The storage map used to save the basic info of a WCA. |
| wcaMilestonesMap | `StorageMap` | The storage map used to save the milestones info of a WCA. |
| wcaBuyerInfoMap | `StorageMap` | The storage map used to save the buyers' info of a WCA. |

## Events

And here is the list of events.

| Name | Type | Note |
|:----:|:----:|:---- |
| CreateWCA | `Event3Args<Hash160, String, Integer>` | Fired on creating a WCA. `<Creator's script hash, identifier, milestones count>` |
| PayWCA | `Event3Args<Hash160, String, Integer>` | Fired on paying a WCA. `<Owner's script hash, identifier, staked amount>` |
| BuyWCA | `Event3Args<Hash160, String, Integer>` | Fired on buying a WCA. `<Buyer's script hash, identifier, order amount (not total amount)>` |
| FinishMilestone | `Event3Args<String, Integer, String>` | Fired on updating a milestone. `<identifier, milestone index, proof of work>` |
| FinishWCA | `Event1Arg<String>` | Fired on finishing a WCA. `<identifier>` |
| Refund | `Event4Args<Hash160, String, Integer, Integer>` | Fired on refunding a WCA. `<Buyer's script hash, identifier, returned to buyer amount, returned to owner amount>` |
| CancelWCA | `Event1Arg<String>` | Fired on canceling a WCA. `<identifier>` |

TODO: The GAS cost of those events needs further investigation. For example, the FinishMilestone event will repeat the proof-of-work. What if I have a huge proof of work? Repeat that will double the GAS cost?

## Helper methods

Here are some helper methods to make life easier.

### `private static void transferTokenTo(Hash160 target, int amount, String identifier)`

```Java
Contract.call(CAT_TOKEN_HASH, "transfer", CallFlags.All,
        new Object[]{Runtime.getExecutingScriptHash(), target, amount, identifier});
```

This method is used for transferring tokens. It invokes the CatToken contract with the corresponding parameter to do the transfer.

### `private static WCABasicInfo getWCABasicInfo(String identifier)`

```Java
ByteString data = wcaBasicInfoMap.get(identifier);
if (data == null) {
    return null;
}
return (WCABasicInfo) StdLib.deserialize(data);
```

Fetch raw bytes from the `wcaBasicInfoMap` and cast them into `WCABasicInfo`.

### `private static WCABuyerInfo getWCABuyerInfo(String identifier)`

Just like `getWCABasicInfo`, this method fetches raw bytes from the `wcaBuyerInfoMap` and cast them into `WCABuyerInfo `.

### `private static List<WCAMilestone> getWCAMilestones(String identifier)`

Just like `getWCABasicInfo`, this method fetches raw bytes from the `wcaMilestonesMap` and cast them into `List<WCAMilestone>`.

Those three methods will prevent fetching from the wrong map and introduce errors when casting.

### `private static void updateWCABasicInfo(String identifier, WCABasicInfo data)`

```Java
wcaBasicInfoMap.put(identifier, StdLib.serialize(data));
``` 

Put a `WCABasicInfo` into the `wcaBasicInfoMap`.

### `private static void updateWCABuyerInfo(String identifier, WCABuyerInfo data)`

Put a `WCABuyerInfo` into the `wcaBuyerInfoMap`.

### `private static void updateWCAMilestones(String identifier, List<WCAMilestone> data)`

Put a `List<WCAMilestone>` into the `wcaMilestonesMap`.

Those three methods will prevent putting wrong object into wrong map.


