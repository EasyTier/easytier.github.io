# About P2P

## What is P2P?

An analogy first: **a relay is like a parcel hub** — the parcel must first go to the hub and then be forwarded to the recipient; **P2P is two people handing something over directly**, with nobody in between.

In EasyTier:

- **P2P** (Peer-to-Peer) means **a direct link between two nodes**: data goes straight from one node to the other.
- **Relay** means the traditional "client-server" forwarding: data is first sent to a relay node, which forwards it to the target.

| Dimension  | Direct P2P                     | Relay                          |
| :--------- | :----------------------------- | :----------------------------- |
| Data path  | node ⇄ node                    | node → relay node → node       |
| Latency    | depends on the physical link between the two points | sum of both ends' latency to the relay; usually higher |
| Bandwidth  | depends on both nodes' bandwidth limits | limited by the relay's bandwidth and load |
| Cost       | no extra server needed         | needs a relay node both sides can reach |
| Stability  | affected by NAT mapping expiry and link jitter | keeps working when mappings change, but depends on the relay being online |

In EasyTier every node is both "server" and "client" — as long as it can reach any node in the virtual network, it can join, with no fixed central server.

::: tip Key takeaways

1. **Whether you get a direct link depends on both sides' NAT / firewall types**, and on both ends using the same address family (both IPv4 or both IPv6).
2. **Failure doesn't break anything**: EasyTier falls back to the relay (depending on your relay node setup); you only pay more latency and the relay's bandwidth.
3. **A direct link doesn't mean it's faster**: it only removes the relay hop. If the path itself detours or drops packets, it can be worse than the relay.
4. **To improve the odds**: enable IPv6 or open firewall ports first — see [P2P Optimization](/en/guide/network/p2p-optimize).

:::

### Advantages of P2P

- **Lower cost**: no relay server to buy, which saves a recurring expense.
- **Lower latency**: traffic takes no detour and queues nowhere; in most cases latency is below the relay.
- **Higher bandwidth**: the relay node's bandwidth and load are no longer shared — the ceiling is higher. How much you actually get still depends on both ends' upstream and your ISP's policy (see below).

### Common misconception: P2P doesn't mean faster

Many people assume that "once hole punching succeeds and the state turns P2P, speed must be high and latency must be low". **This is the easiest trap to fall into.**

P2P solves exactly one thing — "traffic doesn't pass through a third party". It does not make the link itself better, and the routes on the public internet are laid by the carriers:

- **Cross-carrier**: the interconnect between China Telecom and China Unicom is already tight; a direct path often detours through a provincial interconnection point, and the resulting latency can be higher than a relay in a multi-homed datacenter.
- **Cross-border / long distance**: physics wins — a direct path that goes the long way around still loses to a well-placed node nearby.
- **Home upstream is small**: you bought "gigabit downlink", but the uplink is often only 30–50 Mbps (about 4–6 MB/s). On a direct link, the upstream is the ceiling.
- **ISPs throttle**: in most cases carriers apply QoS shaping to large flows and long-lived connections, and P2P traffic is easy to identify and suppress. It is worst at peak hours — latency looks fine, but throughput won't go up and packet loss rises.

So "is it fast" has to be split into three metrics, and P2P doesn't decide all of them:

| Metric          | Does P2P improve it? | Why                                                                                    |
| :-------------- | :------------------- | :------------------------------------------------------------------------------------- |
| Latency         | **Not necessarily**  | Within one carrier, skipping the relay hop and queues can help — but it can't beat poor cross-carrier interconnect |
| Bandwidth       | **Not necessarily**  | No longer capped by the relay node, but still capped by both ends' bandwidth (upstream especially) and ISP throttling |
| Loss / jitter   | **Not necessarily**  | Entirely a property of the link between the two ends, and it is affected by ISP QoS on consumer broadband |

A typical case: one side on China Telecom, one on China Unicom (even in the same city). The direct path often detours through a provincial interconnection point, coming out at 80 ms with jitter; a relay in a multi-homed BGP datacenter might sit at a steady 20 ms. Here the "P2P direct link" is the worse outcome.

::: tip Conclusion
**P2P is a cost-saving design; it makes no promise of being faster.** For latency-sensitive workloads (games, remote desktop), judge by **measured latency and packet loss**, not by "whether it turned into p2p".

