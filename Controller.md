The following diagram shows a simplified version of the Meally Finite State Machine that rules the memory controller logic.

<p align = "center">
<img src = "./images/Controller-State-Machine.png">
</p>

The memory controller allows simultaneous read and write operations, these operations are queued into internal registers.

* The memory controller allows simultaneous read and write requests.
* Internally the controller can only handle one instruction, thus by design choice read operations have precedence over write operations.
* Previously stored operations always have precedence over incoming requests.
