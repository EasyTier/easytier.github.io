# P2P Optimization

This page is only about **how**: how to control EasyTier's P2P behaviour, and how to improve the network environment so direct links are easier to establish. For the underlying concepts, what each NAT type means, and the difficulty table, see [About P2P](/en/guide/aboutp2p).

Everything below assumes **you can change things yourself**. If the NAT and firewall are not under your control (school, office, CGNAT and the like), most of it won't apply — check the difficulty table in [About P2P](/en/guide/aboutp2p) first to see how much room you have left.

## Check the current state

### Direct or relayed?

```sh
easytier-cli peer
```

Each line is a peer. Focus on these columns:

- **`cost`**: `p2p` means direct, `relay` means traffic goes through a relay.
- **`lat_ms` / `loss_rate`**: latency and packet loss — **these are what tell you whether it is fast**. `cost` being `p2p` only means traffic isn't relayed; it does not guarantee better speed (see "Common misconception" in [About P2P](/en/guide/aboutp2p)).
- **`nat_type`**: the type detected for that peer, e.g. `FullCone`, `PortRestricted`, `Symmetric`.

### What the NAT type means

How the `nat_type` values map to the names used in these docs and to the NAT1–NAT4 aliases, plus the pairwise difficulty, is covered in "Type reference" and "P2P difficulty table" in [About P2P](/en/guide/aboutp2p).

::: tip Note
**NAT types are computed per protocol**: `nat_type` reflects the UDP side only, and the same node's TCP type can be stricter (UDP NAT1 while TCP is NAT4 is common). So whether a direct link can be built depends on whether either UDP or TCP can get through.

One more thing: **the probe uses a random port**, not the listening port you opened. So "I only opened 11010, yet `nat_type` says port-restricted cone / symmetric firewall" is normal — real traffic goes over 11010 and still connects. To tell whether you actually have a direct link, look at `cost`, not `nat_type`.
:::

## Controlling P2P behaviour

By default EasyTier actively tries to build direct links to every ordinary peer in the background. If you don't want that, tune it with the flags below.

### On-demand hole punching: `--lazy-p2p`

By default EasyTier tries to punch holes to all peers. With `--lazy-p2p`, the node no longer punches in the background — **P2P is only built when there is real traffic to send to that peer**.

What you will see:

- Traffic goes through the relay first; route cost may be `2`.
- Once real traffic appears, a direct link is established and cost drops to `1`.

Good for:

- Many nodes, but they don't all need to reach each other frequently.
- Reducing background punching and idle resource usage.

### Prefer being connected directly: `--need-p2p`

`--need-p2p` tells other nodes "please build P2P with me first". Even if the other side has `--lazy-p2p` on, it will still connect to you.

Good for:

- Game servers / hosts, fixed entry nodes, latency-sensitive nodes.
- Forming a direct link quickly instead of waiting for the relay to "warm up".

### Fewer automatic attempts: `--disable-p2p`

`--disable-p2p` makes this node **opt out of ordinary automatic punching**:

- It no longer initiates P2P to ordinary nodes.
- Ordinary nodes won't initiate P2P to it either.
- It still builds P2P with nodes that have `--need-p2p` on.
- Traffic can still go through the relay, unaffected.

Good for:

- Wanting direct links only with a few key nodes.
- Turning P2P into an "on-demand allowlist".

### Direct links only: `--p2p-only`

`--p2p-only` requires all traffic to use established P2P links. If there is no direct link to a node yet, traffic to it is dropped — it will not fall back to the relay.

Good for: security-sensitive environments where all traffic must be end-to-end direct and must never be forwarded by a third-party relay.

::: warning Note
If you enable both `--lazy-p2p` and `--p2p-only`, the first attempt to reach a node without a direct link fails (because `p2p-only` forbids the relay); that failure triggers on-demand punching, and communication resumes once the link is up. So don't combine this with highly real-time workloads; if you need low latency, enable `--need-p2p` on the target node to establish the link in advance.
:::

### Which combination to use

| What you want                                             | Recommended flags                 |
| :-------------------------------------------------------- | :-------------------------------- |
| Many nodes, save resources, don't mind the first packet going through the relay | `--lazy-p2p`   |
| I'm the server / host, want others to connect to me quickly | `--need-p2p`                     |
| P2P only with specific nodes, don't want to be bothered     | `--disable-p2p` + `--need-p2p`    |
| Stay quiet, relay only, no P2P at all                       | `--disable-p2p` (without `--need-p2p`) |

