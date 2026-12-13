# MIT Battlecode 2019 · Team DOS

**2nd in qualifying · 13th overall among more than 500 teams**

Our Java bot plays a turn-based strategy game in which every unit runs its own code. A worker can see only part of the map, so finding a resource is just one part of the problem. It also has to decide where to deliver it and what to do when another unit blocks its path.

## Follow a decision through the code

The [bots directory](bc/bots/) contains multiple versions. The links below follow [a27](bc/bots/a27/) so the examples all use the same interfaces.

1. [`MyRobot.turn()`](bc/bots/a27/MyRobot.java) checks whether the previous action succeeded, updates the local view and dispatches to the unit's controller.
2. [`Pilgrim.java`](bc/bots/a27/Pilgrim.java) decides when to collect resources and when to return them. It calls `destSetPilgrimToResource()` and `backResourceToCC()` in [`Nav.java`](bc/bots/a27/Nav.java).
3. [`Communication.java`](bc/bots/a27/Communication.java) encodes an operation and a payload into small messages. For example, the castle protocol uses two bits to identify the message and six for a coordinate.
4. [`MPriorityQueue.java`](bc/bots/a27/MPriorityQueue.java) implements the binary heap used in path search.

## Running a match

The source targets the Battlecode 2019 engine and its Java API. The engine supplies `BCAbstractRobot` and calls `turn()` for each unit. Load a single bot directory at a time, since each version defines its own `bc19.MyRobot`. The [saved replay](bc/replay.bc19) uses the 2019 replay format.

For the previous year's implementation, see [Battlecode 2018](https://github.com/moreda-a/mit-battlecode-2018).
