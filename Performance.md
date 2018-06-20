Using Digilent's Nexys Genesys 2 board at a clock frequency of 200 [MHz] we run three different tests to validate the memory controller performance, however there are certain aspects that will affect the controller operation under any circumstance:

* DDR SDRAM has an internal housekeeping stage where it's contents need to be refreshed. By default in the MIG generated controller the refresh rate is set to 7.8 [us] or approximately 1500 [cycles] at a clock frequency of 200 [MHz]. During memory housekeeping read and write requests will be halted for ~ 65 [cycles] and thus these operations might take longer. For these and other reasons there are __no latency guaranties on read and write operations__.
* Continuous write operations will be executed in burst mode, thus increasing the
controller performance.
* Read and write request on the Genesys 2 board always handle 256 [bits] words.
* On power-on memory goes through a calibration phase in which read and write transactions are halted.

#### Read Only

Read operations are requested at any time that the controller is available
```sv
assign rd_en = !rd_busy;
assign wr_en = 'b0;
```
Obtaining the following results:
* Latency is ~ 26 [cycles] on normal operation, and higher during firsts read requests taking up to ~ 110 [cycles].
* Throughput is ~ 1.2089 [cycles/request] considering 13553 read requests achieved in 16384 cycles.

#### Write Only

Write operations are requested at any time that the controller is available
```sv
assign wr_en = !wr_busy;
assign rd_en = 'b0;
```
Obtaining the following results:
* Latency cannot be determined while using this controller configuration, however it's value tends to be very low so that it's not a limiting factor under normal operation.
* Throughput is ~ 1.3306 [cycles/request] considering 12313 write request achieved in 16384 cycles.

#### Read and write

Read and write operations are requested alternately. Note that this operating mode is sub-optimal as the higher latency of read operations will affect the performance on write operations.

* Latency is ~ 1 [cycle] for write operations and ~ 51.5 [cycles] for write operations
* Throughput is ~ 4.2980 [cycles/request] considering 1906 read requests and 1906 write requests achieved in 16384 [cycles]

## Effort Test

Previous results can be replicated with the next [files](../tree/master/tests-Genesys-2)
