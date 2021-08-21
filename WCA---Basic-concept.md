Each project declared in the WCA contract is called WCA. Each WCA consists of multiple parts. And each part is stored in a separate `StorageMap`.

Depends on the different read/write request on different fields, there are five parts for a single WCA.

## Storage maps

There are five storage maps in total:

```java
private static final StorageContext CTX = Storage.getStorageContext();
private static final StorageMap wcaIdentifierMap = CTX.createMap("ID");
private static final StorageMap wcaStaticContentMap = CTX.createMap("SC");
private static final StorageMap wcaDynamicContentMap = CTX.createMap("DC");
private static final StorageMap wcaPurchaseRecordMap = CTX.createMap("PR");
private static final StorageMap wcaMilestoneMap = CTX.createMap("MS");
```

```
 2B
┌──┐
│CK│ ────────────────────────────────────────────────►  internal counter
└──┘
                      1~62B
┌──┬────────────────────────────────────────┐
│ID│               Identifier               │  ──────►  wcaId of the given identifier
└──┴────────────────────────────────────────┘
             1~42B
┌──┬───────────────────────┐
│SC│         wcaId         │ ────────────────────────►  raw bytes of static content
└──┴───────────────────────┘

┌──┬───────────────────────┐
│DC│         wcaId         │ ────────────────────────►  raw bytes of dynamic content
└──┴───────────────────────┘
                                  20B
┌──┬───────────────────────┬────────────────┐
│RP│         wcaId         │   ScriptHash   │ ───────►  purchase amount of a buyer
└──┴───────────────────────┴────────────────┘

┌──┬───────────────────────┬────────────────┐
│MS│         wcaId         │ # of Milestone │ ───────►  raw bytes of a milestone obj
└──┴───────────────────────┴────────────────┘
```

### `wcaId` and `wcaIdentifierMap`

Each wca has an identifier assigned by creator. But the length of the identifier is not fixed, so we cannot use them as a key of `StorageMap`. So internally there is a `wcaId` assigned by the WCA contract when creating a WCA. The `wcaId` came from a internal counter, which key is:
```java
private static final String COUNTER_KEY = "CK";
```
The counter will be read when creating a WCA, and the value will be used as wcaId:
```java
int counter = Storage.get(CTX, COUNTER_KEY).toInteger() + 1;
wcaIdentifierMap.put(identifier, counter);
Storage.put(CTX, COUNTER_KEY, counter);
```
The `wcaIdentifierMap` stores a map of identifier to it's `wcaId`. Instead of calculating the sha256 of some concated ByteString, this will save the GAS cost when querying the `wcaId`.

### `WCAStaticContent` and `wcaStaticContentMap` 

Some fields are WORM (write once read many), they won't or shouldn't be changed after create, like the identifier, description, stake rate of a WCA. Those fields are organized into an object called `WCAStaticContent`:
```java
public class WCAStaticContent {
    public final Hash160 owner;
    public final String description;
    public final int stakePer100Token;
    public final int maxTokenSoldCount;
    public final int milestoneCount;
    public final int thresholdIndex;
    public final int coolDownInterval;
    // ...
```

For this object, we serialize it and store those bytes into `wcaStaticContentMap` using the `wcaId`.

### `WCADynamicContent` and `wcaDynamicContentMap`

Some fields need frequent update, so we put those fields into a single object so we can manage them easily. The `WCADynamicContent` object contains info like the timestamp of last update, the index of next TBD milestone, etc.
```java
public class WCADynamicContent {
    public int remainTokenCount;
    public int totalPurchasedAmount;
    public int buyerCounter;
    public boolean thresholdMilestoneFinished;
    // ...
```

The bytes count of this object shouldn't be too big so we can read and rewrite this object without worrying the high GAS cost. This object will be serialized first and then stored into `wcaDynamicContentMap` with the `wcaId`.

### Purchase record and `wcaPurchaseRecordMap`

The core of purchase record is `<wcaId, buyer's Hash160> -> purchased amount`. The original implementation is a `Map<Hash160, Integer>` hold by the dynamic content, that will rewrite all existing records when adding or deleting one, thus causing a much higher GAS cost when you have a lot of buyers. Also two purchase for one WCA in one block will be conflicted and only one of them will be accepted (each modification result in different Map object, and only one of them will be the valid status, you can't have multiple status in one block), so buyer must query his purchase amount to make sure his transaction is valid.

Replacing that with `StorageMap` will solve all of those issues. Each value in `StorageMap` has a unique key in the storage area of the contract: `<PREFIX><KEY>`, in this case, we have `PR<wcaId><Hash160>` as the full-key, since `"PR"` and `<Hash160>` has fixed length, so we don't run into some issues like `<11101><01> = <11><10101>`, also each buyer has their own key so they won't make other's purchase invalid. Since we don't need to rewrite all existing records when modifying that map, we also save GAS when dealing refund or making new purchase.

### Milestone and `wcaMilestoneMap`

Each WCA has multiple (or at least 1) milestone. Milestones has some fields:
```java
public class WCAMilestone {
    public String title;
    public String description;
    public int endTimestamp;
    public String proofOfWork;
    // ...
```

Those milestones will be write into their own keys like the purchase record. So we don't rewrite all of them when updating one of them.

But you may noticed: when updating a milestone, only `proofOfWork` is changed, but we have to rewrite the whole title and description, which cost unessential GAS usage. This might be a todo.

## WCA Pojo

TODO.