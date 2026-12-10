# Networking: switching, routing, and gateways

I do not need to design a network. I need to understand why `ping` works between two machines and why it says `Network is unreachable` between two others. Every “the app is running but I cannot open it” bug eventually walks through this.

## One network: switching

Two computers on the same network can talk directly. I give each one an address in the same range.

```text
Network 192.168.1.0/24

  A 192.168.1.10          B 192.168.1.11
        eth0 ------ switch ------ eth0
```

On each machine the interface (the network card, here `eth0`) has to be up. I look at it with:

```bash
ip link
```

`state UP` means the card is on. Then I assign an address:

```bash
ip addr add 192.168.1.10/24 dev eth0
```

The `/24` is the size of the network. `/24` means the first three numbers (`192.168.1`) identify the network, and the last number identifies the machine. `192.168.1.10` and `192.168.1.11` are neighbours. They share `192.168.1.0/24`.

From A:

```bash
ping 192.168.1.11
```

A reply with a time in milliseconds means the path works. A switch (or a simple virtual network that behaves like one) forwards frames between machines on that one network. No router is involved. This is switching.

`ip addr` shows addresses. `ip link` shows the cards. I check the card first, then the address.

## Two networks: routing

```text
192.168.1.0/24                         192.168.2.0/24

A .10        B .11                    C .10        D .11
  eth0 ------+------ router ------+------ eth0
             192.168.1.1          192.168.2.1
```

A and B can still ping each other. C and D can still ping each other. A cannot reach C by shouting on the local network, because C is not on `192.168.1.0/24`. A needs a route: “to reach `192.168.2.0/24`, send the packet to the router at `192.168.1.1`.”

On A:

```bash
ip route add 192.168.2.0/24 via 192.168.1.1
```

I look at the table:

```bash
ip route
```

The older `route` command shows the same idea in columns: destination, gateway, genmask, flags, interface. A route to another network has a gateway and a `UG` flag (up, gateway).

The router has an address on each side: `192.168.1.1` facing A and B, `192.168.2.1` facing C and D. C needs the matching route in the other direction, or the reply can never come home:

```bash
ip route add 192.168.1.0/24 via 192.168.2.1
```

A route is one way until I add the return path. I forgot this constantly at the start. Ping needs both directions.

## The default gateway

I can add a route for every network on the internet. I will not. A default route means “if no more specific route matches, send it here.”

```bash
ip route add default via 192.168.1.1
```

In the table this shows up as `default` or as `0.0.0.0`. The mask of a default route is `0.0.0.0`, which matches every address. The gateway is the router that knows how to go further, toward the internet or toward other internal networks.

More specific routes win. If I have both of these:

```text
192.168.2.0/24 via 192.168.1.1
default        via 192.168.1.1
```

A packet for `192.168.2.10` uses the specific route. A packet for `172.217.194.10` (a public address) uses the default route.

I can point one network at a different gateway than the default. That is how I send “lab network” one way and “everything else” another way:

```bash
ip route add 192.168.1.0/24 via 192.168.2.2
ip route add default via 192.168.2.1
```

## When the router is just another Linux machine

The router in front of me is often just a Linux machine with two interfaces.

```text
A 192.168.1.5                         C 192.168.2.5
        |                                    |
        eth0                                 eth0
        |                                    |
        +---- B eth0 192.168.1.6
              B eth1 192.168.2.6
```

A is on `192.168.1.0/24`. C is on `192.168.2.0/24`. B has a foot in both. If A tries `ping 192.168.2.5` with no route, the error is `Network is unreachable`. The address is fine. A has no idea where to send it.

On A, tell it to use B:

```bash
ip route add 192.168.2.0/24 via 192.168.1.6
```

On C, tell it how to reply:

```bash
ip route add 192.168.1.0/24 via 192.168.2.6
```

That is not enough. Linux, by default, does **not** forward packets that are just passing through. B will receive A’s packet on eth0 and drop it instead of sending it out eth1. I check the switch:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

`0` means forwarding is off. `1` means it is on. Turn it on for this boot:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

That file is a kernel setting, so writing it needs root. To keep it after a reboot I set this in `/etc/sysctl.conf`:

```text
net.ipv4.ip_forward = 1
```

Then `ping 192.168.2.5` from A gets replies. The TTL in the reply is a hop counter. It drops by one at each router. I only care that a reply arrived.

## Commands I want in my fingers

| Question | Command |
| --- | --- |
| Is the network card up? | `ip link` |
| What address does it have? | `ip addr` |
| Add an address | `ip addr add 192.168.1.10/24 dev eth0` |
| Where do packets go? | `ip route` |
| Add a route to one network | `ip route add 192.168.2.0/24 via 192.168.1.1` |
| Send everything else to one router | `ip route add default via 192.168.1.1` |
| Will this Linux box forward packets? | `cat /proc/sys/net/ipv4/ip_forward` |

## How I debug “network is unreachable” and “no route to host”

1. `ip addr` on both sides. Are the addresses in the ranges I think?
2. Same `/24`? Then they should ping with no extra route. If they cannot, I check `ip link` and whether both machines are actually on that network.
3. Different networks? `ip route` on the sender must contain the destination network or a default route.
4. `ip route` on the destination must be able to send the reply back.
5. If a Linux machine sits in the middle, `ip_forward` must be `1`.
6. Only then do I blame a firewall.

Names such as `db` or `google.com` are a different step. Ping to an IP tests the route. Ping to a name tests the route **and** DNS. I test the IP first. DNS is the next note.