**If it's connected but slow, check two things first**: whether the home upstream is saturated, and whether the ISP is throttling — testing again at another time of day or on another line usually tells you which.

EasyTier also offers latency-first routing (the `latency_first` option): when enabled it picks the path by measured latency, even if that path goes through a relay.
:::

## A few terms first

These come up again and again — just get familiar with them. **It's fine if they don't click on the first pass; keep reading, they get explained when used.**

| Term                        | In one sentence                                                                                     |
| :-------------------------- | :-------------------------------------------------------------------------------------------------- |
| **Public / private address** | A public address is unique worldwide and anyone can reach it; a private one (e.g. `192.168.x.x`, `10.x.x.x`) only works inside your LAN and must be "translated" by the router before going out. |
| **Port**                    | The number that distinguishes services on one device (0–65535) — think "room number inside the street address". EasyTier uses 11010–11013 by default. |
| **NAT mapping**             | A temporary "outward window" the router opens for a connection: private `address:port` ↔ public `address:port`. |
| **Session / state table**   | The router's and firewall's ledger of "who has talked to whom"; only replies that match an entry are let in, and entries expire. |
| **Hole punching**           | Both sides send packets to each other at the same time, poking a temporary opening in their NAT / firewall. |
| **STUN**                    | A protocol that lets a device ask "what do I look like on the public internet"; EasyTier uses it to determine the NAT type. |
| **CGNAT**                   | Carrier-grade NAT — a whole neighbourhood shares a few public addresses. The carrier layer usually only translates addresses without strict filtering, so a strict type you measure usually comes from the firewall on your own router or device — though we can't rule out that the ISP really is filtering strictly. |
| **Relay**                   | A third-party node forwards your traffic; in EasyTier this is usually another node in the network.   |
| **Virtual IP**              | The `10.x` address EasyTier assigns to each node. That's what you talk to; whether the underlying path is direct or relayed is EasyTier's business. |

## How does P2P relate to NAT?

In one sentence: **NAT and firewalls decide whether others can push data to you at all, and that decides whether a direct link is possible.**

- Both sides have a publicly reachable address and neither blocks inbound → **direct connection**.
- At least one side lets hole punching through its NAT / firewall → **direct connection after punching**.
- Both sides are symmetric NAT → punching almost never works; most of the time you stay on the relay.

If it doesn't work, EasyTier still keeps you connected through a relay node — just with higher latency and lower bandwidth.

::: warning Note
Both IPv4 and IPv6 can build P2P, but **both sides must use the same address family**: one end IPv4-only and the other IPv6-only cannot connect directly, and needs a relay node holding both families to bridge them.
:::

::: tip Note
The NAT / firewall type only decides **how hard it is to connect**, not how good the connection is afterwards; and no combination comes with a 100% guarantee.
:::

## Basics: NAT and NAPT

**NAT** (Network Address Translation) swaps private addresses for public ones so that LAN devices can reach the internet and many devices can share a few public addresses — the core trick that eased IPv4 exhaustion.

**NAPT** (Network Address Port Translation, also called NAT-PT / PAT) translates ports as well: multiple private devices can share **different ports of the same public address**.

::: tip Note
Everyday "home router internet" is almost always NAPT (both address and port translated); IPv6 normally has no NAT at all, with each device holding a public address directly (unless the ISP or router enables NAT66).
:::

## What NAT types are there, and what do they mean?

The same router can be relaxed or picky about inbound connections. There are only two dimensions:

| Dimension            | What it describes                                                        | Values                                          |
| :------------------- | :----------------------------------------------------------------------- | :---------------------------------------------- |
| Mapping              | How a private `address:port` becomes a public `address:port` — does the rule change with the peer? | Endpoint-independent / address-dependent / address-and-port-dependent |
| Filtering            | Which external `address:port` may send packets in                        | Endpoint-independent / address-dependent / address-and-port-dependent |

Translating the three values:

- **Endpoint-independent**: everyone is treated the same, no matter who they are — P2P's favourite.
- **Address-dependent**: only IPs I have contacted myself are allowed in.
- **Address-and-port-dependent**: both the IP and the port must match — the strictest.

