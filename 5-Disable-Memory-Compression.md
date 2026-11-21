`Disable-MMAgent -MemoryCompression`

Memory compression is a technique to lower the system's memory usage and gives you more usable memory at the cost of slightly less performance.

This lowers performance as it takes cpu cycles to compress and decompress memory. The downside of disabling it is a bit more ram usage, so it's better to leave it on if you have very little ram.

You can see how many cpu cycles it's using with Procexp from sysinternals, and check if it's on with `Get-MMAgent`.

https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer
