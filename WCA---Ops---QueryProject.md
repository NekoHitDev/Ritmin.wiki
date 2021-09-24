This function is a read-only function. So you don't have to commit this tx to the blockchain (if you have too much GAS, don't waste it like this, considering donate us 🙂)

`queryProject` will return a `ProjectPojo` that contains all info about that project. The only parameter is the string identifier of the project.

The `ProjectPojo` is defined as:

```Java
public class ProjectPojo {
    /**
     * The identifier of this project.
     */
    public final String identifier;

    /**
     * The description of this project.
     */
    public final String description;

    /**
     * The Base64 of owner's ScriptHash represented in little-endian.
     * Normally we use big-endian in Java.
     */
    public final String ownerHashBase64;

    /**
     * The timestamp indicates when this project is created.
     */
    public final int creationTimestamp;

    /**
     * Stake rate represented in fraction.
     */
    public final int stakePer100Token;

    /**
     * Total sold tokens represented in fraction.
     */
    public final int maxTokenSoldCount;

    /**
     * Total milestone count.
     */
    public final int milestonesCount;

    /**
     * Array of milestones.
     */
    public final ProjectMilestone[] milestones;

    /**
     * The index of the threshold milestone.
     */
    public final int thresholdMilestoneIndex;

    /**
     * Cooldown interval represented in milliseconds.
     */
    public final int coolDownInterval;

    /**
     * The timestamp indicates when the project is updated.
     */
    public final int lastUpdateTimestamp;

    /**
     * Index of the next to-be-done milestone.
     */
    public final int nextMilestone;

    /**
     * How many tokens remained for sale.
     */
    public final int remainTokenCount;

    /**
     * How many addresses have already made the purchase.
     * Refunded addresses are excluded.
     */
    public final int buyerCount;

    /**
     * String representation of status.
     */
    public final String status;

    /**
     * String representation of stage, aka the sub status of a status.
     * For now only ONGOING has stages, the rest of the status has no stages, so
     * this will be null if the status != ONGOING.
     */
    public final String stage;
    // ...
}
```

The comments on each field give a clear explanation of its meaning. If you think the doc is not clear enough, feel free to open a new issue to ask for more documents.