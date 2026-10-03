<html><head></head><body><h1><span>Choosing IPv4 and IPv6 Fake-IP Pools for TUN Mode</span></h1><p><span>This page documents the recommended IPv4 and IPv6 address ranges for Fake-IP allocation in TUN mode, with particular attention to browser Local Network Access (LNA) behavior.</span></p><p><span>A good Fake-IP range should satisfy as many of the following requirements as possible:</span></p><ol start="1"><li><p><span>It should not overlap with ordinary LAN addresses.</span></p></li><li><p><span>It should not be globally reachable on the public Internet.</span></p></li><li><p><span>It should be valid as a packet destination.</span></p></li><li><p><span>Routers and operating systems should allow packets to be forwarded toward a TUN interface.</span></p></li><li><p><span>Chromium-based browsers should not classify it as </span><code><span>local</span></code><span>, otherwise requests from public origins may fail with </span><code><span>ERR_BLOCKED_BY_LOCAL_NETWORK_ACCESS_CHECKS</span></code><span>.</span></p></li><li><p><span>It should not have protocol-specific semantics that can cause operating systems, applications, or intermediate devices to handle it specially.</span></p></li><li><p><span>Its prefix should be explicitly routed into the yuhaiin TUN interface.</span></p></li></ol><h2><span>Recommended Defaults</span></h2><p><span>For yuhaiin, the recommended defaults are:</span></p><pre><code><span>IPv4: 198.18.0.0/16
IPv6: 2001:2::/64</span></code></pre><p><span>Alternative IPv4:</span></p><pre><code><span>198.19.0.0/16</span></code></pre><p><span>Alternative IPv6 </span><code><span>/64</span></code><span> networks can be selected from:</span></p><pre><code><span>2001:2::/48</span></code></pre><p><span>These ranges come from the IPv4 and IPv6 benchmarking address spaces and provide the best combination of routing semantics, non-global reachability, and current Chromium LNA compatibility.</span></p><div><hr></div><h1><span>IPv4</span></h1><h2><span>IPv4 Summary</span></h2>

| Priority | Prefix | Size | Recommended | Notes |
| -- | -- | -- | -- | -- |
| P0 | 198.18.0.0/16 | 65,536 | Yes | Preferred default /16 |
| P0 | 198.19.0.0/16 | 65,536 | Yes | Preferred alternate /16 |
| P0 | Any /24 inside 198.18.0.0/15 | 256 | Yes | 512 possible /24 pools |
| P1 | 192.0.2.0/24 | 256 | Limited | TEST-NET-1 |
| P1 | 198.51.100.0/24 | 256 | Limited | TEST-NET-2 |
| P1 | 203.0.113.0/24 | 256 | Limited | TEST-NET-3 |
| P2 | Subnets inside 240.0.0.0/4 | varies | Experimental | Reserved/Class-E compatibility risks |
| Avoid | RFC1918, CGNAT, link-local | varies | No | Chromium classifies them as local |
| Avoid | Ordinary public IPv4 | varies | No | Can shadow real Internet destinations |