### Disabling specific hole-punching methods

If one method keeps failing or is unstable on your network, disable it on its own so it stops wasting resources.

| Flag                          | Effect                                        | When to use                                                                                                                                                            |
| :---------------------------- | :-------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--disable-udp-hole-punching` | Disable UDP hole punching entirely            | Networks that block UDP outright (e.g. some corporate firewalls), or where UDP punching keeps failing                                                                  |
| `--disable-tcp-hole-punching` | Disable TCP hole punching entirely            | TCP hole punching is unstable on your network                                                                                                                          |
| `--disable-sym-hole-punching` | Disable UDP punching for symmetric NAT        | Symmetric NAT punching relies on port prediction (birthday-attack style) and may be flagged and blocked by ISPs or firewalls. With this on, symmetric NAT nodes no longer attempt UDP punching with each other (they use the relay), while symmetric ↔ cone still punches normally. Worth enabling in strict environments — corporate or school firewalls may treat it as a network attack |

## Improving the success rate

Find yourself in the table, then try the steps in order:

| Your situation            | Can it be direct?                              | What to do                                        |
| :------------------------ | :--------------------------------------------- | :------------------------------------------------ |
| Public address, inbound allowed | Direct, no punching needed                | Already optimal; just make sure the listening ports aren't taken |
| Public address, inbound blocked | Needs punching; opening the port upgrades it to the row above | Open firewall ports, set up port mapping |
| No public address (behind NAT)  | Needs punching; success depends on NAT type | Improve NAT type, enable UPnP, request a public address |

If the device has a public address (cloud server, home broadband with IPv6), **open the ports first** — cheapest and fastest. Without a public address, try in this order: **IPv6 → improve NAT type → enable UPnP → request a public IPv4**. The first two usually cover most cases.

### IPv6

EasyTier can build P2P over both IPv4 and IPv6. By default every listener bound to `0.0.0.0` also gets an `[::]` IPv6 shadow listener (QUIC and FakeTCP excepted), so it accepts IPv6 connections without extra configuration; this can be turned off with `--disable-ipv6`. You can also listen on IPv6 only:

```sh
easytier-core -l 'tcp://[::]:12345' -l 'udp://[::]:12345'
```

Three cases under IPv6:

- **Public IPv6, inbound allowed**: other nodes connect directly to "listener address + default port 11010", no punching needed.
- **Public IPv6, inbound blocked**: use IPv6 hole punching (supported since EasyTier 2.3.0, on by default).
- **NAT66 enabled on IPv6**: treat it exactly like IPv4 (next section); if you can, turn NAT66 off.

::: tip Tip
In most cases IPv6 addresses are public, with no NAT in between — the easiest path to a direct link, **provided every node has IPv6**. If you can additionally allow IPv6 inbound on the router or host firewall, the success rate improves further.
:::

### IPv4

- **Public IPv4, inbound allowed**: connect directly via "listener address + default port 11010".
- **Public IPv4, inbound blocked**: use hole punching (on by default). Opening the port on the firewall or router upgrades it to the previous case.
- **Ordinary home broadband, no public IPv4**: punching only; success depends on the NAT type — see below.

| Local type                                | Peer can be                        |
| :---------------------------------------- | :--------------------------------- |
| Cone: full / restricted / port-restricted (NAT1–3) | The three above + symmetric (NAT4) |
| Symmetric (NAT4)                          | The three above + symmetric (partially) |

If the probe reports **Blocked** (`nat_type` shows `Blocked`, all inbound dropped), no direct link is possible with any type — relay only.

So if you can change it, moving to **full cone (NAT1)** or something looser pays off the most. Restrictions vary by ISP and router firmware; search for the specifics or ask your ISP.

::: tip Note
Home broadband usually measures as **port-restricted cone (NAT3)**, and it is usually not the ISP's fault: the carrier layer (including CGNAT) normally only does address translation. The wall doing strict "address + port" filtering is your own router or host firewall.

So besides changing the NAT mode, there is a lighter option: with a public IPv4, add a **port mapping** for EasyTier's ports — punching a hole just for those ports without touching the device's firewall policy.
:::

::: tip About NAT4E
Some symmetric NATs change the mapped port by a fixed step (increasing or decreasing), which port prediction can exploit. These are collectively called **NAT4E** (covering both symmetric-increasing and symmetric-decreasing), and they are easier than a symmetric NAT with fully random ports.
:::

::: warning Note
Even a loose cone type can fail: firewall policies in schools and offices, and P2P blocking by some ISPs, defeat hole punching. In that case only the relay works.
:::

### Opening firewall ports and port mapping

This only helps when you have a public address and inbound is blocked — behind NAPT, opening a port does not bypass the mapping problem.

First, check which ports EasyTier actually listens on. By default it listens on **4 ports**, each carrying one or two protocols:

| Port  | Protocols on it                        |
| :---- | :------------------------------------- |
| 11010 | TCP, UDP                               |
| 11011 | WebSocket (TCP), WireGuard (UDP)       |
| 11012 | WebSocket SSL (TCP), QUIC (UDP)        |
| 11013 | FakeTCP (TCP)                          |

Open **both TCP and UDP**: 11010–11012 each carry one TCP and one UDP listener, and opening only half loses part of the connection and punching opportunities. The simplest approach is to open the whole range: **TCP 11010–11013 + UDP 11010–11013**.

All of these are **tunnel protocols**: EasyTier tries several at once and uses whichever gets through, so a pair of nodes may run both a TCP and a UDP tunnel at the same time — which is why allowing only TCP often still connects, but slower and worse.

::: tip Where these 4 ports come from
The base port is 11010; the other protocols are offset from it: `tcp` / `udp` offset 0, `ws` / `wg` offset 1, `wss` / `quic` offset 2, `faketcp` offset 3.

That's why ws and wg share 11011, and wss and quic share 11012 — one is TCP, the other UDP, so they don't collide.

`-l` moves the whole base: `-l 12345` gives 12345 / 12346 / 12347 / 12348. You can also listen on a single protocol, e.g. `-l tcp://0.0.0.0:11010` for TCP only, or `-l udp:11010` for UDP only.
:::

