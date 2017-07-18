Each source, such as the program that obtains data from a sensor, runs in its own thread. The thread reads data from an external device, such as a sensor, and appends the data to a stream. A source thread must be started (thread.start()). Sources may execute forever, but source threads can also be joined.

Agent execution is managed by a compute engine which runs in its own thread. The compute engine can be started (compute_engine.start()) and stopped (compute_engine.stop()). Usually, the compute engine executes forever and is not stopped.

When an application is run across multiple processes, each process has its own compute engine. Starting (or stopping) the compute engine on the main process causes all compute engines to start (or stop).

You can specify an assembly of streaming modules to execute in a single process or multiple processes in a shared-memory machine or on a distributed system. The plumbing (connectivity) code required to distribute an assembly of modules across multiple processes is handled by the package.

You start an application by starting each of the source threads and starting the compute engine. The order of starting threads doesn't matter. 