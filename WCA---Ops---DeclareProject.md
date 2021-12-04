To use the WCA contract to crowdfund your project, you have to create/declare your project on the contract by calling the `declareProject` method. You have to invoke this method with the following info as parameters:

+ `Hash160 owner`: Owner's ScriptHash.
+ `String projectDescription`: The description of your project.
+ `Hash160 tokenHash`: Which token do you want to use in your project.
+ `int stakePer100Token`: Stake rate represented in fraction.
+ `int maxTokenSoldCount`: Max token sold count represented in fraction.
+ `String[] milestoneTitles`: Titles of your milestones.
+ `String[] milestoneDescriptions`: Descriptions of your milestones.
+ `int[] endTimestamps`: Deadlines (represented in timestamp) of your milestones.
+ `int thresholdIndex`: The index of your threshold milestone.
+ `int coolDownInterval`: Cooldown interval, represented in milliseconds.
+ `boolean bePublic`: Should the contract list your project in the `advancedQuery` or not.
+ `String identifier`: The human-friendly string id for your project.

Constraints:
+ The signer of this tx must give at least the `CallByEntity` signature and be the project owner.
+ The identifier must not be used by anyone before.
+ The project description can be empty but cannot be null.
+ Stake rate and total sold count must be positive integers.
+ The arrays of milestone title, description, and deadline should have the same length.
+ The first milestone's deadline must be valid (aka in the future), and the i_th milestone's deadline must be before the next milestone's deadline.
+ The index of the threshold milestone must be in the range of [0, milestone count). (In case you forget, `[a, b)` means include a, exclude b)

By creating/declaring your project, this method will assign a unique number to your identifier and the rest of the data. String id is used for human interaction. Number id is used for internal processes. All String identifiers will convert to number id by looking up StorageMap, this might cause an addition read operation, but the cost will be much lower than moving around a String.
