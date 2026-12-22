<!-- source: 数据闭环/分布式HIL_SIL/SIL/VECU/Vector/vVIRTUALtarget优势.md -->

← [[Home]] · [[分类 · 数据闭环]]

---

Virtualization with vVIRTUALtarget:
1. Bus communication
2. I/O (e.g. Adc channels)
3. ECU lifecycle control

Unconnected ports can have multiple causes:
1.  Early development
2.  Purely functional testing
3.  Absence of SWCs in ECU variants

vVIRTUALtarget creates software interfaces:
1.  Unconnected application ports
2.  Port monitoring
3.  User-defined variables


 vVIRTUALtarget emulates preemptive scheduling on a multicore platform
1. Multiple cores are simulated truly concurrently, enabling a performance gain by parallelization
2. Synchronization barriers align core clocks and simulation time
3. Code execution time is NOT based on simulation host CPU time
4. Instead, it is based on the annotated time
5. Platform emulation provides special code instrumentation callouts for time annotation