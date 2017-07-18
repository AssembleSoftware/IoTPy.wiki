STREAMS
A stream is a sequence of arbitrary length. A stream is modified only by appending values to the end of the sequence. The elements in a stream cannot be modified. At any point in a computation the value of a stream is either an ordered list or a NumPy array containing the elements that have been added to the stream in the order in which they were added. You treat a stream as an unbounded list or array. Later, we will see how stream memory is managed.

An example of a stream is a sequence of measurements made by a sensor. As time progresses the sensor may append new measurements to the end of the sequence. Measurements that are already in the stream cannot be modified.

A stream can be timestamped. We use the convention that the zeroth column in a NumPy array representing the stream contains timestamps for the stream. Each row of the array is a measurement or data item, and the zeroth column can be the timestamp for that data item. We can use the same convention for lists or use a named tuple called TimeAndValue with timestamp and value fields.

AGENTS
Streams are created by sources, such as sensors, and streams are read and modified by agents. An arbitrary number of agents can read a stream. Each stream is modified by exactly one agent.
