Vitals uses asynchronous file reading to help prevent your system from lagging on every refresh. Occasionally reports come in where a system will pause at the same rate as the "seconds between updates" interval.

There are three solutions that have worked for others, and may work for you too.

1. Try increasing the "seconds between updates" setting. Generally, 1 or 2 second updates can be aggressive and if the round trip of data gathering hasn't finished, and another starts, the system could become backed up while reading sensor values.

2. A very small percentage of hardware appears to not like regular polling to the "files" in the `/proc` or `/sys` folders. The combination of the hardware and/or kernel will cause the system to pause while reading values. You can go to Vitals preferences and try turning off each sensor type one by one, which has had reports of success.

Unfortunately, I do not have access to hardware that exhibits this behavior, and am unable to provide a fix. This issue will require community support.

