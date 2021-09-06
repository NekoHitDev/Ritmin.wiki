You can update your milestone once you paid the stake. This action requires the following parameters:

+ `String identifier`, the identifier of your project.
+ `int index`, the **index (start from 0)** of the milestone.
+ `String proofOfWork`, the proof-of-work, this string must be non-null and non-empty, and should be able to instruct your supporters to find your work.

This action will check the cooldown time, then check the deadline, then update the milestone, save the proof-of-work.

Note: You can only update milestones forwardly. For example, you have milestones #1, #2 and #3, if you finished #2 first, then you cannot finish #1 in any way.

This action requires your project in the following conditions:

+ Owner of this project must sign the transaction, or the caller contract is the owner.
+ The status of this project must be `ONGOING`.
+ Cooldown interval must be met.
+ The update is not backward.
+ The milestone is not finished nor expired.
+ `proofOfWork` must not be null or empty.