::: tip Note

**The type you measure is the combination of every NAT and firewall on the path, taking the strictest layer** — if any layer filters by "address + port", the result is the strictest. That's why a home line often measures as NAT3: the carrier's NAT is relaxed, but the firewall on the ONT or your own router is strict, and the two stack up.

:::

The examples below use the same conventions throughout:

```text
Private address  192.168.1.1 (IPv4) / fd00::1 (IPv6)
Public address   120.120.120.120 (IPv4) / 240e:3fd8:256a:3367::1 (IPv6)
Service port     25565
Wildcard         x means any port
Symbols          ← connectable, ↚ not connectable
```

### Open Internet (public IP / direct mapping + endpoint-independent filtering)

No NAT at all, a public IP is held directly, and any external host may connect in:

```text
IPv4
120.120.120.120:25565 ← 111.111.111.111:x
120.120.120.120:25565 ← 222.222.222.222:x
120.120.120.120:25565 ← 333.333.333.333:x

IPv6
[240e:3fd8:256a:3367::1]:25565 ← [240e::1]:x
[240e:3fd8:256a:3367::1]:25565 ← [240e::2]:x
[240e:3fd8:256a:3367::1]:25565 ← [240e::3]:x
```

::: tip Note
Common on public IPs with the firewall already open, public IPs without a firewall, and cloud servers whose security group allows it.

**Your port is simply sitting on the public internet — anyone can knock.** This is the friendliest type for P2P: a node with a public address can be connected to directly, without even punching.
:::

::: danger Warning
**It is the easiest type to build P2P with, and also the most dangerous one.** A public address and port open to the entire internet means:

- Anyone can connect to EasyTier's listening ports and try to join your virtual network; security rests entirely on the strength of the network name and password — use a long random password, not a weak one.
- **Measuring this type in EasyTier means your firewall does not block inbound on any port** — it isn't only 11010 that is open; the machine is fully exposed to the internet.
- If you set the device as DMZ or open all ports "to make direct connections easier", what gets exposed is not just EasyTier but the whole host and the network behind it.
- Such nodes are scanned, brute-forced and flooded more often; open only the necessary ports in the security group or firewall, and restrict source addresses where possible.

For anything security-sensitive, prefer the relay for one extra layer of isolation rather than exposing the host to the public internet just to get a direct link.
:::

### No Pat NAT (Basic NAT / endpoint-independent mapping + endpoint-independent filtering)

Only the address is translated, not the port — so the port the outside world sees is the one you use:

```text
IPv4
192.168.1.1:25565 ← 120.120.120.120:25565 ← 111.111.111.111:x
192.168.1.1:25565 ← 120.120.120.120:25565 ← 222.222.222.222:x
192.168.1.1:25565 ← 120.120.120.120:25565 ← 333.333.333.333:x

IPv6
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:25565 ← [240e::1]:x
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:25565 ← [240e::2]:x
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:25565 ← [240e::3]:x
```

::: tip Note
Common on some enterprise routers, cloud servers (security group fully open) and campus networks. It is essentially a plain address swap, so P2P behaves almost like the open internet type — and so does the risk.
:::

::: danger Warning
**It is as dangerous as the open internet type.** Basic NAT only turns private addresses into public ones: ports are preserved and inbound is not filtered by source. As soon as one outbound flow creates the mapping, the port is effectively opened straight onto the internet:

- Anyone scanning that port can walk in, and any vulnerability or weak password in the service is exposed as-is.
- Don't relax because "there's at least a layer of NAT": this NAT only changes addresses, it provides no isolation.
- If you need to expose a service, add a strong password and access control; if you don't, put the machine behind a stateful firewall.
:::

### Full Cone NAT (NAT1 / endpoint-independent mapping + endpoint-independent filtering)

Address and port are both translated, but **the result is fixed once created**:

```text
IPv4
192.168.1.1:25565 ← 120.120.120.120:35565 ← 111.111.111.111:x
192.168.1.1:25565 ← 120.120.120.120:35565 ← 222.222.222.222:x
192.168.1.1:25565 ← 120.120.120.120:35565 ← 333.333.333.333:x

IPv6
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ← [240e::1]:x
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ← [240e::2]:x
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ← [240e::3]:x
```

