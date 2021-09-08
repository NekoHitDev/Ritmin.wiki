You have to declare your project to the WCA contract. Each project consists of multiple parts (group of fields). And each part is stored in a separate `StorageMap`.

Depends on the different read/write requests on different fields, there are five parts for a single project.

## Storage maps

There are five storage maps in total:

```java
private static final StorageContext CTX = Storage.getStorageContext();
private static final StorageMap projectIdentifierMap = CTX.createMap("ID");
private static final StorageMap projectStaticContentMap = CTX.createMap("SC");
private static final StorageMap projectDynamicContentMap = CTX.createMap("DC");
private static final StorageMap projectPurchaseRecordMap = CTX.createMap("PR");
private static final StorageMap projectMilestoneMap = CTX.createMap("MS");
```

```
 2B
┌──┐
│CK│ ────────────────────────────────────────────────►  internal counter
└──┘
                      1~62B
┌──┬────────────────────────────────────────┐
│ID│               Identifier               │  ──────►  projectId of the given identifier
└──┴────────────────────────────────────────┘
             1~42B
┌──┬───────────────────────┐
│SC│      projectId        │ ────────────────────────►  raw bytes of static content
└──┴───────────────────────┘

┌──┬───────────────────────┐
│DC│      projectId        │ ────────────────────────►  raw bytes of dynamic content
└──┴───────────────────────┘
                                  20B
┌──┬───────────────────────┬────────────────┐
│RP│      projectId        │   ScriptHash   │ ───────►  purchase amount of a buyer
└──┴───────────────────────┴────────────────┘

┌──┬───────────────────────┬────────────────┐
│MS│      projectId        │ # of Milestone │ ───────►  raw bytes of a milestone obj
└──┴───────────────────────┴────────────────┘
```

### `projectId` and `projectIdentifierMap`

Each project has a string identifier assigned by the creator. But the length of the identifier is not fixed, we cannot use them as a key of `StorageMap`. So internally, there is a `projectId` assigned by the WCA contract when creating a project. The `projectId` came from an internal counter, which key is:
```java
private static final String COUNTER_KEY = "CK";
```
The counter will be read when creating a project, and the value will be used as project id. The `projectIdentifierMap` stores a map of identifiers to their `projectId`.

### `ProjectStaticContent` and `projectStaticContentMap` 

Some fields are WORM (write once read many). They won't or shouldn't be changed after create, such as the identifier, description, stake rate of a project. Those fields are organized into an object called `ProjectStaticContent`:
```java
public class ProjectStaticContent {
    public final Hash160 owner;
    public final String description;
    public final int stakePer100Token;
    public final int maxTokenSoldCount;
    public final int milestoneCount;
    public final int thresholdIndex;
    public final int coolDownInterval;
    // ...
```

We serialize this object and store those bytes into `projectStaticContentMap` using the `projectId`.

### `ProjectDynamicContent` and `projectDynamicContentMap`

Some fields need updates, so we put those fields into a single object to manage them easily. The `ProjectDynamicContent` object contains info like the timestamp of the last update, the index of the next TBD milestone, etc.
```java
public class ProjectDynamicContent {
    public int remainTokenCount;
    public int totalPurchasedAmount;
    public int buyerCounter;
    public boolean thresholdMilestoneFinished;
    // ...
```

The bytes count of this object should be fairly small to read and rewrite without worrying about the high GAS cost. This object will be serialized first and then stored into `projectDynamicContentMap` with the `projectId`.

### Purchase record and `projectPurchaseRecordMap`

The core of the purchase record is `(projectId, buyer's Hash160) -> purchased amount`. The original implementation is a `Map<Hash160, Integer>` hold by the dynamic content, which will rewrite all existing records when adding or deleting one, thus causing a much higher GAS cost when you have a lot of buyers. Also, two purchases for one Project in one block will be conflicted. Consensus node will accept only one of them (each modification results in a different Map object, and only one of them will be the valid status. You can't have multiple statuses in one block), so the buyer must query his purchase amount to make sure his transaction is valid.

Replacing that with `StorageMap` will solve all of those issues. Each value in `StorageMap` has a unique key in the storage area of the contract: `<PREFIX><KEY>`, in this case, we have `PR<projectId><Hash160>` as the full-key, since `"PR"` and `<Hash160>` has fixed length, so we don't run into some issues like `<11101><01> = <11><10101>`, also each buyer has their own key so they won't make other's purchase invalid. Since we don't need to rewrite all existing records when modifying that map, we also save GAS when dealing with refunds or making a new purchase.

### Milestone and `projectMilestoneMap`

Each project has multiple (or at least 1) milestones. Milestones have some fields:
```java
public class ProjectMilestone {
    public String title;
    public String description;
    public int endTimestamp;
    public String proofOfWork;
    // ...
```

Those milestones will be written into their own keys, like the purchase record. So we don't rewrite all of them when updating one of them.

But you may notice: when updating a milestone, only `proofOfWork` is changed, but we have to rewrite the whole title and description, which cost unessential GAS usage. From our testing, splitting that into a separate map will introduce additional read and write requests. Unless you have a large text for title and description, the additional read and write requests will introduce a 0.06 GAS fee (rewrite 80 bytes, a usual title + description should be around less than 50 chars).

## Project Pojo

`ProjectPojo` is the interface to access projects from the outside. When querying a project, the contract will combine all fields into one POJO (plain old java object), so the caller can get all info, like title, description, milestones set up about a project. Also, since query methods don't write data into the blockchain, so it's ok to do some complicated filter or process since we don't need to pay GAS.

## Status and Stages

To better manage the life-cycle of a project, we introduced status and stage. For each project, there are three statuses:

1. `PENDING`, waiting for the stake.
2. `ONGOING`, after paying the stake, and ready to operate.
3. `FINISHED`, creator finished this project.

All projects start from `PENDING`, then turning into `ONGOING` after the creator paying the stake. After all tokens are accounted and transferred, the project becomes `FINISHED`.

Stages are sub statuses. Now only ONGOING has stages:

1. `Open`, after paying the stake, before the threshold milestone is met.
2. `Active`, after the threshold milestone is met, before the last milestone is met.
3. `Ready-To-Finish`, the last milestone is met, the project is not finished, but most operations (refund, purchase, etc.) are not applicable.

The conditions will be detailed explained on each operations page.