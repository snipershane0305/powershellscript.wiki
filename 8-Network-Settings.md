**MOST OF THESE ARE CHANGES TO THE TCP PROTOCOL, GAMES RARELY USE TCP**

https://en.wikipedia.org/wiki/TCP_congestion_control

https://en.wikipedia.org/wiki/Transmission_Control_Protocol

The script checks the current state of each setting and only changes the ones that are different.

`netsh int tcp set global rss=enabled`

`Enable-NetAdapterRss`

Allows multiple cores to handle network data.

https://learn.microsoft.com/en-us/windows-hardware/drivers/network/introduction-to-receive-side-scaling

`netsh int teredo set state disabled`

`netsh int 6to4 set state disabled`

`netsh int isatap set state disabled`

Teredo, 6to4, and ISATAP are all ways to use IPv6 over an IPv4 network (tunneling). Just use IPv4 or native IPv6 as these negatively affect performance and add network traffic you don't need.

https://en.wikipedia.org/wiki/Teredo_tunneling

`netsh int tcp set global ecncapability=enable`

`Set-NetTCPSetting -SettingName internet -EcnCapability enabled`

Better for congestion control.

https://en.wikipedia.org/wiki/Explicit_Congestion_Notification

`netsh int tcp set global rsc=disabled`

`Set-NetOffloadGlobalSetting -ReceiveSegmentCoalescing Disabled`

`Disable-NetAdapterRsc`

RSC combines multiple received packets into one to save cpu time, but the packets get held until they can be combined which adds latency. Disabling it is better for latency but uses a bit more cpu.

https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh997024(v=ws.11)

`Set-NetOffloadGlobalSetting -PacketCoalescingFilter Disabled`

Better for latency.

Similar to ReceiveSegmentCoalescing.

`Enable-NetAdapterChecksumOffload`

Lets the network adapter calculate packet checksums in hardware instead of the cpu. The script only enables it on adapters where it's disabled or only partly enabled (Rx or Tx only).

# NetBIOS

`TcpipNetbiosOptions = 2` (Disable NetBIOS over TCP/IP on every adapter)

NetBIOS is an old name resolution and file sharing protocol that is noisy on the network and not needed on modern networks, modern windows file sharing works without it. Disabling it reduces network chatter and attack surface.

https://en.wikipedia.org/wiki/NetBIOS

# Hosts File

The script adds these to the hosts file (`C:\Windows\System32\drivers\etc\hosts`) so they resolve to `0.0.0.0` and can't connect:

`0.0.0.0 services.gfe.nvidia.com`

`0.0.0.0 inputsuggestions.msdxcdn.microsoft.com`