::: tip Note
The policy: I opened port 25565 inside, it is mapped to public 35565, and **any external address, any port** can connect in.

This is the ideal NAT type for P2P — once it has sent a single packet to a peer, that peer can follow the fixed mapping back.
:::

::: warning Note

While the mapping exists, anyone who knows that public port can connect in; don't expect it to provide isolation.
:::

### Restricted Cone NAT (NAT2 / endpoint-independent mapping + address-dependent filtering)

One restriction on top of full cone: only **IPs I have contacted myself** may connect in.

```text
IPv4
192.168.1.1:25565 ← 120.120.120.120:35565 ← 111.111.111.111:x
192.168.1.1:25565 ← 120.120.120.120:35565 ↚ 222.222.222.222:x
192.168.1.1:25565 ← 120.120.120.120:35565 ↚ 333.333.333.333:x

IPv6
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ← [240e::1]:x
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ↚ [240e::2]:x
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ↚ [240e::3]:x
```

::: tip Note
The policy: I opened port 25565 inside; the NAT remembers the IPs I contacted, and only those IPs can connect in, from any port (in the example, 111.111.111.111 and 240e::1).
:::

::: warning Note

While the mapping exists, anyone who knows that public port **and** whose IP I have contacted can connect in. It is safer than the previous types, but still worth watching.
:::

### Symmetric Firewall (direct mapping + address-and-port-dependent filtering)

Like the open internet type it does no address translation, but the device's firewall blocks inbound, so nobody can connect in:

```text
IPv4
120.120.120.120:25565 ↚ 111.111.111.111:x
120.120.120.120:25565 ↚ 222.222.222.222:x
120.120.120.120:25565 ↚ 333.333.333.333:x

IPv6
[240e:3fd8:256a:3367::1]:25565 ↚ [240e::1]:x
[240e:3fd8:256a:3367::1]:25565 ↚ [240e::2]:x
[240e:3fd8:256a:3367::1]:25565 ↚ [240e::3]:x
```

::: tip Note
Common on public IPs with a firewall, cloud servers (security group not opened), and IPv6 hosts with a firewall running.

It is really the **"public version" of port-restricted cone NAT**: the mapping is fixed and inbound is filtered by "address + port" in the same way; the only difference is that it does no address translation. That is why these two rows are identical in the difficulty table.

The good news is that it is the easiest to fix: **allow EasyTier's listening ports (e.g. 11010) on the firewall and the filtering is gone**, turning it straight into the open internet type. The price is that the machine really is exposed to the public internet, with the same security requirements as the open internet type. See [P2P Optimization](/en/guide/network/p2p-optimize) for the how-to.

By the way: **if you already allowed 11010 and still measure this type, that is normal** — the probe uses a random port (see "Type reference" below); real traffic goes over 11010 and P2P still forms.
:::

### Port Restricted Cone NAT (NAT3 / endpoint-independent mapping + address-and-port-dependent filtering)

One notch tighter than restricted cone: the **external port** must match too.

```text
IPv4
192.168.1.1:25565 ← 120.120.120.120:35565 ← 111.111.111.111:11010
192.168.1.1:25565 ← 120.120.120.120:35565 ↚ 111.111.111.111:22020
192.168.1.1:25565 ← 120.120.120.120:35565 ↚ 222.222.222.222:x

IPv6
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ← [240e::1]:11010
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ↚ [240e::1]:22020
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ↚ [240e::2]:x
```

::: tip Note
The policy: I opened port 25565 inside; only the IP + port I have contacted may connect in (in the example, 111.111.111.111:11010 and [240e::1]:11010).

Home broadband usually measures as this type, and the **cause is often misunderstood**: the carrier's NAT (CGNAT included) normally only translates addresses with a source-independent mapping, which is effectively full cone. What drags the result to NAT3 is the **firewall filtering by "address + port"** on the router or on the device itself. Address translation plus strict filtering is what port-restricted cone really is.

Between two such devices, **simultaneous** outbound packets to each other are enough to punch through.
:::

### Symmetric Easy Increase / Decrease NAT (NAT4E / address-and-port-dependent mapping + address-and-port-dependent filtering)