<p><span>From a purely mechanical perspective, these properties may appear attractive for Fake-IP.</span></p><p><span>However, the prefix is explicitly intended for discard routing.</span></p><p><span>Network administrators may intentionally install blackhole routes for this prefix, and network software may eventually give it special treatment.</span></p><p><span>It is therefore not recommended as a general Fake-IP default.</span></p><p><span>It may be useful only in controlled environments where yuhaiin fully owns the route.</span></p><h2><span>P2: </span><code><span>64:ff9b:1::/48</span></code></h2><p><span>The prefix:</span></p><pre><code><span>64:ff9b:1::/48</span></code></pre><p><span>is reserved for local-use IPv4/IPv6 translation.</span></p><p><span>Its registry properties include:</span></p><pre><code><span>Destination = True
Forwardable = True
Globally Reachable = False</span></code></pre><p><span>However, this address space carries NAT64-specific semantics.</span></p><p><span>Some systems, DNS64 resolvers, network stacks, or translation software may recognize addresses in this range and handle them differently from ordinary IPv6 destinations.</span></p><p><span>Using this range for Fake-IP would therefore overload an existing protocol purpose.</span></p><p><span>Do not use it by default.</span></p><h2><span>P2: </span><code><span>5f00::/16</span></code></h2><p><span>The prefix:</span></p><pre><code><span>5f00::/16</span></code></pre><p><span>is reserved for Segment Routing over IPv6 (SRv6) SIDs.</span></p><p><span>It is not globally reachable according to the IANA special-purpose registry, but it has an explicit networking purpose.</span></p><p><span>Using it for Fake-IP risks conflicts with SRv6-aware software or networks.</span></p><p><span>It should not be used by default.</span></p><h2><span>IPv6 Ranges to Avoid</span></h2><h3><span>Unique Local Addresses</span></h3><p><span>Do not use:</span></p><pre><code><span>fc00::/7</span></code></pre><p><span>including commonly generated prefixes such as:</span></p><pre><code><span>fdxx:xxxx:xxxx::/48</span></code></pre><p><span>Chromium explicitly classifies the entire ULA range as </span><code><span>local</span></code><span>.</span></p><p><span>For example, using:</span></p><pre><code><span>fd44:8589:cd09:ffff::/64</span></code></pre><p><span>as a Fake-IP pool may cause a browser request from a public origin to fail before it reaches TUN.</span></p><p><span>This is the IPv6 equivalent of using RFC1918 IPv4 addresses for Fake-IP.</span></p><h3><span>Link-Local</span></h3><p><span>Do not use:</span></p><pre><code><span>fe80::/10</span></code></pre><p><span>These addresses have link-local scope and require interface-specific handling.</span></p><p><span>Chromium explicitly treats them as local.</span></p><h3><span>Deprecated Site-Local</span></h3><p><span>Do not use:</span></p><pre><code><span>fec0::/10</span></code></pre><p><span>Site-local addressing has been deprecated, but Chromium still explicitly classifies it as local.</span></p><h3><span>Documentation Prefixes</span></h3><p><span>Do not use:</span></p><pre><code><span>2001:db8::/32
3fff::/20</span></code></pre><p><span>Although documentation prefixes may initially look ideal because they are not intended for normal Internet traffic, Chromium explicitly classifies both ranges as </span><code><span>local</span></code><span>.</span></p><p><span>Using a </span><code><span>/64</span></code><span> from either range therefore recreates the same LNA problem as ULA.</span></p><p><span>Examples that should not be used:</span></p><pre><code><span>2001:db8::/64
2001:db8:1234::/64
3fff:1234:5678::/64</span></code></pre><h3><span>NAT64 Well-Known Prefix</span></h3><p><span>Avoid:</span></p><pre><code><span>64:ff9b::/96</span></code></pre><p><span>This is the well-known NAT64 translation prefix.</span></p><p><span>It has protocol-specific semantics and may be synthesized or interpreted by DNS64/NAT64 implementations.</span></p><h3><span>6to4</span></h3><p><span>Avoid:</span></p><pre><code><span>2002::/16</span></code></pre><p><span>This prefix is associated with the 6to4 transition mechanism.</span></p><p><span>Even where 6to4 is no longer actively used, the address format has established semantics and should not be repurposed for Fake-IP.</span></p><h3><span>Ordinary Global Unicast</span></h3><p><span>Do not allocate arbitrary Fake-IP prefixes from ordinary IPv6 global unicast space.</span></p><p><span>For example, never choose a random </span><code><span>/64</span></code><span> from a real ISP or RIR allocation.</span></p><p><span>Doing so can shadow legitimate Internet destinations.</span></p><div><hr></div><h1><span>TUN Routing Requirements</span></h1><p><span>Changing the Fake-IP allocator is not sufficient.</span></p><p><span>The selected Fake-IP prefixes must always be routed toward the yuhaiin TUN interface.</span></p><p><span>For the recommended defaults:</span></p><pre><code><span>198.18.0.0/16 -&gt; TUN
2001:2::/64   -&gt; TUN</span></code></pre><p><span>The Fake-IP prefix does not need to be assigned as the TUN interface's own address.</span></p><p><span>For example, the TUN interface itself may continue using unrelated addresses:</span></p><pre><code><span>TUN IPv4: 172.19.2.1/24
TUN IPv6: fdxx:...::1/64</span></code></pre><p><span>while the operating system routing table sends:</span></p><pre><code><span>198.18.0.0/16 -&gt; TUN
2001:2::/64   -&gt; TUN</span></code></pre><p><span>The TUN interface address and the Fake-IP destination pool serve different purposes and should not be conflated.</span></p><div><hr></div><h1><span>Fake-IP Reverse Mapping</span></h1><p><span>Packets targeting a Fake-IP must be resolved back to the original hostname before normal routing rules are evaluated.</span></p><p><span>Correct processing order:</span></p><pre><code><span>DNS query
   |
   v
