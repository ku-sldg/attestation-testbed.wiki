Network Layout

    The network layout consists of trusted (10.237.124.0/24) and untrusted (129.237.124.0/28) subnets.

    3.1 veritas - Network gateway with dual-homed NICs for trusted and untrusted networks
        untrusted interface - enp6s4 - 129.237.124.2
        trusted interface - br0 (bridge with enp0s25) - 10.237.124.1

    3.2 xen
        trusted interface - br0 (bridge with enp0s25) - 10.237.124.4

    3.3 validity
        trusted interface - enp0s31f6 - 10.237.124.2

    3.4 honesty
        trusted interface - enp0s31f6 - 10.237.124.3

    3.5 red1
        trusted interface - eth0 - 10.237.124.5

    3.6 red2
        trusted interface - eth0 - 10.237.124.6

    3.7 vtpm0
        trusted interface - enp1s0 - 10.237.124.50

    3.8 vtpm1
        trusted interface - enp1s0 - 10.237.124.51

    3.9 ub0
        trusted interface - eth0 - 10.237.124.52

    3.10 ub1
         trusted interface - eth0 - 10.237.124.53

    3.11 ub2
         trusted interface - eth0 - 10.237.124.54

    3.12 xvm0
         trusted interface - eth0 - 10.237.124.100

    3.13 armoredpdu
         trusted interface - eth0 - 10.237.124.7