One more restriction on top of port-restricted cone: **every new destination gets a new public port**, but the change is regular — usually a fixed step up, sometimes down, rather than random:

```text
IPv4
192.168.1.1:25565 ← 120.120.120.120:35565 ← 111.111.111.111:11010
192.168.1.1:25565 ← 120.120.120.120:35566 ← 222.222.222.222:22020
192.168.1.1:25565 ← 120.120.120.120:35567 ↚ 111.111.111.111:33030
192.168.1.1:25565 ← 120.120.120.120:35568 ↚ 333.333.333.333:x

IPv6
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35565 ← [240e::1]:11010
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35567 ← [240e::2]:22020
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35569 ↚ [240e::1]:33030
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:35571 ↚ [240e::3]:x
```

::: tip Note
The address and port pairs listed above are the mappings created for different destinations; each new destination gets a new port.

**Increasing and decreasing differ only in direction**: some ports step up (35565 → 35566…), some step down (35568 → 35567…). The pattern is equally predictable and the difficulty is identical, so they are treated as one class, called **NAT4E**.

Because the next port can be computed and packets sent ahead of time, it is easier than a symmetric NAT with random ports — that is the difference between "moderate" and "very hard" in the difficulty table.
:::

### Symmetric NAT (NAT4 / address-and-port-dependent mapping + address-and-port-dependent filtering)

On top of the increasing / decreasing type, the port is no longer regular — it becomes **random**:

```text
IPv4
192.168.1.1:25565 ← 120.120.120.120:66534 ← 111.111.111.111:11010
192.168.1.1:25565 ← 120.120.120.120:32768 ← 222.222.222.222:22020
192.168.1.1:25565 ← 120.120.120.120:26984 ↚ 111.111.111.111:33030
192.168.1.1:25565 ← 120.120.120.120:16489 ↚ 333.333.333.333:x

IPv6
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:55645 ← [240e::1]:11010
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:32478 ← [240e::2]:22020
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:43269 ↚ [240e::1]:33030
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:11443 ↚ [240e::3]:x
```

::: tip Note
The address and port pairs listed above are likewise mappings created for different destinations — only the ports are fully random.

The port cannot be guessed, so punching relies on blind guessing or more elaborate algorithms. This is the worst type for P2P.
:::

### Blocked

The firewall is extremely strict and drops all inbound traffic:

```text
IPv4
192.168.1.1:25565 ← 120.120.120.120:66534 ↚ any IP : any port

IPv6
[fd00::1]:25565 ← [240e:3fd8:256a:3367::1]:55645 ↚ any IP : any port
```

::: tip Note
Every inbound connection is dropped; a direct link is impossible and only the relay works.
:::

### Type reference

How the `nat_type` values shown by `easytier-cli` map to the names used here:

| `nat_type`          | Name in this page     | Alias     | Mapping                        | Filtering                  |
| :------------------ | :-------------------- | :-------- | :----------------------------- | :------------------------- |
| `OpenInternet`      | Open Internet         | —         | Direct mapping                 | Endpoint-independent       |
| `NoPat`             | Basic NAT             | Basic NAT | Endpoint-independent           | Endpoint-independent       |
| `FullCone`          | Full Cone NAT         | NAT1      | Endpoint-independent           | Endpoint-independent       |
| `Restricted`        | Restricted Cone NAT   | NAT2      | Endpoint-independent           | Address-dependent          |
| `SymmetricFirewall` | Symmetric Firewall    | —         | Direct mapping                 | Address-and-port-dependent |
| `PortRestricted`    | Port-Restricted Cone NAT | NAT3   | Endpoint-independent           | Address-and-port-dependent |
| `SymmetricEasyInc`  | Symmetric Inc. / Dec. NAT | NAT4E | Address-and-port-dependent (predictable) | Address-and-port-dependent |
| `Symmetric`         | Symmetric NAT         | NAT4      | Address-and-port-dependent (random) | Address-and-port-dependent |
| `Blocked`           | Blocked               | —         | —                              | Everything dropped         |

::: tip Note
EasyTier determines these types with STUN (over IPv4 UDP): it asks a public server "what public address:port do I look like", then probes repeatedly with different destination addresses and ports, comparing whether the mapping changes with the destination and whether replies are let in.

