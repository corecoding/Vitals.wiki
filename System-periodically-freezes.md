Vitals uses asynchronous file reading to help prevent your system from lagging on every refresh. Occasionally reports come in where a system will pause at the same rate as the "seconds between updates" interval.

A very small percentage of hardware appears to not like regular polling to the "files" in the `/proc` or `/sys` folders. The combination of the hardware and/or kernel will cause the system to pause while reading values. Unfortunately, I do not have access to hardware that exhibits this behavior, and am unable to provide a fix. This issue will require community support.

In the meantime, you can go to Vitals preferences and try turning off each sensor type one by one, which has had reports of success.