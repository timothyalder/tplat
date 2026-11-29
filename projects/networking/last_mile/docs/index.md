# Last-Mile Network Design

*A first-pass "last mile" network design for Bungenwood, a small rural farming community.*

- [**Full report**](./last-mile.pdf) (17 pages)

Written for COMP3310 Computer Networks at ANU in 2024. The brief was to act as a consultant and recommend
one cabled and one wireless approach for connecting every household in the community to the exchange, with
a minimum downstream data rate of 25Mbps.

## The existing network won't do

The community is currently served by trenched copper telephone line, with the furthest household
2.22km from the exchange. To find out how much usable bandwidth that copper actually has, I modelled a
2.24km telephone line with idealised circuit components and simulated its frequency response.

Attenuation is severe above 100kHz, which rules out an analogue connection entirely. VDSL2 gets far more out of
the same copper, but even VDSL2 30a is unlikely to deliver 25Mbps downstream at that distance. The existing
4G network fails for a similar reason: a household 2.24km from the tower, sharing it with ~100 other users, can
expect only a few Mbps.

## Design criteria

The 25Mbps minimum only describes today's demand. Demand is forecast to reach 56Mbps by 2028, and farming
operations (drone imaging, remotely operated equipment) push it higher again. The FCC's target of 100Mbps at
the edge of the acreage became the working requirement, along with a few rules of thumb:

- trench any new cabling, for protection, security and scalability;
- reserve trenching for fibre, so the network isn't dug up again for the inevitable fibre upgrade;
- build in resilience, with at least three redundant links from each node to the exchange;
- and leave room for growth, by trenching spare fibre to the outer nodes.

## Options considered

| Approach | Expected down/up | Verdict |
| --- | --- | --- |
| Existing copper | well under 25Mbps at 2.24km | Fails the minimum |
| FTTN (≤450m of copper per household) | 50–100/20Mbps | Needs too many nodes to reach 100Mbps |
| FTTC (≤200m of copper from each DPU) | ~98/37Mbps | **Recommended cabled option** |
| FTTP | ~850/50Mbps | Best performance, hardest rollout |
| Existing 4G | a few Mbps at range | Fails the minimum |
| Fixed wireless, omnidirectional | 50/10Mbps minimum | Simple and cheap, limited bandwidth |
| Fixed wireless, directional | higher | More towers and antennas |

## Recommendation

**Cabled — FTTC.** Fibre is trenched from the exchange to nodes and from nodes to distribution point units
(DPUs), and the existing copper covers the final ≤200m to each household. The design estimates ~100/40Mbps
with ~10ms latency. The copper tail is the bottleneck, but it is also the upgrade path: any household can move
to FTTP with no more than 220m of new fibre. Each node connects to the exchange through three points of
contact, and two spare fibre runs go to the outer nodes so future nodes can be spliced in.

**Wireless — 5G fixed wireless from a single omnidirectional tower**, fed by fibre back to the exchange (plus
two redundant fibre links). A small-cell transmitter at 33–37dBm leaves a respectable link budget at the
furthest household, and the design estimates ~100/10Mbps. A flat town makes omnidirectional coverage
practical, and it greatly simplifies the rollout compared with directional antennas. The report also costs both designs, including ongoing fibre
maintenance at 2–5% of installation cost per year.

## Assumptions and limitations

The report is explicit that it's a first pass:

- node placement was driven by data rate, not optimised to minimise trenching;
- the existing copper and electricity networks were assumed to reach everywhere;
- switches would need upgrading if population density grows;
- and network monitoring was left out of scope, though the report flags it as essential to maintenance under
  ISO/IEC/IEEE 15288.