So the result describes **the moment of probing**: change the network, reboot the router or let the NAT table expire, and the type can change. It also only reflects the **UDP** side — the same node's TCP type can be completely different, so don't take one number as the whole story.

There is one detail that trips people up most: **the probe uses a random ephemeral port, not the listening ports you configured (11010 by default)**.

- **You only opened 11010 but measure port-restricted cone (NAT3) or symmetric firewall**: normal. The probe leaves from a random port and inbound to it is blocked by the default policy. That doesn't mean P2P is broken — real connections use 11010 and still get through.
- **You measure Basic NAT / full cone / open internet**: that random port is reachable from outside too, meaning the firewall isn't maintaining a port allowlist — be extra careful about security (see the warning on the open internet type above).

In one sentence: `nat_type` describes the treatment of the **probe port**, not of **your service ports**. To find out whether you actually have a direct link, look at `cost` from `easytier-cli peer`.
:::

## What is hole punching?

To understand hole punching, you first need to know what a **stateful firewall** does.

Firewalls speak of "inbound" and "outbound", but "direction" is just a protocol design concept — once a connection is established, data always flows both ways. So how does a firewall tell a reply from a packet someone shoved in?

With a **state table**: whenever a connection goes out, the firewall records it (source address:port, destination address:port, protocol); afterwards, any reply that matches an entry is treated as legitimate and let through.

An analogy: **the doorman only recognises people you have greeted first**. Whoever you talked to first is allowed to talk back.

Almost every NAT device ships with such a stateful firewall — the **symmetric firewall** described above is the classic example.

That gives the following three steps:

1. **A sends a packet to B's public address + port.** It may be dropped by B's firewall, but A's own firewall now records "I sent to B".
2. **B sends a packet to A from the same port.** B's firewall records "I sent to A" as well.
3. Now both ledgers **contain each other**, and packets from either side get through — a direct channel is open.

![A sends data to B](/assets/cn/aboutp2p1.png)

*A sends first, so A's firewall records an outbound session*

![B replies to A](/assets/cn/aboutp2p2.png)

*B replies from the same port, so B's firewall records one too*

![After the firewall](/assets/cn/aboutp2p3.png)

*Both sides have state, and the path is open in both directions*

The temporary channel poked through the firewall (NAT) is the "hole". It has two important properties:

- **It takes two to tango**: the hole only appears on both sides if both ends send to each other at nearly the same time. That is "simultaneous punching".
- **It expires**: state entries age out in tens of seconds to a few minutes, and the hole closes with them, so the connection needs heartbeats; once the mapping changes, the old hole is gone.

::: tip How EasyTier does it
Who tells A "B's public address:port is …"? A relay node or a public shared node. They only **matchmake**: they exchange both sides' public mapping information and carry no user data. Once punching succeeds, traffic flows directly between the two nodes. That is also why EasyTier's public nodes are so lightly loaded when relaying that they can be shared for free.
:::

### UDP hole punching vs TCP hole punching

EasyTier supports both, and both are on by default.

- **UDP punching is the workhorse**: UDP needs no handshake, so you can send first and connect later, retry at will, and get better success rates and speed.
- **TCP punching is the fallback**: TCP requires a three-way handshake, so both sides must initiate at almost exactly the same time (two SYNs crossing on the wire); a slight timing error and it fails. The upside is that it gets through networks that only allow TCP.

UDP is preferred because it has no connection state and can retry different ports repeatedly, whereas a TCP attempt has to wait for a timeout — much more expensive. TCP handshakes are also easier for middleboxes to interfere with or reset, making them harder to establish and keep.

## How a P2P connection is established

Putting the pieces together, two nodes go from "strangers" to "direct link" in four steps:

1. **Discover each other**: a new node connects to a known node first (a public shared node, or one given with `-p`) and gets the list of other nodes in the network. Only control information is exchanged here.
2. **Exchange candidate addresses**: both sides report every address they might be reachable at — local interface addresses, the NAT-translated public address, IPv6 addresses — synchronised over the relay link.
3. **Try punching**: attempt the candidates pair by pair. What can connect directly connects directly; what needs punching gets simultaneous packets from both sides (UDP punching) or TCP punching.
4. **Pick the best and fall back**: on success, switch to the direct link and stop relaying user traffic; on failure, keep using the relay and retry periodically. When the environment changes (IPv6 becomes available, the NAT mapping refreshes), a node that was on the relay may upgrade to a direct link by itself.