Fake-IP allocation
   |
   v
Application connects to Fake-IP
   |
   v
OS route -&gt; TUN
   |
   v
Detect Fake-IP destination
   |
   v
Reverse Fake-IP -&gt; hostname
   |
   v
Apply domain routing rules
   |
   v
Select outbound</span></code></pre><p><span>Do not apply ordinary destination-IP routing rules before recovering the domain.</span></p><p><span>Otherwise rules such as:</span></p><pre><code><span>DOMAIN-SUFFIX,google.com,proxy</span></code></pre><p><span>cannot work correctly because the routing engine would see only:</span></p><pre><code><span>198.18.x.x</span></code></pre><p><span>or:</span></p><pre><code><span>2001:2:...::</span></code></pre><div><hr></div><h1><span>Fake-IP Leakage Protection</span></h1><p><span>A Fake-IP address must never be sent directly to the Internet.</span></p><p><span>If the destination belongs to a configured Fake-IP pool but no reverse mapping exists:</span></p><pre><code><span>fake_ip_pool.contains(destination) == true
fake_ip_table.lookup(destination) == none</span></code></pre><p><span>the connection should fail locally.</span></p><p><span>It must not fall back to:</span></p><pre><code><span>DIRECT(destination)</span></code></pre><p><span>Possible failure behavior includes:</span></p><pre><code><span>TCP RST
ICMP unreachable
local connection failure</span></code></pre><p><span>depending on the userspace network stack.</span></p><p><span>This protection applies to both:</span></p><pre><code><span>198.18.0.0/15
2001:2::/48</span></code></pre><p><span>and any user-configured Fake-IP pool.</span></p><div><hr></div><h1><span>DNS HTTPS/SVCB Records</span></h1><p><span>Fake-IP mode must also consider HTTPS and SVCB DNS records.</span></p><p><span>Modern clients may receive address hints through:</span></p><pre><code><span>ipv4hint
ipv6hint</span></code></pre><p><span>A response such as:</span></p><pre><code><span>A:
example.com -&gt; 198.18.1.20

