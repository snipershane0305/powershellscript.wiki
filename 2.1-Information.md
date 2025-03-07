Before we talk about the changes we need to understand WHAT we are changing, you should understand what instructions, frequency, clockspeed/ticks, timers, and IRQ's (Interrupt Requests) are and what they do.

# Instruction Execution

First we need to know what an instruction is and how a cpu executes them.

The pipeline of a cpu works like this, a program sends an instruction (usually x86 assembly code) to the cpu, then that instruction is decoded with a decoder, then turned into micro operations, then those micro operations are executed in execution units.

For a more detailed explaination I really enjoyed Ben Eaters youtube channel as its very interesting and informative.

https://www.youtube.com/@BenEater

https://www.youtube.com/watch?v=jC_z1vL1OCI

https://en.wikipedia.org/wiki/Assembly_language

https://en.wikipedia.org/wiki/X86_instruction_listings

# CPU clock cylces

A cpu executes these instructions at a clock frequency, this is the "speed" of the cpu and is rated in hertz or cycles, hertz describe how many times something is done within a real second, for example 1 Hz (hert) is one time a second, 1 KHz (kilo hertz) is 1000 times a second, 1 MHz (megahertz) is 1000000 times a second and 1 GHz (gigahertz) is 1000000000 times a second, cpus are usually in the GHz range (billions of hertz).

https://en.wikipedia.org/wiki/Hertz

# Timers and Interrupts

Timers are more complex but there are 2 options windows uses that we care about. The HPET (High Precision Event Timer) and TSC (Time Stamp Counter). If frequency determins how fast its executing instructions, the timer is kind of how cpu keeps track of time because a cpus frequency is constantly changing so we need a timer such as TSC or HPET to keep the synchronization as timing is very important when modern cpus operate in this BILLIONS of times a second. Onto the HPET, this timer as the name suggest is very precise usually at 14.32 MHz (14.32 MILLION times a second), with this percision comes greater resource cost to use it, the HPET is physically located in the motherboards chpiset and is physically far from the cpu. TSC is an older timer and is physically located in the cpu cores themselves, even though this timer is only 10 Mhz since its much closer to the cpu the latency is MUCH lower with lower frame times in games and isn't as resourse intensive so its better for older machines that need lower head room. For more indepth numbers are benchmarks check out these posts.

https://en.wikipedia.org/wiki/High_Precision_Event_Timer

https://www.overclockers.at/articles/timerbench-ein-benchmark-fuer-windows-timer

https://sites.google.com/view/melodystweaks/misconceptions-about-timers-hpet-tsc-pmt

Now for IRQ's and DPC's (Interrupt Requests and Deferred Procedure Call) as these are very important on the software side of things. In windows a process or program will use an IRQ to ask to get time to execute code on a cpu core. A cpu core cannot run 2 processes/programs at the same time as a execution unit can only work on one micro operation per clock, this is why modern or workstation cpus have more cores as this helps multitasking and the cpu frequency are higher as this improves how fast a single cpu core can switch to another process/program or other micro operation to execute code. So when a process/program is using a cpu core and there are no more available, a process will request to interrupt that process/program so it can get time to execute instructions, this is why you want to try having less background processes/programs as they can cause IRQ's and will increase latency and stuttering in games. DPC's are further explained by this article.

https://en.wikipedia.org/wiki/Deferred_Procedure_Call

# Timer Comparison

**HPET**

![HPET](https://github.com/snipershane0305/powershellscript/blob/main/images/HPET.png)

**TSC**

![TSC](https://github.com/snipershane0305/powershellscript/blob/main/images/TSC.png)

When using TSC I see FAR better frametime consistancy AND, as expected, consistantly lower cpu usage all while not losing any fps.