::: tip Three conclusions

- **A direct link is negotiated, not configured**: the same pair of nodes can be direct at one moment and relayed the next, depending on time and network.
- **Being relayed is not a failure**: it keeps the network usable, at the cost of possibly higher latency and lower bandwidth.
- **There are switches if you want to change the behaviour**: `--p2p-only` forces direct links only, `--lazy-p2p` reduces background attempts — see [P2P Optimization](/en/guide/network/p2p-optimize).

:::

## P2P difficulty table

::: tip Note

**This table is for people who cannot change their network.** It assumes the NAT type is fixed by the carrier or the router and the firewall policy is not yours to change (school, office, dormitory, rented flat, carrier CGNAT all qualify). If you can open ports, add port mappings or change router settings, the "difficulty" here is irrelevant to you — just open the ports, as described in [P2P Optimization](/en/guide/network/p2p-optimize).

**How to read it**: like a map — find your type in the rows, the peer's type in the columns, and the cell where they meet is the difficulty for the two of you. The table is symmetric along the diagonal, so it doesn't matter which side is in the rows.

Rows are ordered by how strict the mapping and filtering are: the symmetric firewall holds a public address, but filters in the same way as port-restricted cone NAT, so it sits right before it.

Also, **every cell applies to a single protocol only**: NAT keeps separate mappings and filtering for UDP and TCP, and the same node can be a completely different type on each (UDP full cone while TCP is symmetric, for example).

:::

| Local ＼ Peer            | Open Internet | Basic NAT | Full Cone | Restricted Cone | Symmetric Firewall | Port-Restricted Cone | Inc. / Dec. | Symmetric | Blocked |
| :----------------------- | :-----------: | :-------: | :-------: | :-------------: | :----------------: | :------------------: | :---------: | :-------: | :-----: |
| **Open Internet**        | Easy          | Easy      | Easy      | Easy            | Easy               | Easy                 | Easy        | Easy      | Impossible |
| **Basic NAT**            | Easy          | Easy      | Easy      | Easy            | Simple             | Simple               | Simple      | Simple    | Impossible |
| **Full Cone NAT**        | Easy          | Easy      | Easy      | Easy            | Simple             | Simple               | Simple      | Simple    | Impossible |
| **Restricted Cone NAT**  | Easy          | Easy      | Easy      | Simple          | Simple             | Simple               | Simple      | Simple    | Impossible |
| **Symmetric Firewall**   | Easy          | Simple    | Simple    | Simple          | Normal             | Normal               | Moderate    | Hard      | Impossible |
| **Port-Restricted Cone** | Easy          | Simple    | Simple    | Simple          | Normal             | Normal               | Moderate    | Hard      | Impossible |
| **Symmetric Inc. / Dec.**| Easy          | Simple    | Simple    | Simple          | Moderate           | Moderate             | Moderate    | Very hard | Impossible |
| **Symmetric NAT**        | Easy          | Simple    | Simple    | Simple          | Hard               | Hard                 | Very hard   | Very hard | Impossible |
| **Blocked**              | Impossible    | Impossible| Impossible| Impossible      | Impossible         | Impossible           | Impossible  | Impossible| Impossible |

::: tip Note

| Difficulty | Meaning                                                                                          |
| :--------- | :----------------------------------------------------------------------------------------------- |
| Easy       | At least one side has a directly reachable public address; no punching needed                     |
| Simple     | One side initiating is enough; the other does not need to predict ports                           |
| Normal     | Both mappings are fixed but filtering is strict; simultaneous punching is required                |
| Moderate   | One or both ends change port on a regular basis; port prediction is needed                        |
| Hard       | Port prediction is needed and the success rate is low                                             |
| Very hard  | One end is random and the other is not fixed either; only the relay really works                  |
| Impossible | All inbound packets are dropped; no combination can build a direct link                          |