HTTPS:
ipv4hint=10.0.2.20</span></code></pre><p><span>would reintroduce the same Local Network Access problem.</span></p><p><span>In Fake-IP mode, yuhaiin should either:</span></p><ol start="1"><li><p><span>remove </span><code><span>ipv4hint</span></code><span> and </span><code><span>ipv6hint</span></code><span>, or</span></p></li><li><p><span>rewrite them consistently with the Fake-IP allocator.</span></p></li></ol><p><span>Removing address hints is generally simpler and allows clients to fall back to the Fake-IP A/AAAA records.</span></p><div><hr></div><h1><span>Conflict Detection</span></h1><p><span>Before installing Fake-IP routes, yuhaiin should inspect the existing routing table.</span></p><p><span>For example, if the system already has:</span></p><pre><code><span>198.18.0.0/16 -&gt; another interface</span></code></pre><p><span>or:</span></p><pre><code><span>2001:2::/64 -&gt; another interface</span></code></pre><p><span>yuhaiin should not silently replace that route.</span></p><p><span>Possible strategies include:</span></p><pre><code><span>1. Select another Fake-IP subnet automatically.
2. Report a configuration conflict.
3. Require an explicit user override.</span></code></pre><p><span>This is particularly useful for </span><code><span>/24</span></code><span> and IPv6 </span><code><span>/64</span></code><span> pools because many alternative prefixes are available inside the benchmarking allocations.</span></p><div><hr></div><h1><span>Suggested Automatic Selection Order</span></h1><h2><span>IPv4 </span><code><span>/16</span></code></h2><pre><code><span>P0  198.18.0.0/16
P0  198.19.0.0/16</span></code></pre><p><span>There are no other equally suitable </span><code><span>/16</span></code><span> networks in the IPv4 benchmarking allocation.</span></p><h2><span>IPv4 </span><code><span>/24</span></code></h2><pre><code><span>P0  Any available /24 inside 198.18.0.0/15

P1  192.0.2.0/24
P1  198.51.100.0/24
P1  203.0.113.0/24

P2  Experimental explicitly configured ranges</span></code></pre><p><span>Prefer finding another </span><code><span>/24</span></code><span> inside </span><code><span>198.18.0.0/15</span></code><span> over falling back to TEST-NET.</span></p><h2><span>IPv6 </span><code><span>/64</span></code></h2><pre><code><span>P0  Any available /64 inside 2001:2::/48

P1  No general-purpose fallback currently recommended

P2  Special-purpose ranges only when explicitly configured</span></code></pre><p><span>Because </span><code><span>2001:2::/48</span></code><span> provides 65,536 separate </span><code><span>/64</span></code><span> networks, running out of available Fake-IP subnets is extremely unlikely.</span></p><div><hr></div><h1><span>Final Recommendation</span></h1><p><span>Use the benchmarking ranges as the canonical yuhaiin Fake-IP address spaces:</span></p><pre><code><span>IPv4 benchmark allocation:
    198.18.0.0/15

Recommended IPv4 /16:
    198.18.0.0/16
    198.19.0.0/16

Recommended IPv4 /24:
    Any /24 inside 198.18.0.0/15


IPv6 benchmark allocation:
    2001:2::/48

Recommended IPv6 /64:
    Any /64 inside 2001:2::/48

Suggested default:
    2001:2::/64</span></code></pre><p><span>The default yuhaiin configuration can therefore be:</span></p><pre><code><span>fake-ip:
  ipv4: 198.18.0.0/16
  ipv6: 2001:2::/64</span></code></pre><p><span>Keep both prefixes configurable and check for route conflicts at startup.</span></p><p><span>The benchmarking address spaces are currently the strongest choices because they are intended for routed test traffic, are not globally reachable, and do not currently fall into Chromium's built-in local address-space classification.</span></p><h2><span>References</span></h2><ul><li><p><span>IANA IPv4 Special-Purpose Address Space Registry</span></p></li><li><p><span>IANA IPv6 Special-Purpose Address Space Registry</span></p></li><li><p><span>RFC 2544 — Benchmarking Methodology for Network Interconnect Devices</span></p></li><li><p><span>RFC 5180 — IPv6 Benchmarking Methodology for Network Interconnect Devices</span></p></li><li><p><span>RFC 5180 Errata ID 1752</span></p></li><li><p><span>RFC 5737 — IPv4 Address Blocks Reserved for Documentation</span></p></li><li><p><span>RFC 3849 — IPv6 Address Prefix Reserved for Documentation</span></p></li><li><p><span>RFC 9637 — Expanding the IPv6 Documentation Space</span></p></li><li><p><span>RFC 4193 — Unique Local IPv6 Unicast Addresses</span></p></li><li><p><span>Chromium </span><code><span>services/network/public/cpp/ip_address_space_util.cc</span></code></p></li></ul></body></html>