- **Cloud server**: allow inbound TCP and UDP 11010–11013 in the security group.
- **Windows**: add inbound rules for these ports under Windows Defender Firewall → Advanced settings → Inbound Rules.
- **Linux**: `ufw allow 11010:11013/tcp` and `ufw allow 11010:11013/udp`, or `firewall-cmd --add-port=11010-11013/tcp --add-port=11010-11013/udp`.
- **Home router**: with a public IPv4, set up port mapping (virtual server). Forward at least **TCP + UDP 11010** to the machine; forwarding 11010–11013 is more robust. For those ports this is equivalent to an open-internet type.

::: danger Warning
Don't expose internal devices with a DMZ host — it publishes every port on that device. Use precise port mappings instead.
:::

### Enabling UPnP

EasyTier **requests UPnP / NAT-PMP mappings automatically by default** (for listeners that can be mapped), so as long as UPnP is enabled on your router it will usually open a public entry point for you, with no manual port mapping.

Whether it works depends on the router supporting and enabling UPnP / NAT-PMP, and on the ISP allowing it. If you don't want it changing your router's configuration, turn it off with `--disable-upnp`.

### Requesting a public IPv4

Some nodes can't get an IPv6 address; you can ask your ISP for a public IPv4 (free in some regions). Once you have it, set up the mapping described in "Opening firewall ports and port mapping" and the odds of a P2P link approach 100%.

### Specifying a public IP and port: `--mapped-listeners`

Sometimes a node has a public IP and port that EasyTier cannot detect correctly (multi-layer NAT, for example). Use `--mapped-listeners` to tell it explicitly:

```sh
easytier-core --mapped-listeners tcp://8.8.8.8:12345 -l tcp://0.0.0.0:11010
```

This instance listens on local TCP 11010, which is mapped to public port 12345; other nodes will try to connect to public 12345.

### Turning off internet assistance tools

Proxies, VPNs and game accelerators interfere with STUN results, so EasyTier may fail to detect the NAT type, or detect a wrong public IP and port. Turn them off and test again.

## Troubleshooting checklist

Go through these in order; most "can't connect directly" cases trace back to one of them:

- [ ] Is `cost` stuck at `relay` in `easytier-cli peer`, with `nat_type` showing `Symmetric` / `SymmetricEasyInc`?
- [ ] Do both ends have **the same address family** (both IPv4 or both IPv6)?
- [ ] Are flags like `--disable-p2p` or `--lazy-p2p` preventing proactive connections, or is `--p2p-only` dropping traffic when there is no direct link?
- [ ] Are the listening ports (default 11010–11013, one round each for TCP and UDP) blocked by a firewall, security group or ISP?
- [ ] Are you on a strict network (school, office), or in a region where the ISP blocks P2P?