**Why are the "symmetric firewall" and "port-restricted cone NAT" rows identical?** Because they are two positions of the same thing: both have a fixed mapping, both filter strictly by "address + port", and they differ only in whether address translation happens. Hence the same difficulty, and the only real difference is **whether you can change it** — allowing EasyTier's ports on the firewall turns a symmetric firewall into the open internet type, whereas a home NAT has no such switch and can only be worked around with port mapping, which in turn requires a public address.

**Why is the "blocked" row and column entirely impossible?** Because it is not "hard to punch", it is **fundamentally unable to receive any inbound packet** — the other side's packets don't even match a state entry and are dropped. It shows up on very strict corporate and campus networks, and where an ISP blocks P2P outright. Only the relay works there.

:::

::: warning Note: treat UDP and TCP separately
NAT keeps a separate set of mapping and filtering rules for UDP and for TCP, and neither affects the other, so:

- The "easy / hard" values in the table describe **one protocol**, and are not a verdict on the whole link.
- Whether a direct link is possible depends on whether **any one protocol** can get through: if UDP fails, TCP punching is still a fallback, and one success is enough.
- The `nat_type` shown by `easytier-cli` comes from UDP-side STUN probing and is usually more optimistic than TCP — seeing "full cone" does not mean TCP is equally loose.
- When troubleshooting "UDP should work but there's no direct link", check whether TCP is blocked, and whether `--disable-udp-hole-punching` / `--disable-tcp-hole-punching` turned one path off (see [P2P Optimization](/en/guide/network/p2p-optimize)).

:::

::: tip Which band am I in?
Run `easytier-cli peer` and look at `cost` (`p2p` means direct, `relay` means relayed) and `nat_type` for each peer. The how-to and troubleshooting steps are in [P2P Optimization](/en/guide/network/p2p-optimize).
:::

## Why can't I establish a P2P connection?

If both ends only have ordinary NAT mappings with no extra filtering, punching should theoretically succeed almost 100% of the time. Real-world failures come from a handful of things that "take the edge off":

- **The mapping can't be guessed**: one side is a symmetric NAT, the public port changes every time, and the peer can't work out where to send.
- **Filtering is stricter than expected**: school and office firewalls are far stricter than a home router, and even a relaxed NAT can have every inbound packet dropped — that is the "blocked" type in the difficulty table; some ISPs also block P2P traffic outright.
- **The holes didn't open at the same time**: punching requires both ends to send nearly simultaneously, and a timing miss fails — which is why a few retries or a short wait sometimes fixes it.
- **The hole closed early**: state entries age out, and once the mapping changes the old hole is dead; the symptom is dropping back to the relay a few minutes after connecting.
- **The addresses don't match**: one end IPv4-only and the other IPv6-only — they aren't even in the same address space.

To find out which one applies, work through the checklist in [P2P Optimization](/en/guide/network/p2p-optimize).

## How to think about improving it

Whether P2P works comes down to three variables, and every optimisation works on one of them:

| Variable             | The problem it solves               | Why it decides the outcome                                     |
| :------------------- | :---------------------------------- | :------------------------------------------------------------- |
| Address reachability | Can the peer find you directly?     | A reachable address means no punching; without one, punching or relay only |
| Filtering looseness  | Can the peer's packets get in?      | The stricter the filter, the more it depends on port prediction and timing |
| Same address family  | Are both sides on the same addressing? | IPv4 and IPv6 cannot connect directly; a dual-stack node must bridge |

::: tip How to configure it
Flags, commands and troubleshooting steps are all in [P2P Optimization](/en/guide/network/p2p-optimize): the behaviour switches `--lazy-p2p` / `--need-p2p` / `--p2p-only`, the IPv4 and IPv6 setup, and the list of ports to open.
:::

::: warning Security reminder
Most ways to raise the P2P success rate — opening ports, port mapping, requesting a public address — amount to **exposing part of your internal network to the public internet**, which enlarges the attack surface. Think about three things before you start:

- **Open only the ports you need**; don't take the easy route of DMZ or mapping every port.
- **The virtual network password is the door key to your LAN** — make it long and random; a leaked password means your network is open to strangers.
- **Restrict source addresses** (security group allowlists, IPv6 firewalls trusting only a fixed prefix) blocks most scanning.
:::
