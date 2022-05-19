If sensor information is not available in /proc or /sys, the answer is unfortunately no. Vitals uses asynchronous file reading to help prevent your system from lagging on every refresh. Executing a command line utility would cause unresponsiveness and is not something I want Vitals to inherit.

If you have an AMD, please chime in here if relevant https://github.com/corecoding/Vitals/issues/124
