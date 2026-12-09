## Implementation and attribution

This project implements a routing controller for a simulated network. My work is in the two student-owned methods in `cpe.java`:

- `RoutingController.handle(TopologyEvent)` applies initialization and link-change events, computes routes for every router from a single topology snapshot, publishes each complete forwarding-table generation atomically, and records event timing.
- `ForwardingTableBuilder.build(GraphSnapshot, ShortestPathResult)` creates an immutable table containing entries for every destination, including self and unreachable routes. It derives each reachable destination’s first hop by following the solver’s predecessor chain.

The course-provided `cpe.java` starter supplies the network server and message handling, JSON parsing, graph storage and validation, Dijkstra solver, event and route data types, audit records, and atomic forwarding store. I did not implement those components.

`ForwardingTests.java` and `TopologySimulator.py` are course-provided testing tools, not my implementation. If included in this repository, they are included only to support reproducible testing. The assignment submission is the completed `cpe.java` source file.
