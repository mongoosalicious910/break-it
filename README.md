# Break It

A system design game: teams sabotage a working app architecture to hit specific failure objectives.

Two apps, four missions each:

- **Ithaca Grab & Go** (food ordering): caching, queues and delivery guarantees, retries and idempotency, hot partitions and cascading failure.
- **Roommate budget**: replication lag, split brain and quorum, durability, conflict resolution and clock skew.

Pick a mission, use the toolbox to remove components, change settings or trigger events within the move limit, then press **Check**. The "Facilitator answers" button shows the intended solution for each mission.

The whole game is one self-contained `index.html`. The numbers in it are illustrative, chosen to make each lesson clear, not measured from real systems.
